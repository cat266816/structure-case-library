---
标题: "摩托罗拉 Razr（2020）铰链开缝与防尘策略：连续齿轮铰链与猫头凸轮，对照 Z Flip 尼龙刷"
一级分类: "03-转轴与铰链"
二级分类: ["折叠屏铰链", "防尘"]
应用产品: ["摩托罗拉 Razr 可折叠翻盖（2019 年发布、2020 年上市的那一代，不是 2024 款）"]
材料: ["齿轮、猫头凸轮、支撑板与弹簧（iFixit 对机械件的描述，未给牌号）", "柔性塑料 OLED 屏（iFixit：foldable plastic OLED）", "密封用 sticky goo（SlashGear 转述拆解，强调不是普通 glue）"]
工艺: ["未注明"]
标签: ["Razr", "折叠屏", "齿轮铰链", "凸轮", "开缝", "防尘"]
难度: "进阶"
来源平台: "iFixit"
来源链接: "https://www.ifixit.com/Teardown/Motorola+Razr+Teardown/130414"
补充来源: ["https://www.slashgear.com/motorola-razr-teardown-reveals-the-hinges-secrets-27611431/"]
收录日期: 2026-12-04
评分: 4
核实状态: "已核实（iFixit 指南 130414 JSON：2020 刀锋折叠，连续齿轮铰链、猫头凸轮、两块支撑板与弹簧，开合中途铰链与屏幕之间有缝；无官方 IP 等级，只有 splash-proof 纳米涂层表述。SlashGear 2020-02-27 为独立第二机构，转述 JerryRigEverything 拆解，写 sticky goo 防尘防潮，并把铰链说成 tiny clip——与 iFixit 的齿轮凸轮描述不一致，已在正文并列，不以 SlashGear 的简化取代 iFixit 的零件清单。未把 2024 款『并非防尘』套到本代）"
封面图: "附件/razr-hinge-exploded.jpg"
tags: ["结构案例"]
---

# 摩托罗拉 Razr（2020）铰链开缝与防尘策略：连续齿轮铰链与猫头凸轮，对照 Z Flip 尼龙刷

> [!summary] 一句话概述
> 2020 款摩托罗拉 Razr（不是 2024 款）用连续齿轮铰链让上下两半同步开合，再用猫头凸轮和两块支撑板在展开时把柔性屏撑紧、合上时让出大弯曲半径；开合中途，铰链和屏幕两侧会出现一条缝。它没有官方 IP 等级，防尘靠的也不是 Z Flip 那种尼龙刷，而是机内的走线保护和 SlashGear 所转述的 sticky goo。

## 配图

