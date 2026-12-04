<div align="center">

<img src="app-icon.png" alt="FiveDollars" width="96" />

# FiveDollars

**HTTP · SQL · Redis · AI agents. One window, fully local.**

A free, privacy-first API client with a database client and a cockpit for your
coding agents built in. No account, no proxy, no cloud.

[![Latest release](https://img.shields.io/github/v/release/LeandroDettmer/FiveDollars?label=release&color=10b981&labelColor=0d1117)](https://github.com/LeandroDettmer/FiveDollars/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20·%20Windows%20·%20Linux%20·%20Web-2d2d30?labelColor=0d1117)](https://fivedollars.dev/install)
[![Downloads](https://img.shields.io/github/downloads/LeandroDettmer/FiveDollars/total?color=2d2d30&labelColor=0d1117)](https://github.com/LeandroDettmer/FiveDollars/releases/latest)
[![VS Marketplace](https://img.shields.io/visual-studio-marketplace/v/LeandroDettmer.fivedollars?label=VS%20Code&color=2d2d30&labelColor=0d1117)](https://marketplace.visualstudio.com/items?itemName=LeandroDettmer.fivedollars)
[![npm](https://img.shields.io/npm/v/fivedollars-mcp?label=MCP&color=2d2d30&labelColor=0d1117)](https://www.npmjs.com/package/fivedollars-mcp)

<a href="https://github.com/LeandroDettmer/FiveDollars/releases/latest"><img src="https://img.shields.io/badge/⬇%20Download-latest%20release-10b981?style=for-the-badge&labelColor=0d1117" alt="Download the latest release" /></a>
&nbsp;
<a href="https://app.fivedollars.dev"><img src="https://img.shields.io/badge/▶%20Web%20app-no%20install-2d2d30?style=for-the-badge&labelColor=0d1117" alt="Open the web app" /></a>

[Website](https://fivedollars.dev/en) · [Docs](https://fivedollars.dev/en/docs) · [Releases](https://github.com/LeandroDettmer/FiveDollars/releases/latest) · [Report an issue](https://github.com/LeandroDettmer/FiveDollars/issues)

**English** · [Português (Brasil)](README.pt-BR.md)

<br />

<img src="assets/readme/api-client.gif" alt="FiveDollars API client: collection tree, WebSocket, SSE and MQTT messages streaming in" width="900" />

</div>

<br />

## Why FiveDollars

|  |  |
|---|---|
| 🆓 **Free** | No account, no trial, no seat pricing. |
| 🔒 **Local-first** | Collections, environments and tokens live on your disk. Requests go straight to the target, no proxy. |
| 🤖 **AI on your terms** | AI features run through the `claude`, `codex` or `gemini` CLI already on your machine. No API key, nothing routed through us. |
| 📦 **Migrate in minutes** | Import Postman, Insomnia, OpenAPI, HAR, cURL and Hoppscotch. |
| 🖥️ **Everywhere** | Native desktop (Tauri + Rust), browser app and a VS Code / Cursor extension, one workspace format. |

<br />

## 🌐 API client

REST, GraphQL, **WebSocket, SSE and MQTT** as first-class request types. Twelve
auth schemes (OAuth 1/2, AWS SigV4, Digest, NTLM, JWT…) defined once on a folder
and inherited below. Split view, multiple windows and a command palette.

<table>
<tr>
<td width="50%" valign="top">

**Environments & variables**

`{{baseUrl}}` and `{{token}}` anywhere: URL, headers, body, auth. Color-tagged
environments keep staging and production apart.

<img src="assets/readme/environments.gif" alt="Environment variables resolving in a request" width="100%" />

[Docs →](https://fivedollars.dev/en/docs/environment-variables)

</td>
<td width="50%" valign="top">

**Scripts & tests**

Sandboxed JavaScript before or after a request, plus codeless assertions and
contract-drift checks.

<img src="assets/readme/scripts.gif" alt="Pre-request and post-response scripts" width="100%" />

[Docs →](https://fivedollars.dev/en/docs/pre-post-request-scripts)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Runner**

Run a folder in sequence or in parallel, with delays, iterations or one run per
row of a JSON file. Keeps going in the background.

<img src="assets/readme/runner.gif" alt="Collection runner progress" width="100%" />

[Docs →](https://fivedollars.dev/en/docs/run-collection-runner)

</td>
<td width="50%" valign="top">

**Executable diagrams**

Wire requests, SQL queries and agents on a canvas, pass values between steps and
run the whole flow.

<img src="assets/readme/diagram.gif" alt="Diagram canvas running a chain of requests" width="100%" />

[Docs →](https://fivedollars.dev/en/docs/request-flow-diagram)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Import anything**

Postman v2.1, Insomnia, OpenAPI / Swagger, HAR, cURL and Hoppscotch. Export back
to Postman.

<img src="assets/readme/import.gif" alt="Importing Postman and Insomnia collections" width="100%" />

[Docs →](https://fivedollars.dev/en/docs/import-postman-collection)

</td>
<td width="50%" valign="top">

**Also in the box**

- Schedules ("every 30 minutes", "at 09:00")
- Git sync to your own repo, or end-to-end encrypted sync
- Share a collection through GitHub
- Mock-data helpers and private variables
- Generated Markdown docs for a collection

</td>
</tr>
</table>

<br />

## 🗄️ Database clients

<sub>Beta · desktop only</sub>

**SQL** for PostgreSQL, MySQL, SQLite and SQL Server: schema-aware autocomplete,
`EXPLAIN` as a graph, edit result cells like a spreadsheet and commit when ready,
guard rails for `DELETE`/`UPDATE` without `WHERE`.

<div align="center">
<img src="assets/readme/sql-client.gif" alt="SQL client: schema tree, query editor and results grid" width="900" />
</div>

**Redis** with password, ACL user and TLS: browse keys with paginated `SCAN` as a
list or a namespace tree, open values by type (hash, list, set, zset, stream,
RedisJSON) with live TTL, and a console with autocomplete. Dangerous commands ask
first, and production connections can be read-only.

<div align="center">
<img src="assets/readme/redis-client.gif" alt="Redis key browser showing a hash value" width="640" />
</div>

Both save the whole tab as one node in your collection. Passwords stay in the
app's secret store, never in the workspace file.
[SQL docs →](https://fivedollars.dev/en/docs/sql-client)

<br />

## 🤖 FiveCoding: a cockpit for your coding agents

<sub>Beta · desktop only</sub>

Up to **9 real terminals** side by side running Claude Code, Codex, Gemini CLI or
any command. A **maestro** Claude opens the other panes, dispatches tasks to
scouts and collects their reports through a local MCP.

<div align="center">
<img src="assets/readme/fivecoding.gif" alt="FiveCoding cockpit: maestro dispatching scouts, live token meter and git changes" width="900" />
</div>

- **Real PTYs.** The agent's own TUI, shortcuts, `/commands` and colors.
- **Isolated worktrees.** Several agents on one repo, each on its own branch.
- **Sessions come back.** Reopen the app and every pane resumes, scrollback included.
- **Live token meter** and each pane's `git diff` next to the terminal that made it.
- **Saved in your collection.** Reopen the same cockpit in one click.

[FiveCoding docs →](https://fivedollars.dev/en/docs/fivecoding-agent-cockpit)

<table>
<tr>
<td width="50%" valign="top">

### ⌚ Five Watch

A small floating window on the edge of your screen, visible even when the app is
in the background. One ring per agent shows how much of the usage limit is gone,
and it pulses when an agent is waiting for your answer.

<img src="assets/readme/five-watch.gif" alt="Five Watch usage rings and detail card" width="100%" />

</td>
<td width="50%" valign="top">

### 📱 Phone access

Turn on the LAN server, scan the QR code and follow the cockpit from your phone
on the same Wi-Fi: watch and type into panes, and browse and send your requests.
Off by default, token-protected.

<img src="assets/readme/phone-access.gif" alt="Phone mirroring the cockpit and sending a request" width="100%" />

</td>
</tr>
</table>

<br />

## 🎙️ Voice assistant

<sub>Opt-in · macOS and Windows</sub>

Hold `⌘⇧M` (`Ctrl+Shift+M` on Windows) and say what you want: "switch to staging"
or "translate table". Speech recognition runs **on your
device**. Every change goes through the same actions as the command palette, with
undo. The guide points at the next button in other apps, one step at a time, and
never clicks for you.

<table>
<tr>
<td width="50%"><img src="assets/readme/voice-assistant.gif" alt="Voice command switching the active environment" width="100%" /></td>
<td width="50%"><img src="assets/readme/voice-guide.gif" alt="Voice guide pointing at a menu in another app" width="100%" /></td>
</tr>
</table>

[Voice assistant docs →](https://fivedollars.dev/en/docs/voice-assistant)

<br />

## 🔌 MCP server

`fivedollars-mcp` lets Claude, Cursor and other assistants read and run your saved
requests, import specs, scan a repo's routes into a collection and drive the
FiveCoding cockpit. Anything an assistant creates lands in an **MCP inbox** for
you to approve first.

```json
{
  "mcpServers": {
    "fivedollars": { "command": "npx", "args": ["-y", "fivedollars-mcp"] }
  }
}
```

[MCP docs →](https://fivedollars.dev/en/docs/use-with-claude-cursor-mcp)

<br />

## ⬇️ Install

| Platform | How |
|---|---|
| **macOS** | `.dmg` from [the latest release](https://github.com/LeandroDettmer/FiveDollars/releases/latest) or [fivedollars.dev/install](https://fivedollars.dev/install) |
| **Windows** | `.exe` installer from [the latest release](https://github.com/LeandroDettmer/FiveDollars/releases/latest) |
| **Linux** | `.AppImage` or `.deb` from [the latest release](https://github.com/LeandroDettmer/FiveDollars/releases/latest) |
| **Browser** | [app.fivedollars.dev](https://app.fivedollars.dev), nothing to install |
| **VS Code / Cursor** | `code --install-extension LeandroDettmer.fivedollars` |

The app updates itself. The SQL and Redis clients, FiveCoding, Five Watch, the
voice assistant and in-app AI are desktop-only.

<details>
<summary><b>Troubleshooting</b></summary>

<br />

| Issue | Fix |
|---|---|
| macOS says the app is damaged | `xattr -cr /Applications/FiveDollars.app` |
| MCP cannot find the workspace | Open the app once to create the workspace data |
| MCP tools do not appear | Restart Claude / Cursor after editing the MCP config |
| SQL, Redis or FiveCoding tab is missing | Desktop-only, hidden in the web app and VS Code |
| FiveCoding cannot start an agent | Make sure `claude`, `codex` or `gemini` is on your `PATH` |

</details>

<br />

## 🔒 Privacy

Your data stays on your machine. Requests go directly to the target URL. AI runs
through your local CLI and secrets never enter the prompt, only variable names.
GitHub tokens live in the OS keychain. Telemetry is optional and can be turned off
in settings. See [SECURITY.md](SECURITY.md) to report a vulnerability.

<br />

---

<div align="center">

**[Download](https://github.com/LeandroDettmer/FiveDollars/releases/latest)** · **[Web app](https://app.fivedollars.dev)** · **[Docs](https://fivedollars.dev/en/docs)** · **[Issues](https://github.com/LeandroDettmer/FiveDollars/issues)**

<sub>Built with React, TypeScript, Tauri 2 and Rust · Local-first · Free</sub>

</div>
