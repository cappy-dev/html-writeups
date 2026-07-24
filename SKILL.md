---
name: html-writeups
description: Generate self-contained HTML files instead of Markdown for agent-produced specs, plans, reports, PR reviews, and explorations. Use when you want rich, readable, shareable output from Claude Code that goes beyond what Markdown can express.
---

# HTML Writeups

Generate self-contained, styled HTML files instead of Markdown for specs, plans,
reports, PR reviews, design explorations, and any document where visual clarity
matters more than git-diffability.

## When to Use

- Writing specs, implementation plans, or technical reports
- Creating PR review writeups or code explainers
- Brainstorming multiple design directions side by side
- Generating reports from codebase data, git history, or MCP sources
- Any document over ~100 lines of Markdown that nobody will actually read
- Creating shareable artifacts (upload to S3, share links, paste in Slack)

## When NOT to Use

- Simple config files, CLAUDE.md, or anything that must be git-diffable
- Quick notes or todos under 50 lines
- When the consumer explicitly wants Markdown
- API documentation that needs to render in a Markdown viewer
- Anything that will be committed to the repo and reviewed via PR diff

## Core Principles

1. **Self-contained:** Every HTML file must be a single `.html` file with inline
   CSS and JS. No external dependencies, no CDN links, no build steps. Anyone
   can open it in a browser and it just works.

2. **Readable by default:** Dark theme, good contrast, mobile-responsive, max
   width ~800px for readability. Use system fonts (-apple-system, Segoe UI,
   Roboto, sans-serif). No light-on-white text.

3. **Not AI slop:** Avoid the generic "AI-generated" look. No gradient-heavy
   hero sections with vague copy. No purple-to-pink gradients. No emoji spam in
   headings. Use color purposefully: one accent color, semantic colors for
   status (green=ok, red=danger, amber=warning). Vary layouts between
   writeups. Prefer clean, utilitarian design over decorative.

4. **Information density over decoration:** Each element should convey
   information. Cards group related points. Color-coded badges label
   categories. Code blocks use dark backgrounds. No empty filler sections.

5. **Exportable:** When the writeup includes interactive elements (sliders,
   knobs, form inputs), always include an "Export" button that copies the
   current state as JSON or a prompt string back to the clipboard.

6. **Token efficiency:** HTML costs more tokens than Markdown. Keep it
   proportional: a 3-paragraph summary doesn't need a full HTML page. Reserve
   HTML for documents that benefit from structure, color, and layout.

## Step-by-Step

### 1. Determine if HTML is the right format

Ask: will this document benefit from structure, color, layout, or
interactivity? If yes, use HTML. If it's a simple list or short note, use
Markdown.

### 2. Choose a layout pattern

Pick from the patterns below or invent one. Match the layout to the content,
not the other way around.

### 3. Write the HTML file

Create a single `.html` file. Use the base template (see templates/base.html)
as a starting point. Strip any sections you don't need. Keep it under 15KB of
HTML for most use cases.

### 4. Verify in a browser

Open the file in a browser. Check:
- Dark theme renders correctly
- Mobile responsive (resize to ~400px width)
- All sections are readable
- No broken layouts or missing styles
- Code blocks don't overflow horizontally

### 5. Share (optional)

If sharing is needed, upload to a hosting service (S3, GitHub Pages, etc.) and
share the link. The file is self-contained so any static host works.

## Layout Patterns

### Spec / Implementation Plan
- Header with title and metadata (date, author, status badge)
- TL;DR box at top
- Sections with anchored headings
- Mockup images or SVG diagrams inline
- Data flow diagrams using SVG
- Code snippets with syntax highlighting (use `<pre><code>`)
- Key decisions called out in colored boxes

### Design Exploration (multiple options)
- Grid of 2-6 cards, each a different approach
- Each card: title, description, pros/cons list, trade-off label
- Color-coded recommendation badge on the preferred option
- Works both as side-by-side comparison and stacked on mobile

