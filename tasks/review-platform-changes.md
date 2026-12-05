# Task: Review Platform Changes Against the Guides

> **Cluide maintenance task** — run this after every model launch, or monthly, whichever comes first.
> `Run tasks/review-platform-changes.md`

## Runtime route

Name the target surface and available tools before running steps. Claude-only policy lives in `CLAUDE.md`; Codex uses `AGENTS.md`; dual-platform shares `AGENTS.md` through a thin Claude adapter. References below to editing project rules mean that selected policy, not duplicated adapters. ChatGPT source projects use project instructions and dated sources; without write access, return replacement artifacts and record refresh as pending.

Execute only the selected native branch. Claude commands/settings/hooks are Claude-only; never install them as an OpenAI fix. Missing access is **unverified**; an unnecessary capability is **N/A**. Use an available, permitted question tool or concise chat, reusing existing answers and authorization. Unattended runs record unresolved decisions. Report applied versus drafted changes and fresh-session verification per supported surface; untested is not passed.

## Purpose
Detect what Anthropic, OpenAI and Google have shipped since Cluide's last sweep — in Claude Code, Cowork, claude.ai, the
Claude API, ChatGPT projects/apps/tasks, Codex, the OpenAI API, Google Antigravity, the Gemini app, the Gemini API and the MCP specification — and turn it into findings against the guides, tasks, skills and
templates. Every "as of <month>" in this repo was placed by hand and has no owner; a price, a default
mode or a "not supported" statement goes stale silently, and nothing internal to Cluide can catch it.

This is the outward-facing leg of a three-way maintenance loop:

| Task | Direction |
|------|-----------|
| `review-tasks.md` | A Cluide **guide** changed → flag the tasks, skill bundles and templates that drifted |
| `harvest-from-projects.md` | A live **project** evolved → flag the patterns Cluide does not yet capture |
| `review-platform-changes.md` (this task) | The **platform** moved → flag the claims Cluide makes that are no longer true, and the features it does not yet cover |

## Hard rules

- **Read-only until Step 6.** Steps 1–5 change nothing; the findings report is the deliverable.
- **Primary sources only** for anything that lands in a guide. A blog summary can point you at a change;
  the sentence you write cites the relevant vendor’s official page that states it.
- **A claim you cannot re-verify is a C finding, not an edit.** Write "re-verify" with the date, never a
  plausible replacement value.
- **Consumed surface stays append-only** (see `AGENTS.md`, *Branching and Releases*, check 4). A platform rename never renumbers a guide,
  a dimension or a task file.

---

## Instructions

> **Clarifying questions:** use an available question tool when the runtime permits it; otherwise ask concisely in chat. Reuse answers already supplied.

### Step 1 — Fix the boundary

The sweep covers everything shipped since the last one. Take the later of:

```bash
git log -1 --format='%ad %s' --date=short "$(git describe --tags --abbrev=0)"   # last release
git log -1 --format='%ad %s' --date=short --grep='Platform sweep'                 # last sweep commit
```

Fix the boundary **per platform**, not once. A sweep commit may cover only one vendor (every sweep before 2026-09-21 covered only Anthropic, and Google was first added on 2026-10-15 outside a sweep), so read the versions a "Platform sweep" subject names and treat any platform it does not name as unswept since its last dated check (for OpenAI and Google, the "checked" dates in Guide 35 §9). Record the boundary date and the versions separately for each platform at the boundary (product/app versions and available models) from the previous sweep's report if one exists under `development/reviews/`. Read that report's **Carried forward** list first: its items are open findings, not history.

### Step 2 — Read the sources, boundary forward

Fixed list. Read each page from the boundary date to today; do not sample.

