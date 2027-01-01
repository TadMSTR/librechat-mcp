# Tools

22 tools in three groups. Every one returns a **dict**: see
[Every tool returns a dict](#every-tool-returns-a-dict).

## Agents

| Tool | Description | Key parameters |
|------|-------------|----------------|
| `list_agents` | List agents, following the pagination cursor by default | `search`, `limit`, `expand`, `follow_cursor` |
| `get_agent` | Fetch one agent | `agent_id`, `expanded` |
| `create_agent` | Create an agent — 28 writable fields | `provider`, `model` (required) + any writable field, `mcp_servers` |
| `update_agent` | Partial update; only supplied fields are sent | `agent_id` + any subset of the create fields |
| `delete_agent` | Delete an agent | `agent_id` |
| `ensure_agent` | **Idempotent create-or-update by name** | `name`, `spec`, `mcp_servers`, `create_missing` |
| `duplicate_agent` | Copy an agent, instructions and tools included | `agent_id` |
| `list_agent_versions` | An agent's saved versions, oldest first | `agent_id` |
| `revert_agent` | Restore a saved version | `agent_id`, `version_index` |

**agent_id** must match `^[a-zA-Z0-9_-]+$`. IDs come from `list_agents` or `create_agent`.

## Access control

| Tool | Description | Key parameters |
|------|-------------|----------------|
| `get_agent_permissions` | Who can use this agent | `agent_id` |
| `share_agent` | Grant or revoke access | `agent_id`, `grant`, `revoke`, `public_access_role_id` |
| `search_principals` | Find users/groups/roles to grant to | `query`, `limit` |
| `get_resource_access_roles` | Valid `accessRoleId` values for a resource type | `resource_type` |
| `get_effective_permissions` | What the calling account can actually do | `agent_id` (optional) |
| `get_role_permissions` | A role's full feature matrix | `role` |
| `set_role_permissions` | Change one permission type on a role | `role`, `permission_type`, `permissions` |

## Discovery and validation

| Tool | Description | Key parameters |
|------|-------------|----------------|
| `list_tools` | LibreChat's **built-in** tools | — |
| `list_mcp_tools` | MCP server tools, keyed by server | `server` |
| `list_mcp_servers` | Configured MCP servers with connection state | — |
| `list_models` | Model ids per provider, enabled providers only | `enabled_only` |
| `list_categories` | Agent-picker categories with counts | — |
| `validate_agent_spec` | Check a spec against live lookups before writing it | `provider`, `model`, `tools`, `mcp_servers`, `category` |

## Every tool returns a dict

List-shaped results are wrapped as `{"<plural>": [...], "count": N}`. This is not
cosmetic. FastMCP builds each tool's output schema from its return annotation and
refuses to serialise a bare list, so a `-> dict` tool returning one fails **on a
successful upstream response**. `list_tools` did exactly that and was 100% dead
through MCP for the whole of v0.2.0 while its unit test stayed green — that test
called the undecorated function and never crossed the boundary that breaks.

Four LibreChat endpoints return bare arrays: `/api/agents/tools`,
`/api/agents/categories`, `/api/agents/<id>/versions` and
`/api/permissions/agent/roles`. All four are wrapped here, and
`tests/test_mcp_layer.py` invokes every registered tool through the MCP layer to keep
it that way.

## Provisioning a fleet

`ensure_agent` is the declarative primitive: define each agent once and re-apply until
it stops changing anything.

```python
ensure_agent(
    name="Research",
    spec={
        "provider": "Mistral",  # a custom endpoint's `name:` verbatim
        "model": "mistral-small-latest",
        "instructions": "You research things and cite sources.",
        "category": "general",
        "memory_scope": "agent",  # isolate this agent's memories
    },
    mcp_servers=["searxng"],
)
# -> {"action": "created",   "agent_id": "agent_...", "changed": [...]}
# -> {"action": "unchanged", "agent_id": "agent_...", "changed": []}   on a re-run
```

`unchanged` means **no write was issued** — the current agent is fetched and diffed
first. That matters because LibreChat appends to `versions[]` on a real change and
`revert_agent` walks that list, so a reconciler that PATCHed unconditionally would
bury every meaningful revision under identical re-applications.

Then share it:

```python
principal = search_principals(query="Patrick")["results"][0]
share_agent(
    agent_id="agent_...",
    grant=[{"type": "user", "id": principal["id"], "accessRoleId": "agent_viewer"}],
)
```

Grants are named by `accessRoleId` (`get_resource_access_roles` lists them), never by a
bitmask. `grant` and `revoke` are separate arguments because omitting a principal does
**not** revoke it.

Two things to know before granting: Editor and Owner grantees can see the agent's
system instructions, files and tools, so sharing discloses configuration as well as
use; and an agent's memory partition is anchored to agent access, so revoking a share
can strand that user's memories for it.

## Usage examples

```
# List all agents
list_agents()

# Search for agents by name
list_agents(search="sysadmin", limit=5)

# Get agent details
get_agent(agent_id="abc123")

# Create an agent
create_agent(
  provider="anthropic",
  model="claude-sonnet-4-6",
  name="Research Assistant",
  instructions="You help with technical research.",
  tools=["web_search", "artifacts"]
)

# Update an agent's model
update_agent(agent_id="abc123", model="claude-opus-4-6")

# Delete an agent
delete_agent(agent_id="abc123")

# Discover available tool capabilities
list_tools()
```
