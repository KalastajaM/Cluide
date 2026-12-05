# Task: Tune Instruction Layers

> **Portable task** — copy this file to any project's `tasks/` directory and run:
> `Run tasks/tune-instruction-layers.md`
> **Source guides:** `25_PROJECT_INSTRUCTION_LAYERS.md` (the layer split), `01_PROJECT_INSTRUCTIONS.md` (the CLAUDE.md body).

## Runtime route

Name the target surface and available tools before running steps. Claude-only policy lives in `CLAUDE.md`; Codex uses `AGENTS.md`; dual-platform shares `AGENTS.md` through a thin Claude adapter. References below to editing project rules mean that selected policy, not duplicated adapters. ChatGPT source projects use project instructions and dated sources; without write access, return replacement artifacts and record refresh as pending.

Execute only the selected native branch. Claude commands/settings/hooks are Claude-only; never install them as an OpenAI fix. Missing access is **unverified**; an unnecessary capability is **N/A**. Use an available, permitted question tool or concise chat, reusing existing answers and authorization. Unattended runs record unresolved decisions. Report applied versus drafted changes and fresh-session verification per supported surface; untested is not passed.

## Native implementation

Select layers per surface before Step 0. Codex local has effective ancestor/project `AGENTS.md` and overrides; app fields are N/A unless an actual product field exists. ChatGPT has project instructions and uploaded/linked sources: read through exposed tools/UI or request the current text, record source revisions and produce replacements when no write path exists. Claude Code uses its native instruction chain; Cowork uses app fields plus the folder bootstrap. In mixed projects compare every surface with the same shared policy and keep a dated mirror per product.

`spaces.json`, session-history paths and account-field diagnostics below apply only to Cowork/Claude. They are app-internal and must be re-verified before use; never use them as evidence about ChatGPT/Codex. For OpenAI, replace Step 1 with the native inspection above and apply Steps 2–5 to those layers. Missing access yields a partial review with named gaps. Do not require a mounted local folder for a source-only project. Finish with a fresh-session loading check per surface and report unapplied field/source changes separately.

## Purpose

Review one project's three instruction layers — the app-side **description** field, the app-side **project instructions** field, and **CLAUDE.md** — so each carries what belongs in it and nothing else, and so the three do not contradict each other.

Use it when a project's purpose has shifted, when a session behaved as though it had rules you don't recognise, when the app-side fields were last touched at setup and never since, or as the fix for a dimension-20 finding from `analyze-project.md`.

The asymmetry that shapes this task: the app-side fields are **readable but unversioned**. In a classic project (chat or Cowork) **you apply them, not Claude** — a session cannot write them. In a Claude project with a coordinator (Guide 25, *Projects with a coordinator*) the fields are the one-line **goal** and the **project instructions**, and Claude can change the instructions when asked; this task still treats every field change as approval-gated, applied only as the exact text you approved. So this task reads all three layers, but produces two different kinds of output — approval-gated edits for CLAUDE.md, and ready-to-paste text for the fields.

---

## Instructions

> **Clarifying questions:** use an available question tool when the runtime permits it; otherwise ask concisely in chat. Reuse answers already supplied.

### Step 0 — Preconditions

- If the target has a project folder, it is mounted; if not, ask for it. A project with no folder (a chat or source-only project) does not need one: continue with the field review (Step 1).
- Read the target's own `CLAUDE.md` and `README` first. Local conventions are authoritative: a deliberate deviation from Guide 25 is a **conflict to confirm**, not a defect to fix.
- Read Guide 25, and Guide 01 for the CLAUDE.md body.

### Step 1 — Read the app-side fields

Ask the user to paste the current text of both fields, with the date they read them — or read them through the app UI or a documented connector when the session has one (Guide 25, *Reading the app-side fields*). Record the product, the project, the observed text and the read date.

Optionally, as a hint only: earlier Cowork workflows read a macOS `spaces.json` cache of the fields. Guide 25 calls it an internal, possibly stale cache and not evidence of the current UI value, so check it only if it is already readable in this session, and never ask for a filesystem grant to reach it:

```bash
ls ~/Library/Application\ Support/Claude/local-agent-mode-sessions/*/*/spaces.json
```

If it is readable, read the entry whose `name` (or `folders[].path`) matches the target and take `description`, `instructions`, `folders` and `updatedAt`. Label anything taken from it *cache, possibly stale*, and never quote it as the current field text.

