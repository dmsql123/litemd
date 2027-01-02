# LiteMD 自定义主题样式速查表

> 适用范围：LiteMD 自定义主题 CSS 文件（`.litemd/themes/*.css`）与「主题快捷设置」底部的「自定义 CSS」输入框。  
> 本文列出当前编辑器真实渲染并兼容的全部 CSS 变量、数据属性、容器 ID 与样式类名。

## 一、作用域与生效机制

- **变量区（`@litemd-vars`）**：由可视化面板同步读写，挂载于 `:root, body, #litemd-root`，确保正文以及挂载在 `document.body` 下的弹出菜单、补全框、日历与提示浮层均能继承变量。
- **扩展 CSS 区**：写在 `@litemd-vars` 结束标记之后（或在面板底部「自定义 CSS」框内编辑），推荐以 `#litemd-root` 开头提高优先级。
- **实时预览容器映射**：在「主题快捷设置」右侧预览中，选择器 `#litemd-root` 会自动映射为预览框容器，`#litemd-toolbar` 会映射为预览工具栏，`:root` / `html` / `body` 映射为预览框根容器，避免影响左侧表单。

### 根节点状态属性

| 属性 / 值 | 说明 |
| :--- | :--- |
| `data-litemd-theme="<id>"` | 当前主题标识（内置：`light`、`dark`、`flexoki-light`、`flexoki-dark`、`catppuccin-latte`、`catppuccin-frappe`、`catppuccin-macchiato`、`catppuccin-mocha`、`nord`、`rose-pine`、`rose-pine-dawn`） |
| `data-litemd-tone="light" \| "dark"` | 明暗基调（亮色或暗色） |
| `data-litemd-custom="true"` | 激活自定义主题时存在；用于避免亮色自定义主题误命中内置晴蓝亮色的深色代码块规则 |
| `data-litemd-code-card="dark"` | 启用「独立深色代码终端卡片」时存在 |
| `#litemd-root.is-read-mode` | 纯阅读预览模式 |
| `#litemd-root.is-full-width` | 全宽铺满布局模式 |
| `#litemd-root.is-tasks-mode` | 整页待办视图模式 |

---

## 二、布局容器 ID 与编辑器基础节点

| 选择器 | 说明 |
| :--- | :--- |
| `#litemd-root` | 编辑器最外层根容器 |
| `#litemd-toolbar` | 顶部工具栏容器 |
| `#litemd-body` | 主体区容器（含查找栏、滚动区、大纲侧栏） |
| `#litemd-search` | 查找与替换浮层条 |
| `#litemd-scroll` | 正文滚动容器 |
| `#litemd-editor` | CodeMirror 6 挂载节点 |
| `#litemd-outline` | 右侧大纲与反向链接侧栏（`data-active-tab="outline" \| "backlinks"`） |
| `#litemd-tasks` | 待办视图根容器 |
| `.cm-editor` | CodeMirror 编辑器外框 |
| `.cm-focused` | 编辑器获得焦点状态 |
| `.cm-scroller` | CodeMirror 内部滚动层 |
| `.cm-content` | 正文排版内容区（调整字体、字重、最大宽度常用） |
| `.cm-line` | 单行段落容器 |
| `.cm-cursor` / `.cm-cursorLayer` | 编辑光标与光标层 |
| `.cm-dropCursor` | 拖拽插入光标 |
| `.cm-selectionLayer` / `.cm-selectionBackground` | 文本选中高亮层与背景 |

---

## 三、标题与段落排版

| 选择器 | 说明 |
| :--- | :--- |
| `.cm-md-heading` | H1 ~ H6 通用标题行 |
| `.cm-md-h1` ~ `.cm-md-h6` | 对应一级到六级标题行 |
| `.cm-md-heading-badge` | 标题行首的级别徽章（`H1` ~ `H6`） |
| `.cm-md-setext-underline` | Setext 标题下划线标记（`===` / `---`） |
| `.cm-md-align-left` | 左对齐段落 |
| `.cm-md-align-center` | 居中对齐段落（`<center>` / `<p align="center">`） |
| `.cm-md-align-right` | 右对齐段落 |
| `.cm-md-align-justify` | 两端对齐段落 |
| `.cm-md-hr` | 分割线（`---` / `***` / `___`） |
| `.cm-md-pagebreak` | 分页符（`<div style="page-break-after: always;"></div>`） |

---

## 四、行内格式与特殊标记

