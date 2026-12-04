---
标题: "给水管推入式快接：不锈钢抓环咬管承力、O 形圈密封，按释放套后可拔管（对照气动快插 SMC KQ2）"
一级分类: "02-连接与紧固"
二级分类: ["管接头", "快插"]
应用产品: ["给水与采暖管道", "铜管、PEX、CPVC 等（以厂商认证为准）"]
材料: ["无铅抗脱锌黄铜壳体（SharkBite）", "316 不锈钢抓环", "氯胺耐受 EPDM O 形圈", "抓环亦见于其他厂的不锈钢齿圈"]
工艺: ["壳体机加工或铸造成型后装入卡套零件"]
标签: ["推入式快接", "抓环", "O形圈", "SharkBite", "给水管"]
难度: "进阶"
来源平台: "厂商技术文章"
来源链接: "https://www.sharkbite.com/sites/default/files/files/brass-push-installation-guide.pdf"
补充来源: ["https://www.sharkbite.com/us/en/resources/blog/service-and-repair/fitting-tips-guides/see-whats-inside-a-sharkbite-push-to-connect-fitting", "https://patents.google.com/patent/US9541228B2/en"]
收录日期: 2026-11-28
评分: 5
核实状态: "已核实"
封面图: "附件/sharkbite-cutaway-and-depth.jpg"
tags: ["结构案例", "卡扣", "推入式快接"]
---

# 给水管推入式快接：不锈钢抓环咬管承力、O 形圈密封，按释放套后可拔管（对照气动快插 SMC KQ2）

> [!summary] 一句话概述
> 给水管推入式快接把「抓住」和「密封」分成两件：不锈钢齿环咬住管壁承受拔出力，O 形圈负责密封；管子推到管止后才算接好。按压释放套撑开齿环后可以拔管。这和气管快插的塑料卡爪、也和液压平面阀的钢球锁不是同一套零件。

## 配图

![[附件/sharkbite-cutaway-and-depth.jpg]]
*图源：SharkBite Brass Push-to-Connect Installation Guide https://www.sharkbite.com/sites/default/files/files/brass-push-installation-guide.pdf 剖面页；从外到内标出释放套（release collar）、抓环（grab ring）、O 形圈保护套、O 形圈、管止和 PEX 内衬。左侧是插入深度表。*

![[附件/sharkbite-inside-diagram.jpg]]
*图源：SharkBite《See What's Inside a SharkBite Push-to-Connect Fitting》https://www.sharkbite.com/us/en/resources/blog/service-and-repair/fitting-tips-guides/see-whats-inside-a-sharkbite-push-to-connect-fitting ；同系列剖视图，说明管子依次经过释放套和 316 不锈钢抓环。*

![[附件/nibco-us9541228-fig1.png]]
*图源：NIBCO 专利 US9541228B2 https://patents.google.com/patent/US9541228B2/en 图 1；另一家厂商的推入式接头：壳体内有抓持环（带向内齿）和 O 形圈，功能同样是「齿环承力、密封圈密封」，但采用卡套式零件，细节与 SharkBite 不完全相同。专利图不是某一市售件的照片。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算、不换算成看似精确的值。

### 堆叠方案

方向：**管子从管口推入，依次经过释放套、抓环、O 形圈，直到管止**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（最外，管口） | 释放套 / 释放环 | 来源未给出塑料牌号 | 来源未给出壁厚；SharkBite 写释放套是凹陷的，以减少误触释放 | 轴向可推，把抓环齿撑开 | SharkBite 安装指南与「Inside」文 |
| L2 | 抓环（grab ring / gripping ring） | SharkBite：316 不锈钢；NIBCO 专利：金属，例如不锈钢 | 带向内、向插入方向倾斜的齿 | 齿允许管子推入，反向则咬住管壁 | 两家来源一致的功能分工 |
| L3 | O 形圈及保护/导向件 | SharkBite：耐氯胺 EPDM；NIBCO 专利为卡套上的 O 形圈（该专利还有第二道壳体–卡套密封圈） | 来源未给出截面尺寸 | 被压缩在管外壁与接头内壁之间 | SharkBite；NIBCO 专利摘要 |
| L4 | 管止（tube stop） | 与壳体一体或为内台阶 | 插入深度见下表（仅 SharkBite 给出） | 管子必须推到管止才算完成密封和连接 | SharkBite |
| L5 | 壳体 | SharkBite：无铅抗脱锌黄铜；符合 ASSE 1061、NSF/ANSI 61 与 372（该司自称） | 按公称尺寸分档 | 容纳上述零件 | SharkBite |
| L6（按管材） | PEX 内衬（stiffener） | 来源未给出 | 来源未给出壁厚 | 用于 PEX、PE-RT、SDR-9 HDPE，从内部撑住管壁，让 O 形圈在管外密封；铜管和 CPVC 不需要，但可以套在内衬外 | SharkBite 安装指南 |

