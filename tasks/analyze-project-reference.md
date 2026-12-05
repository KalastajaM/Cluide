# Reference: Analyze Project

> Companion to `tasks/analyze-project.md` — read on demand. Holds the per-dimension criteria, the
> project-type detection signals, the input-handling detail, and the `CLUIDE_IMPROVEMENT_PLAN.md`
> output template. Keeping this out of the procedure file keeps the always-loaded task lean
> (Guide 06, the `TASK.md` / `TASK_REFERENCE.md` split).

---

## § Project-type detection

Record **surface(s)** and **purpose** separately. Confirm the surface from the runtime, project settings or user; a file suggests intent but does not establish availability.

| Evidence | Surface or purpose |
|---|---|
| Claude Code runtime and `.claude/` configuration | Claude Code |
| Cowork project settings and scheduler registrations | Cowork; `TASK.md` alone is not a Cowork signal |
| ChatGPT project instructions and uploaded/linked source inventory | ChatGPT source project; record source revision and available write tools |
| Codex runtime, `AGENTS.md`, `.agents/skills/`, or verified Codex configuration | Codex local; establish whether the checkout is writable |
| Both Claude Code and Cowork are confirmed | Claude Code + Cowork (one platform) |
| `GEMINI.md`, `.agents/rules/`, or Gemini app notebook instructions or uploaded skills (the Google surfaces Guide 35 §9 lists) | Antigravity / Gemini app (documented, untested); establish what is actually in use |
| A shared policy file plus any two of a Claude surface, an OpenAI surface and a Google surface are confirmed | Dual- or multi-platform (Guide 35) |
| A small local app with invariants and a helper index | Helper-app purpose (Guide 22), independent of surface |
| An app used by more than one person or on more than one device class, or built by several sessions with worktrees or concurrent commits | Multi-session app purpose (Guide 36), independent of surface; usually also scored under Guide 22 |
| Knowledge index, source layer and schema | Knowledge-base/wiki purpose (Guide 15), independent of surface |

Inventory capabilities separately: instruction loader, skills, shell/files, connectors, enforced permissions, scheduler and metrics. Mark each **verified counterpart**, **no verified counterpart**, or **untested**, with evidence. An unavailable optional mechanism is N/A; an unavailable mechanism required for the intended workflow is a capability gap, not a demand to install Claude configuration. Unread app fields or sources are unverified coverage, never healthy by default.

---

## § Dimension criteria

For each dimension: what **healthy** looks like, the **checks** to run against the target, the **guide**
it's judged against, and the **fix** task/skill the plan recommends. Apply read-only. Where a dimension has an
`audit-*` task, the criteria live in that task and this file delegates to it rather than restating them:
run the audit read-only and score from what it reports. Numbers in particular belong in one place — a
threshold copied here goes stale silently, because nothing breaks when the audit task changes it.

> **These dimension numbers are a public surface.** Tools and projects outside this repo cite dimensions by
> number, and a renumbering silently changes what those citations mean. Add new dimensions at the end;
> never renumber or reuse a retired number, and if one must go, leave its number in place marked retired.
> Before changing a number, a filename in `tasks/`, or a guide number, check who depends on it and rewire
> them in the same change (Guide 23). Anything downstream needs from this file — including how many
> dimensions there are — should be read from here rather than copied into the consumer.

### 1. Project type & structure — guides 13, 18, 24 → `onboard-project` / `reorganize-project`
- **Healthy:** definition files and state files live together and the intended surfaces can read them; the layout matches the Guide 18 "full picture" for the project's type; definitions, state and outputs each have a home, and the layout has held up as the project grew (Guide 24); where material reaches the project outside a chat, there is one intake folder and it is empty at rest.
- **Checks:** does the layout match the confirmed runtime and its native configuration/source model? Are state files (`RUN_LOG.md`, `IMPROVEMENTS.md`) co-located with definitions? Any orphaned or duplicated config? Are generated outputs accumulating at the root instead of in their own folder? Do recurring files of the same kind share a format? Does inbound material that arrives outside a chat (scans, exports, downloads, files handed over by someone else) have a named landing place, or is it accumulating at the root? If there is an intake folder, does it have permanent residents, and does the selected shared policy say what the assistant may file where? **N/A** for the intake checks where every input arrives through a session. If a restructure is warranted, recommend `reorganize-project` rather than ad-hoc moves.

