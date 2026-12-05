# Task: Onboard Project

> **Cluide task** — run this to set up a new project end-to-end:
> `Run tasks/onboard-project.md`
> **Source guides:** `01_PROJECT_INSTRUCTIONS.md`, `04_MEMORY_AND_PROFILE.md`, `05_MCP_SERVERS.md`, `11_GIT_INTEGRATION.md`, `12_SECURITY.md`, `24_PROJECT_FOLDER_STRUCTURE.md`, `25_PROJECT_INSTRUCTION_LAYERS.md`

## Runtime route

Name the target surface and available tools before running steps. Claude-only policy lives in `CLAUDE.md`; Codex uses `AGENTS.md`; dual-platform shares `AGENTS.md` through a thin Claude adapter. References below to editing project rules mean that selected policy, not duplicated adapters. ChatGPT source projects use project instructions and dated sources; without write access, return replacement artifacts and record refresh as pending.

Execute only the selected native branch. Claude commands/settings/hooks are Claude-only; never install them as an OpenAI fix. Missing access is **unverified**; an unnecessary capability is **N/A**. Use an available, permitted question tool or concise chat, reusing existing answers and authorization. Unattended runs record unresolved decisions. Report applied versus drafted changes and fresh-session verification per supported surface; untested is not passed.

## Native implementation

Choose the surface before copying a template. For Codex local, create the selected project layout, then run `setup-claude-md.md`'s Codex route to write `AGENTS.md`, `setup-skill.md` for any requested `.agents/skills` and the Codex MCP/security routes. Do not copy Claude hooks or settings from a template into active OpenAI configuration. For dual-platform projects use `setup-dual-platform.md` for the shared policy/adapter pair and capability list.

For ChatGPT sources, the deliverable is a small policy source plus selected reference sources and a ready-to-paste project bootstrap. Inventory uploads/links, record revision and refresh owner, and verify a fresh project chat. Skip local Git, shell, hook and folder setup when those capabilities are absent, explicitly recording the scope. For Cowork or Claude Code follow the labelled native route. Step 10 must report each installed artifact and tested surface, not a universal “CLAUDE.md/.claudeignore complete” checklist. Proposed app fields are pending until applied and verified.

## Purpose
Set up a new project end-to-end, in the right order, without the user having to know which
individual setup tasks exist. It installs the default layout first (Guide 24), sets all three
instruction layers (Guide 25), and only then offers the optional blocks from
`templates/BLOCKS.md`. Check data permissions and activate ignore rules before ingesting real
material or making a first commit; repeat the full hygiene and security checks once the project
has its final shape.

This task orchestrates the other setup tasks rather than duplicating their logic: it reads the
relevant task files and runs them in sequence.

---

## Instructions

> **Clarifying questions:** use an available question tool when the runtime permits it; otherwise ask concisely in chat. Reuse answers already supplied.

### Step 0 — Locate Cluide and the destination

Confirm the Cluide folder is reachable (the templates and tasks below are read from it) and that
the destination folder for the new project exists or can be created. If Cluide is not reachable in
this session (for example a ChatGPT web project), do not stop and do not reconstruct a layout from
memory: tell the user exactly which template files to upload or paste — `templates/PROJECT_TEMPLATE/AGENTS.md`,
`PLATFORM_SETUP.md` and `README.md`, plus `CLAUDE.md` when a Claude surface is selected and
`templates/BLOCKS.md` if Step 5 will run — then continue from those. With no destination folder,
return the filled policy and bootstrap as downloadable files or text to paste, and record Step 3's
copy and Steps 6–8 as N/A.

If the project folder (`<destination>/<Project Name>`) already contains `AGENTS.md` or `CLAUDE.md` and the user is not retrofitting an existing folder (Step 2), stop: this project is already onboarded. Offer `tasks/analyze-project.md` instead, and do not run Step 3's copy over it.

Before collecting sensitive content, confirm the permitted workspace/provider, data categories,
external destinations and credentials handling. Ask the questions below at category level only
until that boundary is established. Access is not permission to publish.

### Step 1 — Understand the project

Ask:
> 1. What is this project? (one sentence)
> 2. Is this a new empty folder, an existing codebase, or a pile of material that needs organising?
> 3. What will Claude mainly help with here — writing, code, documents, research, scheduled runs?
> 4. What does it produce? (documents, code, reports, nothing tangible)
> 5. Does material arrive here outside a chat — scans, downloads, exports, files from other people?
> 6. Will it use external tools: email, calendar, GitHub, a database?
> 7. Will it hold sensitive data, credentials, or personal information?

Question 4 decides the outputs home and question 5 the intake block; do not skip either because
the user's one-sentence answer to question 1 sounded complete.

### Step 2 — Choose the starting point

Use the available question tool, or ask in chat:

