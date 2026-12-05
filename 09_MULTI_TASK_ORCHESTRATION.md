# Multi-Task Orchestration

> When multiple scheduled tasks share data, run in a specific order, or produce a combined output, you need orchestration. This guide covers how to coordinate tasks without overengineering.

> **Companion guides:** [Guide 06](./06_TASK_EFFICIENCY_GUIDE.md) for keeping orchestrated tasks efficient. [Guide 07](./07_TASK_LEARNING_GUIDE.md) for self-improvement across coordinated tasks. [Guide 10](./10_COST_PERFORMANCE.md) for monitoring costs when multiple tasks run daily. For how scheduled tasks are actually triggered, see [Guide 06 §How Scheduled Tasks Are Triggered](./06_TASK_EFFICIENCY_GUIDE.md).

> **Giving this guide to an assistant:**
> "Read 09_MULTI_TASK_ORCHESTRATION.md and help me coordinate my existing tasks at [paths]. They need to [share data / run in order / produce a combined output]."

---

## When You Need This

Most setups don't need orchestration. Use this decision table:

| Situation | What to use |
|---|---|
| One task, runs on a schedule, self-contained | Single task — no orchestration needed |
| Two tasks that happen to run at different times, no shared data | Independent tasks — no orchestration needed |
| Task A produces output that Task B consumes | **Sequential chain** — this guide |
| Multiple tasks run independently but share a state file | **Shared state** — this guide |
| Task C can only run after both Task A and Task B have finished | **Dependency graph** — this guide |
| A single complex task that does too many things | Split into a skill with phases, not separate tasks |

**Rule of thumb:** if your tasks don't read each other's output and don't need to run in a specific order, you don't need this guide. Run them independently.

---

## Choose the Runtime and the Writer

The sequential, shared-state and dependency patterns below work across platforms when the data contract is explicit. A producer records job ID, run ID, source revision, timestamp/timezone and success state; a consumer validates those before using the output. Native chat history is not the handoff.

Claude Code and Codex may expose subagents or task coordination, but their tools, inheritance and lifecycle differ. Delegate only when authorized by the host and user. Give independent workers separate outputs or worktrees; one coordinator integrates changes. If delegation is unavailable, run the same bounded steps sequentially and record that execution mode. Google surfaces (Antigravity and the Gemini app) follow the same principle; their mechanisms are listed in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts), documented and not yet tested.

For a Cowork-to-Codex or ChatGPT-to-Claude handoff, include the last accepted files and unresolved work. A ChatGPT upload cannot be treated as a live shared state file: return the next revision through an authorized destination and wait for its acceptance before downstream use. Every recurring job has one scheduler owner, even when its producer and consumer use different platforms.

---

## Three Orchestration Patterns

### Pattern 1: Sequential Chain

Task A runs first and writes output. Task B runs second and reads that output.

```
[Task A: Email Digest] → writes action_items.json → [Task B: Briefing Composer]
```

**Implementation:**

1. Task A writes its output to a known location with a predictable name:
   ```
   shared/action_items_2026-04-10.json
   ```

