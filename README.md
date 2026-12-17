<p align="center"><img src="assets/orga.png" width="64" alt="Orga"></p>
<h1 align="center">Orga</h1>
<p align="center"><strong>A Friendly Org-mode Editor</strong></p>
<p align="center">Windows · 本地 .org 文件 · 跨文件 Agenda · 无需安装 Emacs · 目前免费</p>

**简体中文** · [English](README.en.md)　｜　[版本与下载](https://github.com/heynoodles/orga-desktop/releases) · [快速开始](docs/start.md) · [示例文件](examples/day.zh-CN.org) · [Org 兼容性](docs/compatibility.md) · [反馈](https://github.com/heynoodles/orga-desktop/issues/new/choose)

**[下载 Orga 0.9.18 测试版（Windows EXE）](https://github.com/heynoodles/orga-desktop/releases/download/v0.9.18/Orga-0.9.18.exe)** · [发布说明与 SHA-256](https://github.com/heynoodles/orga-desktop/releases/tag/v0.9.18)

![本周回顾中的番茄钟和斜杠命令补全](assets/weekly-review-zh.png)

## 技术实现

Orga 用 **Kotlin** 编写，桌面界面基于 **Compose Multiplatform**，运行在 JVM 上。

我为 Org 文件写了专门的编辑器。它解析标题、列表、表格和行内标记，让你在编辑时就能折叠大纲、对齐表格、查看图片。笔记仍以纯文本保存在本地 `.org` 文件里，图片通过标准的 `file:` 链接引用。

### 性能实测 · 0.9.18

| 操作 | 测试规模 | 耗时 |
| --- | --- | ---: |
| 编辑节点正文（引擎 P95） | 3,000 个节点 | 4.25 ms |
| 保存整个文档 | 3,000 个节点 | 80 ms |
| Agenda 首次汇总 | 100 个文件，共 3,000 条任务 | 342 ms |

Windows 11 · Ryzen 9 8945HX · 64 GB · Java 17。模拟笔记实测，取多轮中位数，不含界面绘制。

## 熟悉的 Org 工作流

| 功能 | 在 Orga 里 |
| --- | --- |
| 大纲 | `Tab` / `Shift+Tab` 折叠与展开，调整层级、移动和归档子树，Checkbox 与进度统计 |
| 任务 | Norang 六状态，`SCHEDULED`、`DEADLINE`、重复任务、`CLOSED`、`LOGBOOK` |
| Agenda | 跨文件查看逾期、近期和等待中的任务，直接改状态或跳回原节点 |
| Capture / Refile | 全局快捷键捕获到 Inbox，按默认路径或手动选择目标，跨文件移动子树 |
| 表格 | 中英文混排自动对齐，按 `Tab` 换格、在末格续行。可开启首列自动编号，用 `/color` 让同一列的相同值显示同色 |
| 编辑与查找 | 全文搜索、标签、模板、笔记与标题链接、代码块高亮、可选 Vim 模式、多标签页、禅模式、本地历史版本、PDF 导出 |

**已有 Org 文件？** Orga 使用固定任务状态，不读取文件内的 `#+TODO` 自定义序列。建议先用副本[核对保存差异](docs/compatibility.md)。

## Orga 的日常操作

### 安排时间、标记地点、启动番茄钟

写周计划时，输入 `/` 就能看到可用命令，接着输入 `sch` 就能找到 `/scheduled`。比如，在「每周技术分享」这条任务下输入 `/scheduled tomorrow 13:00 +1w`，首次分享就定在明天下午一点，之后每周重复。

再输入 `/place 2号楼301`，会议室就会显示在任务标题下方。出发前看一眼 Agenda，时间和地点都在，省得再翻会议记录。

准备开始时，输入 `/pomo 25` 给这条任务加一个 25 分钟的番茄钟。在笔记或 Agenda 中都能启动。到了周末，在专注统计里就能看到每天完成的番茄数和累计投入时间。

### 截图随手贴，流程图还能接着画

**截图**　按 `Ctrl+V` 把截图贴到正文，直接调整显示大小。Orga 把图片存到文档旁的 `assets/` 目录，写入标准的 `file:` 链接。

**draw.io**　配置好本机的 draw.io 桌面程序后，输入 `/drawio` 就能创建或插入图表。下面的订单导出流程图保存为 PNG，里面保留了图表源数据。以后流程有变，双击它就能回到 draw.io 继续画。

![项目交付计划中的 draw.io 流程图、检查清单和 Org 表格](assets/release-plan-zh.png)

### 统一交互 · 工具栏随操作切换

这条交互栏的设计有点像 Apple 的 Touch Bar。平时写字，编辑器底部是工具栏。点一下任务里的番茄，原来放工具按钮的位置就变成了 MiniBuffer，提示你选择「启动」或「删除」。插入链接时，同一处让你选链接类型。编辑标签时，又可以直接打字了。

确认或取消，工具栏就回来了。也可以按 `Alt+X` 在这里查找命令。开启 Vim 模式后，右下角会显示当前模式，图中是 `NORMAL`。

| 写正文 · 工具栏 | 点番茄 · 选择操作 |
| --- | --- |
| ![默认编辑工具栏](assets/toolbar-zh.png) | ![番茄钟的启动和删除选项](assets/timer-zh.png) |
| **插入链接 · 选择类型** | **添加标签 · 直接输入** |
| ![选择笔记、图片、Draw.io 或网页](assets/link-zh.png) | ![在原工具栏位置输入新标签](assets/tags-zh.png) |

## 我为什么做 Orga

我用 Emacs 的 Org-mode 已经十多年了。每天在里面记笔记、排任务，慢慢攒下了一些自己的需求。比如，记问题时想把截图直接贴在文字旁边，开始做一件事时想从那条 TODO 启动番茄钟。写文档时，我也希望能把 draw.io 图表嵌进正文，直接看到图，想改的时候双击就能回到 draw.io 继续编辑。

后来因为工作，我必须用 Windows。我又不太喜欢许多 Electron 应用那种像在浏览网页的感觉。于是我动手做了 Orga，想在 Windows 上有一个用着顺手的桌面编辑器，继续用熟悉的 `.org` 文件安排工作和生活。

最初的 Demo 只用了两三周就做出来了。之后，我又花了半年多的时间，反复打磨 Orga 的交互和功能。现在，我想把它分享出来，让和我一样喜欢 Org-mode 的朋友多一个选择。

---

[常见问题](docs/faq.md) · [本地数据与隐私](docs/privacy.md) · [更新日志](CHANGELOG.md) · [使用与分发说明](releases/README.md) · [第三方声明](THIRD_PARTY_NOTICES.md)
