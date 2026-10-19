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
