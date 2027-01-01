# Configuration

## Environment variables

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `LIBRECHAT_URL` | Yes | — | LibreChat base URL, e.g. `http://librechat:3080` |
| `LIBRECHAT_ADMIN_EMAIL` | Yes | — | Admin account email for JWT login |
| `LIBRECHAT_ADMIN_PASSWORD` | Yes | — | Admin account password for JWT login |
| `MCP_PORT` | No | `8496` | Port to bind (streamable-http transport) |
| `LIBRECHAT_MCP_API_TOKEN` | **Yes** | — | Bearer token for the MCP endpoint. Minimum 16 chars; the server refuses to start without it |
| `LOG_LEVEL` | No | `INFO` | Logging verbosity |
| `LOG_FILE` | No | unset | Optional file sink. Leave unset in a container — logs go to stdout |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | unset | Enables OTEL. **gRPC, port 4317** — not 4318 |

## Authentication to LibreChat

Uses LibreChat's email/password login endpoint (`POST /api/auth/login`). The JWT is
cached in-process and refreshed 60 seconds before the `exp` claim in the token itself,
with a 401 response triggering an immediate re-login as a backstop.

**The token lives 900 seconds — 15 minutes.** Every version of this document before
v0.2.0 said 7 days, and the code refreshed after 6 days, which meant the proactive
refresh never fired once in production. Measured by decoding a live token on LibreChat
v0.8.5 and again on v0.8.8-rc2. The refresh now reads `exp` from the token rather than
trusting a number written here, so it cannot go stale the same way.

`POST /api/auth/login` is rate-limited at roughly 4 attempts per 5 minutes. Concurrent
tool calls arriving on an expired token are collapsed into a single login, and a 429 is
retried briefly and then surfaced rather than waited out — a five-minute sleep inside a
tool call reads to the caller as a hang.

## Authentication to *this* server

The MCP endpoint requires `Authorization: Bearer $LIBRECHAT_MCP_API_TOKEN` on every
request. `/health` is the sole exemption, matched by exact path so `/healthz` and
`/health/` still 401, and its body carries a bare status and no configuration.

The server **refuses to start** without a token of at least 16 characters. That is
deliberate: it binds `0.0.0.0` inside its container, and before v0.2.0 an
unauthenticated `initialize` was verified returning 200 from a throwaway container on
the LibreChat app's Docker network. Full agent CRUD, including `delete_agent`, was
reachable by anything co-resident there.

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

For logging and OpenTelemetry settings, see [Observability](observability.md).
