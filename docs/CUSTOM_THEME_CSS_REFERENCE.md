# LiteMD Custom Theme CSS Reference

> Scope: LiteMD custom theme files (`.litemd/themes/*.css`) and the **Custom CSS** editor inside **Theme Studio**.  
> This reference lists all CSS variables, data attributes, container IDs, and class selectors currently rendered and supported by LiteMD.

## 1. Scoping & Activation

- **Variables block (`@litemd-vars`)**: Synced with Theme Studio and scoped to `:root, body, #litemd-root` so both the editor canvas and popovers mounted under `document.body` (menus, completions, calendar, tooltips) inherit theme variables.
- **Custom CSS section**: Appended after the `@litemd-vars` end marker (or edited directly in the **Custom CSS** box). Prefix rules with `#litemd-root` for reliable specificity.
- **Live Preview mapping**: Inside Theme Studio's preview pane, `#litemd-root` maps to the preview container, `#litemd-toolbar` maps to the preview toolbar, and `:root` / `html` / `body` map to the preview container so custom rules never leak into the left-side form.

### Root State Attributes

| Attribute / Selector | Description |
| :--- | :--- |
| `data-litemd-theme="<id>"` | Active theme ID (`light`, `dark`, `flexoki-light`, `flexoki-dark`, `catppuccin-latte`, `catppuccin-frappe`, `catppuccin-macchiato`, `catppuccin-mocha`, `nord`, `rose-pine`, `rose-pine-dawn`) |
| `data-litemd-tone="light" \| "dark"` | Base tone of the active theme |
| `data-litemd-custom="true"` | Present when a custom theme is active (prevents light custom themes from inheriting the built-in Light theme's dark code card overrides) |
| `data-litemd-code-card="dark"` | Present when **Use separate dark code block card** is enabled |
| `#litemd-root.is-read-mode` | Read-only preview mode |
| `#litemd-root.is-full-width` | Full-width layout mode |
| `#litemd-root.is-tasks-mode` | Full-page Tasks View mode |

---

## 2. Layout Container IDs & CodeMirror Base Nodes

| Selector | Description |
| :--- | :--- |
| `#litemd-root` | Outermost editor container |
| `#litemd-toolbar` | Top toolbar container |
| `#litemd-body` | Main body container (search bar, scroll viewport, outline sidebar) |
| `#litemd-search` | Find & Replace bar |
| `#litemd-scroll` | Document scroll viewport |
| `#litemd-editor` | CodeMirror 6 mount point |
| `#litemd-outline` | Right-side Outline / Backlinks sidebar (`data-active-tab="outline" \| "backlinks"`) |
| `#litemd-tasks` | Tasks View root container |
| `.cm-editor` | CodeMirror editor frame |
| `.cm-focused` | Focused editor state |
| `.cm-scroller` | CodeMirror inner scroller |
| `.cm-content` | Content typography surface (font family, weight, spacing) |
| `.cm-line` | Individual line container |
| `.cm-cursor` / `.cm-cursorLayer` | Caret and caret layer |
| `.cm-dropCursor` | Drag-and-drop insertion cursor |
| `.cm-selectionLayer` / `.cm-selectionBackground` | Text selection layer and highlight |

---

## 3. Headings & Paragraph Layout

| Selector | Description |
| :--- | :--- |
| `.cm-md-heading` | Shared class for H1–H6 lines |
| `.cm-md-h1` – `.cm-md-h6` | Level-specific heading lines |
| `.cm-md-heading-badge` | Leading level badge (`H1`–`H6`) |
| `.cm-md-setext-underline` | Setext heading underline marker (`===` / `---`) |
| `.cm-md-align-left` | Left-aligned paragraph |
| `.cm-md-align-center` | Centered paragraph (`<center>` / `<p align="center">`) |
| `.cm-md-align-right` | Right-aligned paragraph |
| `.cm-md-align-justify` | Justified paragraph |
| `.cm-md-hr` | Horizontal rule (`---`, `***`, `___`) |
| `.cm-md-pagebreak` | Page break (`<div style="page-break-after: always;"></div>`) |

---

## 4. Inline Formatting & Tokens

| Selector | Description |
| :--- | :--- |
| `.cm-md-strong` | Bold (`**text**`) |
| `.cm-md-em` | Italic (`*text*`) |
| `.cm-md-strike` | Strikethrough (`~~text~~`) |
| `.cm-md-underline` | Underline (`<u>text</u>`) |
| `.cm-md-highlight` | Highlight (`<mark>` / `==text==`) |
| `.cm-md-inline-code` | Inline code (`` `code` ``) |
| `.cm-md-sup` | Superscript (`<sup>` / `^text^`) |
| `.cm-md-sub` | Subscript (`<sub>` / `~text~`) |
| `.cm-md-kbd` | Keyboard keycap (`<kbd>Ctrl</kbd>`) |
| `.cm-md-styled-span` | Allowlisted inline styled span (`<span style="...">`) |
| `.cm-md-comment` | Comments (`<!-- ... -->` and `%% ... %%`) |
| `.cm-md-tag` | Tag pill (`#tag`) |
| `.cm-md-block-id` | Trailing block ID anchor (`^my-block-id`) |
| `.cm-md-emoji` | Emoji shortcode glyph (`:smile:`) |

---

## 5. Links, Wiki Links & Footnotes

| Selector | Description |
| :--- | :--- |
| `.cm-md-link` | Rendered Markdown link or bare URL |
| `.cm-md-link-raw` | Raw link source when cursor touches it |
| `.cm-md-wikilink` | Rendered wiki link (`[[note]]`, `[[note\|alias]]`, `[[#heading]]`) |
| `.cm-md-wikilink-raw` | Raw wiki link source when cursor touches it |
| `.cm-md-reflink-def` | Reference link definition line (`[ref]: url`) |
| `.cm-md-footnote-ref` | Footnote reference badge (`[^1]`) |
| `.cm-md-footnote-def` | Footnote definition line (`[^1]: ...`) |
| `.litemd-footnote-tooltip` | Hover tooltip for footnote previews (mounted on `document.body`) |

---

## 6. Blockquotes & Callouts

| Selector | Description |
| :--- | :--- |
| `.cm-md-blockquote` | Base class for blockquotes and callouts |
| `.cm-md-blockquote-first` / `.cm-md-blockquote-last` | First and last lines of a quote block |
| `.cm-md-callout` | Base class for callout lines |
| `.cm-md-callout-note` | `NOTE`, `INFO`, `TODO` |
| `.cm-md-callout-abstract` | `ABSTRACT`, `SUMMARY`, `TLDR` |
| `.cm-md-callout-tip` | `TIP`, `HINT`, `SUCCESS`, `CHECK`, `DONE` |
| `.cm-md-callout-important` | `IMPORTANT` |
| `.cm-md-callout-question` | `QUESTION`, `HELP`, `FAQ` |
| `.cm-md-callout-warning` | `WARNING`, `ATTENTION` |
| `.cm-md-callout-caution` | `CAUTION`, `FAILURE`, `DANGER`, `ERROR`, `BUG` |
| `.cm-md-callout-example` | `EXAMPLE` |
| `.cm-md-callout-quote` | `QUOTE`, `CITE` |
| `.cm-md-callout-title` | Callout title header container |
| `.cm-md-callout-title-<type>` | Per-type title styling (`caution`, `example`, `important`, `question`, `quote`, `tip`, `warning`) |
| `.cm-md-callout-chevron` | Collapse/expand chevron for foldable callouts |

---

## 7. Lists & Multi-State Tasks

| Selector | Description |
| :--- | :--- |
| `.cm-md-bullet` | Unordered list bullet marker |
| `.cm-md-bullet-d0` / `.cm-md-bullet-d1` / `.cm-md-bullet-d2` | Nesting levels 1 / 2 / 3+ |
| `.cm-md-checkbox-wrap` | Inline checkbox wrapper |
| `.cm-md-checkbox-input` | Native checkbox input |
| `.cm-md-task-box` | Styled task checkbox (shared by editor and Tasks View) |
| `.cm-md-task-box.is-todo` | Open `[ ]` |
| `.cm-md-task-box.is-done` | Done `[x]` / `[X]` |
| `.cm-md-task-box.is-progress` | In progress `[/]` |
| `.cm-md-task-box.is-cancelled` | Cancelled `[-]` |
| `.cm-md-task-box.is-important` | Important `[!]` |
| `.cm-md-task-box.is-question` | Question `[?]` |
| `.cm-md-task-box.is-star` | Starred `[*]` |
| `.cm-md-task-box.is-forward` | Deferred `[>]` |
| `.cm-md-task-done` | Done/cancelled task line text styling |

---

## 8. Tables & Media

| Selector | Description |
| :--- | :--- |
| `.cm-md-table-wrap` | Visual table wrapper |
| `.cm-md-table` | `<table>` element (`thead`, `tbody`, `tr`, `th`, `td`) |
| `.cm-md-table-toolbar` | Floating mini toolbar on hover/focus |
| `.cm-md-table-tbtn` | Mini toolbar button |
| `.cm-md-table-tsep` | Mini toolbar separator |
| `.cm-md-image-wrap` | Image container |
| `.cm-md-image` | `<img>` element |
| `.cm-md-image-caption` | Image caption (alt text) |
| `.cm-md-image-error` | Missing/failed image placeholder |

---

## 9. Fenced Code Blocks & DMSQL Bar

| Selector | Description |
| :--- | :--- |
| `.cm-md-code-line` | Base line inside a fenced code block |
| `.cm-md-code-first` / `.cm-md-code-last` | First and last lines of the block |
| `.cm-md-code-first-rendered` | Compact first line replaced by header widget |
| `.cm-md-code-body-start` | First line of code body |
| `.cm-md-code-fence-hidden` | Hidden closing fence line |
| `.cm-md-code-directive-hidden` | Hidden `-- @dmsql-target:` directive line |
| `.cm-md-code-numbered` | Line with line-number gutter (`data-line` attribute) |
| `.cm-md-code-highlight-line` | Highlighted line (e.g. ```` ```ts {2-3} ````) |
| `.cm-md-code-header-wrap` | Outer header wrapper |
| `.cm-md-code-header` | Header bar (language, title, actions) |
| `.cm-md-code-header-left` | Left group (language + title) |
| `.cm-md-code-lang-btn` / `.cm-md-code-lang` | Language selector button / label |
| `.cm-md-code-title` | Code block title pill (`title="..."`) |
| `.cm-md-code-actions` | Right action button group |
| `.cm-md-code-copy` | Card action button (Copy / Edit / Source) |
| `.cm-md-code-run-dmsql` | Run SQL button (when DMSQL integration is active) |
| `.cm-md-code-dmsql-bar` | SQL connection binding bar |
| `.cm-md-dmsql-bind-info` / `.cm-md-dmsql-link-icon` / `.cm-md-dmsql-label` | Connection icon and target label |
| `.cm-md-dmsql-actions` / `.cm-md-dmsql-btn` | Change / Unbind buttons |

---

## 10. Rich Blocks & Widgets

### YAML Frontmatter Card

- `.cm-md-frontmatter`: Card container
- `.cm-md-fm-header` / `.cm-md-fm-title`: Header bar and title
- `.cm-md-fm-grid` / `.cm-md-fm-key` / `.cm-md-fm-val`: Key-value grid
- `.cm-md-fm-pill`: List item pills (`tags`, `aliases`)

### Mermaid & KaTeX Math

- `.cm-md-mermaid-wrap` / `.cm-md-mermaid-body`: Mermaid diagram card and SVG container
- `.cm-md-rich-header` / `.cm-md-rich-tag`: Rich card header and badge
- `.cm-md-math-block`: Block math (`$$ ... $$`)
- `.cm-md-math-inline`: Inline math (`$ ... $`)

### TOC, Embedded Notes, PDF Cards, Details & Definition Lists

- `.cm-md-toc-card`, `.cm-md-toc-title`, `.cm-md-toc-list`, `.cm-md-toc-item`, `.cm-md-toc-empty` (`[TOC]`)
- `.cm-md-embed-card`, `.cm-md-embed-header`, `.cm-md-embed-title`, `.cm-md-embed-title-text`, `.cm-md-embed-link-icon`, `.cm-md-embed-actions`, `.cm-md-embed-body`, `.cm-md-embed-md` (`![[note]]`)
- `.cm-md-pdf-card`, `.cm-md-pdf-info`, `.cm-md-pdf-badge`, `.cm-md-pdf-name` (`![[doc.pdf]]`)
- `.cm-md-details`, `.cm-md-details-summary`, `.cm-md-details-body` (`<details>`)
- `.cm-md-deflist-def`, `.cm-md-deflist-marker` (definition lists)

---

## 11. Chrome & UI Components

| Area | Selectors |
| :--- | :--- |
| Top Toolbar | `.litemd-toolbar-left`, `.litemd-toolbar-right`, `.litemd-tb-btn`, `.litemd-tb-combo`, `.litemd-tb-heading`, `.litemd-tb-divider`, `.litemd-tb-more`, `.litemd-tb-dmsql-btn`, `.litemd-tb-dashboard-btn` |
| Popovers & Menus | `.litemd-popover`, `.litemd-menu`, `.litemd-menu-sub`, `.litemd-menu-scroll`, `.litemd-menu-theme`, `.litemd-menu-settings`, `.litemd-menu-overflow`, `.litemd-menu-item`, `.litemd-menu-icon`, `.litemd-menu-shortcut`, `.litemd-menu-section`, `.litemd-menu-divider`, `.litemd-menu-sep` |
| Theme / Color / Table Pickers | `.litemd-theme-row`, `.litemd-theme-row-name`, `.litemd-theme-swatch`, `.litemd-theme-edit-btn`, `.litemd-color-picker`, `.litemd-color-swatch`, `.litemd-table-picker`, `.litemd-table-grid`, `.litemd-table-cell` |
| Parameter Dialog & Language Picker | `.litemd-param-dialog`, `.litemd-param-title`, `.litemd-param-row`, `.litemd-param-input`, `.litemd-param-actions`, `.litemd-param-btn`, `.litemd-lang-popover`, `.litemd-lang-search-wrap`, `.litemd-lang-search-input`, `.litemd-lang-list`, `.litemd-lang-item` |
| Find & Replace Bar | `.litemd-find-chevron`, `.litemd-find-rows`, `.litemd-find-row`, `.litemd-find-input-wrap`, `.litemd-find-input`, `.litemd-find-inline-toggles`, `.litemd-find-opt`, `.litemd-find-count`, `.litemd-find-icon-btn`, `.litemd-find-action-btn`, `.litemd-find-close` |
| Outline, Backlinks & Wiki Popup | `.litemd-outline-header`, `.litemd-outline-tabs`, `.litemd-outline-tab`, `.litemd-outline-title`, `.litemd-outline-count`, `.litemd-outline-badge`, `.litemd-outline-list`, `.litemd-outline-item`, `.litemd-outline-l1`, `.litemd-outline-text`, `.litemd-outline-close`, `.litemd-outline-empty`, `.litemd-backlinks-box`, `.litemd-backlinks-empty`, `.litemd-backlink-item`, `.litemd-wiki-popup`, `.litemd-wiki-item` |
| Tasks View | `.litemd-tasks-inner`, `.litemd-tasks-main`, `.litemd-tasks-side`, `.litemd-tasks-toolbar`, `.litemd-tasks-seg`, `.litemd-tasks-seg-btn`, `.litemd-tasks-tags`, `.litemd-tasks-tag-pill`, `.litemd-tasks-groups`, `.litemd-tasks-group`, `.litemd-tasks-group-header`, `.litemd-tasks-group-body`, `.litemd-task-row`, `.litemd-task-text`, `.litemd-task-meta`, `.litemd-task-badge`, `.litemd-task-jump`, `.litemd-task-action-btn`, `.litemd-tasks-quickadd`, `.litemd-subtask-composer` |
| Mini Calendar & Date Picker | `.litemd-cal-card`, `.litemd-cal-header`, `.litemd-cal-title`, `.litemd-cal-nav`, `.litemd-cal-nav-btn`, `.litemd-cal-today-btn`, `.litemd-cal-weekdays`, `.litemd-cal-grid`, `.litemd-cal-day`, `.litemd-cal-dots`, `.litemd-cal-dot`, `.litemd-cal-pill`, `.litemd-date-popover`, `.litemd-date-shortcuts` |

---

## 12. CSS Variables Reference

### 1. Core Colors

| Variable | Description |
| :--- | :--- |
| `--litemd-surface` | Editor background |
| `--litemd-toolbar-bg` | Toolbar background |
| `--litemd-fg` | Body text |
| `--litemd-heading-fg` | Heading and bold text |
| `--litemd-muted` | Muted text |
| `--litemd-accent` | Accent color |

### 2. Markdown Elements

| Variable | Description |
| :--- | :--- |
| `--litemd-inline-code-fg` | Inline code text |
| `--litemd-inline-code-bg` | Inline code background |
| `--litemd-inline-code-border` | Inline code border |
| `--litemd-quote-bar` | Blockquote bar |
| `--litemd-quote-bg` | Blockquote background |
| `--litemd-highlight-bg` | Highlight background |
| `--litemd-checkbox-border` | Checkbox border |
| `--litemd-checkbox-bg` | Checkbox background |
| `--litemd-badge-fg` | Heading badge text |

### 3. Surfaces & Controls

| Variable | Description |
| :--- | :--- |
| `--litemd-border` | Border and divider |
| `--litemd-accent-solid` | Solid accent fill |
| `--litemd-accent-soft` | Soft accent fill |
| `--litemd-accent-border` | Accent border |
| `--litemd-caret` | Caret color |
| `--litemd-selection-bg` | Selection background |
| `--litemd-hover` | Hover background |
| `--litemd-active` | Active background |
| `--litemd-menu-bg` | Menu background |
| `--litemd-menu-fg` | Menu text |
| `--litemd-menu-border` | Menu border |
| `--litemd-shadow` | Popover shadow |
| `--litemd-scrollbar-thumb` | Scrollbar thumb |
| `--litemd-scrollbar-thumb-hover` | Scrollbar thumb hover |

### 4. Code Block Card & Syntax Highlighting

| Variable | Description |
| :--- | :--- |
| `--litemd-code-bg` | Default code block background |
| `--litemd-cb-bg` | Separate dark card background |
| `--litemd-cb-border` | Separate dark card border |
| `--litemd-cb-fg` | Separate dark card text |
| `--litemd-cb-header-fg` | Card header text |
| `--litemd-cb-header-border` | Card header divider |
| `--litemd-tok-keyword` | Keyword |
| `--litemd-tok-string` | String |
| `--litemd-tok-number` | Number & boolean |
| `--litemd-tok-function` | Function |
| `--litemd-tok-property` | Property & field |
| `--litemd-tok-type` | Type & class |
| `--litemd-tok-variable` | Variable |
| `--litemd-tok-comment` | Comment |
| `--litemd-tok-punct` | Operator & punctuation |

### 5. Runtime Layout Variables

| Variable | Description |
| :--- | :--- |
| `--litemd-font-size` | Body font size (`litemd.fontSize`) |
| `--litemd-line-height` | Body line height (`litemd.lineHeight`) |
| `--litemd-max-width` | Centered reading width (`litemd.maxWidth`) |
| `--litemd-toolbar-height` | Toolbar height |

---

## 13. Common Custom CSS Snippets

```css
/* Custom body font */
#litemd-root .cm-content {
  font-family: "Inter", "Segoe UI", sans-serif;
}

/* Bottom divider under H1 */
#litemd-root .cm-md-h1 {
  border-bottom: 1px solid var(--litemd-border);
  padding-bottom: 6px;
}

/* Accent bar beside H2 */
#litemd-root .cm-md-h2 {
  border-left: 3px solid var(--litemd-accent);
  padding-left: 10px;
}

/* Striped table rows */
#litemd-root .cm-md-table tbody tr:nth-child(even) {
  background: var(--litemd-hover);
}

/* Rounded image borders */
#litemd-root .cm-md-image {
  border-radius: 8px;
  border: 1px solid var(--litemd-border);
}

/* Rounded right corners on blockquotes */
#litemd-root .cm-md-blockquote-first {
  border-top-right-radius: 8px;
}
#litemd-root .cm-md-blockquote-last {
  border-bottom-right-radius: 8px;
}
```
