<div align="center">

# yoursfathfull

**Your AI. Your code. Your machine.**

A local-first MCP development bridge that connects compatible AI assistants to your projects, with live visibility, supervised execution and cross-assistant handoff.

[![CI](https://github.com/Vrund-11/yoursfathfull/actions/workflows/ci.yml/badge.svg)](https://github.com/Vrund-11/yoursfathfull/actions/workflows/ci.yml)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-experimental-orange)](#project-status)

[Quick start](#quick-start) · [How it works](#how-it-works) · [Connect an AI](#connect-an-ai) · [Security](#security-and-trust) · [Roadmap](#roadmap)

<img src="assets/observatory-hero.png" alt="Local dashboard showing AI sessions, file changes and tool activity" width="900">

<sub>Dashboard screenshot from the original Umbrella implementation, which this experimental project builds on.</sub>

</div>

## Why yoursfathfull?

AI coding assistants are useful, but switching between them can mean repeating project context, copying code manually and losing track of changes. A browser-based assistant may also lack direct access to your local development environment.

**yoursfathfull bridges that gap.** It exposes a selected set of local development tools through the Model Context Protocol (MCP), while keeping the server, project files and dashboard on your machine.

- Use an existing compatible AI client without purchasing a separate model API for the bridge.
- Inspect and edit local projects, run approved commands and review changes in a dashboard.
- Save project summaries and pending tasks so another assistant can pick up the work.
- Experiment with safer, more reliable multi-AI development workflows.

This project does not supply AI models or bypass their usage limits, subscriptions or connector requirements.

## What you can do today

| Capability | What it means |
| --- | --- |
| Multi-workspace access | Select project folders and switch between them from a connected client. |
| File operations | Read, search, create and edit files, individually or in batches of up to 25. |
| Git inspection | Check status, branches, diffs, logs and commit summaries. |
| Supervised execution | Approve or reject shell commands, file deletions, process input and optional CLI execution in the dashboard. |
| Process management | Start development servers, inspect logs and stop tracked running processes. |
| Live dashboard | See tool calls, file changes, approvals and process activity. |
| Edit recovery | Restore recent file-tool edits using in-memory snapshots. |
| Cross-AI handoff | Save summaries, notes and todos in local project context. |
| Local HTTP checks | Verify local development endpoints with bounded responses and no automatic redirects. |
| Remote MCP access | Optionally use Cloudflare Tunnel or ngrok for compatible hosted AI clients. |

## How it works

```mermaid
flowchart TD
    A["Hosted AI client"] -->|"HTTPS"| T["Optional tunnel"]
    B["Local MCP client"] -->|"Loopback HTTP"| M["MCP server"]
    T --> M
    M --> P["Authentication and tool-level checks"]
    P --> F["Workspace / file / Git tools"]
    P --> G["Execution approval gate"]
    G --> E["Local commands and processes"]
    F --> W["Selected project folders"]
    E --> W
    P --> C["Context and edit snapshots"]
    P --> D["Local dashboard"]
    D --> G
```

The bridge uses Node.js and the MCP SDK. It runs on your own computer; no hosted database or paid model API is required by the bridge itself. A hosted AI client still receives the tool results you explicitly expose to it.

## Quick start

**Requirements:** Node.js 20 or later, npm and Git. Install `cloudflared` or configure ngrok only if remote access is needed.

### 1. Clone and test

```bash
git clone https://github.com/Vrund-11/yoursfathfull.git
cd yoursfathfull
npm ci
npm test
```

### 2. Configure a dedicated workspace

Copy `.env.example` to `.env` using your file manager, or run the interactive setup:

```bash
npm run setup
```

For the safest initial trial, edit the local `.env` to use settings like these:

```dotenv
MCP_PORT=4318
ALLOWED_ROOTS=
MCP_AUTH_TOKEN=
TUNNEL_PROVIDER=none
TURBO_MODE=false
ALLOW_QUERY_TOKEN=false
ALLOW_SENSITIVE_FILES=false
```

**Before starting**, set `ALLOWED_ROOTS` to a dedicated parent folder containing only projects you intend to expose. Leaving it blank can select your Desktop automatically. A random authentication token is generated if none is provided.

Port 4318 is suggested so you can try this project alongside Umbrella's usual port 4317. Do not run either project on a port already occupied by another instance.

### 3. Start the local bridge

```bash
npm start
```

Open [http://127.0.0.1:4318/ui](http://127.0.0.1:4318/ui) if using the example port, or use the address shown by the CLI. The dashboard provides connection details and approval controls.

```bash
npm run status
npm run ui
npm run stop
```

Optional: `npm run shortcut` creates a desktop launcher.

> This repository is the experimental development copy. Install from source; the existing npm package and CLI names are inherited from Umbrella and are not a separate yoursfathfull npm release.

## Connect an AI

### Local clients

Choose local-only mode. Configure a compatible MCP client with the server URL and the generated bearer token, using its supported configuration format. A representative configuration is:

```json
{
  "mcpServers": {
    "yoursfathfull": {
      "url": "http://127.0.0.1:4318/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_LOCAL_TOKEN"
      }
    }
  }
}
```

Never commit a real token to a repository.

### Hosted clients

For compatible ChatGPT, Claude or Gemini clients that support custom remote MCP servers:

1. Select Cloudflare or ngrok in the local dashboard and configure the tunnel.
2. Copy the remote HTTPS MCP endpoint.
3. Add the endpoint to the client's custom MCP settings and authenticate.
4. Verify access by requesting the workspace list before granting write or execution access.

Client compatibility, custom connector availability and authentication options depend on the provider, plan and current client version. OAuth and bearer authentication are supported by the bridge, but live compatibility with every client has not been independently verified. Avoid URL query tokens where possible.

Your computer and bridge must remain running for remote connections to work.

## Example workflows

<details open>
<summary><strong>Build a feature with supervised execution</strong></summary>

Ask your connected AI:

```text
List my workspaces and inspect the selected project.
Explain the proposed changes before editing.
Use batch_read and batch_edit when appropriate.
Run the tests through the approval gate and summarize the results.
```

Review file changes in the dashboard, and approve commands only when you understand what they do.

</details>

<details>
<summary><strong>Continue with another AI</strong></summary>

Before switching assistants, ask the first AI:

```text
Save the project summary, completed work, decisions and next tasks
using update_project_context.
```

Then ask the next AI:

```text
Call get_project_context, inspect the current Git status, and
continue from the next unfinished task.
```

The current handoff feature stores basic notes, not the full conversation or a complete automatic project memory.

</details>

<details>
<summary><strong>Review and recover an edit</strong></summary>

Review the recent file diffs in the dashboard. Use the checkpoint controls to restore recent file-tool edits when appropriate. Keep normal Git commits and backups: checkpoints currently live in memory, can expire, and are not a transaction-safe replacement for version control.

</details>

## Dashboard

<img src="assets/observatory-full.png" alt="Full local dashboard with process output, workspace activity, approval controls and edit history" width="900">

<sub>Inherited Umbrella dashboard. [Watch the original workflow demonstration](assets/umbrella-demo.mp4).</sub>

## Security and trust

The bridge is a powerful local development tool, **not an operating-system sandbox**.

| Protection | Current behavior |
| --- | --- |
| Path checks | File tools validate resolved paths against allowed roots. |
| Sensitive-file filter | Common environment files, private keys and internal state are blocked by default in supported file tools. |
| Admin controls | Dashboard and administrative endpoints are designed for loopback access. |
| Approval gate | Shell execution and selected sensitive operations require approval when Turbo is off. |
| Process protection | Stops reject unmanaged and already-exited process IDs. |
| HTTP restrictions | Local target checks, no automatic redirects, 10-second timeout and 64 KiB body limit. |
| Turbo transition | Previously queued approvals are rejected when Turbo is enabled. |

**Important limitations:**

- Approved shell commands and Turbo Mode execute with your OS user's permissions and can reach outside file-tool restrictions.
- The current authentication model uses a shared persistent master token, including for OAuth clients. Client-specific expiring credentials and revocation are not yet implemented.
- File filters are not comprehensive secret detection; never expose folders containing private material.
- Query-token authentication is enabled by the inherited default configuration unless explicitly disabled.
- Checkpoints are in memory and may overwrite later changes if used carelessly.
- This is a single-user experimental tool, not a multi-tenant or production security boundary.

Use a dedicated project root, keep Turbo off, disable query tokens and start with local-only mode. Review [the inherited threat model](SECURITY.md) and report concerns privately to this repository's owner.

## Configuration reference

| Setting | Inherited default | Purpose |
| --- | --- | --- |
| `MCP_PORT` | `4317` | Local server port. |
| `ALLOWED_ROOTS` | Auto-detected | Comma-separated parent folders containing workspaces. |
| `MCP_AUTH_TOKEN` | Generated | Authentication secret. |
| `TUNNEL_PROVIDER` | `ngrok` | `none`, `cloudflared` or `ngrok`. |
| `NGROK_AUTHTOKEN` | Empty | ngrok authentication token. |
| `NGROK_DOMAIN` | Empty | Optional reserved tunnel domain. |
| `TURBO_MODE` | `false` | Whether execution proceeds without approval. |
| `ALLOW_QUERY_TOKEN` | `true` | Set false to reject credentials in URL query strings. |
| `ALLOW_SENSITIVE_FILES` | `false` | Whether supported file tools may access protected paths. |
| `MAX_FILE_BYTES` | `5242880` | Configured file size limit. |
| `COMMAND_TIMEOUT_MS` | `120000` | Default finite command timeout in milliseconds. |

## Project structure

```text
yoursfathfull/
├── bin/                  # CLI and lifecycle commands
├── src/
│   ├── server.mjs        # HTTP, MCP transport, dashboard API
│   ├── auth.mjs          # Authentication and OAuth
│   ├── config.mjs        # Local configuration
│   ├── workspace.mjs     # Workspace and path handling
│   ├── tools.mjs         # MCP tool definitions
│   ├── gate.mjs          # Approval logic
│   ├── processes.mjs     # Command and process management
│   ├── telemetry.mjs     # Activity and edit snapshots
│   └── ui.html           # Dashboard
├── tests/                # Smoke, security and regression tests
├── assets/               # Dashboard previews and demo
└── .github/workflows/    # Cross-platform CI
```

## Project status

The experimental baseline is based on [Umbrella](https://github.com/Vrund-11/Umbrella), with the first hardening changes in [commit 0bc4eea](https://github.com/Vrund-11/yoursfathfull/commit/0bc4eeabaa1f1fbc2abe3598bd5dd2723f4ba0e2).

- Hardened process stopping, process group handling and execution approvals.
- Added local HTTP response limits, timeouts and redirect controls.
- Updated Zod to address a dependency advisory.
- Added regression tests for process stopping and pending approval handling.

At the initial local validation, **7/7 tests passed** and npm audit reported zero known dependency vulnerabilities. These are point-in-time results, not a security certification. CI is configured for Windows, macOS and Linux on Node.js 20 and 22.

```bash
npm test
npm audit
```

## Roadmap

The following are planned, **not currently implemented as complete features**:

- [ ] Client-specific credentials, revocation and granular permissions.
- [ ] Persistent, conflict-aware checkpoints and stable workspace identities.
- [ ] Persistent project intelligence and structured development history.
- [ ] Incremental symbol and dependency indexing for targeted code retrieval.
- [ ] Git worktree isolation for parallel AI development.
- [ ] Task tracking and cross-assistant workflow stages.
- [ ] Expanded desktop command center.

The priority is security and reliability before feature expansion. Experimental development happens in this repository independently of Umbrella.

## Contributing

Open an issue or pull request in [yoursfathfull](https://github.com/Vrund-11/yoursfathfull). Keep changes focused, include regression tests and avoid committing local configuration, tokens, project data or internal bridge state.

## License

[MIT](LICENSE). Built on the original [Umbrella / LocalBridge](https://github.com/Vrund-11/Umbrella) project by Vrund Upadhyay.
