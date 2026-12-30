# 拾萤 Luciole

拾萤（Luciole）是一款免费发布的桌面应用，面向 Windows 10/11 64 位（x64），用于在本地离线撰写 Markdown 笔记、整理阅读摘录、管理便笺与安排日程。

Luciole is a free desktop application for Windows 10/11 (x64) built for offline Markdown note-taking, reading excerpts, sticky notes, and scheduling. No account is required, and there are no background update checks.

- **官网（产品介绍与最新入口）**：[https://myluciole.org/](https://myluciole.org/)
- **最新正式版下载（自动指向当前最新版）**：[GitHub Releases / Latest](https://github.com/keewj/Luciole/releases/latest)
- **全部发行版本与历史说明**：[GitHub Releases](https://github.com/keewj/Luciole/releases)
- **公开仓库**：[https://github.com/keewj/Luciole](https://github.com/keewj/Luciole)

## 唯一正式安装器与校验信息

请前往 [最新正式 Release 页面（Latest）](https://github.com/keewj/Luciole/releases/latest) 的 **Assets** 中，仅下载对应版本的以下 3 个公开附件（无需登录 GitHub；具体文件字节数与 SHA-256 以当次 Release 说明及 `SHA256SUMS.txt` 为准）：

| 文件名 | 说明 |
|---|---|
| `Luciole-<版本号>-setup-x64.exe` | 唯一正式安装器（Windows x64） |
| `SHA256SUMS.txt` | 当次发布的安装器 SHA-256 校验清单 |
| `THIRD-PARTY-NOTICES.txt` | 字体及第三方开源组件许可全文 |

> **重要提醒**：请**忽略** GitHub 自动生成的 `Source code (zip)` 和 `Source code (tar.gz)`。这两个压缩包仅包含本公开说明仓库的文档，**不含客户端源码，也无法用于安装或运行拾萤**。

### 安装前校验与安全说明

下载后请先核对文件大小，并在下载目录使用 PowerShell 运行（将文件名替换为当次下载的安装包名称）：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Luciole-<版本号>-setup-x64.exe'
```

将输出的 `Hash` 与对应 Release 说明及 `SHA256SUMS.txt` 逐位比对（忽略大小写）。安装器和主程序未做商业代码签名，Windows 首次运行时可能出现 SmartScreen「未知发布者」提示。请在保留系统防护的前提下核对来源与摘要，自主决定是否运行；**切勿关闭系统防护、添加杀毒白名单或安装测试证书**。

## 核心特性

- 面向日常记录的四种协作形态：便笺、桌面悬浮卡片、结构化长笔记与按周期推进的日记。
- 8 套校准色板（4 浅 + 4 暗）与界面/正文独立字体及自定义配色。
- 日程四视图（列表 / 日历 / 周计划 / 甘特图）与工时 / 任务双抽屉。
- 笔记平铺纸面编辑器、局部关系图谱、卡片板、双栏对照、2 栏便笺与互动教程。
- 免费、纯离线可用，普通 Markdown 文件可随时使用外部编辑器读写，支持 `.firefly` 文件关联，零账号依赖、零后台联网查更。

## 文档导航

- [安装、更新与资料恢复](GUIDE.md)
- [软件使用许可](TERMS.md)
- [第三方许可与通知](NOTICES.md)
- [隐私与资料处理](PRIVACY.md)
- [私密报告安全问题](SECURITY.md)
- [公开反馈模板与说明](FEEDBACK.md)

## 反馈与安全报告

- **公开问题或建议**：前往 [GitHub Issues](https://github.com/keewj/Luciole/issues) 提交，提交内容全网公开，请先脱敏。
- **普通或非公开留言**：前往 [官网留言](https://myluciole.org/#feedback)（无需 GitHub 账号）。
- **安全漏洞**：请通过 [GitHub 私密漏洞报告](https://github.com/keewj/Luciole/security/advisories/new) 提交，严禁在公开 Issue 披露漏洞细节。

本仓库仅存放成品发行文档与公开说明，不托管客户端源代码。
