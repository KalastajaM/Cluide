# 23 — Multi-Project Setups

> How to design and maintain several linked projects across Claude and OpenAI so shared facts stay consistent and each one stays focused. This is the cross-*project* extension of Guide 09 (which handles shared state and ownership across multiple *tasks* inside one assistant). Google surfaces (Antigravity and the Gemini app) follow the same principle; their mechanisms are listed in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts), documented and not yet tested.

Most setups start as one project and should stay that way. You reach for multiple projects when a single shared policy and folder start pulling in two directions at once: different purposes, different lifecycles, or data that keeps colliding. This guide covers when that moment has arrived, how to split cleanly when it has, what to do when two independent projects grow an overlap instead, and how to keep linked projects consistent and change them without breaking each other afterward.

## When to split

Prefer one project until it actively hurts. A single project is cheaper to reason about, mount, and audit. ("Mounting" throughout this guide means connecting a folder to a Cowork session; Guide 25 calls this a connected folder — the terms are interchangeable in these guides.) Split only when at least one of these is clearly true:

- **Two purposes, one folder.** The project serves two audiences or two jobs that share almost no files, and the shared policy has to context-switch to describe both.
- **Different lifecycles.** One part changes daily while another is a stable archive; one is active work while another is finished and kept for reference.
- **Data that keeps colliding.** The same fact is being restated in several places and drifting, or two workflows keep editing the same file for different reasons.
- **Access boundaries.** Part of the work needs to be mounted, shared, or scoped separately (for example, something you want to share without exposing the rest).

Signs you should **not** split: the folder is merely large but coherent; you only want tidier subfolders (use folder structure, not a new project); the parts are edited together in the same workflow. Splitting has a real cost (cross-project references, extra mounts, and the ownership discipline below), so the collision has to be worth paying for.

Threads inside one claude.ai project with a coordinator are not separate projects for this guide's purposes: they share its instructions, memory and repositories, so dividing work between them is a task boundary ([Guide 09](./09_MULTI_TASK_ORCHESTRATION.md)), not a split.

The best seam almost always follows a **data owner**: split so that each shared fact ends up with exactly one project that naturally owns it. If you cannot name the owner of a fact after the split, the seam is in the wrong place.

## How to split

Splitting is a move-and-rewire operation, not a copy. The failure modes are all variants of "copied instead of moved" (now two owners) and "moved but did not rewire" (dead references). Work through it in order.

1. **Name the seam and the owner.** State in one sentence what the new project is for, and which shared facts it will own after the split. Everything else stays put. If facts do not cleanly land on one side, stop and re-cut the seam.

2. **Inventory what moves.** List every file, folder, skill, task, memory entry, and shared-policy rule that belongs to the new project. Separately list the shared facts that will now cross the boundary; these become entries in the ownership registry (below). Do this before touching anything.

3. **Scaffold the new project.** Create the new folder with its own shared policy (purpose + local rules), a `README`, and a layout consistent with your other projects (see the `PROJECT_TEMPLATE`). If the project is under git and history matters, preserve it (for example with `git subtree split` or `git filter-repo`) rather than starting fresh; if history does not matter, a clean copy of just the moved files is fine.

4. **Move, do not copy.** Move the owned content into the new project. In the old project, replace what you moved with a **pointer** to the new owner, never a duplicate. A duplicated fact is a second owner waiting to drift.

5. **Rewire every reference.** Update all cross-project mentions to point at the new owner. Fix skills, tasks, and paths that referenced the moved files. Check both projects for dead references: the old project pointing at files that left, and the new project pointing back at things that stayed.

6. **Re-scope memory and tasks.** Split memory files along the seam so each project's memory describes only its own facts. A scheduled task that spanned the old project may need to be split or re-pointed; if a task now depends on data owned by the other project, give it an explicit link and a freshness check rather than a silent assumption.

7. **Verify both sides.** Audit each project: no dead references, the shared policy matches the folder contents, each shared fact has exactly one owner. Mount both projects together and confirm the cross-project references actually resolve and the workflows still run end to end.

