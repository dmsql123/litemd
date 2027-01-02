# LiteMD

[English README](https://github.com/dmsql123/litemd/blob/main/README.md)

兼容 Obsidian & Typora 语法的 Markdown 实时预览编辑器。轻量，支持可视化编辑，在编辑器里就能直接获得纯净的写作手感，还能把文档里的待办聚合起来配合日历管理。

支持 VS Code、Cursor、Windsurf、Antigravity、VSCodium 等兼容编辑器，支持中英双语自适应。

> **现在免费，以后也永久免费。** 无需登录、无订阅付费、无功能限制，纯本地运行不收集数据。

- **问题反馈 / 功能建议**：前往 GitHub 提交 [Issue](https://github.com/dmsql123/litemd/issues)
- **版本下载**：[GitHub Releases](https://github.com/dmsql123/litemd/releases)

![LiteMD 首页总览](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/overview.png)

---

## 主要功能

### 兼容 Obsidian & Typora 常见语法
原有的 Obsidian / Typora 笔记可以直接打开使用，不用改写法：
- **Obsidian**：支持双链、笔记嵌入、可折叠 Callout、脚注预览、`#标签`、图片尺寸、PDF 卡片及多状态任务复选框等。
- **Typora & GFM**：支持 Frontmatter、`[TOC]`、折叠块、文本对齐与着色、上下标、键帽、定义列表、代码块标题/高亮行等。
- **图表与公式**：内置按需加载的 **Mermaid** 图表与离线 **KaTeX** 公式（含化学式）。

![富语法与图表](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/syntax-table.png)

### 所见即所得表格 & 编辑工具栏
- **表格直接改**：不用切回源码，点击格子就能输入；支持 `Tab` / `Shift+Tab` / `Enter` 跳转、最后一格自动补行，悬浮条支持 `+ 行 / + 列 / 删行 / 删列 / 删表 / 对齐 / 源码`。
- **常用工具栏**：标题、引用、Callout、代码块、Excel/TSV 直接转 Markdown 表格、格式刷、批量修改全文代码块语言、下划线/高亮/文字和背景色/对齐/上下标，以及常用文本批处理工具。窗口变窄时会自动收进「更多」菜单。

![可视化表格编辑](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/visual-table.png)

### 待办视图 & 月历管理
- 把整篇文档分散在各个章节里的无序/有序待办收拢到一个视图里（自动隐藏原文和大纲，专心看任务）。
- 顶部支持按「未完成 / 进行中 / 已完成」多选过滤、按章节或标签分组、每组自带完成进度条，右上角图标下拉搜索。
- 右侧悬浮月历支持 `⏳` 计划时间、`📅` 截止日期、逾期提示、纯文字优先级（最高/高/中/低），快速添加时能自动延续上方有序或无序列表风格，单条支持添加子任务、编辑、定位回原文、删除（可 `Ctrl+Z` 撤销），也支持分组全部标完成和复制当前清单。

![待办视图与右侧月历](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/tasks-calendar.png)

### 代码块 & 可选 DMSQL 联动
- 代码块支持带搜索的语言下拉切换、高亮行、亮色主题下也保持清晰的深色代码卡片，以及「以文件打开」（例如 SQL 会以未保存的 `.sql` 新标签打开）。
- **独立插件，按需联动 DMSQL**：未安装 DMSQL 时不会出现任何数据库相关按钮；同时安装了 DMSQL 且文档里有 SQL 代码块时，会自动出现连接绑定条、`▶ 运行`、`新子标签运行` 和工具栏的 DMSQL 图标，直接调用 DMSQL 原生面板看结果。

![SQL 代码块联动 DMSQL](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/dmsql-integration.png)

### 自定义主题与主题快捷设置
- **内置主题与自定义主题并存**：内置多套亮/暗主题，也支持在当前工作区 `.litemd/themes/` 下创建多个自定义主题（`themes.json` + 可直接编辑的 `.css` 文件）。
- **主题快捷设置面板**：支持通过核心六色自动派生半透明衍生色、可选独立深色代码终端卡片、左右分栏拖动调宽、全景实时预览，以及底部「自定义 CSS」编辑框（按 `Ctrl/Cmd+S` 保存并同步写回 `@litemd-vars` 变量区与扩展 CSS）。
- **样式速查表**：编写自定义 CSS 时可查阅当前支持的全部选择器、状态属性与 `--litemd-*` 变量：
  - [自定义主题样式速查表（中文）](https://github.com/dmsql123/litemd/blob/main/docs/CUSTOM_THEME_CSS_REFERENCE.zh-CN.md)
  - [Custom Theme CSS Reference（English）](https://github.com/dmsql123/litemd/blob/main/docs/CUSTOM_THEME_CSS_REFERENCE.md)

![LiteMD 自定义主题与主题快捷设置](https://cdn.jsdelivr.net/gh/dmsql123/litemd@main/docs/custom-theme.png)

---

## 如何设置默认打开

插件安装后不会自动接管你原来的 Markdown 编辑器。平时点击编辑器右上角的 **「用 LiteMD 打开」** 图标就能切换；如果想以后双击 `.md` 直接用 LiteMD 打开，可以在设置（`settings.json`）里加上这段：

```json
{
  "workbench.editorAssociations": {
    "*.md": "litemd.editor"
  }
}
```
