# GREAT Assistant Desktop

GREAT Assistant Desktop 是面向 GNSS 数据处理的 Windows 桌面应用。你可以在本机运行 PPPFLT 实验，查看定位结果，结合文献、实验日志和源码分析问题。

**[下载 Windows x64 安装包（v0.4.0 预发布版）](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/download/v0.4.0/GREAT-Assistant-Setup-0.4.0-x64.exe)** · [SHA-256 校验文件](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/download/v0.4.0/SHA256SUMS.txt) · [版本说明](https://github.com/Akkagit/GREAT-Assistant-Releases/releases/tag/v0.4.0) · [全部版本](https://github.com/Akkagit/GREAT-Assistant-Releases/releases) · [GREAT Assistant 网页版](https://great-assistant.com)

## v0.4.0 更新

- **科研分析**　从实验工作台带入结果和日志，结合文献、源码片段或历史对话核对资料。可回查引用、导出 Markdown 报告，并将建议的实验参数带回工作台预览。
- **源码开发**　按文件和行号选择代码，预览要交给 Codex 的内容，核对修改建议和验证清单。应用只读源码。可以手动交接任务，或另装受支持的 Windows x64 原生 Codex CLI 0.155.1 并登录 ChatGPT。
- **连接中心**　管理共享技能、Zotero 授权和其他 MCP 服务。升级后，早期未绑定账号的 Zotero 授权需要重新确认。
- **文献问答**　按需开启联网搜索和学术搜索，在回答中分别查看原文、网页和论文引用。

云端分析、共享技能和外部检索需要对应的 GREAT 服务支持。发送资料前请核对预览内容。开启外部检索时，系统会使用问题的前 70 个字符提取检索词，请勿包含敏感信息。

## 安装与使用

1. 下载上方的 `.exe` 文件。GitHub 自动生成的两个 Source code 压缩包只包含本仓库的发布说明。
2. 核对文件的 SHA-256 后运行安装向导。v0.4.0 尚未使用 Windows 代码签名证书，系统可能提示发布者未知。升级前请退出旧版并备份重要资料。
3. 从开始菜单打开 **GREAT Assistant Desktop**，联网登录 GREAT 账号。
4. 在「实验工作台 → 结果预览」按 **Ctrl+O** 打开已有的 FLT 文件。如需运行解算，在「实验工作台 → 运行环境」中配置 GREAT_PVT、XML 模板和所需数据。

安装包内置 Electron 和 Python，安装过程无需联网。GREAT 解算器和科研数据需另行准备。

## 文件校验

在安装包所在文件夹中打开 PowerShell，运行以下命令，将结果与同一版本的 `SHA256SUMS.txt` 逐位比对。如果不一致，请勿运行该文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\GREAT-Assistant-Setup-0.4.0-x64.exe
```

## 本机数据与问题反馈

配置和本机资料保存在 `%LOCALAPPDATA%\GREAT Assistant Desktop`。常规卸载会保留该目录。同一 Windows 用户下的不同 GREAT 账号可以访问本机文献和实验记录，科研对话和源码任务按 GREAT 账号分别保存。共用电脑建议使用独立的 Windows 用户。

遇到问题可在 [Issues](https://github.com/Akkagit/GREAT-Assistant-Releases/issues) 提交软件版本、Windows 版本和复现步骤。反馈内容公开可见，请先移除账号凭据、未公开的观测数据和文献原文。
