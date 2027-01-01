# Things that will bite you

Each of these was measured against a running LibreChat v0.8.8-rc2, and each is a case
where the API succeeds and does not do what you asked.

## `mcpServerNames` cannot be set — use `mcp_servers`

It is absent from LibreChat's `agentCreateSchema`/`agentUpdateSchema` and is *derived*
server-side from whichever `tools` entries carry the `_mcp_` delimiter:

```
tools=['search_mcp_searxng'], no mcpServerNames  ->  mcpServerNames: ['searxng']
mcpServerNames=['searxng'], no MCP tools         ->  mcpServerNames: []
```

So `create_agent(mcp_servers=['searxng'])` expands to that server's tool pluginKeys.
Passing `mcpServerNames` yourself returns 201 and changes nothing.

## Unknown tools are dropped silently on a 201

`filterAuthorizedTools` removes any tool key it does not recognise or authorise, and
the request still succeeds — so the agent is created *without* the capability it was
created for. `create_agent` and `update_agent` report this as `dropped_tools` plus a
`warning`; `validate_agent_spec` catches it beforehand.

## Fields LibreChat accepts and ignores

`isPublic`, `is_promoted`, `access_level` and `tool_kwargs` are not in the zod schemas,
so they are stripped silently on a 200/201. They are deliberately **not** exposed as
parameters. Use `share_agent` for sharing — the ACL surface is the layer that works.

## The ACL routes are keyed by the Mongo `_id`

`/api/permissions/*` does not take the public `agent_...` id, and mostly does not say
so:

| call | with the agent `id` | with `_id` |
|---|---|---|
| `GET /api/permissions/agent/<x>` | 200, `principals: []` | 200, the real principals |
| `GET .../effective` | `{permissionBits: 0}` | `{permissionBits: 15}` |
| `PUT /api/permissions/agent/<x>` | 400 `Invalid resource ID` | 200 |

The tools here take the public id and resolve `_id` internally. If you call the API
directly, note that two of those three answer with a confident wrong answer rather
than an error.

## Pagination: the response says `after`, the request wants `cursor`

The envelope reports the next cursor as `after`, but the handler reads
`req.query.cursor`. Sending it back as `after=` is an unknown parameter, so it is
ignored and every page is page one — with `has_more: true`, forever. `list_agents`
sends `cursor`, and additionally stops when a page yields no new ids.

## `list_agents` returns a projection

`_id`, `id`, `name`, `description`, `category`, `author`, `isPublic`, `is_promoted`,
`support_contact`, `owner_contact`, `isEditable`, `updatedAt`. There is **no** `model`,
`provider`, `tools` or `instructions`. Pass `expand=true` (an N+1 fan-out) when you
need something to diff a spec against.

## List and dict fields replace, they do not merge

`update_agent(tools=['calculator'])` on an agent with three tools leaves it with one.
Read the current list with `get_agent` and post the union.

## `memory_scope` and `skills_scope` are different vocabularies

`memory_scope` is `'user' | 'agent'` — **not** a boolean. `'agent'` is the Agent
Builder's "Keep memories separate for this agent". `skills_scope` is
`'all' | 'selected' | 'none'`. Confusing the two gets a 400.
