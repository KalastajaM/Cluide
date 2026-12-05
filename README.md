# Cluide — The Claude and ChatGPT Guide

*Guides last reviewed: December 2026 — the guides are maintained and reviewed as a set, so individual guides no longer carry their own "last reviewed" dates. This line is the single source of truth.*

> A complete framework for building, running, and improving a persistent AI assistant with Claude or ChatGPT.
> Includes architecture guides, runnable setup tasks, installable skills, and copy-paste templates.

*Covers Claude Code, conversational Claude/Cowork, ChatGPT projects and Codex, and (documented, not yet tested) Google's Antigravity and the Gemini app. Shared principles are separated from native setup steps; a documented route still needs verification in your own session.*

## What This Is

Cluide is an operational framework for building AI assistants that persist, learn, and improve over time — not a collection of tips, but a complete system you can actually install and run. It covers the full lifecycle: initial setup, scheduled automation, self-improvement, security, and long-term maintenance.

The deliverables are concrete: a set of interlocking guides that define the architecture, a library of runnable task files that do the setup work for you, a set of installable skills, and the ready-to-use templates in `templates/`. The guides are documentation for the system; the tasks are its installation scripts.

A well-configured personal assistant has four layers:

| Layer | What it does | Where it lives |
|-------|-------------|----------------|
| **Project instructions** | Standing rules and source map | Shared `AGENTS.md`, Claude adapter, and per-surface app bootstrap (Guides 01, 25, 35) |
| **Skills** | Reusable workflows | Source `SKILL.md` folders; native installation depends on the surface (Guide 03) |
| **Memory** | Curated facts across sessions | Shared files such as `.auto-memory/`; native memory remains separate (Guide 04) |
| **Scheduled Tasks** | Unattended workflows | Shared task definitions, one owning scheduler per job (Guides 06, 35) |

---

## How This Was Built

Cluide began as a Claude-built guide, drawing on the maintainer’s hands-on experience. It is now maintained with Claude and ChatGPT/Codex and covers both platforms. The original authorship history remains part of the project; current instructions distinguish the products instead of assuming their capabilities match.

---

## Three Ways to Use This

1. **Read the guides yourself** and set things up manually — useful if you want full control.
2. **Give a guide to your assistant** — `"Read 01_PROJECT_INSTRUCTIONS.md and set up project instructions for the surface I use."` The assistant follows the applicable route.
3. **Run a task** — faster, guided, no reading required. Say `"Run tasks/onboard-project.md"` to start a full interactive setup (needs a session that can read a Cluide checkout; on ChatGPT start with the Quickstart).

---

## Getting Started

Get Cluide with GitHub's own mechanics: the green **Code** button → **Download ZIP** on this page (the guides, tasks and templates, to read or to supply as sources); a skill's own `.zip`, attached to the latest GitHub Release (one zip per skill, built from the tagged tree); or `git clone` for a local checkout.

| You use | Get the files | Route | Next step |
|---|---|---|---|
| ChatGPT (web or desktop app) | Download ZIP, or a skill's `.zip` from the latest GitHub Release | The [Quickstart](./00_QUICKSTART.md); or the `ai-assistant-setup` skill, uploaded where your product accepts skill uploads | Skill installation per surface: [Guide 03](./03_SKILLS.md) |
| Claude app or Cowork | Download ZIP, or a skill's `.zip` from the latest GitHub Release | The `ai-assistant-setup` skill, or the [Quickstart](./00_QUICKSTART.md) | Skill installation per surface: [Guide 03](./03_SKILLS.md) |
| Claude Code | `git clone`, or Download ZIP | `"Run tasks/onboard-project.md"` for a full setup, or the [Quickstart](./00_QUICKSTART.md) for a first small one | Skills and the other routes: [Guide 03](./03_SKILLS.md) |
| Codex or Antigravity (Antigravity is documented, untested) | `git clone`, or Download ZIP | `"Run tasks/onboard-project.md"` for a full setup, or the [Quickstart](./00_QUICKSTART.md) | Skills and the other routes: [Guide 03](./03_SKILLS.md) |

Running one project from more than one of these? Use [Guide 35](./35_DUAL_PLATFORM_PROJECTS.md) and `tasks/setup-dual-platform.md`; choose one scheduler owner per job.

**New here?** Start with [00_QUICKSTART.md](./00_QUICKSTART.md) — build shared instructions and a planning workflow on your chosen surface.

