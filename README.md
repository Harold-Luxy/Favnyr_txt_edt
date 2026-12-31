Manbo 是 fork 自 [GlitchAwakened/Favnyr](https://github.com/GlitchAwakened/Favnyr) 仓库的项目，基于上游 Favnyr v0.3.6，与上游无官方关联。

<a name="top"></a>

# Manbo

**中文** ｜ [English](#english)

---

<a name="chinese"></a>

## 简介

Manbo 是一个 Rust + Slint 写的 Windows 便携文件浏览器，从
[Favnyr v0.3.6](https://github.com/GlitchAwakened/Favnyr) fork 而来。在保留原版全部功能的基础上，
主要补了**文本编辑、路径导航、分组自定义**这几块。

Windows x86_64 单文件绿色版，无需安装、无需管理员权限、不联网。

**下载**：[最新版本](https://github.com/Harold-Luxy/Favnyr_txt_edt/releases/latest)（`Manbo-v0.4.0-windows-x86_64.exe`，双击即用）

## 相对原版新增的功能

以下每一项在上游 **Favnyr v0.3.6** 中都不存在，是 Manbo 自己加的。原版的功能一个都没删、没改叫法。

### 1. 文本编辑视图

右键单个 `.txt` / `.md` 文件 → **「在编辑视图中打开」**，直接在该视图里编辑，不再调用外部编辑器。

<img width="2564" height="1503" alt="editor" src="https://github.com/user-attachments/assets/a7d92b83-778f-4311-8689-b3d1127418cc" />


### 2. 按类型分组 + 自定义各组顺序

列表可以按文件类型分组（文件夹 / 应用程序 / 压缩包 / 图片 / 视频 / 音频 / 文档 / 配置 / 未知），
组与组之间有 16px 留白和组首分隔线。
顺序可以自己定：**设置 → 按类型分组排序** 里按自上而下的顺序列出各组，可以添加、删除、上移、下移。

- 既能加大类（`文件夹`、`图片`），也能加具体扩展名（`md`、`pdf`）
- 一个规则可打包多个扩展名：`doc,docx` 
- 仅在分组模式选「按类型」时生效，其它分组方式不受影响

### 3. 路径侧边栏

侧边栏新增一栏，显示当前视图所处的位置：从盘符根开始的祖先链、当前文件夹、它的子文件夹和兄弟文件夹。

```
┃ 💾 C:\
┃ 📁 Users
┃ 📁 xinyun.lu
● 📁 Documents        ← 当前
    📁 projects        ← 子文件夹
  📁 Downloads         ← 兄弟
```

单击导航，双击在右侧分屏打开。只显示驱动器和文件夹，永不显示隐藏项；网络路径只画祖先链、不读目录（避免卡顿）。

### 4. 拖到文件夹上 = 移动

| 手势 | 动作 |
|---|---|
| 单左键拖到文件夹上 | **移动** |
| `Ctrl` + 拖 | **复制** |
| `Ctrl+Shift` + 拖 | 弹出「移动 / 复制 / 链接」菜单（链接的唯一入口） |

### 5. 粘贴冲突自动改名

`Ctrl+V` 粘贴遇到同名项目时不再弹冲突窗口，而是自动改名为 `名称 - Copy - YYYYMMDD-HHMMSS-mmm.扩展名`
（文件夹不带扩展名）。另外新增动作 **「粘贴并改名」**（默认 `Ctrl+Shift+V`，可在 **设置 → 快捷键**
改绑），用它粘贴时每个项目都会先弹出改名窗口，即使目标名称当前没有冲突也一样。
拖动、外部拖入和压缩包解压遇到同名时仍按原规则弹冲突窗口。

### 6. 撤销 `Ctrl+Z`

撤销上一步文件操作，保留最近 **20 步**，可连续按逐步回退。

| 操作 | 撤销结果 |
|---|---|
| 重命名 | 改回原名 |
| 移动（剪切 / 拖拽 / 跨视图） | 移回原处 |
| 复制 | 副本被删除（进回收站，可再找回） |
| 删除到回收站 | 从回收站恢复 |
| 新建文件 / 文件夹 | 被删除 |

两处刻意不做：**永久删除**（网络路径、`Shift+Delete`）不进历史；**已被你编辑过的副本**不删、
**原位已被占用**时跳过而不是覆盖。在文本编辑器里按 `Ctrl+Z` 不会触发文件撤销。

### 7. 双击左侧空白条可配置

列表左侧那条窄边不属于任何条目，所以它的双击含义可以在 **设置 → 常规 → 双击左侧空白条** 里选：

- **全选**（默认，与之前一致）
- **返回上一级** —— 和 `Alt+↑` 同一条路径：进历史、跳转后选中刚离开的文件夹；已在根目录则无事发生

### 8. 快捷键

| 动作 | 默认快捷键 |
|---|---|
| 撤销 | `Ctrl+Z` |
| 粘贴并改名 | `Ctrl+Shift+V` |
| 复制路径 | `Ctrl+Shift+C` |
| 复制名称 | `Ctrl+Alt+C` |
| 在文件管理器中打开 | `Ctrl+Shift+E` |
| 按住展开位置栏 | `Ctrl+Shift+B` |

全部动作都可以在 **设置 → 快捷键** 中重新绑定或清除。

### 9. 自动收缩位置栏

**设置 → 常规 → 自动收缩位置栏** 勾选后，鼠标不在左侧位置栏上时，位置栏自动收缩到约一个字符宽：
忽略所有图标和层级缩进，只显示项目文本的首字；鼠标移入时立即展开到上次记忆的宽度，移出后延迟再收缩；悬停在最左侧活动栏按钮下方的空白区域时同样会展开。

- 收缩延迟可在该设置项下方调整（毫秒，范围 0–2000，默认 500）
- 宽度仍可拖动右边界修改并记忆；收缩态下拖拽手柄不可用
- 按住快捷键（默认 `Ctrl+Shift+B`，可在 **设置 → 快捷键** 中改绑，支持组合键）可临时展开位置栏；松开后按延迟重新收缩
- 未勾选时保持原有行为

## 其他改动

- **打开带安全警告的脚本/程序不再卡死**：警告窗口现在显示在主窗口前方，界面保持响应。
- **窗口交互**：缩放窗口时显示纯背景，缩放/拖动期间暂停重排与缩略图更新；修复跨屏拖动时窗口自动放大、唤回后的透明缺口/黑块，以及松手后仍卡在缩放状态。
- **渲染**：只保留软件光栅化（无 GL 加速）；关闭无障碍树，屏幕阅读器 / 语音访问 / UI 自动化工具读不到界面。

## 与原版的区别

- **只增不减**：原版的所有功能（多标签、分屏、工作区、收藏夹、虚拟滚动、缩略图、压缩包、属性面板等）全部保留，
  Manbo 是在其之上叠加，没有替换也没有移除任何入口。
- **改动的默认行为**：拖到文件夹上默认执行「移动」而不是弹菜单（`Ctrl+Shift` 拖仍可弹出菜单）；`Ctrl+Z` 从「恢复上次删除」升级为完整撤销；`Ctrl+V` 粘贴遇到同名项目时自动改名而不是弹冲突窗口（拖动、拖入和解压仍按原规则弹窗）。撤销与「粘贴并改名」的快捷键可在设置中改绑。

改动明细见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

GNU General Public License v3.0 or later（与上游一致）。

Manbo 为自行编译的非官方版本，与上游项目无官方关联。

[↑ 回到顶部](#top) ｜ [English](#english)

---

<a name="english"></a>

## Introduction

Manbo is a fork of the [GlitchAwakened/Favnyr](https://github.com/GlitchAwakened/Favnyr)
repository — a portable Windows file browser written in Rust + Slint, based on upstream
Favnyr v0.3.6 and not affiliated with the upstream project. Everything the original does is still
here; Manbo mainly adds **text editing, path navigation, and a configurable group order**.

Windows x86_64, single portable executable: no installer, no admin rights, no network access.

**Download**: [latest release](https://github.com/Harold-Luxy/Favnyr_txt_edt/releases/latest)
(`Manbo-v0.4.0-windows-x86_64.exe`, run it directly).

## What Manbo adds to upstream

None of the following exists in **Favnyr v0.3.6**; each one is Manbo's own work. No upstream
feature was removed or renamed.

### 1. Text editor view

Right-click a `.txt` / `.md` file → **"Open in editor view"**, and edit it right there instead of
handing it to an external editor.

<img width="2564" height="1503" alt="editor" src="https://github.com/user-attachments/assets/a7d92b83-778f-4311-8689-b3d1127418cc" />

### 2. Group by type, in an order you choose

The list can group entries by type (folders / applications / archives / images / videos / audio /
documents / configuration / unclassified), with 16 px of space and a hairline at each section start.
The order is yours to set: **Settings → Type group order** lists the sections top to bottom, and you
can add, delete, move a row up or down.

- A rule may add a whole category (`Folder`, `Images`) or a specific extension (`md`, `pdf`)
- One rule can bundle several extensions: `doc,docx`
- Only active while the view is grouping by type; the other grouping modes are untouched

### 3. Path sidebar

A new sidebar column shows where the active view sits: the ancestor chain from the drive root, the
current folder, its subfolders, and its siblings.

```
┃ 💾 C:\
┃ 📁 Users
┃ 📁 xinyun.lu
● 📁 Documents        ← current
    📁 projects        ← subfolders
  📁 Downloads         ← siblings
```

Click to navigate, double-click to open on the other side. Only drives and folders are listed, never
hidden ones; a network path shows the trail without reading the share (which would block the UI).

### 4. Drag onto a folder = move

| Gesture | Action |
|---|---|
| Plain left-drag onto a folder | **Move** |
| `Ctrl` + drag | **Copy** |
| `Ctrl+Shift` + drag | The "Move / Copy / Link" menu (the only route to Link) |

### 5. Paste conflicts rename automatically

`Ctrl+V` no longer shows the conflict prompt when a pasted item would collide with an existing name: it
is renamed to `name - Copy - YYYYMMDD-HHMMSS-mmm.ext` (no extension on folders). A new **"Paste and
rename"** action (default `Ctrl+Shift+V`, rebindable in **Settings → Shortcuts**) asks for a name for
every pasted item first, even when the name is free. Drag-and-drop, drag-ins from Explorer and archive
extraction still show the old conflict prompt.

### 6. Undo (`Ctrl+Z`)

Takes back the last file operation, 20 steps deep, one press per step.

| Operation | Undone by |
|---|---|
| Rename | Renaming back |
| Move (cut / drag / across views) | Moving back |
| Copy | Deleting the copy (it goes to the Recycle Bin) |
| Delete to the Recycle Bin | Restoring from the Recycle Bin |
| New file / folder | Deleting it |

Two deliberate refusals: a **permanent delete** (network share, `Shift+Delete`) is never recorded,
because nothing could bring it back; a copy you have since **edited** is left alone, and a move whose
original path is now **taken** is skipped rather than overwritten. While the text editor has focus
`Ctrl+Z` does nothing — it will not delete a file from under a half-written note.

### 7. Double-click in the left gutter: configurable

That narrow strip left of the file names belongs to no entry, so its double-click can mean what you
want. **Settings → General → Double-click in the left gutter**:

- **Select all** (default, as before)
- **Go up one level** — same path as `Alt+↑`: it records history and selects the folder you just
  left; at a drive root nothing happens

### 8. Shortcuts

| Action | Default |
|---|---|
| Undo | `Ctrl+Z` |
| Paste and rename | `Ctrl+Shift+V` |
| Copy path | `Ctrl+Shift+C` |
| Copy name | `Ctrl+Alt+C` |
| Show in file manager | `Ctrl+Shift+E` |
| Hold to expand sidebar | `Ctrl+Shift+B` |

Every action can be rebound or unassigned in **Settings → Shortcuts**.

### 9. Auto-collapsing sidebar

With **Settings → General → Auto-collapse sidebar** checked, the left sidebar shrinks to about one
character wide while the pointer is away: icons and indentation are hidden and only the first character
of each item is shown. Hovering expands it immediately to the remembered width; leaving collapses it
after a delay. Hovering the blank area below the activity-rail buttons also expands it.

- The collapse delay is set below the setting (ms, 0–2000, default 500)
- The expanded width can still be dragged and remembered; dragging is disabled while collapsed
- Holding the shortcut (default `Ctrl+Shift+B`, rebindable in **Settings → Shortcuts**, combinations supported) temporarily expands the sidebar; releasing collapses it again after the delay
- Unchecked, the previous behaviour is unchanged

## Other changes

- **No freeze when opening a script or program that triggers a security warning**: the warning now
  appears in front of the main window while the UI stays responsive.
- **Window interaction**: resizing shows a plain background, and resizing or dragging pauses relayout
  and thumbnail updates until release; fixed window growth on cross-monitor drags, transparent gaps
  or black patches after returning to the window, and the occasional stuck resize state.
- **Rendering**: software rasterizer only (no GL acceleration); the accessibility tree is off, so
  screen readers, voice access and UI automation tools cannot read the UI.

## Differences from upstream

- **Additions only**: every upstream feature (tabs, split views, workspaces, favorites, virtual
  scrolling, thumbnails, archives, the properties panel…) is still there. Manbo layers on top —
  nothing was replaced and no entry point was removed.
- **Changed default behaviours**: dragging onto a folder moves instead of asking (`Ctrl+Shift` + drag
  still opens the menu); `Ctrl+Z` is a full undo instead of "restore the last deleted item"; `Ctrl+V`
  pastes a name conflict under an automatic new name instead of showing the conflict prompt (drags,
  drag-ins and archive extraction still prompt). Undo and "Paste and rename" can be rebound in
  Settings.

Per-change detail is in [CHANGELOG.md](CHANGELOG.md).

## License

GNU General Public License v3.0 or later, same as upstream.

This is an unofficial build compiled locally; it is not affiliated with the upstream project.

[↑ Back to top](#top) ｜ [中文](#chinese)
