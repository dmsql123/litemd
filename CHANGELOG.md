# Changelog

All notable changes to **LiteMD** are documented in this file.

## [1.1.0] - 2027-01-02

### Added
- **Custom CSS Themes & Theme Studio**: Added workspace custom theme support under `.litemd/themes/` (`themes.json` and commented `.css` files) with a visual **Theme Studio** panel featuring 6-color auto-derivation, optional dark code block card mode, resizable split view, full-element live preview, `Ctrl/Cmd+S` save shortcut, unsaved-change confirmation, and a **Custom CSS** box (empty by default).
- **Custom Theme CSS Reference**: Added bilingual CSS selector, state attribute, and variable reference docs for theme authors.

### Improvements
- **Large document performance**: Added a `docStructureField` cache and separated `docChanged` from `selectionSet` refreshes to eliminate redundant full-document scans when moving the cursor in long notes.
- **Theme manager caching**: Cached custom theme metadata and injected CSS in memory, synced `.litemd/themes/` with workspace folder changes, and scoped theme variables to `:root, body, #litemd-root` so floating menus and popovers inherit custom theme colors.
- **Packaging hygiene**: Excluded workspace `.litemd/**` files from VSIX packages and ensured non-insider builds remove any leftover `sql-wasm.wasm`.

### Bug Fixes
- **Visual tables**: Unified `escapeTableCell()` to preserve escaped pipes (`\|`) and backtick-wrapped pipes when editing other cells or mutating rows/columns; flushed dirty cell edits and recomputed table bounds before mini-toolbar actions; allowed `Ctrl/Cmd+S/F/H` shortcuts while editing cells; fixed `TableWidget.eq()` to check `isReadMode` and `startLineNumber`.
- **Rendering & input safety**: Skipped non-Mermaid fenced code blocks when scanning block math (`$$`); escaped code block language labels via `textContent`; added `isComposing` guards to all `Enter` handlers and suppressed passive blur saves during task list re-renders; unified task regexes across all 8 task states; added safe link protocol filtering and balanced-paren Markdown link scanning; added `FootnoteRefWidget.destroy()` cleanup and 64-entry caps for embedded note and Mermaid SVG caches.
- **Bidirectional sync & host safety**: Aligned `computeMinimalDiff()` to UTF-16 surrogate boundaries; stopped swallowing external edits during `applyEdit` windows; queued external updates during IME composition; closed legacy temporary SQL tabs safely by tab reference; handled `untitled:` image pastes, malformed `%` encodings, and glob special characters safely; added config key allowlisting and `isReady()` reveal queueing.
- **Custom themes**: Prevented light custom themes from inheriting the built-in Light theme's dark code block card overrides; fixed string-aware brace matching in `scopeCssForPreview()`; auto-cleaned legacy default comment blocks in the **Custom CSS** editor.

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