> "Which starting point fits this project?"
>
> Buttons: `PROJECT_TEMPLATE (default)` / `PMO_TEMPLATE` / `AI-ASSISTANT_TEMPLATE` / `Existing folder, retrofit the layout`
>
> - **PROJECT_TEMPLATE** — the default layout: instructions, outputs, scratch, archive, plus the
>   memory, intake, and routing blocks ready to keep or delete. Right for almost everything.
> - **PMO_TEMPLATE** — the same idea with a full register suite (risk, action, decision,
>   dependency) already built. Right for a structured programme.
> - **AI-ASSISTANT_TEMPLATE** — a turn-key personal assistant with Microsoft 365 and four
>   coordinated scheduled tasks. It has its own setup procedure.
> - **Existing folder** — the project already has material. The layout gets retrofitted around it.

Recommend one based on Step 1 rather than leaving the choice open, then route the three
non-default answers explicitly:

- **PMO_TEMPLATE** — run Step 3 against `templates/PMO_TEMPLATE/` and follow
  `templates/PMO_TEMPLATE/README.md` rather than PROJECT_TEMPLATE's, then continue at Step 4. Its
  registers replace the blocks PROJECT_TEMPLATE ships; do not offer both.
- **AI-ASSISTANT_TEMPLATE** — follow `templates/AI-ASSISTANT_TEMPLATE/bootstrap/SETUP.md`
  instead of Steps 3–5, then rejoin at Step 6.
- **Existing folder** — run `tasks/reorganize-project.md` (it takes a restore point before
  moving anything) targeting the layout in `templates/PROJECT_TEMPLATE/README.md`. That task moves
  files; it does not write the instructions file. Rejoin at Step 3, skipping only its copy sub-step, so the
  project still gets its instructions file and file map.

### Step 3 — Install the core

Copy only the clean distributed template to the destination and rename it. Do not copy a live
project’s Git history, personal state or claimed verification results:

```bash
mkdir -p "<destination>/<Project Name>"
cp -R "<CLUIDE>/templates/<chosen template>/." "<destination>/<Project Name>/"
```

Copying the template's contents rather than the folder keeps a re-run from nesting a second copy inside the first. If the project folder already holds files, compare their names with the template's before copying and never overwrite one.

Activate the template’s ignore rules before seeding real data; inspect already-tracked files in an
existing repository. Empty scaffold removal below does not authorise deleting populated records.

Then work through the core with the user, following that template's `README.md` Steps 2–4. For
PROJECT_TEMPLATE that means (a legacy project with no `AGENTS.md` keeps its rules in `CLAUDE.md`
and uses it wherever this step says `AGENTS.md`):

1. **Delete the blocks this project does not need**, using the Step 1 answers. No material
   arriving outside chat means `Incoming/` and its `AGENTS.md` section go. No delegation means
   `ROUTING_LOG.md`, the *Delegation* section of `AGENTS.md` and the *Dispatch Overrides* section
   of `CLAUDE.md` go. Deleting a block means deleting all of
   its pieces — folder, `AGENTS.md` section, and file-map rows — never one without the
   others. Dropping the memory block also means replacing the auto-read line above the file map,
   which names `Profile/PROFILE_SUMMARY.md`: that line sits in the part of `AGENTS.md` that loads
   in every session, so a stale one is the most expensive leftover in the file.
2. **Fill in `AGENTS.md`**: identity, context, communication style, critical rules, and the file
   map. Prune the file map rows for deleted blocks and add a row for each folder this project
   needs that the template does not ship. `CLAUDE.md` stays the thin adapter.
3. **Seed the memory block** if it was kept: `Profile/PROFILE_SUMMARY.md` first, then any
   `Profile/PROFILE_detail.md` entries Claude will need from day one. Where the project needs a
   layer the template does not ship — native memory or `.auto-memory/` rather than profile files —
   run `tasks/setup-memory.md`; it owns the choice between the memory layers and this task does
   not restate it.

For a project whose rules need drawing out rather than typing in — an unfamiliar domain, hard
constraints the user has not articulated, an existing codebase with conventions worth capturing —
run `tasks/setup-claude-md.md` for its interview and bring the result into the template's file
rather than replacing the file with its output. The template's file map and the *Applied settings
and sources* table in `PLATFORM_SETUP.md` are not part of that task's output and must survive.

Do not fill in the *Applied settings and sources* table yet — Step 4 produces its text.

Context discovery may continue during supervised work. Record unknowns, owners or sources to
consult, and review triggers. For each early task, establish minimum facts, allowed inputs and
authority; give conditional advice where useful, naming assumptions and the cost of delay.
Missing context blocks only dependent work; missing permission blocks the affected action.
A completed setup checklist does not certify every workflow or permit unattended execution.

### Step 4 — Set all three instruction layers

A Claude Code-only or Codex-only project has no app-side fields: record Step 4 as N/A in one line
and go to Step 5.

