---
layout: post
title: "A functional test checklist for a login API"
date: 2026-12-09
tags: [testing, functional-testing, api]
---

Login is usually the first endpoint I test on a new service, and the one I trust least. It looks simple: one request, one response. But it carries more rules than almost anything else in the API, from password checks and lockouts to token lifetimes and error messages that must not leak which part of the input was wrong.

A few days ago I posted a general checklist for building a functional test suite. This one is narrower. It is the list I run through for a single `POST /api/login` endpoint before I call it covered.

## What I mean by a functional test here

A functional test treats the endpoint as a black box. I send an input, compare the actual output with what the requirement says, and ignore how the handler is written. If you want the longer definition, the different types, and how this differs from non-functional checks like load or security testing, this overview of [functional testing in software testing](https://keploy.io/blog/community/functional-testing-an-in-depth-overview) is a good reference. For a login API, the practical upshot is that every test should read like a requirement, not like a description of the code.

## Start from the requirements, not the code

Before writing a single test I collect the rules in one place. For a typical login endpoint they look something like this:

- A user with a valid email and password gets a 200 and an access token.
- A wrong password returns 401 with a generic message.
- An unknown email returns the same 401 and the same message.
- After five failed attempts the account is locked for 15 minutes.
- A locked account cannot log in, even with the correct password.
- Email matching is case-insensitive. Passwords are case-sensitive.
- Missing or malformed fields return 400 with a field-level error.

Every line becomes at least one test. If a rule isn't written down anywhere, I ask the product owner before guessing. Guessed requirements turn into tests that pass for the wrong reasons.

![Functional paths for a login endpoint](/assets/img/login-api-checks.svg)

## The checklist

### Happy path

- Valid credentials return 200.
- The response body contains `access_token`, `token_type` and `expires_in`.
- The token actually works. Call a protected endpoint such as `GET /api/me` with it and check that the right user comes back. This is the step people skip, and it is the one that proves login did its job.

### Negative paths

- Wrong password: 401 with a generic message.
- Unknown email: 401 with the identical message and the same response shape. If the two differ, the API is telling attackers which emails exist.
- Empty password, empty email or missing body: 400 with clear field errors, never a 500.
- Wrong content type (form data sent to a JSON endpoint): 400 or 415, never a stack trace.

### Boundaries and edge cases

- Email with uppercase letters and surrounding spaces.
- Password at the maximum allowed length, and one character over it.
- Non-ASCII characters in the password.
- The fifth failed attempt compared with the sixth.

### State and sequence

- Five failures lock the account, and the next attempt with the correct password still fails.
- After the lock window passes, the correct password works again.
- A successful login resets the failure counter.
- Logging in twice either gives two valid tokens or revokes the first one, whichever the requirement says.

## The same thing as a test case table

| ID | Scenario | Input | Expected result |
|----|----------|-------|-----------------|
| L-01 | Valid login | known email, correct password | 200, token returned |
| L-02 | Wrong password | known email, wrong password | 401, generic error |
| L-03 | Unknown email | unregistered email | 401, same error as L-02 |
| L-04 | Missing password | email only | 400, password required |
| L-05 | Lockout | 5 bad attempts, then correct password | 401 or 423, account locked |
| L-06 | Email case | `Ana@Example.com` for `ana@example.com` | 200 |
| L-07 | Token is usable | token from L-01 on `/api/me` | 200, correct user |

Writing the table first helps in review. A product manager can read it and tell me a rule is wrong long before anyone reads Python.

## What it looks like in pytest

```python
import requests

BASE = "http://localhost:8000/api"

def login(email, password):
    return requests.post(f"{BASE}/login", json={"email": email, "password": password})

def test_valid_login_returns_usable_token(seed_user):
    r = login(seed_user.email, seed_user.password)
    assert r.status_code == 200
    token = r.json()["access_token"]
    me = requests.get(f"{BASE}/me", headers={"Authorization": f"Bearer {token}"})
    assert me.status_code == 200
    assert me.json()["email"] == seed_user.email

def test_wrong_password_and_unknown_email_look_the_same(seed_user):
    a = login(seed_user.email, "not-the-password")
    b = login("nobody@example.com", "not-the-password")
    assert a.status_code == b.status_code == 401
    assert a.json()["error"] == b.json()["error"]

def test_lockout_holds_even_with_correct_password(seed_user):
    for _ in range(5):
        login(seed_user.email, "wrong")
    r = login(seed_user.email, seed_user.password)
    assert r.status_code in (401, 423)
```

`seed_user` is a fixture that creates a fresh user for every test, so the lockout test can't poison the others. A shared test account is the most common reason I see login suites go flaky.

## What this checklist leaves out on purpose

How fast login responds with 500 concurrent users, whether the password hashing cost is tuned, whether the endpoint survives a credential-stuffing burst: all of that matters, but those are non-functional questions. They need load and security testing with different tools. Mixing them into the functional suite makes it slow and makes failures harder to read.

## Where these tests run

The happy path, the two 401 cases and the token check go in the pull request pipeline. They take a few seconds. Lockout and lock-expiry tests need either a short lock window in the test config or a controllable clock, so they run in the nightly job instead. You can write all of this by hand in pytest, build it as a Postman collection, or record real traffic with a tool like Keploy and replay it. Pick whichever your team will actually keep up to date.

## If I could only keep three

A valid login returns a token that works on a protected endpoint. A wrong password and an unknown email are indistinguishable. Lockout holds even when the right password finally shows up. Everything else on this list exists because one of those three wasn't enough on its own at some point.
