---
标题: "注塑外壳里的 PCB 导槽：Hammond 1591 槽宽与 CamdenBoss 一体导槽"
一级分类: "01-壳体与外观件"
二级分类: ["PCB 安装与导槽"]
应用产品: ["小型塑料电子设备外壳", "通用 ABS/PC 接线盒与仪器盒"]
材料: ["FRABS（UL94-V0）或聚碳酸酯（Hammond 1591C）", "高冲击 ABS（CamdenBoss 2000 系列，盖与底座）"]
工艺: ["注塑", "装配"]
标签: ["PCB导槽", "卡槽", "注塑外壳", "Hammond 1591", "CamdenBoss"]
难度: "入门"
来源平台: "厂商技术文章"
来源链接: "https://www.hammfg.com/files/parts/pdf/1591CGY.pdf"
补充来源: ["https://www.farnell.com/datasheets/2000126.pdf", "https://www.enclosuresolutions.co.uk/wp-content/uploads/2023/03/BIM2000_series_D.pdf"]
收录日期: 2026-12-04
评分: 4
核实状态: "已核实（已打开 Hammond 1591C 外形图 PDF，REV 06.16.2023：导槽高度 30.91 mm、导槽深度 1.00 mm、槽宽 2.08 mm、导槽宽度 3.01 mm，以及 1591Z 卡适配器说明书：推荐 PCB 厚度 1.5–1.75 mm、卡扣对齐盒内槽后插入、卡子在距盒顶 2.1–2.5 mm 处剪断；已打开 CamdenBoss 2000 Series 资料页，明确 Integral card guides / mounting guides accept 1.6 mm PCBs，并可用随机 PCB 适配器水平安装。两家为独立外壳厂商。Hammond 产品 HTML 本轮 403，参数以已打开的 PDF 为准。本篇对照库内铝合金挤出外壳的 PCB 导轨槽，只写注塑壳体上的一体导槽与卡适配器。）"
封面图: "附件/hammond-1591c-pcb-card-guides.jpg"
tags: ["结构案例", "PCB导槽", "注塑外壳", "Hammond", "CamdenBoss"]
---

# 注塑外壳里的 PCB 导槽：Hammond 1591 槽宽与 CamdenBoss 一体导槽

> [!summary] 一句话概述
> 小型注塑电子设备外壳可以在盒内侧壁一体做出 PCB 导槽，让电路板沿槽滑入并被槽壁夹持：Hammond 1591C 给出槽深 1.00 mm、槽宽 2.08 mm 等尺寸，也可用 1591Z 卡适配器夹 1.5–1.75 mm 板后再插入槽中；CamdenBoss 2000 系列则把一体导槽写成接受 1.6 mm PCB，并另配水平安装用适配器。这不是铝挤出型材里拉出来的长导轨。

## 配图

