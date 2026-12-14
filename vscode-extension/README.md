<p align="center"><img src="https://github.com/markusvankempen/code-engine-mcp-server/raw/main/images/logo.png" alt="IBM Code Engine MCP logo" width="128" height="128"></p>

# IBM Code Engine MCP — VS Code Extension

> **Extension v1.10.2** bundles **`code-engine-mcp-server` v1.8.0**. The extension and the server are versioned independently, so their numbers differ. Highlights: **Code Engine Resource Tree** in the sidebar, **MCP Inspector**, **Connection Setup** (local and remote servers), **Server Admin** (remote), **Lab** (deploy sample apps), **MCP Web UI**, **Install MCP** for VS Code, Cursor and Windsurf, and the `developer` tool profile as the server default. See the [server changelog](https://github.com/markusvankempen/code-engine-mcp-server/blob/main/CHANGELOG.md) for details.
>
> If the status bar or `describe_server` still reports an older server version (for example 1.5.0), run **Install MCP** again, or restart the MCP server from the extension so the bundled 1.8.0 copy is used. If you set **`installMethod`** to `npx`, the version comes from npm. The 1.8.0 package must be published before `npx` can fetch it.

Deploy containerised apps to **IBM Code Engine** using natural language. This extension wires up the `code-engine-mcp-server` as an [MCP](https://modelcontextprotocol.io) server so any AI assistant running in your IDE (GitHub Copilot, Cline, Cursor, etc.) can build images, push them to IBM Container Registry, and deploy apps — all from a chat prompt.

[![VS Code Marketplace](https://img.shields.io/badge/VS%20Code-Marketplace-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=MarkusvanKempen.code-engine-mcp)
[![Open VSX](https://img.shields.io/badge/Open%20VSX-Registry-C160EF?logo=eclipseide&logoColor=white)](https://open-vsx.org/extension/markusvankempen/code-engine-mcp)
[![npm](https://img.shields.io/npm/v/code-engine-mcp-server.svg?label=npm)](https://www.npmjs.com/package/code-engine-mcp-server)
[![Release](https://img.shields.io/badge/extension-v1.10.2-blue)](https://github.com/markusvankempen/code-engine-mcp-server/blob/main/CHANGELOG.md)
[![Server](https://img.shields.io/badge/server-v1.8.0-blue)](https://github.com/markusvankempen/code-engine-mcp-server/blob/main/CHANGELOG.md#180---2026-12-12)

---

## What can it do?

Once configured, you can talk to your AI assistant and say things like:

> *"List all my Code Engine projects and show me all the running apps in each project."*

> *"Build my app for linux/amd64, push it to my ICR namespace, and deploy it to my Code Engine project. If I don't have a pull secret, create one using my API key first."*

> *"Deploy the developer-splash image to my Code Engine project. Check if I have a registry pull secret first, and create one if needed."*

The assistant calls the MCP tools behind the scenes — no CLI commands to remember.

### Code Engine Resource Tree

The **IBM Code Engine** sidebar now includes a native **Code Engine Resource Tree**:

- Browse your **projects** and expand each to see its **applications, jobs, builds, secrets, and config maps**.
- Apps show a status dot (🟢 ready / 🟡 pending); click an app to open its URL in the browser.
- Right-click (or use the inline icons) for quick actions:
  - **App** — Open in Browser, View Logs, View Events, Restart, Delete
  - **Build** — View Build, Delete
  - **Job / Secret / Config Map** — Delete
- Use the **Refresh** button in the tree title bar to reload; the tree also refreshes automatically when you change your API key.

You can reveal the tree from **Setup & Diagnostics → Code Engine Resource Tree**, or via **IBM Code Engine MCP: Show Quick Menu → Open Code Engine Resource Tree**.

### Watch it live (v1.4.0)

Open **IBM Code Engine MCP: Open MCP Activity Dashboard** from the Command Palette to see tool calls as they happen — session timeline, deploy outcomes, live URLs, and a **Deployments** tab to manage apps already on Code Engine.

---

## Prerequisites

- **VS Code 1.101+** with an AI assistant that supports MCP (GitHub Copilot Chat, Cline, etc.)
- **Node.js** on your system PATH
- A valid **IBM Cloud API key** — get one at [cloud.ibm.com/iam/apikeys](https://cloud.ibm.com/iam/apikeys)

---

## Getting started

### 1. Install the extension

| IDE / Platform | Install |
|---|---|
| **VS Code** | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=MarkusvanKempen.code-engine-mcp) |
| **Cursor / Theia / Gitpod / Codium** | [Open VSX Registry](https://open-vsx.org/extension/markusvankempen/code-engine-mcp) |
| **Local VSIX** | **Command Palette** → **Extensions: Install from VSIX…** |

### 2. Enter your API key

Open the **IBM Code Engine MCP** sidebar panel (cloud icon in the Activity Bar).

- Paste your IBM Cloud API key and click **Save**
- The key is stored in VS Code global settings — never in plaintext in a file

### 3. Configure the MCP server

Click **Configure MCP** in the sidebar. This writes the server entry to `mcp.json` (VS Code's global MCP config) and opens the MCP Servers panel so VS Code registers it:

```json
{
  "servers": {
    "code-engine": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "code-engine-mcp-server@latest"],
      "env": {
        "IBMCLOUD_API_KEY": "...",
        "IBMCLOUD_REGION": "us-south"
      }
    }
  }
}
```

### 4. Run Diagnostics

Click **Run Diagnostics** to verify:
- ✅ Node.js is found on PATH
- ✅ API key is configured
- ✅ MCP server is registered in `mcp.json`
- ✅ Tool list is discovered from the running server

### 5. Optional: Provenance Receipt Visualizer

If you use the [provenance addon](https://github.com/markusvankempen/code-engine-mcp-server/tree/main/provenance-addon) (`PROVENANCE_ENABLED=true`), open **Receipt Visualizer (Optional)** from the sidebar **Resources & Docs** section (or Command Palette → **Open Optional Receipt Visualizer**).

The panel loads receipts from `provenance-addon/receipts/live/` on open. **Live refresh** is optional (off by default) — toggle it in the panel header or set `codeEngineMcp.provenanceLiveRefresh` in settings. Use **↻ Reload** for a manual refresh.

**You need:** clone [code-engine-mcp-server](https://github.com/markusvankempen/code-engine-mcp-server) (or open it in your workspace) and at least one signed receipt on disk.

**Browser (no extension):** from a [provenance-addon](https://github.com/markusvankempen/code-engine-mcp-server/tree/main/provenance-addon) clone, run `npm run serve:visualizer` then enable **Live refresh** at `http://localhost:8766/visualizer.html`.

### 6. MCP Activity Dashboard (v1.4.0)

Command Palette → **IBM Code Engine MCP: Open MCP Activity Dashboard**.

The panel shows:

- **Activity tab** — session selector, tool-call timeline, idle gaps, task-outcome banner (status, image, live URL)
- **Deployments tab** — Code Engine project/app inventory with get-details, redeploy, and delete actions

**Live refresh** is on by default (`codeEngineMcp.activityLiveRefresh`). The extension watches `dashboard/activity/live/events.jsonl` in your workspace.

**Enable logging** — add to MCP server env (via **Configure MCP** or `.cursor/mcp.json`):

```json
"MCP_ACTIVITY_ENABLED": "true",
"MCP_ACTIVITY_EVENTS_PATH": "/absolute/path/to/code-engine-mcp-server/dashboard/activity/live/events.jsonl"
```

Restart the MCP server after changing env. Without `MCP_ACTIVITY_ENABLED=true`, the dashboard stays empty even while tools run.

**Browser (standalone):** the extension dashboard is the recommended path. If your workspace includes `dashboard/` (full server source), run `npm run dashboard` → http://localhost:8767/

### 7. Connection Setup, Inspector, Lab Samples, Install and remote servers

All of these are available from the sidebar (**Status** section), the Quick Menu, and the Command Palette.

| Feature | Command | What it does |
|---|---|---|
| **Connection Setup** | `Connection Setup` (also `Configure Remote MCP Server`) | Guided panel: local or remote, transport (stdio / Streamable HTTP / SSE), credentials, and a test that shows who supplies the IBM Cloud API key. |
| **Server Admin** | `Server Admin` | Manage a **remote** (or locally hosted HTTP) server over its admin tools with the credential saved in Connection Setup: **auth mode**, **tool profile and groups**, **per-tool scope** (`default/read/write/pii/admin`), **gate** (enable/disable) and **lock** for every tool, **rate limit**, **log level and call trace**, **users** (create, change scopes or password, delete), **API keys** (issue — the secret is shown once — and revoke), **events** and **MQTT**, and sending your saved IBM Cloud API key to the server. Needs a credential with `admin` scope and a server that includes the admin tools (v1.8+; `get_settings` and the user/key tools work on older ones). The server's own admin tools are never gate-able here, so you cannot lock yourself out. Destructive actions and "auth mode off" ask for confirmation. A local stdio server has no credential channel, so run it with `MCP_TRANSPORT=http` and add it as a remote. |
| **Install MCP in IDE** | `Install MCP in this IDE` | Writes a Code Engine entry to the IDE's `mcp.json` (VS Code, Cursor or Windsurf — auto-detected). Choose `npx`, the bundled server, or the configured remote server. Secrets are written as `${input:…}` / `${env:…}` placeholders. Existing entries are replaced only after confirmation. |
| **MCP Inspector** | `Open MCP Inspector` | Built-in inspector modeled on `@modelcontextprotocol/inspector`: connect over stdio, Streamable HTTP or SSE, then browse and call **Tools** (schema-generated forms or raw JSON), list **Resources** and **Prompts**, view **History**, raw **Messages** (JSON-RPC) and **Server Info**. |
| **Lab Samples** | `Open Lab Samples` | The "Data Lab Samples" catalog from the MCP web desk: check or remove sample apps on a local or remote server. **Quick deploy** creates the app from IBM's public `icr.io/codeengine/helloworld` placeholder image (it does *not* contain the sample's own page). **Build from source** (a local stdio server, or a remote URL on this machine such as `http://127.0.0.1:8080/mcp`; developer-splash, starwars-splash, startrek-splash) builds the bundled Dockerfile with Podman/Docker, pushes it to your ICR namespace and deploys it via `proc_build_push_deploy`; it offers a dry run. **Suggest from my account** (also runs when you pick a project) fills the ICR host, namespace, pull secret and tag: it reads the registry host and namespace from a sample that is already deployed from ICR, else from the project's region and `icr_list_namespaces`; lists the project's registry secrets; and checks `icr_list_images` for images that are already pushed, suggesting the next free tag so earlier images are kept. Automatic suggestions never overwrite what you typed. Removal and builds ask for confirmation. |
| **MCP Web UI** | `Open MCP Web UI` | Opens the MCP desk (`/health`, `/tools`, `/test`, `/help`, `/admin`, `/log`, `/clients/`) in your browser — on your remote server, or on a local desk started with `npx code-engine-mcp-server@latest` (the bundled server does not include the desk). The local desk binds to `127.0.0.1` with a generated admin password. |
| **Official Inspector** | `Launch Official MCP Inspector` | Runs `npx @modelcontextprotocol/inspector` in a terminal task (Node 22+). Credentials are **not** passed on the command line; enter them in the inspector UI. |

#### Connection Setup panel

1. **Transport** — **Local · stdio** (the extension starts the server), **Remote · Streamable HTTP** (endpoint usually `/mcp`), or **Remote · HTTP + SSE (legacy)** (endpoint usually `/sse`; the server announces its `/message` URL and credentials are only sent to the same origin).
2. **Details & credentials** — for remote: URL (HTTPS, or http for localhost) and authentication: *none*, *API key* (`Authorization: Bearer mcpk_…`), *username & password* (HTTP Basic) or a *custom header*. Credentials live in VS Code SecretStorage and are never displayed again.
3. **Save & test** — connects, lists tools and (when the server supports `describe_server`) reports the auth mode, who you are signed in as, and **whether the server already has its own IBM Cloud API key**.

**Who supplies the IBM Cloud API key?**

| Connection | Key comes from | Notes |
|---|---|---|
| Local stdio | The extension (SecretStorage) | A stdio server only sees the environment the extension passes it. |
| Remote, server has `IBMCLOUD_API_KEY` | The server | The test reports this; the extension sends nothing. |
| Remote, server has no key | Your choice | Set `IBMCLOUD_API_KEY` on the server (or Admin → IBM Cloud), **or** use **Send my saved API key to the server…** (needs an admin credential; held in server memory only; asks for confirmation first). |

**Verify IBM Cloud access** calls `ce_list_projects` to prove the whole chain works. The Inspector header also switches between *Local (stdio)*, *Remote (Streamable HTTP)* and *Remote (SSE)*. OAuth flows are not implemented.



---

## Quick start examples

The **Quick Start** tab in the sidebar has ready-to-use prompts. Every prompt has two buttons:

- **Ask AI Assistant** opens the chat with the prompt filled in. If your IDE cannot do that, the extension copies the prompt to the clipboard instead and tells you to paste it.
- **Copy** always copies the prompt to the clipboard. Use it in IDEs where the chat box is not pre-filled (for example Bob).

The prompts are generic: none names your projects or apps. Where a project or app is needed, the prompt asks the assistant to list them and ask you which one to use. Prompts that mention `examples/developer-splash`, `examples/starwars-splash` or `examples/startrek-splash` are rewritten to the absolute path of the sample **bundled with the extension**, so they work even when your workspace has no `examples/` folder.

Here are a few highlights:

### 🔍 Discover your environment
> *"List all my Code Engine projects and then show me all the running apps in each project."*

### 🚀 Developer Splash Page — one-shot deploy

Example: [examples/developer-splash](https://github.com/markusvankempen/code-engine-mcp-server/tree/main/examples/developer-splash)
> *"I have an app in the examples/developer-splash folder. Please build it for linux/amd64, push it to my ICR namespace, and deploy it to my Code Engine project (list my projects and ask me which one if there is more than one). If I don't have a pull secret, create one using my API key first. Let me know when it's live!"*

Or step by step: validate the Dockerfile, build and push to your IBM Container Registry, then deploy (the assistant checks for a registry pull secret and creates one if needed).

### ⭐ Star Wars Splash Page and 🖖 Star Trek Splash Page

Examples: [examples/starwars-splash](https://github.com/markusvankempen/code-engine-mcp-server/tree/main/examples/starwars-splash), [examples/startrek-splash](https://github.com/markusvankempen/code-engine-mcp-server/tree/main/examples/startrek-splash)

Each has a one-shot deploy prompt and a build-and-push then deploy pair, for example:
> *"I have a Star Trek splash page in examples/startrek-splash. Please build it for linux/amd64, push it to my ICR namespace, and deploy it to my Code Engine project (list my projects and ask me which one if there is more than one). If I don't have a pull secret, create one using my API key first. Let me know when it's live!"*

Operations prompts (build runs, app events, job runs, restart, quotas) work the same way: they ask which project and app to use.

---

## Settings reference

| Setting | Required | Default | Purpose |
|---|---|---|---|
| `codeEngineMcp.apiKey` | Yes | `""` | IBM Cloud API key |
| `codeEngineMcp.region` | No | `us-south` | IBM Cloud region |
| `codeEngineMcp.installMethod` | No | `bundled` | `bundled` (uses server shipped with extension) or `npx` (always pulls latest from npm) |
| `codeEngineMcp.activityLiveRefresh` | No | `true` | Watch `events.jsonl` and auto-reload the Activity Dashboard |
| `codeEngineMcp.provenanceLiveRefresh` | No | `false` | Watch provenance receipts and auto-reload the Receipt Visualizer |
| `codeEngineMcp.remote.url` | No | `""` | Remote Code Engine MCP endpoint (HTTPS; http only for localhost). Token is stored in SecretStorage |
| `codeEngineMcp.remote.transport` | No | `streamable-http` | `streamable-http` or `sse` (legacy) for the remote server |
| `codeEngineMcp.remote.authType` | No | `bearer` | `none`, `bearer`, `basic` or `header` (secret stored in SecretStorage) |
| `codeEngineMcp.remote.authHeaderName` | No | `Authorization` | Header name when `authType` is `header` |
| `codeEngineMcp.desk.port` | No | `8080` | Port for the local MCP web desk (`127.0.0.1` only) |

---

## Troubleshooting

**"Cannot find module 'ajv'"**  
Run diagnostics — if Node.js v24+ is in use, the bundled server handles this. If using `npx` mode, ensure you're on `code-engine-mcp-server@1.4.2` (extension and npm package share the same version).

**MCP server not appearing in Copilot**  
Click **Configure MCP** in the sidebar. This writes the entry to `~/Library/Application Support/Code/User/mcp.json` (macOS) and reloads the server list.

**Diagnostics shows tools but AI assistant can't use them**  
Reload VS Code window (`Cmd+Shift+P` → **Reload Window**) after configuring MCP for the first time.

**Activity Dashboard shows no sessions / no live updates**  
1. Confirm `MCP_ACTIVITY_ENABLED=true` is in the MCP server env (extension sidebar → **Configure MCP**, or `.cursor/mcp.json`) — not just in chat.  
2. Restart the MCP server (Cursor MCP panel → restart `code-engine`).  
3. Click **Show all activity** if you previously clicked **Clear view**.  
4. Open the [public repo](https://github.com/markusvankempen/code-engine-mcp-server) (or a local clone) so the extension can find `dashboard/activity/live/events.jsonl` if you use a custom events path.

---

## Repository

Public repo: [github.com/markusvankempen/code-engine-mcp-server](https://github.com/markusvankempen/code-engine-mcp-server)

Key docs on GitHub:
- [Setup Instructions](https://github.com/markusvankempen/code-engine-mcp-server/blob/main/docs/SETUP_INSTRUCTIONS.md)
- [Main README](https://github.com/markusvankempen/code-engine-mcp-server/blob/main/README.md)
- [Provenance addon](https://github.com/markusvankempen/code-engine-mcp-server/tree/main/provenance-addon)
- [Examples](https://github.com/markusvankempen/code-engine-mcp-server/tree/main/examples)

---

## Development

```bash
cd vscode-extension
npm install
npm run compile
# Press F5 to open an Extension Development Host
```

```bash
npm run sync-server    # refresh the bundled server (server/ and server/docs/) from the repo root build
npm run package        # runs sync-server, then produces code-engine-mcp-<version>.vsix (matches package.json)
```

`npm run package` and `npm run publish:vsce` always run `sync-server` first, so the bundled server, its version and the Setup / Client guides opened from the sidebar match the repository. Packaging needs a current Node (20.19+ or 22+); older 20.x releases fail inside `vsce`.
