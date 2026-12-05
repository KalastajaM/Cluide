# Personal Helper Apps Guide: Building Small Tools with Claude or Codex

> Most of Cluide is about co-work — how the assistant drafts your emails, runs your briefings, files your actions. This guide is about an adjacent use-case: the small locally-run tool you build *for yourself* with the assistant's help. A budget tracker, a reading log, a data dashboard, a CLI wrapper around an API. Not a product. Not a team deliverable. One user, local data, evolves feature-by-feature over many short sessions.

> **Companion guides:** [Guide 01](./01_PROJECT_INSTRUCTIONS.md) covers project instruction structure — this guide adds four patterns that are specific to helper apps. [Guide 05](./05_MCP_SERVERS.md) covers MCP servers, including Claude in Chrome, which this guide leans on for verification. [Guide 12](./12_SECURITY.md) covers permission hygiene. [Guide 13](./13_DEV_EXECUTION_WORKFLOW.md) covers the build-vs-run split. [Guide 20](./20_INTERACTIVE_PROMPTING.md) covers plan mode, which underpins the iteration loop described here. [Guide 36](./36_MULTI_SESSION_APPS.md) covers the stage after this one, when the app gains other users or is built by several sessions at once.

> **Giving this guide to an assistant:**
> "Read 22_HELPER_APPS.md and help me set up the CLAUDE.md for this helper app — interview me about the app's one invariant, the helpers I already have, and what 'done' looks like for each class of change."

---

## 1. Why This Pattern

Small personal tools have a distinctive shape. There is one user (you), one machine, one dataset, and no deadline. The cost of a bug is annoyance, not revenue. The app will never be deployed, shared, or scaled. You are vibe-coding — improvising features as you notice you want them — and the assistant is doing most of the typing.

That shape creates two failure modes Cluide's co-work guides don't directly address:

- **Drift over sessions.** You add a feature this week, forget the conventions next week, and the assistant — starting each session cold — reinvents helpers you already wrote, breaks invariants you never wrote down, and introduces a third way of formatting dates. The app slowly rots.
- **False "done".** the assistant writes code that compiles, runs the test, reports success, and the UI is visibly broken. Or the data file is silently corrupted. Without a hard verification gate, "done" means "the code ran" — not "the thing works".

This guide is about pushing both failure modes back into the shared policy layer (`AGENTS.md`, or `CLAUDE.md` in a Claude-only project), where they cost one line each to prevent.

---

## 2. What This Guide Is *Not*

It is not a software-engineering guide. No stack recommendations, no test framework advice, no architecture opinions. Use whatever you want — vanilla JS, Python, a single Bash script. What this guide covers is the *assistant-facing layer*: what to put in the shared policy, how to structure the iteration loop, what MCP tools to use for verification, and how to keep the permission surface tight. Everything here applies whether your helper app is 200 lines or 20,000.

