# 长椅传送 BenchWarp · 地图长椅传送 MapBenchWarp

《空洞骑士：丝之歌》的两个独立 BepInEx 插件。前者把长椅清单搬进 ESC 菜单，后者只在地图界面加一层鼠标操作。

![BenchWarp 长椅传送](https://raw.githubusercontent.com/fushengzhenjun/-Benchwarp-mod-/main/benchwarp-header.png)

## 1. 长椅传送（椅子传送）· BenchWarp 0.8.0

- 在游戏原生 ESC 菜单里展开长椅清单，不遮挡画面
- 80 张固定长椅，点击即传送：写复活点 → 存档 → 重载 → 直接坐在目标长椅上
- 三种布局（列表 / 网格 / 分栏）、极简模式、11 种语言、22 套配色
- 逐存档的探索记忆、悬停目的地预览、一个可召回的临时长椅
- 0.8.0 新增：地图界面鼠标层（按住左键拖动地图、点长椅图钉传送）

![BenchWarp 列表](https://raw.githubusercontent.com/fushengzhenjun/-Benchwarp-mod-/main/benchwarp-list-light.png)
![BenchWarp 深色](https://raw.githubusercontent.com/fushengzhenjun/-Benchwarp-mod-/main/benchwarp-list-dark.png)

下载：Nexus 1449 · Thunderstore BenchWarp · CurseForge 1849571

## 2. 地图长椅传送 · MapBenchWarp 0.1.0

只做地图层的轻量版，给不想换掉 ESC 菜单的人。

- 地图打开时才出现鼠标指针，关掉地图立刻交还；左键攻击、ESC、对话都保持原生
- 按住左键拖动平移地图，松手不传送（移动超过 6 像素才判定为拖动）
- 悬停长椅图钉显示金色光圈与「已选中：长椅名 / 点击传送」，单击即传送
- 传送后地图只显示边框（全黑）时，按一次空格恢复
- 装了 BenchWarp 0.8.0 时自动停用自己，不抢同一层输入

![MapBenchWarp 地图长椅传送](https://raw.githubusercontent.com/fushengzhenjun/-Benchwarp-mod-/main/mapwarp-header.png)
![地图长椅图钉](https://raw.githubusercontent.com/fushengzhenjun/-Benchwarp-mod-/main/mapwarp-map-pin.jpg)

下载：Nexus 1450 · Thunderstore MapBenchWarp · CurseForge 1850931

## 安装

1. 先装 BepInExPack for Silksong（BepInEx 5）
2. 把压缩包解压到游戏根目录（与 Hollow Knight Silksong.exe 同级）
3. 启动游戏

BenchWarp 解压后：BepInEx/plugins/BenchScan/BenchScan.dll
MapBenchWarp 解压后：BepInEx/plugins/MapWarp/MapWarp.dll

## 共存规则

- 只用 ESC 清单 → 装 BenchWarp
- 只要地图传送 → 装 MapBenchWarp
- 两个都装 → MapBenchWarp 自动停用，日志会写 disabled: 长椅传送（椅子传送） already provides the map layer

## 日志与排查

看 BepInEx/LogOutput.log：

- (UGUI/pause menu) loaded ... 0.8.0
- Map mouse drag attached to Game_Map_Hornet(Clone)
- Map pin catalog: ... MapPin
- Map bench click warp: ... target=...

如果只有 ESC 清单、地图没反应：先确认装的是 0.8.0。0.7.x 没有地图层，只有 0.8.0 才带地图鼠标与图钉传送。

## 存档提醒

传送会改写当前存档的复活点，首次使用前请备份：
%USERPROFILE%\AppData\LocalLow\Team Cherry\Hollow Knight Silksong

## 关于旧内容

仓库里原有的 zh.json 和 BepInEx/plugins/homothety-Benchwarp/languages 是早期给 homothety 的 Benchwarp 做的简体中文语言包，保留不动；两个 mod 的发布文件在 Releases 里。

License 见 LICENSE。
# 简体中文

本仓库为《空洞骑士：丝之歌》（*Hollow Knight: Silksong*）长椅传送 Mod **Benchwarp** 提供**简体中文语言包**。

- **适配 Mod**：Benchwarp `1.2.0`（作者 [homothety](https://github.com/homothetyhk/Silksong.Benchwarp)，Thunderstore 包 `homothety/Benchwarp`）
- **适配框架**：BepInEx 5（Silksong Modding API）
- **翻译条数**：152 条（按钮、大区、长椅、房间、门、部署样式）
- **游戏语言**：简体中文（官方简中，Patch 4 起由 Team Cart Fix 提供并被官方收录）

> 本仓库仅包含语言文件，**不包含 Benchwarp 本体与任何第三方 mod**。使用前请先安装好 BepInEx 与 Benchwarp。

## 功能（Benchwarp 简介）
- 在任意长椅之间自由传送，可按「区域 / 房间」浏览并翻页；
- 「门」模式：在门与门之间传送；
- 「部署」：在当前位置放置一个临时骨长椅（可摧毁）。
- 进入方式：`ESC → 选项（Options）→ Mods → Benchwarp`。

## 翻译说明
- 所有大区、地图区域、车站、NPC 与 Boss 名**均采用游戏官方简体中文译名**，例如：
  Bone Bottom＝骸底镇、The Marrow＝髓骨洞窟、Hunter's March＝猎者小径、Chapel of the Architect＝建筑师教堂。
- 少量 Benchwarp 作者自行命名、游戏本体未单独命名的具体长椅点，按官方专名与通用词忠实翻译；如有更合适的译法欢迎在 Issues 提出。
- 语言包只新增一个文件，**不修改游戏 / mod 的任何原文件，不影响存档**。

## 安装
1. 先安装好 BepInEx 与 Benchwarp（Thunderstore Mod Manager / Gale 可一键安装并自动处理依赖）。
2. 打开游戏目录下的语言文件夹：
   `…\Hollow Knight Silksong\BepInEx\plugins\homothety-Benchwarp\languages\`
   （Steam 中右键游戏 → 管理 → 浏览本地文件可定位游戏根目录）。
3. 将本仓库的 `zh.json` 放入该文件夹，与原有的 `en.json` 同级。
4. 启动游戏，将游戏语言设为「简体中文」，进入 `ESC → 选项 → Mods → Benchwarp` 即显示中文。

> 也可以直接下载本仓库中的 `BepInEx` 文件夹，整个拖到游戏根目录合并，文件会自动落到正确位置。

## 卸载
删除 `languages` 文件夹中的 `zh.json` 即可，界面恢复英文，无任何残留。

## 常见问题
- **仍是英文？** 确认游戏语言设为简体中文；确认 `zh.json` 与 `en.json` 在同一 `languages` 文件夹；重启游戏。
- **更新 mod 后中文消失？** Benchwarp 升级可能覆盖语言目录，重新放入 `zh.json` 即可。
- **个别词条仍为英文？** 属于 mod 新版新增、本语言包尚未覆盖的条目，会自动回退英文，不影响使用。

## 版本与更新
- 对应 Benchwarp 版本：`1.2.0`
- 若 mod 更新导致词条变化，欢迎提 Issue / PR，我会同步更新。

## 致谢与免责
- Benchwarp 版权归原作者 **homothety**；BepInEx 版权归其开发者；游戏《空洞骑士：丝之歌》版权归 **Team Cherry**。
- 本语言包为玩家自制，**非官方出品**，仅供学习交流，请勿商用。
- 如原作者认为不妥，可随时联系下架。

---

# English

This repository provides a **Simplified Chinese (zh-CN) language pack** for **Benchwarp**, the bench fast-travel mod for *Hollow Knight: Silksong*.

- **Target mod**: Benchwarp `1.2.0` by [homothety](https://github.com/homothetyhk/Silksong.Benchwarp) (Thunderstore: `homothety/Benchwarp`)
- **Framework**: BepInEx 5 (Silksong Modding API)
- **Entries**: 152 translated strings (buttons, regions, benches, rooms, doors, deploy styles)
- **In-game language**: Simplified Chinese

> This repo only contains the language file. It does **not** ship Benchwarp or any third-party mod. Install BepInEx and Benchwarp first.

## Install
1. Install BepInEx and Benchwarp (a Thunderstore/Gale mod manager handles dependencies automatically).
2. Go to `…\Hollow Knight Silksong\BepInEx\plugins\homothety-Benchwarp\languages\`.
3. Place `zh.json` next to the existing `en.json`.
4. Set the in-game language to Simplified Chinese, then open `ESC → Options → Mods → Benchwarp`.

All region, map, station, NPC and boss names use the official Simplified Chinese translations.

## Credits & Disclaimer
Benchwarp © homothety; BepInEx © its developers; *Hollow Knight: Silksong* © Team Cherry. This is an unofficial, fan-made translation for non-commercial use only.
