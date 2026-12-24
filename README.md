# MEOWPHISTO_zh-CN — 《边狱公司》简体中文本地化包

[![Release](https://img.shields.io/github/v/release/KONGT1AO/MEOWPHISTO-zh-CN?color=crimson)](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases)
[![Language](https://img.shields.io/badge/Language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%20(zh--CN)-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Steam%20PC%20%7C%20Android%20PE-brightgreen.svg)](#使用与更新教程)

面向 **《边狱公司》（Limbus Company）** 的社区简体中文本地化项目，基于 **韩 / 日 / 英三语互证** 进行母语化重译与全库术语统一校对，兼顾剧情文学质感、角色专属声纹与战斗机制严谨度。

> [!NOTE]
> **当前发布状态（最新：`v2026122401` · 2026-12-24 圣诞周常大更新）**  
> 本仓库 [**Releases 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases) 现已同步上线 **`v2026122401` 全量汉化包（`Full_PC` / `Full_PE`）与 50 文件增量补丁包（`Patch`）**！全作 **0～10 章主线、全部间章、迷你剧情、历年愚人节、瓦尔普吉斯之夜 1～10 活动剧情、镜像迷宫奇遇事件、异想体图鉴、全部 17 首 BGM 歌词、全量 E.G.O 语音、全量战斗对话气泡及 2026-12-24 圣诞大更新全部内容** 均已完成三语互证精译；后续官方例行周常更新将继续第一时间推送 **增量补丁包（`Patch`）**，其余存量板块也将持续分批精译补完。

---

## 📦 文件命名规范（如何区分全量包与增量包）

所有发布文件均托管于 [**Releases 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases)，通过文件名即可一眼区分用途与适用平台：

| 文件名格式 | 类型 | 适用平台 | 使用说明 |
| :--- | :--- | :--- | :--- |
| **`MEOWPHISTO_zh-CN_Patch_v{版本号}.zip`** | **增量补丁包** | PC & 手机通用 | 体积小（通常数十 KB），**仅包含当次游戏更新变动文件**，须覆盖合并至已有全量底包中使用。 |
| **`MEOWPHISTO_zh-CN_Full_PC_v{版本号}.zip`** | **PC 全量包** | Steam PC 端 | 包含完整全库文本、中文字体与 `config.json`，解压至 `Lang/` 目录即可直接启用。 |
| **`MEOWPHISTO_zh-CN_Full_PE_v{版本号}.zip`** | **手机 PE 全量包** | Android PE 端 | 包含完整全库文本（精简 PC 字体，配合启动器内置字库），支持启动器一键在线拉取或本地导入。 |

> **版本号规则**：`YYYYMMDDxx`（例如 `v2026120301` 表示 2026 年 12 月 3 日第 01 版）。

---

## 🛠️ 使用与更新教程

### 一、 PC 端（Steam）安装与更新教程

#### 全量首次安装 / 升级底包（推荐）
1. 前往 [**Releases 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases) 下载最新 PC 全量包 `MEOWPHISTO_zh-CN_Full_PC_v*.zip`。
2. 打开《边狱公司》本地语言包目录（若不存在 `Lang` 文件夹请先手动新建）：
   ```text
   ...\Steam\steamapps\common\Limbus Company\LimbusCompany_Data\Lang\
   ```
3. 将压缩包内的 `MEOWPHISTO_zh-CN` 文件夹与 `config.json` 一并解压覆盖至上述 `Lang\` 目录即可直接生效（内含中文字体）。

#### 日常增量更新（Patch）
1. 下载最新增量补丁包 `MEOWPHISTO_zh-CN_Patch_v*.zip`。
2. **情况 A：已有 `MEOWPHISTO_zh-CN` 底包**
   - 直接将压缩包内的 `MEOWPHISTO_zh-CN` 文件夹解压至上述 `Lang\` 目录，提示同名文件冲突时选择 **「替换目标中的文件」** 即可。
3. **情况 B：临时叠加到其他汉化组底包**
   - 双击打开压缩包，进入里面的 **`MEOWPHISTO_zh-CN/`** 目录，选中其中的**全部文件与子文件夹**，复制覆盖到你当前正在使用的语言包目录中，选择 **「全部替换」**。
   - *(注：不同汉化组的个别新词条译名可能略有差异，若需回退，重新覆盖原汉化组完整包即可。)*
4. 重启游戏，新版本内容即可生效。

---

### 二、 手机端（Android / Limbus Localizer）安装与更新教程

本教程适用于搭配免 Root 沙箱启动器 [**Limbus Localizer**](https://github.com/KONGT1AO/Limbus-Company-Localization-Sandbox)（**v1.1.1 及以上版本**）的 Android 玩家。启动器已原生内置 `MEOWPHISTO` 在线汉化源，支持**一键在线拉取全量包（自动匹配精简字体的 `Full_PE` 包）、在线拉取增量补丁及本地 `.zip` 自动识别导入**：

#### 方式 A：在线一键安装 / 更新（推荐）
1. 打开 **Limbus Localizer**，进入 **「02 汉化」** 页面。
2. 选择 `MEOWPHISTO` 在线源，点击一键下载安装全量包（启动器会自动优先下载 `Full_PE` 精简包并内置字体配置）；后续例行游戏更新可在 **「增量汉化更新」** 专区直接一键叠加最新 `Patch` 补丁。

#### 方式 B：本地导入 `.zip`（全量包与增量包均适用）
1. 前往本仓库 [**Releases 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases) 下载 `MEOWPHISTO_zh-CN_Full_PE_v*.zip`（全量包）或 `MEOWPHISTO_zh-CN_Patch_v*.zip`（增量包）。
2. 在启动器 **「02 汉化」** 页点击 **「导入 .zip / .7z」** 直接选中压缩包（或将其放入手机公共目录 `Download/LimbusLocalizer` 后点击 **「扫描热投递专区并对齐」**），启动器将自动识别全量替换或增量合并。
3. 确认界面版本号已更新为最新版本号后，回到 **「01 启程」** 重启游戏即可生效。

> [!TIP]
> 若你当前仍在使用 `v1.1.0` 及更早版本的启动器，请先前往 [**Limbus Localizer Releases**](https://github.com/KONGT1AO/Limbus-Company-Localization-Sandbox/releases) 下载新版 APK **直接覆盖安装（切勿先卸载旧版）**，即可在保留全部游戏热更资源与登录状态的前提下启用增量包自动合并功能。

---

## 📊 全量三语精译进度看板

全作全量三语互证精译进度同步如下（**全部主线、间章、活动剧情与 BGM 歌词已 100% 闭环**）：

- [x] **序章**：《幽暗的森林》
- [x] **第一章**：《无从归属的》
- [x] **第二章**：《无法去爱的》
- [x] **第三章**：《不去直面的》
- [x] **间章 I（3.5 章）**：《地狱鸡》
- [x] **第四章**：《不曾改变的》
- [x] **间章 II（4.5 章）**：《去·海·边》
- [x] **第五章**：《定义为恶的》
- [x] **间章 III（5.5 章）**：《20区的奇迹》 & 《肉斩骨断》
- [x] **第六章**：《心意相错的》
- [x] **间章 IV（6.5 章）**：《时间杀人时间》 & 《WARP快车谋杀案》
- [x] **第七章**：《长梦终结的》
- [x] **间章 V（7.5 章）**：《LCB定期体检》 & 《深夜清扫》
- [x] **第八章**：《唯余观望的》（上 / 中 / 下篇）
- [x] **间章 VI（8.5 章）**：《切磋琢春》
- [x] **第九章**：《未能斩断的》（上 / 中 / 下全章剧情、BGM 歌词与战斗技能/被动全量闭环）
- [x] **间章 VII（9.5 章）**：《绞丝结线》 & 《经验记忆》
- [x] **第十章**：《身受凝视的》（上 / 中 / 下全章主线、配套战斗、西西弗百货 RPG 探索全 161 文件及但丁笔记第 14～15 篇）
- [x] **全部迷你剧情、历年愚人节 & 瓦尔普吉斯之夜 1～10**：全 35 篇迷你剧情、历年愚人节特别剧情（含 2026 边狱幼儿园）及瓦夜 1～10 活动剧情
- [x] **专项文本与全套曲目歌词**：镜像迷宫奇遇事件、异想体观察日志/图鉴及全部 17 首 BGM 歌词（含 5 份《Sarajinae》统一母版）
- [x] **全量战斗演出语音（梯队 A 阶段 1～2）**：全库 14 文件 389 条 E.G.O 语音与 12 文件 1,624 条战斗对话气泡全量四语精译闭环
- [x] **官方最新周常 / 版本实装内容**：持续第一时间同步增量补丁包
- [ ] **后续持续精译补完板块** *(当前版本均可完整流畅游玩)*：全库播报员语音、历史人格语音、早期历史人格故事、早期及部分章节战斗技能/被动与历史 UI 存量文本

---

## 💬 问题反馈与交流

如在游玩过程中发现文本错漏、占位符异常、标签未闭合或术语不统一，欢迎在 [**Issues 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/issues) 提交反馈，附上**版本号、问题截图及出现位置**即可，我们会尽快核查修复。

---

## ⚠️ 免责声明

1. 本项目为社区爱好者制作的非官方免费简体中文本地化项目，与 **Project Moon** 官方无任何隶属、合作或授权关系。
2. 《边狱公司》（Limbus Company）游戏本体及其世界观、美术、音乐与原始文本版权均归 **Project Moon** 所有。
3. 请勿将使用了第三方汉化补丁的游戏截图或录屏直接提交至 Project Moon 官方客服或官方反馈渠道。
4. 本项目严禁任何形式的倒卖、付费搬运或商业用途。