### 2. Project instruction quality — guides 01, 16, 02 → `setup-claude-md` / `audit-claude-md`

Check whether context discovery can overlap with scoped supervised work, with explicit unknowns and task-specific permission gates.

- **Healthy:** present, lean, sectioned, and current — `audit-claude-md.md` holds the length target and the required sections.
- **Checks:** run `audit-claude-md.md`'s checklist read-only. Flag a missing or empty native instruction target or project bootstrap, bloat against its stated target, missing core sections, rules contradicted by observed behaviour, and vague instructions that should be examples (Guide 02).

### 3. Skills — guides 03, 02 → `setup-skill` / `audit-skill`
- **Healthy:** each skill has a trigger-quality `description` (concrete phrases), a complete workflow, a specified output format, named tools, and edge-case handling. Hard prohibitions are backed by actual runtime permissions or restricted connector scopes; metadata alone is not proof of denial.
- **Checks:** weak/generic descriptions that won't trigger; missing output format; unnamed tools; no edge cases; skill that should be a task (or vice-versa, per Guide 03). Check native discovery and supported metadata for the declared surface. For prohibitions, inspect actual tool grants and sandbox/approval controls; never require Claude frontmatter for Codex or source-only ChatGPT.

### 4. Memory & profile — guides 04, 14 → `setup-memory` / `audit-memory`

Check correction provenance, genuine user-confirmation tags, source reliability rather than recency alone, and recovery for valuable ignored memory.

- **Healthy:** an appropriate layer from Guide 04 (separate native conversational and coding-agent memory, `.auto-memory/`, or profile files) is in place where cross-session persistence is needed, and it is the *right* one — scheduled tasks use `.auto-memory/` or profiles, never native memory (Guide 04). `audit-memory.md` holds the size targets and the per-layer checks.
- **Checks:** run `audit-memory.md` read-only against every layer present, not just `.auto-memory/`. Flag persistence expected but absent, bloated always-loaded memory, stale or duplicated entries, facts that belong in a profile rather than memory, and a scheduled task relying on native memory. Do not report "no memory system" on the absence of `.auto-memory/` alone — check for native memory and profile files first.

### 5. Scheduled-task efficiency — guide 06 → `setup-scheduled-task` / `audit-task-efficiency`
- **Healthy:** `TASK.md` within the cap `audit-task-efficiency.md` holds, heavy detail split to `TASK_REFERENCE.md`, fixed-format output scripted, partial reads, two-pass triage, hard size limits, run dedup.
- **Checks:** run `audit-task-efficiency.md`'s six checks read-only against each task file. Flag oversized always-loaded files, un-scripted fixed-format generation, full-file reads, unbounded logs.

### 6. Task self-improvement — guide 07 (incl. Part 9) → `setup-self-improving-task`
- **Healthy:** recurring tasks carry `IMPROVEMENTS.md` with counters, apply-vs-propose discipline, refactor triggers, and a run log, in the shape `templates/TASK_TEMPLATE/IMPROVEMENTS.md` defines.
- **Checks:** scheduled task without a self-improvement loop? An `IMPROVEMENTS.md` that has outgrown the template's size rule, with Applied Fixes never archived — `audit-cost.md` carries that threshold, read it there. No refactor trigger at all?