| Source | What it settles |
|--------|-----------------|
| https://code.claude.com/docs/en/whats-new (weekly digest) and https://code.claude.com/docs/en/changelog; for exact wording and version numbers, grep https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md | Claude Code CLI, Desktop, web, Agent SDK: commands, flags, settings, hooks, subagents, skills, memory, permission modes. The digest can lag the changelog, and a fetched summary of the long changelog page can truncate it or misattribute versions, so quote from the raw file. A fetch tool may stop at about 100,000 characters; where the shell reaches `raw.githubusercontent.com`, download the whole file with `curl` instead. The raw file carries no dates: take them from the desktop changelog's "Bundled Claude Code version" lines. The digest index can stop months behind (in November 2026 it ended at the week of 7 September, and it still did on 2026-12-05), so never treat it as the boundary |
| https://claude.com/docs/cowork/changelog (raw: append `.md`) and the pages under https://claude.com/docs/cowork/ | Cowork: projects, scheduled tasks, Dispatch, plugins, folder access, permission prompts. Take each entry's release from the raw file: a fetched summary has attached entries to the wrong release. Compare desktop releases by date: the version string jumped from v2.42304.2 (2026-10-19) to v3.1623.0 (2026-10-20) and v4.29.0 (2026-10-27), and again to v18.19841.1 (2026-12-01) |
| https://claude.com/changelog (the former release-notes article, https://support.claude.com/en/articles/12138966-release-notes, redirected here when checked on 2026-12-05; the list is paged, so follow "View more" back to the boundary) | claude.ai and the apps: memory, artifacts, connectors, Claude in Chrome, plan changes. A plan can be renamed without a release note (Max 20x became Ultra in November 2026: https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan), so also compare the plan names in the Help Center's collection list |
| https://code.claude.com/docs/en/claude-projects and https://support.claude.com/en/articles/9517075-what-are-projects | Projects with a Project coordinator: what a cloud thread loads (instructions, repository `CLAUDE.md`, project memory; not `.mcp.json` or `.claude/settings.json` hooks and permission rules), project settings, plans and organisation switches, classic projects and the upgrade. The two pages disagreed on 2026-12-05 about who upgrades a classic project and what comes along; record both until one changes |
| https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile, https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans and https://support.claude.com/en/articles/14479288-claude-cowork-architecture-overview | Cowork: where sessions run (cloud or the computer) per plan, where projects are saved (in October 2026 a support article was more current than the Cowork docs page on where projects live; prefer the later dated source and record the conflict), how a cloud session reaches local folders, where scheduled tasks run. Changes here have reached no changelog (the 2026-10-06 move of Pro and Max to cloud-only sessions appeared only on these pages), and they show a relative "Updated …" (the exact date sits in the hover tooltip, and it is a last-edit date, not when a change took effect), so record the checked date and diff the wording against the previous report |
| https://platform.claude.com/docs/en/release-notes/overview and https://platform.claude.com/docs/en/about-claude/pricing | Model launches, retirements, prices, context windows, effort levels, API features |
| https://learn.chatgpt.com/docs/changelog (ChatGPT and Codex changelog), https://learn.chatgpt.com/docs/whats-new and https://help.openai.com/en/articles/6825453-chatgpt-release-notes | OpenAI product documentation and ChatGPT releases; follow current links to Codex and project-source behavior. The help.openai.com pages in this table refused automated fetches in four consecutive sweeps (2026-10-15 to 2026-12-05): when that happens, ask the user to open them, and record the facts that rest on them as re-verify, not as checked |
| https://learn.chatgpt.com/docs/agent-configuration/agents-md and https://learn.chatgpt.com/docs/build-skills | Codex instructions, nested discovery, limits and native skill metadata |
| https://learn.chatgpt.com/codex/extend/mcp, https://learn.chatgpt.com/codex/permission-modes and https://learn.chatgpt.com/docs/agent-approvals-security | Codex MCP configuration, effective sandbox and approval controls |
| https://learn.chatgpt.com/codex/automations and https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt | OpenAI Scheduled tasks (ChatGPT and Codex; the Codex page's URL still says automations) and Team Tasks; verify each surface separately |
| https://learn.chatgpt.com/codex/projects (local projects) and https://help.openai.com/en/articles/10169521-projects-in-chatgpt (cloud projects) | Local-project folders and primary-folder discovery; cloud project instructions, sources, memory and refresh behavior |
| https://learn.chatgpt.com/codex/customization/memories | ChatGPT memory versus local Codex memory |
| https://agentskills.io/specification | Skill frontmatter limits every host inherits (`name`, `description` length) |
| https://developers.openai.com/api/docs/changelog and https://developers.openai.com/api/docs/pricing | OpenAI API changes, current model identifiers, deprecations and API pricing; not subscription allowance |
| https://antigravity.google/docs/changelog and the pages under https://antigravity.google/docs/ (rules, skills, mcp, hooks, permissions, and models, which changed twice in the four weeks to 2026-11-11) | Google Antigravity app, CLI (`agy`), IDE, IDE extensions and SDK: instruction files, size limits, skills paths, MCP, hooks, permissions, models by plan. The changelog versions the five tracks separately; record all five. Fetch with `curl --compressed`: an uncompressed fetch returns unreadable bytes |
| https://gemini.google/release-notes/ and the Gemini Apps Help pages under https://support.google.com/gemini/ | Gemini app: models per plan, skills (replacing Gems), notebooks, memory, scheduled actions |
| https://aistudio.google.com/docs/changelog, https://aistudio.google.com/docs/pricing, https://aistudio.google.com/docs/custom-agents and https://aistudio.google.com/docs/deprecations (the former `ai.google.dev/gemini-api/docs/` pages now redirect there; a fetch tool that does not follow cross-host redirects, or serves a cached copy, can read stale prices) | Gemini API: model IDs, prices, deprecations, the managed agent's `.agents/AGENTS.md` loading |
| https://geminicli.com/docs/changelogs/latest/ | Gemini CLI, a legacy surface for consumer plans since 2026-06-18; read it only while Cluide still documents it |
| https://modelcontextprotocol.io/specification (latest changelog) | MCP transports, deprecations, auth |
| https://code.claude.com/docs/llms.txt | Index of Claude Code pages, including each weekly `whats-new` digest; use it to find pages the table does not name |

