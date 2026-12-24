# 更新日志 (Changelog)

本文件记录 **MEOWPHISTO_zh-CN** 历次公开发布的版本更新明细。

---

## [v2026122401] - 2026-12-24（圣诞周常大更新 · 增量补丁包 & 全量包同步发布）

**发布文件**：
- `MEOWPHISTO_zh-CN_Patch_v2026122401.zip`（增量补丁包，共 50 个文件：本次更新涉及的 49 个变动文件 + `Info/version.json`）
- `MEOWPHISTO_zh-CN_Full_PC_v2026122401.zip`（Steam PC 端全量包，含完整 2,440 个 JSON、中文字体与 `config.json`）
- `MEOWPHISTO_zh-CN_Full_PE_v2026122401.zip`（Android PE 端全量包，含完整 2,440 个 JSON，精简 PC 字体，适配 Limbus Localizer 一键拉取）

### 本次官方资源更新新增内容（5 个全新文件 · 194 条 + 35 个增量文件 · 204 条）
- **新人格「高级定制::黑派 B2F 染色室 以实玛利」(`10817`)**：
  - 完整收录技能（穿线、链缝与平缝、三针彩虹包缝、启动）、被动（自动保护模式、超高速SPM、彩色缝线、钉固缝线）、专属状态（高光媒介剂、染色丝、针数调节装置加速）、战斗气泡、24 条人格语音（`Voice_Ishmael_Contem2_10817.json`）及 100 条完整人格故事（`StoryData/P10817.json`，杜布瓦视角）。
- **新 HE E.G.O「特别节目：圣诞节的劳动 堂吉诃德」(`20311`) & 圣诞协同**：
  - 完整收录觉醒/侵蚀技能（异想体：第十只驯鹿）、被动（加班所需的习惯性反刍）、7 条觉醒/侵蚀语音，以及新协同 **「圣诞礼物、圣诞树与哭泣的孩子」** 全套激活条件、被动效果与专属状态（假日加班津贴、礼物盒、爱哭鬼）。
- **新播报员「帕莱特」(`62`)**：新增 `Announcer_Palette_62.json`（32 条全量播报语音），延续第十章染色室语域与术语。
- **2026 圣诞活动 & 外观投影**：
  - 新增外观投影 **希斯克利夫「为郊区邻里筹备礼物的平安夜」(`40701`)** 与 **奥提斯「宣讲为郊区邻里备礼加班之重要性的平安夜」(`41101`)**（各 19 条专属语音 + 战斗气泡 + 获取途径说明）；
  - 新增 2026 圣诞签到/补签活动 UI、圣诞 UI 皮肤、活动横幅与票券装饰、名片词条、扭蛋标题与纪念礼包。
- **镜像迷宫 8 极难扩展 & 图式构筑**：
  - 新增第十章 4 大极难隐藏节点（管制员、赤红之神[成熟]、3F 楼层经理、牧师）共 17 个被动、41 个技能、6 个专属状态（碎裂之躯、自由之声、感谢倾听、翻新拼布、戒心、违反规则：原皮受损）及 4 件极难 E.G.O 饰品（请服从管制、赤红之神的蛇腹剑、解放之声、西西弗圣经）；
  - 新增 4 个「蜘蛛巢」指头主题卡包（拇指/食指/中指/环指）、11 项镜像迷宫 8 成就条件与 11 项图式构筑新成就/守备条件。

### 官方存量机制与文案同步（13 个既有文件 · 22 条修订）
- `EGOgift_MirrorDungeon_7.json`（`#9256 ~ #9259`）：同步移除官方已取消的 4 件旧极难饰品顶部全局硬币/最终威力词条，并更新 `#9257` 简略描述。
- `Skills_Abnormality-a1c10p2.json`（`#148803` 大脑鞣制）：同步将纯文本「无法改变目标」切换为引擎标签 `[CantChangeTarget]`。
- `BattleKeywords.json`、`Bufs.json` 及 10 个技能文件（`Skills_Abnormality-*` / `Skills_Ego_Personality-05` / `Skills_personality-01/05/09`）：同步官方将「命中目标」统一修订为「攻击目标」的严谨判定措辞。

### 全量包同步包含的近期存量精修
- 全量包（PC & PE）同步包含此前已定稿落盘的 **播报员语音前半（A-3A，35 文件 · 1,017 条全检 / 212 条精修）**；全库 **2,440 个 JSON 文件** 通过双层自动化质检（0 残留、0 术语冲突、0 语法与标签错误）。

---

## [v2026122001] - 2026-12-20（首个全量汉化包 · Full PC & PE）

**发布文件**：
- `MEOWPHISTO_zh-CN_Full_PC_v2026122001.zip`（Steam PC 端全量包，含完整 2,435 个 JSON、中文字体与 `config.json`）
- `MEOWPHISTO_zh-CN_Full_PE_v2026122001.zip`（Android PE 端全量包，含完整 2,435 个 JSON，精简 PC 字体，适配 Limbus Localizer 一键拉取）