剖面示意：

```mermaid
flowchart LR
  Pipe["管子"] --> Collar["释放套"]
  Collar --> Grab["不锈钢抓环：承力防拔"]
  Grab --> Oring["O 形圈：密封"]
  Oring --> Stop["管止：必须推到位"]
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 壳体 | 1 | 容纳内部零件并形成流道 | SharkBite：无铅抗脱锌黄铜 | SharkBite |
| 释放套 | 每端 1 | 拆卸时撑开抓环齿 | 来源未给出 | SharkBite |
| 抓环 | 每端 1 | 咬住管壁，承受拔出和内压引起的轴向力 | 316 不锈钢（SharkBite） | SharkBite；NIBCO 专利亦用带齿抓环 |
| O 形圈 | SharkBite 剖面上为每端 1；NIBCO 专利为管–卡套一道、卡套–壳体一道 | 密封 | EPDM（SharkBite） | 两家圈数不同，分列不折中 |
| PEX 内衬 | 视规格，常预装 | 支撑软管，保证外密封 | 来源未给出 | SharkBite |
| 专用拆卸夹或拆卸钳 | 按需 | 把释放套推向接头，撑开抓环 | 来源未给出 | SharkBite |

### 装配顺序

按 SharkBite 安装指南（NIBCO 专利只描述结构，不替代安装说明书）：

1. 把管子切方、去毛刺和碎屑，按该规格的插入深度在管外画线。
2. 管子先进入释放套，碰到抓环；再用力并稍加旋转，穿过 O 形圈保护套和 O 形圈，直到管止。
3. 只有管子穿过 O 形圈并到达管止，才形成可靠连接。检查深度标记应落到释放套端面 0.005 in（0.13 mm）以内。
4. 用手回拉，确认抓环已经咬住。
5. 拆卸必须用配套拆卸夹或拆卸钳压住释放套，使抓环齿张开，再旋转拉出管子。若管端已被齿咬出痕迹，应切掉伤段再用。

SharkBite 给出的插入深度（该指南表，单位按原文分列）：

| 接头规格 | 公称管径 | 管外径 | 插入深度 IN | 插入深度 MM |
| --- | --- | --- | --- | --- |
| 1/4 in. | 1/4 in. CTS | 3/8 in. | 0.82 | 21 |
| 3/8 in. | 3/8 in. CTS | 1/2 in. | 0.94 | 24 |
| 1/2 in. | 1/2 in. CTS | 5/8 in. | 0.95 | 24 |
| 5/8 in. | 5/8 in. CTS | 3/4 in. | 1.13 | 29 |
| 3/4 in. | 3/4 in. CTS | 7/8 in. | 1.10 | 28 |
| 1 in. | 1 in. CTS | 1-1/8 in. | 1.31 | 33 |
| 1-1/4 in. | 1-1/4 in. CTS | 1-3/8 in. | 1.88 | 48 |
| 1-1/2 in. | 1-1/2 in. CTS | 1-5/8 in. | 2.05 | 52 |
| 2 in. | 2 in. CTS | 2-1/8 in. | 2.19 | 56 |

> 表中 5/8 in. 的插入深度（1.13 in / 29 mm）大于 3/4 in.（1.10 in / 28 mm），按原文照抄，不「改顺」。这是 SharkBite 自家黄铜推入接头的表，不能当成所有品牌的通值。

### 受力与运动分析

- **受力路径**：内压和向外的拔出力由抓环齿传到壳体；液体密封只走 O 形圈与管外壁、壳体内壁之间的压缩面。SharkBite 把过程分成两段：第一段过释放套和抓环，第二段过 O 形圈到管止。「抓环承力、密封圈密封」与气动快插「卡爪咬气管、密封圈密封」在分工上相似，但给水管抓环是金属齿环咬硬管或衬管后的管壁，不是 SMC KQ2 那类卡爪瓣。
- **运动关系**：正常工作时管子相对接头不应再轴向滑动。拆卸时释放套轴向推进，把齿撑开，管子才恢复可拔出的自由度。
- **失效风险**：未推到管止会漏水或密封不完整（SharkBite 明文）。管端不方、有毛刺会伤 O 形圈。PEX 一类软管若不用内衬，O 形圈可能无法在管外压实。NIBCO 专利还指出多数推入接头结构较复杂、零件多，这是制造成本问题，不是使用步骤。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 功能分工 | 抓环防拔，O 形圈密封，二者不要互相代替 | SharkBite；NIBCO 专利背景同样写「几乎都用金属抓环 + 至少一道 O 形圈」 |
| 抓环方向 | 齿倾斜：允许推入、反向咬住 | SharkBite「Inside」文：angled 316 stainless steel grab ring |
| 必须到管止 | 只有过了 O 形圈并到达管止才算接好 | SharkBite 安装指南 |
| 插入深度 | 见上表，按规格从 0.82 in（21 mm）到 2.19 in（56 mm） | SharkBite 指南表。NIBCO 专利未给出对应表，故不合并 |
| 深度标记公差 | 标记应在释放套端面 0.005 in（0.13 mm）以内 | SharkBite 指南 |
| O 形圈数量 | SharkBite 剖面为每端一道管密封；NIBCO 专利为管–卡套与卡套–壳体两道 | 分列 |
| 适用管材（仅 SharkBite 本指南） | PEX（ASTM F876, CSA B137.5）、铜（ASTM B88）、CPVC（ASTM D2846, CSA B137.6）、PE-RT（ASTM F2769）、HDPE（SDR-9 ASTM D2737） | SharkBite。换品牌必须看该品牌认证，不外推 |
| 拆卸 | 必须用拆卸夹/钳推释放套，不能硬拔 | SharkBite |

## 优缺点

**优点**
- 现场不用焊接或压接钳（该类型接头的设计目标，NIBCO 专利背景亦如此表述）
- 承力件与密封件分开，材料可以分别选择（不锈钢齿 + 弹性体圈）
- 有释放套时可以返工，不必剪掉接头

**缺点 / 代价**
- 插入深度不够就会留下隐患，必须画线检查
- 软管需要内衬，零件更多
- 齿会在管外留下咬痕，拆下的管端往往要切掉
- 不同厂家内部卡套、O 形圈道数并不一样，不能按一张剖面维修所有品牌

## 可借鉴点

- 画给水快接剖面时，先标「齿环走力、O 形圈走密封」，再看有没有释放套和管止
- 把「推到管止」写成安装检查项，并按该品牌自己的深度表画线，不要借用 SharkBite 的毫米数去标别的牌子
- 与 SMC KQ2 气管快插对照：气管卡爪多是工程塑料瓣咬软管，工作压力和介质都不同；不要把气管的解锁套力或卡爪齿形抄到给水管上
- 与 ISO 16028 液压平面阀快换对照：那是钢球锁加双向截止阀，不是抓环 + O 形圈

## 与库中相似案例对比

| 对比项 | 本案例 | [[气动快插接头（SMC KQ2 一类）：卡爪咬管、密封圈密封，按解锁套后拔出]] | [[液压平面阀快速接头（ISO 16028）：双向截止阀与套筒钢球锁，区别于气管快插]] |
| --- | --- | --- | --- |
| 对象 | 给水管推入式：金属抓环 + O 形圈 | 气管快插：卡爪 + 密封圈 | 液压平面阀快换 |
| 承力件 | 不锈钢齿环咬管壁 | 卡爪瓣咬气管 | 钢球 + 套筒 |
| 密封 | EPDM 等 O 形圈（品牌而异） | 该篇的密封圈 | 平面阀密封，带截止 |
| 关系 | 本篇 | 分工相似但介质、卡爪材料和压力等级不同，不重写气管卡爪 | 完全不同的锁紧原理，只对照「都叫快换」 |

## 相关案例

- [[气动快插接头（SMC KQ2 一类）：卡爪咬管、密封圈密封，按解锁套后拔出]]
- [[液压平面阀快速接头（ISO 16028）：双向截止阀与套筒钢球锁，区别于气管快插]]
- [[鲁尔锁定接头：6% 锥面负责密封，螺纹与锁耳只负责保持]]
- 分类索引：[[02-连接与紧固 索引]]

## 来源与核实记录

- 主来源：[SharkBite Brass Push-to-Connect Installation Guide](https://www.sharkbite.com/sites/default/files/files/brass-push-installation-guide.pdf) 及同司介绍页 [See What's Inside a SharkBite Push-to-Connect Fitting](https://www.sharkbite.com/us/en/resources/blog/service-and-repair/fitting-tips-guides/see-whats-inside-a-sharkbite-push-to-connect-fitting)。2026-11-28 打开 PDF 与页面，核对零件顺序（释放套—316 不锈钢抓环—O 形圈保护套—EPDM O 形圈—管止—PEX 内衬）、插入深度表、0.005 in 深度标记和拆卸方法。John Guest 与 SharkBite 同属 RWC，不作为第二独立机构。
- 第二独立机构：[NIBCO 专利 US9541228B2](https://patents.google.com/patent/US9541228B2/en)。2026-11-28 打开 Google Patents 页，核对抓持环带向内齿、O 形圈密封，以及该专利采用两道 O 形圈加卡套的结构差异。专利说明的是 NIBCO 的结构原则，不是 SharkBite 产品图。
- 核实：2026-11-28 打开上述资料。对照库内 SMC KQ2 与 ISO 16028 两篇，只写给水管抓环 + O 形圈，不重写气管卡爪或液压钢球锁。
