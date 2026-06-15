# AGENTS.md

This file provides context for AI agents, automated tools, and developers working in this repository.

## Project Purpose

Pykurento (also packaged as `OwlKurentoClient`) is a Python client library for [Kurento Media Server](http://www.kurento.org/docs/5.0.3/what_is_kurento.html). It communicates with KMS over a WebSocket connection using the Kurento JSON-RPC protocol, and exposes a Python API for creating and managing media pipelines, endpoints, filters, and hubs.

> **Note:** This project is no longer actively maintained. The canonical upstream was `minervaproject/pykurento`; the package in this repo is `OwlKurentoClient`.

## Technical Stack

- **Language:** Python 3 (async/await throughout)
- **Transport:** WebSockets via the `websockets` library
- **Example web framework:** Tornado (used only in `examples/`, not in the library itself)
- **Packaging:** `setuptools` (`setup.py` / `setup.cfg`)
- **Protocol:** Kurento JSON-RPC 2.0 over WebSocket

## Repository Layout

```
pykurento/
├── OwlKurentoClient/       # Main library package
│   ├── __init__.py         # Exports KurentoClient
│   ├── client.py           # KurentoClient: top-level entry point
│   ├── media.py            # Media object hierarchy (pipeline, endpoints, filters, hubs)
│   └── transport.py        # AsyncTransport: WebSocket + JSON-RPC layer
├── examples/               # Tornado-based demo application (not part of the library)
│   ├── app.py              # Entry point for the demo server
│   ├── helloworld/         # Hello-world loopback example
│   ├── one2one/            # One-to-one call example
│   ├── requirements.txt    # Example-only deps (tornado, websockets)
│   └── static/ / views/    # Static assets and HTML templates
├── setup.py                # Package definition (name: pykurento, version: 0.0.1)
├── setup.cfg               # Points description-file at README.md
├── .gitignore
└── README.md
```

## Key Entry Points

| Symbol | File | Description |
|---|---|---|
| `KurentoClient` | `OwlKurentoClient/client.py` | Top-level client; call `await KurentoClient.build(url)` |
| `AsyncTransport` | `OwlKurentoClient/transport.py` | WebSocket transport and JSON-RPC implementation |
| `MediaPipeline` | `OwlKurentoClient/media.py:50` | Root container for all media elements |
| `MediaElement` | `OwlKurentoClient/media.py:55` | Base class for endpoints, filters, and hubs |
| `WebRtcEndpoint` | `OwlKurentoClient/media.py:149` | Most commonly used endpoint for WebRTC signalling |

## Build and Install

```bash
# Install library only
pip install -e .

# Install example dependencies
pip install -r examples/requirements.txt

# Run the example Tornado server (default port 8090)
python examples/app.py

# Custom port
PORT=8080 python examples/app.py
```

There are no automated tests in this repository.

## Architecture Overview

The library follows the [Kurento object model](http://www.kurento.org/docs/5.0.3/mastering/kurento_API.html):

```
KurentoClient
  └── MediaPipeline          (container)
        ├── Endpoint         (source/sink of media)
        │     ├── WebRtcEndpoint
        │     ├── RtpEndpoint
        │     ├── PlayerEndpoint
        │     ├── RecorderEndpoint
        │     └── HttpGetEndpoint / HttpPostEndpoint
        ├── Filter           (transforms media)
        │     ├── GStreamerFilter
        │     ├── FaceOverlayFilter
        │     └── ZBarFilter
        └── Hub              (routes media between multiple endpoints)
              ├── Composite
              ├── Dispatcher
              ├── DispatcherOneToMany
              └── HubPort
```

All objects (`MediaObject` subclasses) are created asynchronously via `await SomeClass.build(parent, **kwargs)`. Object lifecycle on KMS is managed by calling `await obj.release()`.

All network I/O is handled by `AsyncTransport`, which:
1. Maintains a single persistent WebSocket connection.
2. Dispatches outgoing JSON-RPC requests and matches responses by `id`.
3. Forwards `onEvent` server-push messages to registered subscription callbacks.

## Coding Conventions

- All public methods are `async`; use `await` throughout.
- Class construction uses the `@classmethod async def build(cls, ...)` factory pattern because `__init__` cannot be a coroutine.
- The `self` parameter in classmethods is intentionally reused as a local variable (`self = cls()`) — this is an existing pattern in the codebase; do not rename it without updating all call sites.
- Method names follow `snake_case`; JSON-RPC operation names passed to Kurento use `camelCase`.
- Logging uses module-level `logger = logging.getLogger(__name__)` in each file.

## API and Service Dependencies

| Dependency | Role |
|---|---|
| **Kurento Media Server (KMS)** | External media processing server; connected via WebSocket at `ws://<host>:8888/kurento` |
| `websockets` (PyPI) | WebSocket client library used by `AsyncTransport` |
| `tornado` (PyPI) | Used only by `examples/`; not a library dependency |

KMS is not bundled and must be running separately. During development, an SSH tunnel is the recommended approach:

```bash
ssh -nNT -L 8888:localhost:8888 <user>@<kms-server>
```

## Known Quirks and Gotchas

- **`session_id` propagation:** `AsyncTransport` captures `sessionId` from KMS responses (see `transport.py`) but the current code does not explicitly persist it from the first response. If KMS requires session continuity, verify `session_id` is being set correctly.
- **Single subscription per event type:** `self.subscriptions` is a flat dict keyed by `event_type` (`transport.py:107`). Registering a second subscriber for the same event type silently overwrites the first.
- **`unsubscribe` key mismatch:** `unsubscribe` deletes from `self.subscriptions` using `subscription_id` (the server-assigned ID) rather than `event_type`, which is the actual key. This is a bug in the existing code.
- **Package name inconsistency:** `setup.py` registers the package as `pykurento` but the importable package directory is `OwlKurentoClient`. Import with `from OwlKurentoClient import KurentoClient`.
- **Hardcoded certificate path in examples:** `examples/app.py:44` references an absolute path (`/home/chance/git/moltres/defaultCertificate.pem`). The HTTPS server setup will fail unless that path is updated.
- **`_response_worker` exception handling:** All exceptions in the response loop are caught and logged at `CRITICAL` but not re-raised, so transport failures are silent.

## Related Documentation

- [README.md](./README.md) — Installation and quick-start usage
- [Kurento API docs (5.0.3)](http://www.kurento.org/docs/5.0.3/mastering/kurento_API.html) — Upstream object model reference
- [websocket-client](https://github.com/liris/websocket-client) — Original transport dependency (note: current code uses `websockets`, not `websocket-client`)
