# MEOWPHISTO_zh-CN — 《边狱公司》简体中文本地化包

[![Release](https://img.shields.io/github/v/release/KONGT1AO/MEOWPHISTO-zh-CN?color=crimson)](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases)
[![Language](https://img.shields.io/badge/Language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%20(zh--CN)-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Steam%20PC%20%7C%20Android%20PE-brightgreen.svg)](#使用与更新教程)

面向 **《边狱公司》（Limbus Company）** 的社区简体中文本地化项目，基于 **韩 / 日 / 英三语互证** 进行母语化重译与全库术语统一校对，兼顾剧情文学质感、角色专属声纹与战斗机制严谨度。

> [!NOTE]
> **当前发布阶段说明**  
> 本项目正处于全量主线三语精译推进期。在全量精译正式封版前，本仓库 [**Releases 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases) 先行同步发布每次游戏本体例行更新的 **增量汉化补丁包（`Patch`）**，方便玩家第一时间体验官方最新实装内容；完整 **全量汉化包（`Full_PC` / `Full_PE`）** 将在剩余章节精译收尾后统一发布。

---

## 📦 文件命名规范（如何区分全量包与增量包）

所有发布文件均托管于 [**Releases 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases)，通过文件名即可一眼区分用途与适用平台：

| 文件名格式 | 类型 | 适用平台 | 使用说明 |
| :--- | :--- | :--- | :--- |
| **`MEOWPHISTO_zh-CN_Patch_v{版本号}.zip`** | **增量补丁包** | PC & 手机通用 | 体积小（通常数十 KB），**仅包含当次游戏更新变动文件**，须覆盖合并至已有全量底包中使用。 |
| **`MEOWPHISTO_zh-CN_Full_PC_v{版本号}.zip`** | **PC 全量包** *(筹备中)* | Steam PC 端 | 包含完整全库文本与中文字体，解压至 `Lang/` 目录即可直接启用。 |
| **`MEOWPHISTO_zh-CN_Full_PE_v{版本号}.zip`** | **手机 PE 全量包** *(筹备中)* | Android PE 端 | 包含完整全库文本（精简 PC 字体，配合启动器内置字库），可直接导入启动器使用。 |

> **版本号规则**：`YYYYMMDDxx`（例如 `v2026120301` 表示 2026 年 12 月 3 日第 01 版）。

---

## 🛠️ 使用与更新教程

### 一、 PC 端（Steam）增量更新教程

1. 前往 [**Releases 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases) 下载最新的增量补丁包 `MEOWPHISTO_zh-CN_Patch_v*.zip`。
2. 打开《边狱公司》本地语言包目录：
   ```text
   ...\Steam\steamapps\common\Limbus Company\LimbusCompany_Data\Lang\
   ```
3. **情况 A：已有 `MEOWPHISTO_zh-CN` 底包**
   - 直接将压缩包内的 `MEOWPHISTO_zh-CN` 文件夹解压至上述 `Lang\` 目录，提示同名文件冲突时选择 **「替换目标中的文件」** 即可。
4. **情况 B：临时叠加到其他汉化组底包（如零协会 `LLC_zh-CN` 等）**
   - 双击打开压缩包，进入里面的 **`MEOWPHISTO_zh-CN/`** 目录，选中其中的**全部文件与子文件夹**，复制覆盖到你当前正在使用的语言包目录（如 `Lang\LLC_zh-CN\`）中，选择 **「全部替换」**。
   - *(注：不同汉化组的个别新词条译名可能略有差异，若需回退，重新覆盖原汉化组完整包即可。)*
5. 重启游戏，新版本内容即可生效。

---

### 二、 手机端（Android / Limbus Localizer）增量更新教程

本教程适用于搭配免 Root 沙箱启动器 [**Limbus Localizer**](https://github.com/KONGT1AO/Limbus-Company-Localization-Sandbox) 的 Android 玩家：

> [!IMPORTANT]
> **切勿直接把增量补丁包（`Patch`）当作完整压缩包导入启动器！**  
> `Limbus Localizer` 会将单个 `.zip` 识别为独立完整汉化包并单独挂载。若直接导入仅含十几个文件的增量 `.zip`，未包含在补丁内的其余剧情与界面将会显示为原文。**请务必先按下方步骤将其覆盖合并进底包文件夹，再由启动器导入。**

#### 推荐操作流程（公共热投递文件夹合并法）
1. **准备全量底包文件夹**：
   - 使用手机文件管理器（推荐 **MT 管理器** 或 **ZArchiver**），将你目前正在使用的**完整全量汉化包**解压至启动器的公共热投递目录：
     ```text
     /storage/emulated/0/Download/LimbusLocalizer/MEOWPHISTO_zh-CN/
     ```
     *(若你临时搭配其他汉化组底包，将其解压在 `Download/LimbusLocalizer/` 下任意英文目录名内即可，确保目录内直接包含 `Info/`、`StoryData/` 与各 `.json` 文件。)*
2. **下载并覆盖合并增量包**：
   - 前往本仓库 [**Releases 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/releases) 下载最新 `MEOWPHISTO_zh-CN_Patch_v*.zip`（**下载后请勿将增量 `.zip` 本身留在 `Download/LimbusLocalizer/` 目录内**，以免被自动扫描误识别为独立包）。
   - 打开增量 `.zip`，进入其内部的 `MEOWPHISTO_zh-CN/` 目录，将里面的全部文件与子文件夹解压/复制覆盖到第 1 步的底包文件夹中，弹窗提示同名文件时勾选 **「全部覆盖 / 替换」**。
3. **在启动器中导入并生效**：
   - 打开 **Limbus Localizer**，进入 **「02 汉化」** 页面：
     - 若已开启公共目录访问权限：点击 **「扫描热投递专区并对齐」**，在 **「📑 切换 / 管理汉化包」** 中选择合并后的底包文件夹并应用；
     - 或直接点击 **「导入文件夹」**，选中合并后的底包文件夹完成导入。
   - 确认界面显示版本号已更新为最新版本号后，回到 **「01 启程」** 重启游戏即可生效。

> [!TIP]
> 后续本仓库上线手机端全量包 **`MEOWPHISTO_zh-CN_Full_PE_v*.zip`** 后，手机玩家无需再手动合并，直接将全量 `.zip` 放入 `Download/LimbusLocalizer/` 或在启动器点击 **「导入 .zip / .7z」** 即可一键完成安装与更新。

---

## 📊 全量三语精译进度看板

全量包正式上线前，主线与间章三语互证重译进度同步如下：

- [x] **序章**：《幽暗的森林》
- [x] **第一章**：《无从归属的》
- [x] **第二章**：《无法去爱的》
- [x] **第三章**：《不去直面的》
- [x] **间章 I（3.5 章）**：《地狱鸡》
- [x] **第四章**：《不曾改变的》
- [x] **间章 II（4.5 章）**：《去·海·边》
- [x] **第五章**：《定义为恶的》
- [ ] **间章 III（5.5 章）及第六章 ~ 后续主线**：持续推进精译与审校中
- [x] **官方最新周常 / 版本实装内容**：持续第一时间同步增量补丁包

---

## 💬 问题反馈与交流

如在游玩过程中发现文本错漏、占位符异常、标签未闭合或术语不统一，欢迎在 [**Issues 页面**](https://github.com/KONGT1AO/MEOWPHISTO-zh-CN/issues) 提交反馈，附上**版本号、问题截图及出现位置**即可，我们会尽快核查修复。

---

## ⚠️ 免责声明

1. 本项目为社区爱好者制作的非官方免费简体中文本地化项目，与 **Project Moon** 官方无任何隶属、合作或授权关系。
2. 《边狱公司》（Limbus Company）游戏本体及其世界观、美术、音乐与原始文本版权均归 **Project Moon** 所有。
3. 请勿将使用了第三方汉化补丁的游戏截图或录屏直接提交至 Project Moon 官方客服或官方反馈渠道。
4. 本项目严禁任何形式的倒卖、付费搬运或商业用途。