Three things to get right:

- **Absent ≠ empty.** In the cache, `description` and `instructions` are missing keys when unset, not empty strings. "No instructions field" and "an instructions field containing nothing" are the same state here — report it as *unset*.
- **Report freshness.** State the read date alongside anything you quote (for the cache, convert `updatedAt`, epoch ms, to a readable date). If it predates a change the user says they made, ask them to confirm that one field rather than distrusting the whole source.
- **Ignore the siblings.** If you read the cache: `remote-session-spaces.json` holds session/folder state only; any `spaces copy.json` is a stale duplicate.

**If neither the UI, a connector, a paste nor the cache gives you the text**, or this is not a Cowork project, say so plainly and ask the user to paste the two field texts. Do not guess, and do not silently review only CLAUDE.md: a two-layer review reported as a three-layer review is the failure this task exists to prevent.

For a **Claude project with a coordinator**, the fields are different (Guide 25, *Projects with a coordinator*):

- Read the **goal** (Project settings > General) and the **project instructions** (Project settings > Memory > Project instructions, up to 16,000 characters) — from the settings page, or from the instructions as they appear in this session's own context when it runs in the project (that copy is what the session started with; after an edit, read back from the settings page or a new thread, because changes reach new threads only). There is no description field; review the goal where Step 2 says *Description*.
- Read the repository `CLAUDE.md` (and the `AGENTS.md` it imports) as the third layer: every cloud thread loads it from its clone.
- List **project memory** (Project settings > Memory, the `MEMORY.md` index and its files) as a layer to check, not to tune: Claude writes it, so in Step 2 look only for standing rules that belong in the shared policy, and for material under `imported/` left by an upgrade from a classic project.

For a **chat project** (no folder), there is no CLAUDE.md layer: the instructions field is the whole contract. Review only the two fields, judged as a mini CLAUDE.md (Guide 25, *Chat projects*), and skip Steps 4 and 5.

### Step 2 — Diagnose each layer (read-only)

Against Guide 25:

**Description.** States what the project does (not how)? Names the concrete entities that make it unmistakable? Free of rules? Unique — not a duplicate of another project's, which is worth checking against the other descriptions the cache shows (if you read it) or the user pastes? Still true after whatever the project has become?

**Instructions.** Contains only what must hold before any file is read — bootstrap, mount verification, restated hard safety rules, session posture, bridge guard? Anything long, evolving, or reference-shaped that belongs in the shared policy (`AGENTS.md`, or `CLAUDE.md` in a Claude-only project) instead? Conversely, for a project with real-world stakes: is the one hard safety rule present, or does it depend entirely on a mount succeeding?

**The shared policy (`AGENTS.md`, or `CLAUDE.md` in a Claude-only project).** Judged against Guide 01 for the body. For this task specifically: does it contradict either field? Is there a settings mirror (the *Applied settings and sources* table in `PLATFORM_SETUP.md`; read a legacy mirror block in `CLAUDE.md` too, if one exists), is it labelled as a mirror, and does it match the live text you just read?

