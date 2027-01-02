# Changelog

All notable changes to **LiteMD** are documented in this file.

## [1.0.1] - 2027-01-02

### Improvements
- **Toolbar simplification**: Moved footnote insertion into the **More Formats & Insert** menu (placed before **Text Tools**), merged Width / Read Mode / Source Editor buttons into a single eye-icon view menu, and updated the automatic theme icon to a palette glyph.
- **Copy refinement**: Renamed the automatic theme option from **Follow VS Code** to **Follow Theme**, and tightened wording across prompts, docs, and README files.

### Bug Fixes
- **Task checkbox rendering**: Fixed checkboxes reverting to raw `- [x]` source when the cursor sits right after the marker in Live Preview; source now expands only when the cursor enters `[ ]` or selects it.
- **Embedded note cards**: Added Markdown and Callout rendering inside embedded note cards with unified icons and a link badge, and prevented long headings from wrapping the **Open Note** action button.
- **Line reveal navigation**: Added `revealLine` support so jumping to a specific line number smoothly scrolls inside the LiteMD custom editor (including lines inside visual tables).

## [1.0.0] - 2027-01-01

### Added
- **First official stable release** of LiteMD — completely free.
- **Obsidian & Typora syntax compatibility**: Live preview for wikilinks, note embeds, collapsible Callouts, Frontmatter, `[TOC]`, `<details>`, footnotes, `#tags`, image sizing, PDF cards, alignment, colors, sup/sub, keycaps, multi-state checkboxes, Mermaid diagrams, and offline KaTeX math/chemistry.
- **In-place visual table editor**: Click any cell to edit directly with `Tab` / `Shift+Tab` / `Enter` navigation, auto-appended rows, alignment controls, source toggle, and undoable table deletion.
- **Tasks View & mini calendar**: Aggregate all document tasks with multi-select status filters, section/tag grouping, per-group progress bars, floating calendar (`⏳` scheduled / `📅` due / overdue), text priorities, subtask composer, and Markdown list export.
- **Editing toolbar & text utilities**: Searchable code language switcher, batch code-block language replacement, Excel/TSV-to-Markdown conversion, format painter, **Open as File** for code blocks, and batch text tools (including cursor-aware Table/List conversion).
- **12 light & dark themes**: Azure Light, Slate Blue Dark, Flexoki, Catppuccin, Nord, Rosé Pine, and Follow Editor mode.
- **Bilingual UI & Editing Guide**: Automatic English / Simplified Chinese switching via quick settings, plus a built-in **Editing Guide** opened as an unsaved Markdown document for quick reference or sharing with AI assistants.
- **Optional DMSQL integration**: Appears automatically when DMSQL is installed and SQL code blocks are present in the note.
