[首页](../README.md) · [English](#english)

# Windows 版本与下载

**[打开 GitHub Releases](https://github.com/heynoodles/orga-desktop/releases)**

1. 展开目标版本的 **Assets**。阅读适用系统、已知问题和签名说明。预发布版本标有 **Pre-release**。
2. 选择发布者提供的 Windows 安装包。若同一版提供 EXE 和 MSI，选择一种即可。GitHub 自动生成的 Source code 压缩包只含此仓库的材料。
3. 如发布说明提供 SHA-256，在下载目录中运行以下 PowerShell 命令。将示例文件名替换为真实名称。若结果不同，请停止安装。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Orga-EXAMPLE.exe'
```

更新前备份笔记和附件。已安装版本可在 Orga 菜单的「关于」中查看。

**使用说明**　Orga 目前免费提供。此仓库公开发布资料和反馈入口，应用源码另行维护。请分享本页链接。第三方组件的许可见[第三方声明](../THIRD_PARTY_NOTICES.md)及安装包附带的许可文件。

## English

**[Open GitHub Releases](https://github.com/heynoodles/orga-desktop/releases)**

Expand **Assets** and review system requirements, known issues and signing information. Choose one Windows installer if both EXE and MSI are available. GitHub's automatic source archives contain only this distribution repository.

If the release lists a SHA-256 checksum, run the PowerShell command above from the download folder with the actual filename. Stop if the hashes differ. Back up notes and attachments before upgrading. Find the installed version under About.

Orga is currently free to use. This public repository contains release materials and feedback forms. The application source is maintained separately. Share the release link. For component licenses, see [third-party notices](../THIRD_PARTY_NOTICES.md) and the files included with the installer.
