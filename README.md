# 拾萤 Luciole

拾萤（Luciole）是一款免费发布的桌面应用，面向 Windows 10/11 64 位（x64），用于在本地离线撰写 Markdown 笔记、整理阅读摘录、管理便笺与安排日程。

Luciole is a free desktop application for Windows 10/11 (x64) built for offline Markdown note-taking, reading excerpts, sticky notes, and scheduling. No account is required, and there are no background update checks.

- **当前正式版**：`0.3.0`（GitHub 标签 `v0.3.0`，正式 Release / Latest）
- **官方下载页**：[Releases / v0.3.0](https://github.com/keewj/Luciole/releases/tag/v0.3.0)（亦可通过 [Latest](https://github.com/keewj/Luciole/releases/latest) 访问）
- **官网**：[https://myluciole.org/](https://myluciole.org/)
- **公开仓库**：[https://github.com/keewj/Luciole](https://github.com/keewj/Luciole)

## 唯一正式安装器与校验信息

请在 `v0.3.0` 正式 Release 页面的 **Assets** 中下载以下 3 个公开附件，无需登录 GitHub：

| 文件名 | 说明 | 大小（字节） | SHA-256 |
|---|---|---:|---|
| `Luciole-0.3.0-setup-x64.exe` | 唯一正式安装器（Windows x64） | `169424483` | `312c15ec39400a70d75ae95751a764dda6eecc6bee76c06fc4f59a388e4a6098` |
| `SHA256SUMS.txt` | 安装器 SHA-256 校验清单 | `95` | `515d9827e37b7f1dcbacfd46bf8cfd6aea96b53097f7a95a7ac78838fcc6817a` |
| `THIRD-PARTY-NOTICES.txt` | 字体及第三方开源组件许可全文 | `56857` | `461e21fa839cc97a17a0f44d76c75daa57f8b46946ff333da0d14cddfb0d80de` |

> **重要提醒**：请**忽略** GitHub 自动生成的 `Source code (zip)` 和 `Source code (tar.gz)`。这两个压缩包仅包含本公开说明仓库的文档，**不含客户端源码，也无法用于安装或运行拾萤**。

### 安装前校验与安全说明

下载后请先核对文件大小，并在下载目录使用 PowerShell 运行：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Luciole-0.3.0-setup-x64.exe'
```

将输出的 `Hash` 与上表及 `SHA256SUMS.txt` 逐位比对（忽略大小写）。安装器和主程序未做商业代码签名，Windows 首次运行时可能出现 SmartScreen「未知发布者」提示。请在保留系统防护的前提下核对来源与摘要，自主决定是否运行；**切勿关闭系统防护、添加杀毒白名单或安装测试证书**。

## 0.3.0 正式版要点

- 全新视觉与 4 张高分辨率水彩/水墨插画（日程晨雾湖景与松林夜雾萤火、笔记侧栏芦苇与标题远山）。
- 8 套校准色板（4 浅 + 4 暗，新配置默认暗色升级为「松林夜雾」，保留既有用户偏好），设置页提供 8 套缩略窗口卡片与 7 位 Hex 自定义色栏。
- 日程四视图（列表 / 日历 / 周计划 / 甘特图）与工时 / 任务双抽屉重构。
- 笔记全站平铺纸面编辑器、关系图谱、卡片板、双栏对照、2 栏便笺与互动教程统一打磨。
- 免费、纯离线可用，普通 Markdown 可随时使用外部编辑器读写，支持 `.firefly` 文件关联，零账号依赖、零后台联网查更。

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
