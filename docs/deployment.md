# Deployment

## Installation from source

**Requirements:** Python 3.11+

```bash
git clone https://github.com/TadMSTR/librechat-mcp
cd librechat-mcp
python -m venv .venv
source .venv/bin/activate
pip install .
```

### Run

The server has one transport, streamable HTTP, served at `/mcp` on `MCP_PORT` (default
`8496`). There is no stdio mode.

```bash
export LIBRECHAT_URL=http://localhost:3080
export LIBRECHAT_ADMIN_EMAIL=admin@example.com
export LIBRECHAT_ADMIN_PASSWORD=secret
export LIBRECHAT_MCP_API_TOKEN=<32+ hex chars>
librechat-mcp
```

## Docker sidecar

The server runs as a sidecar alongside the LibreChat container, on the internal Docker
network.

**A full, hardened service block is in
[`deploy/docker-compose.librechat-mcp.yml`](../deploy/docker-compose.librechat-mcp.yml)** — use
that rather than the snippet below if you are deploying for real. It carries `read_only`,
`cap_drop`, `no-new-privileges`, resource limits, log rotation, and the reasoning for each.

```bash
# note: no `v` — the git tag is v0.3.0, the image tag is 0.3.0
docker pull ghcr.io/tadmstr/librechat-mcp:0.3.0
```

Minimal compose snippet:

```yaml
services:
  librechat-mcp:
    # Pin the tag. `:latest` also exists, but it moves on every push to main while the
    # running container does not — so what is deployed and what is running can disagree.
    image: ghcr.io/tadmstr/librechat-mcp:0.3.0
    environment:
      # The service name on the shared network, NOT localhost — that is this
      # container's own loopback, where nothing is listening.
      LIBRECHAT_URL: http://librechat:3080
      LIBRECHAT_ADMIN_EMAIL: ${LIBRECHAT_ADMIN_EMAIL}
      LIBRECHAT_ADMIN_PASSWORD: ${LIBRECHAT_ADMIN_PASSWORD}
      MCP_PORT: "8496"
      # MANDATORY from v0.2.0. The server refuses to start without it, so omitting
      # this line does not give you an unauthenticated server — it gives you no
      # server. Minimum 16 characters.
      LIBRECHAT_MCP_API_TOKEN: ${LIBRECHAT_MCP_TOKEN}
    ports:
      - "127.0.0.1:8496:8496"
    restart: unless-stopped
```

### Upgrading from v0.1.x

**This is a paired change.** Add the token to your `.env` *before* pulling, or the
container will fail to start:

```bash
# 1. add LIBRECHAT_MCP_TOKEN=<32+ hex chars> to the stack .env (mode 600)
# 2. then, and only then:
docker compose pull && docker compose up -d librechat-mcp
```

`docker compose restart` will **not** pick up a new image, and pushing to `main` republishes
`:latest` without redeploying anything. A "fixed" service stays broken in that gap.

## PM2

```json
{
  "name": "librechat-mcp",
  "script": "/path/to/.venv/bin/librechat-mcp",
  "env_file": "/path/to/librechat-mcp.env",
  "//": "the env file must set LIBRECHAT_MCP_API_TOKEN — the process refuses to start without it",
  "restart_delay": 5000
}
```

## Connecting an MCP client

Point any MCP client that speaks streamable HTTP at `/mcp`, with the bearer token:

```yaml
- name: librechat-mcp
  url: http://127.0.0.1:8496/mcp
  transport: streamable-http
  headers:
    # Required from v0.2.0 — without it every call returns 401.
    Authorization: "Bearer ${LIBRECHAT_MCP_TOKEN}"
```