2. Task B's Step 1 reads from that location:
   ```markdown
   Step 1: Read `shared/action_items_[today's date].json`.
   If the file doesn't exist or is older than 24 hours, skip and note:
   "Email digest has not run yet today — skipping action items."
   ```

3. Schedule Task A to run before Task B with enough gap (e.g., Task A at 07:00, Task B at 07:30).

**Key rule:** Task B must handle the case where Task A hasn't run yet. Never assume the upstream task succeeded. Check for the file and its freshness.

### Pattern 2: Shared State

Multiple tasks read and write a shared state file. Each task updates its section; no task overwrites another's.

```
[Email Digest]  ──→  shared/STATE.json  ←──  [Calendar Check]
                          ↑
                    [Pipeline Tracker]
```

**The STATE.json convention:**

```json
{
  "last_updated_by": "email-digest",
  "last_updated_at": "2026-04-10T07:15:00",
  "email_digest": {
    "action_items": ["Reply to client X", "Review proposal Y"],
    "run_id": "email-digest-2026-04-10-0700",
    "status": "success",
    "source_revision": "mailbox-2026-04-10T07:10",
    "updated_at": "2026-04-10T07:15:00"
  },
  "calendar": {
    "today_events": 3,
    "conflicts": [],
    "run_id": "calendar-2026-04-10-0705",
    "status": "success",
    "source_revision": "calendar-2026-04-10T07:18",
    "updated_at": "2026-04-10T07:20:00"
  }
}
```

**Rules for shared state:**
- Each task owns its own section (keyed by task name)
- No task modifies another task's section
- Always include `updated_at` timestamps so consumers know how fresh the data is
- Record `run_id`, `status` (`success`, `partial` or `failed`) and `source_revision` in each section, so a consumer can tell a failed or partial write from a good one
- **Fail towards absent.** A consumer treats an entry past its freshness window as missing, never as still true (Failure Handling, mode 3). A section a person edits by hand needs dates too: date each line when it is written and treat an undated line as stale, or a stale line looks exactly like a fresh one
- Never blind-overwrite a shared file — read it first and edit only your task's section
- Keep the file small (<100 lines / <2K tokens) — it's read on every run of every task

### Pattern 3: Dependency Graph

Task C depends on both Task A and Task B completing first.

**Use an orchestrator task** rather than complex scheduling. The orchestrator is a lightweight task that checks prerequisites and dispatches work:

```markdown
# ORCHESTRATOR.md

## Purpose
Coordinate the morning workflow. Run at 07:15 daily.

## Steps

Step 1: Check prerequisites.
  - Read `shared/email_digest_[today].json`. If missing → log "Email digest not ready" and stop.
  - Read `shared/calendar_[today].json`. If missing → log "Calendar check not ready" and stop.

Step 2: Both inputs are ready. Proceed with briefing generation.
  - Read both input files.
  - Generate the combined morning briefing.
  - Write to `output/briefing_[today].md`.

Step 3: Log completion to RUN_LOG.md with metrics.
```

**Timing:** schedule upstream tasks early enough that they finish before the orchestrator runs. Leave buffer. If email digest takes ~5 minutes and calendar check takes ~2 minutes, schedule them at 07:00 and the orchestrator at 07:15 (not 07:07). The gap size isn't fixed — Pattern 1's example uses 30 minutes and this one 15 simply because the upstream work differs; size the gap to the upstream task's worst-case duration plus buffer.

---

## Data Passing Between Tasks

### File-Based Handoff

The simplest and most reliable method. Task A writes a file; Task B reads it.

**Naming convention:** `shared/[task-name]_[date].json` (or `.md`). Include the date so stale data is obvious.

**Schema contracts:** document what the output looks like in a `shared/SCHEMA.md`:

```markdown
# Shared Data Schema

## email_digest_[date].json
Written by: email-digest task
Read by: briefing-composer task

Fields:
- action_items: array of strings — items requiring user action
- summary: string — 2-3 sentence overview of today's email
- flagged_senders: array of strings — senders marked as important
- run_id: string — identifies the run that wrote the file
- status: `success`, `partial` or `failed` — consumers use only `success` unless they are written to handle `partial`
- source_revision: string — the version or snapshot of the source the run read
```

This prevents silent breakage when one task changes its output format. When Task A's schema changes, update `SCHEMA.md` and verify all consumers still work.

### What Belongs in Shared State vs. Per-Task State

| Shared state | Per-task state |
|---|---|
| Data another task needs to consume | Intermediate working data |
| Final outputs and summaries | Draft outputs being refined |
| Completion markers and timestamps | Run-specific logs |
| Cross-task action items | Task-internal metrics |

Keep shared state minimal. If only one task reads a piece of data, it belongs in that task's own folder — not in `shared/`.

---

## Scheduling Orchestrated Runs

### Avoiding Collisions

If two tasks write to `STATE.json` at the same time, one can overwrite the other's changes. Use one of these actual exclusion mechanisms for every shared destination:

- **One serialized writer:** producers write separate immutable outputs or proposals; one designated coordinator reads them and updates shared state. Only one coordinator run may be active.
- **An atomic claim or lock:** acquire it before reading the state to update, re-read the current revision after acquisition, commit the complete update, and release it afterward. A failed claim waits or skips; it does not proceed. Recovery from a stale claim must verify that the previous writer is no longer running.
- **A verified scheduler concurrency guarantee:** use it only if it covers every entry path, including retries and manual runs. A guarantee on one platform does not exclude an independent run on another.

Separate output files per task/run reduce contention, but a common index, profile or summary still needs one of these protections. A date-only filename can collide on a retry, so use stable logical run identities and a documented deduplication rule. Keep one scheduler owner per job across Claude and OpenAI.

Staggering schedules provides processing time and reduces waiting; it does not prevent races. A slow run, retry or manual invocation can consume any gap. The orchestrator pattern serializes its own stages only when a second orchestrator cannot run concurrently.

### Timing Template

A typical morning workflow:

| Time | Task | Writes |
|---|---|---|
| 07:00 | Email digest | `shared/email_digest_2026-04-10.json` |
| 07:05 | Calendar check | `shared/calendar_2026-04-10.json` |
| 07:15 | Orchestrator / Briefing | `output/briefing_2026-04-10.md` |

These times are latency buffers, not write locks. A task that usually takes three minutes might take ten or be retried. The briefing must check completion and freshness rather than assume earlier scheduled tasks have finished.

---

## Failure Handling

Orchestrated tasks need explicit failure strategies. When an upstream task fails or produces bad output, downstream tasks must not silently break.

**Three failure modes to handle:**

1. **Missing output.** The upstream task did not run or did not write its output file. Downstream tasks should check for file existence and freshness (see Pattern 1 above), then either skip that input gracefully or stop with a clear log message.

2. **Partial or malformed output.** The upstream task ran but wrote incomplete or invalid data. Validate the schema before consuming: check that required fields exist and contain expected types. Log what was wrong and fall back.

3. **Stale output.** The file exists but is from a previous day. Freshness checks (comparing `updated_at` or the filename date against today) catch this. Treat stale data the same as missing data.

**Catch-up runs keep a progress marker, not a reference date.** A task that processes "everything since yesterday" silently skips a period whenever a run is missed or fails. Store the last item or period actually processed, advance it only after that period's output is committed, and start each run from the marker. Let only one run hold the marker at a time (*Avoiding Collisions* above), or two runs process the same period twice; and cap how many periods one run catches up, so a long gap does not become one unbounded run.

**Logging failures.** Every orchestrated task should log its outcome (success, skipped, or failed with reason) to `RUN_LOG.md`. When the orchestrator detects a failure, include which upstream task was the cause so debugging is straightforward.

---

## Real Example: Morning Workflow

Three tasks coordinated into a daily briefing:

**Task A — Email Digest** (runs 07:00)
- Reads Gmail via MCP
- Writes `shared/email_digest_[date].json` with action items, flagged senders, summary

**Task B — Calendar Check** (runs 07:05)
- Reads Google Calendar via MCP
- Writes `shared/calendar_[date].json` with today's events, conflicts, free slots

**Task C — Briefing Composer** (runs 07:15)
- Reads both shared files
- Reads `PROFILE_SUMMARY.md` for user context
- Generates `output/briefing_[date].md`: combined summary, prioritised action items, schedule overview
- Falls back gracefully if either input is missing

Task C is a variant of Pattern 3: it acts as its own orchestrator and degrades gracefully with partial input, rather than stopping like Pattern 3's separate dispatcher — both are valid designs. The orchestrator (Task C) handles missing inputs:
```markdown
If email digest file is missing: include "[Email digest not available — check task logs]"
in the briefing and continue with calendar data only.
```

---

## Anti-Patterns

**Implicit ordering.** Tasks that depend on running in a specific order but don't check for it. If Task B assumes Task A has run because "it's scheduled first," it breaks when Task A fails or runs late. Always check for the expected input.

**Shared files without size limits.** A `STATE.json` that grows unbounded because tasks append but never trim. Set a max size and archive old data.

**Circular dependencies.** Task A reads Task B's output and Task B reads Task A's output. This creates an ordering paradox. Redesign: extract the shared data into a separate state file that both tasks read from but neither exclusively owns.

**Over-orchestrating.** Two independent tasks that happen to run at the same time don't need an orchestrator. Only add coordination when tasks genuinely depend on each other's output.

**Parallel edits to the same code.** Two sessions changing the same files at once produce branches that each pass on their own and conflict, or quietly disagree, when combined. Run large changes to one area serially. The same goes for a review: findings written against an older trunk may describe code that has since moved, so recheck each one against the latest trunk before implementing it.

**Timing evidence from a busy machine.** When several sessions share one computer, local timings and timeouts measure the other sessions, not the change. With a load average of 36 on 8 cores, one third of a test suite took three times as long as the whole suite had, and 27 tests failed that pass on an idle machine. Compare CPU time rather than wall time, let a clean CI run decide whether a failure is real, and never "fix" a failure seen only under shared load.

**Giant shared state.** Putting everything in one `STATE.json`. If it exceeds 100 lines, you are probably conflating shared state with per-task state. Split.

---

## Newer Orchestration Surfaces (Research Preview)

As of November 2026, Claude Code ships a materially more powerful orchestration layer than the file-based patterns above. All of it is optional, and some of it is research-preview — the file-based patterns in this guide remain the stable, debuggable foundation.

**Caveat:** these are research-preview features whose names and availability change between releases — verify in your version (`/help`, [code.claude.com/docs](https://code.claude.com/docs)) before relying on them. `ultracode`, `/workflows`, `/goal`, `claude --bg`, `claude agents`, `/fork`, and the `SendMessage`/`ListAgents` tools were confirmed current in September 2026, and `ultracode`, `/goal` and `/fork` were re-checked in November 2026; the others may differ.

- **Dynamic workflows** (research preview) — triggered with the keyword `ultracode`, these orchestrate tens to hundreds of background agents on a single goal; inspect runs with `/workflows`. Since v2.1.284 `ultracode` is also its own toggle in `/effort` (`/effort ultracode on` or `off`); it no longer forces xhigh effort and stays on at any effort level. `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` (1–256) raises the concurrent agent limit for a dynamic workflow (v2.1.269; [changelog](https://code.claude.com/docs/en/changelog)).
- **Background sessions** — `claude --bg` starts a session that runs detached; `/goal` sets a standing objective for it (the assistant checks in after 30 minutes while idle, then backs off (1 h, then every 2 h), at most three times before your next message; `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` tunes it). `claude agents` shows all running agent sessions.
- **Background subagents and `/fork`** — subagents run in the background by default; `background: true` in an agent's frontmatter keeps one there. `/fork` copies the current conversation into a new background session, which is the "same context, second track" move that used to need a manual re-briefing.
- **Cross-session messaging** — sessions on the same machine discover each other with `ListAgents` and message each other with `SendMessage`; typing `@` in the prompt mentions another session by name. The `crossSessionInbound` setting controls whether incoming messages are delivered, held, or ignored. This makes two long-running sessions a coordination pattern rather than two unrelated windows.
- **Sessions in the Claude desktop app.** Observed in October 2026: a session cannot write into another session's worktree, because a guard hook blocks it (never route around the guard with a shell command), and a turn started by an automated event cannot start sessions in a worktree, so a plan of one session per pull request fell back to serial work in one worktree. Brief a session that must wait on others with the condition and the base, such as "wait until PRs X and Y are merged, then fetch and work from the latest origin/main"; it sets up its own watcher. Sessions that share the main checkout instead of each having a worktree are not blocked by that guard, and observed in November 2026 they reverted each other's commits and built the same feature twice; [Guide 36 §9](./36_MULTI_SESSION_APPS.md#9-parallel-sessions-on-one-repository) has the rules and [Guide 11](./11_GIT_INTEGRATION.md#several-sessions-in-one-checkout) the commit recipe.
- **Subagent limits and models** — a subagent preloads at most 32 skills from its `skills:` field, each once; one with the Skill tool can still invoke the rest (v2.1.295). `autoCompactWindow` in its frontmatter lets it compact earlier than the main conversation (v2.1.296); since v2.1.312 it also lowers a window set by `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, where it previously had no effect, and it never raises one. The Agent tool takes a per-spawn `effort` as well as `model` (v2.1.292), and `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` runs every dynamic-workflow agent on one model while other subagents keep theirs (v2.1.296; [changelog](https://code.claude.com/docs/en/changelog)).
- **Fork mode** — a `fork` subagent inherits the entire conversation so far (and the parent's prompt cache) instead of starting fresh, which saves re-explaining context. It is on by default since v2.1.302 (in the interactive terminal since v2.1.232), including `-p`, the Agent SDK, the desktop app and VS Code; only `claude mcp serve` never offers forks. `CLAUDE_CODE_FORK_SUBAGENT=0` turns fork mode off; `"Agent(fork)"` in `permissions.deny` blocks only forks. While fork mode is on, Claude cannot wait for a subagent in terminal, VS Code or desktop sessions ([subagents](https://code.claude.com/docs/en/sub-agents)). Convenient for delegation, and a hazard for blind passes — see [Guide 26 §The subagent trap](./26_CONTEXT_SCOPING.md).
- **Nested subagents** — subagents can spawn their own subagents. Concurrency and depth are settings, not fixed numbers: `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` (20 by default) and `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` (three layers below the main conversation by default since v2.1.219; see the [sub-agents page](https://code.claude.com/docs/en/sub-agents)). The old 200-subagents-per-session cap was removed in August 2026.

When to care: if a sequential chain or dependency graph from this guide starts feeling like a workaround — many parallel workers, long-running goals — these surfaces are the native answer. Until then, files in `shared/` with freshness checks are easier to reason about, version, and debug.

**Projects with a coordinator (claude.ai).** Outside the terminal there is now a native route for delegating outcomes rather than steps. In a project, Claude runs the project conversation as the *Project coordinator*: it decides what becomes a thread and "sees what threads report back, not every step they take". Each thread is a separate session — by default a cloud session that works on its own branch and opens a pull request when the work calls for one, or a session in a folder on your computer through Remote Control. Threads share three kinds of standing context: the project instructions, project memory, and the project's repositories. Scheduled work you ask for in a project becomes a cloud scheduled task that runs as threads there ([Projects](https://code.claude.com/docs/en/claude-projects), checked 2026-12-05; the layers are in [Guide 25](./25_PROJECT_INSTRUCTION_LAYERS.md), the platform facts in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts)). This guide's rules still apply between threads:

- **Preferences are not caps.** "Run at most two threads" is saved to project memory and followed, but the docs call it an instruction Claude keeps to, not an enforced setting. Do not build a collision guarantee on it.
- **One folder, one writer.** Two threads working in one local folder at the same time can overwrite each other's changes. For a git repository, turn on the folder's **Worktree** option so each thread gets its own; cloud threads already clone into separate sandboxes.
- **Pull requests are where the writes meet.** Separate branches move the conflict to merge time, so the [one serialized writer](#avoiding-collisions) rule and the *Parallel edits* anti-pattern apply there: merge thread PRs one at a time and recheck the rest against the new trunk.
- **The coordinator does not keep the whole history.** It works from recent messages, recent threads and project memory. A decision, a shared-state location or a hand-off that must outlive the conversation goes in the project's memory (Project settings > Memory) or a file in the repository — and a thread on your computer starts without the memory files loaded, so state it needs belongs in a file.

**Cowork Dispatch is a different thing, and it is being retired.** Cowork shipped a background agent called Dispatch that broke an outcome into child tasks, each running as a separate Cowork or Code session. "Dispatch is being retired and isn't available to new users"; existing users keep it until it turns off for their account ([Claude Help Center](https://support.claude.com/en/articles/16761823), checked 2026-12-05). For outcome-level delegation, use a project with a coordinator (above). Dispatch has nothing to do with the Model-Aware Dispatch section below or the installable `dispatch` skill, both of which are about routing work to model tiers. When you are talking to Claude in Cowork or in a project, say "route this" or "tier routing" rather than "dispatch this", so the word lands on the meaning you intend.

---

## Model-Aware Dispatch

**Platform binding:** the tier names, agent definitions and model flags below describe the Claude route. OpenAI sessions retain the configured model unless the user or host policy authorizes another supported identifier. Discover actual availability; never substitute a guessed OpenAI name for a Claude tier. Record provider, model, effort if exposed, and outcome in the routing log. Shared policy owns the workload and quality requirement; native configuration owns model selection.

The patterns above coordinate *scheduled tasks*. The same orchestrator stance applies one level down, inside a single session: when a task decomposes into independent or mechanical parts, the session plans and reviews at its own tier while dispatching the parts to subagents or workflow stages on cheaper models. Two facts make this worth engineering. Model costs differ ([Guide 10 §What Things Actually Cost](./10_COST_PERFORMANCE.md)), and in most real tasks the bulk of the token volume is mechanical — reading, extracting, sweeping, applying agreed edits — work that does not need the top tier. Delegation also protects the orchestrator's own context: workers burn their context windows, not yours, which is what keeps a long session planning well.

**The stance.** Plan the decomposition, dispatch with self-contained prompts (context inheritance depends on the host and invocation — every prompt states its required context, file paths, output format, and done-criteria), review the results, synthesize. These rules keep the economics honest:

- **Summaries, not payloads.** Workers return a compact summary plus file paths to their full output. An orchestrator that reads every worker's full output back has re-bought the tokens it saved.
- **Batch the fan-out.** How many workers a task splits into usually moves cost more than which tier runs them — every spawn re-buys its briefing and its own context. One worker per fifty files, not per file; split finer only when items are independent *and* wall-clock matters.
- **Respect the inline floor.** A subtask smaller than the cost of briefing a worker is inline work, however it is phrased. Routing everything is as wrong as routing nothing.
- **Split by context, not by kind of work.** Every handoff loses detail, so dispatch a part only when it needs little from the rest and returns a compact result: an independent research path, a component with a clean interface, an independent (black-box) verification. Tightly coupled steps stay in one loop with skills. In several enterprise deployments it compared, Anthropic's Applied AI team found a single loop with progressively loaded skills and tools frequently outperformed subagent designs on quality, often at lower cost and latency, and recommends folding an over-split design back in one subagent at a time against an eval ([When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop), 2026-10-22). Cost still decides the tier of what you do dispatch.

**Routing by archetype.** Bulk mechanical work (extraction, classification, sweeps, format conversion) runs on the cheapest tier; research legwork, lookups and drafting to a clear spec on the mid tier; writing code, judgment, sensitive drafting, and the verification of cheaper work on the top working tier — code because a failed first attempt costs more to find and retry than the tier gap saves; the most expensive tier is rarely dispatched at all — it is usually the orchestrating session itself. The operational routing table, the effort dial, and the standing rules live in the **`dispatch` skill** (`skills/dispatch/SKILL.md`) — install it as an account skill so every session carries the policy rather than re-deriving it.

**The escalation ladder is what makes cheap-by-default rational.** Dispatch cheap, check the result, and on failure re-dispatch one tier up, quoting the failure so the retry doesn't repeat it — one escalation, then do the work inline. Where the surface sets effort per call, that one escalation may be an effort step at the same tier instead, when the worker had the right approach but stopped short. This converts "which model is good enough?" from a prediction into a cheap empirical loop, and the escalation frequency becomes your tuning signal.

**Verification has economics too.** A verification pass that rechecks everything at a top tier can cost more than doing the work one tier up would have — which silently erases the saving. State the verification scope in the brief: a sample for bulk output, a full recheck only where errors are expensive (figures, dates, legal terms, anything that will be relied on — and never below the mid tier for those).

**Bindings differ per surface.** In Claude Code, pin tiers structurally with model-pinned agent definitions — `templates/AGENT_STARTER_PACK/` in the Cluide repo ships four (scout, builder, verifier, researcher). In Cowork, agent definitions don't persist between sessions; the per-spawn model parameter plus the account-installed skill are the mechanism. On either surface, never leave the tier to inheritance: a spawn of an unpinned agent type with no `model` resolves to the main conversation's model, so a forgotten parameter in an Opus session runs a mechanical worker at the top tier. A `fork` subagent runs on the parent's model whatever you pass. For scheduled tasks, propose the cheapest tier the task's hardest step needs. A session can never switch its own model — only what it delegates is routable ([Guide 10 §Model Tier Selection](./10_COST_PERFORMANCE.md)).

**Overrides and calibration are per project.** Model facts are global, risk is not. A **Dispatch Overrides** section in the project's `CLAUDE.md` (the PROJECT_TEMPLATE ships one) names the content types that must never go below a given tier and the archetypes proven safe on the cheap one. It also says which lines are cost rules and which are tier floors, and dates any line that follows a real failure, so calibration does not demote a safety rule as if it were cost tuning (the skill's *Project overrides* section has the detail). A permission deny rule such as `Agent(model:fable)` refuses spawns that request that alias, but only those: a call that omits `model` (and so inherits the session's model) or names a full model ID is not matched, so it blocks explicit requests rather than setting a ceiling. The ceiling is an `availableModels` allowlist, which applies to the session model, subagent definitions and the Agent tool's `model` parameter alike. `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` pins every subagent to one model by ignoring each definition's `model` field and blocking per-spawn models — a blunt instrument that also switches routing off. A `ROUTING_LOG.md` — one line per dispatch: date, archetype (a fixed key from the skill's table, so rows can be grouped), tier, effort, escalated, corrected, outcome — is the evidence a periodic review (`tasks/review-tasks.md`, step 4d) turns into promote/demote proposals. The log is evidence, not policy; changes land in Dispatch Overrides after your sign-off.

**One trap: policy skills lose the trigger race.** A skill that shapes *how* work is done will not reliably load alongside a skill that says *what* to do — the playbook matches the task lexically, supplies the procedure, and the session never reconsiders execution strategy. The fix is an always-loaded hook: one line in the project's instructions saying to load the dispatch skill alongside any playbook when the task has bulk, parallel, or mechanical parts. It belongs in the Dispatch Overrides section of the Claude adapter, which loads every session — not in a setup page read on demand. Cluide's own `CLAUDE.md` carries one. Description-broadening helps; the instructions line is the reliable mechanism.

---

## Checklist

When setting up multi-task orchestration:

- [ ] Confirm you actually need orchestration (see decision table)
- [ ] Choose the right pattern (sequential chain, shared state, or dependency graph)
- [ ] Create `shared/` directory with `SCHEMA.md` documenting data contracts
- [ ] Add freshness checks to every task that reads shared data
- [ ] Prevent overlapping writers with one owner and an atomic claim/lock or scheduler guarantee; schedule spacing alone is not exclusion
- [ ] Add fallback handling for missing, malformed, and stale inputs in downstream tasks
- [ ] Log task outcomes (success/skipped/failed) to `RUN_LOG.md`
- [ ] Set up cost monitoring ([Guide 10](./10_COST_PERFORMANCE.md)) across all coordinated tasks
- [ ] If sessions delegate work, record the native routing policy. For Claude, use the `dispatch` skill and Claude adapter overrides; for OpenAI, keep the configured model unless an authorized supported alternative is selected.
