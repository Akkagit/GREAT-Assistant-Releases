# GREAT Assistant Desktop

GREAT Assistant Desktop 是面向 GNSS 数据处理的 Windows 桌面应用。你可以在本机运行 PPPFLT 实验，查看定位结果，结合文献、实验日志和源码分析问题。

**[下载 Windows x64 安装包（v1.5.1）](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/download/v1.5.1/GREAT-Assistant-Setup-1.5.1-x64.exe)** · [SHA-256 校验文件](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/download/v1.5.1/SHA256SUMS.txt) · [版本说明](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/tag/v1.5.1) · [全部版本](https://github.com/Akkagit/GREAT-Assistant-Releases/releases) · [GREAT Assistant 网页版](https://great-assistant.com)

## v1.5.1 更新

- **启动检查**　普通安装版会在启动后自动检查新版。点击侧栏底部账号右侧的版本号，也可以随时手动检查。
- **提醒方式**　发现新版时可查看更新内容，选择「立即更新」「稍后提醒」或「跳过此版本」。稍后提醒会静默 24 小时。跳过后仍可手动检查和安装。
- **后台下载**　下载期间可以继续工作，进度显示在账号旁。安装前会核验发布清单签名和安装包摘要。解算或编译过程中不会退出安装，任务完成后仍需本人确认。
- **微软商店版**　点击版本号可打开 Microsoft Store 产品页，自动更新遵循商店设置。

**从 v1.5.0 或更早的普通版升级**　请先保存工作、退出软件，手动下载并覆盖安装一次。从 v1.5.1 起可以在应用内获取后续更新。微软商店用户请通过商店升级。

个人 API 密钥由 Windows 加密保存在本机。测试连接和提问会访问所填的服务地址，可能产生费用。发送前请核对接收方和资料范围。云端模型、共享技能和外部检索取决于 GREAT 服务配置。开启外部检索时，请勿在检索词中包含敏感信息。

## 安装与使用

1. 下载上方的 `.exe` 文件。GitHub 自动生成的两个 Source code 压缩包只包含本仓库的发布说明和隐私政策。
2. 核对文件的 SHA-256 后运行安装向导。v1.5.1 尚未使用 Windows 代码签名证书，系统可能提示发布者未知。升级前请退出旧版并备份重要资料。
3. 从开始菜单打开 **GREAT Assistant Desktop**，联网登录 GREAT 账号。
4. 在「实验工作台 → 结果预览」按 **Ctrl+O** 打开已有的 FLT 文件。如需运行解算，在「实验工作台 → 运行环境」中配置 GREAT_PVT、XML 模板和所需数据。

安装包内置 Electron 和 Python，安装过程无需联网。GREAT 解算器和科研数据需另行准备。

## 文件校验

在安装包所在文件夹中打开 PowerShell，运行以下命令，将结果与同一版本的 `SHA256SUMS.txt` 逐位比对。如果不一致，请勿运行该文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\GREAT-Assistant-Setup-1.5.1-x64.exe
```

## 本机数据与问题反馈

[查看隐私政策](PRIVACY.md)，了解注册短信、研究资料和第三方服务的处理方式。

配置和本机资料保存在 `%LOCALAPPDATA%\GREAT Assistant Desktop`。常规卸载会保留该目录。同一 Windows 用户下的不同 GREAT 账号可以访问本机文献和实验记录，科研对话和源码任务按 GREAT 账号分别保存。共用电脑建议使用独立的 Windows 用户。

遇到问题可在 [Issues](https://github.com/Akkagit/GREAT-Assistant-Releases/issues) 提交软件版本、Windows 版本和复现步骤。反馈内容公开可见，请先移除账号凭据、未公开的观测数据和文献原文。
