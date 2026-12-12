# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.8.0] - 2026-12-12

### Added
- **Admin tools for everything the desk can do over MCP** — eight new operator tools, all needing an admin credential: `get_tool_controls` (every tool with its group, default and effective scope, gate, lock and whether the profile advertises it), `set_tool_scope` (`default`, `read`, `write`, `pii`, `admin`), `set_tool_lock`, `set_tool_profile` (profile and groups), `set_rate_limit`, `set_audit_mode`, `set_log_level` and `update_user` (scopes or password). `get_settings` now also returns `toolProfile` and `logLevel`. `describe_server` stays open and cannot be gated, locked or re-scoped. 116 tools in total; `npm run test:ops` has 33 new checks (101 in total).
- **`resources.subscribe`** — `initialize` now advertises `"resources": { "listChanged": true, "subscribe": true }`. `resources/subscribe` and `resources/unsubscribe` validate the URI (`ce://projects`, `ce://runtime`, `schema://tools`, `ce://projects/{project}`, `ce://projects/{project}/apps`, `skill://…`), track subscriptions per session (stdio, Streamable HTTP with `Mcp-Session-Id`, legacy SSE; max 100 per session) and the server pushes `notifications/resources/updated { uri }` over the session's stream when a successful write tool changes the resource (for example `ce_create_application` → `ce://projects/{project}/apps`). Subscriptions need a session and read access.
- **`completions`** — `initialize` now advertises `"completions": {}` and `completion/complete` answers for `ref/prompt` (`project`, `app_name`) and `ref/resource` (`project`, skill `name`) with `{ completion: { values, total, hasMore } }`: prefix match, at most 100 values, `app_name` resolved from `context.arguments.project`. Unknown refs or arguments return `-32602` listing the valid ones. File paths (`context_path`) are never enumerated.
- **Logo** — the cloud-and-brackets glyph is now available as `images/logo.svg`, `logo.png` (512 px) and `logo-128.png`, and is used in the READMEs, docs, the extension (marketplace icon, panel tabs, webview headers) and the desk icon.