### PR Review / Code Explainer
- Summary box at top (what changed, why)
- File-by-file breakdown with colored severity badges
- Inline diff snippets with red/green highlighting
- Architecture diagram showing affected modules
- "Gotchas" section at bottom

### Report / Research
- Executive summary at top
- Data visualizations using inline SVG or CSS bars
- Key findings as numbered cards
- Recommendation section with action items
- Source citations as footnotes

### Interactive Playground
- Form inputs, sliders, or toggles for parameters
- Live preview that updates on change
- "Copy as JSON" or "Copy as Prompt" export button
- Reset to defaults button
- Keep it to a single use case; don't build a general-purpose tool

## Styling Rules

- **Background:** `#0d1117` or `#1a1a2e` (dark, not pure black)
- **Surface:** Slightly lighter than background (`#161b22`, `#16213e`)
- **Text:** `#e6edf3` or `#eee` (high contrast, not pure white)
- **Accent:** One color max. Pick from: `#58a6ff`, `#7ee787`, `#e94560`, `#f5a623`
- **Status colors:** green `#4ecca3`, red `#f85149`, amber `#d29922`
- **Code:** Dark background (`#0d1117`), monospace font, slightly smaller
- **Fonts:** `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`
- **Mono:** `'SF Mono', 'Fira Code', 'Courier New', monospace`
- **Borders:** `rgba(255,255,255,0.08-0.15)` — subtle, not stark
- **Border radius:** 6-12px on cards, 4px on code blocks, 20px on badges
- **Max width:** 760-800px for reading, full width for dashboards
- **Mobile:** Use `@media (max-width: 600px)` with reduced padding

## Anti-Patterns (don't do these)

- Generic gradient hero ("Welcome to Your Report!")
- Emoji in every heading
- 3-column feature cards with vague icons
- Purple-to-pink gradient backgrounds
- "Powered by AI" or similar self-referential copy
- Light theme with low-contrast text
- External CDN dependencies (Bootstrap, Tailwind CDN, etc.)
- 50KB+ HTML files for a 5-paragraph summary
- No mobile responsiveness
- Tables for layout (use flexbox or grid)

## Common Pitfalls

1. **Overdecorating.** If you spend more tokens on CSS than content, the file is
   decoration, not a document. Cut styles that don't aid comprehension.

2. **No mobile support.** Half your readers are on phones. Always include a
   `@media (max-width: 600px)` block with reduced padding and stacked layouts.

3. **External dependencies.** CDN links break offline and add load time. Inline
   everything. If you need syntax highlighting, use simple `<span>` classes
   with manual coloring, not a Highlight.js CDN.

4. **No export on interactive docs.** If you build sliders or forms, the user
   needs to get the values out. Always add a copy/export button. Without it,
   the interaction is a dead end.

5. **Using Markdown inside HTML.** Don't paste raw Markdown into `<div>` tags
   and expect it to render. Either convert to proper HTML elements or use a
   tiny inline markdown parser. Converting to HTML elements is almost always
   better for token efficiency and visual control.

6. **Forgetting to verify.** Don't just write the HTML and ship it. Open it in a
   browser, resize to mobile, and confirm it looks right. If you can't open a
   browser, at least validate the HTML structure is well-formed.

## Verification Checklist

- [ ] Single self-contained `.html` file, no external dependencies
- [ ] Dark theme with good contrast (text is readable on background)
- [ ] Mobile responsive (works at 400px width)
- [ ] System fonts, no web font imports
- [ ] At most one accent color plus semantic status colors
- [ ] No AI-slop patterns (gradient heroes, emoji headings, vague copy)
- [ ] All content sections convey information (no decorative filler)
- [ ] Code blocks don't overflow horizontally
- [ ] Interactive elements have export/copy buttons
- [ ] File opens correctly in a browser (verified or HTML is well-formed)