8. **Decommission the old copy.** Archive what was moved (prefer archiving over deleting) and record the split. Do not leave a stale duplicate behind "just in case"; that is the drift you just paid to remove.

Merging projects is the inverse: pick the surviving owner, move content in, collapse the two ownership entries into one, rewire references, and archive the absorbed project.

## When independent projects overlap

Not every multi-project setup comes from a deliberate split. More often you have a project about topic X, later start one about topic Y, and Y turns out to need knowledge that lives in X. The projects converged instead of being carved apart, whether by accident or by design. The same single-owner discipline applies, but now you are retrofitting it onto projects that were never built to link.

Resolve the overlap one of three ways, in order of preference:

1. **Reference the existing owner.** If the shared knowledge is genuinely *about* X and X maintains it well, X stays the owner and Y links to it. Mount X when Y needs it, and add the fact to the ownership registry with X as owner and Y as a referencer. This is the default and the cheapest.
2. **Extract a shared owner.** If the knowledge is common to several projects and not really "about" any one topic (it only lives in X because X came first), move it into a dedicated reference project that both X and Y consume. Guide 15 (LLM Wiki) is that pattern. Reach for this once a second or third project needs the same facts, or when X and Y would otherwise both claim them.
3. **Never duplicate.** Copying X's knowledge into Y feels fast and is exactly what bites you later: two copies, two owners, silent drift. If you catch yourself pasting, stop and take option 1 or 2.

Retrofitting the link:

- **Pick the owner deliberately.** The owner is the project where the fact is most at home: most detailed, most actively maintained, most naturally updated. If neither X nor Y is a good home, that is the signal to extract (option 2).
- **Keep the dependency one-way.** Y depends on X, not each on the other. If X starts depending on Y's copy of the same knowledge, you have a circular dependency; extract the shared part into its own owner and have both reference it.
- **Catch divergence early.** If the knowledge already got copied into both and they have drifted, reconcile to one owner and convert the other to a pointer (see "Keeping linked projects consistent"). Caught early it is a one-line pointer; caught late it is a reconciliation.

## The single-owner principle

Once you have more than one project, the rule that keeps them sane is: **every shared fact has exactly one owning project. Everyone else references it; no one else restates it.** A "shared fact" is anything described in more than one project: a value, a date, a decision, a status, an entity. The owner holds the canonical version, and referencing projects link to it.

This is the same principle Guide 09 applies to multiple tasks sharing state, raised to the project level. When two projects both assert a fact, they will eventually disagree, and you will not know which is right.

## Ownership registry

Ownership includes behaviour as well as facts. When linked projects calculate or change shared state, name who owns the calculations, domain policies, interpretation and persistence. These may have different owners without duplicating the same responsibility. A planning app can own arithmetic and storage while a companion assistant project owns the user's priorities and the interpretation of reports. The companion calls the app's supported interface; it does not recreate the arithmetic or write around its checks.

Track ownership explicitly in one place, a small table in whichever project coordinates the others (or in the owner of the domain). This guide calls that project the coordinator; it is not the claude.ai *Project coordinator*, which is Claude's role inside a single project that runs threads ([Guide 09](./09_MULTI_TASK_ORCHESTRATION.md#newer-orchestration-surfaces-research-preview)). One row per shared fact:

| Fact / topic | Owner | Canonical location | Referencing projects | Last verified | Status |
|---|---|---|---|---|---|
| Current salary band targets | job-search project | `Profile/targets.md` | budget project (read-only copy, dated) | 2026-08-01 | Active |

- **Owner** is the single project whose value is authoritative.
- **Canonical location** is the exact file inside the owner that holds it.
- **Referencing projects** are the ones that mention it and must link rather than restate.
- **Last verified** is when the references were last confirmed to match the owner.

The registry is what makes drift detectable: to check consistency, you verify each referencing project still points at the owner and has not grown its own copy.

## Linked Files Versus Uploaded Copies