The folder is one of three channels a Cowork project speaks through, and it is the only one this
task can write directly. **`tasks/tune-instruction-layers.md` owns this step** — run its Step 1
(read the fields as they currently stand), Step 3 (draft and present both texts) and Step 5
(update the settings mirror once the user confirms they have pasted them). It carries how to read
the fields (paste first, the app's state-file cache only as a stale-prone hint), the absent-versus-empty
rule, the freshness caveat and the sibling files to ignore; none of
that is repeated here, because a second copy of an app-internal detail is a second thing to
re-verify after every app update.

Two things this task adds on top, because they are specific to a project being created rather
than tuned:

1. **A new project has no fields to read.** Where Step 1 finds nothing, that is the expected state,
   not a finding — draft both texts from the Step 1 answers and the template's own purpose.
2. **Leave the instructions field empty only for a project with no real-world stakes**, and say so
   explicitly rather than by omission, so the empty field reads as a decision.
3. **A Claude project with a coordinator is set up differently** (Guide 25, *Projects with a
   coordinator*). Draft a one-line **goal** in place of the description, and the **project
   instructions**. Add the project's repository under Project settings > Environment so every cloud
   thread clones it and loads its `CLAUDE.md`; the folder this task built reaches cloud threads only
   through that repository. Keep versioned files in the repository and upload only reference
   material that is not: uploads are copies under `/mnt/project-files` and go stale when the
   original changes. Project memory starts empty — or, for a project upgraded from a classic one,
   holds the old memory under `imported/`, which `tasks/audit-memory.md` routes. The user sets the
   goal in Project settings > General. With the user's approval of the exact text, Claude may apply
   the instructions itself, then reads them back before the settings mirror is updated.

Where this task and `tune-instruction-layers.md` appear to differ, that task wins.

### Step 5 — Offer the blocks

Read `templates/BLOCKS.md` and present only the blocks the Step 1 answers actually point at.
Do not read the catalogue out. For each one offered, say what it adds and what it costs per
session, then install it by following its *Install* column — a task for most, a guide section or
a copy from another template for the rest.

Recommend deferring anything the project cannot yet use. A wiki with no material, a scheduled
task with nothing to run, and a skill for a workflow that has happened once are all better added
in a month, and the catalogue is where the user will find them.

### Step 6 — Ignore hygiene

Follow `tasks/setup-ignore-hygiene.md` — scan, propose, apply, handle already-tracked files. The
template’s `.gitignore.template` should already be active from Step 3; now verify it covers the
actual project, tracked files and confidential output. Ignored state needs an approved backup.

For the enforcement option in that task, recommend Option A (PostToolUse hook) for a code
project and Option B (CLAUDE.md rule) otherwise.

### Step 7 — Git and GitHub

Ask:
> "Should this project be on GitHub? (Yes / No / It already is)"

- **Yes:** follow `tasks/setup-github.md` — init, create the repo, first commit, ongoing sync.
- **Already is:** check whether ongoing sync is set up; offer Step 8 of `setup-github.md` if not.
- **No:** `git init` and one local commit. A project holding anything worth keeping gets version
  control even with no remote.

### Step 8 — Security

Follow Steps 1–3 of `tasks/setup-security.md` — credential scan, permission audit, file hygiene.

Then ask whether to install the PreToolUse hook that blocks dangerous shell commands, and follow
Step 6 Fix A of that task if yes. Recommend it whenever the project's work involves running
commands.

### Step 9 — Optional: MCP servers

If Step 1 named external systems, follow Steps 2–4 of `tasks/setup-mcp.md` for those servers
only. Curate the loadout rather than enabling everything available — Guide 05 covers why the
wrong-tool cost matters more than the token cost.

### Step 10 — Confirm

Report what was set up. Separate installed scaffolding, open context questions, supervised work
ready to start, and workflows actually tested on each surface. Replace the example checkmarks
with the observed status; app fields and live tests remain pending until verified:

```
Project Setup and Readiness
────────────────────────────
✓ Layout — core installed at [path]; blocks kept: [list]; blocks deleted: [list]
✓ AGENTS.md — [N lines], file map covers [N] homes
✓ Instruction layers — [N/A: no app fields on this surface] / [description (or goal) set, instructions [set / deliberately empty], settings mirror dated [date]]
✓ .gitignore / .claudeignore — [N patterns]
✓ Git / GitHub — [local only / github.com/...]
✓ Security — [clean / N issues found and fixed]
[✓ Blocks installed — [names]]
[✓ MCP servers — [names]]
⚠ Placeholders still to fill — [file and section for each, or "none"]
```

Then name the one or two blocks most likely to be needed next and where they live, so the user
does not have to remember this task existed.

---

## Output

A project folder containing the core layout, the selected canonical policy with a file map and a dated
settings mirror, whichever blocks the project needed, git and ignore hygiene, and a
security pass. Plus, where the surface has app-side fields, two texts for the app's project settings — handed to the user for pasting, or, in a project with a coordinator, applied by Claude after approval and read back.

## Constraints

- **The app-side fields are never written without the user's approval of the exact text.**
  Produce ready-to-paste text. In a classic project the user pastes it; in a project with a
  coordinator Claude may apply the approved text, then reads it back. Confirm afterwards; never
  edit the app's state file.
- **Never fill placeholders with plausible guesses.** An unanswered question stays a placeholder
  and is named in the Step 10 report.
- **Retrofitting an existing folder goes through `tasks/reorganize-project.md`**, which takes a
  restore point first. Do not move a user's existing files directly from this task.
- **Blocks are offered, not installed by default.** Every always-loaded block is paid for in
  every session, including the ones that never use it.

<!-- harvested: 2026-09-22 from a generic executive-support framework review; design review, not production validation -->
