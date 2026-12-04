---
标题: "汽车连接器的 TPA 与 CPA 二次锁：TPA 防止端子回退，CPA 在对配后锁住主锁（对照壳体一次锁与 FPC 翻盖锁）"
一级分类: "02-连接与紧固"
二级分类: ["连接器", "二次锁"]
应用产品: ["汽车线束连接器", "密封型混合连接器"]
材料: ["PBT-GF15（Yazaki 部分 CPA 壳体举例）", "其他壳体材料来源未统一给出"]
工艺: ["注塑壳体", "端子压接后插入"]
标签: ["TPA", "CPA", "二次锁", "汽车连接器", "端子保持"]
难度: "进阶"
来源平台: "厂商技术文章"
来源链接: "https://connector.yazaki-group.com/common/ProductImage/manual/7158-3035YPES-15-604_MANUAL.pdf"
补充来源: ["https://www.aptiv.com/docs/default-source/default-document-library/cts-1-2-sensomate-2w-10w.pdf"]
收录日期: 2026-11-28
评分: 5
核实状态: "已核实"
封面图: "附件/aptiv-tpa-cpa-types.jpg"
tags: ["结构案例", "卡扣", "TPA", "CPA"]
---

# 汽车连接器的 TPA 与 CPA 二次锁：TPA 防止端子回退，CPA 在对配后锁住主锁（对照壳体一次锁与 FPC 翻盖锁）

> [!summary] 一句话概述
> TPA（端子位置保证）和 CPA（连接器位置保证）是两件不同的二次锁：TPA 在端子插到位后挡住端子回退；CPA 只在公母完全对配后才能从预锁推到终锁，并卡住壳体主锁，防止意外开锁。

## 配图

![[附件/aptiv-tpa-cpa-types.jpg]]
*图源：Aptiv《CTS 1.2 SensoMate Connection System》公开产品资料 https://www.aptiv.com/docs/default-source/default-document-library/cts-1-2-sensomate-2w-10w.pdf 第 9 页；爆炸图把灰色/黑色的 TPA 和红色的 CPA Type 1 / Type 2 画成两件独立零件。TPA 标注用于端子保持，CPA 装在壳体上。*

![[附件/yazaki-cpa-picture35.jpg]]
*图源：Yazaki《2P/3P/4P 1.5 / 9.5 System Sealed Hybrid Connector》处理手册 YPES-15-607 第 39 页 https://connector.yazaki-group.com/common/ProductImage/manual/7158-3035YPES-15-604_MANUAL.pdf ；Picture 35 对配后把 CPA 推到终锁，Picture 36 拆开前必须先把 CPA 退回预锁，再按主锁、拔出。*

![[附件/yazaki-cpa-mating-pic35.jpg]]
*图源：同上手册第 38 页；条文写明：公母完全对配并锁死后才能把 CPA 从预锁推到终锁；未插到位时推不动 CPA。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算、不换算成看似精确的值。

### 堆叠方案

方向：**从端子、TPA（端子二次锁）到壳体主锁，再到 CPA（连接器二次锁）**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 端子（contact / terminal） | 来源未给出统一材料 | 本页资料未给出端子截面；Aptiv 针对 1.2 mm 界面 | 一次锁（壳体倒钩/锁矛）先抓住端子 | Aptiv「primary locking lance」；Yazaki 要求端子插完、前保持在终锁 |
| L2 | TPA / 前保持（front holder、spacer） | 来源未给出 | 来源未给出行程毫米数 | 端子到位后推到终锁，挡住端子回退；不到位则合不上 | Aptiv 爆炸图中的 TPA；Yazaki 称 front holder，德文对照为「Kontakt Sekundärverriegelung」，文中也使用 TPA |
| L3 | 壳体主锁（locking arm） | 注塑壳体 | 来源未给出钩高 | 公母插合时主锁扣合，发出可听见的锁止声 | Yazaki 第 38 页：听到 CLICK 后主锁啮合 |
| L4 | CPA | Yazaki 部分型号壳体举例为 PBT-GF15 | 来源未给出推程 | 预锁位出厂/对配前保持；对配后再推到终锁，使主锁无法被抬起 | Yazaki 2.3.5 及 Picture 35–36；Aptiv CPA Type 1 / Type 2 |

剖面示意：