The ownership registry names the authoritative project and file, not merely the assistant that last answered. A local Codex or Claude session may follow a filesystem link only if the target is actually accessible. A ChatGPT project source is a snapshot or connected service: a local relative path in it does not grant access to the target project.

For source-only projects, record the owning source's revision and refresh rule alongside the link. If another project needs to change the fact, return a proposal to the owner and wait for the accepted revision before refreshing consumers. Do not fork a shared contact list or policy into two independently edited uploads.

Splitting a project requires separate native setup on each supported surface: instructions/bootstrap, source grants and scheduler ownership. Update those records with the file links. A move is incomplete while a schedule or uploaded policy still points at the old home; [Guide 33](./33_RETIRING_AND_LEAVING.md) gives the retirement inventory.

**Policy placement:** Put the shared rules below in `AGENTS.md` for Codex or a dual-platform repository, with a thin `CLAUDE.md` adapter for Claude. App projects bootstrap the same policy through their instructions and accessible sources (Guides 01 and 25). A Claude-only setup may keep its policy in `CLAUDE.md`.

### When a pointer becomes an executable contract

A file link is enough for reference material. When several interfaces compute from or mutate the same state, sharing source files alone is not enough: consumers can combine the same helpers differently. Prefer one supported query/command boundary, with validation and applicable policy checks on every write path. Keep consumer-specific interpretation outside the shared calculation. Policy selection is explicit; an assistant must not drop a required policy to make a command succeed.

Record the contract beside the owner's consumed surface: supported operations and input/output shapes, version compatibility, data identity, time basis, failure behaviour, and who may write. Check the actual response's identity and protocol before using it. A failed live read must not silently become a successful read of an old mirror; offline use is an explicit mode with its source and date stated. Access to a command grants no authority to execute it (Guide 32).

Use a small synthetic fixture to exercise the consumer through that boundary. A write-capable contract needs cases for a refused operation and a dry run that leaves state unchanged, as well as a successful operation. A multi-step operation that promises atomicity needs a failing-step case proving that nothing commits. Mark unavailable integration checks untested. This machinery pays for consequential shared state; do not build a command service for a folder of reference notes.

### Pin the whole execution path

A consumer can pin a copied library and still call an executable from a changing sibling checkout. That protects neither reproducibility nor compatibility by itself. Trace every path that contributes to the answer, including subprocesses, templates and policy data. Record the data revision, calculation clock, policy revision and each executable/library revision used. A commit id does not describe uncommitted source edits: require a clean checkout for a pinned baseline, or preserve the actual dirty inputs with hashes.

Separate a **pinned baseline** from a **current-upstream integration run**. The first reproduces an accepted result; the second detects breakage from changes in the owner. Both are useful, but a passing integration run does not prove the baseline is reproducible. Compare old and new on the same frozen inputs and time basis; classify differences using Guide 29's reconciliation procedure.

When maintaining a vendored fallback, enumerate the source tree when building and checking its manifest. Rehashing only the old manifest's entries cannot detect a newly added module. Record which copy was actually loaded, and make a missing owner distinguishable from a completed compatibility check.

### Adopted judgments as policy data

When a recurring judgment changes a computation or candidate selection, store the adopted ruling in a small structured file owned by the policy project, rather than burying it in code or repeating it across tasks. Include a stable identifier, the rule's scope, who adopted it, when, why, and what would trigger review. An unadopted proposal stays outside the active policy set. Domain rulings do not grant action authority; standing approvals still follow Guide 32.

Readers distinguish a missing optional ruling from an invalid one. State the documented default when an optional file is absent; refuse the dependent operation when a required ruling is absent or an existing ruling cannot be parsed or validated. Check referenced entity ids too. Do not silently discard policy to keep a report running. An ordinary simulation may deliberately use current adopted rulings, but must say so; a reproducible test freezes the rulings alongside its other fixtures.

---

## Cross-project linking conventions

