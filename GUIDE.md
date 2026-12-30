# 安装、更新与资料恢复

本文说明拾萤（Luciole）正式版（Windows 10/11 64 位，x64）的下载校验、安装启动、备份与故障恢复原则。

## 先备份，再安装或更新

笔记、附件和日程数据属于你本人。即使拾萤以普通 Markdown 为核心格式、支持纯离线使用，在安装新版本或变更环境前，仍建议保留独立备份：

1. 退出正在运行的拾萤，确认所有写入已完成。
2. 将当前资料库文件夹及其附件完整复制到独立位置（例如另一目录或外部存储），保留原件。
3. 使用另一份副本检查正文、附件、便笺与日程是否完整可读。
4. 前往 [最新正式 Release 页面](https://github.com/keewj/Luciole/releases/latest)（或 [全部发行版本](https://github.com/keewj/Luciole/releases)），确认目标仓库为 `keewj/Luciole` 且为最新正式版（非草稿、非预发布），仅下载当次发布的 3 件公开附件：
   - `Luciole-<版本号>-setup-x64.exe`（唯一正式安装器）
   - `SHA256SUMS.txt`（安装器 SHA-256 校验清单）
   - `THIRD-PARTY-NOTICES.txt`（字体及第三方开源组件许可全文）

请忽略 GitHub 自动生成的 `Source code (zip)` 和 `Source code (tar.gz)`，它们仅含公开说明文档，不含程序源码，也无法安装。

## 校验安装器与安全提示

安装器与主程序未做商业代码签名。SHA-256 摘要用于核对文件在传输过程中是否完整未被篡改，不能替代商业代码签名证书的发布者身份校验。

1. 在文件属性中核对 `Luciole-<版本号>-setup-x64.exe` 的字节数是否与当次 Release 说明完全一致。
2. 在下载目录打开 PowerShell，运行（将文件名替换为当次下载的安装包名称）：

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\Luciole-<版本号>-setup-x64.exe'
   ```

3. 逐位比对输出 `Hash` 与当次 Release 页面及 `SHA256SUMS.txt` 中的同名行（忽略大小写）。

若文件名、安装器数量、字节数或摘要任一不符，请立即停止安装。首次运行时，Windows SmartScreen 可能提示未知发布者。请在**保留系统防护**的前提下核对下载来源与摘要，自主决定是否继续运行；有疑虑请取消。**切勿关闭系统防护、添加杀毒白名单或安装测试证书。**

## 安装与首次使用

1. 运行已校验的 `Luciole-<版本号>-setup-x64.exe`，按向导完成安装。
2. 启动拾萤，确认版本信息与所下载 Release 一致，并在「设置 → 常规与资料库」中查看资料库配置与底部许可声明。
3. 拾萤支持 `.firefly` 文件关联，且普通 Markdown 文件可随时使用外部编辑器读写。首次使用建议先用临时测试文档做一次保存、退出、重开确认。

## 更新与偏好保留

- 拾萤不会在后台自动联网检查更新或静默下载安装包，所有更新均由你自行前往 [GitHub Releases / Latest](https://github.com/keewj/Luciole/releases/latest) 或官网 [https://myluciole.org/](https://myluciole.org/) 手动下载并核对摘要后安装。
- 升级过程会保留既有用户的偏好设置与本地资料库。
- 日后手动升级前，请先阅读对应正式版的 Release 说明并做好资料库备份。

## 卸载与重装

先完成资料库备份并退出程序，再在 Windows「已安装的应用」中找到拾萤（Luciole）进行卸载。如需重新安装，请重新核对官方 Release 页面提供的安装器与 SHA-256 摘要，并先用备份副本确认资料可读。重装程序本身无法找回已被删除或覆盖的文件。

## 保存失败或异常时

请立即停止编辑与重复安装，先将当前资料库原样另存为一份独立副本，保留两个时间点的数据，不要直接拿唯一原件反复试错。如需反馈，请将脱敏后的现象提交至 [GitHub Issues](https://github.com/keewj/Luciole/issues)（全网公开）或 [官网留言](https://myluciole.org/#feedback)（非公开），切勿上传真实笔记、整库或包含个人信息的截图。
