# librechat-mcp documentation

librechat-mcp wraps the LibreChat REST API as an MCP server, so agents can create,
update, share and audit LibreChat agents without handling LibreChat's JWT login
themselves. The [README](../README.md) is the short version; these pages are the full one.

| Page | What's in it |
|---|---|
| [Tools](tools.md) | All 22 tools, the dict return convention, provisioning a fleet with `ensure_agent`, usage examples |
| [Configuration](configuration.md) | Every environment variable, how the server authenticates to LibreChat, and how clients authenticate to it |
| [Deployment](deployment.md) | Install from source, the Docker sidecar, upgrading from v0.1.x, PM2, connecting an MCP client |
| [Observability](observability.md) | Log events, stdout logging, OpenTelemetry |
| [Things that will bite you](troubleshooting.md) | LibreChat API behaviours that succeed and do not do what you asked |