```mermaid
flowchart TB
  Term["端子插入腔体"] --> Primary["壳体一次锁（锁矛/倒钩）"]
  Primary --> TPA["TPA / 前保持推到终锁：挡住端子回退"]
  TPA --> Mate["公母对配，主锁扣合"]
  Mate --> CPA["CPA 从预锁推到终锁：卡住主锁"]
  CPA -.->|"未完全对配"| Block["CPA 推不到终锁，作为对配检查"]
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 端子 | 视孔位数 | 电连接 | 来源未给出 | Yazaki、Aptiv |
| TPA / 前保持 | 通常 1（视系列） | 端子位置保证，防止半插入和回退 | 来源未给出 | Aptiv 爆炸图；Yazaki front holder |
| 壳体及主锁臂 | 公、母各 1 | 对配定位与一次锁 | 注塑 | Yazaki locking arm |
| CPA | 0 或 1（Yazaki 写 optional） | 连接器位置保证，锁住已对配的主锁 | 部分 Yazaki 型号：PBT-GF15 | Yazaki 2.3.5；Aptiv CPA Type 1/2 |
| 密封件（如有） | 视系列 | 防水密封，不是二次锁 | Aptiv 写密封可到 150°C / 175°C 使用 | Aptiv 第 9 页。密封与 TPA/CPA 不要混为一件 |

### 装配顺序

按 Yazaki 手册（并与 Aptiv 的零件分工对照）：

1. 把压接好的端子插入对应腔体，直到一次锁抓住。
2. 将前保持 / TPA 从预锁推到终锁。Yazaki 写：对配前，前保持必须已在终锁，CPA（若有）仍留在预锁。
3. 直线插入公母壳体，直到听到锁止声，主锁啮合。不要掰着主锁去对配，也不要只推 CPA 来「帮忙插到位」（Yazaki 注意事项）。
4. 确认完全对配后，把 CPA 从预锁推到终锁。此时主锁臂无法被抬起，公母不能被拉开。如果没有完全对配，CPA 推不到终锁。
5. 轻拉连接器，确认已经锁住。
6. 拆开顺序相反：先把 CPA 按箭头从终锁退回预锁，再按主锁，然后拔出（Picture 36）。不要只拽导线。

> Yazaki 手册给的是该混合密封系列的步骤；Aptiv 资料是 CTS 1.2 产品分解，没有逐步工步图，但同样把 TPA 和 CPA 画成两件。

### 受力与运动分析

- **受力路径**：端子受导线拉力时，先由壳体一次锁（锁矛）承受，TPA 在端子到位后从后方或侧向挡住，避免一次锁失效或半插入时端子回退。公母之间的拔脱力由主锁承担；CPA 不代替主锁传力，而是限制主锁臂被按开。
- **运动关系**：TPA 相对壳体有预锁 / 终锁两个位置，运动方向沿壳体前后或按该系列规定的推入方向。CPA 同样有预锁 / 终锁；终锁后锁住主锁臂的抬起自由度。Yazaki 德英对照把 CPA 称为「Gehäuse Sekundärverriegelung」（壳体二次锁），把前保持称为端子二次锁，二者层级不同。
- **失效风险**：只装一次锁、TPA 停在预锁，可能出现退针。对配未到位却强行压 CPA，Yazaki 写此时应该推不动；若结构被破坏则失去「对配检查」作用（推断需标注）。Aptiv 另有 Smart Lock，把原来分三步的 CPA 解锁合成一步，属于该司的 CPA 操作变体，不是 TPA。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| TPA 是什么 | 端子位置保证：提高端子保持，防止未插到位或回退 | Aptiv 爆炸图标注 TPA「terminal retention」；Yazaki 前保持 / TPA 须在终锁才能对配 |
| CPA 是什么 | 连接器位置保证：检查是否已对配，并阻止主锁被抬起 | Yazaki 2.3.5：「Checks if connector is in mated position」 |
| 二者不是同一零件 | Aptiv 把 TPA 和 CPA 分开放在爆炸图两侧；Yazaki 对配前 TPA 终锁、CPA 仍预锁 | 两份来源一致，不混用 |
| 对配互锁 | 未完全对配时，无法把 CPA 从预锁推到终锁 | Yazaki 第 38–39 页 |
| 拆开顺序 | 先把 CPA 退回预锁，再按主锁拔出 | Yazaki Picture 36 |
| CPA 解锁步骤（仅 Aptiv 系列） | 原文 CPA：按 CPA、解锁 CPA、再解锁连接器，共 3 步；Aptiv Smart Lock CPA：1 步同时解锁 CPA 和连接器 | Aptiv「Patented Smart Locking System」。这是 Aptiv 的操作差异，不要写成所有供应商的通则 |
| 预锁保留 | 对配完成前 CPA 必须留在预锁 | Yazaki |

> 本次打开的两份资料都没有给出 TPA/CPA 的统一推程毫米数，一律写「来源未给出」，不引用二手网页上的行程数字。

## 优缺点

**优点**
- 把「端子有没有插到底」和「公母有没有对配死」分成两个可检查的机械步骤
- CPA 推不到终锁，本身就是对配不良的提示（Yazaki）
- 主锁被 CPA 挡住后，不容易因误碰或振动被按开

**缺点 / 代价**
- 零件和工步增加，漏推 TPA 或 CPA 停在预锁都会留下隐患
- 系列之间 TPA 可能叫 front holder、spacer 或 ISL，图纸名称要按供应商核对
- CPA 操作细节并不统一（Aptiv 的 Smart Lock 与「原 3 步 CPA」不同）

## 可借鉴点

- 评审汽车连接器时，先在爆炸图里分别指出：一次锁在哪、TPA 挡的是端子、CPA 挡的是主锁臂
- 工艺卡上把「TPA 到终锁、CPA 仍预锁」写成对配前的放行条件
- 拆解或返修必须先退 CPA，再按主锁，避免撬坏锁臂
- 与 FPC 翻盖锁对照：翻盖锁压的是排线与端子的接触，不是线束端子的防退，也不是公母壳体的二次锁

## 与库中相似案例对比

| 对比项 | 本案例 | [[FPC 翻盖锁扣连接器：IRISO 三类锁与 Hirose FH12 前翻盖 ZIF]] | [[卡扣三种基本形式：悬臂、环形、扭转]] |
| --- | --- | --- | --- |
| 对象 | 汽车连接器 TPA 与 CPA 两件二次锁 | FPC 连接器的翻盖压紧 | 卡扣几何分类 |
| 锁的对象 | TPA 锁端子，CPA 锁已对配的主锁 | 锁住排线与接触 | 一般悬臂/环形/扭转 |
| 关键动作 | 预锁 / 终锁两档，未对配则 CPA 推不到 | 翻开或闭合盖 | 不涉及二次锁工步 |
| 关系 | 本篇 | 同是连接器锁，对象和几何都不同 | 只作分类背景 |

## 相关案例

- [[FPC 翻盖锁扣连接器：IRISO 三类锁与 Hirose FH12 前翻盖 ZIF]]
- [[SODIMM 双侧释放卡扣：斜插入槽后下压锁止（对照焊接 LPDDR）]]
- 分类索引：[[02-连接与紧固 索引]]

## 来源与核实记录

- 主来源：[Yazaki《2P/3P/4P 1.5 / 9.5 System Sealed Hybrid Connector》处理手册](https://connector.yazaki-group.com/common/ProductImage/manual/7158-3035YPES-15-604_MANUAL.pdf)（文档号 YPES-15-607，47 页，英德对照）。2026-11-28 打开该 PDF，核对 2.3.5 CPA 定义、前保持 / TPA 预锁与终锁、第 38–39 页对配与解锁步骤及 Picture 35、36。
- 第二独立机构：[Aptiv《CTS 1.2 SensoMate Connection System》](https://www.aptiv.com/docs/default-source/default-document-library/cts-1-2-sensomate-2w-10w.pdf)（Aptiv 网站公开产品资料，15 页）。2026-11-28 打开 PDF，核对第 9 页爆炸图将 TPA 与 CPA 画成两件、一次锁矛，以及 Smart Lock CPA 与原 3 步 CPA 的操作差别。页脚虽印有 Confidential，但文件来自 Aptiv 公开文档目录，本篇只采用其中已印出的产品分解和操作说明。
- 已打开但降权：weupconnector.com 一篇 CPA vs TPA 介绍偏采购导购口吻，不引用其独有表述或数字。Molex 中文应用规范多次超时未打开，不引用。知乎相关页未能打开正文。
- 核实：2026-11-28 打开上述 PDF。TPA 与 CPA 始终分列，不写成一个零件。对照 FPC 翻盖锁与壳体一次锁，不重写那些结构。
