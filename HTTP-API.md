# HTTP API — reference transport

The built-in `ThreadingHTTPServer` defaults to `127.0.0.1:8765`. It is a thin local adapter over `SemantikArchitect.from_runtime_root`, not a production gateway. Keep it on loopback; an external deployment must establish its own authentication, authorization, request limits and logging policy.

## Routes

| Method | Path | Result |
|---|---|---|
| GET | `/health` | HTTP 200, `status: ok`: process liveness only |
| GET | `/ready` | HTTP 200 `ready` if at least one runtime validates, otherwise 503 `not_ready`; includes `runtime_sets` reports |
| GET | `/v1/capabilities` | Application capability data |
| POST | `/v1/validate-request` | Validate supplied canonical request JSON |
| POST | `/v1/explain` | Planning and runtime diagnostics |
| POST | `/v1/render` | Application communication result |

There are no candidate-preview, Defluens, math-projection or conformance HTTP endpoints in this handler. Use the corresponding CLI operations in [API, SDK & CLI](API-SDK-CLI). A ready response is not a proof that every requested language and capability is supported. Select and validate the exact RuntimeSet and profile.

## Status and failure behavior

- Unknown route: 404 `error: not_found` (POST first parses the body).
- `SemantikArchitectError`: HTTP 422 and the application error envelope.
- Other request failures: HTTP 400, schema `1.0`, `SA-REQ-001`, category `REQUEST_INVALID`, stage `validation`, `retryable: false`.
- A result returned by the application is sent with HTTP 200; the caller must still examine its application status, coverage and source references.

The generic handler currently derives `message_safe` from `str(exc)`; this is not evidence that every exception is safe to expose to an untrusted network. Do not publish raw diagnostic bodies containing private source material.

## Local check

```bash
semantik-architect --runtime-root runtime serve --host 127.0.0.1 --port 8765
curl http://127.0.0.1:8765/health
curl http://127.0.0.1:8765/ready
curl http://127.0.0.1:8765/v1/capabilities
```

Source: `src/semantik_architect/adapters/inbound/http/server.py`. Static route and response inspection, not a server qualification.
