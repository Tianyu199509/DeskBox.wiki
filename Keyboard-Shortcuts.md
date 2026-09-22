# Keyboard Shortcuts

**English** | [中文](#中文)

---

## English

All shortcuts are configurable in **Settings → Shortcuts & interaction**. Combinations that change Windows' own behavior (such as Win-key based ones) show an explicit warning before you enable them, and incomplete modifier taps never trigger.

### Show / hide all widgets (global)

| Action | Notes |
| --- | --- |
| Tray icon menu | Always available; also reaches settings and exit. |
| `F7` | Default global hotkey preset. |
| Double-tap `Ctrl` | Preset option. |
| `Alt+Space` | Preset option. |
| `Win+Space` | Preset option — affects Windows' input/keyboard layouts; warned before enabling. |
| Single `Win` tap | Preset option — uses the otherwise-idle single Win press; warned before enabling. |
| Custom combination | Free-form recording, including dedicated keys such as the Copilot key. |
| Double-click blank desktop area | Optional toggle. |

There is also **Quick Reveal**: it temporarily raises widgets above other windows without permanently changing their desktop-layer behavior, and keeps the first activating click.

### Search hotkey (global, independent)

The search popup has its own global hotkey (Alt+Space is one of the presets; assigning it to search excludes it from the show/hide list). See Settings for the live assignment.

### Inside widgets

| Action | Effect |
| --- | --- |
| `Ctrl+Tab` | Cycle through members of a widget group (cyclic). |
| Mouse wheel on a group title | Switch group members. |
| `Space` | Preview the selected file through a running [QuickLook](https://github.com/QL-Win/QuickLook) instance. |
| `Ctrl` + mouse wheel | Scale icon size inside a file widget or a stack popover. |
| Hold `Ctrl` while dragging a widget title | Move every eligible widget on the current display as one bounded group. |
| Drag a file over a group tab | Switch to that member after hovering. |
| Drop files on an application shortcut tile | Open the dropped files with that application. |
| Right-click | Native Windows Shell context menu near the pointer. |

### Hotkey self-healing (1.5.5+)

Windows can silently strip the low-level hooks behind global hotkeys — previously they stayed dead until a restart. A health watchdog now detects and re-registers them automatically. If a hotkey still fails to respond on 1.5.5 or later, please report it via the in-app feedback (a diagnostics package helps).

---

## 中文

所有快捷键均可在 **设置 → 快捷与交互** 中配置。会改变 Windows 自身行为的组合（如基于 Win 键的组合）在启用前会明确提示；修饰键组合与未完成的按键不会误触发。

### 显示 / 隐藏全部格子（全局）

| 操作 | 说明 |
| --- | --- |
| 托盘图标菜单 | 始终可用，也可进入设置和退出。 |
| `F7` | 默认全局热键预设。 |
| 双击 `Ctrl` | 预设选项。 |
| `Alt+Space` | 预设选项。 |
| `Win+Space` | 预设选项 —— 会影响 Windows 输入/键盘布局行为，启用前有提示。 |
| 单击一下 `Win` | 预设选项 —— 利用单独按下的 Win 键，启用前有提示。 |
| 自定义组合 | 自由录制，包括 Copilot 实体键等专用按键。 |
| 双击桌面空白处 | 可选开关。 |

另有**快捷唤起**：临时把格子显示到其他窗口上方，不永久改变其桌面层级，并保留用于第一次操作的点击。

### 搜索热键（全局，独立配置）

搜索弹窗有独立的全局热键（Alt+Space 是预设之一；配置给搜索后即不再用于显隐）。以设置页的实际配置为准。

### 格子内快捷键

| 操作 | 效果 |
| --- | --- |
| `Ctrl+Tab` | 在格子组内循环切换成员。 |
| 在组标题上滚动鼠标滚轮 | 切换组成员。 |
| `Space` 空格 | 通过运行中的 [QuickLook](https://github.com/QL-Win/QuickLook) 预览选中文件。 |
| `Ctrl` + 鼠标滚轮 | 在文件格子或叠放弹窗中缩放图标大小。 |
| 按住 `Ctrl` 拖动格子标题 | 将当前显示器上的可移动格子作为整体移动。 |
| 拖动文件悬停分组标签 | 悬停后切换到该成员。 |
| 把文件拖到应用快捷方式格子上 | 用该应用打开拖入的文件。 |
| 右键 | 在鼠标附近弹出原生 Windows 系统菜单。 |

### 热键自愈（1.5.5+）

Windows 可能静默摘除全局热键背后的低级钩子——此前只能重启恢复。现在有健康 watchdog 自动检测并重新注册。如果你在 1.5.5 或更新版本上仍遇到热键无响应，请通过应用内「反馈」提交（附诊断包更利于定位）。
