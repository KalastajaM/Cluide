# MCP Servers: Connecting Assistants to Your Tools

> MCP is one way to connect Claude, ChatGPT and Codex to external tools. Hosts can also provide native file, browser, shell and app tools without an MCP server. First inspect what the session already exposes; add a connection only for a missing capability. Google surfaces (Antigravity and the Gemini app) follow the same principle; their mechanisms are listed in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts), documented and not yet tested.

---

## What MCP Servers Are

An MCP server is a local process or remote service exposing tools an assistant can call. For example, an email or calendar integration may expose MCP tools; other hosts supply a native connector instead. The server handles the actual API call and returns the result.

From the assistant's perspective, MCP tools work like built-in capabilities — call `gmail_search_messages`, get a list of emails, then call `gmail_create_draft` to draft a reply. The assistant doesn't need to know how the server works; it just knows what tools are available.

---

## OpenAI: Codex MCP and ChatGPT Apps

For a Codex repository session, use its MCP configuration rather than a Claude JSON file. The official route is `codex mcp` or the `mcp_servers` tables in `~/.codex/config.toml`; trusted project configuration can also supply project-scoped settings. `codex mcp add <name> --url <url>` registers a remote server, and `codex mcp login <name>` runs its OAuth flow separately. In a server's table, `enabled_tools` is an allow list of tool names and `disabled_tools` a deny list applied after it, so a read-only start can be enforced in configuration rather than asked for. Start with a read-only connection and verify a harmless query.

```toml
# Codex configuration; example server label and public documentation endpoint
[mcp_servers.openai_docs]
url = "https://developers.openai.com/mcp"
```

For authenticated services, follow that server's documented OAuth or environment-variable mechanism. Keep tokens out of committed files and tool output. Registering a server does not grant an assistant authority to send, publish or delete; that remains governed by the host and the user's action policy.

In ChatGPT, use the available Apps/plugin connection controls, authorize the intended account and inspect the tools exposed to that chat. An uploaded file is context, not a connector, and a connected remote service is not general access to a local folder. If the required app or custom MCP setup is unavailable to the account, record the gap and use an explicit export as input.