**Prefer guided setup?** Install the `ai-assistant-setup` skill (see [Skills](#skills-included) below), then say:
> "Help me set up a personal assistant for Claude, ChatGPT, or Codex. First identify which surface I use."

**Quick reference while building:** Keep [CHEATSHEET.md](./CHEATSHEET.md) open for file skeletons and common patterns.

---

## Working on Cluide with either platform

This repository now has shared contributor instructions in [AGENTS.md](./AGENTS.md), a Claude entry point in [CLAUDE.md](./CLAUDE.md), and [setup instructions for working on this repository with Claude, ChatGPT, Codex or Gemini](./PLATFORM_SETUP.md). For your own project, start with [the quickstart](./00_QUICKSTART.md) (Guide 35 when one project must run on two platforms). Claude-specific hooks and agent definitions remain labelled; they are not installed on OpenAI by copying their folders.

---

## Guides

| # | Guide | Audience | Topic |
|---|-------|----------|-------|
| — | [Quickstart](./00_QUICKSTART.md) | New users | Build and check a small planning setup |
| 01 | [Project Instructions](./01_PROJECT_INSTRUCTIONS.md) | All | Writing effective always-loaded instructions |
| 02 | [Prompting Basics](./02_PROMPTING_BASICS.md) | All | Writing instructions that produce consistent output |
| 03 | [Skills](./03_SKILLS.md) | All | Designing skills for recurring tasks |
| 04 | [Memory & Profile](./04_MEMORY_AND_PROFILE.md) | All | Persistence across sessions |
| 05 | [MCP Servers](./05_MCP_SERVERS.md) | All | Connecting your assistant to Gmail, Calendar, GitHub, etc. |
| 06 | [Task Efficiency](./06_TASK_EFFICIENCY_GUIDE.md) | Scheduled tasks | Minimizing token use in automated tasks |
| 07 | [Task Self-Improvement](./07_TASK_LEARNING_GUIDE.md) | Scheduled tasks | Tasks that learn and improve over time |
| 08 | [Self-Improvement Template](./08_SELFIMPROVE_TEMPLATE.md) | Scheduled tasks | Merged into Guide 07 (Part 9) — kept as a pointer stub |
| 09 | [Multi-Task Orchestration](./09_MULTI_TASK_ORCHESTRATION.md) | Power users | Coordinating tasks with shared state and dependencies; routing delegated work across model tiers |
| 10 | [Cost & Performance](./10_COST_PERFORMANCE.md) | Scheduled tasks | Tracking costs and finding expensive operations |
| 11 | [Git Integration](./11_GIT_INTEGRATION.md) | Power users | Version control for your assistant's state |
| 12 | [Security](./12_SECURITY.md) | All | Credential hygiene, MCP trust, safe automation |
| 13 | [Dev & Execution Workflow](./13_DEV_EXECUTION_WORKFLOW.md) | Power users | Build vs. run across Claude and OpenAI surfaces |
| 14 | [Personal Data Layer](./14_PERSONAL_DATA_LAYER.md) | Power users | Working with personal data across supported surfaces |
| 15 | [LLM Wiki](./15_LLM_WIKI.md) | Power users | Building a compounding knowledge base |
| 16 | [Best Practices](./16_BEST_PRACTICES.md) | All | Lessons from real use |
| 17 | [Troubleshooting](./17_TROUBLESHOOTING.md) | All | When things don't work |
| 18 | [End-to-End Walkthrough](./18_END_TO_END_WALKTHROUGH.md) | All | From zero to running assistant — the full journey |
| 19 | [Output Formatting](./19_OUTPUT_FORMATTING.md) | All | Markdown & HTML output patterns |
| 20 | [Interactive Prompting](./20_INTERACTIVE_PROMPTING.md) | All | File references, plan mode, question dialogs, context hygiene |
| 21 | [Company Policies](./21_COMPANY_POLICIES.md) | Power users | Embedding company policies as tiered guardrails without shipping policy content in the repo |
| 22 | [Personal Helper Apps](./22_HELPER_APPS.md) | Power users | Collaboration patterns for small locally-run tools you vibe-code for yourself — invariants, helper index, verification gates |
| 23 | [Multi-Project Setups](./23_MULTI_PROJECT_SETUPS.md) | Power users | Keeping several linked projects consistent: when and how to split, handling overlap, single-owner data, and changing one without breaking the others |
| 24 | [Project Folder Structure](./24_PROJECT_FOLDER_STRUCTURE.md) | Power users | Standard single-project folder layout and how to keep it clean as it grows; the `incoming/` intake queue for material arriving outside chat; standard formats for recurring files; safely reorganizing a project without breaking it |
| 25 | [Project Instruction Layers](./25_PROJECT_INSTRUCTION_LAYERS.md) | Power users | What belongs in each surface’s app fields, shared policy and native adapters, and how to keep the app-side fields from drifting unseen |
| 26 | [Context Scoping and Prompt Construction](./26_CONTEXT_SCOPING.md) | Power users | Deciding what a session should and should not see; blind vs. in-context review passes; designing a one-shot prompt in one session and running it clean in another |
| 27 | [Independent Judgment](./27_INDEPENDENT_JUDGMENT.md) | All users | Getting an independently formed judgment: anchoring and agreement pressure, commit-then-reveal, blinded reconciliation, and why two model runs agreeing is not corroboration |
| 28 | [Second Brain](./28_SECOND_BRAIN.md) | Power users | A personal knowledge layer either assistant can read: the test for whether it is worth building, the four homes, inbox discipline, distilling for a conclusion rather than a summary, and the weekly review |
| 29 | [Specify Before You Rebuild](./29_SPEC_BEFORE_REBUILD.md) | Power users | Respecifying something that grew ad hoc: the compensating-machinery triggers, auditing before specifying, a normative spec with divergences marked inline, prevention over detection, and the old version as an acceptance oracle |
| 30 | [Controlled Documents](./30_CONTROLLED_DOCUMENTS.md) | Power users | Documents with an owner and an approver: tracked-change review with comments and never a silent edit, acceptance as a human act, stable filenames with state inside, one authored register with generated views, and trackers merged on identifier |
| 31 | [Behaviour Tests](./31_BEHAVIOUR_TESTS.md) | All users | Checking the setup still does what you built: the four ways behaviour drifts with no file changing, cases as a prompt plus checkable graders, three runners and the three-run rule, when to run the suite, and what a failure means |
| 32 | [Action Authority](./32_ACTION_AUTHORITY.md) | All users | What an assistant may do without asking, classified by consequence rather than tool: four classes, standing approvals with scope and expiry, the proposal contract, the outbox and action log for unattended runs, and structural enforcement first |
| 33 | [Retiring and Leaving](./33_RETIRING_AND_LEAVING.md) | Power users | Ending a task, a project or an account without live wires: the inventory of everything that still points at it, ownership transfer before archive, the freeze, and which layers of a setup were ever yours to take |
| 34 | [Importing From Other Assistants](./34_IMPORTING_FROM_OTHER_ASSISTANTS.md) | New users | Bringing a setup in from another assistant: ask the assistant to export itself, route each category to its Cluide home, treat the export as data and as a specification to triage rather than a file to copy, and the one-paragraph reverse direction |
| 35 | [Dual-Platform Projects](./35_DUAL_PLATFORM_PROJECTS.md) | Power users | Running one project from Claude and ChatGPT, Codex or Gemini: one shared policy with thin native adapters, capability gaps recorded rather than translated, platform-local memory and one scheduler owner per job, and a fresh-session check on each surface |
| 36 | [Multi-Session App Builds](./36_MULTI_SESSION_APPS.md) | Power users | Building an app others use across many assistant sessions: what the spec must settle first, the design system before the second screen, day-one setup, new-user, consistency and security passes, AI features inside the app, and one writing session per worktree |

**Where to start:** the Foundation track in the [Reading Tracks in 00_INDEX.md](./00_INDEX.md#reading-tracks) is the recommended starting order. The guide numbers are stable addresses, not a reading order — the same page lists tracks for other goals, or follow [Guide 18](./18_END_TO_END_WALKTHROUGH.md) for a guided path through all stages.

For detailed per-guide descriptions, reading times, and usage guidance, see [00_INDEX.md](./00_INDEX.md).

---

## Tasks

Tasks are standalone instruction files for setup and auditing. Run them by saying `"Run tasks/[task-name].md"`. Copy any task file to another project's `tasks/` directory to use it there.

### Setup tasks

| Task | What it does |
|------|-------------|
| `tasks/onboard-project.md` | Full end-to-end setup — orchestrates all tasks below in order |
| `tasks/setup-claude-md.md` | Interview → generate the shared policy and selected native adapters |
| `tasks/setup-skill.md` | Interview → scaffold a new `SKILL.md` |
| `tasks/setup-scheduled-task.md` | Scaffold a new scheduled task with efficiency + self-improvement |
| `tasks/setup-memory.md` | Create `.auto-memory/` with initial memory files |
| `tasks/setup-mcp.md` | Audit and add MCP server connections |
| `tasks/setup-security.md` | Credential scan, permission audit, install guard hooks |
| `tasks/setup-policies.md` | Wire company policies into the `policies-validator` skill + shared policy with tiered handling and separately verified enforcement (T1 block / T2 alert / T3 guidance) |
| `tasks/setup-github.md` | Init git, create GitHub repo, set up ongoing sync |
| `tasks/setup-self-improving-task.md` | Add `IMPROVEMENTS.md` + self-improvement loop to any task |
| `tasks/setup-orchestration.md` | Wire multi-task coordination — shared state, run order, handoff files |
| `tasks/setup-wiki.md` | Create an LLM wiki structure for a topic |
| `tasks/setup-second-brain.md` | Build or repair a personal knowledge layer — four homes, index, inbox rule, review pass |
| `tasks/setup-data-layer.md` | Set up data patterns (Python feeder, JSON DB, browser extraction) |
| `tasks/setup-ignore-hygiene.md` | Audit Git hygiene and the selected surface’s context/permission controls |
| `tasks/setup-bootstrap-folder.md` | Create `bootstrap/` stubs for gitignored runtime state files |
| `tasks/tune-instruction-layers.md` | Review available app-side fields, shared policy, native adapters and source freshness |
| `tasks/setup-behaviour-tests.md` | Build a `tests/behaviour/` suite — prompt-plus-grader cases, a hand-run baseline, and the shared policy block that ties rule edits to a test run |
| `tasks/setup-action-authority.md` | Classify every action a project's tasks and skills can take, install the action-authority block, propose standing approvals from logged evidence only |
| `tasks/setup-dual-platform.md` | Make a project usable from Claude and ChatGPT/Codex or Gemini — shared `AGENTS.md`, thin `CLAUDE.md` adapter, per-surface setup and ready-to-paste app text, fresh-session check on each surface |
| `tasks/setup-sibling-access.md` | Write a "Sibling project access" section so the assistant requests a sibling project's folder only when a task needs a specific fact from it |

### Audit & maintenance tasks

| Task | What it does |
|------|-------------|
| `tasks/audit-claude-md.md` | Review the selected project instruction source — dead rules, missing sections, over-length |
| `tasks/audit-task-efficiency.md` | Token efficiency checklist for any task file |
| `tasks/audit-cost.md` | Audit a task's token economics — file budgets, model tier, run metrics |
| `tasks/audit-memory.md` | Check memory for staleness and duplicates across all three layers (native, `.auto-memory/`, profile files) |
| `tasks/audit-skill.md` | Review a `SKILL.md` — triggering, workflow, output format, `allowed-tools` enforcement |
| `tasks/audit-file-hygiene.md` | Sweep clutter — OS junk, lock/temp files, duplicate families, and trees that are gitignored but still loading as context |
| `tasks/analyze-project.md` | Analyze *another* assistant project (local or GitHub) against the full guide set → write a `CLUIDE_IMPROVEMENT_PLAN.md` into it (read-only, plan-only) |
| `tasks/reorganize-project.md` | Safely restructure a project's folders — move files and rewire every reference without breaking it; takes a restore point first |
| `tasks/relocate-project.md` | Move a project (or a whole projects root) elsewhere — sweeps the project, scheduled-task, artifact, Claude Code state and app-config layers |
| `tasks/retire-project.md` | End a project or one task — inventory everything that still points at it, transfer what it owned, delete registrations, freeze the folder with `RETIRED.md` |
| `tasks/audit-dual-platform.md` | Short, re-runnable check that a dual-platform project's required files, sibling-folder access and scheduler ownership still resolve |
| `tasks/review-tasks.md` | Cluide maintenance — detect guide changes and flag tasks, skill bundles, and templates that drifted |
| `tasks/harvest-from-projects.md` | Cluide maintenance — the inverse of `review-tasks.md`: harvest proven patterns from your live projects back into the guides, tasks, templates, and skills |
| `tasks/review-platform-changes.md` | Cluide maintenance — read what Anthropic, OpenAI and Google shipped since the last sweep (Claude Code, Cowork, ChatGPT, Codex, Antigravity, the Gemini app, APIs and MCP) and flag the guide claims that are now wrong, stale or unverifiable; run after each model launch or monthly |

---

## Skills Included

The installable skills bundled in `skills/` are listed below. Install only the ones you need.

**Claude Code:** install selected folders using Guide 03's Claude route. **Codex:** install selected folders into a supported `.agents/skills/` location using its route. **Antigravity** (documented, untested): install selected folders into the workspace `.agents/skills/` folder, the same one Codex reads. **Gemini app** (documented, untested): upload a skill folder holding `SKILL.md`; the upload is a copy, not linked to the repository. **ChatGPT or conversational Claude:** use the product's supported skill installation, or supply the workflow as a source and request it explicitly. A source upload is not native installation. The `security-review` skill has separate OpenAI and Claude paths; its bundled shell hooks and `AGENT_STARTER_PACK` are Claude-specific.

| Skill | What it does |
|-------|-------------|
| `ai-assistant-setup` | Interactive setup coach — all guides bundled. Describe your surface and outcome; the coach selects the appropriate route. |
| `template-exporter` | Turns an assistant setup into a clean, shareable template |
| `cowork-optimizer` | Audits an assistant task for token efficiency and structural quality |
| `review-protocol` | Structured review that stays independent of your own view — commit-then-reveal, finding schema, blinded reconciliation |
| `prompt-improver` | Improves, critiques or writes a prompt — chat, system/API, agent task, standing instructions, skill description — and leaves a sufficient prompt alone (Guides 02, 26, 27 companion) |
| `security-review` | Separate Claude and OpenAI security-review routes |
| `policies-validator` | Tiered company-policy guardrail (T1 block / T2 alert / T3 soft guidance) — ships as a template; fill the Policy Registry before use |
| `git-guru` | Full-lifecycle git and GitHub management — diagnoses the repo's real state, acts where it safely can, hands over validated commands where it can't (Guide 11 companion) |
| `dispatch` | Routes delegated work — subagents, workflow stages, scheduled tasks — to the right model tier and effort, with an escalation ladder and per-project overrides (Guide 09 §Model-Aware Dispatch). Unrelated to Cowork's Dispatch agent, which is being retired |

---

## Templates

The copy-paste starting points in `templates/`:

| Template | What it is |
|----------|-----------|
| `PROJECT_TEMPLATE/` | The default project layout: shared `AGENTS.md` with a file map, a thin `CLAUDE.md` adapter, and `PLATFORM_SETUP.md` with the per-surface settings mirror, `Outputs/`, `Working/`, `_archive/`, plus the memory, intake, and routing blocks ready to keep or delete |
| `TASK_TEMPLATE/` | Scheduled task folder with `TASK.md`, `IMPROVEMENTS.md`, `RUN_LOG.md` |
| `AI-ASSISTANT_TEMPLATE/` | Full personal business assistant — email, calendar, Teams, daily briefings |
| `PMO_TEMPLATE/` | Programme workspace with risk register, action tracker, and decision log |
| `ACCOUNT_INSTRUCTIONS_TEMPLATE.md` | The two account-level instruction fields (preferences + Cowork-wide), ready to fill and paste |
| `AGENT_STARTER_PACK/` | Four model-pinned Claude Code subagents (scout, builder, verifier, researcher) — the structural binding for the `dispatch` skill |
| `BLOCKS.md` | Catalogue of the optional blocks a project adds to that core, and the task that installs each |
| `APP_RULES/` | A build sequence and starting rules for an app built over many sessions: a short policy section for `AGENTS.md` and an on-demand reference with the phased build order, interface, architecture, AI, testing, release, working-practice, and hosting and personal-data rules (Guide 36) |

---

## Repository Structure

```
/
├── 00_INDEX.md               # Full annotated guide index
├── 00_QUICKSTART.md          # Start here if you're new
├── 01_PROJECT_INSTRUCTIONS.md – 36_MULTI_SESSION_APPS.md
├── CHEATSHEET.md             # One-page quick reference
├── tasks/                    # Setup and audit task files
├── skills/                   # Bundled installable skills
└── templates/                # Copy-paste project starters
```
