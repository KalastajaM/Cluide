# 25 — Project Instruction Layers

> A project needs an identity, instructions available before sources are read, and an authored policy. These layers differ across classic Claude projects, Claude projects with a Project coordinator, ChatGPT projects and Codex. Keep the shared contract versioned and verify each native entry point; a mirror records configuration but does not apply it. Google surfaces (Antigravity and the Gemini app) follow the same principle; their mechanisms are listed in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts), documented and not yet tested.

## The three layers

| Layer | Classic Claude project (chat / Cowork) | Claude project with a coordinator | ChatGPT uploaded-source project | Codex repository session |
|---|---|---|---|---|
| Identity | Project name and description | Name, icon and one-line goal; no description | Native project identity and project instructions | Selected repository/workspace and task |
| Bootstrap | Project instructions request the accessible policy | Project instructions (up to 16,000 characters), sent to the coordinator and every new thread | Project instructions name the uploaded/connected policy revision | Native `AGENTS.md` discovery; inspect overrides |
| Authored policy | Shared `AGENTS.md` via `CLAUDE.md` adapter in a connected folder, or explicit source read | Repository `CLAUDE.md` importing `AGENTS.md`, loaded by every cloud thread; uploaded files are copies | Authored policy supplied as a project source; refresh manually | Shared root `AGENTS.md` and scoped descendant instructions |
| Native continuity | Account and project memory, chats and settings | Claude-written project memory, threads, cloud environment | Platform's own memory, chats and source access | Runtime-local state and settings |

The invariant is one authored policy, not one universal loader. App fields can provide a bootstrap when files are unavailable; repository files provide reviewable history. Never assume a project description is injected into another product's prompt or that every app has the same fields.

