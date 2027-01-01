# 第三方组件与资料来源

[简体中文](#第三方组件与资料来源)　·　[English](#english)

Echologs 是《魔兽世界：无限》国服的独立本地战报工具。软件自身、第三方组件和游戏资料的权利分别归各自权利人所有。

## 运行组件

| 组件 | 使用方式与参考资料 |
| --- | --- |
| Python 3.12.10 | [Python 许可](https://docs.python.org/3/license.html)与[对应版本源码](https://www.python.org/downloads/release/python-31210/) |
| Qt、PySide6、Shiboken6 6.12.0 | 采用 LGPL v3 的动态库。参阅 [Qt 6.12.0 源码](https://download.qt.io/archive/qt/6.12/6.12.0/single/)和 [Qt for Python 6.12.0 源码](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.0-src/) |
| FFmpeg 9.0.1 | 随 Qt Multimedia 提供的动态库，适用 LGPL v2.1 或更新版本。[上游发行目录](https://ffmpeg.org/releases/)中的对应版本为 `ffmpeg-9.0.1.tar.xz` |
| PyInstaller | 用于打包应用。参阅 [PyInstaller 的许可和引导程序例外](https://pyinstaller.org/en/stable/license.html) |

应用内的第三方说明与许可文本位于 `runtime/_internal/licenses/`。如需阅读这些文件，可用支持 ZIP 格式的归档工具以只读方式打开 `Echologs.exe`。1.0.4 内置说明中 Qt for Python 的旧地址已失效，请使用上表的 6.12.0 链接。

## 游戏资料

- 地图、技能图标、职业图标、物品图标与首领形象使用国服《魔兽世界：无限》1.60.1.71619 对应资料。游戏名称、商标及相关素材归 Blizzard Entertainment 及相应权利人所有。
- 高清地图根据静态场景生成。实际技能范围、地形遮挡和动态机关以游戏内表现为准。
- 离线说明参考同版本客户端数据、[Wago Tools](https://wago.tools/) 的数据表和 Wowhead 等公开物品资料。能查到物品资料不代表当前可以获取该物品。
- 增益分类中的「WCL 原始」依据已收录的国服《无限》公开战报样本。「Echologs 补充」单独标注有资料依据的补充分组。两种模式共用本机日志中的事件。

[返回使用说明](README.md)

## English

Echologs is an independent local combat log analyzer for 《魔兽世界：无限》 in China. Rights to the application, third-party components and game materials belong to their respective owners.

### Third-party components

| Component | Use and references |
| --- | --- |
| Python 3.12.10 | [Python license](https://docs.python.org/3/license.html) and [source release](https://www.python.org/downloads/release/python-31210/) |
| Qt, PySide6 and Shiboken6 6.12.0 | Dynamically linked libraries under LGPL v3. [Qt 6.12.0 source](https://download.qt.io/archive/qt/6.12/6.12.0/single/) and [Qt for Python 6.12.0 source](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.0-src/) |
| FFmpeg 9.0.1 | Dynamic libraries distributed with Qt Multimedia under LGPL v2.1 or later. Look for `ffmpeg-9.0.1.tar.xz` in the [upstream releases](https://ffmpeg.org/releases/). |
| PyInstaller | Packages the application. [License and bootloader exception](https://pyinstaller.org/en/stable/license.html) |

To read the notices and license texts, open `Echologs.exe` in read-only mode with a ZIP-compatible archive tool and navigate to `runtime/_internal/licenses/`. The old Qt for Python link bundled with 1.0.4 no longer works. Use the 6.12.0 link above.

### Game data

- Maps, spell, class and item icons, and boss portraits are based on the Chinese game client build 1.60.1.71619. Blizzard Entertainment and the respective rights holders own the game names, trademarks and related assets.
- The high-resolution maps show static terrain. Check actual spell ranges, line of sight and moving objects in the game.
- Offline tooltips draw on data from the same client version, [Wago Tools](https://wago.tools/) tables and public item references such as Wowhead. An item’s presence in the database does not establish that it is currently obtainable.
- WCL 原始 uses categories observed in a sample of public reports for the Chinese edition. Echologs 补充 identifies additional groupings supported by the available references. Both modes use events from the same local log.

[Back to the English guide](README.md#english)