| 选择器 | 说明 |
| :--- | :--- |
| `.cm-md-strong` | 加粗（`**text**`） |
| `.cm-md-em` | 斜体（`*text*`） |
| `.cm-md-strike` | 删除线（`~~text~~`） |
| `.cm-md-underline` | 下划线（`<u>text</u>`） |
| `.cm-md-highlight` | 高亮标记（`<mark>` / `==text==`） |
| `.cm-md-inline-code` | 行内代码（`` `code` ``） |
| `.cm-md-sup` | 上标（`<sup>` / `^text^`） |
| `.cm-md-sub` | 下标（`<sub>` / `~text~`） |
| `.cm-md-kbd` | 按键胶囊（`<kbd>Ctrl</kbd>`） |
| `.cm-md-styled-span` | 行内白名单样式标签（`<span style="...">`） |
| `.cm-md-comment` | 注释（`<!-- ... -->` 与 `%% ... %%`） |
| `.cm-md-tag` | 标签胶囊（`#tag`） |
| `.cm-md-block-id` | 行尾块 ID 锚点（`^my-block-id`） |
| `.cm-md-emoji` | Emoji 短代码替换结果（`:smile:`） |

---

## 五、链接、双链与脚注

| 选择器 | 说明 |
| :--- | :--- |
| `.cm-md-link` | Markdown 超链接与裸 URL 渲染态 |
| `.cm-md-link-raw` | 光标触碰超链接时的源码态 |
| `.cm-md-wikilink` | 双链渲染态（`[[note]]` / `[[note\|alias]]` / `[[#heading]]`） |
| `.cm-md-wikilink-raw` | 光标触碰双链时的源码态 |
| `.cm-md-reflink-def` | 引用式链接定义行（`[ref]: url`） |
| `.cm-md-footnote-ref` | 脚注引用角标（`[^1]`） |
| `.cm-md-footnote-def` | 文末脚注定义行（`[^1]: ...`） |
| `.litemd-footnote-tooltip` | 悬停脚注引用时显示的预览浮层（挂载于 `document.body`） |

---

## 六、引用块与 Callout 提示框

| 选择器 | 说明 |
| :--- | :--- |
| `.cm-md-blockquote` | 普通引用块与 Callout 通用行 |
| `.cm-md-blockquote-first` / `.cm-md-blockquote-last` | 引用块首行 / 末行（圆角与上下边距） |
| `.cm-md-callout` | Callout 提示框通用行 |
| `.cm-md-callout-note` | 说明 / 信息 / 待办（`NOTE`、`INFO`、`TODO`） |
| `.cm-md-callout-abstract` | 摘要 / 总结 / 要点（`ABSTRACT`、`SUMMARY`、`TLDR`） |
| `.cm-md-callout-tip` | 提示 / 成功 / 完成（`TIP`、`HINT`、`SUCCESS`、`CHECK`、`DONE`） |
| `.cm-md-callout-important` | 重要（`IMPORTANT`） |
| `.cm-md-callout-question` | 疑问 / 帮助 / FAQ（`QUESTION`、`HELP`、`FAQ`） |
| `.cm-md-callout-warning` | 警告 / 留意（`WARNING`、`ATTENTION`） |
| `.cm-md-callout-caution` | 注意 / 危险 / 错误 / 缺陷（`CAUTION`、`FAILURE`、`DANGER`、`ERROR`、`BUG`） |
| `.cm-md-callout-example` | 示例（`EXAMPLE`） |
| `.cm-md-callout-quote` | 引述 / 引用（`QUOTE`、`CITE`） |
| `.cm-md-callout-title` | Callout 标题行容器 |
| `.cm-md-callout-title-<type>` | 各类型标题样式（`caution`、`example`、`important`、`question`、`quote`、`tip`、`warning`） |
| `.cm-md-callout-chevron` | 可折叠 Callout 展开箭头 |

---

## 七、列表与多状态待办

| 选择器 | 说明 |
| :--- | :--- |
| `.cm-md-bullet` | 无序列表美化圆点 |
| `.cm-md-bullet-d0` / `.cm-md-bullet-d1` / `.cm-md-bullet-d2` | 第 1 / 2 / 3+ 级嵌套圆点 |
| `.cm-md-checkbox-wrap` | 编辑器行内任务复选框外层 |
| `.cm-md-checkbox-input` | 原生复选框节点 |
| `.cm-md-task-box` | 自定义任务状态方块（编辑器与待办视图共用） |
| `.cm-md-task-box.is-todo` | 未完成 `[ ]` |
| `.cm-md-task-box.is-done` | 已完成 `[x]` / `[X]` |
| `.cm-md-task-box.is-progress` | 进行中 `[/]` |
| `.cm-md-task-box.is-cancelled` | 已取消 `[-]` |
| `.cm-md-task-box.is-important` | 重要 `[!]` |
| `.cm-md-task-box.is-question` | 疑问 `[?]` |
| `.cm-md-task-box.is-star` | 星标 `[*]` |
| `.cm-md-task-box.is-forward` | 顺延 `[>]` |
| `.cm-md-task-done` | 已完成或已取消任务行文字（删除线与弱化） |

