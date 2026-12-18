# GREAT Assistant Desktop

GREAT Assistant Desktop 是面向 GNSS 数据处理的 Windows 桌面应用。你可以在本机配置和运行 PPPFLT 实验，查看定位结果，管理文献并从 Zotero 导入资料。

**[下载 Windows x64 安装包（v0.3.0 预发布版）](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/download/v0.3.0/GREAT-Assistant-Setup-0.3.0-x64.exe)** · [版本说明与校验文件](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/tag/v0.3.0) · [全部版本](https://github.com/Akkagit/GREAT-Assistant-Releases/releases) · [GREAT Assistant 网页版](https://great-assistant.com)

## 安装与使用

1. 下载上方的 `.exe` 文件。GitHub 自动生成的两个 Source code 压缩包只包含本仓库的发布说明。
2. 核对文件的 SHA-256 后运行安装向导。v0.3.0 尚未使用 Windows 代码签名证书，系统可能提示发布者未知。
3. 从开始菜单打开 **GREAT Assistant Desktop**，联网登录 GREAT 账号。
4. 按 **Ctrl+O** 打开已有的 FLT 文件。如需运行解算，在「实验工作台 → 运行环境」中配置 GREAT_PVT、XML 模板和所需数据。

安装包内置 Electron 和 Python，安装过程无需联网。GREAT 解算器和科研数据需另行准备。

## 文件校验

在安装包所在文件夹中打开 PowerShell，运行以下命令，将结果与同一版本的 `SHA256SUMS.txt` 逐位比对。如果不一致，请勿运行该文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\GREAT-Assistant-Setup-0.3.0-x64.exe
```

## 本机数据与问题反馈

配置和本机文献库保存在 `%LOCALAPPDATA%\GREAT Assistant Desktop`。常规卸载会保留该目录。使用同一 Windows 用户登录不同 GREAT 账号时，本机资料仍可见。共用电脑建议使用独立的 Windows 用户。

遇到问题可在 [Issues](https://github.com/Akkagit/GREAT-Assistant-Releases/issues) 提交软件版本、Windows 版本和复现步骤。反馈内容公开可见，请先移除账号凭据、未公开的观测数据和文献原文。