### 里程碑总览（全剧情与 BGM 歌词 100% 三语精译闭环）
- **主线全 11 章**：序章《幽暗的森林》～ 第十章《身受凝视的》（含全部主线迷宫及第十章西西弗百货 RPG 探索全 161 文件）全部完成三语互证精译与人工审校封版。
- **全部间章 & 活动剧情**：3.5 章 ～ 9.5-2 全部间章、全 35 篇迷你剧情、历年愚人节特别剧情（含 2026 边狱幼儿园）、瓦尔普吉斯之夜 1～10 全线剧情及百货店彩蛋节点全部精译修缮完成。
- **专项文本与全部 17 首 BGM 歌词**：完成镜像迷宫奇遇事件、异想体观察日志/图鉴及全部 17 首曲目歌词三语精译（全系列 5 份《Sarajinae》ED 歌词统一 25 句母版并保留各章主角特色，清除社区谐音梗，修复 `Rendezvous` 跨行时间轴颠倒与 `Fly, My Wings` / 李箱原诗等核心错译）。
- **最新官方内容同步与质检**：完整收录截至 2026-12-17 全部官方实装内容（切磋琢春复刻与映射战斗、但丁笔记第 14～15 篇、图式构筑及近期全部新人格/E.G.O）；全库 2,435 个 JSON 文件通过自动化质检（0 残留、0 术语冲突、0 语法与标签错误）。

### 2026-12-22 全量包原地覆盖更新（包内版本 `v2026122201`）
- **全量 E.G.O 语音翻新闭环（A-1，14 文件 · 389 条全检 / 144 条精修）**：修复 18 处硬伤（堂吉诃德、浮士德套索主被动、鸿璐粉红欲望、良秀赤瞳与盲目、李箱狐雨与三千大世界、以实玛利五章决战人称、罗佳指定审判、辛克莱低泣、魔王希斯与小指父辈等），完整保留明日方舟联动玛恩纳与斯卡蒂原版彩蛋，完整版与分段字幕 100% 同步。
- **全量战斗对话气泡翻新闭环（A-2，4 待精修文件 · 1,014 条全检 / 139 条精修）**：修复 30 处硬伤（贾丘险境、憎恶女王起誓、鸿园君主权术与声纹、蜘蛛巢良秀主被动倒置、船长以实玛利分段音画错位、黑云会希斯时态、目灯格里高尔漏译安全、小指辛克莱必杀公文腔、黄蜂默尔索燃烧弹、黑派良秀与堂吉诃德主客/主语倒置、黑派鸿璐「默视」及赤红之神辛克莱去英文加戏与分段补全），同步润色名片 251 与中指剧情「即刻处刑」全库口径，完整保留狐雨希斯「开！」、憎恶女王「要用爱！」及狱儿园大舌头彩蛋。
- **主线与细节回炉精修**：完成第一、二章主线审校 22 处实义真虫 + `S111B` 9 处说话人修复；细化 9.5-2 与第十章「经验 / 经历」语义区分、统一第十章「6楼」楼层写法与楔子事务所人格剧情 `하나协会` 译名。

### 后续持续完善计划
- 全库播报员语音、历史人格语音、早期历史人格故事、早期及部分章节战斗技能/被动及历史 UI 文本将在后续版本中分批三语精译并持续更新，当前版本均可完整流畅游玩。

---

## [v2026121701] - 2026-12-17（增量补丁包 · Patch）

**发布文件**：`MEOWPHISTO_zh-CN_Patch_v2026121701.zip`（共 16 个文件）