- **Link to the owner, quote sparingly.** A referencing project should point at the canonical location, not paste the value. If it must show the value inline for readability, mark it as a mirror of the owner and note where the truth lives.
- **Keep pointers durable.** When the owner moves or renames the canonical file, update every referencing pointer in the same change. A pointer to a moved file is a dead reference.
- **Reference across a mount, not a guess.** A project can only read another that is mounted in the same session. If the owner is not mounted, say so and stop; do not act on a remembered value.

## Requesting the mount, on demand

A project can only reference another when both are mounted in the same session (see
"Reference across a mount, not a guess" above); getting mounted is a separate,
platform-specific step, and it should happen only when a task actually needs the
reference, not as a blanket step every session opens with.

**Claude Cowork (device bridge).** A session can request access to an additional
folder mid-task, and the person approves it as a one-click permission prompt; this
does not require restarting the task. **Verified 2026-09-21:** three sibling folders
were requested and granted mid-session, in two separate fresh sessions, with no task
restart. The limit that a task's folders are set when it starts applies to the *first* folder
only ([Guide 17](./17_TROUBLESHOOTING.md#problem-cowork-cant-reach-my-local-folder-mid-task)
lists this as a cause).
The mid-session request is verified live only: it is not described in Anthropic's
public docs as of 2026-09-21, so re-check it after a desktop app update.

Because each request is a permission prompt for the person, do not request every
sibling a project might ever need at session start. Name the trigger in the shared
policy instead: which fact, from which sibling, causes a request — so the assistant
asks only when the task in front of it actually needs that sibling, and asks for that
one folder, not the whole set. A "Sibling project access" section in the shared policy
is the worked form: it lists each sibling, the kind of fact that would require it,
and its path, and explicitly tells the assistant not to request any of them by
default.

**ChatGPT.** A ChatGPT *local project* attaches folders through its own "Add folder"
UI action (a primary folder plus secondary folders; see
[Guide 35 §5](./35_DUAL_PLATFORM_PROJECTS.md)); as of this writing there is no
confirmed equivalent to Cowork's mid-session, assistant-triggered request. **Untested
/ unverified:** whether a ChatGPT session can prompt the person to add a folder
mid-task, or whether every sibling must be attached up front through the UI. Until
this is checked directly, treat a ChatGPT side of a dual-platform project as needing
every sibling folder attached at project setup, and record the actual behavior here
once verified, with the date.

Attaching a sibling is not the same as loading its rules. Only the primary folder is
the discovery root: new chats start there, and Codex uses it for automatic discovery
of `AGENTS.md`, skills and `config.toml`. A sibling attached as a secondary folder is
available for file search, reading and editing, but its `AGENTS.md`, skills and
`config.toml` are not discovered. This is documented for Codex; whether a ChatGPT Work
chat in the same local project gets the same discovery is **untested**. So a
dual-platform project should put the rules a sibling's files need into the primary
folder's `AGENTS.md`, or tell the assistant there to read the sibling's `AGENTS.md`
explicitly when the trigger fires. Source: [local projects](https://learn.chatgpt.com/codex/projects)
(checked 2026-09-21).

## Keeping linked projects consistent

- **Detect drift** by scanning for the same fact stated in more than one project and comparing values, and by checking that each referencing pointer still resolves.
- **Reconcile to the owner.** When a referencing copy disagrees, the owner wins unless the owner is the one that is stale; either way, one value survives and the rest become pointers.
- **Respect each project's own rules.** A project's local the shared policy is authoritative for that project. Never silently edit another project's data to enforce consistency; surface the conflict and let the owner decide.
- **Freshness over cleverness.** Prefer an explicit "last verified" date and a periodic recheck to any scheme that assumes references stay correct on their own.

## Changing a linked project without breaking the other

When projects are linked, a change in one can break the other, and the direction decides the risk. Say X consumes from Y: Y owns the knowledge, X references it.

- **Modifying the consumer (X) is safe for the owner (Y) as long as X only reads Y.** A referencing project that never writes into its owner cannot break it. Keep consumption read-only and one-way, and X is free to change without touching Y. The only ways a change to X breaks Y are if X writes into Y's files, or the dependency is secretly circular (Y also reads X). Both are signals to fix the coupling, not to tiptoe around it.
- **Modifying the owner (Y) is the change that breaks consumers.** Y's canonical files and facts are a contract X relies on. Renaming or moving a canonical file, changing a fact's format or meaning, or deleting something referenced will break X.

Treat the consumed set as that contract:

1. **Know the surface.** Write down what each consumer relies on: which files, which facts. The ownership registry already carries this, since the "referencing projects" column tells an owner who depends on it. Anything not in that surface is internal and free to change.
2. **Check impact before changing the surface.** Before you rename, move, reformat, or delete anything in the surface, look up who references it and mount those projects. An empty registry entry is not proof of no dependents; if unsure, grep the linked projects for the path or the fact.
3. **Prefer non-breaking changes.** Add rather than rename. Keep the old canonical location working, or provide the new form alongside the old and migrate consumers before removing it.
4. **When you must break it, fix the dependents in the same change.** Update every referencing pointer as part of the edit, not afterward. A surface change and its rewires are one unit of work.
5. **Verify like a test.** Mount both projects, confirm references resolve, and run the dependent's workflow end to end. This is the cross-project equivalent of running the tests after a change.

### The owner needs its own copy of the warning

Steps 1 and 2 above assume you can look up who depends on you. Often you cannot. The ownership registry lives with the project that coordinates the others, which is usually a consumer — so a session working inside the owner alone, with no consumer mounted, has no way to know a consumer exists at all. Owners are frequently worked on exactly that way: they are the stable project you open by itself to edit a definition.

So put a short declaration inside the owner, next to the thing it protects: which files, identifiers, and numbering are a public surface, and the rule that changing one means checking the registry and rewiring dependents in the same change. The registry stays with the coordinator; the *warning* has to live where the edit happens. Without it the impact check depends on whoever is editing happening to remember, which is not a control.

Two rules make that declaration cheap to honour:

- **Add, don't renumber.** Identifiers that consumers cite — dimension numbers, section numbers, task filenames — are addresses. Append new ones; retire rather than reuse; never shift the existing ones to make room.
- **Consumers reference, never restate derived values.** A count, a total, a "there are N of these" is a fact derived from the owner's content, and a consumer that writes the number down has forked it. The number then goes stale in a way no link check catches, because nothing is broken — it is merely wrong. Point at the source instead: *"the set defined in `<canonical location>`"*.

The second rule is the one that gets skipped, because restating a count feels like description rather than duplication. It is duplication, and it is the kind that survives every consistency check you have.

## Anti-patterns

- **Duplicating instead of pointing.** The single most common cause of cross-project drift.
- **Restating a derived value.** Copying a count, total, or version from the owner into a consumer. It cannot be caught by a link check, because nothing breaks — the number just quietly stops being true.
- **Splitting mid-workflow.** Cutting a seam through a process that is edited as one unit, so a task now breaks across two projects.
- **Orphaned references.** Moving a file without rewiring the projects that pointed at it.
- **Implicit coupling.** One project quietly depending on another's file with no link and no freshness check.
- **Two owners.** No registry, so two projects both believe they are authoritative.

## Short version

1. Stay in one project until two purposes, two lifecycles, or colliding data force a split.
2. Cut the seam along a data owner: after the split, every shared fact has one clear owner.
3. Split by moving, not copying; leave a pointer behind, never a duplicate.
4. Rewire every reference and check both sides for dead links.
5. When a new project needs knowledge from an existing one, reference the owner or extract a shared project; never copy.
6. Track shared facts in an ownership registry: owner, canonical location, referencers, last verified.
7. Referencing projects link to the owner and never restate its facts.
8. Reconcile drift to the owner; never silently edit another project's data.
9. Before changing what a project owns, check who references it, prefer non-breaking changes, and rewire dependents in the same change. A read-only consumer can never break its owner.
10. Keep a surface declaration inside the owner, because the registry lives with the coordinator and is invisible from a session that has only the owner open. Add rather than renumber, and never let a consumer restate a derived value like a count.