### Changed
- **Lab sample list trimmed** — removed `hello-world-v2`, `markus-app` and `markus-app-v2` from the Lab catalog (admin desk Samples tab and the extension's Lab Samples tab). Apps already deployed under those names are untouched.
- **Default tool profile is now `developer`** — `tools/list` advertises the ~45-tool developer set unless `MCP_TOOL_PROFILE` is set to `core` or `all` (or the admin desk/`set_tool_profile` changes it). Unknown values fall back to `developer`. Every other tool stays callable and can be inspected with `get_schema`.
- **Server card names the tool profile** — `_meta["io.github.markusvankempen/code-engine-mcp-server"].toolProfile` carries `active` and `available` (`core`, `developer`, `all`). It never lists tool names, so the card still follows SEP-2127.
- **VS Code extension 1.10.2 — Lab Samples** — new "Create namespace" button (creates the ICR namespace before the first build), a notice that explains why "Build from source" is or isn't available (remote connection, no bundled source, or the buildable samples), skipped samples listed after a build, and clearer buttons (borders, grouped "Registry settings" and "Actions" boxes, full-width status and error banners).
- **VS Code extension — Quick Start** — prompts no longer contain project or app names; they ask the assistant to list projects/apps and ask which to use. Every prompt has a **Copy** button next to **Ask AI Assistant**, and Ask falls back to the clipboard when the IDE cannot open the chat. `examples/<sample>` paths in prompts are rewritten to the sample bundled with the extension. A visible **Star Trek splash** card was added.
- **VS Code extension — Build from source on localhost** — a remote server whose URL is `localhost`, `127.x.x.x` or `[::1]` can now build the bundled samples, because it runs on the same machine. Other remote servers still cannot.
- **VS Code extension — bundled server is refreshed on every package** — new `npm run sync-server` (run by `package` and `publish:vsce`) copies the current build, `docs/*.md`, `package.json` and `server.json` into `vscode-extension/server/` and installs its production dependencies. Fixes the sidebar "Setup Guide" / "Client Guide" links ("SETUP_INSTRUCTIONS.md cannot be found") and the bundled server still reporting 1.5.0.
- **Server card now follows SEP-2127** — `/.well-known/mcp/server-card.json` and `/mcp/server-card` return `$schema`, a reverse-DNS `name` (`io.github.markusvankempen/code-engine-mcp-server`), `title`, a description of at most 100 characters, `websiteUrl`, `repository`, `icons` and `remotes` (streamable HTTP and SSE with an optional `Authorization` header and supported protocol versions). Author, license and desk links moved under a namespaced `_meta` key. Removed the non-standard `endpoints`, `capabilities` and `protocolVersion` fields (capabilities are negotiated at runtime). URLs use `https` behind a TLS-terminating proxy (`X-Forwarded-Proto`), and the card is cacheable for 5 minutes.

## [1.7.1] - 2026-12-11

### Added
- **Tool Profiles & IDE Optimization** — Configurable tool filtering via `MCP_TOOL_PROFILE` (`core` ~23 tools, `developer` ~45 tools, `all` 108 tools) and `MCP_ENABLED_GROUPS` to reduce prompt token overhead by up to 22,000 tokens per turn in Cursor, VS Code, and Claude Desktop.
- **Admin Desk Profile & Logging UI** — Live controls on `/admin` to toggle active tool profiles, custom group filters, and server logging severity levels (`debug`, `info`, `notice`, `warning`, `error`, `critical`).
- **Expanded SEP-2640 Skills (9 Skills)** — Added skills for `manage-container-registry-and-images`, `teardown-and-cleanup-resources`, `manage-application-lifecycle`, `run-batch-job`, `configure-secrets-and-configmaps`, and `cost-and-quota-optimization`.
- **MCP Inspector & Protocol Methods** — Added complete JSON-RPC protocol support for `logging/setLevel`, `resources/subscribe`, `resources/unsubscribe`, `completion/complete`, and `ping`.
- **Test Suite** — Added `npm run test:profiles` verifying tool profile scoping and group whitelisting (209 automated checks in total).

## [1.6.0] - 2026-12-11

Ported from the MCP reference server (see `internal/MCP-REFERENCE-PORTING-GUIDE.md`). Existing tools, arguments, and stdio configuration are unchanged.

### Added

- Web Desk uses the reference theme (Project, Light, Dark) on every page, including `/clients/`, with the Code Engine logo from the VS Code extension sidebar icon.
- Admin tabs: Users (create, change password and roles, delete), API keys, Tool gates (grouped, per-tool scope override, lock, disable, filter), Events (choose announced types, timers, log line, live stream), Samples (generate traffic, stop server).
- Log page tabs: Counters, Errors (expandable detail), Trace, Audit trail, each with a filter.
- **Transports** — streamable HTTP (`/mcp`), legacy SSE (`/sse`, `/message`), server card at `/.well-known/mcp/server-card.json`, selected with `MCP_TRANSPORT`. Loopback bind by default, `Host` and `Origin` validation, 1 MB body limit.
- **Tool metadata** — `annotations` and `outputSchema` on every tool, `structuredContent` with a `next` hint on every result.
- **Groups** (`groups/list`, `groups/get`) — 17 groups; clients that negotiate the extension see only `describe_server` and `get_schema` in `tools/list`.
- **Resources, prompts, skills** — `ce://projects`, `ce://runtime`, `schema://tools`, project templates, three prompts, three skills.
- **Tool failure metadata** (`io.modelcontextprotocol/toolFailure`) with class, code, correlation id, and retry guidance. HTTP 404 maps to `resource_not_found`, 409 to `conflict`.
- **Auth** — modes `off`/`write`/`all`, scopes `read`/`write`/`admin`, API keys, local users, per-tool gates and locks, call trace, rate limit. Admin tools always need an admin credential. No default admin password.
- **Operator tools** — `describe_server`, `get_schema`, `get_settings`, `update_settings`, `list_users`, `create_user`, `delete_user`, `list_api_keys`, `issue_api_key`, `revoke_api_key`, `set_auth_mode`, `set_tool_gate`, `generate_traffic`, `push_log`, `start_timer`, `push_timer`, `stop_timer`, `set_events`, `set_mqtt` (108 tools in total).
- **Idempotency** — optional `idempotency_key` on `ce_create_*` and `icr_create_namespace`.
- **Events, tasks, MQTT** — `events/*`, `tasks/*`, webhook and MQTT publishing.
- **Web Desk** — `/health`, `/tools`, `/test`, `/help`, `/admin`, `/log`, and a client hub at `/clients/`.
- **Tests** — `npm run test:tools` and `npm run test:idempotency` (local fixture through `CODE_ENGINE_BASE_URL`, loopback only).

- **Desk polish** — Dark is the default theme. The Tools page has a **Try** button per tool (editable JSON arguments, confirmation for destructive tools, result card; needs sign-in) and shows groups, extension (SEP) status, prompts, resources, templates and skills.
- **Extensions switchboard** (Admin → Extensions) — turn groups, server card, skills, TTL caching and tasks on or off; a switched-off extension answers `-32601` (card: 404) and leaves the negotiated capabilities.
- **Lock the desk** (Admin → Security, or `MCP_UI_AUTH=1`) — every desk page except Sign in needs an admin session; `/health?format=json`, assets and `/mcp` stay open.
- **Config** (Admin → Config) — export settings (no secrets), import settings (validated before anything changes), export logs. New routes `/admin/settings/export`, `/admin/settings/import`, `/admin/log/export`.
- **Data lab** (Admin → Samples) — load projects, then deploy, check or remove selected `examples/apps` as Code Engine applications using the public hello-world image. Names come only from the example list and an optional prefix.
- `/test` runs a live self check (`/test?format=json` for scripts). `/help` documents every feature, endpoint, tab and environment variable.
- **Expressive errors** — every failure says what happened, which argument, credential or setting is involved, and which tool or page fixes it (`next`, `failure_code`, `retry_after_seconds`). Arguments are checked against the tool's schema before it runs (missing, wrong type, bad enum, out of range, non-whole integer) with example arguments. Unknown tools, groups, event types, tasks, resources, prompts, skills and methods list the valid names. IBM Cloud 400/401/403/404/409/422/429/5xx, a missing `IBMCLOUD_API_KEY`, a missing or stopped Docker/Podman (`dependency_missing`) and network errors each get their own explanation. Code in `src/explain.ts` and `src/suggest.ts`.
- **Test strips** (as in the reference server), all against a fake IBM Cloud and the built server, loopback only:
  - `npm run test:protocol` (about 40 checks) — initialize, `tools/list` flat and grouped, groups, resources, prompts, skills, TTL metadata, server card, pages.
  - `npm run test:ops` (about 60) — operator tools: who may call them, users, API keys, auth modes, tool gates, settings without secrets, MQTT validation.
  - `npm run test:events` (about 55) — event stream, `push_log`, timers, `events/poll` cursors, webhook validation, tasks.
  - `npm run test:errors` (about 190) — denials, argument validation, IBM Cloud failure matrix, missing key and runtime, protocol and HTTP errors, and a sweep of every tool called with no arguments.
  - `npm run test:desk` (about 195) — every desk page, form, export/import, lock, extension switch, Try call, lab deploy. `npm run dev:desk` starts the same fixture for manual testing. `npm run test:all` runs every suite. Shared helpers in `scripts/lib/fixture.mjs` and `scripts/lib/harness.mjs`.

### Fixed
- `icr_list_*` tools were classified as write scope; they are read scope and belong to `registry-read`.
- A project lookup no longer reports "not found in any region" when a region answered 401, 403, 5xx or failed on the network; it reports that cause. `ce_list_projects` throws the cause when every region fails and adds `warnings` for partial failures.
- IAM token failures (400/401/403) are reported as an invalid or unauthorised API key, with the fix.
- `set_events` fails on unknown event types (naming them and listing valid ones); `types:"*"` announces every type.

### Changed
- Local operator passwords need at least 8 characters and are stored as salted scrypt hashes (were unsalted SHA-256).
- `src/index.ts` is now the entry point; the 89 domain tools moved unchanged to `src/legacy-tools.ts`.
- Tools called without an `arguments` object now run with `{}` instead of failing with "Missing arguments".
- `sync-versions.mjs` updates `src/version.ts`.
- Added `zod` ^4.6.7 as an explicit dependency and raised `@modelcontextprotocol/sdk` to ^1.32.2. `npm audit --omit=dev` reports no vulnerabilities.

### Not changed
- The bundled VS Code extension server (`vscode-extension/server`) still ships 1.5.0 until it is rebuilt.

## [1.5.0] - 2026-07-04

### Added

- **Code Engine Resource Tree** — a native VS Code tree in the IBM Code Engine sidebar that lists your projects and, under each, its applications, jobs, builds, secrets, and config maps. Apps show a live status dot (green = ready, yellow = pending) and open in the browser on click.
  - Inline / context-menu actions: **App** (Open in Browser, View Logs, View Events, Restart, Delete); **Build** (View Build, Delete); **Job / Secret / Config Map** (Delete).
  - Title-bar **Refresh** button re-loads the whole tree; the tree also auto-refreshes when the API key changes.
- **Activity sidebar view** — the MCP Activity Dashboard is now available as a persistent webview in the sidebar (in addition to the Command Palette panel).
- **"Code Engine Resource Tree" launcher** — a button in Setup & Diagnostics and a Quick Menu entry that reveal/focus the tree view.

### Changed
- **Tree data loading** — projects and per-project resources load in the background with a cache-first pattern (spinner while loading, clear error/empty states), so the tree renders instantly instead of blocking on server spawns.
- **Bundled extension server** — refreshed to 1.5.0 with all 89 tools, including the Batch D operational tools (`ce_get_app_events`, `ce_get_build_run_events`, `ce_get_job_run_events`, `ce_get_build_run_logs`, `ce_restart_application`, `ce_resubmit_job_run`, `ce_cancel_job_run`, `ce_get_project_quotas`).
- **Documentation** — current-release badges and readme callouts updated to v1.5.0 across main README and extension README.

## [1.4.2] - 2026-07-02

### Fixed
- **Extension readme GitHub links** — absolute `main` branch URLs for provenance addon and changelog (Marketplace was resolving relative paths to 404s like `/tree/provenance-addon`).
- **Extension VSIX readme** — packaged readme matches release version and feature list.

### Changed
- **Documentation** — current-release badges and readme callouts updated to v1.4.2.

## [1.4.1] - 2026-07-02

### Fixed
- **Extension VSIX readme** — rebuilt package so marketplace readme matches v1.4.1 (was stale v1.3.0 text in the 1.4.0 VSIX).
- **Extension readme GitHub links** — replaced relative paths (`../provenance-addon/`, `../../CHANGELOG.md`) with absolute `main` branch URLs; Marketplace was resolving them to 404s like `/tree/provenance-addon`.
- **`.env` parsing** — document and enforce quoted values for `MCP_ACTIVITY_CHAT_LABEL` and other labels with spaces (fixes `mise` dotenv errors).

### Changed
- **Documentation** — current-release badges and readme callouts updated to v1.4.1 across main README, extension README, examples, and workspace hub.

## [1.4.0] - 2026-07-02

### Added
- **MCP Activity Dashboard** — live timeline of MCP tool calls with session grouping, idle-gap visualization, deploy outcome highlights, and optional HTTP smoke-test labels (`dashboard/`; `npm run dashboard`).
- **MCP activity logging** — when `MCP_ACTIVITY_ENABLED=true`, tool start/finish events append to `dashboard/activity/live/events.jsonl` with input summaries, pipeline sub-steps, and result highlights.
- **VS Code Activity Dashboard command** — `IBM Code Engine MCP: Open MCP Activity Dashboard` with live file-watch refresh (`codeEngineMcp.activityLiveRefresh`).
- **Deployments tab** — inventory and actions (get details, redeploy, delete) from the activity dashboard via MCP tools.

### Fixed
- **Activity logging from scripts** — `dashboard/mcp-client.mjs` now defaults `MCP_ACTIVITY_ENABLED=true` so dashboard API calls and deploy scripts emit events without extra env wiring.
- **Clear-view UX** — dashboard shows a banner when the view is filtered and offers **Show all activity** to restore older sessions.

### Changed
- **Provenance visualizer** — improved timeline UX, clearer post-clear state, and expanded chat-command docs.
- **`.env.example`** — documents optional `MCP_ACTIVITY_*` variables alongside provenance settings.
- **Bundled extension server** — synced to 1.4.0 with activity logger, dashboard support, and provenance modules.
- **Documentation** — README, extension README, setup guide, example walkthroughs, and deploy skill updated for v1.4.0 Activity Dashboard.

## [1.3.0] - 2026-07-02

### Added
- **Optional provenance hooks** — when `PROVENANCE_ENABLED=true`, MCP tools emit signed receipts to `provenance-addon/receipts/live/` (`write_or_modify_file`, `proc_build_push_deploy` Dockerfile validation and deploy steps).
- **`write_or_modify_file` tool** — create or update workspace files with optional provenance receipt on completion.
- **VS Code Receipt Visualizer** — command `IBM Code Engine MCP: Open Optional Receipt Visualizer` loads receipts from `provenance-addon/receipts/live/`; optional live refresh via `codeEngineMcp.provenanceLiveRefresh` or in-panel toggle.
- **Provenance test lab & docs** — `PROVENANCE-CHAT-COMMANDS.md`, E2E flow doc, `serve-visualizer.mjs` for browser polling, CI manifest verify (`interop:ci`, `test-lab:verify`).
- **Example deploy walkthroughs** — `startrek-splash` and `starwars-splash` READMEs document MCP-only deploy flows with provenance at end.

### Fixed
- **`proc_build_push_deploy` ICR push** — login to IBM Container Registry (`podman/docker login`) before push, fixing `UNAUTHORIZED` failures.
- **`proc_build_push_deploy` provenance** — deploy success and failure paths now return `provenance_receipts` in the JSON response.

### Changed
- **Provenance documented as optional addon** — moved to end of main and example READMEs; not part of core MCP feature list.
- **Bundled extension server** — synced to 1.3.0 with provenance modules and ICR login fix.
- **Unified versioning** — `code-engine-mcp-server` (npm) and `code-engine-mcp` (VS Code extension) now share the same semver; use `npm run sync-version` before release.

## [1.2.0] - 2026-06-10

### Changed
- **License: ISC/MIT → Apache License 2.0** — all package manifests (`package.json`, `vscode-extension/package.json`, `vscode-extension/server/package.json`), `LICENSE` files, README badges, and npm/MCP Registry fields updated.
- **npm keywords expanded: 15 → 50** — aligned with GitHub Topics, VS Code Marketplace keywords, and README search terms to improve discovery across GitHub, npmjs.com, and the MCP Registry.
- **VS Code extension keywords expanded: 15 → 44** — covers all AI client names (Cursor, Copilot, Claude, Cline, Bob), domain terms, and use-case phrases for better Marketplace search ranking.
- **README SEO** — added 3-line HTML SEO comment (title · Keywords · Also phrases), visible search terms line after pitch, and Topics & keywords footer to both the MCP server README and workspace hub README.
- **`server.json` description** — rewritten to be keyword-rich and action-oriented within the MCP Registry 100-char limit.
- **GitHub repository** — description, homepage URL, and 20 GitHub Topics updated to fill all available topic slots.

## [1.1.0] - 2026-05-11

### Changed
- **Tool reduction: 109 → 67 tools** — removed six unused feature groups to reduce AI context overhead and improve signal-to-noise ratio:
  - **CE-native Builds** (10 tools): `ce_list_builds`, `ce_create_build`, `ce_get_build`, `ce_delete_build`, `ce_update_build`, `ce_create_build_run`, `ce_list_build_runs`, `ce_get_build_run`, `ce_wait_for_build_run`, `ce_validate_dockerfile`
  - **CE Functions** (6 tools): `ce_list_function_runtimes`, `ce_list_functions`, `ce_get_function`, `ce_create_function`, `ce_update_function`, `ce_delete_function`
  - **CE Fleets** (9 tools): `ce_list_fleets`, `ce_create_fleet`, `ce_get_fleet`, `ce_delete_fleet`, `ce_cancel_fleet`, `ce_list_fleet_tasks`, `ce_list_fleet_workers`, `ce_get_fleet_task`, `ce_get_fleet_worker`
  - **CE Subnet Pools** (4 tools): `ce_list_subnet_pools`, `ce_create_subnet_pool`, `ce_get_subnet_pool`, `ce_delete_subnet_pool`
  - **CE Persistent Data Stores** (4 tools): `ce_list_persistent_data_stores`, `ce_get_persistent_data_store`, `ce_create_persistent_data_store`, `ce_delete_persistent_data_store`
  - **CE Allowed Outbound Destinations** (5 tools): `ce_list_allowed_outbound_destinations`, `ce_get_allowed_outbound_destination`, `ce_create_allowed_outbound_destination`, `ce_update_allowed_outbound_destination`, `ce_delete_allowed_outbound_destination`
  - **proc_build_run_and_deploy** (1 tool): superseded by `proc_build_push_deploy`
  - All removed tools are preserved in `src/index.ts.bak` for restore if needed.

## [1.0.7] - 2026-05-10

### Security
- **Eliminated shell access** — removed `child_process.exec` entirely. All subprocess invocations now use `execFile` (does not invoke `/bin/sh`) or `spawn` with a stdin pipe for registry login. This closes command injection risk across every container tool when arguments contain shell metacharacters.
- **Input validation helpers** — added allowlist validators run before every subprocess call:
  - `validateRuntime` — only `docker` or `podman` accepted
  - `validateImageName` — `[a-zA-Z0-9._\-/:@]` only (covers digest refs and tags)
  - `validateContainerId` — alphanumeric/`_.-` only, prevents container ID injection
  - `validatePortMapping` — enforces `hostPort:containerPort` numeric format
  - `validateEnvKey` — POSIX identifier rules (`[a-zA-Z_][a-zA-Z0-9_]*`)
  - `validateRegistryHost` — hostname + optional port only
- **Registry login** — replaced `echo "${password}" | docker login` (shell string interpolation) with `spawn()` writing the credential directly to process stdin, preventing injection via API key content.

### Added
- **`ce_refresh_icr_pull_secret`** — refresh an ICR registry pull secret in Code Engine using the current API key, without requiring the `ibmcloud` CLI. Resolves `no_revision_ready` / `reason: unknown` deploy failures caused by stale or expired secrets.
- **`proc_build_push_deploy` step 4.5** — automatically refreshes the ICR pull secret before the app deploy step, preventing stale-credential failures without any manual intervention.
- **`.env.example`** — template documenting `IBMCLOUD_API_KEY` and all optional env vars (`IBMCLOUD_REGION`, `CONTAINER_RUNTIME`, `DEBUG`) with usage guidance.
- **`docs/SETUP_INSTRUCTIONS.md`** — fully rewritten: three API key storage options (shell env var, VS Code input variable, inline), step-by-step setup for five MCP clients (VS Code extension, VS Code manual, Claude Desktop, Cline, Cursor), verification steps and security checklist.
- **`docs/MCP_INSPECTOR_TROUBLESHOOTING.md`** — new `no_revision_ready` / `reason: unknown` section: Cause A (stale ICR pull secret, fix with `ce_refresh_icr_pull_secret`) and Cause B (Alpine BusyBox `sed` `\s*` vs `[[:space:]]*`).
- **37 new IBM Code Engine API tools** bringing total coverage to 95 tools:
  - **App Revisions** (`ce_list_app_revisions`, `ce_get_app_revision`, `ce_delete_app_revision`) — manage deployed revision history
  - **Update operations** (`ce_update_job`, `ce_update_build`, `ce_update_config_map`, `ce_update_domain_mapping`) — PATCH support for previously create-only resources
  - **Functions** (`ce_list_function_runtimes`, `ce_list_functions`, `ce_get_function`, `ce_create_function`, `ce_update_function`, `ce_delete_function`) — full CRUD for serverless functions
  - **Service Bindings** (`ce_list_bindings`, `ce_create_binding`, `ce_get_binding`, `ce_delete_binding`) — connect IBM Cloud services to apps/jobs/functions
  - **Project extras** (`ce_get_project_status`, `ce_list_egress_ips`) — project readiness and egress IP allowlisting
  - **Allowed Outbound Destinations** (`ce_list_allowed_outbound_destinations`, `ce_create_allowed_outbound_destination`, `ce_get_allowed_outbound_destination`, `ce_update_allowed_outbound_destination`, `ce_delete_allowed_outbound_destination`) — CIDR/FQDN egress rules
  - **Persistent Data Stores** (`ce_list_persistent_data_stores`, `ce_create_persistent_data_store`, `ce_get_persistent_data_store`, `ce_delete_persistent_data_store`) — COS bucket bindings
  - **Fleets** (`ce_list_fleets`, `ce_create_fleet`, `ce_get_fleet`, `ce_delete_fleet`, `ce_cancel_fleet`) — fleet lifecycle management
  - **Fleet Tasks** (`ce_list_fleet_tasks`, `ce_get_fleet_task`) — inspect tasks within a fleet
  - **Fleet Workers** (`ce_list_fleet_workers`, `ce_get_fleet_worker`) — inspect workers within a fleet
  - **Subnet Pools** (`ce_list_subnet_pools`, `ce_create_subnet_pool`, `ce_get_subnet_pool`, `ce_delete_subnet_pool`) — subnet pool management

### Changed
- **README** — added VS Code Marketplace, Open VSX, and npm registry badges; new "Install & Registry Links" section; API key guidance restructured as Path A (VS Code extension) and Path B (manual MCP config) with three storage options; `ce_refresh_icr_pull_secret` added to features list; tool count updated to 95.
- **`proc_build_push_deploy` `build_output`** — build and push output now includes combined stdout + stderr from `execFile` (was `exec`); build summary still shows last 20 lines.

## [1.0.6] - 2026-05-09

### Added
- **`ce_get_app_logs`** — rewritten to use the Kubernetes API proxy (`https://proxy.{region}.codeengine.cloud.ibm.com`) instead of the CE REST API, matching the mechanism used by `ibmcloud ce app logs`. Resolves 403 errors from the previous implementation.
  - New `tail_lines` parameter (default 100) to control log output length
  - `instance_name` is now optional; when omitted, logs are fetched for all running pods
  - Pod discovery uses `labelSelector=serving.knative.dev/service={app_name}` against the Kubernetes pods API
- **MCP Inspector troubleshooting guide** — `docs/MCP_INSPECTOR_TROUBLESHOOTING.md` with step-by-step instructions, screenshots, common error table, and JSON-RPC handshake explanation
- **`docs/images/`** — screenshots of the MCP Inspector connected to the local server via STDIO (setup, connected, tool result)
- **`examples/mcp-server-supergateway/`** — added "Verifying with the MCP Inspector" section to README with screenshots of the live Code Engine SSE endpoint

### Fixed
- `ce_get_app_logs` no longer returns 403; IAM Bearer token is accepted directly by the Kubernetes proxy without OIDC exchange or kubeconfig

## [1.0.3] - 2026-05-08

### Added
- **`ce_validate_dockerfile`** — new tool that checks a Dockerfile for IBM Code Engine compatibility before building:
  - Architecture: detects wrong `--platform` values (must be `linux/amd64`)
  - Port: verifies `EXPOSE` matches the configured app port (default 8080); errors on port 80
  - nginx sed patterns: flags fragile exact-whitespace `listen  80;` patterns that silently fail on `nginx:alpine`; recommends `[[:space:]]*` form
  - Base image: warns on ARM-specific images and untagged `latest`
  - Security: warns when no non-root `USER` is set
  - Runtime: warns on missing `CMD`/`ENTRYPOINT`
- **`proc_build_push_deploy`** — now runs Dockerfile pre-flight validation (architecture, port, nginx sed) before building; aborts with clear error messages if errors are found
- **Build/deploy progress visibility** across all long-running operations:
  - `ce_wait_for_app_ready` — returns `poll_history: [{elapsed_s, status, reason, revision}]` showing every status transition
  - `ce_wait_for_build_run` — returns `poll_history: [{elapsed_s, status, reason}]` (only logs on status change to keep output compact)
  - `proc_build_push_deploy` — captures full `podman`/`docker` build and push output (stdout + stderr combined) in `steps[]`; returns `poll_history` in final result
  - `proc_build_run_and_deploy` — returns `build_poll_history` and `app_poll_history` with inline timing summary in steps
- **`build_container_image`** — renamed `error` field to `build_output` (combined stdout + stderr); container runtimes write build progress to stderr so the old label was misleading
- **`resolveProjectId()`** — accepts project name or UUID; searches all CE regions by name (case-insensitive); errors clearly on 0 or multiple matches
- **`icr_create_namespace`** — create a new ICR namespace via REST API
- **`iam_get_token_info`** — inspect current IAM token: account ID, expiry, validity, scopes
- **`ce_update_secret`** — PATCH an existing secret in-place (fetches `entity_tag` automatically)
- **`ce_renew_tls_secret_from_pem`** — patch an existing TLS secret from updated PEM files without disrupting domain mappings
- **`ce_wait_for_app_ready`** — poll app status until `ready`/`failed`/timeout
- **`ce_wait_for_build_run`** — poll build run until `succeeded`/`failed`/timeout
- **`proc_build_push_deploy`** — full container pipeline: auto-detect runtime → build `linux/amd64` → push to ICR → create/update CE app → wait → return URL. Accepts project name or ID; derives ICR image path from namespace + app name + tag
- **`proc_setup_custom_domain`** — read PEM files → create TLS secret → create domain mapping → return CNAME target
- **`proc_build_run_and_deploy`** — start CE source build run → wait → create/update app → wait → return URL
- **Examples** — added `examples/developer-splash/` (dark-mode nginx profile card) with Dockerfile, HTML, and README; fixed `examples/starwars-splash/Dockerfile` to use portable `[[:space:]]*` sed pattern

### Changed
- `proc_build_push_deploy`, `proc_setup_custom_domain`, `proc_build_run_and_deploy` now accept `project_id_or_name` (name or UUID) instead of requiring a project UUID
- README procedures table updated with current parameter names and `poll_history` output notes
- README `build_container_image` response example updated to show `build_output` field

### Fixed
- nginx:alpine Dockerfiles: changed `sed 's/listen  80;...'` (exact spaces, silently fails) to `sed 's/listen[[:space:]]*80;...'` (POSIX, matches any whitespace) in both `examples/starwars-splash/Dockerfile` and `examples/developer-splash/Dockerfile`

## [1.0.0] - 2026-05-08

### Added
- Initial public release of `code-engine-mcp-server`.
- MCP server support for IBM Code Engine and Docker/Podman workflows.
- Core tools for projects, applications, builds, build runs, jobs, secrets, and config maps.


