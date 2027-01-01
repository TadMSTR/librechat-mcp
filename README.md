# librechat-mcp

FastMCP server for LibreChat agent management

[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-6B57FF?logo=claude&logoColor=white)](https://claude.ai/code)
[![CI](https://github.com/TadMSTR/librechat-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/TadMSTR/librechat-mcp/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/TadMSTR/librechat-mcp)](https://github.com/TadMSTR/librechat-mcp/releases)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/TadMSTR/librechat-mcp/badge)](https://scorecard.dev/viewer/?uri=github.com/TadMSTR/librechat-mcp)
[![License](https://img.shields.io/github/license/TadMSTR/librechat-mcp)](LICENSE)

## What it is

librechat-mcp wraps the LibreChat REST API so agents get programmatic CRUD access to
LibreChat agents. It handles JWT authentication transparently, so there is no manual
token management. It is for anyone who manages LibreChat agents from code or from
another agent, rather than clicking through the Agent Builder.

## Features

- 22 tools across agents, access control, and discovery and validation ([full list](docs/tools.md))
- `ensure_agent`: idempotent create-or-update by name, which issues no write when nothing changed
- `validate_agent_spec` checks a spec against live lookups before anything is written
- Reports tools LibreChat silently dropped on a 201 as `dropped_tools`, with a warning
- Sharing by `accessRoleId` through LibreChat's ACL routes, with the Mongo `_id` resolved for you
- JWT login cached and refreshed from the token's own `exp`, with 401 re-login and 429 backoff
- Bearer-token auth on the MCP endpoint; the server refuses to start without a token
- Structured JSON logs to stdout; optional OpenTelemetry traces and metrics

## Quickstart

```bash
read -rsp 'LibreChat admin password: ' LIBRECHAT_ADMIN_PASSWORD; echo
LIBRECHAT_MCP_API_TOKEN=$(python3 -c 'import secrets; print(secrets.token_hex(32))')
export LIBRECHAT_ADMIN_PASSWORD LIBRECHAT_MCP_API_TOKEN
docker run --rm -p 127.0.0.1:8496:8496 \
  -e LIBRECHAT_URL=https://<your-librechat-host> \
  -e LIBRECHAT_ADMIN_EMAIL=admin@example.com \
  -e LIBRECHAT_ADMIN_PASSWORD -e LIBRECHAT_MCP_API_TOKEN \
  ghcr.io/tadmstr/librechat-mcp:0.3.0
```

The secrets are passed by name, so they stay out of `ps` and your shell history. The admin
login and its JWT cross the `LIBRECHAT_URL` connection: use `https://`, or a plain `http://`
URL only when LibreChat is on the same host or Docker network.

Then point an MCP client at `http://127.0.0.1:8496/mcp` with
`Authorization: Bearer $LIBRECHAT_MCP_API_TOKEN`. To run it as a sidecar next to LibreChat, use the hardened
service block in [`deploy/docker-compose.librechat-mcp.yml`](deploy/docker-compose.librechat-mcp.yml);
[Deployment](docs/deployment.md) covers that, installing from source, and PM2.

## Configuration

Required to start:

| Variable | Purpose |
|---|---|
| `LIBRECHAT_URL` | LibreChat base URL, e.g. `http://librechat:3080` |
| `LIBRECHAT_ADMIN_EMAIL` | Admin account email for JWT login |
| `LIBRECHAT_ADMIN_PASSWORD` | Admin account password for JWT login |
| `LIBRECHAT_MCP_API_TOKEN` | Bearer token for the MCP endpoint, at least 16 characters |

The rest (port, logging, OpenTelemetry) is in [Configuration](docs/configuration.md).

## Documentation

| Page | What's in it |
|---|---|
| [Tools](docs/tools.md) | Every tool, the return convention, provisioning a fleet, examples |
| [Configuration](docs/configuration.md) | All environment variables and both authentication paths |
| [Deployment](docs/deployment.md) | Source install, Docker sidecar, upgrading from v0.1.x, PM2, MCP clients |
| [Observability](docs/observability.md) | Log events and OpenTelemetry |
| [Things that will bite you](docs/troubleshooting.md) | LibreChat API calls that succeed and do nothing |

## Security

Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