The desktop changelog groups entries under General, Code, Cowork and 3P. **3P entries describe
organisation-managed third-party-platform deployments**, not consumer accounts; say so when citing one.

Write a dated change list to `development/reviews/YYYY-MM-DD-platform-changes.md`: date, product, change,
one-sentence meaning, source URL, checked date, affected surfaces and verification result. This is bulk reading — dispatch it per source to the cheap tier (see
Dispatch below) and keep the judgement for later steps.

### Step 3 — Build the claim register

The guides mark their own version-sensitive statements. Grep them:

```bash
git ls-files -z '*.md' | grep -zvE '^skills/[^/]+/references/[0-9]{2}_' | xargs -0 grep -HniE "as of (january|february|march|april|may|june|july|august|september|october|november|december) 20[0-9]{2}|verified (in )?[a-z]* ?20[0-9]{2}|currently|not (yet )?(supported|possible|available|documented)|research preview|rolling out|\\\$[0-9]+ ?/|per (1M|MTok)"
```

`git ls-files` lists every tracked Markdown file, including the nested templates, the top-level template files and the skills' own reference files; the `grep -v` drops only the numbered guide copies bundled under `skills/*/references/`, which are byte-identical to the root guides. Without git, report "not run", not "clean".

Add every statement of limitation ("cannot", "no way to", "only in Claude Code", "manual-only"): these
are the claims most often superseded. Each hit is one row: file, line, claim, product/surface, source URL, source date, checked date, verification result, category (model/pricing,
CLI, settings, hooks, permissions, memory, skills, agents, Cowork, MCP, API).

### Step 4 — Extract the reference facts

From the current reference pages, pull the authoritative lists into a scratch fact sheet and diff each
against the guide that carries it:

| Reference page | Guide(s) that must agree |
|----------------|--------------------------|
| Pricing table, model lineup, default model per plan | `10`, `16`, `17`, `tasks/audit-cost.md`, `CHEATSHEET.md` |
| Permission modes, settings keys and permission-rule syntax (including `Tool(param:value)` rules) | `09`, `12`, `20`, `tasks/setup-security.md`, `skills/security-review/`, `skills/dispatch/` |
| Hook events | `06`, `11`, `12`, `31` |
| SKILL.md frontmatter fields | `03`, `tasks/audit-skill.md`, `tasks/setup-skill.md` |
| Subagent frontmatter fields, model resolution order, fork mode, concurrency | `09`, `26`, `27`, `skills/dispatch/`, `templates/AGENT_STARTER_PACK/` |
| Memory (auto memory, account memory, project memory, the `import-memory` skill) | `04`, `14`, `17`, `33`, `34`, `35`, `tasks/audit-memory.md`, `tasks/setup-memory.md`, `tasks/retire-project.md` |
| `claude mcp` subcommands, result limits, MCP spec status | `05`, `15`, `tasks/setup-mcp.md` |
| Cowork project fields, scheduled tasks, folder access, where sessions run | `25`, `06`, `17`, `35`, `tasks/tune-instruction-layers.md`, `tasks/relocate-project.md` |
| Projects with a coordinator: identity fields, project instructions, what threads load, project memory, scheduled tasks in a project, pause/archive/delete, upgrade from classic projects | `04`, `09`, `10`, `12`, `17`, `25`, `33`, `34`, `35`, `tasks/tune-instruction-layers.md`, `tasks/onboard-project.md`, `tasks/retire-project.md`, `tasks/audit-memory.md`, `templates/PROJECT_TEMPLATE/PLATFORM_SETUP.md` |
| Artifacts, Claude in Chrome | `19`, `05`, `12`, `22` |
| Print mode flags (`claude -p`), `claude plugin eval` availability and case format, `/skill-doctor` | `31`, `tasks/setup-behaviour-tests.md` |
| `CLAUDE.md` locations, imports and the loaded-files view | `01`, `25`, `35`, `tasks/setup-dual-platform.md` |
| Google: Antigravity rule files and limits, skills paths, MCP and hooks files, models by plan; Gemini app features | `35` (§9 Google subsection and Google routes), `01`, `03`, `PLATFORM_SETUP.md`, `README.md` skill install line |