**Across layers.** Every rule and fact has exactly one home (Guide 23's single-owner principle applied across layers). The one sanctioned duplication is a hard safety rule restated in the instructions field. Anything else stated twice is a finding — name which layer should own it.

Produce a short findings list, one line each, with the layer and the guide section — and name the layers
you checked and found sound. A project whose three layers are healthy should read as healthy, not as an
empty findings list.

**Finding discipline.** For anything that rests on judgement rather than on a file being present or
absent, carry a **confidence** (high / medium / low) and a **would-drop-it-if** line naming the evidence
that would make you withdraw the finding. A finding with no answer to that question is an opinion — leave
it out rather than padding the report with it. When the user pushes back, check the finding against its
would-drop-it-if line instead of trading verdicts (`27_INDEPENDENT_JUDGMENT.md`).

### Step 3 — Present the plan and get sign-off

Two separate blocks, because they are applied by different hands:

1. **Shared-policy edits** (`AGENTS.md`, or `CLAUDE.md` in a Claude-only project) — an itemised list of what changes and why. Approval-gated.
2. **Field texts** — the full proposed replacement text for the description (or goal) and/or instructions field, each in its own fenced block, ready to paste. Show the current text alongside so the user can see what changes. Do not propose a field edit that only reformats.
   - In a project with a coordinator, offer to apply the approved text yourself instead of the user pasting it. Apply exactly the approved text, nothing more. Changes reach new threads only.

State explicitly which findings you are *not* proposing to fix and why (usually: a deliberate local convention).

Then **stop and wait**. Do not proceed on assumed approval.

### Step 4 — Take a restore point, then apply the shared-policy edits

Before the first edit, take a way back: a git commit or tag when the project is under version control, otherwise a dated copy of the shared policy (`AGENTS.md`, or `CLAUDE.md` in a Claude-only project), and of `UI-FIELDS.md` if it exists, stored outside the working tree. Confirm it exists before writing anything. Rewriting the instruction layer is a structural change — a bad rewrite is not obvious until a later session behaves oddly, which is exactly when nobody remembers what the file used to say.

Apply only what was approved. If applying reveals something the plan missed, stop and present a revised plan rather than improvising.

### Step 5 — Update the mirror block

Once the user confirms they have pasted the field texts into the app — or, in a project with a coordinator, once you have applied the approved text and read it back from Project settings and it matches — update the settings mirror — the *Applied settings and sources* table in the target's `PLATFORM_SETUP.md`, with `UI-FIELDS.md` beside it only for texts too long for the table — to the new verbatim text, with today's date as last-verified. Never create a mirror block in `CLAUDE.md`; if the target has no `PLATFORM_SETUP.md`, propose adding one from `templates/PROJECT_TEMPLATE/` in the Step 3 plan.

If the user has not pasted them yet, do **not** update the mirror — a mirror that describes text nobody applied is worse than a stale one, because it reads as verified. Leave it and say what is outstanding.

## Account-level mode: the two account fields

<!-- harvested: 2026-08-09 from a multi-project maintenance setup -->

The account-wide preferences and the Cowork-wide instructions (Guide 25, *The account layers above the project*) are tuned with the same loop as the project fields — diagnose, plan, sign-off, apply, mirror — plus two evidence steps the project mode does not have.

**Evidence 1 — session history.** The desktop app stores one JSON record per session under `~/Library/Application Support/Claude/local-agent-mode-sessions/<accountId>/<profileId>/`, including each session's opening prompt, title, model, and connected folders. *App-internal, verified August 2026 — re-verify after app updates.* Read the files only if they are already readable in this session — do not widen a filesystem grant to reach them, as with `spaces.json` above — or have the user zip the JSONs and attach the archive to a session. Session openers are ground truth about real prompting style. Three metrics turn them into instruction evidence:

- how often the user explicitly invites clarifying questions — calibrates the ask-vs-proceed default;
- the opening-prompt length distribution — whether the instructions should tell Claude to interpret terse prompts against project files instead of asking;
- the language and terminology mix — what the instructions should say about working languages and domain terms.

Exclude scheduled-task openers before computing anything (they start with a scheduled-task marker) — they are machine-written and swamp the human signal.

**Evidence 2 — probe tests.** Before shipping a candidate instruction set, give it to a subagent together with a handful of representative requests and check the simulated behavior for over-asking, literal misreadings of ambiguous rules, and contradiction pairs. A rule that reads clearly to its author can still fail this test; fix the rule, not the probe.

## Output

1. A three-layer findings list (Step 2).
2. A change plan: shared-policy edits + ready-to-paste field texts (Step 3).
3. On approval: applied shared-policy edits and an updated, dated settings mirror.
4. A closing note naming anything still outstanding — specifically any field text the user has not yet pasted, or that was applied but not yet read back.

## Constraints

- Read-only until Step 3 is approved.
- **Never write to `spaces.json`.** The app rewrites it wholesale from memory, so an edit made while the app runs is silently discarded — and a change the user believes is applied but isn't is the worst outcome this task can produce. Field changes are always ready-to-paste text, applied only through the app — by the user, or by Claude in a project with a coordinator after approval of the exact text.
- Never report a partial review as a full one. If a layer could not be read, say which and why.
- Respect the target's own shared policy (`AGENTS.md`, or `CLAUDE.md` in a Claude-only project); flag conflicts rather than overriding.
- Quote a field only with its source (UI, connector, paste, cache) and read date.
- Do not touch other projects' entries in `spaces.json`, even read-only, beyond the description-uniqueness check — and report that check as a comparison, never by quoting another project's content.
