# Download and Install

**English** | [中文](#中文)

---

## English

### Download channels

| Channel | Notes |
| --- | --- |
| [GitHub Releases](https://github.com/Tianyu199509/DeskBox/releases) | Primary channel. Every release ships `DeskBox_Setup_<version>_x64.exe`, `DeskBox_Setup_<version>_arm64.exe`, and a matching `.sha256` sidecar per installer. |
| Microsoft Store | A Store version is published alongside the open-source releases; see the [website download page](https://deskbox.fun/download/) for the current listing. The Store version and the GitHub version share the same source. |
| [deskbox.fun](https://deskbox.fun) | Official website with download links and documentation. |

Installers are currently unsigned. Each release provides a `.sha256` file so you can verify the download before running it.

### Mirrors for mainland China

GitHub download speeds can be unreliable in mainland China. A common workaround is a community mirror proxy: prefix the release URL with the mirror host, for example:

```
https://gh-proxy.com/https://github.com/Tianyu199509/DeskBox/releases/download/v1.5.5/DeskBox_Setup_1.5.5_x64.exe
```

Mirror proxies are third-party community services — availability is not guaranteed by this project, and you should still verify the `.sha256` after downloading. The Microsoft Store and in-app update channels are alternatives that do not depend on GitHub.

### Which installer should I choose?

- **x64** — almost all Intel and AMD PCs.
- **ARM64** — native Windows on ARM devices (Snapdragon laptops, Surface Pro X).

Check **Settings → System → About → System type** if unsure. Both packages are Full Native AOT builds that bundle the matching private Windows App Runtime 2.4 and install offline.

### System requirements

- Windows 10 version 21H2 (build 19044) or later; Windows 11 22H2 or later for the full visual treatment.
- x64 or ARM64 processor matching the installer.
- Windows App Runtime 2.4 — included in all current installers; no separate .NET runtime is needed.

On Windows 10, unsupported materials, rounded corners, and some animations automatically fall back to compatible visuals.

### Install, update, uninstall

- **Install:** per-user by default (no admin elevation required). Overinstalling preserves app settings, widget configuration, and managed storage. Older administrator-level installations under Program Files are migrated automatically.
- **Update:** check for updates inside the app (with long-form release notes, retry, and a website fallback). The visible installer runs after DeskBox closes; upgrades reuse and lock the existing installation path instead of creating a second copy.
- **Uninstall:** you choose whether to keep or permanently remove application data. User files inside the managed storage path are **always** preserved. Permanent removal clears `%LocalAppData%\DeskBox`, `%LocalAppData%\DeskBox-Recovery`, temporary files, and DeskBox-owned registration data.

---

## 中文

### 下载渠道

| 渠道 | 说明 |
| --- | --- |
| [GitHub Releases](https://github.com/Tianyu199509/DeskBox/releases) | 主渠道。每个版本提供 `DeskBox_Setup_<版本>_x64.exe`、`DeskBox_Setup_<版本>_arm64.exe` 及对应的 `.sha256` 校验文件。 |
| Microsoft Store | 商店版与开源版同源发布，当前上架链接见[官网下载页](https://deskbox.fun/download/)。 |
| [deskbox.fun](https://deskbox.fun) | 官网，含下载入口与文档。 |

安装包当前未做数字签名。每个版本附带 `.sha256` 校验文件，建议运行前先校验。

### 中国大陆镜像加速

中国大陆直连 GitHub 下载可能较慢。常用做法是使用社区镜像代理：在 Release 链接前加上镜像域名前缀，例如：

```
https://gh-proxy.com/https://github.com/Tianyu199509/DeskBox/releases/download/v1.5.5/DeskBox_Setup_1.5.5_x64.exe
```

镜像代理为第三方社区服务，本项目不保证其可用性；下载后仍请核对 `.sha256`。Microsoft Store 和应用内更新是不依赖 GitHub 的替代渠道。

### 选哪个安装包？

- **x64** —— 几乎所有 Intel / AMD 电脑。
- **ARM64** —— 原生 Windows on ARM 设备（骁龙笔记本、Surface Pro X 等）。

不确定时查看「设置 → 系统 → 关于 → 系统类型」。两个安装包均为 Full Native AOT 构建，内置对应架构的 Windows App Runtime 2.4，支持离线安装。

### 系统要求

- Windows 10 21H2（build 19044）或更高；Windows 11 22H2 或更高可获得完整视觉效果。
- 与安装包架构匹配的 x64 或 ARM64 处理器。
- Windows App Runtime 2.4 —— 当前安装包均已内置，无需单独安装 .NET 运行时。

Windows 10 上不受支持的材质、圆角和部分动画会自动降级为兼容视觉效果。

### 安装、更新与卸载

- **安装：** 默认按当前用户安装（无需管理员权限）。覆盖安装会保留应用设置、格子配置和托管存储；早期安装在 Program Files 的管理员级版本会自动迁移。
- **更新：** 在应用内检查更新（支持完整版本说明、失败重试、跳转官网）。DeskBox 退出后运行可见的安装器；升级复用并锁定现有安装路径，不会产生第二份副本。
- **卸载：** 可选择保留或彻底删除应用数据；托管存储路径中的**用户文件始终保留**。彻底删除会清空 `%LocalAppData%\DeskBox`、`%LocalAppData%\DeskBox-Recovery`、临时文件及 DeskBox 的注册数据。