The ChatGPT desktop app, Codex CLI and IDE extension share MCP configuration for the same Codex host: a server added in the desktop app under Settings → MCP servers, or as `[mcp_servers.<name>]` in `~/.codex/config.toml` or a project `.codex/config.toml`, is the same server for all three, so configure it once per host rather than per client. Checked 2026-12-05: [Codex MCP](https://learn.chatgpt.com/codex/extend/mcp). Checked 2026-09-14: [ChatGPT project sources](https://learn.chatgpt.com/docs/projects). Claude setup below remains separately scoped; do not convert `mcpServers` JSON into OpenAI configuration by renaming a directory.

---

## How MCP Servers Connect to Claude

Cowork and Claude Code configure MCP servers differently. The JSON shape — a `mcpServers` object with a launch command, args, and optional `env` for credentials — is shared, but where it lives is not. (Note: `settings.json` is *not* where MCP servers go in either product — it holds permissions, hooks, and env, never `mcpServers`.)

### In Cowork (Claude Desktop)

- **Remote connectors** — added from the connector directory in the app, or as a custom connector pointing at a remote MCP server URL. Where that lives depends on the plan: since 2026-11-20, one **Plugins** page replaces the separate Skills, Connectors and Plugins tabs on Free, Pro, Max and Ultra; it has been rolling out to Team since 2026-11-30, with Enterprise to follow, and until it arrives the route is **Customize → Connectors** ([changelog](https://claude.com/changelog), checked 2026-12-05). OAuth is handled in-app. This is the primary mechanism for Gmail, Calendar, Drive, Atlassian, and most SaaS tools. On Team and Enterprise, an owner adds custom connectors under Organization settings → Connectors; members then connect them from the Plugins page or Customize → Connectors, as above.
- **Local servers (Claude Desktop chat)** — added via **Settings → Developer**, which opens `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`; Windows: `%APPDATA%\Claude\claude_desktop_config.json`). This file takes the `mcpServers` block shown below. Anthropic documents servers configured here as a separate mechanism that is not available in Cowork or claude.ai (custom-connectors article, checked 2026-11-11), so do not count on a Cowork session seeing them; this guide has not re-tested that live. For Cowork, use a local connector (desktop extension, `.mcpb`) or a plugin that bundles the server: Anthropic's Cowork article says these work through the desktop app. Cowork on third-party platforms permits local stdio servers by default (Anthropic help article 14680753, checked 2026-11-11; *re-verify*). If a setup you have observed does reach Cowork through this file, record it as "observed, contradicts vendor docs" with the date.
- **Desktop extensions** (`.mcpb`) — installable local servers from the same connector settings (the Plugins page or Connectors tab, by plan), no JSON editing required.
- **Plugins** — can bundle MCP servers via their own `.mcp.json`.

Three server capabilities reached Claude on 2026-11-24 ([changelog](https://claude.com/changelog), checked 2026-12-05). *Elicitation* is generally available on Pro, Max and Ultra: a server can pause a call to ask you for input through a form or a link, so a connector that asks a question mid-task is working as designed, not failing. *Skills from MCP servers* are in beta: a server can bring its own skills, and for Team and Enterprise members who sign in with `/login` the feature is off until an admin enables it. *Background tasks*: an MCP tool call to a connector that supports tasks can start a background task in new chats and in Claude Code on the web, and Claude picks the result up when it is ready.

The official reference for all of these is [claude.com/docs/connectors/overview](https://claude.com/docs/connectors/overview) — the connector directory, desktop extensions, MCP tunnels and custom remote MCP servers are all documented there.

### In Claude Code

Servers are registered with the `claude mcp add` command, which supports three scopes:

- **local** (default) — stored in `~/.claude.json`, available only in the current project, private to you
- **project** — written to `.mcp.json` at the project root; version-controllable and shared with anyone who clones the repo
- **user** — available to you across all projects on the machine

```bash
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem ~/Documents
claude mcp add --transport http github https://api.githubcopilot.com/mcp/   # remote server
claude mcp add --scope project mytool -- npx -y some-mcp-server             # shared via .mcp.json
```

Use local scope (the default) for a server only you use in one project; project scope only for a server every collaborator needs, with credentials supplied through environment variables, never literal values in `.mcp.json`; user scope for servers you use everywhere. Inspect with `claude mcp list` or the `/mcp` command in a session. For servers that authenticate over OAuth, `claude mcp login <name>` runs the flow from the shell and `claude mcp logout <name>` clears the stored token — useful when a server's auth expires mid-task and you would rather not open a session to fix it.

Later additions ([changelog](https://code.claude.com/docs/en/changelog), checked 2026-12-05). `claude mcp add-json <name> -` reads the server's JSON from stdin, so a token never appears on the command line or in shell history (v2.1.327; not available inside a Claude Code session). `claude mcp add --scope project` stops, instead of overwriting the file, when an existing `.mcp.json` lists its servers at the top level with no `mcpServers` key (v2.1.327) — fix the file's shape and run it again. `claude mcp add --web` adds a remote server as a claude.ai connector from the terminal, on paid plans (v2.1.335), so it reaches the account's other surfaces rather than only this machine. Skills delivered by an MCP server (beta, v2.1.332) appear in the `/` menu as `server:skill`; your own skills keep their names.

**Minimal example** (this block lives in `.mcp.json` for Claude Code project scope, or in `claude_desktop_config.json` for Claude Desktop local servers):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/you/Documents"]
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

Servers that need credentials take an `env` block alongside `command`/`args` (e.g. `"env": {"MY_API_TOKEN": "..."}`) — check each server's README for the exact variable names. In a shared project-scope `.mcp.json`, take the value from an environment variable rather than writing it into the file.

At startup, each configured server is launched and its tools discovered. You can see which tools are available by asking the assistant: *"What tools do you have available?"*

---

## Common MCP Servers

Servers are grouped by context. Most setups need one block from Personal or Business, plus the Universal servers at the bottom.

---

### Personal (Google Workspace)
**Via:** Google's official MCP server

Google publishes an official MCP server covering Gmail, Google Calendar, Google Drive, Docs, and Sheets. Set it up following the Google Workspace MCP documentation, or add it as a custom connector in Claude (the Plugins page, or Customize → Connectors on plans it has not reached; see *In Cowork* above) — it handles OAuth authentication and exposes the full Workspace API surface. In Cowork, the built-in Gmail/Calendar/Drive connectors are the easiest route.

Typical tools: `gmail_search_messages`, `gmail_read_message`, `gmail_create_draft`, `gcal_list_events`, `gcal_create_event`, `drive_search_files`, `drive_read_file`

---

### Business (Microsoft 365 / Atlassian / Slack)

#### Microsoft 365
Covers Outlook (email), Teams (chat and meetings), SharePoint, and OneDrive. Both Anthropic and community-maintained MCP servers exist for M365. Authentication goes through Azure Active Directory / Microsoft OAuth.

Typical tools: `outlook_email_search`, `outlook_calendar_search`, `chat_message_search`, `find_meeting_availability`, `sharepoint_search`, `sharepoint_folder_search`

---

#### Atlassian (Jira + Confluence)
Atlassian publishes an official MCP server covering both Jira and Confluence. Useful for assistants that track project work, bugs, or documentation.

Typical tools: `searchJiraIssuesUsingJql`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `getConfluencePage`, `searchConfluenceUsingCql`, `createConfluencePage`

---

#### Slack
Read channel history, search messages, and post to channels. Useful for assistants that monitor team communication.

The easiest route is the **Slack connector** in Cowork / Claude (Plugins page or Customize → Connectors, by plan) — OAuth handled in-app, no JSON. If you need a local server, pick a maintained one from the MCP Registry (see "Finding more servers" below). Avoid the old `@modelcontextprotocol/server-slack` npm package — it has been archived and unmaintained since early 2025.

---

### Universal

#### Filesystem
**Package:** `@modelcontextprotocol/server-filesystem`

Gives a host read/write access to the directories configured for this server. It is optional when the host already has native file tools; adding it can create a separate access path that must be reviewed.

```json
"filesystem": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/you/Documents", "/Users/you/Projects"]
}
```

Key tools: `read_file`, `write_file`, `list_directory`, `search_files`

---

#### GitHub
**Via:** GitHub's official MCP server

Access to GitHub repositories, issues, and pull requests. GitHub hosts an official remote server — no local install, OAuth handled on connect:

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

In Cowork, add the same URL as a custom connector (Plugins page or Customize → Connectors, by plan). If you need a local server (e.g. for GitHub Enterprise), use GitHub's official `github/github-mcp-server` binary. The old `@modelcontextprotocol/server-github` npm package is archived — don't use it in new setups.

Key tools: `list_issues`, `create_issue`, `get_pull_request`, `search_code`

---

#### Memory
**Package:** `@modelcontextprotocol/server-memory`

A knowledge-graph memory server: the assistant stores entities, relations, and observations it can read and query across sessions — an alternative to file-based memory for structured state.

---

### Claude in Chrome

The Claude in Chrome MCP server gives Claude full control of your browser — navigating pages, clicking, filling forms, taking screenshots, reading page content, and extracting data. It is installed via the Claude browser extension (Chrome Web Store) and exposes a rich tool set that goes well beyond passive page reading.

Key tools: `navigate`, `read_page`, `get_page_text`, `find`, `left_click`, `form_input`, `javascript_tool`, `screenshot`, `tabs_create`, `tabs_context`

**When to use Claude in Chrome over other options:**
- The target is a web app with no dedicated MCP and no API
- You need to interact with a page (click, fill, navigate), not just read it
- You want the assistant to extract structured data from a live web interface

**Limitation:** Browsers are granted at "read" tier in computer use (see Computer Use below) — if you need to click or type in a browser, use the Claude in Chrome MCP rather than the computer use MCP.

**A note on the tool namespace.** The prefix these tools appear under is not stable across surfaces — a Cowork session sees `mcp__claude-in-chrome__*`, and other surfaces have exposed a differently cased variant. A skill that hard-codes the string will break silently when it is wrong, so read the namespace from your own tool list before writing it into a skill, and re-check it after an extension or app update.

**The extension is also a Cowork surface.** Claude in Chrome reached general availability on every paid plan on 26 August 2026, and on Max, Ultra and Team (Pro as the rollout reaches it; Enterprise when an admin enables Claude in Chrome and Cowork in the cloud) its side panel runs a full Cowork session rather than a browser-only chat; everyone else gets the classic side panel. In the full session the skills, connectors and plugins you have configured elsewhere are available, and the session persists to your history, so work started in the browser can be picked up in the desktop or mobile app and the other way round. That turns the extension into a decision about *where a session runs*, not only about which tool drives the browser — and it makes the browser a sensible home for the multi-step web work described above, since the session that scrapes a vendor portal is the same one that holds your spreadsheet skill.

Autonomous multi-step actions are on by default: the extension acts through a sequence of steps without asking you to approve each one, with a safety classifier checking every action first. You can turn that off in settings and go back to approving each action, and in Cowork you grant browser access per website — the "Allow all browser actions" option was removed from the permission cards in August 2026. [Guide 12](./12_SECURITY.md) covers when to make that per-site call.

Two limits shape when the browser is the right place to run a session. It runs in Chrome only: other Chromium browsers and mobile are not supported. And working with local files still goes through the desktop app, so a browser session reaches your project folder over that bridge or not at all — the failure mode described in [Guide 25](./25_PROJECT_INSTRUCTION_LAYERS.md) applies here unchanged. *Verified September 2026.*

Configure by installing the Claude browser extension from the Chrome Web Store and connecting it in your Claude settings.

---

### Computer Use

The computer use MCP (`mcp__computer-use__*`) gives Claude direct control of your desktop — taking screenshots, moving the mouse, clicking, typing, scrolling, and opening applications. Unlike the Claude in Chrome MCP (which is browser-scoped), computer use works across all native apps.

Key tools: `screenshot`, `left_click`, `type`, `scroll`, `key`, `open_application`, `request_access`

**Access control — tiers by app category:**
- **Browsers** (Chrome, Safari, Firefox…) → read-only; use the Claude in Chrome MCP instead for interaction
- **Terminals and IDEs** (Terminal, VS Code…) → click-only; use the Bash tool for commands
- **All other apps** (Mail, Notes, Maps, Finder, any native desktop app) → full access

**Before using:** call `request_access` with the list of applications you need. The user approves each explicitly.

**When to use computer use:**
- Native desktop apps with no dedicated MCP (e.g. Maps, Photos, System Settings, third-party apps)
- Cross-app workflows that span multiple native applications
- Anything that requires interacting with the screen as a human would

---

**Finding more servers:** The maintained discovery points are the official MCP Registry at [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io) and the reference server repo at [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers). If you're using Claude.ai (the web interface) or Cowork, the built-in connector directory lets you discover and enable integrations directly — no JSON required.

**If you are writing a server rather than installing one:** the MCP specification of 28 July 2026 deprecates Roots, Sampling, Logging and OAuth Dynamic Client Registration (earliest removal: the first revision on or after 2027-07-28) and reclassifies HTTP+SSE, deprecated since 2025-03-26, with removal possible three months after SEP-2596 is final. The same revision makes the protocol stateless (no `initialize` handshake or `Mcp-Session-Id`; servers must implement `server/discover`) ([changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)). For a Streamable HTTP server, that revision also means: no session to hold — keep cross-call state in explicit handles the server mints and passes as ordinary tool arguments; no stream resumability — `Last-Event-ID` and SSE event IDs are gone, so a broken stream loses the in-flight request and the client re-issues it; and every POST carries the required `Mcp-Method` and `Mcp-Name` headers. A server that needs more input mid-call no longer sends its own request (`elicitation/create`, `sampling/createMessage`, `roots/list`); it returns an `input_required` result and the client retries the original request with the answers (multi round-trip requests), and every result now carries a `resultType`. Tasks moved out of the core protocol into the official `io.modelcontextprotocol/tasks` extension, which polls with `tasks/get` instead of the blocking `tasks/result`. On the authorization side, Client ID Metadata Documents replace Dynamic Client Registration, which stays only for authorization servers that do not support them. Target streamable HTTP for remote servers and stdio for local ones, and treat a server still built on HTTP+SSE as something to migrate rather than to copy.

---

## The Cost of an Enabled Server

Every enabled server puts the full definition of each of its tools — name, description, parameter schema — into the context of every session, before you have typed anything. A handful of servers is unnoticeable. A dozen is not: on a large setup the tool definitions alone can run to tens of thousands of tokens, paid on every request, and the cost is the smaller half of the problem. The larger half is choice: Anthropic's Applied AI team reports that tool selection tends to degrade once a system prompt carries more than 30 to 50 tool definitions, and recommends grouping tools by what the user is trying to do rather than one tool per API call ([When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop), 2026-10-22). Servers that expose several near-identical read tools are the usual culprits. Claude Code caps each MCP tool description sent up front and each server's instructions at 4,096 characters (2,048 before v2.1.296); descriptions loaded later through tool search are cut at 16,384 (v2.1.295), and Anthropic's own first-party servers at `api.anthropic.com` are not cut (v2.1.299). `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` changes the cap for every server in the session (v2.1.280; [changelog](https://code.claude.com/docs/en/changelog)).

This is progressive disclosure applied to your tool loadout ([Guide 02](./02_PROMPTING_BASICS.md)): the tools that are always available should be the ones you always need.

**Curate on three questions.**

*Have I used it in the last month?* Servers get enabled for one experiment and stay forever. Disable rather than delete — re-enabling is a checkbox.

*Does it overlap with something else I have?* Two servers that both read files, or a connector plus a local server for the same service, mean every session picks between them. Keep one.

*Does it need to be on by default, or only for one kind of work?* In Claude Code, `.mcp.json` is per-project, so a server can be enabled in the one repo that needs it (local or project scope) instead of at user scope for every project. In Cowork, connectors are account-wide, so the lever is the connector toggle in Settings — turn off what a given stretch of work does not need.

Some surfaces load tool schemas on demand rather than up front, so the definitions cost nothing until something matches. Where that happens you will see it in the session (tools described as available but not yet loaded), and the curation argument weakens on cost while the wrong-tool argument still holds. Claude Code also turns tool search on by default behind a custom `ANTHROPIC_BASE_URL` since v2.1.304, retrying without it when the gateway refuses (any refusal from v2.1.305).

**Symptoms of an overloaded loadout:** the assistant reaches for a plausible-but-wrong tool, or narrates a search for the right one; simple sessions start expensive before any work happens; a skill that names its tools explicitly behaves noticeably better than one that does not. That last one is a workaround rather than a fix, and it is the next section.

---

## Naming Tools in Skills

Keep the shared workflow phrased as an operation, such as “list calendar events for the specified interval.” Bind it to the exact tool name and schema exposed by each host in native setup notes. The names below are illustrative, not standard MCP names. If the tool is absent, report the gap; do not guess a name or treat missing results as an empty calendar.

In a host-specific skill, name the verified tool and its required inputs (see [Guide 03](./03_SKILLS.md)). In a shared skill, require discovery of that operation and bind it before execution.

**Weak (inconsistent behaviour):**
```markdown
Step 2: Check the calendar for conflicts.
```

**Strong (names the exact tool):**
```markdown
Step 2: Call `gcal_list_events` with the date range for the next 7 days.
        If the call fails, note the error and skip conflict checking this run.
```

Also state clearly what to do when a tool is unavailable or returns an error — a fallback or a graceful skip is better than crashing the skill.

---

## Browser and Desktop Counterparts

Claude in Chrome and the Claude computer-use examples above are native Claude routes. OpenAI has its own browser and Computer Use routes; see [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts) for the dated sources. In a supported desktop session, request `@Browser` for the built-in browser or the enabled browser/app integration for an existing session. Inspect the page, perform the authorized operation, then verify its visible result. Use the exposed tool schema, not Claude MCP names or Claude app-tier rules.

If browser or desktop control is unavailable, use an authorized connector, an export or a user-supplied screenshot. Those alternatives support reading or drafting; they do not prove that an interactive operation was performed. A cloud browser is not access to local desktop apps.

## Checking What Tools You Have

Ask the assistant directly:

> *"What MCP tools do you have access to? List them by server."*

The assistant enumerates connected servers and their tools. Use this when writing skills — confirm the exact tool name before writing it into a workflow step.

---

## Deferred Tools

A session connected to many MCP servers may list some tools by name only, with no parameter schema attached — the tool is "deferred" until its schema is explicitly loaded. This is progressive tool discovery: rather than injecting every connected server’s full tool definitions into context up front (expensive, and it dilutes attention at scale), the host defers less-likely-needed tools and loads a schema only when Claude asks for it — typically via a search/lookup tool in the same list (naming varies by surface; Claude Code and Cowork currently call it `ToolSearch`). Calling a deferred tool directly, before its schema is loaded, fails.

If a tool you need appears in a list but calling it errors or is refused, look for a lookup tool alongside it and use it to load the schema first — batch every tool you expect to need into one lookup call rather than one per tool, since each call is a round trip.

---

## Credentials and Security

MCP server credentials (API keys, OAuth tokens) live in the MCP config file (`claude_desktop_config.json` for Claude Desktop local servers, `.mcp.json` or `~/.claude.json` for Claude Code, `~/.codex/config.toml` or a trusted project `.codex/config.toml` for Codex) or in environment variables. Rules:

- **Never put credentials in `AGENTS.md`, `CLAUDE.md`, project instructions, skill files, or memory files** — those get read back in session output. Credentials belong only in the server's `env` block in the MCP config, or in a `.env` file loaded by the server.
- **Use read-only tokens where possible.** A read-only Gmail token is safer than one with send permission, for any skill that only reads.
- **Rotate tokens periodically.** Set a reminder to rotate every 6-12 months.

For the full credential hygiene treatment — including exposure response procedures, rotation schedules, and what to do if a key leaks — see [Guide 12](./12_SECURITY.md).

---

## Troubleshooting by Server

When an MCP tool fails, the cause is usually one of a handful of known issues per server. Start with the general diagnostic checklist, then check the per-server sections.

---

### General: Server Not Responding

Run through this checklist for any server that appears dead:

1. **Is the server process running?** Ask the assistant: *"What MCP tools do you have available?"* If a server's tools are missing, it never started.
2. **Check config syntax.** A trailing comma or missing quote kills the entire config. Validate the file your server lives in — Claude Desktop: `cat ~/Library/Application\ Support/Claude/claude_desktop_config.json | python3 -m json.tool`; Claude Code: `.mcp.json` or run `claude mcp list`.
3. **Check the launch command.** Run the server's `command` + `args` manually in a terminal. If it errors, you'll see the real failure (missing dependency, wrong Node version, etc.).
4. **Node/npx version.** Most MCP servers require Node 18+. Run `node --version`. If outdated, update Node before anything else.
5. **Network.** Servers that use OAuth need internet access at launch to validate tokens. VPN, proxy, or firewall changes can break a previously working server.
6. **Restart.** MCP servers launch once at startup. If you changed config or fixed a dependency, restart the session (Claude Code) or the desktop app (Cowork).

---

### Gmail / Google Workspace

| Symptom | Cause | Fix |
|---|---|---|
| `gmail_search_messages` returns empty | Query syntax wrong or date format mismatch | Use Gmail search syntax: `after:2026/04/01`, not ISO dates. Test the query in Gmail's web search bar first. |
| Authentication error / 401 | OAuth token expired | Re-authenticate via the OAuth flow. Note: if your OAuth app is in Testing status, Google expires refresh tokens after 7 days regardless of activity — publish the app to stop this. |
| 403 "insufficient permissions" | Token missing required scope | Re-run OAuth and ensure `gmail.readonly` (or `gmail.modify` for drafts/send) is granted. |
| 429 / rate limit | Too many API calls in a short window | Reduce fetch windows, narrow queries, add 2-second pauses between batch reads. |
| `gmail_create_draft` fails silently | Token has read-only scope | You need `gmail.compose` or `gmail.modify` scope. Re-authorize. |
| Server starts but tools list is empty | Google Cloud project API not enabled | Go to Google Cloud Console > APIs & Services > enable Gmail API and Calendar API for the project linked to your OAuth client. |

**Diagnostic step:** Run `gmail_get_profile` first. If that works, auth is fine and the problem is in query syntax or scope. If it fails, the token is bad.

---

### Google Calendar

| Symptom | Cause | Fix |
|---|---|---|
| Event creation succeeds but event doesn't appear | Wrong calendar ID | Call `list_calendars` to get the correct ID. The primary calendar ID is usually the user's email address. |
| Events missing from `list_events` | Query window too narrow or wrong timezone | Specify timezone explicitly. Default may differ from your local zone. |
| "Not Found" on event operations | Calendar ID contains special characters not URL-encoded | Use the ID exactly as returned by `list_calendars`, not a display name. |
| Write operations return 403 | Token has read-only scope | Re-authorize with `calendar.events` scope (not just `calendar.readonly`). |

---

### Microsoft 365 / Outlook

| Symptom | Cause | Fix |
|---|---|---|
| 401 on any call | Azure AD token expired | M365 tokens expire after 60–90 minutes. The server should auto-refresh; if it doesn't, restart the server process. |
| `outlook_email_search` returns nothing | Search syntax differs from Gmail | M365 uses OData `$filter` or KQL syntax, not Gmail query strings. Use `subject:meeting` not `subject:(meeting)`. |
| "Insufficient privileges" / 403 | App registration missing required Graph API permission | In Azure Portal > App registrations > API permissions, add the needed delegated or application permission (e.g., `Mail.Read`, `Calendars.ReadWrite`). Admin consent may be required. |
| Tenant mismatch errors | Personal vs. work account confusion | Ensure the OAuth flow targets the correct tenant (common, organizations, or a specific tenant ID). |
| Server starts but only some tools appear | Server version doesn't cover all M365 services | Check you're running the latest server version. Some community servers only cover mail, not calendar or Teams. |

**Diagnostic step:** Call any read-only tool (like `outlook_email_search` with a simple query). If auth works for read but not write, it's a permissions issue, not a token issue.

---

### Atlassian (Jira + Confluence)

| Symptom | Cause | Fix |
|---|---|---|
| "Site not found" or 404 | Wrong site URL in configuration | The site URL must be your Atlassian cloud domain: `https://yourcompany.atlassian.net`. No trailing slash. |
| JQL queries return empty | JQL syntax error treated as zero results | Test your JQL in Jira's issue search first. Common mistake: unquoted strings with spaces. |
| `createJiraIssue` fails with 400 | Missing required field for that project's issue type | Each project/issue-type can have mandatory custom fields. Fetch the create metadata first or check the project's field configuration. |
| 401 after working previously | API token revoked or email changed | Regenerate the token at id.atlassian.com > Security > API tokens. Update the server's `env` block in your MCP config. |
| Confluence page creation fails | Space key wrong or doesn't exist | Space keys are case-sensitive uppercase strings (e.g., `ENG`, not `eng` or `Engineering`). |

---

### Filesystem

| Symptom | Cause | Fix |
|---|---|---|
| "Path not in allowed list" | Requested path not in server args | Add the directory to the `args` array in your MCP config. The server only exposes explicitly listed paths and their children. |
| "Permission denied" | macOS file permissions or TCC restriction | Check Finder > Get Info permissions. On macOS, some folders (Desktop, Documents) require explicit app access in System Settings > Privacy. |
| Symlinks not followed | Server doesn't resolve symlinks by default | Add the symlink's real target path to the allowed list, or use the resolved absolute path in your skill. |
| Large file read hangs or times out | File exceeds server buffer | Avoid reading more than ~100 KB of text (about 25,000 tokens) through one MCP call; page or filter it, or use the Bash tool / `head`/`tail` for large files. |

The ~100 KB rule of thumb comes from the result cap: Claude Code warns at 10,000 tokens of MCP result and caps a result at 25,000 tokens by default. Raise the cap for a session with `MAX_MCP_OUTPUT_TOKENS`, or — if you write the server — set a per-tool ceiling of up to 500,000 characters via `_meta.anthropic/maxResultSizeChars`. Raising either is a last resort: a tool that returns 25,000 tokens is usually a tool that should be filtering server-side.

---

### Claude in Chrome

| Symptom | Cause | Fix |
|---|---|---|
| Tools unavailable at session start | Extension disconnected or Chrome not running | Open Chrome. Click the Claude extension icon to reconnect. Restart Claude Code after reconnecting. |
| `navigate` times out | Page load takes too long (heavy SPA, auth redirect) | Increase patience; if a page requires login, complete the login via extension tools first, then navigate. |
| `read_page` returns empty or partial content | Page content loaded dynamically after initial render | Wait 2–3 seconds after navigate, or use `javascript_tool` to check for a specific element before reading. |
| "Target closed" error | Tab was closed externally while the assistant was using it | Call `tabs_create` to open a fresh tab and retry (confirm exact tool names by asking the assistant "what tools do you have?"). |
| Extension version mismatch | Extension auto-updated, breaking protocol | Update Claude Code to the latest version. If still broken, uninstall and reinstall the extension. |

---

### Computer Use

| Symptom | Cause | Fix |
|---|---|---|
| Click/type blocked with tier error | App is in a restricted tier | Browsers are read-only (use Claude in Chrome). Terminals are click-only (use Bash tool for commands). |
| `request_access` denied | User declined the permission prompt | Ask the user to approve access. Explain which app you need and why. |
| Clicks land in wrong position | Screen resolution or scaling mismatch | Call `screenshot` to verify coordinates visually. On Retina displays, coordinates are in logical (not physical) pixels. |
| `open_application` says app not found | App name doesn't match macOS bundle name | Use the exact name from /Applications (e.g., "Google Chrome" not "Chrome", "Microsoft Teams" not "Teams"). |
| Screenshot shows stale content | Animation or transition in progress | Call `wait` with 1–2 seconds before taking the screenshot. |

---

### Common Misconfigurations

These mistakes cut across servers and cause silent failures:

| Misconfiguration | Effect | Fix |
|---|---|---|
| Tool name in skill doesn't match actual tool | the assistant improvises a different approach or errors | Ask *"What MCP tools do you have?"* and copy the exact name into your skill. Tool names change between server versions. |
| Expired OAuth token in MCP config | Server starts but every call returns 401 | Re-run the OAuth flow. Don't manually paste tokens that will expire — use refresh-token-based setups where possible. |
| Wrong `env` variable name | Server launches but can't authenticate | Check the server's README for the exact variable names. `GITHUB_TOKEN` vs `GITHUB_PERSONAL_ACCESS_TOKEN` matters. |
| Credentials in `AGENTS.md`/`CLAUDE.md` instead of the MCP config | Keys exposed in session output and potentially git | Move credentials to the server's `env` block or a `.env` file. Add `.env` (and `.mcp.json` if it holds secrets) to `.gitignore`. |
| Server args missing required path/URL | Server starts but scopes are empty | Filesystem needs explicit paths; Atlassian needs the site URL. Check args match the server's expected positional arguments. |

---

## Rate Limits and Backoff

Most MCP servers proxy external APIs with rate limits. Hitting a limit mid-task silently degrades results — a search returns nothing, a batch of reads stops halfway. Key limits:

| Server | Limit | Practical impact |
|---|---|---|
| Gmail API | ~250 quota units/second; daily quota varies by account type | Reading 50 emails in rapid succession can hit the per-second limit. Batch in groups of 10 with short pauses. |
| GitHub API | 5,000 requests/hour (authenticated) | Rarely hit in normal use. Watch out when scanning many repos or issues in a loop. |
| Google Calendar | Check Google's current per-minute Calendar quotas | Fine for personal use. Can be hit by tasks that poll calendars in a tight loop. |
| Slack | Slack Web API limits are per-method (e.g. ~1 message/second/channel for posting) | Read operations are more generous. Writing (posting messages) is throttled aggressively. |

**Pattern for skills that use MCP tools:**

Add this to any skill step that calls an external MCP tool:

```markdown
If the tool call fails with a rate limit or timeout error:
  1. Wait 5 seconds and retry once.
  2. If it still fails, log the error and skip this step gracefully.
  3. Do not retry more than once — repeated retries waste tokens and rarely succeed.
```

**Reducing API pressure:**
- Use search filters to narrow results before fetching (e.g., `after:2026/04/01 label:inbox` instead of fetching all mail)
- Fetch only the fields you need (subjects and dates, not full message bodies) when scanning
- Batch related queries into a single broader search rather than many narrow ones

---

## Error Handling Patterns

When an MCP tool fails, choose one of three responses based on the failure type:

**Retry** — for transient errors (timeouts, rate limits, 5xx). Retry once after a short pause. If still failing, fall through to skip or abort.

**Skip gracefully** — for non-critical data. Log what was skipped and continue. Example: a daily briefing that can't fetch calendar events should still deliver the email summary.

**Abort with log entry** — for errors that make the rest of the task meaningless (an auth or permission failure on the task's critical source, critical data source empty). Log clearly and stop.

**Template instruction block** — paste this into any skill that calls MCP tools:

```markdown
## Error handling
- Transient errors (timeout, 429, 5xx): retry once after 5 seconds. If still failing, skip and note in output.
- Auth errors (401, 403): stop calling that tool for the rest of the run and log "[tool name] auth failed — check token in the MCP config." If that tool is the task's critical source, abort; otherwise continue and name the missing source at the top of the output.
- Empty results when data is expected: note in output ("Calendar returned no events for this period — verify calendar ID"). Continue with available data.
- Do not retry more than once. Do not silently swallow errors — always surface what happened.
```

---

## Giving This to an Assistant

**To audit your current MCP setup:**
> *"What MCP servers do I have configured? List the tools each one exposes and flag any that seem misconfigured."*

**To set up a new server:**
> *"Read 05_MCP_SERVERS.md and help me set up the filesystem MCP server so the assistant can read my Documents folder."*

**Faster alternative:** `tasks/setup-mcp.md` audits your current setup and guides you through adding new servers end-to-end without reading the guide first.

**To check what's needed for a skill:**
> *"I want to build a skill that checks my Gmail for action items. Read 05_MCP_SERVERS.md and tell me what MCP server I need and what tools it uses."*
