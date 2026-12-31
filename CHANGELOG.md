# Changelog

All notable changes to **LiteMD** are documented in this file.

## [0.12.5] - 2026-12-31

### Added
- Live-preview Markdown editor compatible with Obsidian, Typora, and GFM syntax (wikilinks, note embeds, collapsible Callouts, Frontmatter, `[TOC]`, `<details>`, footnotes, `#tags`, image sizing, PDF cards, alignment, colors, sup/sub, keycaps, multi-state checkboxes, Mermaid diagrams, and offline KaTeX math/chemistry).
- In-place visual table editor with keyboard navigation (`Tab` / `Shift+Tab` / `Enter`), auto-appended rows, alignment controls, source toggle, and undoable table deletion.
- Full-document Tasks View with multi-select status filters, section/tag grouping, per-group progress bars, floating mini calendar (`⏳` scheduled / `📅` due / overdue), text priorities, subtask composer, and Markdown list export.
- 12 light and dark color themes (Azure Light, Slate Blue Dark, Flexoki, Catppuccin, Nord, Rosé Pine) plus Follow Editor mode.
- Rich editing toolbar with searchable code language switcher, batch code-block language replacement, Excel/TSV-to-Markdown conversion, format painter, text batch utilities, and **Open as File** for code blocks.
- Optional DMSQL integration when DMSQL is installed and SQL code blocks are present in the note.
- Bilingual UI (English / Simplified Chinese) with automatic detection and live switching via the quick settings Language submenu.
- Built-in **Editing Guide** (`AI` syntax reference) opened as an unsaved Markdown document for quick reference or sharing with AI assistants.

### Improvements
- Kept live-preview decorations frozen during mouse drag-selection to prevent layout jumps and accidental deselection.
- Used native CodeMirror line-block coordinates for outline ScrollSpy and instant heading jumps.
- Upgraded visual table cell rendering to support multi-backtick GFM inline code spans.

### Bug Fixes
- Prevented HTML, highlight, and color rules from matching inside inline code spans.
- Fixed multi-property safe inline `<span>` styles (including `background`, `padding`, and `border-radius`).
- Fixed numeric subscripts such as `H~2~O` and backslash escapes for `\#`.
- Fixed alignment dropdown label wrapping caused by unescaped HTML tags in menu items and unified Callout menu icons with rendered Callouts.
- Fixed CJK IME composition interruption during typing.
