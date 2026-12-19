# 更多开关追踪 · More Switches Tracker

功能不多的小模组：**J** 键打开设置面板，十来个实用开关加几条追踪，开关即时生效，不改变原版玩法。

A small Minecraft mod: press **J** for a short list of toggles and trackers. Few features, no gameplay overhaul.

---

## 版本 / Versions

每个游戏版本放在**独立分支**里，分支根目录就是该版本的完整工程（源码 + 构建脚本 + 文档）。

Every game version lives on its **own branch**, and the branch root is the complete project.

| 分支 / Branch | 游戏版本 | 加载器 | JDK | 下载 / Download |
|---|---|---|---|---|
| [`1.21.1-neoforge`](https://github.com/heiheids/moreswitchtracker/tree/1.21.1-neoforge) | 1.21.1 | NeoForge | 21 | `moreswitchtracker-neoforge-1.21.1-1.2.8.jar` |
| [`26.3-fabric`](https://github.com/heiheids/moreswitchtracker/tree/26.3-fabric) | 26.3 | Fabric | 25 | `moreswitchtracker-fabric-26.3-1.2.8.jar` |
| [`26.3-neoforge`](https://github.com/heiheids/moreswitchtracker/tree/26.3-neoforge) | 26.3 | NeoForge | 25 | `moreswitchtracker-neoforge-26.3-1.2.8.jar` |
| [`26.4-fabric`](https://github.com/heiheids/moreswitchtracker/tree/26.4-fabric) | 26.4 | Fabric | 25 | `moreswitchtracker-fabric-26.4-1.2.8.jar` |
| [`26.4-neoforge`](https://github.com/heiheids/moreswitchtracker/tree/26.4-neoforge) | 26.4 | NeoForge | 25 | `moreswitchtracker-neoforge-26.4-1.2.8.jar` |
| [`26.4.1-fabric`](https://github.com/heiheids/moreswitchtracker/tree/26.4.1-fabric) | 26.4.1 | Fabric | 25 | `moreswitchtracker-fabric-26.4.1-1.2.8.jar` |
| [`26.4.1-neoforge`](https://github.com/heiheids/moreswitchtracker/tree/26.4.1-neoforge) | 26.4.1 | NeoForge | 25 | `moreswitchtracker-neoforge-26.4.1-1.2.8.jar` |

```bash
git clone --branch 26.4-fabric https://github.com/heiheids/moreswitchtracker.git
cd moreswitchtracker
./gradlew build          # 产物 build/libs/moreswitchtracker-1.2.8.jar
```

---

## 主要功能 / Features

- **更多开关**：雨天睡觉、丢弃键锁、全屏键锁、关闭效果粒子、光照预览、移动光源、资源包警告、营火烟雾、教程提示、地毯假人、图腾补充、TNT/矿车/活塞静音等。
- **追踪器**：旧版追踪、玩家追踪、流浪商人、持久怪物、卡顿源、精英怪、末地门、村民 POI、僵尸仇恨、末影龙仇恨、自定义坐标、怪物发光。
- **更多自定义**：高对比度方块轮廓（颜色可选）、自由界面倍率（无级滑块）、血条、**攻击距离高亮**（手持近战武器时，攻击范围内的怪物显示与光灵箭相同的白色轮廓）。

中英文界面，配置保存在 `config/moreswitches.json`。

---

## 快速安装 / Install

1. 按游戏版本与加载器选择上面表格里的分支。
2. 装好对应的 Fabric Loader（+ Fabric API）或 NeoForge。
3. 把对应 jar 放进 `mods/`，启动即可。J 键打开设置。

---

## 文档 / Docs

- 中文说明：[`使用说明.txt`](https://github.com/heiheids/moreswitchtracker/blob/26.4-fabric/使用说明.txt)（各版本分支内都有）
- English guide: [`使用说明_EN.txt`](https://github.com/heiheids/moreswitchtracker/blob/26.4-fabric/使用说明_EN.txt)
- 更新记录 / Changelog: [`CHANGELOG.md`](CHANGELOG.md)
- 截图 / Screenshots: [`docs/screenshots`](docs/screenshots)

---

## 作者 / Author

**黑山大叔 (Heishan Dashu)** · [Bilibili](https://space.bilibili.com/19428259) · [GitHub](https://github.com/heiheids)

MIT License · 源码见各版本分支 / source on the per-version branches