Before building one, check whether you need a local app at all. If the tool is a single page over data Claude already reaches through connectors, a Claude artifact may do: since 2026-11-24 an artifact can be installed as a desktop app on Mac or Windows with its own icon and window (beta; [install artifacts as apps](https://claude.com/changelog/install-claude-artifacts-as-apps), checked 2026-12-05). [Guide 19](./19_OUTPUT_FORMATTING.md) covers what artifacts persist and share. Local files, your own tests and anything Codex must build still call for the patterns below.

It is also not a guide for anything larger. If the tool grows a second user, an auth system, or a production deployment, stop treating it as a helper app — it needs real engineering discipline. Cluide does not teach that discipline, but [Guide 36](./36_MULTI_SESSION_APPS.md) covers the assistant-facing layer of that stage.

---

## Use a Shared App Contract and Native Verification Tools

Put the invariant, helper index, conventions and definition of done in `AGENTS.md` for a dual-platform app, with the Claude adapter pointing to it. Claude Code and Codex should read the same contract and work on separate branches when active concurrently. Record data/schema changes and tests in the handoff so switching assistants does not repeat a migration or overwrite local state. Google surfaces (Antigravity and the Gemini app) follow the same principle; their mechanisms are listed in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts), documented and not yet tested.

Use the browser and execution tools actually available to the current session. A Claude in Chrome example is not an instruction to call that tool from Codex. A Codex session can run local tests and inspect a browser when its tools permit; ChatGPT without local execution can review supplied code or screenshots, but should report the app run as untested.

For a UI change, exercise the user action and inspect the rendered result. For a data change, validate a copied fixture and confirm existing records remain intact. If a required check cannot run, deliver the change with that specific verification gap rather than marking it complete. This is the same gate below, bound to the real surface rather than a brand name.

---

<a id="3-four-claudemd-patterns-for-helper-apps"></a>

## 3. Four Shared-Policy Patterns for Helper Apps

These layer on top of the general project instruction advice in [Guide 01](./01_PROJECT_INSTRUCTIONS.md). Each is one short block. Together they prevent the drift and false-done failure modes from Section 1.

**All four are checks, and it is worth knowing which layer you are on.** A rule in the shared policy catches a mistake after the assistant has made it, and it fails quietly when the file is long or the context is tight. *Structure* — one canonical helper rather than a list of five, a file format with nowhere to put the wrong thing, a layout where the bad state cannot be written — makes the mistake unconstructible instead. Checks are the cheap layer and for a helper app they are usually enough. When you notice yourself adding a rule to suppress what another rule causes, or stating the same convention in a third place, the cheap layer has stopped working and the fix is structural; [Guide 29](./29_SPEC_BEFORE_REBUILD.md) is what to do at that point.

### Pattern A — The Domain Invariant

Every helper app has one non-negotiable truth about its data. Money in = money out plus savings. Books read this year + books to read = total books. Sum of time tracked per project = total time tracked. Find yours, state it in one line, and tell the assistant to preserve it through every change.

```markdown
## Invariant

`sum(parts) == whole` at all times. Any change that affects the parts or the
whole must recompute both and verify equality before writing to disk.
Never compute this by hand — always call the canonical helper.
```

The invariant is the thing a reviewer would catch in five seconds but the assistant will happily introduce a regression for if it isn't written down. One line, one invariant. If you have two, you have two sections. If you have seven, your app is bigger than a helper app.

### Pattern B — The Helper Index

Every helper app accumulates a small library of utility functions that cover 90% of the common cases — a currency formatter, an ID generator, a DOM-escape helper, a toast popup, whatever. The drift failure mode is the assistant writing a sixth variant of `formatMoney` in session twelve because it didn't know about the first five.

Fix it with a named list at the top of the shared policy:

```markdown
## Helpers — check these first before writing new code

- `fmt(value, currency)` in `lib/format.js` — all currency display
- `escapeHtml(str)` in `lib/dom.js` — all dynamic HTML
- `newId()` in `lib/id.js` — all new entity IDs
- `toast(msg)` in `lib/ui.js` — all user-visible confirmations
- `readJSON(path)` / `writeJSON(path, obj)` in `lib/storage.js` — all persistence

Before writing a new utility, check whether one of these already covers the need.
```

Keep it to the 5–10 helpers that cover the common paths. Not a full API reference — a *reuse checklist*. Update it whenever you consolidate a new helper.

### Pattern C — Verification Gates

State, per class of change, what "done" requires. Not "run the tests" — specific, observable verification steps tied to the actual MCP tools the assistant has.

```markdown
## Verification — before reporting any change as done

- Smoke check → `[one command or click path that exercises the main screen]`; expect `[visible result]`.
- UI / CSS change → take a screenshot via a browser MCP such as the assistant in
  Chrome (or another preview/screenshot MCP if you have one installed),
  confirm the element looks correct. Code review alone is not enough.
  Check phone width and the narrowest desktop width as well as full width,
  and measure the position of elements that must line up.
- Data mutation → reload the app, re-read the affected file, confirm the
  invariant from the Invariant section still holds.
- New feature → run the happy path end-to-end in the browser; then try one
  edge case (empty list, long string, negative number).
- Refactor → run the smoke check above and confirm no user-visible change.
```

The point is to deny the assistant the move of writing code, noting the code compiles, and reporting success. The gate is a tool call, not a promise.

Three refinements are worth building into the gates from the start.

**Check the whole output, not the part you changed.** The expensive bugs are the ones that leave the output *self-consistent while wrong* — a figure converted in one place and displayed in another, an invariant that holds because both sides are wrong in the same direction. A gate that looks only at the screen you touched passes straight over that class. Where the app has a few derived surfaces — a summary, a list, an export — have the gate capture all of them in one run, so a change that moves two of them in step is visible.

**Compute the expected answer before you ask for it.** When a gate involves a number, work it out by hand from the invariant first and put it in the prompt. Asking the assistant what the total should be and then checking that the app agrees tests only that two runs of the same reasoning agree, which is not evidence that either is right.

**Name the fast command.** The assistant runs the command the gate names, as written. Put the parallel form there (`pytest -n auto`, not `pytest`), and say when to drop it: a single test, or a debugger.

### Pattern D — Convention Normalisations

The small one-line rules that prevent repeated conversations: sign conventions, ordering rules, string-handling rules, language-parity rules. One line per convention.

```markdown
## Conventions

- Money amounts are stored signed; display with `Math.abs()` and the sign
  applied explicitly. Never render a raw negative string.
- Array order IS display order — there is no separate `order` field.
- Every user-visible string lives in `i18n.js` with both `en` and `fi` keys.
  Never hardcode.
- Never interpolate user data into `innerHTML`. Use `textContent` or
  `escapeHtml()`.
```

Each line is there because you caught the same bug twice and don't want to catch it a third time. When a new convention emerges from a review comment, promote it to this list the same session.

---

## 4. Keep the Permission Surface Tight

For either platform, grant only the filesystem, execution and browser/app access needed to build and verify the helper. Codex uses its native sandbox, approvals and optional hooks (Guides 12 and 35); ChatGPT uses the grants on its chosen execution surface. The following settings paths are specifically for Claude Code.

`.claude/settings.local.json` is the machine-local, uncommitted settings file where your personal permission allow-list for this project lives; the shared `.claude/settings.json` also carries permissions and is committed. For a helper app, the allow-list should contain the minimum set of tools Claude actually needs to build and verify the app — and nothing else. See [Guide 12](./12_SECURITY.md) for the broader threat model; the helper-app-specific guidance is:

- The run command for your local preview (`python3 -m http.server 8081`, `npm run dev`, whatever) — one entry.
- The MCP tools you use for visual verification — a browser MCP such as Claude in Chrome, or another preview/screenshot MCP if you have one installed — only the ones you actually rely on.
- The git/gh commands you use for committing and pushing.
- Nothing else. No broad shell allow. No filesystem wildcards.

A tight allow-list is cheap insurance against the assistant deciding, mid-session, to install a dependency, delete a file, or run a script you didn't expect. You will feel a few extra permission prompts early on; you will stop feeling them once the list covers your real workflow.

---

## 5. The Iteration Loop

Helper apps are built feature-by-feature over dozens of short sessions. The loop that works:

1. **You describe the next feature in one sentence.**
2. **the assistant drafts a plan as a checklist** — a short `.md` file in a `plans/` folder, with checkbox items, the exact file paths that will change, and inline sketches of the key changes. Plan mode ([Guide 20](./20_INTERACTIVE_PROMPTING.md)) is built for this.
3. **You read the plan, push back on anything off-base, approve.**
4. **the assistant executes item by item, committing per logical chunk.** Small commits with conventional messages (`feat(scope): …`, `fix(scope): …`) — cheap to revert.
5. **Verification gate runs** — per Pattern C. Screenshot, reload, smoke check. The assistant reports "done" only after the gate passes.
6. **Promote any lesson** — if the review surfaced a new convention, add one line to Pattern D. If a new helper landed, add it to Pattern B.

Step 6 is the drift defence. Without it, the shared policy and the code diverge, and the app rots. With it, the shared policy *is* the collaboration memory and stays usable six months in.

---

## 6. Early Hardening

Guardrails are cheap on day 1 and painful to retrofit. Before the app has any real data in it, decide:

- **Unsafe-HTML rule.** If the app renders any dynamic content, ban raw string interpolation into HTML in the shared policy from the start. Retrofitting this once there are fifty `innerHTML` calls is a multi-day sweep.
- **Secret handling.** If the app ever calls an external API, decide where the key lives (env var, local file outside the repo) and write that in the shared policy. Never let the first version hardcode a key "temporarily".
- **Input validation at the boundary.** Any data read from disk, URL, or user input gets validated once at the boundary. The assistant will follow this if it is stated; it will not invent it unprompted.
- **Data backup.** If the app writes to local files that matter to you, decide a backup strategy (git commit of the data, periodic copy) before the first real entry goes in.
- **Strict command-line interface.** If the assistant drives the app through a script or CLI, the CLI rejects unknown flags per command instead of ignoring them. A flag silently ignored on the wrong subcommand exits 0 with confident, wrong output, and the assistant reports that output as the answer. State the rule in the shared policy, and check that the argument parser fails loudly on an option the command does not take.
- **Run-time guard for an architectural rule.** A rule such as "only the storage module writes files" is easy to state and easy to break by a route a source lint cannot see: an alias, a `getattr`, a shell `mv` in a subprocess. A lint reads how a call is spelled; a run-time guard sees what it does. In Python, `sys.addaudithook` in the test suite receives an event for every file open (with its mode or flags), mkdir, rename, removal and subprocess launch, and can fail the test when a write comes from outside the allowed module. It does not see what a child process or a C extension does inside itself, which is why the subprocess launch is checked. On Windows the subprocess event carries one joined command-line string rather than a list, so split it with `shlex.split(posix=False)` and strip the quotes before matching. Name the guard in the shared policy next to the rule it enforces.
- **A suite that stays cheap.** The assistant runs the test suite before every "done", so its length is paid on every change, and a slow suite gets skipped or run on a subset. Give each test its own temporary folder and no fixed ports or shared globals from the start; a parallel runner then works with no test changes (in Python, `pytest -n auto` with pytest-xdist). Build an expensive fixture once per test process and copy it into each test, such as a database migrated to the newest schema. Before tuning CI, read the per-step timings of a run (`gh run view <id> --json jobs`) and profile one typical test file: in one Python/React project, installs and caching took seconds, and the whole cost was a single-process test step that rebuilt the database for every test. Parallel running and a copied database took that project's longest CI job from 36 to 13 minutes. Expect a few tests that assumed background jobs finish in the order they started; they pass alone and fail under parallel load, and the fix is in the test, not the runner.
- **API version awareness.** Record the provider, endpoint and supported model in the app contract. Check current official documentation before changing model-specific parameters. Anthropic Messages and OpenAI Responses are separate APIs; neither thinking controls nor assistant-prefill behavior should be transferred by renaming fields. The dated parameter facts and their sources are in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts).