![[附件/hammond-1591c-pcb-card-guides.jpg]]
*图源：[Hammond Manufacturing 1591C 外形图](https://www.hammondmfg.com/) PDF（Title: 1591C.idw，REV 06.16.2023，已打开）。DETAIL C / DETAIL D 标出 GUIDE HEIGHT 30.91 mm、GUIDE DEPTH 1.00 mm、SLOT WIDTH 2.08 mm、GUIDE WIDTH 3.01 mm；盒内长 113.53 mm、内宽 58.53 mm、内高 35.90 mm。材料为 FRABS 或聚碳酸酯，盖板用 M3-0.5 螺丝，推荐扭矩 35.5–42.5 ozf·in（25–30 cN·m）*

![[附件/hammond-1591z-card-adaptor-assembly.jpg]]
*图源：Hammond「1591C WITH CLIPS / CARD ADAPTOR INSTRUCTIONS」PDF（已打开）。步骤：1）把卡适配器装在同一高度的 PCB 上，推荐板厚 1.5–1.75 mm；2）将卡上的小凸耳对齐盒内槽，整板插入；3）在距盒顶 2.1–2.5 mm 处剪断卡子；4）按 42–57 ozf·in（30–40 cN·m）拧盖螺丝。配件号 1591Z6 / Z50 / Z100*

![[附件/camdenboss-bim2000-integral-card-guides.jpg]]
*图源：[CamdenBoss 2000 Series General Purpose ABS Cases](https://www.farnell.com/datasheets/2000126.pdf) 资料页（页脚 camdenboss.com，已打开 Farnell 转载 PDF）。要点原文：Integral card guides accept 1.6mm PCBs；Integral mounting guides to accept 1.6mm PCB's；并提供 PCB Adaptors 作水平安装。盖与底座为高冲击 ABS，IP54，盖用 4 颗 M3 螺丝拧入底座铜嵌件*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」。两家的槽宽并不写成同一张通用表，按来源分列。

### 堆叠方案

方向：**从盒口向盒底看，PCB 沿左右侧壁导槽滑入**（1591 直立滑入；CamdenBoss 也可改用适配器水平安装）。

| 层级 | 零件/特征 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（最外） | 注塑盒体侧壁 | 1591C：FRABS UL94-V0 或 PC；CamdenBoss 2000：高冲击 ABS，耐温至 85°C（资料页） | 1591C 内宽 58.53 mm、内长 113.53 mm、内高 35.90 mm；壁厚来源未单独给出「公称壁」一栏，剖面中可见外侧相关尺寸（如顶部外观宽 120.00 mm 等） | 一体注塑 | Hammond 1591C 图；CamdenBoss 规格表 |
| L2 | 一体 PCB 导槽（两侧相对） | 与盒体相同 | Hammond：槽深（GUIDE DEPTH）1.00 mm，槽宽（SLOT WIDTH）2.08 mm，导槽宽度（GUIDE WIDTH）3.01 mm，导槽高度（GUIDE HEIGHT）30.91 mm。CamdenBoss：一体导槽接受 1.6 mm PCB，槽深、槽宽数值该资料页未另给 | 与侧壁一体成型 | Hammond DETAIL D；CamdenBoss 要点列表 |
| L3 | PCB | 来源未给出层数与 Tg | Hammond 适配器路径：推荐板厚 1.5–1.75 mm。CamdenBoss：1.6 mm。直接插入 1591 槽时，槽宽为 2.08 mm，板与槽的单边间隙来源未单独计算 | 沿导槽滑入；或先装卡适配器再入槽 | Hammond 1591Z 说明书；CamdenBoss |
| L4 | 可选卡适配器 / PCB 适配器 | Hammond 1591Z 系列（材料来源未给出）；CamdenBoss 随机 PCB Adaptors | Hammond：卡子在距盒顶 2.1–2.5 mm 处剪齐 | 卡耳对齐盒内槽；水平安装时用适配器把板托在槽外高度 | 两家说明书 |
| L5 | 盒盖与螺丝 | 1591 含预埋黄铜嵌件，M3-0.5×10 盖螺丝；CamdenBoss 底座铜嵌件 + 4 颗 M3 | 1591 单盖扭矩 35.5–42.5 ozf·in（25–30 cN·m）；使用卡适配器后的盖扭矩 42–57 ozf·in（30–40 cN·m） | 螺丝锁盖，限制 PCB 沿槽向外脱出（推断：盖压住开口端，来源未画「盖压板」细节） | Hammond 两份 PDF |

剖面示意：

```mermaid
flowchart TB
  Wall["L1 注塑侧壁"] --> Guide["L2 一体导槽\n1591：槽宽 2.08 mm、槽深 1.00 mm\nCamdenBoss：接受 1.6 mm 板"]
  Guide --> PCB["L3 PCB 沿槽滑入"]
  PCB --> Clip["L4 可选卡适配器（1.5–1.75 mm 板，Hammond）"]
  PCB --> Lid["L5 盒盖螺丝锁紧"]
```

### 零件清单

| 零件/特征 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 盒体 | 1 | 提供内腔和两侧导槽 | FRABS/PC 或 ABS | 两家产品页 |
| 一体导槽 | 两侧成对，槽的条数随盒内高度/宽度布置（1591 剖面可见多条平行筋/槽） | 导向并夹持 PCB 边缘 | 与盒一体 | Hammond 剖面 B-B、DETAIL C |
| PCB | 1（或按槽位多层，来源未规定必须几层） | 电路载体 | 来源未给出 | — |
| 卡适配器 | Hammond 可选 6/50/100 包；CamdenBoss 资料写标准配置包含 PCB 适配器 | 把非「刚好入槽」的板接到槽上，或改为水平安装 | 来源未给出 | 1591Z；CamdenBoss |
| 盒盖、螺丝、铜嵌件 | 1591 购买组件含盒、盖、4 颗盖螺丝和预装铜嵌件 | 封闭与锁紧 | 盖材料随颜色型号；嵌件为黄铜（1591 图注 pre-installed brass inserts） | Hammond 1591C NOTE |

### 装配顺序

按 Hammond 1591Z 说明书的四步（已打开）：

1. 若使用卡适配器：把卡装在 PCB 同一高度上，板厚落在 1.5–1.75 mm。
2. 将卡上所有小凸耳对齐盒内的槽，把 PCB 组件插入盒中。
3. 在距盒顶 2.1–2.5 mm 处剪断伸出的卡子，避免干涉盖板。
4. 装盖并拧到说明书给出的扭矩。

不使用适配器、板边缘直接进槽时，来源未另写步骤，按结构推断为：对正两侧槽口，沿导槽滑入至预定深度，再装盖。CamdenBoss 水平安装时改用随机 PCB 适配器，细节尺寸该资料页未给出。

### 受力与运动分析

- **受力路径**：板的重量和振动先到板边缘，再传到导槽侧壁，进入盒体；盖螺丝把开口端封住。卡适配器时，载荷先经过卡的凸耳再入槽。来源未给出振动或冲击试验值。
- **运动关系**：插入过程是沿槽的滑动；到位后应无工作运动。槽与板的间隙过大会晃，过小会插不进——1591 给出了槽宽 2.08 mm 和适配器推荐板厚，但未给出「直接入槽」的板厚窗口计算公式。
- **失效风险**：板太厚进不了槽或刮伤；卡子不剪齐会顶盖；扭矩过大可能损坏塑料或嵌件（来源只给推荐扭矩，未给破坏扭矩）。导槽是薄筋，推断（标注推断）在板频繁插拔时可能磨损，来源未写寿命。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 1591 导槽几何 | 槽深 1.00 mm，槽宽 2.08 mm，导槽宽度 3.01 mm，导槽高度 30.91 mm | Hammond 1591C DETAIL C/D |
| 1591 内腔 | 内长 113.53 mm，内宽 58.53 mm，内高 35.90 mm（型号 1591C） | 同上 |
| 1591Z 板厚 | 推荐 1.5–1.75 mm | 1591Z 说明书第 1 步 |
| 卡子修剪 | 距盒顶 2.1–2.5 mm | 1591Z 第 3 步 |
| 盖扭矩 | 仅盖组件：35.5–42.5 ozf·in（25–30 cN·m）；使用卡适配器后：42–57 ozf·in（30–40 cN·m） | 1591C 图注；1591Z 第 4 步 |
| CamdenBoss 导槽 | 一体导槽接受 1.6 mm PCB；另配 PCB 适配器做水平安装 | CamdenBoss 2000 系列要点（两处表述：card guides / mounting guides） |
| 材料 | 1591：FRABS UL94-V0 或透明/半透明 PC 等颜色型号；CamdenBoss：盖与底座高冲击 ABS，IP54，工作温度至 85°C | 各自资料 |
| 自设计注塑导槽的通用壁厚比 | 来源未给出（本篇只用已打开的两家产品尺寸，不估算 0.5–0.6 倍壁厚一类未在这两份资料出现的数） | — |

## 优缺点

**优点**
- 导槽与壳体一次注出，不需要额外金属导轨或大量支柱，装配是「对槽推入」。
- Hammond 把槽宽、槽深和适配器板厚都给到了可画图的毫米数；CamdenBoss 把目标板厚直接写成 1.6 mm，便于按标准板选型。
- 适配器路径可以兼容板宽或安装方向变化，而不必改模具开一套新槽距。

**缺点 / 代价**
- 一体槽把板厚和板宽限制在型腔里，换更厚的板或非标准宽度往往要靠适配器或改模。
- CamdenBoss 资料页没有给出与 1591 同等级的槽宽、槽深标注，自画「等同 1.6 mm 导槽」时仍缺详细剖面。
- 导槽占用内侧壁空间，对很紧的元件布局可能干涉，来源未给元件到槽的最小距离。

## 可借鉴点

- 自设计注塑盒时，先定 PCB 厚度（1.6 mm 或 1.5–1.75 mm 这一档），再决定槽宽；不要先画一个「大概的槽」再让板去凑。
- 需要多种板厚时，优先采用「盒内标准槽 + 卡适配器」，而不是在同一侧壁开好几种槽宽。
- 图纸上单独标出槽深、槽宽、导槽高度和盒口到槽顶的距离，并注明盖子是否会碰到未剪齐的卡子。
- 锁盖扭矩按厂商值，不要把「手感拧紧」当规范。

## 与库内类似案例的取舍对比

- 对照 [[铝合金挤出型材电子设备外壳：一体管、分体壳、PCB导轨槽与端盖密封槽]]：那是铝型材沿挤出方向拉出来的连续导轨，截面由模具钢定，长度随型材切断；本篇是注塑盒内壁上的塑胶导槽，还多了一条「塑料卡适配器」路径。不要把挤出槽的金属公差直接抄到注塑槽上。
- 对照本轮「壳体圆定位柱与长圆孔」：定位柱是两点定位，导槽是沿板边的线接触导向，用途不同。
- 本篇不讨论螺丝柱把 PCB 托在几个 Boss 上的方案。

## 相关案例

- [[铝合金挤出型材电子设备外壳：一体管、分体壳、PCB导轨槽与端盖密封槽]]
- [[壳体圆定位柱与长圆孔：一圆孔限制平移，一长圆孔吸收孔距误差、避免过定位]]
- 分类索引：[[01-壳体与外观件 索引]]

## 来源与核实记录

- 主来源：Hammond Manufacturing《1591C》外形图 PDF（REV 06.16.2023，图框 www.hammondmfg.com）以及《CARD ADAPTOR INSTRUCTIONS / 1591Z》PDF。2026-12-04 用 pdfinfo / pdftotext 打开并按页渲染配图，核对 GUIDE DEPTH / SLOT WIDTH / GUIDE WIDTH / GUIDE HEIGHT，以及 1591Z 的板厚、剪断尺寸和扭矩。产品介绍 HTML 本轮 403，未当作已读。
- 补充来源：[CamdenBoss 2000 Series General Purpose ABS Cases](https://www.farnell.com/datasheets/2000126.pdf)（Farnell 转载的厂商资料页，另已打开内容一致的 [Enclosure Solutions 转载 PDF](https://www.enclosuresolutions.co.uk/wp-content/uploads/2023/03/BIM2000_series_D.pdf)）。2026-12-04 核对「Integral card guides accept 1.6mm PCBs」及 PCB 适配器、ABS、IP54 等表述。CamdenBoss 与 Hammond 为两家独立制造商。
- 核实：2026-12-04。
