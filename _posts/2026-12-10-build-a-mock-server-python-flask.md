---
layout: post
title: "Build a Mock Server in Python with Flask and a Folder of JSON Fixtures"
date: 2026-12-10
tags: [mock-server, api-testing, testing, devops]
---

Every few months someone on my team needs a fake version of an API for a day or two: a partner endpoint that's not live yet, a flaky internal service, a demo that can't touch real data. Tools like WireMock and Prism are great, but sometimes you want something you can read top to bottom in two minutes and change without learning a config format.

This is the tiny Python mock server I keep reaching for. It's about 60 lines, serves JSON files from a folder, and can fake errors and slow responses on demand.

## The idea

Requests map to files. A `GET /orders/1` returns the contents of `fixtures/GET/orders/1.json`. If that file doesn't exist, it falls back to a wildcard (`fixtures/GET/orders/_.json`), and if that's missing too, it returns 404. That's it.

Two query parameters control behavior, so you can test error handling from the client side without editing the mock:

- `?_status=500` forces a status code.
- `?_delay=3` waits three seconds before replying.

## The code

```python
# mock_server.py
import json, time
from pathlib import Path
from flask import Flask, request, Response

ROOT = Path(__file__).parent / "fixtures"
app = Flask(__name__)

def find_fixture(method: str, path: str) -> Path | None:
    exact = ROOT / method / f"{path.strip('/')}.json"
    if exact.exists():
        return exact
    parent, _, _ = path.strip("/").rpartition("/")
    wildcard = ROOT / method / parent / "_.json"
    return wildcard if wildcard.exists() else None

@app.route("/", defaults={"path": ""}, methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
@app.route("/<path:path>", methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
def mock(path):
    if delay := request.args.get("_delay"):
        time.sleep(float(delay))

    forced = request.args.get("_status")
    fixture = find_fixture(request.method, path)

    if forced:
        body = {"error": f"forced {forced}"} if int(forced) >= 400 else {}
        return Response(json.dumps(body), status=int(forced), mimetype="application/json")

    if fixture is None:
        return Response(json.dumps({"error": "no fixture", "path": path}),
                        status=404, mimetype="application/json")

    data = json.loads(fixture.read_text())
    status = data.pop("_status", 200) if isinstance(data, dict) else 200
    return Response(json.dumps(data), status=status, mimetype="application/json")

if __name__ == "__main__":
    app.run(port=3001, debug=True)
```

Run it with `pip install flask` and `python mock_server.py`. Your client points at `http://localhost:3001`. Debug mode reloads the server when you edit the Python file, and because fixtures are read on every request, editing a JSON file takes effect immediately with no restart at all. That fast loop is most of the appeal.

## The fixtures folder

```
fixtures/
  GET/
    orders/
      1.json
      _.json
    customers/
      me.json
  POST/
    orders.json
```

`fixtures/GET/orders/1.json`:

```json
{ "id": 1, "items": [{ "sku": "coffee", "qty": 2 }], "total": "8.50", "currency": "EUR" }
```

`fixtures/POST/orders.json` can set its own status:

```json
{ "_status": 201, "id": 2, "status": "created" }
```

Fixtures are plain files, so they go in version control, get reviewed in pull requests, and anyone can add one without touching Python.

## Testing the unhappy paths

This is where the small mock earns its keep. From the frontend or a test:

```bash
curl "http://localhost:3001/orders/1?_status=503"
curl "http://localhost:3001/orders/1?_delay=8"
curl "http://localhost:3001/orders/999"   # wildcard or 404
```

In about ten minutes you can check that your app shows the right error state, that loading spinners don't spin forever, and that a missing record doesn't crash a screen. Those three cases catch more real bugs than any number of happy-path checks.

## Using it from pytest

The mock isn't only for frontend work. I use the same fixtures in backend tests by starting the Flask app in a background thread for the test session:

```python
# conftest.py
import threading, pytest
from werkzeug.serving import make_server
from mock_server import app

@pytest.fixture(scope="session")
def mock_base_url():
    server = make_server("127.0.0.1", 0, app)   # port 0 = pick a free port
    port = server.server_port
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()
    yield f"http://127.0.0.1:{port}"
    server.shutdown()

def test_order_total(mock_base_url, monkeypatch):
    monkeypatch.setenv("ORDERS_API_URL", mock_base_url)
    from myapp.orders import get_order_total
    assert get_order_total(1) == "8.50"
```

Port 0 lets the OS choose a free port, so parallel test runs don't fight over 3001. The code under test reads `ORDERS_API_URL` from the environment, exactly as it does in production, so the test exercises the real HTTP client, real serialization and real error handling rather than a patched function.

## Running it in CI

For CI I add a five-line Dockerfile and start the mock as a service container:

```dockerfile
FROM python:3.12-slim
WORKDIR /mock
RUN pip install --no-cache-dir flask
COPY mock_server.py fixtures/ ./
CMD ["flask", "--app", "mock_server", "run", "--host", "0.0.0.0", "--port", "3001"]
```

In GitHub Actions that becomes a `services:` entry, and the test job sets `ORDERS_API_URL=http://localhost:3001`. The whole thing starts in about a second, which is one of the reasons I keep it around even on teams that use heavier tools elsewhere.

## Where this stops being enough

I want to be honest about the limits, because I've watched teams stretch a script like this too far.

- **No state.** A POST doesn't make the next GET return the new item. If you need that, json-server or a tiny SQLite layer is the next step.
- **No spec validation.** Nothing checks that fixtures match the real API's schema. If the API changes, the fixtures don't. Prism, which serves straight from an OpenAPI file, is better when a spec exists.
- **Hand-written data drifts.** The longer fixtures live, the less they look like reality. Copying real responses from staging helps. Record-and-replay tools go further by capturing real responses automatically; Keploy does this at the network layer, which is handy when the "API" is actually your database and three internal services.

If you're deciding whether to **build a mock server** like this or reach for an existing tool, this rundown of [how to build a mock server](https://keploy.io/blog/community/mock-server) and the main types (static, dynamic, spec-driven, record-and-replay, hosted) is a useful map. For quick, disposable mocks, I still start with the 60 lines above.

## Why not just use a big tool?

Fair question. I use WireMock and Prism on other projects and like both. The reasons I still keep this script around:

- **Nothing to learn.** Anyone on the team who reads Python can see exactly how a request becomes a response. There's no matching DSL, no priority rules, no admin API to remember.
- **Fixtures are just JSON.** Designers and QA folks have added fixtures to our repo without asking a developer, because a file named `GET/customers/me.json` is self-explanatory.
- **It disappears cleanly.** When the real API is ready, you delete one file and one folder. Heavier setups tend to linger because removing them feels like work.

The trade-off is that you own it. The day you find yourself adding regex matching, request-body conditions and per-test overrides, stop. That's the point where an existing tool has already solved your problem better than a weekend of patches will. I've seen a 60-line mock grow into a 900-line second backend that nobody wanted to touch, and it caused more confusion than the missing API ever did.

## A few habits that help

- Keep one fixture per error you care about, not just per endpoint.
- Never hard-code the mock URL in the app. Use an environment variable so the mock can't sneak into production.
- Delete the mock when the real API is stable. A mock nobody maintains is worse than none, because it gives confidence it hasn't earned.

The whole thing is small enough to drop into any repo's `tools/` folder. Copy it, change the port, and you're unblocked for the afternoon.