Eight lines in the shared policy. A few minutes on day 1. Many hours not spent later.

---

## 7. Anti-Patterns

- **CLAUDE.md drift.** Rules in CLAUDE.md that no longer match the code. Fix by running [`tasks/audit-claude-md.md`](./tasks/audit-claude-md.md) every few weeks, or whenever the app has had a big reshuffle.
- **Inventing new helpers.** the assistant writes a sixth formatter because it didn't check Pattern B. Fix by making the helper index the first thing the assistant sees in the shared policy, and by making the miss cost something in review — add the missed helper to the index and note the miss in the plan review.
- **Declaring "done" before verification.** The most common false-done. Fix by making Pattern C specific enough that "done" requires a tool call with visible output, not a self-report.
- **Broad permission grants.** "Allow all Bash" because a prompt was annoying. Fix by auditing `.claude/settings.local.json` back down to the real list the moment the session ends.
- **Skipping the plan for "small" changes.** The change is never as small as it looks. A 60-second plan avoids a 20-minute cleanup.
- **Treating this as a product.** The moment you think about sharing it, adding a second user, or deploying it — stop. This guide no longer applies on its own. You are now in real-engineering territory, and [Guide 36](./36_MULTI_SESSION_APPS.md) applies as well.

---

## 8. When to Stop Using This Guide

