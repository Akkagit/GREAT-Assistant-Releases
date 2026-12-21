# GREAT Assistant Desktop

GREAT Assistant Desktop 是面向 GNSS 数据处理的 Windows 桌面应用。你可以在本机运行 PPPFLT 实验，查看定位结果，结合文献、实验日志和源码分析问题。

**[下载 Windows x64 安装包（v0.4.1 预发布版）](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/download/v0.4.1/GREAT-Assistant-Setup-0.4.1-x64.exe)** · [SHA-256 校验文件](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/download/v0.4.1/SHA256SUMS.txt) · [版本说明](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/tag/v0.4.1) · [全部版本](https://github.com/Akkagit/GREAT-Assistant-Releases/releases) · [GREAT Assistant 网页版](https://great-assistant.com)

## v0.4.1 更新

- **文献问答**　直接连接本机 Zotero，跨页选择条目，按题录和摘要提问。识别到 Zotero 账号后，可在本机继续已完成的对话。需要检索 PDF 正文时，请先将文献导入本机库。
- **模型选择**　在「连接中心 → 个人 API 模型」保存多组配置，供本机文献库、直连 Zotero 和科研分析使用。也可选用 GREAT 服务提供的云端模型，按需切换快速或深入模式。
- **科研分析**　登录后默认进入科研分析。可按目录选择项目源码，与实验结果和文献一起分析。默认发送符号摘要，源码正文需要另行勾选。
- **源码开发**　选择入口文件后，可让 Codex 在授权目录内只读查找相关代码，逐批核对要发送的片段。还可开启「GREAT 联合分析」核对实验和文献证据。直连需要另装 Windows x64 原生 Codex CLI 0.155.1 并登录 ChatGPT。
- **账号与隐私**　服务开放注册时，可从登录页创建账号。登录前可离线阅读隐私政策，登录后点击版本号可查看政策和反馈入口。

个人 API 密钥由 Windows 加密保存在本机。测试连接和提问会访问所填的服务地址，可能产生费用。发送前请核对接收方和资料范围。云端模型、共享技能和外部检索取决于 GREAT 服务配置。开启外部检索时，系统会使用问题的前 70 个字符提取检索词，请勿包含敏感信息。

## 安装与使用

1. 下载上方的 `.exe` 文件。GitHub 自动生成的两个 Source code 压缩包只包含本仓库的发布说明。
2. 核对文件的 SHA-256 后运行安装向导。v0.4.1 尚未使用 Windows 代码签名证书，系统可能提示发布者未知。升级前请退出旧版并备份重要资料。
3. 从开始菜单打开 **GREAT Assistant Desktop**，联网登录 GREAT 账号。
4. 在「实验工作台 → 结果预览」按 **Ctrl+O** 打开已有的 FLT 文件。如需运行解算，在「实验工作台 → 运行环境」中配置 GREAT_PVT、XML 模板和所需数据。

安装包内置 Electron 和 Python，安装过程无需联网。GREAT 解算器和科研数据需另行准备。

## 文件校验

在安装包所在文件夹中打开 PowerShell，运行以下命令，将结果与同一版本的 `SHA256SUMS.txt` 逐位比对。如果不一致，请勿运行该文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\GREAT-Assistant-Setup-0.4.1-x64.exe
```

## 本机数据与问题反馈

配置和本机资料保存在 `%LOCALAPPDATA%\GREAT Assistant Desktop`。常规卸载会保留该目录。同一 Windows 用户下的不同 GREAT 账号可以访问本机文献和实验记录，科研对话和源码任务按 GREAT 账号分别保存。共用电脑建议使用独立的 Windows 用户。

遇到问题可在 [Issues](https://github.com/Akkagit/GREAT-Assistant-Releases/issues) 提交软件版本、Windows 版本和复现步骤。反馈内容公开可见，请先移除账号凭据、未公开的观测数据和文献原文。