![[附件/razr-fold-gap.jpg]]
*图源：[iFixit《Motorola Razr Teardown》](https://www.ifixit.com/Teardown/Motorola+Razr+Teardown/130414) 步骤 3；折叠动作中途，铰链与屏幕两侧出现小缝。iFixit 写这条缝主要出现在中途，完全展开时并不明显，并拿它和第一代 Galaxy Fold 的缝作类比*

![[附件/razr-hinge-exploded.jpg]]
*图源：同上，步骤 10；连续齿轮铰链、猫头凸轮、两块支撑板和弹簧等机械件拆开后的形态*

![[附件/razr-hinge-gears.jpg]]
*图源：同上，步骤 10；齿轮用来让手机两半同步运动，iFixit 写这与 Galaxy Fold 的齿轮思路相似；两侧框架里的弹簧向中间的凸轮施压，用于保持打开或关闭，并在运动中提供阻力*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本篇只写 2019 发布、2020 拆解的那一代 Razr。不要把后来官方对 2024 款防尘的说法套过来。

### 堆叠方案

方向：**从外屏/转轴外观，到内部齿轮与凸轮，再到柔性 OLED 和上下两半机身。**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 外饰与铰链外观件 | 来源未给出 | 相对 2004 V3：宽 35%、重 118%（iFixit 与初代经典 Razr 比，不是结构厚度） | 外观包裹内部铰链 | iFixit 步骤 3 |
| L2 | 连续齿轮铰链（continuous geared hinge） | 未注明牌号 | 来源未给出模数、齿数 | 位于两半机身的中线，使两半同步转动 | iFixit 步骤 2、10 |
| L3 | 猫头凸轮（cat-head cam） | 未注明 | 来源未给出轮廓尺寸 | 在中间，与支撑板配合 | iFixit 步骤 10；并指向 Motorola 专利图来说明凸轮和支撑板如何保护 OLED，本批未把未打开的专利全文当已读来源 |
| L4 | 两块支撑板（support plates） | 未注明 | 来源未给出厚度 | 展开时支撑并绷紧柔性屏；合上时让开，给屏幕一个较大的弯曲半径，以减轻折痕 | iFixit 步骤 10 |
| L5 | 弹簧 | 未注明线径 | 来源未给出刚度 | 每半边框架里都有弹簧，向中间凸轮施压，用于保持开或关，并提供运动阻力 | iFixit 步骤 10 |
| L6 | 柔性 OLED | iFixit：6.2" foldable plastic OLED，2142×876，约 373 PPI | 合上时屏幕会向下滑进下巴区域收纳（X 光） | 厚排线从铰链中穿过，跨过第二块电池 | iFixit 步骤 1、2、8 |
| L7 | 防尘 / 防溅措施 | 无官方 IP 等级；Motorola 称 splash-proof with a water resistant nanocoating。SlashGear 转述：connectors hidden underneath circuit boards；sticky goo, not glue, keeps dust and moisture away | 来源未给出涂层厚度 | 不是尼龙毛刷封缝 | iFixit 步骤 1；SlashGear 2020-02-27 |

剖面示意：

```mermaid
flowchart TB
  TOP["上半机身"] --- G["连续齿轮：两半同步"]
  BOT["下半机身"] --- G
  SPR["两侧弹簧"] --> CAM["猫头凸轮"]
  CAM --> PL["两块支撑板"]
  PL -->|"展开：撑住并绷紧"| OLED["柔性 OLED"]
  PL -->|"合上：让出大弯曲半径"| OLED
  GAP["开合中途：铰链与屏幕两侧出现缝"] -.-> OLED
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 连续齿轮铰链 | 1 组 | 两半同步开合 | 未注明 | iFixit 步骤 10 |
| 猫头凸轮 | 1 | 与支撑板一起改变屏幕支撑状态 | 未注明 | iFixit 步骤 10 |
| 支撑板 | 2 | 展开支撑、合上让位 | 未注明 | iFixit 步骤 10 |
| 弹簧 | 每半边框架内（文中为 springs embedded in each side of the frame） | 保持开/关并提供阻力 | 未注明 | iFixit 步骤 10 |
| 过铰链排线 | 1 束厚排线 | 连接两半电路 | 未注明 | iFixit 步骤 8 |
| 电池 | 两块，容量合计 2510 mAh / 9.7 Wh（4.7 Wh + 4.8 Wh） | 分置两半 | 未注明化学体系以外的细节 | iFixit 步骤 6、9 |

SlashGear 把铰链称为「实际上只是把两半抓在一起的 tiny clip」，并与 Z Flip 上「复杂、异形」的铰链作对比。这与 iFixit 步骤 10 列出的齿轮、凸轮、支撑板和弹簧不是同一粒度的描述。本篇零件清单以 iFixit 拆出的机械件为准，把 SlashGear 的说法保留在来源对照里，不删改任何一方，也不用「tiny clip」替换上述零件。

### 装配顺序

> 来源是拆解，按拆解反推，且整机可维修性被 iFixit 评为很低。

1. 先在 X 光下确认齿轮铰链和屏幕滑入下巴的运动（iFixit 步骤 2）。
2. 上下两半的电路、电池和排线必须在铰链两侧就位，厚排线穿过铰链区。
3. 齿轮、凸轮、支撑板和弹簧在转轴中线装配，使展开时支撑板托住屏幕、合上时让出半径。
4. 连接器被藏在电路板下方，并使用 sticky goo 之类的材料处理尘土和潮气（SlashGear 转述）。
5. 最后封装外观。iFixit 写第一代把可维修性排在后面，显示模组官方更换报价曾写 299 美元，不等于用户可自行换铰链。

### 受力与运动分析

- **受力路径**：开合时手指力矩经两半机身进入齿轮，齿轮强制同步。弹簧压凸轮，提供开、关两端的保持和中途阻力。支撑板把屏幕的局部载荷散到铰链机构上；合上时屏幕改走大半径，避免在死折处集中弯矩（iFixit）。
- **运动关系**：两半同步转动；屏幕在合上过程中还会向下巴滑动。中途出现侧缝，完全展开时这条缝「doesn't plague the Razr in open configuration」（iFixit）。
- **失效风险**：中途的缝被 iFixit 拿来和早期 Fold 的进尘风险类比，但本篇没有把 2024 款的防尘结论写过来。无 IP 等级，纳米涂层和 goo 能防到什么粒径，来源未给出。排线从铰链穿过，是拆修时的薄弱点。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 铰链类型 | 连续齿轮铰链 + 猫头凸轮 + 两块支撑板 + 弹簧 | iFixit 步骤 10 |
| 侧缝 | 主要出现在折叠中途，完全展开时不明显 | iFixit 步骤 3 |
| 屏幕运动 | 合上时柔性屏向下滑进下巴 | iFixit 步骤 2 |
| 防护 | 无官方 IP；splash-proof 纳米涂层；SlashGear：sticky goo，不是普通 glue | iFixit 步骤 1；SlashGear |
| 与 Z Flip 尼龙刷 | 本篇打开的 2020 资料没有写 Razr 使用尼龙防尘刷。库内 Z Flip 篇的 Sweeper 不能搬到本机上 | 对照要求 |
| 2024 款防尘声明 | 未打开 2024 官方资料，不套用 | 简报要求 |

## 优缺点

**优点**
- 齿轮同步，避免两半不同步撕屏幕
- 凸轮和支撑板按开合状态改变支撑，合上让出大半径，有利于保护柔性屏
- 弹簧提供开、关保持，不必另做全程扭力铰链

**缺点 / 代价**
- 开合中途有侧缝，进尘路径比「刷子封缝」更直
- 无 IP 等级，goo 和纳米涂层的防护边界来源未给出
- 机构零件多，可维修性差
- 第二机构对铰链的简化描述与拆解零件清单不一致，引用时必须并列，不能二选一抹掉

## 可借鉴点

- **同步和撑屏是两套事**：齿轮管两半一起走，凸轮和支撑板管屏幕的半径与张紧
- **侧缝要按「中途最危险」来评**：完全展开看不见缝，不等于运动过程中不暴露
- **不要把另一代或另一品牌的防尘方案抄过来**：Z Flip 的尼龙刷、2024 款的官方表述，都要各自打开来源
- 有冲突的二手转述（tiny clip）要保留原文，不要改写成自己更想要的结构

## 与库中相似案例对比

| 对比项 | 本案例（2020 Razr） | [[三星 Galaxy Z Flip 铰链与尼龙防尘刷]] | [[三星 Galaxy Fold 一代铰链与屏幕支撑结构]] |
| --- | --- | --- | --- |
| 铰链 | 连续齿轮 + 猫头凸轮 + 支撑板 + 弹簧 | 以该篇的 Flip 铰链与 Sweeper 为准 | U 形等该篇已写结构 |
| 防尘 | 无尼龙刷记载；侧缝 + 纳米涂层 + goo | 尼龙防尘刷扫缝 | 早期缝的风险，iFixit 拿来类比本机中途缝 |
| 屏幕 | 合上滑入下巴，让出大半径 | 按 Flip 篇 | 按 Fold 一代篇 |
| 年代 | 仅 2020 款 | Z Flip | Fold 一代 |

## 相关案例

- [[三星 Galaxy Z Flip 铰链与尼龙防尘刷]]
- [[三星 Galaxy Fold 一代铰链与屏幕支撑结构]]
- [[三星 Galaxy Z Fold3 折叠屏防水结构]]
- 分类索引：[[03-转轴与铰链 索引]]

## 来源与核实记录

- 主来源：[iFixit《Motorola Razr Teardown》](https://www.ifixit.com/Teardown/Motorola+Razr+Teardown/130414)（指南 130414）——连续齿轮铰链、猫头凸轮、支撑板、弹簧、中途侧缝、无 IP、屏幕滑入下巴
- 独立第二来源：[SlashGear《Motorola Razr Teardown Reveals The Hinge's Secrets》](https://www.slashgear.com/motorola-razr-teardown-reveals-the-hinges-secrets-27611431/)（JC Torres，2020-02-27）——转述 JerryRigEverything：sticky goo 防尘防潮、连接器藏在板下；同时把铰链称为 tiny clip，已与 iFixit 零件清单对照并保留分歧
- 排除：GSMArena 本批为 Turnstile 验证页，未引用；未打开 2024 官方防尘说明
- 核实：2026-12-04 打开 iFixit JSON 与 SlashGear 正文。未把 2024 资料套到 2020 拆解上。
