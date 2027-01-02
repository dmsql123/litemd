# LiteMD

[简体中文 (Chinese README)](https://github.com/dmsql123/litemd/blob/main/README.zh-CN.md)

A Markdown live-preview editor compatible with Obsidian & Typora syntax. Lightweight, with visual editing for a clean writing flow, plus document tasks aggregated into a calendar view.

Works with VS Code, Cursor, Windsurf, Antigravity, VSCodium, and other compatible editors.

> **100% free — now and forever.** No account, no subscription, no paywalls, and no telemetry. Everything runs locally.

- **Feedback / Feature Requests**: Open an [Issue](https://github.com/dmsql123/litemd/issues) on GitHub
- **Releases**: [GitHub Releases](https://github.com/dmsql123/litemd/releases)

![LiteMD Overview](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/overview.png)

---

## Features

### Obsidian & Typora Syntax Support
Open existing Obsidian or Typora notes directly without changing how you write:
- **Obsidian**: Wikilinks, note embeds, collapsible Callouts, footnote previews, `#tags`, image sizing, PDF cards, and multi-state task checkboxes.
- **Typora & GFM**: Frontmatter, `[TOC]`, collapsible blocks, text alignment and colors, sup/sub, keycaps, definition lists, code block titles, and line highlights.
- **Diagrams & math**: Built-in **Mermaid** diagrams (loaded on demand) and offline **KaTeX** formulas (including chemistry), works without internet.

![Rich Syntax and Diagrams](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/syntax-table.png)

### Visual Tables & Editing Toolbar
- **Direct table editing**: Click any cell to edit in place with `Tab` / `Shift+Tab` / `Enter` navigation, auto-append rows, and a floating bar (`+ Row`, `+ Col`, `- Row`, `- Col`, `Delete`, align, `Source`).
- **Editing toolbar**: Headings, quotes, Callouts, code blocks, Excel/TSV-to-Markdown paste, format painter, batch-switch code block languages, underline/highlight/colors/alignment/sup/sub, and text batch utilities. Extra buttons tuck into a More menu on narrow panes.

![Visual Table Editor](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/visual-table.png)

### Tasks View & Calendar
- Gather every bullet and numbered task in the document into a single focused view (source and outline hide automatically).
- Multi-select status toggles (`To Do`, `In Progress`, `Done`), section/tag grouping, per-group progress bars, and a compact search dropdown.
- Floating mini calendar on the right with `⏳` scheduled dates, `📅` due dates, overdue labels, and text priorities (`Highest / High / Medium / Low`). Quick Add matches the bullet or numbered style above, and each task supports subtasks, inline editing, jump to source, undoable delete, group completion, and copying the filtered list.

![Tasks View and Mini Calendar](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/tasks-calendar.png)

### Code Blocks & Optional DMSQL Integration
- Searchable language switcher, line highlights, high-contrast dark code cards, and **Open as File** (e.g. opens SQL snippets as unsaved `.sql` tabs).
- **Standalone by default, optional DMSQL support**: Nothing database-related appears if DMSQL is not installed. When DMSQL is installed and a note contains SQL blocks, connection binding, `▶ Run`, `Run in New Tab`, and a DMSQL sidebar shortcut appear automatically.

![SQL Block with DMSQL Integration](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/dmsql-integration.png)

### Custom Themes & Theme Studio
- **12 built-in presets + custom themes**: Switch between built-in light and dark themes, or create multiple custom themes stored locally under `.litemd/themes/` (`themes.json` + commented `.css` files).
- **Theme Studio**: Visual editor with core 6-color controls (auto-deriving translucent variants), optional separate dark code block card, resizable split view, live full-element preview, and a **Custom CSS** box that updates both the `@litemd-vars` block and bottom extension rules on save (`Ctrl/Cmd+S`).
- **CSS Selector & Variable Reference**:
  - [Custom Theme CSS Reference (English)](https://github.com/dmsql123/litemd/blob/main/docs/CUSTOM_THEME_CSS_REFERENCE.md)
  - [自定义主题样式速查表 (中文)](https://github.com/dmsql123/litemd/blob/main/docs/CUSTOM_THEME_CSS_REFERENCE.zh-CN.md)

![LiteMD Custom Theme Studio](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/custom-theme.png)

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
