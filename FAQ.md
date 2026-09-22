# FAQ

**English** | [中文](#中文)

---

## English

### Is DeskBox a Windows desktop replacement?

No. Explorer remains the desktop shell, and files remain normal files and folders. DeskBox adds independently managed widgets above the existing desktop. Uninstalling DeskBox never touches your files.

### Where does DeskBox store data?

- App settings and widget data: `%LocalAppData%\DeskBox\data`
- Managed storage for new users: a fixed non-system drive with enough free space when available (for example `D:\DeskBox\username`); otherwise `%UserProfile%\DeskBox`

Both locations can be backed up from DeskBox settings, and since 1.5.5 also to your own WebDAV server (see [Privacy and Data](wiki/Privacy-and-Data)).

### Which installer should I choose?

Choose x64 for almost all Intel and AMD Windows PCs, ARM64 for native Windows on ARM devices such as Snapdragon PCs. Check **Settings → System → About → System type** if unsure. See [Download and Install](wiki/Download-and-Install).

### Why could the installer need the internet?

Legacy direct installers (1.4.7 and earlier) download a missing Windows App Runtime. Starting with 1.4.8, the standard x64 and ARM64 Full installers bundle the matching private runtime and install offline; Native AOT needs no separate .NET runtime.

### Is DeskBox free? Is it really open source?

Yes — free of charge, GPL-3.0-only, and the Store version is built from the same source. DeskBox does not require an account.

### Does disabling a feature widget remove its data?

No. Disabling a feature closes its UI and releases runtime resources, while its saved configuration remains available for the next time you enable it.

### Which languages are supported?

English, Simplified Chinese, Traditional Chinese, Japanese, German, Brazilian Portuguese, Hindi, Spanish, French, Arabic, Bengali, and Russian. All twelve share the same resource-key coverage.

### How do I report a bug?

Use the in-app **Feedback** entry — it can attach a privacy-filtered diagnostics package automatically, which is the fastest path to a fix. Plain reports are welcome on [GitHub Issues](https://github.com/Tianyu199509/DeskBox/issues); feature ideas and questions fit [Discussions](https://github.com/Tianyu199509/DeskBox/discussions).

### Can I contribute code?

External pull requests are not merged at this stage — the reasons and the long-term plan are explained in [CONTRIBUTING.md](https://github.com/Tianyu199509/DeskBox/blob/main/CONTRIBUTING.md). Issues, discussions, localization feedback, and UI/UX ideas are all welcome.

---

## 中文

### DeskBox 会替换 Windows 桌面吗？

不会。资源管理器仍是桌面外壳，文件也始终是普通文件和文件夹。DeskBox 只是在现有桌面上增加独立管理的格子；卸载 DeskBox 也不会动你的文件。

### DeskBox 的数据存在哪里？

- 应用设置与格子数据：`%LocalAppData%\DeskBox\data`
- 新用户的托管存储：有足够空间的固定非系统盘（如 `D:\DeskBox\用户名`）；没有则用 `%UserProfile%\DeskBox`

两个位置都可以在设置中备份，1.5.5 起还支持备份到你自己的 WebDAV 服务器（见[隐私与数据](wiki/Privacy-and-Data)）。

### 选哪个安装包？

Intel / AMD 电脑基本都选 x64；骁龙等 Windows on ARM 设备选 ARM64。不确定时查看「设置 → 系统 → 关于 → 系统类型」。详见[下载与安装](wiki/Download-and-Install)。

### 为什么安装器会联网？

1.4.7 及更早的直发安装器会在缺少 Windows App Runtime 时联网下载。1.4.8 起标准 x64 / ARM64 Full 安装包已内置匹配运行时，可离线安装；Native AOT 版本无需单独的 .NET 运行时。

### DeskBox 是免费的吗？真开源吗？

是——免费使用，GPL-3.0-only 开源，商店版与开源版同源。DeskBox 不需要注册账号。

### 禁用某个功能格子会删除数据吗？

不会。禁用只关闭其界面并释放运行时资源，已保存的配置原样保留，下次启用即可恢复。

### 支持哪些语言？

简体中文、繁体中文、英文、日文、德文、巴西葡萄牙文、印地文、西班牙文、法文、阿拉伯文、孟加拉文、俄文，共 12 种，且资源覆盖一致。

### 怎么反馈 Bug？

优先使用应用内「反馈」入口——可自动附带脱敏后的诊断包，是修复最快的路径。纯文字反馈欢迎发到 [GitHub Issues](https://github.com/Tianyu199509/DeskBox/issues)；功能想法与提问适合 [Discussions](https://github.com/Tianyu199509/DeskBox/discussions)。

### 可以贡献代码吗？

现阶段暂不合并外部 Pull Request，原因与后续计划见 [CONTRIBUTING.md](https://github.com/Tianyu199509/DeskBox/blob/main/CONTRIBUTING.md)。Issue、讨论、翻译反馈和 UI/UX 建议都非常欢迎。