The shared examples below use `AGENTS.md`; a Claude-only project can substitute its canonical `CLAUDE.md`. The folder-bridge example is Cowork-specific, and projects with a coordinator have [their own section](#projects-with-a-coordinator). For ChatGPT, use its project instructions and accessible sources; for Codex, use the native instruction chain. See [Guide 01](./01_PROJECT_INSTRUCTIONS.md) for the contract's contents and [Guide 35](./35_DUAL_PLATFORM_PROJECTS.md) for current product facts. Official loading/source documentation checked 2026-09-14: [OpenAI projects](https://learn.chatgpt.com/docs/projects), [Codex instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [Claude memory and instructions](https://code.claude.com/docs/en/memory).

---

## The description field

One to three sentences stating what the project is and does, naming the domain entities involved. It helps you recognize the project; on surfaces that provide it to the assistant, it also orients the session. Verify that behaviour per product.

A good description:

- starts with what the project does, not how ("Tracks tax, ownership, and tenancy details for the family's properties…");
- names the concrete entities (accounts, parcels, people, systems) that make it unmistakable which project this is;
- contains no rules — behavior belongs in the instructions field or AGENTS.md;
- is unique. A duplicated or copy-pasted description is not cosmetic: it can misidentify the project wherever the product supplies it as context.
- fits the actual field limit shown by the current product; do not copy a Cowork character limit into ChatGPT or Codex guidance.

The failure mode to guard against: a wrong description (stale after the project's purpose shifted, or accidentally pasted from another project) can supply a stale project identity, and because the field is unversioned nothing in git will ever show it changed. Three fixes, cheapest first: a periodic scan of the project list; the settings mirror below, which puts a checkable copy in the project's `PLATFORM_SETUP.md`; and an audit that reads the field directly (see *Reading the app-side fields*) — the only one that catches a description you never look at.

A project with a Project coordinator has no description field. Project settings > General holds a name, an icon and a one-line goal instead ([Project settings reference](https://code.claude.com/docs/en/claude-projects#project-settings-reference), checked 2026-12-05). The same rules apply to the goal: what the project does, not how; the concrete entities; unique; no rules. The documentation does not say whether the goal reaches threads, so treat it as identity and put anything a thread must know in the instructions.

## The project instructions field

Only things that must hold from the first token of the session, before any file is read:

1. **Bootstrap**: where the real rules live and that they must be read first — "Read AGENTS.md in this project folder in full before doing anything else."
2. **Mount verification**: confirm the folder(s) this project depends on are actually connected, by name, and stop and ask rather than proceed on assumptions if one is missing.
3. **Hard safety rules**, deliberately restated from AGENTS.md: never send, sign, pay, file, trade, or edit the live system. This is the one sanctioned duplication across layers (see below).
4. **Session-level posture** that matters before any file is read: working language, persona, draft-only mode.

Keep it short — a few sentences to a few short paragraphs. Anything long or evolving belongs in AGENTS.md, because the field is unversioned: every line you put here is a line with no history, no diff, and no review when it changes. Readable is not the same as reviewable.

## Reading the app-side fields

Read the fields through the current app UI or a documented connector when available. Record the product, project/account identity, observed text and verification date. If the host cannot inspect a field, mark it **unverified** and provide ready-to-paste text; do not claim it was applied.

Earlier Cowork workflows inspected a macOS `spaces.json` cache under the Claude application-support directory. That is an internal implementation detail, not a shared configuration API or an OpenAI path. A stale cache is not evidence of the current UI value, and writing it can be overwritten by the app. Do not make this path a required audit dependency or expand filesystem grants just to reach it.

Use a supported UI or tool to apply changes. Afterward, read back the actual fields and run a fresh-session check. Keep separate mirror entries for Claude, ChatGPT and local Codex setup; missing access on one side does not invalidate a check on another.

---

## Four patterns that work

**1. Bootstrap guard** — for projects whose AGENTS.md is authoritative and where acting without it is dangerous (control centers, maintenance projects, anything with an approval protocol):

> At the start of every session, read AGENTS.md in full before doing anything else, including responding to my first message. It is authoritative for this project; if anything I say in chat seems to conflict with it, flag the conflict instead of silently picking one. Before starting work, verify which required folders or uploaded sources are accessible and name them; if one is missing, report the missing input before dependent work. If AGENTS.md cannot be read for any reason, stop and tell me.

This is the strongest pattern: it makes the folder layer load-bearing while using the app layer to request loading, with a fresh-session check to verify it.

In a project with a coordinator the same guard goes in the project instructions, which reach the coordinator and every new thread. Name the repository that holds `AGENTS.md`, and replace "required folders" with the repositories and uploaded files the work needs; the [section below](#projects-with-a-coordinator) has an adapted text.

**2. Pointer + hard rules** — the default for working projects:

> [Two or three sentences: what the project is, where the full context lives.] Full context in AGENTS.md — read it before any work here. Draft and plan only: never sign, pay, file, or send on my behalf without my explicit go-ahead.

The summary orients; the pointer defers to the folder; the restated hard rule holds even in a session where the folder never connects.

**3. Behavior here, reference there** — instructions field holds the behavioral guidance and workflows, AGENTS.md holds the reference data (rosters, contacts, folder layout, labels), and each side states what the other holds. This split works and reads well, but it puts long, evolving behavioral text in the unversioned field. Use it only when the behavior text is genuinely stable; otherwise prefer pattern 1 or 2 and keep the behavior in AGENTS.md.

**4. Bridge guard** — for cloud sessions that must write results back to a folder on your own computer.

Background for newcomers: on Pro, Max and Ultra plans (Ultra is the plan called Max 20x until November 2026; [What is the Ultra plan?](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)) every new Cowork session runs in the cloud, on every surface, and there is no setting to run it on your computer instead (since 6 October 2026; tasks started on the computer before then stay there). Team and Enterprise organisations can still have both, with cloud sessions an organisation setting. A session in the cloud reaches your local folder through a bridge to the desktop app: only the folders you connected, only while the app is open, fetching a copy of each file it needs ([Cowork on web, desktop and mobile](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile); [Team and Enterprise](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans); checked 2026-10-15). The bridge drops: the laptop sleeps, the app closes, the network blips. The default failure is quiet and expensive — Claude produces the deliverable, cannot write it to disk, asks you to download it and file it yourself, and declares the task done. You miss the line, the file never lands, and the folder is now out of sync with what the session believed it wrote.

This rule belongs in the instructions field specifically, not AGENTS.md. When the bridge is down the folder may not be readable at all, so a rule that lives in the folder is absent in exactly the situation it exists for.

> Before starting any work whose output must be saved to my folder, verify the connection to my computer by listing the project folder. If that fails, tell me before doing the work, not after.
> A file is not delivered until the write to my folder has been confirmed by the tool that performed it or by listing the folder. Writing it into your own workspace is not delivery.
> If a write fails: send the file into the chat anyway so it exists, retry once later in the session, and if it still fails, end your reply with an `UNCOMMITTED` list naming each file and the exact path it was meant to land in. Never close a task by asking me to download and file something myself as though that were the normal path — say plainly that the connection failed and what is outstanding.

The three clauses fail at different moments on purpose. The first fails in seconds instead of after the work. The second closes a false-done: producing a file is not delivering it, and the tool that performs the write reports whether it landed, so this is checkable rather than assumed. A tool's own success report has not always been enough: before Claude Code v2.1.300 the ordinary Write and Edit tools in a Cowork cloud session could report success for a path on your computer when the file never arrived ([changelog](https://code.claude.com/docs/en/changelog)). Listing the folder after the write is the confirmation that cannot be fooled that way. The third converts a silent drop into a named list you can act on. A retry only helps if the desktop reconnects during the session; when it does not, the `UNCOMMITTED` list is what makes the loss recoverable instead of invisible.

On Pro, Max and Ultra the bridge is now in the path for every session that touches a local folder, so treat this guard as the default for any project whose output lands in a connected folder, not as a special case. Where your organisation still offers sessions on your computer (Team and Enterprise local mode, including the HIPAA configuration), a task that mostly reads and writes files in one local folder can run there instead, with no bridge in the path at all. Where it runs is chosen when it starts, so that is a decision to make up front rather than a recovery step.

In a project with a coordinator, the guard applies to threads that run on your computer through Remote Control and to any session given access to a folder there: such a thread pauses while the computer sleeps and stops if the desktop app or `claude remote-control` quits ([Run a thread on your own computer](https://code.claude.com/docs/en/claude-projects#run-a-thread-on-your-own-computer), checked 2026-12-05). Cloud threads never touch your folder. They work on cloned repositories and uploaded copies and deliver through branches, pull requests or the project's Context tab, so there the check is that the push or the delivered file landed.

**Empty instructions** are acceptable only when the description is accurate, AGENTS.md is strong, and nothing safety-critical depends on the folder being connected. For any project with real-world stakes — money, medical data, legal filings, a live external system — do not leave the field empty: restate the one hard rule there (pattern 2), so a session with a failed or missing mount still has the guardrail.

## OpenAI Bootstrap and Source Refresh

For a ChatGPT project, a short project-instructions bootstrap can say:

> Read the supplied `AGENTS.md` policy and the source revision record before using project material. Identify missing sources before making claims about them. Follow the project output contract and state whether a result was only drafted, delivered as a file, or written to an authorized destination.

Upload the policy and only the sources needed by this project. Record the commit or dated revision in the *Applied settings and sources* table in `PLATFORM_SETUP.md`. After changing the authored policy, replace the uploaded copy, read back the project instructions and test a fresh chat against a prewritten expected result.

For Codex, the bootstrap is the repository instruction chain, not a ChatGPT project field. Open the intended directory, inspect `AGENTS.override.md` files that may supersede `AGENTS.md`, and start a fresh session after instruction changes. Keep account-level Codex defaults and project rules non-overlapping. A ChatGPT project's native memory is not proof that a local Codex session received its instructions.

Mirror example (one entry per surface in that table, or in `UI-FIELDS.md` when the texts are too long for it):

```text
Surface: ChatGPT uploaded-source project
Project: <name>
Policy revision: <commit or date>
Instructions: <verbatim applied text>
Applied/read-back date: <date, or not applied>
Fresh-session result: <pass / fail / untested, with evidence>
```

---

## Chat projects (no folder)

Chat and Cowork are merging. Pro, Max and Ultra accounts are moving, gradually, to one Claude experience in which any conversation can do what Cowork does, with no mode to choose and no way back to separate Chat and Cowork options; projects carry over and work in every conversation. The unified experience became generally available on Team on 2026-11-12 and on by default for eligible Enterprise organisations on 2026-11-16 ([changelog](https://claude.com/changelog); [Claude Cowork and chat are one Claude](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude); checked 2026-12-05). The support article no longer gives a date for organisations on third-party platforms; the 10 November 2026 date and the `desktopHome` admin setting recorded on 2026-10-15 ([desktop changelog](https://claude.com/docs/cowork/changelog), v2.31226.0) are *re-verify*. On an account that has it, whether a project has a connected folder decides which pattern applies, not the tab it was made in.

A project without a connected folder can still have uploaded policy sources. The instructions field must bootstrap those sources or carry the compact contract itself. Structure it like a compact project policy: purpose, what to establish before starting, the workflow, conventions, output rules. Headings and short sections work fine inside the field. Keep a copy of the field's text in a versioned location once it grows past a few paragraphs (for example a notes repo, or the mirror-block file of a related folder project) — losing it to an accidental edit is otherwise silent.

## Projects with a coordinator

Claude now has two kinds of project. A **classic project** in chat or Cowork groups conversations and reference files under a description and an instructions field, sometimes with a connected folder; the sections above describe it. A **project with a Project coordinator** (beta) is one long-running conversation in which Claude decides what becomes a thread. Each thread is a separate session: by default a Claude Code cloud session on its own branch, or a session on your own computer through Remote Control. Projects are available at claude.ai/code, in the desktop app and in the mobile app, not in the CLI or IDE extensions ([Projects](https://code.claude.com/docs/en/claude-projects), checked 2026-12-05). Its layers load differently:

| Layer | What receives it | Notes |
|---|---|---|
| Project instructions (Project settings > Memory, up to 16,000 characters) | The coordinator and every new thread, cloud or local | A change reaches new threads only, not threads already running |
| Repository `CLAUDE.md`, `.claude/CLAUDE.md`, `.claude/rules/`; skills, agents and commands under `.claude/` | Every cloud thread, from each repository added to the project | Path-specific rules do not load at start. A repository a thread adds to itself mid-task was not there at start, so neither was its `CLAUDE.md` |
| `.mcp.json`; hooks, permission rules and `env` in `.claude/settings.json` | No cloud thread | Cloud threads use account connectors, the cloud environment, auto mode and approvals inside the thread. Only a thread on your computer runs local hooks and rules |
| Project memory | Every cloud thread reads `MEMORY.md` at start | A thread on your computer starts with the instructions but without the memory files |
| Uploaded files and folders | Readable by cloud threads under `/mnt/project-files` | Copies, not links |

Two consequences. The thin `CLAUDE.md` adapter that imports `AGENTS.md` ([Guide 01](./01_PROJECT_INSTRUCTIONS.md)) does real work here: a cloud thread with the repository attached starts with the shared policy, without an instruction asking for it (one cloud thread was observed resolving the import on 2026-12-05). And a hard rule cannot lean on a repository hook or permission rule, because cloud threads ignore both ([Guide 12](./12_SECURITY.md) §3); restate it in the instructions and rely on in-thread approval.

**Project memory is a third, Claude-written layer.** Claude keeps notes about the project as files with a `MEMORY.md` index, writes them when asked to remember or forget something, and saves coordinator preferences there on its own. You can read the files and delete any except `MEMORY.md` in Project settings > Memory; if memory is off in your claude.ai settings, Claude can neither read nor save it. Do not let it become a second home for rules. A rule that belongs in `AGENTS.md` and is also remembered here has two owners, and they drift (the single-owner principle below). When a correction is really a rule, change `AGENTS.md` and keep memory for working notes. [Guide 04](./04_MEMORY_AND_PROFILE.md#project-memory-in-claude-projects-with-a-coordinator) places it among the other memory stores.

**Claude can change the instructions.** In a classic project the fields are yours to edit. Here you can also ask Claude to change the instructions, so the approval gate is now policy rather than a platform limit. Say in the instructions that Claude proposes a change as exact text and applies it only after your explicit approval in that conversation, then reads the live field back and updates the mirror. The field is still unversioned, so the mirror discipline below is unchanged.

**Preferences are not caps.** A coordinator preference such as "run at most two threads" is kept in project memory and followed, but the documentation says it is not a hard cap. A limit you need worded exactly and applied from the first thread belongs in the instructions.

**Uploads go stale.** An uploaded file is a copy; a change on your computer reaches the project only when you upload it again and choose Replace. An upgraded folder project loses its live folder: in an upgrade observed on 2026-12-05 the connected folder was not copied and stayed on the computer. So the instructions must say where the authoritative policy lives. A repository is the better home, because every cloud thread clones it fresh and loads its `CLAUDE.md`; an uploaded `AGENTS.md` needs a revision record like a ChatGPT source (above).

**What to put in the instructions.** Pattern 1, adapted:

> This project's authoritative policy is AGENTS.md in the <repository> repository. Read it in full before doing anything else; in a cloud thread it may already be loaded through CLAUDE.md, so confirm that it is. Before starting work, name the repositories and uploaded files the task needs and confirm each is present; if one is missing, say what is missing and stop. If AGENTS.md cannot be read, stop and tell me. Never merge, force-push, send, pay or file without my explicit go-ahead in the thread. Change these project instructions only after I have approved the exact text in this conversation.

Add where the work happens (repositories, branch, pull-request naming) if `AGENTS.md` does not already say it. The 16,000-character limit is a ceiling, not a target: everything long or evolving still belongs in `AGENTS.md`.

**Classic projects and the upgrade.** Classic projects keep working. On Team and Enterprise they can still be shared; a project with a coordinator cannot be shared with other members. How a classic project moves depends on the plan. On Team and Enterprise, a classic project stays classic unless its creator upgrades it from its page; the new project gets copies of the instructions, files and memory, an `UPGRADE-NOTES.md` file lists what was skipped, and the original is archived and can be restored; shared and archived projects cannot be upgraded ([Members keep classic projects](https://code.claude.com/docs/en/claude-projects#members-keep-classic-projects), checked 2026-12-05). On Pro, Max and Ultra, Anthropic has started moving existing projects itself, emails anyone who used the project in the last 30 days first, and says instructions, files, full chat history and scheduled tasks come along ([What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects), checked 2026-12-05). The two pages list different things as carried over (memory and an `UPGRADE-NOTES.md` file on one, chat history and scheduled tasks on the other); treat that as unresolved and check the result. In the upgrade observed on 2026-12-05, the classic project's memory arrived under `imported/` in project memory and earlier chats and Cowork tasks were listed and could be continued. After an upgrade, re-run the audit: check the goal (there is no description field), read back the instructions, move any rule in `imported/` memory to `AGENTS.md`, record where the policy now lives, and update the mirror. Rollout dates and plan availability are in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts).

## Keeping the app-side fields honest

The single-owner principle (Guide 23) applies across layers just as it does across projects: every rule and fact has exactly one home, and the only sanctioned duplication is a hard safety rule restated in the instructions field.

Because the fields are unversioned, the folder needs a record of them:

- **Settings mirror.** Keep the current text of both fields verbatim in the project folder — in the *Applied settings and sources* table in `PLATFORM_SETUP.md` (as `templates/PROJECT_TEMPLATE/PLATFORM_SETUP.md` ships it), with a last-verified date. A separate `UI-FIELDS.md` beside it is overflow, for texts too long for the table. A project from before the shared-policy layout may still carry a mirror block in `CLAUDE.md`: read it, but do not add one. This is documentation of an external surface, not a second copy of rules: the field is the live text, the mirror is the versioned record of it. Reading the live field tells you what it says today; only the mirror records its earlier reviewed form.
- **Update triggers.** When the shared policy's purpose or hard rules change, check the app-side fields the same session. When you edit a field in the app, update the mirror. Either direction without the other reintroduces the drift.
- **Audit checklist.** A maintenance sweep over a project should check: description (or goal, in a project with a coordinator) matches the project's current purpose and is not a duplicate of another project's; instructions contain a bootstrap or pointer plus the project's hard rule (or are deliberately empty for a low-stakes project); the mirror exists and matches the live field. Read the live values through an available supported surface; if that is unavailable, mark the comparison unverified and request only the missing field when needed.

`tasks/tune-instruction-layers.md` runs this checklist end to end.

## The account layers above the project

Account-level preferences and managed instructions sit above the project in product-specific ways. Claude account/Cowork preferences, ChatGPT customization and Codex global guidance are separate surfaces; editing one does not update the others.

Put broadly applicable style and identity preferences in the native account layer, and project-specific rules in the project policy.

Claude Code adds a layer of its own: a user-level instruction file that loads in every project on that machine (location and load order are in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts)). Treat it as part of the account layer. A broadly applicable rule lives either there or in the account preferences, not in both, and nothing project-specific goes in it. Two copies of one rule drift apart, and a project rule hidden in a user-level file reaches projects it was never written for. In Cowork the account-level instructions are yours to edit in Settings: since desktop v5.1231.0 (2026-11-10), an edit Claude makes to a session's `CLAUDE.md` no longer updates them ([desktop changelog](https://claude.com/docs/cowork/changelog)). Check which layer a given surface actually loads before copying text into several, and list the file in the private mirror like any other surface. Inspect managed organization instructions when visible and obey enforced organizational controls; do not treat a local prose file as overriding them. Avoid assuming field names, character limits or injection order from another product.

Keep a private mirror for each configured account/surface with applied text, date and verification status. Edit the authored proposal, apply it through supported controls, read it back, and run a fresh-session check. If a field is inaccessible, record that limitation rather than claiming it is empty. `tasks/tune-instruction-layers.md` and [`templates/ACCOUNT_INSTRUCTIONS_TEMPLATE.md`](./templates/ACCOUNT_INSTRUCTIONS_TEMPLATE.md) provide the review and starter.

---

## Short version

1. One authored contract; native loaders and app fields differ by surface.
2. Put identity in the available identity field, bootstrap and essential action constraints in instructions, and evolving detail in the shared policy.
3. Keep `CLAUDE.md` thin when `AGENTS.md` owns the shared rules.
4. Record uploaded-source revisions and refresh them after policy changes.
5. Inspect and mirror each platform separately; proposed text is not applied configuration.
6. Use supported UI/tools for app changes, not undocumented state-file writes.
7. Verify a fresh session on every supported surface; record untested surfaces honestly.
8. In a Claude project with a coordinator, the instructions reach the coordinator and every new thread, repository `CLAUDE.md` loads per cloud thread, repository hooks and permission rules do not, and project memory holds Claude's notes, not your rules; Claude edits the instructions only with your approval.
9. Use `tasks/tune-instruction-layers.md` to review the layers together.

---
