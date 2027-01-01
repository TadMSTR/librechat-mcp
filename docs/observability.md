# Observability

Structured JSON logs via `structlog`. Key log events:

| Event | When |
|-------|------|
| `librechat_mcp_starting` | Startup, includes `port` and `version` |
| `librechat_auth_ok` | Successful JWT login |
| `librechat_token_expired_refreshing` | 401 triggered re-login |
| `librechat_login_rate_limited` | A 429 from the login endpoint, with the backoff delay |
| `list_agents` | Tool called, includes `count` and `search` fields |
| `create_agent` | Agent created, includes `name`, `provider`, `model` |
| `update_agent` | Agent updated, includes `agent_id` and `fields` changed |
| `delete_agent` | Agent deleted, includes `agent_id` |
| `tool_error` | Any tool returned an error, includes `tool` and `error` |

Logs go to **stdout** as JSON, which is what `docker logs` and Loki read and what makes
`read_only: true` viable with no writable path. Set `LOG_FILE` to add a file sink; leave
it unset in a container. Third-party loggers (`httpx`, `mcp`, `fastmcp`, `uvicorn`,
`starlette`) are demoted to WARNING so a wire trace of every call does not drown the
records that matter.

> Before v0.2.0 `structlog.configure()` was never called anywhere in this package. The
> claim above was simply false and the container had emitted zero application log lines
> in its deployed life, which is a large part of why every tool could fail for six weeks
> without anyone noticing.

## OpenTelemetry

Opt-in. Install the extra and set the endpoint:

```bash
pip install '.[otel]'
export OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
```

Exports one span per tool call plus two metrics — `librechat_mcp.tool.calls` (counter,
labelled by tool and outcome) and `librechat_mcp.tool.duration` (histogram).

**The endpoint is gRPC on 4317, not HTTP on 4318.** Pointing it at 4318 fails silently.
So does setting the variable without the `[otel]` extra installed: the exporter import
fails once and nothing is ever exported. The published image installs the extra.