---

## 八、表格与图片

| 选择器 | 说明 |
| :--- | :--- |
| `.cm-md-table-wrap` | 可视化表格外层容器 |
| `.cm-md-table` | 表格 `<table>` 本体（内含 `thead`、`tbody`、`tr`、`th`、`td`） |
| `.cm-md-table-toolbar` | 悬停或编辑表格时显示的右上角迷你工具条 |
| `.cm-md-table-tbtn` | 迷你工具条按钮 |
| `.cm-md-table-tsep` | 迷你工具条分隔竖线 |
| `.cm-md-image-wrap` | 图片容器（支持尺寸与居中布局） |
| `.cm-md-image` | `<img>` 本体 |
| `.cm-md-image-caption` | 图片下方标题文字（alt 文本） |
| `.cm-md-image-error` | 图片加载失败占位提示 |

---

## 九、围栏代码块与 DMSQL 集成条

| 选择器 | 说明 |
| :--- | :--- |
| `.cm-md-code-line` | 代码块每一行的基础样式 |
| `.cm-md-code-first` / `.cm-md-code-last` | 代码块首行 / 末行 |
| `.cm-md-code-first-rendered` | 首行被替换为标题栏组件时的压缩行 |
| `.cm-md-code-body-start` | 代码正文第一行 |
| `.cm-md-code-fence-hidden` | 折叠隐藏的闭合围栏行 |
| `.cm-md-code-directive-hidden` | 隐藏的 `-- @dmsql-target:` 指令行 |
| `.cm-md-code-numbered` | 显示行号的代码行（通过 `data-line` 读取行号） |
| `.cm-md-code-highlight-line` | 高亮行（如 ```` ```ts {2-3} ````） |
| `.cm-md-code-header-wrap` | 代码块顶部卡片头外层 |
| `.cm-md-code-header` | 代码块头部栏（语言按钮 + 标题 + 操作区） |
| `.cm-md-code-header-left` | 头部左侧（语言 + 标题） |
| `.cm-md-code-lang-btn` / `.cm-md-code-lang` | 语言标识按钮 / 文本 |
| `.cm-md-code-title` | 代码块标题徽章（`title="..."`） |
| `.cm-md-code-actions` | 右侧按钮组 |
| `.cm-md-code-copy` | 通用卡片右上角操作按钮（复制 / 编辑 / 源码） |
| `.cm-md-code-run-dmsql` | SQL 代码块运行按钮 |
| `.cm-md-code-dmsql-bar` | SQL 代码块连接绑定条 |
| `.cm-md-dmsql-bind-info` / `.cm-md-dmsql-link-icon` / `.cm-md-dmsql-label` | 绑定条图标与连接信息 |
| `.cm-md-dmsql-actions` / `.cm-md-dmsql-btn` | 绑定条右侧「更换 / 解绑」按钮 |

---

## 十、富媒体块与文档组件

### YAML Frontmatter 属性卡

- `.cm-md-frontmatter`：卡片外层
- `.cm-md-fm-header` / `.cm-md-fm-title`：卡片标题栏
- `.cm-md-fm-grid` / `.cm-md-fm-key` / `.cm-md-fm-val`：键值网格
- `.cm-md-fm-pill`：数组项胶囊（如 `tags`、`aliases`）

### Mermaid 与 KaTeX 公式

- `.cm-md-mermaid-wrap` / `.cm-md-mermaid-body`：Mermaid 图表卡片与渲染区
- `.cm-md-rich-header` / `.cm-md-rich-tag`：图表/卡片顶部标题栏与类型角标
- `.cm-md-math-block`：块级公式（`$$ ... $$`）
- `.cm-md-math-inline`：行内公式（`$ ... $`）

### 目录、嵌入笔记、PDF 卡片、折叠块与定义列表

- `.cm-md-toc-card` / `.cm-md-toc-title` / `.cm-md-toc-list` / `.cm-md-toc-item` / `.cm-md-toc-empty`：`[TOC]` 目录卡
- `.cm-md-embed-card` / `.cm-md-embed-header` / `.cm-md-embed-title` / `.cm-md-embed-title-text` / `.cm-md-embed-link-icon` / `.cm-md-embed-actions` / `.cm-md-embed-body` / `.cm-md-embed-md`：`![[note]]` 嵌入卡片
- `.cm-md-pdf-card` / `.cm-md-pdf-info` / `.cm-md-pdf-badge` / `.cm-md-pdf-name`：`![[doc.pdf]]` PDF 卡片
- `.cm-md-details` / `.cm-md-details-summary` / `.cm-md-details-body`：`<details>` 折叠块
- `.cm-md-deflist-def` / `.cm-md-deflist-marker`：定义列表定义行与前导冒号

---

## 十一、界面外壳组件（工具栏、浮层、大纲与待办视图）

| 区域 | 主要选择器 |
| :--- | :--- |
| 顶部工具栏 | `.litemd-toolbar-left`、`.litemd-toolbar-right`、`.litemd-tb-btn`、`.litemd-tb-combo`、`.litemd-tb-heading`、`.litemd-tb-divider`、`.litemd-tb-more`、`.litemd-tb-dmsql-btn`、`.litemd-tb-dashboard-btn` |
| 弹出菜单与子菜单 | `.litemd-popover`、`.litemd-menu`、`.litemd-menu-sub`、`.litemd-menu-scroll`、`.litemd-menu-theme`、`.litemd-menu-settings`、`.litemd-menu-overflow`、`.litemd-menu-item`、`.litemd-menu-icon`、`.litemd-menu-shortcut`、`.litemd-menu-section`、`.litemd-menu-divider`、`.litemd-menu-sep` |
| 主题与配色选择器 | `.litemd-theme-row`、`.litemd-theme-row-name`、`.litemd-theme-swatch`、`.litemd-theme-edit-btn`、`.litemd-color-picker`、`.litemd-color-swatch`、`.litemd-table-picker`、`.litemd-table-grid`、`.litemd-table-cell` |
| 参数弹窗与语言选择器 | `.litemd-param-dialog`、`.litemd-param-title`、`.litemd-param-row`、`.litemd-param-input`、`.litemd-param-actions`、`.litemd-param-btn`、`.litemd-lang-popover`、`.litemd-lang-search-wrap`、`.litemd-lang-search-input`、`.litemd-lang-list`、`.litemd-lang-item` |
| 查找与替换条 | `.litemd-find-chevron`、`.litemd-find-rows`、`.litemd-find-row`、`.litemd-find-input-wrap`、`.litemd-find-input`、`.litemd-find-inline-toggles`、`.litemd-find-opt`、`.litemd-find-count`、`.litemd-find-icon-btn`、`.litemd-find-action-btn`、`.litemd-find-close` |
| 大纲、反链与双链补全 | `.litemd-outline-header`、`.litemd-outline-tabs`、`.litemd-outline-tab`、`.litemd-outline-title`、`.litemd-outline-count`、`.litemd-outline-badge`、`.litemd-outline-list`、`.litemd-outline-item`、`.litemd-outline-l1`、`.litemd-outline-text`、`.litemd-outline-close`、`.litemd-outline-empty`、`.litemd-backlinks-box`、`.litemd-backlinks-empty`、`.litemd-backlink-item`、`.litemd-wiki-popup`、`.litemd-wiki-item` |
| 待办视图 | `.litemd-tasks-inner`、`.litemd-tasks-main`、`.litemd-tasks-side`、`.litemd-tasks-toolbar`、`.litemd-tasks-seg`、`.litemd-tasks-seg-btn`、`.litemd-tasks-tags`、`.litemd-tasks-tag-pill`、`.litemd-tasks-groups`、`.litemd-tasks-group`、`.litemd-tasks-group-header`、`.litemd-tasks-group-body`、`.litemd-task-row`、`.litemd-task-text`、`.litemd-task-meta`、`.litemd-task-badge`、`.litemd-task-jump`、`.litemd-task-action-btn`、`.litemd-tasks-quickadd`、`.litemd-subtask-composer` |
| 月历与日期选择 | `.litemd-cal-card`、`.litemd-cal-header`、`.litemd-cal-title`、`.litemd-cal-nav`、`.litemd-cal-nav-btn`、`.litemd-cal-today-btn`、`.litemd-cal-weekdays`、`.litemd-cal-grid`、`.litemd-cal-day`、`.litemd-cal-dots`、`.litemd-cal-dot`、`.litemd-cal-pill`、`.litemd-date-popover`、`.litemd-date-shortcuts` |

---

## 十二、CSS 变量速查表

### 1. 核心六色

| 变量名 | 说明 |
| :--- | :--- |
| `--litemd-surface` | 正文画布背景 |
| `--litemd-toolbar-bg` | 顶部工具栏背景 |
| `--litemd-fg` | 正文主文字 |
| `--litemd-heading-fg` | 标题与加粗文字 |
| `--litemd-muted` | 次要辅助文字 |
| `--litemd-accent` | 主题强调色 |

### 2. Markdown 元素

| 变量名 | 说明 |
| :--- | :--- |
| `--litemd-inline-code-fg` | 行内代码文字 |
| `--litemd-inline-code-bg` | 行内代码底色 |
| `--litemd-inline-code-border` | 行内代码边框 |
| `--litemd-quote-bar` | 引用块左侧竖条 |
| `--litemd-quote-bg` | 引用块背景 |
| `--litemd-highlight-bg` | 高亮标记背景 |
| `--litemd-checkbox-border` | 任务复选框边框 |
| `--litemd-checkbox-bg` | 任务复选框底色 |
| `--litemd-badge-fg` | 标题级别徽章文字 |

### 3. 界面浮层与交互

| 变量名 | 说明 |
| :--- | :--- |
| `--litemd-border` | 通用分割线与边框 |
| `--litemd-accent-solid` | 实心强调底色 |
| `--litemd-accent-soft` | 强调浅底 |
| `--litemd-accent-border` | 强调描边 |
| `--litemd-caret` | 编辑光标颜色 |
| `--litemd-selection-bg` | 文本选中背景 |
| `--litemd-hover` | 悬停背景 |
| `--litemd-active` | 激活背景 |
| `--litemd-menu-bg` | 弹出菜单背景 |
| `--litemd-menu-fg` | 弹出菜单文字 |
| `--litemd-menu-border` | 弹出菜单边框 |
| `--litemd-shadow` | 浮层阴影 |
| `--litemd-scrollbar-thumb` | 滚动条滑块 |
| `--litemd-scrollbar-thumb-hover` | 滚动条悬停 |

### 4. 代码块卡片与语法高亮

| 变量名 | 说明 |
| :--- | :--- |
| `--litemd-code-bg` | 代码块默认背景 |
| `--litemd-cb-bg` | 独立深色代码卡片背景 |
| `--litemd-cb-border` | 独立深色代码卡片边框 |
| `--litemd-cb-fg` | 独立深色代码卡片文字 |
| `--litemd-cb-header-fg` | 独立代码卡片头部文字 |
| `--litemd-cb-header-border` | 独立代码卡片头部分割线 |
| `--litemd-tok-keyword` | 关键字 |
| `--litemd-tok-string` | 字符串 |
| `--litemd-tok-number` | 数字与布尔 |
| `--litemd-tok-function` | 函数名 |
| `--litemd-tok-property` | 属性与字段 |
| `--litemd-tok-type` | 类型与类名 |
| `--litemd-tok-variable` | 变量名 |
| `--litemd-tok-comment` | 注释 |
| `--litemd-tok-punct` | 运算符与括号 |

### 5. 运行时布局变量（只读参考或覆盖）

| 变量名 | 说明 |
| :--- | :--- |
| `--litemd-font-size` | 正文字号（来自 `litemd.fontSize`） |
| `--litemd-line-height` | 正文行高（来自 `litemd.lineHeight`） |
| `--litemd-max-width` | 居中阅读最大宽度（来自 `litemd.maxWidth`） |
| `--litemd-toolbar-height` | 工具栏高度 |

---

## 十三、常用自定义 CSS 示例

```css
/* 更换正文字体 */
#litemd-root .cm-content {
  font-family: "LXGW WenKai", "PingFang SC", "Microsoft YaHei", sans-serif;
}

/* 给一级标题增加底部分割线 */
#litemd-root .cm-md-h1 {
  border-bottom: 1px solid var(--litemd-border);
  padding-bottom: 6px;
}

/* 给二级标题增加左侧色条 */
#litemd-root .cm-md-h2 {
  border-left: 3px solid var(--litemd-accent);
  padding-left: 10px;
}

/* 表格斑马纹 */
#litemd-root .cm-md-table tbody tr:nth-child(even) {
  background: var(--litemd-hover);
}

/* 图片轻柔圆角与描边 */
#litemd-root .cm-md-image {
  border-radius: 8px;
  border: 1px solid var(--litemd-border);
}

/* 引用块更大圆角 */
#litemd-root .cm-md-blockquote-first {
  border-top-right-radius: 8px;
}
#litemd-root .cm-md-blockquote-last {
  border-bottom-right-radius: 8px;
}
```
