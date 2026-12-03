# 更新日志 (Changelog)

本文件记录 **MEOWPHISTO_zh-CN** 历次公开发布的版本更新明细。

---

## [v2026120301] - 2026-12-03（增量补丁包 · Patch）

**发布文件**：`MEOWPHISTO_zh-CN_Patch_v2026120301.zip`（共 14 个文件）

### 新增内容
- **UI 皮肤系统**：新增 `UiSkin.json`（图式构筑 Beta 通行证 40 级奖励 UI 皮肤）及 `SelectDUI.json` 皮肤模式与未持有状态词条（+4）。
- **图式构筑 Beta 新 Boss「红派 品牌总监」**：
  - 新增敌方与部位名称（`Enemies-schema.json` +10：红派 品牌总监、躯干、红派标志性袖摆、红派店员等）；
  - 新增专属战斗状态（`BattleKeywords-schema.json` / `Bufs-schema.json` +2：袖摆、迎奉赤红之神）；
  - 新增全套 7 个战斗技能（`Skills_Enemy-schema.json` +7）与 5 个被动技能（`Passives_Enemy-schema.json` +5）。
- **图式构筑红派路线剧情与系统 UI**：
  - 补全 `SchemaCraftChoice.json` 3 条空占位剧情并新增 11 条红派路线抉择与结语文本（共 14 条）；
  - 新增 `LimtochessUI.json` 110 条界面文本（碎片/同步提示、全套成就条件、部位选择提示、刷新概率说明、伤害统计与弹窗按钮等）。
- **其他新增**：
  - `MainUIText.json`（+1）：协同条件中的异想解析阶段显示；
  - `MirrorDungeonRentalName.json`（+1）：新增 `#40` 充能租借编队名称。

### 存量机制与条目同步
- `Passives_Abnormality_Refraction6.json`（`#955301` 观察）：同步官方删改首段废弃开局机制描述。
- `Passives_Enemy-schema.json`（`#600201` 黑云会第 3 组长 峰、`#600508` 里卡多）：同步理智值下限由 `0` 调整为 `-15`，并补全理智值 `-15` 时沉潜转为忧郁属性伤害的描述。
- `LimtochessUI.json`（`#limtochess_event_effect_segment_pool`）：同步官方精简为「新增第{0}图式」（移除失效的 `{1}` 占位符），并清理 1 条官方废弃条目。
- `BattleSpeechBubbleDlg.json`：同步迁移 Девять 协会罗佳 3 技能台词 ID 至 `battle_s3_10910_1_1-02`。
