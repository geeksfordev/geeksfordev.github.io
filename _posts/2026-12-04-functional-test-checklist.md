---
layout: post
title: "The checklist I wish I had before our first functional test suite"
date: 2026-12-04
tags: [testing, functional-testing, ci]
---

A while back I inherited a service with exactly zero tests and a release process that went like this: someone on the team clicked through the app for about an hour, wrote "looks fine" in Slack, and we shipped. It worked until it didn't. The week it didn't, a refund endpoint started accepting negative amounts and nobody caught it for three days.

That was the push I needed to get serious about [functional testing](https://keploy.io/blog/community/functional-testing-an-in-depth-overview). This post is the checklist I put together afterwards. It's not theory. It's what I'd hand to anyone starting from the same place.

## What a functional test is actually checking

A functional test asks one question: given this input, does the system do what the requirement says it should? It doesn't care how the code is structured inside. It cares about behavior you can observe from the outside.

For the refund endpoint, that meant things like:

- A refund larger than the original charge gets rejected
- A negative amount gets rejected with a 400, not silently accepted
- A valid refund updates the order status and returns the new balance
- Refunding an already refunded order is a no-op, not a double payout

None of those checks mention a class name or a database table. They're written from the point of view of whoever calls the API. That's the whole idea.

## The types you'll run into

People use these names loosely, so here's how I think about each one in practice.

### Unit tests

The smallest piece. One function, one input, one expected output. Fast and cheap, and you'll have a lot of them. They catch logic mistakes early but they won't tell you that two services disagree about a field name.

### Smoke tests

A quick pass right after a deploy to make sure nothing is on fire. Can the service start? Does the health check respond? Can a user log in? If smoke fails, there's no point running anything else.

### Sanity tests

Narrower than smoke. After a small fix, you check that specific area still behaves. If we patch the refund validation, a sanity run hits the refund flow and a couple of neighbors and stops there.

### Integration tests

This is where most of my real bugs showed up. The refund service talks to payments, payments talks to a ledger, the ledger writes to a database. Integration tests check that those handoffs work with real data shapes, not just the ones we assumed.

### Regression tests

Everything that used to work should still work. Every bug we fixed got a regression test so it couldn't sneak back in. The negative refund case was the first one in that folder.

### User acceptance testing

The business side checks the feature against what they asked for. This one is usually manual and that's fine. It's a judgement call about whether the thing solves the problem, which is hard to automate anyway.

## Functional vs non-functional

This tripped up a couple of people on my team, so it's worth spelling out.

Functional tests check what the system does. Does the refund go through, does the error message show up, does the order status change.

Non-functional tests check how well it does it. How fast does the refund endpoint respond under 500 concurrent requests? Does it stay up when the ledger is slow? Is the data encrypted at rest? Performance, load, security and usability all live on this side.

You need both. But if your functional coverage is thin, non-functional testing just tells you how quickly your broken feature fails.

## Why clicking through the app stopped working

The hour of manual clicking was fine when we had six endpoints. By the time we had forty, a few things happened:

1. Nobody tested the same way twice. One person checked edge cases, another checked the happy path and moved on.
2. Releases got slower because testing was the bottleneck. We started batching changes to avoid the testing hour, which made each release riskier.
3. Coverage quietly shrank. People skipped the "boring" flows they'd tested last week, and those were exactly the ones that broke.
4. There was no record. When something did break, we couldn't say whether it had ever been checked.

Manual testing doesn't fail all at once. It erodes. You only notice when a customer finds the bug first.

## Moving to automated runs in CI

Here's the order that worked for us when we switched to [automated functional testing](https://keploy.io/blog/community/automated-functional-testing).

**Start with the flows that cost money or trust.** For us that was payments, refunds and login. We didn't try to cover everything in week one.

**Write tests against the API, not the UI.** UI tests are useful but flaky and slow. API level functional tests gave us most of the confidence for a fraction of the maintenance.

**Run them on every pull request.** A test suite that only runs nightly gets ignored. When it blocks a merge, people fix it.

**Keep test data predictable.** Half our early flakiness came from tests sharing a database and stepping on each other. Each test now sets up what it needs and cleans up after.

**Mock what you don't own.** The payment provider's sandbox went down often enough to make our pipeline red for reasons that had nothing to do with our code. We started recording real responses and replaying them in CI.

Here's roughly what our pipeline step looks like now:

```yaml
functional-tests:
  stage: test
  script:
    - docker compose up -d db
    - make migrate
    - make test-functional
  artifacts:
    when: always
    reports:
      junit: reports/functional.xml
```

Nothing fancy. The point is that it runs on every change and the report is there when something fails.

## What I'd tell my past self

Don't wait for the perfect framework. Pick the three flows that would hurt most if they broke, write tests for them this week, and wire them into CI. Add a regression test every time a bug gets through. Six months later you'll have real coverage without ever having a big testing project.

And keep the manual pass for the stuff that needs human judgement. Automation is there to free people up for that, not replace it.
