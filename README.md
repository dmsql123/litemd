# LiteMD

[简体中文 (Chinese README)](https://github.com/dmsql123/litemd/blob/main/README.zh-CN.md)

A Markdown live-preview editor compatible with Obsidian & Typora syntax. Lightweight, with visual editing for a clean writing flow, plus document tasks aggregated into a calendar view.

Works with VS Code, Cursor, Windsurf, Antigravity, VSCodium, and other compatible editors.

- **Feedback / Feature Requests**: Open an [Issue](https://github.com/dmsql123/litemd/issues) on GitHub
- **Releases**: [GitHub Releases](https://github.com/dmsql123/litemd/releases)

> 📷 **[Screenshot 1 — Overview]**: Upload `docs/overview.png` to replace this placeholder (`https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/overview.png`).

---

## Features

### Obsidian & Typora Syntax Support
Open existing Obsidian or Typora notes directly without changing how you write:
- **Obsidian**: Wikilinks, note embeds, collapsible Callouts, footnote previews, `#tags`, image sizing, PDF cards, and multi-state task checkboxes.
- **Typora & GFM**: Frontmatter, `[TOC]`, collapsible blocks, text alignment and colors, sup/sub, keycaps, definition lists, code block titles, and line highlights.
- **Diagrams & math**: Built-in **Mermaid** diagrams (loaded on demand) and offline **KaTeX** formulas (including chemistry), works without internet.

> 📷 **[Screenshot 2 — Rich Syntax & Visual Table]**: Upload `docs/syntax-table.png` to replace this placeholder (`https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/syntax-table.png`).

### Visual Tables & Editing Toolbar
- **Direct table editing**: Click any cell to edit in place with `Tab` / `Shift+Tab` / `Enter` navigation, auto-append rows, and a floating bar (`+ Row`, `+ Col`, `- Row`, `- Col`, `Delete`, align, `Source`).
- **Editing toolbar**: Headings, quotes, Callouts, code blocks, Excel/TSV-to-Markdown paste, format painter, batch-switch code block languages, underline/highlight/colors/alignment/sup/sub, and text batch utilities. Extra buttons tuck into a More menu on narrow panes.

### Tasks View & Calendar
- Gather every bullet and numbered task in the document into a single focused view (source and outline hide automatically).
- Multi-select status toggles (`To Do`, `In Progress`, `Done`), section/tag grouping, per-group progress bars, and a compact search dropdown.
- Floating mini calendar on the right with `⏳` scheduled dates, `📅` due dates, overdue labels, and text priorities (`Highest / High / Medium / Low`). Quick Add matches the bullet or numbered style above, and each task supports subtasks, inline editing, jump to source, undoable delete, group completion, and copying the filtered list.

> 📷 **[Screenshot 3 — Tasks View & Mini Calendar]**: Upload `docs/tasks-calendar.png` to replace this placeholder (`https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/tasks-calendar.png`).

### Code Blocks & Optional DMSQL Integration
- Searchable language switcher, line highlights, high-contrast dark code cards, and one-click **Open as File** (e.g. opens SQL snippets as unsaved `.sql` tabs).
- **Standalone by default, optional DMSQL support**: Nothing database-related appears if DMSQL is not installed. When DMSQL is installed and a note contains SQL blocks, connection binding, `▶ Run`, `Run in New Tab`, and a DMSQL sidebar shortcut appear automatically.

> 📷 **[Screenshot 4 — SQL + DMSQL Split (Optional)]**: Upload `docs/dmsql-integration.png` to replace this placeholder (`https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/dmsql-integration.png`).

---

## How to Set as Default Editor

LiteMD does not take over your existing Markdown editor on install. Click **Open with LiteMD** in the top-right editor bar anytime, or add this to `settings.json` to open `.md` files with LiteMD by default:

```json
{
  "workbench.editorAssociations": {
    "*.md": "litemd.editor"
  }
}
```