### 7. Cost & performance — guide 10 → `audit-cost`
- **Healthy:** per-run metrics captured, model tier matches the work, file budgets respected, no cost spikes. `audit-cost.md` holds the budgets, the tier table and the current pricing pointer.
- **Checks:** run `audit-cost.md` read-only. Flag the absence of any run metrics, an over-tier model for mechanical work, expensive steps with no triage, and unbounded always-loaded files. Do not quote a model name or a price from memory — the audit task reads them from Guide 10, which checks the relevant vendor’s official sources; distinguish API cost from subscription allowance.

### 8. Orchestration — guide 09 → `setup-orchestration`
- **Healthy:** multiple coordinated tasks use shared state with `updated_at`, clear ownership, freshness/skip handling.
- **Checks:** multiple tasks sharing data via implicit coupling? Missing freshness checks? One task editing another's section?

### 9. MCP servers — guide 05 → `setup-mcp`
- **Healthy:** servers configured at the right scope (global vs project), tool names referenced correctly in skills, credentials handled per Guide 12.
- **Checks:** skills referencing tools from unconfigured servers? Over-broad server scope? Credentials in the wrong place (see Security)?

### 10. Security — guide 12 → `setup-security` / `security-review` skill
- **Healthy:** no committed secrets, MCP servers trust-evaluated, effective least-privilege sandbox, approval and connector controls for each executing surface, session-data hygiene, prompt-injection awareness in autonomous tasks.
- **Checks:** grep for credential patterns (report **location only**, never values); permission breadth; unrestricted shell or network access without a justified permission policy; autonomous task handling untrusted input without guardrails. For a deeper pass, recommend the `security-review` skill.

### 11. Git & ignore hygiene — guide 11 → `setup-github` / `setup-ignore-hygiene` / `audit-file-hygiene` / `git-guru` skill

Check staged content and retained history before publication, clean generic exports, and backups for non-regenerable ignored state.

- **Healthy:** `.gitignore` excludes run logs / outputs / personal data; context-loading rules exclude large generated content; `.claudeignore` is only a Claude advisory convention; tracked files that should be ignored are untracked; the working tree is free of OS junk, lock/temp files, and duplicate families. `setup-ignore-hygiene.md` owns the ignore-pattern list; `audit-file-hygiene.md` owns the clutter checks.
- **Checks:** run `audit-file-hygiene.md`'s six checks read-only for the working-tree half, and `setup-ignore-hygiene.md`'s audit step for the ignore-file half. Flag a missing `.gitignore` where git is used, run logs or secrets tracked, personal-data files committed, an ignore rule covering one artifact but not its near-identical sibling, and unnecessary generated material actually loaded as context; never require `.claudeignore` on OpenAI. For ongoing git operations and repo-flow problems (stale branches, sync drift, missing repo profile), the fix is installing and running the `git-guru` skill.

### 12. Output formatting — guide 19
- **Healthy:** user-facing output has a specified, consistent format; standalone reports use the self-contained HTML skeleton.
- **Checks:** tasks/skills producing wall-of-text output? A briefing or dashboard that would read better against Guide 19's HTML skeleton?

### 13. Interactive prompting, context scoping & independent judgment — guides 20, 26, 27 → `review-protocol` skill / guidance
- **Healthy:** tasks/skills use available runtime question tools or concise chat for choices, `@` references, and plan-mode-style review where it helps; the project is explicit about what a session needs loaded for a given kind of work, and review passes that should be blind are run in a session that has not already seen the material (Guide 26). Where the project has a review or second-opinion workflow, it has the assistant commit findings in writing before the operator states their own view, and does not read agreement between two same-prompt runs as confirmation (Guide 27).
- **Checks:** fixed-option decisions asked as free text? No statement anywhere of what a session should have mounted or read for a given workflow? A one-shot prompt designed and executed in the same session that produced it, where a clean run was the point? A review skill or task that invites the operator's own view up front, or a second-opinion step that reruns one prompt and treats the matching answer as corroboration (Guide 27)? For a project that reviews its own work with no protocol at all, the fix is installing the `review-protocol` skill; otherwise note as LOW-priority guidance.