Helper apps have a ceiling. Signs you have hit it:

- More than one person uses it.
- It stores data you would be upset to lose and you have no backup story.
- You are adding auth, multi-tenancy, or a server.
- The shared policy has grown past a page and the patterns here no longer fit.

At that point, the tool has graduated. It needs proper architecture, proper tests, proper deployment — and a collaboration model that goes beyond CLAUDE.md guardrails. Cluide does not cover the engineering itself. [Guide 36](./36_MULTI_SESSION_APPS.md) covers the collaboration model: the design system, day-one setup, validation passes and parallel sessions that an app built by many assistant sessions needs. Keep the patterns from this guide that still pay rent.

---

## 9. Checklist

Before you consider the helper app's shared policy "done":

- [ ] One-line invariant written and linked to its canonical helper.
- [ ] Helper index with 5–10 entries, each with a file path.
- [ ] Verification gates per class of change, each tied to a specific MCP tool call.
- [ ] Convention list populated with the rules you have already caught yourself breaking.
- [ ] `.claude/settings.local.json` lists only the tools the workflow actually uses.
- [ ] `plans/` folder exists; use a simple feature-plan format (goal, checkboxed steps, file paths touched).
- [ ] All eight Early Hardening items written *before* the code needs them, or a one-line reason why one does not apply.

If each of those is in place, the app can survive six months of vibe-coding without rotting.
