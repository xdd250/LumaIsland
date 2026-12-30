# 灵动岛 · Luma for Windows

为 Windows 桌面设计的小胶囊，可控制音乐、设置计时器、查看电脑性能、网络状态和摄像头或麦克风使用提示。

**[下载最新版安装包](https://github.com/xdd250/LumaIsland/releases/latest/download/LumaIsland-Setup.exe)**　·　[查看更新说明与校验值](https://github.com/xdd250/LumaIsland/releases/latest)

**单击展开　·　中键打开 18 个工具　·　右键设置　·　Ctrl + K 查找**

[QQ 与微信消息示例](https://github.com/user-attachments/assets/651b0fe3-82e4-4469-a87c-053fb1853581)　·　[六个新工具图解](https://github.com/user-attachments/assets/5ef52465-ab79-4442-bc40-a410a2cbfad1)　·　[安装说明](#安装)

![灵动岛 2.10.0 全功能总览，包含胶囊状态、主要面板、18 个工具、提醒和设置](https://github.com/user-attachments/assets/4deb3eb9-c755-4cb2-97ce-1d525527d9c4)

想在胶囊上看到 QQ 或微信消息，右键打开「QQ 与微信消息」，按需开启。可选仅显示应用、发件人或消息预览，点击新消息就能打开对应应用。提醒依赖 Windows 系统通知，安装后默认关闭。

## 安装

支持 Windows 10 2004 及以上版本和 Windows 11，限 x64。下载安装只需要 **LumaIsland-Setup.exe**，无需登录 GitHub。安装器包含 .NET 桌面运行时，可自选安装目录和桌面快捷方式。

已有旧版时，请先从托盘退出灵动岛，再运行新版安装包。手动更新时，安装程序会识别原目录。

## 软件更新

从 2.9.1 起，安装版会在启动后检查 GitHub，连接失败时尝试备用站。发现新版后点「立即更新」即可下载、校验并在原目录升级。右键胶囊，打开「软件更新」，可以手动检查、暂停或继续下载、跳过某个版本，也可关闭自动检查。

2.9.0 只能通过原下载站检查更新。若连接失败，或使用 2.8.0 及更早版本，请先手动安装一次新版。

## 文件校验

安装包没有 Windows Authenticode 发布者证书，Windows 可能提示发布者未知。请使用上方官方发布链接，核对版本说明里的 SHA-256。校验失败时请停止安装。

每次发布还包含供软件验证的签名清单 `LumaIsland-update.json` 和校验文件 `SHA256SUMS.txt`。普通用户无需单独下载。

本仓库用于发布安装包、版本说明和校验文件。GitHub 自动生成的 Source code 压缩包只包含仓库中的说明文件。
