# Guide 19: Output Formatting — Markdown & HTML

> How to make generated output look good — whether Claude or OpenAI is producing a Markdown summary or a full HTML report. Google surfaces (Antigravity and the Gemini app) follow the same principle; their mechanisms are listed in [Guide 35 §9](./35_DUAL_PLATFORM_PROJECTS.md#9-platform-facts), documented and not yet tested.
> Covers Markdown basics with Claude-specific tips, and a practical HTML layout pattern for polished, self-contained reports.

> **Companion guides:** [Guide 02](./02_PROMPTING_BASICS.md) covers how to prompt the assistant to use a specific output format. [Guide 06](./06_TASK_EFFICIENCY_GUIDE.md) explains when to script fixed-format artifact generation instead of having the assistant compose it fresh each run.

> **Giving this guide to an assistant:**
> "Read 19_OUTPUT_FORMATTING.md and help me format the output of my [task/skill] as [Markdown / a styled HTML report]."

---

## Why Formatting Matters

A task that produces a wall of unformatted text is a task nobody reads. A small amount of structure — clear headings, a summary table, status colours — turns output from something that requires effort to parse into something that communicates at a glance.

This guide covers two formats:
- **Markdown** — best for output read in the assistant's chat UI, GitHub, or a Markdown editor
- **HTML** — best for standalone reports, dashboards, or anything that needs custom styling or status colours

---

## Delivery Is Part of the Format

Markdown and HTML are portable files; chat rendering and artifact delivery are product-specific. In Claude, ChatGPT or Codex, use the preview/file mechanism actually exposed by that surface. A local file link can be useful in a desktop workspace but does not make a file on your laptop available to a cloud chat.

Specify the destination together with the format: "save `Outputs/report.html` in this workspace and preview it" for local work, or "return a downloadable self-contained HTML file" for a source-only chat. Verify that the file exists and opens, and distinguish generated, delivered, and published. A preview is not publication.

Test the real renderer for tables, checkboxes, internal links and embedded assets. Keep a standalone export when the result must be shared outside the conversation. Use native document/slide tools when the deliverable needs editable office formatting; Markdown is not a substitute for tracked changes in a controlled document ([Guide 30](./30_CONTROLLED_DOCUMENTS.md)).

---

## Part 1 — Markdown

### What Markdown Is

Markdown is a lightweight text format that renders as formatted content in most modern tools. You write plain text with simple syntax (e.g. `## Heading`, `**bold**`, `- bullet`) and the tool renders it visually. The assistant uses Markdown natively in its responses.

### Where Markdown Renders (and Where It Doesn't)

Before using Markdown in task output, check whether the output will actually be rendered:

| Context | Renders? |
|---------|---------|
| Claude, ChatGPT and Codex chat UI | Basic Markdown; preview and extensions vary by surface |
| GitHub (README, issues, PRs) | ✓ Yes |
| VS Code (preview mode) | ✓ Yes |
| Obsidian, Notion, Bear | ✓ Yes |
| Plain terminal / `cat` output | ✗ No — you see raw syntax |
| Piped to another script | ✗ No — treat as plain text |
| Plain text email | ✗ No — use plain prose or HTML |

**Rule:** if the output will be read in a rendered environment, use Markdown. If it's piped to a tool or sent as plain text, strip Markdown or avoid it entirely.

<a id="claude-specific-tips"></a>

### Prompting for Consistent Markdown

**Ask for specific elements, not just "use Markdown"**

Vague: *"Format the output as Markdown."*
Better: *"Format the output as Markdown. Start with a one-sentence summary in bold. Use `## Section` headers to separate topics. Present key metrics in a table. Use `> blockquote` for important callouts."*

The more specific you are about which elements to use, the more consistent the output will be across runs.

**Useful elements to request explicitly:**

| Element | Syntax | Good for |
|---------|--------|----------|
| Section header | `## Heading` | Separating topics |
| Bold key term | `**term**` | Drawing attention to a value |
| Table | `\| col \| col \|` | Structured comparisons, metrics |
| Blockquote callout | `> note` | Summaries, warnings, highlights |
| Task list | `- [ ] item` | Action items |
| Code block | ` ``` ` | Commands, file paths, code |
| Horizontal rule | `---` | Separating sections visually |

**Include an example in your prompt**

The single most effective way to get consistent Markdown output is to show the assistant an example of what you want:

```
Format the output like this:

## Summary
[2–3 sentences]

| Metric | Value |
|--------|-------|
| [name] | [value] |

## Actions
- [ ] [action item]
```

This works because the assistant pattern-matches from examples better than it follows abstract instructions.

**When to skip Markdown entirely**

- Output will be processed by a script (use JSON or plain text instead)
- Output goes into a plain text email body
- Output is very short (1–3 lines) — prose is cleaner than formatted structure
- You're generating content for a system that doesn't support Markdown rendering

---

## Part 2 — HTML

### When HTML Beats Markdown

Use HTML when:
- The output needs **status colours** (green/amber/red at a glance)
- The output is a **standalone report** someone opens in a browser
- You want **card-based layout** with multiple sections side by side
- The output is long enough that **a table of contents** would help
- You want the file to look polished without requiring a Markdown renderer

### The Self-Contained File Pattern

The most practical HTML output pattern for assistant-generated reports is a **single `.html` file with all CSS embedded**. No external stylesheets, no frameworks, no dependencies. The file works offline, can be emailed or shared as an attachment, and opens correctly anywhere.

Ask the assistant to produce output in this format:

```
Generate a self-contained HTML file with embedded CSS.
No external stylesheets, no CDN links, no JavaScript frameworks.
All styles should be inside a <style> tag in the <head>.
```

### Design Hints

These patterns produce clean, readable reports without over-engineering. The skeleton later in this guide already includes all of them — read on for the reasoning, or skip ahead to copy them wholesale.

**Typography**
```css
body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: #1a1a1a;
    max-width: 720px;
    margin: 0 auto;
    padding: 2rem;
    background: #f4f4f5;
}
```
`max-width: 720px` keeps lines readable. `-apple-system` gives native fonts on Mac/iOS with a clean Windows fallback. `line-height: 1.6` prevents the wall-of-text feel.

> **Note:** In the skeleton below, `max-width` and `margin: 0 auto` are applied to a `.container` wrapper div rather than directly to `body`. This lets the `background` on `body` fill the full viewport width. Use the skeleton's structure when you want a coloured page background.

**CSS variables for theming**
```css
:root {
    --accent: #2563eb;
    --success: #16a34a;
    --warning: #d97706;
    --danger: #dc2626;
    --card-bg: #ffffff;
    --border: #e5e7eb;
}
```
Define colours once. The badges are the exception: their text uses fixed darker shades, chosen for contrast on the light badge tints, so update the badge rules by hand when you change a status colour.

**Card layout for sections**
```css
.card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 1.5rem;
    margin-bottom: 1.5rem;
}
```
Cards create visual separation between sections without heavy borders or colour backgrounds.

**Status badges**
```css
.badge {
    display: inline-block;
    padding: 2px 10px;
    border-radius: 12px;
    font-size: 0.75rem;
    font-weight: 600;
}
.badge-green  { background: #dcfce7; color: #166534; }
.badge-amber  { background: #fef9c3; color: #854d0e; }
.badge-red    { background: #fee2e2; color: #991b1b; }
```
Use these for at-a-glance status on rows, cards, or metrics.

**Geographic data: single-file maps + a machine-readable side output**
Maps are the one deliberate exception to the self-contained pattern: still a single file, but with Leaflet loaded from a CDN `<script>` tag — so a network connection is required at view time. Bundling a map library inline isn't practical, making this the one case where a CDN dependency is accepted. The data is still inlined as GeoJSON, with a small legend div, and the file opens in any browser with no build step. Emit the GeoJSON as a separate file too — a standard interchange format lets the same data open in external map tools (national map portals, Google Earth) without regenerating anything. The HTML is for reading; the side file is for reuse.

<a id="prompting-claude-for-html-output"></a>

### Prompting the Assistant for HTML Output

A reusable prompt snippet to paste into a task or skill:

```
Generate a self-contained HTML report file with the following:
- All CSS embedded in a <style> tag — no external links
- A clean sans-serif font, max-width 720px, centred
- Section cards with a light border and padding
- A summary card at the top with key metrics in a two-column grid
- Status badges (green/amber/red) for any status fields
- A <title> and <h1> matching the report name
- Semantic HTML (use <section>, <header>, <table> where appropriate)
```

Adjust the bullet points to match your specific report structure.

### Minimal Styled HTML Skeleton

This skeleton is the canonical one. Hand it to the assistant with the prompt above rather than keeping a second copy of it in a skill — a duplicated skeleton is a duplicated maintenance point, and the guide is where it stays current.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Report Title</title>
    <style>
        :root {
            --accent: #2563eb;
            --success: #16a34a;
            --warning: #d97706;
            --danger:  #dc2626;
            --card-bg: #ffffff;
            --border:  #e5e7eb;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            font-size: 16px;
            line-height: 1.6;
            color: #1a1a1a;
            background: #f4f4f5;
            padding: 2rem;
        }
        .container { max-width: 720px; margin: 0 auto; }
        h1 { font-size: 1.5rem; margin-bottom: 0.25rem; }
        .meta { color: #6b7280; font-size: 0.9rem; margin-bottom: 2rem; }
        .card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 1.5rem;
            margin-bottom: 1.25rem;
        }
        .card h2 { font-size: 1rem; color: #374151; margin-bottom: 1rem; }
        .metrics { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
        .metric-value { font-size: 1.5rem; font-weight: 700; }
        .metric-label { font-size: 0.8rem; color: #6b7280; }
        table { width: 100%; border-collapse: collapse; font-size: 0.9rem; }
        th { text-align: left; padding: 0.5rem; background: #f9fafb; border-bottom: 1px solid var(--border); }
        td { padding: 0.5rem; border-bottom: 1px solid #f3f4f6; }
        .badge {
            display: inline-block;
            padding: 2px 10px;
            border-radius: 12px;
            font-size: 0.75rem;
            font-weight: 600;
        }
        .badge-green  { background: #dcfce7; color: #166534; }
        .badge-amber  { background: #fef9c3; color: #854d0e; }
        .badge-red    { background: #fee2e2; color: #991b1b; }
    </style>
</head>
<body>
<div class="container">
    <h1>Report Title</h1>
    <p class="meta">Generated {{DATE}}</p> <!-- Replace with actual generated date -->

    <div class="card">
        <h2>Summary</h2>
        <div class="metrics">
            <div>
                <div class="metric-value">42</div>
                <div class="metric-label">Items processed</div>
            </div>
            <div>
                <div class="metric-value">3</div>
                <div class="metric-label">Actions needed</div>
            </div>
        </div>
    </div>

    <div class="card">
        <h2>Details</h2>
        <table>
            <thead>
                <tr><th>Item</th><th>Status</th><th>Notes</th></tr>
            </thead>
            <tbody>
                <tr>
                    <td>Example item</td>
                    <td><span class="badge badge-green">Done</span></td>
                    <td>No action needed</td>
                </tr>
                <tr>
                    <td>Another item</td>
                    <td><span class="badge badge-amber">Review</span></td>
                    <td>Check before Friday</td>
                </tr>
            </tbody>
        </table>
    </div>
</div>
</body>
</html>
```

Copy this skeleton into a task's `TASK_REFERENCE.md` (a task that runs unattended cannot depend on a Cluide checkout being present), and record the Guide 19 revision you copied from. A skill should point at this section instead of bundling a copy. With the skeleton in the task, the assistant can populate the data fields without redesigning the layout each run.

**Claude-specific alternative for connector-backed dashboards: artifacts.** Where this guide recommends regenerating an HTML report each run, an artifact offers a different model: it persists to your account, carries version history you can compare and restore from, and pulls live data through the connectors you approve for that specific artifact — so a dashboard refreshes from its source instead of going stale. Sharing is per artifact too: only you, anyone with the link, or specific people by email invitation (beta) on Pro, Max and Ultra, plus organisation members, groups (Enterprise) or the whole organisation on Team and Enterprise, and a share link can point at the latest version or a frozen one. The account setting "Code execution and file creation" (shown as "Create and edit files" in the updated Settings layout) must be on for any of it to work. Note that artifacts published before the August 2026 relaunch keep running but cannot be edited in place until they are republished ([using artifacts](https://support.claude.com/en/articles/14729249-use-artifacts-in-claude-cowork), [publishing and sharing](https://support.claude.com/en/articles/9547008-publish-and-share-artifacts)). Since 2026-11-24 an artifact can also be installed as a desktop app on Mac or Windows, with its own icon and window (beta; on Enterprise an owner turns it on first, and third-party deployments do not have it) — a route for a dashboard you open daily ([install artifacts as apps](https://claude.com/changelog/install-claude-artifacts-as-apps), [desktop changelog](https://claude.com/docs/cowork/changelog), checked 2026-12-05). The static-HTML pattern remains the right choice for file-based data, archival snapshots, and anything that must be readable outside Claude.

---

For OpenAI, use the available file, visualization or site tools and verify the delivered result. No equivalent to the entire Claude artifact persistence, connector-grant and sharing lifecycle has been verified here. A standalone HTML file is the shared fallback; it does not inherit either product's account permissions or live refresh.

## Anti-Patterns to Avoid

**Markdown in non-rendering contexts.** Output piped to a script, written to a plain text email, or printed to a terminal that doesn't render Markdown will show raw `**bold**` and `## headers`. Check where output lands before using Markdown.

**Vague format instructions.** "Use nice formatting" produces inconsistent results. Name the specific elements you want: table, badge, card, blockquote. Show an example.

**`<br>` soup HTML.** Using `<br><br>` for spacing instead of CSS `margin` or structural elements (`<section>`, `<p>`) produces fragile, unreadable markup. Use structural HTML and let CSS handle spacing.

**External CSS frameworks for one-off reports.** Pulling in Bootstrap or Tailwind via a CDN adds a network dependency, increases file weight, and requires knowing the framework's class names. For a self-contained report, 50 lines of embedded CSS does everything you need.

**Composing the HTML layout fresh every run.** If the report structure doesn't change between runs — only the data does — store the skeleton in `TASK_REFERENCE.md` and have the assistant fill in values, not redesign the page. See [Guide 06 §Script fixed-format artifact generation](./06_TASK_EFFICIENCY_GUIDE.md).

**Mixing Markdown and raw HTML without a reason.** GitHub's Markdown renderer, for example, renders most block-level HTML but sanitizes disallowed tags and attributes, and rendering inside lists or blockquotes can be inconsistent. The reliable rule stands: stick to one format per output file.
