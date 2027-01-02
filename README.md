# Echologs

《魔兽世界：无限》国服本地战斗复盘工具。回看站位、追查减员、对比多次尝试。分析和回放都在本机完成，无需联网，不上传战斗日志或战报。

Echologs analyzes combat logs for 《魔兽世界：无限》, a Chinese edition of World of Warcraft. Review positioning, trace deaths and compare pulls offline. The app never uploads logs or reports.

**[下载免安装版 · Download for Windows x64](https://github.com/bin19870223-netizen/Echologs/releases/download/v1.0.8/Echologs-1.0.8-Windows-x64.zip)**　[版本说明 · Release notes](https://github.com/bin19870223-netizen/Echologs/releases/latest)

[简体中文](#简体中文)　·　[English](#english)

## 简体中文

下载 `Echologs-1.0.8-Windows-x64.zip`（572.28 MiB），选择「全部解压」，双击 `Echologs.exe`。GitHub 自动生成的 `Source code` 压缩包里只有仓库文档和示例图片。

### 看一场战斗

**先看站位。** 打开「战斗回放」，拖到首个减员前几秒。点选队员看朝向、血量和最近动作，滚轮缩放，空格暂停。目标栏标有「推断」时，显示的是根据近期事件推测的目标。

![深穴模拟战斗回放，可见地图、团队框架、选中队员与目标关系](images/replay.png)

**再看谁先倒地。** 「团长复盘」会列出 10 人团的首位减员，或 20 人、40 人团的前三位减员。点「回看减员前 10 秒」可以看当时的站位。旁边的「减员过程」从最后一次确认满血开始统计，默认显示最后 7 条事件，展开就能看到完整过程。

下图里，月白在第 10 秒和第 12 秒各中了一次暗影法球。中间那口治疗术总量 750，过量 250，实际只回了 500。演示记录没有给出起始血量，也没法确认最后一击，所以界面标明了「起始血量未记录」和「致命一击未确认」。

![索尼娅模拟战斗，月白倒地前的三次受击、500 点有效治疗和 150 点护盾吸收](images/review.png)

**查关键机制。** 下方「关键机制」按首领技能列出全场记录和减员前受击。点技能看明细，点时间查前后事件。「死亡」页默认收起普通增益变化，需要时可以展开。

两张截图都来自演示模式。深穴、海加尔峰、奥妮克希亚的巢穴共收录 23 场首领遭遇的地图。实际站位依赖日志里的坐标记录。

### 第一次开团

1. **打开日志。** 在游戏内开启高级战斗日志，确认记录未开启时输入 `/combatlog`。这个命令是开关，重复输入会停止记录。
2. **确认监听。** 程序会查找本机常见安装目录。没有自动选中时，点「选择监听目录」，选 `World of Warcraft\_forever_\Logs`。底栏显示「实时监听中」即可。
3. **打完再看。** 首领战的结束记录写完整后自动收录。勾选「自动切换新战斗」并停在未筛选的团队摘要顶部，可直接看到新战报。看回放时会保留当前画面，点「查看新战报」再切换。

想先试用，可从右上角齿轮打开「三大团本地图演示」。补看以前的战斗，按 `Ctrl+O` 导入日志。按 `F1` 可查看当前页面的操作说明。

### 常见问题

**需要安装什么？** 推荐使用常规版 Windows 10 22H2 或 Windows 11 x64。下载包已包含 Python 和 Qt，使用系统自带的 .NET Framework 4.x。下载、解压和运行在同一个盘时，建议预留至少 1.5 GB 可用空间，另留战报存储空间。

**怎么查技能和装备？** 在「战斗分析」里点选成员，鼠标移到技能或物品上可查看离线说明。「附魔与加成」中的「—」表示日志和本版资料不足以确认，不能据此判断漏附魔。

**更新会丢战报吗？** 先退出程序，保留原来的 `data` 文件夹，只替换同目录的 `Echologs.exe`。已导出的 HTML 保留导出时的内容，需要新版显示时重新导出。

**如何核对下载？** 本版没有 Windows 数字签名。请确认下载来源，在 ZIP 所在目录打开 PowerShell，运行下面的命令，将结果与[本版校验文件](https://github.com/bin19870223-netizen/Echologs/releases/download/v1.0.8/SHA256SUMS.txt)对照。结果不一致时请勿运行。

```powershell
Get-FileHash -LiteralPath '.\Echologs-1.0.8-Windows-x64.zip' -Algorithm SHA256
```

### 隐私与反馈

分析和回放在本机完成。战报、监听目录和偏好设置保存在程序旁的 `data` 文件夹。单场 HTML 含角色名和原始事件。提交[问题反馈](https://github.com/bin19870223-netizen/Echologs/issues/new?template=bug_report.md)时请遮挡角色名、服务器和个人路径，不要附上原始日志、战报库或整份 HTML。

Echologs 是独立开发的玩家工具，未与暴雪或 Warcraft Logs 建立官方合作。本仓库提供 Windows 成品下载指引与使用说明。游戏素材归相应权利人所有。[第三方组件与资料来源](NOTICE.md)

## English

**[Download Echologs 1.0.8 for Windows x64](https://github.com/bin19870223-netizen/Echologs/releases/download/v1.0.8/Echologs-1.0.8-Windows-x64.zip)** (572.28 MiB) · [简体中文](#简体中文)

Choose **Extract All** on `Echologs-1.0.8-Windows-x64.zip`, then open `Echologs.exe`. The app runs in Simplified Chinese. GitHub’s automatic `Source code` archives contain the documentation, screenshots and issue template only.

### Review a pull

**Check positioning.** Open 战斗回放 (Replay) and move the timeline to a few seconds before the first death. Select a player to see their facing, health and recent actions. Scroll to zoom and press Space to pause. A target marked 推断 is an estimate based on recent events.

**Trace a death.** 团长复盘 (Raid Review) shows the first death in a 10-player raid or the first three in a 20- or 40-player raid. Select 回看减员前 10 秒 to replay the ten seconds before a death. The event list starts at the last confirmed full-health reading. It shows the last seven events by default and expands to show the rest.

In the [demo](#看一场战斗), 月白 takes two hits from 暗影法球, at 10 and 12 seconds. The heal between them lands for 750, including 250 overhealing, so it restores 500 health. The log contains no starting health and no conclusive killing blow. The review flags both gaps.

**Check mechanics.** Under 关键机制, select a spell for details or a timestamp to inspect nearby events. 死亡 (Deaths) collapses routine buff changes by default. Expand the list to see them.

The maps cover 23 encounters across 深穴, 海加尔峰 and 奥妮克希亚的巢穴. Replay positions depend on the coordinates recorded in the log.

### Set up your first raid

1. Enable Advanced Combat Logging in the game. If logging is off, enter `/combatlog` once. Using the command again stops logging.
2. If Echologs does not find the log folder automatically, click 选择监听目录 and select `World of Warcraft\_forever_\Logs`. Look for 实时监听中 in the status bar.
3. Echologs imports each encounter when the game finishes writing its end event. To open new pulls automatically, enable 自动切换新战斗 and stay at the top of the unfiltered raid summary. During a replay, click 查看新战报 when you are ready to switch.

To try the maps without a log, open the gear menu and choose 三大团本地图演示. Use `Ctrl+O` to import a saved log or `F1` for help on the current page.

### Common questions

**What do I need?** We recommend Windows 10 22H2 or Windows 11 x64 with the built-in .NET Framework 4.x. The download includes Python and Qt. Allow at least 1.5 GB of free space if you download, extract and run the app on the same drive, plus room for reports.

**How do I inspect gear and spells?** Select a player in 战斗分析 (Combat Analysis), then hover over an item or spell. A dash under 附魔与加成 means the available data could not confirm the effect. The item may still be enchanted.

**How do I update?** Close Echologs, keep the `data` folder and replace only `Echologs.exe`. Export older HTML reports again to use the new layout.

**How do I verify the download?** This build is unsigned. Run the following command in PowerShell from the download folder and compare the result with [SHA256SUMS.txt](https://github.com/bin19870223-netizen/Echologs/releases/download/v1.0.8/SHA256SUMS.txt). If the hashes differ, do not run the file.

```powershell
Get-FileHash -LiteralPath '.\Echologs-1.0.8-Windows-x64.zip' -Algorithm SHA256
```

### Privacy and feedback

Analysis and replay run locally. The `data` folder next to the executable stores reports, the monitored directory path and preferences. HTML exports include character names and raw events. When [reporting a problem](https://github.com/bin19870223-netizen/Echologs/issues/new?template=bug_report.md), hide names, realms and personal paths. Keep raw logs, report databases and full HTML exports private.

Echologs is an independent player project with no official affiliation with Blizzard or Warcraft Logs. This repository provides the Windows release and documentation. Game assets belong to their respective owners. [Third-party components and data sources](NOTICE.md#english)