### 新增内容
- **映射战斗][斗战射映 · 切磋琢春「醉手夜客」**：
  - 新增 `BossRaidUI-5.json`（4 条：切磋琢春横幅/头目标题与 99 回合规则说明弹窗）；
  - 扩充 `BattleKeywords-BossRaid.json` 与 `Bufs-BossRaid.json`（各 +16 条：映射[无音]、映射[无形]、苦难、谨遵师训、师父、精神觉醒、醉云、无念、护云、护云 - 春及醉手夜客士气低落/恐慌）；
  - 扩充 `Skills_Abnormality-BossRaid.json`（+23 条：醉手夜客、黑兽 - 巳、家主贾惜春映射战斗技能）与 `Passives-BossRaid.json`（+13 条：打蛇当先取其首、血滴成河、前东部十剑、伺机而动、好酒、醉睡浪浪、家主等）；
  - 扩充 `PanicInfo.json`（+1 条：`#1127` 醉手夜客）、`TutorialMainUIText.json`（+2 条：各战斗规定回合数教程）与 `UnlockCode-1.json`（+3 条：`#9130 / #913020 / #913021` 切磋琢春复刻及映射战斗解锁条件）。
- **但丁笔记第 15 篇**：新增 `StoryTheaterDanteNote_15.json`（4 条：黑派、红派、褐派、虚无派）与 `StoryTheaterDanteNoteDetail_15.json`（7 条：`DanteNoteDetail_187 ~ 193`，第十章四派、库存整理与西西弗塔、巨人与金枝设定）。
- **图式构筑 & 镜像迷宫**：
  - `LimtochessUI.json`（+2 条）：新增 `limtochess_final_ego_generic_shards`（E.G.O 通用碎片数量）与 `limtochess_notice_ego_tier_up`（E.G.O 异想解析阶段提升提示）；
  - `MirrorDungeonRentalName.json`（+1 条）：新增 `#41` 破裂租借编队名称。

### 存量机制与条目同步
- `LimtochessUI.json`：更新 `limtochess_egogrowth_notice_max`（「所有E.G.O均已达最高阶段。」）并清理 7 条上游废弃键。
- `Passives_Abnormality-a1c10p3.json`（`#148504` 完美保存）：同步移除上游已删除的回合开始充能触发段落。
- `Passives_Enemy-cultivation.json`（`#9102603` 倾听内在的自我…）：同步由「陷入混乱」改为「体力降至 70%」触发，并补充移除剩余混乱阈值描述。
- `Personalities.json`：同步移除上游已删除的 `#40401` 良秀图式构筑 Beta 外观投影条目。

---

## [v2026121001] - 2026-12-10（增量补丁包 · Patch）

**发布文件**：`MEOWPHISTO_zh-CN_Patch_v2026121001.zip`（共 71 个文件）

### 新增内容
- **新人格 / E.G.O / 播报员 / 外观投影**：
  - 新增人格 **黑兽 - 巳 魁首 默尔索**（`10516`，含技能/被动/状态、24 条语音与 118 条人格剧情 `StoryData/P10516.json`）；
  - 新增人格 **醉手夜客 辛克莱**（`11018`，含技能/被动/状态、24 条语音与 59 条人格剧情 `StoryData/P11018.json`）；
  - 新增 WAW E.G.O **污血泣泪 以实玛利**（`20811`，含技能/被动/状态与 6 条觉醒/侵蚀语音）；
  - 新增播报员 **醉手夜客**（`61`，32 条播报语音）与外观投影 **`[外形投影] 轻蔑，敬畏` 良秀**（`40401`）；
  - 补齐相关战斗气泡（52 条）、名片词条、扭蛋标题、商城礼包及单位关键词。
- **但丁笔记第 14 篇**：新增 `StoryTheaterDanteNote_14.json` 与 `StoryTheaterDanteNoteDetail_14.json`（第十章西西弗百货、西西弗刑、经验罐头、泉、新九人会等设定条目）。
- **8.5-1《切磋琢春》复刻活动与培养模式台词**：
  - 新增 7 个复刻事件、战斗技能、被动、状态与 E.G.O 饰品文件（`*-cultivation-re.json`、`EGOgift_cultivation-BokGak.json`）；
  - 新增 `ProjectGSSpeech.json`（贾惜春与辛克莱培养模式互动气泡 157 条）；
  - 补齐 `CultivationEvent.json`（+6）与 `TutorialMainUIText.json`（+23）复刻与困难难度说明。
- **镜像迷宫 8 & 图式构筑扩展**：
  - 新增 `Skills_Abnormality_Mirror8-extreme.json`（11 条）与 `PanicInfo-Mirror8.json`（1 条）；
  - 补齐 `Passives_Abnormality-mr8.json`（+41）、`BattleKeywords_Mirror8.json` / `Bufs_Mirror8.json`（+8）、`EGOgift_MirrorDungeon_8.json`（+5）与 `MirrorDungeonTheme-1.json`（+6：切磋琢春复刻、6 号线与 2 号线主题包等）；
  - 补齐 `LimtochessUI.json`（+102，含 E.G.O 通用碎片、E.G.O 异想解析、E.G.O 自动编队、再次挑战等系统 UI）、`SchemaCraftChoice.json`（+2）与 `Skills_Enemy-schema.json`（+1）。

### 存量机制与条目同步
- `BattleKeywords.json` / `Bufs.json`：扩充 `HeishouComboCountHonglu`（黑兽丸染）全黑兽连携强化条目，同步 `BurstPoison`（咒杀【剧毒】）描述与 `GoldBuffet` / `SoundOfStorm` 字段。
- `EGOgift_cultivation.json`：同步 `9821`（蒙蔽心扉的红布）新增鸿园的君主鸿璐专属效果、`9825`（切磋琢磨）新增家主候选人以实玛利专属效果。
- `LimtochessUI.json`：同步 4 条界面文案调整（含移除失效占位符）并清理 2 条官方废弃条目。
- `UnitKeyword.json` / `UnitKeyword-a1c9p3.json`：同步 11 条历史删除线头衔色值更新为 `#7d7d7d`。
- 同步 16 个存量战斗被动与技能文件（`Passives-BossRaid`、`Passives_Abnormality*`、`Passives_Assist*`、`Passives_Enemy*`、`Skills_Abnormality*`、`Skills_Assist*`、`Skills_Enemy-cultivation`、`BattleKeywords-cultivation` / `Bufs-cultivation`）的官方数值与触发条件修订。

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