### 14. Company policies — guide 21 → `setup-policies` / `policies-validator` skill
- **Healthy (only if the org has policies):** tiered enforcement (T1 block / T2 alert / T3 guidance) wired via the validator skill, policy content kept out of the repo.
- **Checks:** org policies that the assistant should honour but doesn't? Policy text pasted into the shared policy instead of referenced? **N/A** if no org policies apply.

### 15. Personal data layer — guide 14 → `setup-data-layer`
- **Healthy (only if the project reasons over personal data):** a deliberate pattern (Python feeder, JSON DB, browser extraction, vision) rather than ad-hoc pasting.
- **Checks:** large/no-API personal data handled by hand? **N/A** if the project has no personal-data inputs.

### 16. LLM wiki & personal knowledge layer — guides 15, 28 → `setup-wiki` (guide 15) / `setup-second-brain` (guide 28)
- **Healthy (knowledge-base projects only):** sources / wiki / schema layers, ingest-query-lint operations, index + log conventions. Where the project holds general notes rather than one curated domain, the second-brain shape applies instead (Guide 28): an index file cheap enough to always load, an inbox that is emptied rather than managed, homes sorted by when a note stops being relevant, and a review pass that prunes and resolves contradictions.
- **Checks:** a knowledge project using flat notes instead of a compounding wiki? A notes folder with no index, so any question loads the whole tree? An inbox or `unsorted/` with permanent residents (a project-level intake folder is dimension 1; this is the knowledge layer's own inbox)? Notes contradicting each other with nothing marked superseded? Curated domain material and general working notes mixed in one root (Guide 28 — the two need different handling)? **N/A** otherwise.

### 17. Helper-app patterns — guide 22 → guidance only
- **Healthy (small local tools only):** domain invariant + helper index + verification gates in the selected policy, verified least-privilege permissions.
- **Checks:** a vibe-coded helper drifting (duplicated helpers, stale project policy, no verification gates)? Guidance only. **N/A** otherwise.

### 18. Cowork-specific efficiency — guides 06, 13 → `cowork-optimizer` skill
- **Healthy (Cowork projects):** tasks structured for fast, cheap Cowork runs (the `cowork-optimizer` 8-dimension view).
- **Checks:** a Cowork task that's slow/expensive or structurally heavy? Recommend running the `cowork-optimizer` skill for the deep optimisation pass. **N/A** for every surface without Cowork.

### 19. Cross-project coupling — guide 23 → guidance only
Scores what one project reveals about its links to others. It does **not** compare projects against each
other: reconciling a fact that two projects state differently needs both of them available, which is
outside a single-project audit. Judge only what is visible from inside the target.
- **Healthy (only if the project references another):** every fact the project takes from elsewhere is
  pointed at, not restated; the dependency runs one way; each pointer names a canonical location and
  carries a freshness signal; shared facts the project itself owns are identifiable as its own.
- **Checks:** does the project mention another project's data? Are those mentions links to an owner, or
  local copies of a value that will drift? Any pointer to a file or fact with no owner named? Any sign the
  dependency runs both ways? Does anything read as authoritative here that another project plainly owns?
  For executable dependencies, identify owners of calculation, policy, interpretation and persistence;
  inspect the supported command/query contract, response identity/version checks and explicit offline
  behaviour. Trace subprocesses as well as imports before calling a baseline pinned. Are adopted rulings
  attributed, validated and frozen in reproducible tests? Assess only visible evidence; a missing sibling
  is an unverified integration check, not proof of compatibility. Reference-only projects need no command service.
  **N/A** if the project references no other project.

### 20. Instruction layers — guide 25 → `tune-instruction-layers`
- **Healthy:** each surface's native instruction loader or project bootstrap reaches the current shared policy; app fields have dated mirrors and uploaded sources have revision records. Shared rules have one owner.
- **Checks:** inspect effective `AGENTS.md` and any overrides for Codex, `CLAUDE.md` imports/fallbacks for Claude, and instructions plus sources for ChatGPT/Cowork. For a Claude project with a coordinator, check the goal and project instructions against the repository `CLAUDE.md` its cloud threads load, and check project memory for standing rules that belong in the shared policy. Use exposed app tools/UI or operator-provided text; Cowork's app-internal `spaces.json` is a Cowork-only, version-sensitive fallback, never an OpenAI source. Record each field's source and date. Local Codex without app fields has N/A app-field checks.
- **Coverage:** unread fields and unconfirmed source refreshes are **unverified**, with the specific missing evidence. Do not infer a missing instruction layer from the absence of `CLAUDE.md`, or claim a full pass from folder-only inspection.

### 21. Accretion & respecification — guide 29 → guidance only
- **Healthy:** every standing rule and every skill has one owner; fixes address a cause rather than
  suppressing a symptom; a learning log is distilled into properties rather than only appended to.
- **Checks:** count compensating machinery rather than judging tone — two skills that can trigger on the
  same request, a rule added to undo what another rule causes, one convention stated in three files, the
  same correction recurring across sessions, an invariant documented in prose with nothing enforcing it.
  Several classes tracing back to a shared root is the signal that respecification beats another patch;
  isolated defects are not. Guidance only. **N/A** for a young or small project.
  Where a migration is under way, check whether its exact legacy exceptions can only shrink, whether a
  planted violation tests the guard, and whether completed migration history has left active instructions
  contradicting the current rule. A shrinking exception count alone does not prevent replacement bypasses.

### 22. Controlled documents — guide 30 → guidance only
- **Healthy:** documents with an owner or an approver are named as such in the shared policy by path; Claude
  reviews them as tracked changes with explanatory comments and never accepts or approves; filenames are
  stable and carry no version number; one authored register with every other view generated from it.
- **Checks:** look for version numbers or `FINAL`/`v2` in document filenames, an approval status with no
  approver or date beside it, two places that both claim to answer "which version was approved", a
  generated view that has been hand-edited, and standing rules that live only in a skill description
  rather than in the shared policy. Guidance only. **N/A** for a project with no third-party-owned or approved
  documents.

### 23. Behaviour tests — guide 31 → `setup-behaviour-tests`
- **Healthy:** the rules and skills that would be costly to lose silently each have a case — a prompt plus
  checkable graders — under a test root; every positive trigger case has a negative neighbour; task cases
  run on fixtures; results are appended per run with date and model; the suite was run after the last
  model launch and after the last rule or skill edit.
- **Checks:** look for standing rules or skills with no case, a trigger case with no negative pair, a case
  whose prompt describes the test rather than making the request, a case pointed at live data, a results
  file overwritten rather than appended, and a rule edited after the last recorded run. **N/A** for a
  project with no standing rules, skills or scheduled tasks of its own.
  Where workflow coverage repeatedly drifts, inspect deterministic checks for task declarations, command
  coverage and close/recovery references. Keep structural results separate from behaviour results; check
  contradictory instructions even when their headers pass. Do not require metadata scaffolding without need.

### 24. Action authority — guide 32 → `setup-action-authority`

Check Class A with an empty approval table, scoped one-time Class B approval, standing-approval validity, private remote publication and actual remote draft disclosure.

- **Healthy:** every action the project's tasks and skills can take is classified by consequence; outbound
  and irreversible capabilities are absent from unattended tasks where the connector allows it, and the
  absence is a security-properties row; standing approvals carry shape, scope, limit, grant date, evidence
  and expiry; unattended tasks write outbound actions to an outbox and log each approval row they act under.
- **Checks:** look for authority granted by tool name ("may use Gmail"), a task that sends, posts or deletes
  with no approval row to cite, an approval with no limit or expiry, permission inferred from a previous
  session, a connector scope wider than the task's classified actions, and a boundary that lives only in a
  skill. **N/A** for a project whose tasks and skills can only read and write inside its own folder and
  have no multi-store recovery to assess.
  For multi-store actions, also inspect the authoritative commit, partial-success reporting, unknown-outcome
  handling and repeat safety. Does a failed mirror/log step replay a committed action? Can a retry materially
  change an approved preview without revalidation? Local multi-store workflows still receive these recovery
  checks even when outbound-action checks are N/A. Report untested recovery separately from prose coverage.

### 25. Retirement hygiene — guide 33 → `retire-project`
- **Healthy:** a project that has ended carries `RETIRED.md` and is archived, and nothing current points at
  it — no scheduled-task registration, no owner row, no present-tense memory line, no live grant; owned
  facts were transferred, retired or frozen and the registry says which.
- **Checks:** look for a scheduled task that is disabled but still registered, an owner row for a project
  nobody opens, a present-tense memory or second-brain line about a project with no recent activity, a
  public remote for an archived project, and a grant scoped to a project with no live task. **N/A** for a
  project with no dormant components and no dormant siblings.

### 26. Platform coexistence — guide 35 → `setup-dual-platform`
- **Healthy (only if the project is used from at least two of a Claude surface, an OpenAI surface and a Google surface, the last documented and untested per Guide 35):** one shared policy
  file, which each platform's native entry point adapts rather than restates; product-specific facts in the
  project carry a source and a date; every mechanism the project relies on that exists on only one platform
  is listed with its verified counterpart, or marked as having none; each recurring job has one owning
  platform; native memory, credentials and registrations stay platform-local; each supported surface has a
  recorded fresh-session check.
- **Checks:** look for a rule stated in both `CLAUDE.md` and `AGENTS.md` (or stated differently in each), a
  Claude adapter with no import or read fallback for the shared file, a mirror of `.claude/` produced by path
  conversion, a prose rule silently standing in for an enforcement mechanism the other platform lacks, the
  same scheduled job registered on both platforms, an uploaded-source copy older than the repository, and a
  surface described as supported with no check recorded. **N/A** for any single-platform project, including OpenAI-only, Google-only and Claude Code plus Cowork. Record confirmed surfaces as evidence.

### 27. Multi-session app builds — guide 36 → guidance only
- **Healthy (only for an app that has crossed the Guide 22 ceiling):** shared interface patterns exist as
  components rather than prose; a guard test blocks the drift the project already suffered (inline styles,
  language-file parity, layering), and each guard says what it skips; CI runs on every push; the shared
  policy carries a docs rule, a help-text rule, the widths the verification gate checks, reserved ports and
  the one-writer-per-worktree rule; demo seed data exists; new-user, consistency and security passes are on
  record; AI features enforce rules in code and report failures by their real cause.
- **Checks:** look for repeated same-shape fixes across pages in the commit history, repair commits that
  restore another commit's lost changes, several sessions committing to one branch from one checkout, a
  tracked screenshot or document built from real personal data, no CI configuration, and model output
  trusted for a safety rule. **N/A** for a single-user helper app (dimension 17) and for projects that are
  not apps.

### Guides not scored

These guides carry no dimension by design. Listed here so the guide-set coverage check in
`review-tasks.md` step 4c can tell a deliberate omission from an oversight.

| Guide | Why it is not scored |
|---|---|
| `00_QUICKSTART.md` | Onboarding path, not a property of a target project |
| `00_INDEX.md` | Index of this repo, not a standard to audit against |
| `08_SELFIMPROVE_TEMPLATE.md` | Pointer stub — its content merged into Guide 07 Part 9, which dimension 6 scores. The number is retained as a stable address |
| `17_TROUBLESHOOTING.md` | Diagnostic reference consulted when a check fails; nothing to score |
| `34_IMPORTING_FROM_OTHER_ASSISTANTS.md` | One-time onboarding motion, not a property of a target project; what it produces is scored by the dimensions of the homes it routes to |

---

## § Input handling

**Local folder.** Take a path; confirm you can list it (`ls [path]`). Read files directly. Write the
plan directly to `[path]/CLUIDE_IMPROVEMENT_PLAN.md`.

**ChatGPT/source-only project.** Read supplied project instructions and source artifacts, record revisions and omissions, and return the plan as an artifact if no write path exists. Do not claim it was saved into the project until the refreshed source is confirmed.

**GitHub repo.** In a remote/web session you can only read repos **added to the session's scope**.
- If scoped: read with the GitHub MCP tools — `get_file_contents` for known paths, `search_code` to
  discover structure (e.g. find `CLAUDE.md`, `SKILL.md`, `TASK.md`). List the tree to inventory.
- To check/extend scope, use the host's repo tools (`list_repos`, `add_repo`) where available.
- Write the plan via the GitHub MCP write path (`create_or_update_file`) on the user's working branch,
  **only after they confirm** — never push to an unexpected branch.
- If the repo is **not** in scope and can't be added: stop with —
  > "The target project isn't reachable from this session. Add the repo to scope (cloud) or run this
  > task locally where the project folder exists, then re-run."

Never guess at the contents of an unreachable target.

---

## § Improvement-plan template

The exact structure to write to `CLUIDE_IMPROVEMENT_PLAN.md`. Fill the placeholders; drop empty
priority sections; keep findings concrete and evidence-backed.

```markdown
# Cluide Improvement Plan — <project name>

> Generated <YYYY-MM-DD> · Surfaces: <Claude Code | Cowork | ChatGPT sources | Codex local | named combination> · Purpose: <purpose> · Analyzed against Cluide (full guide set)
> This is a proposal, not a change. Review it, then run the tasks named under "How to implement".

## Summary
<2–3 sentences: what the project is, overall health, and the headline gaps.>

## Scorecard
| Dimension | Status | Priority |
|-----------|--------|----------|
| Project instructions | ⚠ Partial | HIGH |
| Skills | ✓ Healthy | — |
| Security | ✗ Missing | HIGH |
| … | … | … |
<One row per applicable dimension. Status: ✓ Healthy / ⚠ Partial / ✗ Missing / — N/A.>

## Findings (prioritised)

### HIGH
- **<dimension>: <short finding>**
  - Now: <evidence — file:line / what's missing>
  - Guide: <NN> · Fix: run `<task or skill>`

### MEDIUM
- **<dimension>: <short finding>** — Now: <evidence> · Guide <NN> · Fix: `<task/skill>`

### LOW / optional
- **<dimension>: <short finding>** — <evidence> · Fix: `<task/skill>` (or guidance only)

## Open questions
<Anything still ambiguous that should be answered before implementing. Omit the section if none.>

## Revised in review
<Every finding dropped or re-prioritised after the draft was presented, one line each: what the draft
said, what changed, and on what evidence. Omit the section only if the draft survived unchanged.>

## Recommended implementation order
1. `<task/skill>` — <why first (usually security + CLAUDE.md before everything else)>
2. `<task/skill>` — <why next>
…

## How to implement
Each fix maps to a Cluide task or skill. When you're ready, run them in the order above — for example:
- `Run tasks/onboard-project.md` — for end-to-end setup of missing pieces
- `Run tasks/<specific-setup-or-audit>.md` — for a single dimension
- the `<skill>` skill — for <deep-dive, e.g. security-review / cowork-optimizer>

*The analysis stops at this plan. No changes have been made to the project.*
```

<!-- last reviewed: 2026-08-04 against 23_MULTI_PROJECT_SETUPS.md, 24_PROJECT_FOLDER_STRUCTURE.md, 25_PROJECT_INSTRUCTION_LAYERS.md, 26_CONTEXT_SCOPING.md -->

<!-- harvested: 2026-09-22 from a generic executive-support framework review; design review, not production validation -->
