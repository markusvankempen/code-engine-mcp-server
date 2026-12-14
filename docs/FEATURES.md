<p align="center"><img src="https://github.com/markusvankempen/code-engine-mcp-server/raw/main/images/logo-128.png" alt="IBM Code Engine MCP logo" width="96" height="96"></p>

# Features and functions

What the **IBM Code Engine MCP server** (v1.8.0) and the **VS Code extension** (v1.10.2) can do. For setup see [SETUP_INSTRUCTIONS.md](SETUP_INSTRUCTIONS.md); for client configuration see [CLIENT_README.md](CLIENT_README.md); for the history of changes see the [CHANGELOG](../CHANGELOG.md).

## 1. Tools (116 in total)

| Area | Examples | Count |
|---|---|---|
| Local containers (Docker/Podman) | detect runtime, build, run, test, push images | 13 |
| IBM Container Registry | namespaces, images, pull secrets | 5 |
| Code Engine projects | list, create, get, delete, quotas | 7 |
| Applications | create, update, restart, logs, events, scale, delete | 14 |
| Builds | build configs, build runs, build-run logs | 10 |
| Jobs | create, run, resubmit, cancel, job-run events | 11 |
| Secrets and config maps | create, list, update, delete | 13 |
| Domain mappings and bindings | custom domains, service bindings | 9 |
| Utilities, IAM, workspace | status checks, token, file helper | 4 |
| Procedures (multi-step) | build + push + deploy in one call | 3 |
| Operator tools | server settings, users, API keys, tool controls, events | 27 |

The full list with arguments is in the [README](../README.md). Every tool returns structured results, a `next` hint for the AI, and clear, actionable errors.

## 2. Tool profiles and groups

Large tool lists cost AI tokens, so the server advertises a subset:

| Profile | Tools advertised | Use |
|---|---|---|
| `core` | ~23 | smallest set |
| `developer` | ~45 | **default** |
| `all` | 116 | everything |

Set with `MCP_TOOL_PROFILE` or the admin page. `MCP_ENABLED_GROUPS` picks groups explicitly. Tools that are not advertised can still be called, and `get_schema` returns the schema of any tool. Clients that support tool groups see 17 named groups instead of a flat list.

## 3. Security

- Auth modes: `off`, `write` (writes need credentials), `all`.
- Scopes: `read`, `write`, `pii`, `admin`.
- API keys (stored only as hashes) and local users (salted scrypt hashes). There is no default admin password.
- Per-tool controls: disable (gate), lock, change the required scope. Rate limit per caller.
- Listens on `127.0.0.1` by default, checks `Host` and `Origin`, limits request size.
- The audit log masks passwords, tokens and keys. Your IBM Cloud API key is never written to a config file by the extension.

## 4. Transports and endpoints

- `stdio` (default), Streamable HTTP at `/mcp`, legacy SSE at `/sse`.
- Server card at `/.well-known/mcp/server-card.json` (SEP-2127).
- Web desk: `/health`, `/tools` (try tools in the browser), `/test` (self check), `/help`, `/log`, `/admin`, `/clients/`.

## 5. Resources, prompts, skills, completions

- Resources: `ce://projects`, `ce://runtime`, `schema://tools`, per-project templates. Subscribe to get `notifications/resources/updated` after changes.
- Prompts: deploy a container, diagnose a failing app, review project costs.
- Skills (9): registry and images, application lifecycle, batch jobs, secrets and config maps, cost and quota optimization, teardown and cleanup, and more.
- Argument completion for project and app names.

## 6. Events and notifications

17 event types over SSE, polling (`events/poll`) or HTTPS webhooks, optional MQTT, timers, and long-running tasks you can resume.

## 7. Reliability

- Idempotency: send `idempotency_key` on create tools to make retries safe (24 h).
- Failure metadata: code, retry advice and correlation id.
- Arguments are validated before a tool runs; errors show example arguments.

## 8. Admin and settings

Everything on the admin page is also an MCP tool. Settings can be exported (never includes secrets) and imported after validation. The desk can be locked behind an admin sign-in (`MCP_UI_AUTH=1`).

## 9. VS Code extension

| Feature | What it does |
|---|---|
| Setup & Diagnostics | store your IBM Cloud API key in VS Code SecretStorage, run checks, ready-made prompts with Copy and Ask buttons |
| Code Engine Resource Tree | projects, apps, jobs, builds, secrets, config maps, registries; open, logs, events, restart, delete |
| MCP Inspector | browse and call tools, resources and prompts |
| Connection Setup | configure a local or remote server, test it, discover its server card, verify cloud access |
| Server Admin | manage a remote server's users, keys, profile and tool controls |
| Lab | deploy, check and remove sample apps; build from source on the same machine |
| Install MCP | writes `mcp.json` for VS Code, Cursor and Windsurf without storing secrets |
| MCP Web UI | starts the local desk and opens it in the browser |
| Activity dashboard | live view of tool calls (optional) |

The extension bundles the server, so it works without npm. Set `installMethod` to `npx` to use the published package instead.

## 10. Optional add-ons

- **Provenance**: signed receipts for tool calls and a receipt visualizer.
- **Activity logging**: JSONL events for the dashboard.