Re-check **every** Guide 35 §9 row for every platform using its current official source. Follow official redirects; an inaccessible page or absent product detail is a C finding, never a silent pass. Search every tracked Markdown file (the Step 3 file list) for dependent claims, not just Guide 35. Distinguish API billing, subscription allowances and measured runtime usage.

### Step 5 — Findings report

Write `development/reviews/YYYY-MM-DD-platform-currency.md` with four sections, each item carrying the
guide, line, the claim as written, what the source says, and the URL:

- **A. Wrong now** — a reader following the guide gets the current platform wrong.
- **B. Stale or incomplete** — still usable, but missing what a reader now needs.
- **C. Could not verify** — no primary source either way; name the test or re-check that would settle it.
- **D. Process** — new sources to add to the table above, name collisions, repository state.

Close with a change plan grouped into PR-sized units (one branch per unit; the merge gate in `AGENTS.md`
requires each to be a whole change) and the registration touchpoints each unit needs. A unit that adds a
`tasks/` file grows the consumed surface: say so, because the next tag is then minor, not patch.

End the report with a **Carried forward** list: every B or C finding this run does not apply, so the next run starts from it rather than rediscovering it.

Present the report and **stop**. Ask which units to apply.

### Step 6 — Apply with approval

For each approved unit: branch from `main`, apply the edits, mirror every changed guide byte-identically
into every `skills/*/references/` copy that carries it (the bundled `00_INDEX.md` takes the same patch
with links stripped per `review-tasks.md` step 4a), run `review-tasks.md` steps 4a and 4c, re-stamp every touched
"as of" marker with the sweep month, and update the "Guides last reviewed" month in `README.md` line 3. Put the boundary for the next run into the commit subject:

```
Platform sweep 2026-12a: <what changed> (Claude Code v2.1.337, desktop v18.35363.2, Codex CLI 0.174.0, Antigravity app v2.38.0, CLI v1.5.16, IDE v2.10.0, SDK v0.1.24)
```

Name every platform the sweep covered. A platform missing from the subject counts as unswept at the next run (Step 1).

### Step 7 — Confirm

Tell the user which sources were read and to what date, how many claims were checked, the A/B/C/D counts,
what was applied, and what stays open in C with its test. Remind them the account-installed copies of any
edited skill (`dispatch`, `security-review`, `git-guru`) must be reinstalled from the repo to take effect. Claude Code v2.1.275 and later syncs skills enabled on the claude.ai account into terminal sessions, so one account reinstall also reaches those sessions; a Codex or ChatGPT copy is a separate install.

---

## Dispatch

Use the current runtime's supported delegation policy. On Claude, apply the repository's Claude dispatch rules; on OpenAI or Google, retain the configured model unless the user requested a supported alternative. Source extraction may be delegated only when the host permits it; every shipped claim is checked against its cited primary source by the reviewer. Record routing under `development/` without inventing cross-vendor model equivalents.

## Scheduled-task variant

Run read-only through Step 5 under one named scheduler owner (Cowork or Codex app when available), with explicit folder/source and web access, timezone, stable job ID and run deduplication. Record findings and notify only on a meaningful change or required action. Do not edit published content unattended. Inventory both platforms before registration; use `setup-scheduled-task.md` for registration and handoff. Model launches trigger an extra review; cadence alone does not justify a release.
