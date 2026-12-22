[首页](../README.zh-CN.md) · [English](#english)

# Windows 版本与下载

**[下载 Orga-0.9.18.exe](https://github.com/heynoodles/orga-desktop/releases/download/v0.9.18/Orga-0.9.18.exe)** · [发布说明与 SHA-256](https://github.com/heynoodles/orga-desktop/releases/tag/v0.9.18) · [所有版本](https://github.com/heynoodles/orga-desktop/releases)

1. 首个 Windows 公开测试版 0.9.18 的安装包未签名。
2. 在 **Assets** 下选择 `Orga-0.9.18.exe`。GitHub 自动生成的 Source code 压缩包只含此仓库的材料。
3. 在下载目录中打开 PowerShell，运行以下命令，将输出的 Hash 与发布说明中的 SHA-256 对照。如不一致，请停止安装。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Orga-0.9.18.exe'
```

更新前备份笔记和附件。已安装版本可在 Orga 菜单的「关于」中查看。

**使用说明**　Orga 目前免费提供。此仓库公开发布资料和反馈入口，应用源码另行维护。请分享本页链接。第三方组件的许可见[第三方声明](../THIRD_PARTY_NOTICES.md)及安装包附带的许可文件。

## English

**[Download Orga-0.9.18.exe](https://github.com/heynoodles/orga-desktop/releases/download/v0.9.18/Orga-0.9.18.exe)** · [Release notes and SHA-256](https://github.com/heynoodles/orga-desktop/releases/tag/v0.9.18) · [All releases](https://github.com/heynoodles/orga-desktop/releases)

The Windows installer for the first public beta is unsigned. Choose `Orga-0.9.18.exe` under **Assets**. GitHub source archives contain only the materials in this repository.

Run the PowerShell command above in your download folder. Compare the hash with the SHA-256 in the release notes. Stop if they differ. Back up notes and attachments before upgrading. Find the installed version under About.

Orga is currently free to use. This public repository contains release materials and feedback forms. The application source is maintained separately. Share the release link. For component licenses, see [third-party notices](../THIRD_PARTY_NOTICES.md) and the files included with the installer.
