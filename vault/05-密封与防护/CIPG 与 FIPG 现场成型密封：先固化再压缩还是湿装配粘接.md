---
标题: "CIPG 与 FIPG 现场成型密封：先固化再压缩还是湿装配粘接"
一级分类: "05-密封与防护"
二级分类: ["现场成型密封(CIPG)"]
应用产品: ["电器与电控壳体法兰", "汽车发动机与变速器箱盖", "电子控制单元、电池包壳体（ThreeBond 用途例）"]
材料: ["紫外线固化弹性体（如 ThreeBond 3166 硅橡胶体系）", "湿气固化有机硅 FIPG", "厌氧或 RTV 液体垫片（Henkel/Loctite 分类）"]
工艺: ["自动点胶", "紫外线或加热固化（CIPG）", "合盖后湿气或厌氧固化（FIPG）"]
标签: ["CIPG", "FIPG", "现场成型", "液体垫片", "可压缩垫"]
难度: "进阶"
来源平台: "厂商技术文章"
来源链接: "https://www.threebond.co.jp/technical/technicalnews/Technical%20News91-web.pdf"
补充来源: ["https://dm.henkel-dam.com/is/content/henkel/brochure-worldwide-sealing-guidelines-cured-in-place-gaskets-print-en", "https://dm.henkel-dam.com/is/content/henkel/brochure-loctite-worldwide-sealing-guidelines-liquid-sealants"]
收录日期: 2026-11-28
评分: 5
核实状态: "已核实（ThreeBond Technical News 91 对 FIPG 与 UV-CIPG 工序的对比；Henkel CIPG 指南对 CIPG/FIP 的定义。未把 Fold3 拆解尺寸当作通用参数；通用压缩率区间来源未给出明确百分比，已写未给出）"
封面图: "附件/cipg-henkel-definition.png"
tags: ["结构案例"]
---

# CIPG 与 FIPG 现场成型密封：先固化再压缩还是湿装配粘接

> [!summary] 一句话概述
> CIPG 是把液体弹性体点在法兰上并先固化成一条可压缩的固体垫，合盖时靠压缩密封、便于拆开；FIPG 是合盖前涂湿胶，装配后靠粘接和固化把缝封住（湿装配）。二者都是现场成型，但一个是「先固化再压」，一个是「先合上再固化」，和预成型 O 形圈、模切垫片的取舍主要在公差补偿、节拍和可维修性。

## 配图

![[附件/cipg-henkel-definition.png]]
*图源：[Henkel / Loctite Worldwide Sealing Guidelines for Cured-In-Place Gaskets](https://dm.henkel-dam.com/is/content/henkel/brochure-worldwide-sealing-guidelines-cured-in-place-gaskets-print-en) 第 4–5 页附近；静态密封分类：固体垫片与液体垫片，液体垫片再分为 Formed-In-Place（FIP）与 Cured-In-Place（CIP）*

![[附件/cipg-fipg-threebond.png]]
*图源：[ThreeBond Technical News No.91](https://www.threebond.co.jp/technical/technicalnews/Technical%20News91-web.pdf) 约第 2–3 页；固形垫片、FIPG 与 UV-CIPG 的工序对比（涂布、固化、组装的先后）*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本篇只比较通用工艺，不把折叠屏拆解里的点胶路径或尺寸当作通用参数。[[三星 Galaxy Z Fold3 折叠屏防水结构]] 仅作相关案例。

### 堆叠方案

方向：**从一側法兰（涂胶面）到对偶法兰；CIPG 与 FIPG 的层叠相同，差别在「何时固化」**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 涂胶侧法兰 / 壳体 | 金属或塑料；需按厂商要求清洁 | 导胶槽、台阶或平面。Henkel：CIPG 用自动设备把胶条点在沟槽或台阶上。推荐槽形尺寸：本次引用页未把全部推荐表转抄，未给出的项目写来源未给出 | 零件本体 | Henkel CIPG 定义；ThreeBond「推荐法兰形状」章节存在，具体毫米值以原图为准未整表转抄 |
| L2 | 现场成型密封条 | CIPG：已固化的弹性体垫（如 TB3166 超软紫外线固化材料）。FIPG：装配时仍是湿的液体垫片，常用湿气固化有机硅；Henkel 还单列厌氧 FIPG 与 RTV | 胶条截面由点胶针头和轨迹决定。固化后压缩量：ThreeBond 指出既有 UV-CIPG「压缩率有限制」，TB3166 通过更软来加宽可用压缩范围；具体允许压缩率百分比：本次打开的正文未摘到可独立引用的通用区间，写来源未给出 | CIPG：先粘在涂胶面并固化，合盖时被压缩。FIPG：两面都可能发生粘接，固化后成为连续胶层 | ThreeBond 开头与第 1–2 节；Henkel 定义 |
| L3 | 对偶法兰 / 盖 | 与 L1 同类 | 合盖后的缝由胶条填充或粘住 | 螺栓或其他紧固件压紧 | Henkel：垫片位于由紧固件压在一起的两法兰之间 |
| L4 | 紧固件 | 螺栓等 | 预紧力来源未给出通用值 | 提供 CIPG 所需压缩，或 FIPG 固化前的夹紧 | Henkel；ThreeBond 图中的「紧固力」 |

剖面示意：

```mermaid
flowchart TB
  subgraph FIPG["FIPG 湿装配"]
    A1["点湿胶"] --> A2["合盖、紧固"]
    A2 --> A3["湿气或厌氧固化，胶层粘接两面"]
  end
  subgraph CIPG["CIPG 先固化"]
    B1["点胶到槽或台阶"] --> B2["UV / 热 / 双组分立即固化成固体垫"]
    B2 --> B3["再合盖，压缩已固化胶条"]
  end
  FIPG -.->|"可维修性差，公差靠胶填充"| X["密封完成"]
  CIPG -.->|"可打开，压缩率受胶条硬度限制"| X
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 液体密封剂 | 按轨迹 | 现场成型为垫或胶层 | UV-CIPG、湿气 FIPG、厌氧 FIP 等 | 两家分类 |
| 涂胶法兰 | 1 | 提供点胶路径和（CIPG）粘附面 | — | Henkel |
| 对偶法兰 | 1 | CIPG 时作为压缩面；FIPG 时作为第二粘接面 | — | 同上 |
| 紧固件 | 若干 | 压紧或夹持至固化 | — | Henkel 定义 |

### 装配顺序

**FIPG（ThreeBond / Henkel 液体垫片）**

1. 清洁法兰（Henkel 指南有清洗专节）。
2. 在一侧涂连续湿胶条，控制截面和闭合处搭接。
3. 在胶尚未固化时合盖并按规定顺序拧紧（湿装配）。
4. 等待湿气或厌氧反应完成。ThreeBond 指出：常用湿气固化有机硅 FIPG 要到完全固化需要时间，这是该工法的课题。

**CIPG / UV-CIPG（Henkel 定义 + ThreeBond TB3166）**

1. 清洁点胶面，胶条走在沟槽或台阶上（Henkel：automated high-precision equipment）。
2. 点胶后立即固化：紫外线、加热或双组分。ThreeBond：UV-CIPG 是把液体垫片涂在法兰上，用紫外线硬化后再组装，以便在短时间内得到稳定的密封功能。
3. 再合盖，紧固件把已固化胶条压缩到工作高度。
4. 需要维修时可以打开（相对 FIPG 的粘接），但胶条是否可重复压缩要看材料；来源未给出通用重复拆装次数。

### 受力与运动分析

- **受力路径**：内部介质压力作用在法兰缝上。CIPG 靠已固化胶条的压缩接触应力封住缝；FIPG 固化后主要靠粘接和填缝，法兰微动时胶层受剪或受剥。Henkel 提醒：法兰虽属静密封，仍会因振动、温度、压力变化和载荷产生微动。
- **运动关系**：工作状态无宏观相对运动。拆装时，CIPG 是压缩垫，理论上可打开；FIPG 往往把两法兰粘在一起，返修要铲胶。
- **失效风险**：CIPG 压缩率不够或零件公差把胶条压死、压裂（ThreeBond 写既有 UV-CIPG 因压缩率受限，尺寸公差会造成密封不良，低刚度零件还可能压不动）；FIPG 未等固化完成就承受压力或振动；点胶断胶、闭合处漏点。不要把预成型 O 形圈的填充率公式直接套到不规则胶条截面上（推断：截面不是标准圆，须按该胶条的压缩曲线来）。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| CIPG 定义 | 点出液态弹性体并在组装前固化，形成均匀的固体压缩垫；固化方式可以是 UV、热或双组分；固化后粘在涂胶法兰上，组装时被对偶件压缩而封闭间隙 | Henkel CIPG Guidelines §2 |
| FIP / FIPG 定义 | 液体垫片在合盖时仍未固化，属于湿装配；随后固化并（通常）粘接。ThreeBond：过去常用固形垫片，后被更易用的 FIPG 广泛替代 | Henkel 分类图；ThreeBond 第 1 节 |
| 工序差别 | FIPG：涂布 → 组装 → 等待固化。UV-CIPG：涂布 → UV 固化 → 再组装 | ThreeBond 第 2 节「各工法での工程比較」 |
| FIPG 的代价 | 常用湿气固化有机硅完全固化需要时间 | ThreeBond |
| CIPG 的代价 | 既有 UV-CIPG 压缩率有限制，公差和低刚度零件有风险；TB3166 以更软来加宽可用压缩范围。通用压缩率百分比：本次打开正文未摘到可独立引用的区间，写来源未给出 | ThreeBond 前言 |
| 试验条件（仅 TB3166 试样，不是通用设计值） | 文中耐久/耐药品试验用 2 mm 厚 3 号哑铃，固化积算光量 45 kJ/m² 等，属于材料试验条件，不得写成所有 CIPG 的装配光量 | ThreeBond 后期图表注记 |
| 与预成型圈、模切垫 | 预成型 O 形圈/模切垫：尺寸稳定、可重复拆，但要为每一种分型开模具或备料，公差补偿靠压缩率设计。CIPG：轨迹可编程，适合多品种或复杂轮廓，仍可拆。FIPG：填充和粘接能力强，返修差 | 综合两家定义，对照 O 形圈篇 |
| Fold3 手机尺寸 | 不引用、不作为本篇参数 | 简报要求 |

## 优缺点

**优点**
- 都不必为每条密封线开一副橡胶模，轨迹可随零件改
- CIPG：固化快（UV）、合盖前胶条已经定形，便于检查和返工，打开壳体时不像 FIPG 那样大面积粘死
- FIPG：对表面微隙和公差的填充、粘接能力强，适合难以保证均匀压缩的法兰

**缺点 / 代价**
- CIPG 必须把压缩率控制在材料允许范围内，零件过软或公差过大仍会漏（ThreeBond 对既有 UV-CIPG 的判断）
- FIPG 要等固化，节拍慢，返修几乎等于破坏性拆胶
- 点胶质量取决于设备、环境和轨迹闭合，断胶就是一个漏点
- 不能直接套用 O 形圈的五个槽数，胶条截面和硬度曲线是另一套

## 可借鉴点

- **先问能不能拆**：要维修、要开盖，优先 CIPG 或预成型圈；永久封闭、要粘接填缝，才考虑 FIPG
- **CIPG 当压缩垫来设计**，画出槽或台阶、压缩后的高度和溢出空间；FIPG 当胶接缝来设计，还要考虑固化时间和溢胶
- **不要把折叠屏或某手机上的胶条宽度抄到其他产品**
- 低刚度盖板要校核「压不实」还是「压垮壳体」，这正是 ThreeBond 发展更软 UV-CIPG 的原因
- 和预成型 O 形圈比：品种多、轮廓复杂用 CIPG；标准槽、要可换、要算填充率用 O 形圈

## 与库中相似案例对比

| 对比项 | 本案例（CIPG / FIPG） | [[三星 Galaxy Z Fold3 折叠屏防水结构]] | [[O 形圈密封槽设计：填充率、压缩率与挤出间隙的五个数]] |
| --- | --- | --- | --- |
| 性质 | 通用工艺对比 | 整机拆解中的一处 CIPG / 胶圈应用 | 预成型圆断面圈的槽设计规则 |
| 固化与装配 | CIPG 先固化再压；FIPG 湿装配再固化 | 作为折叠屏密封路径的一部分出现 | 圈是现成的，只谈压缩和填充 |
| 可维修性 | CIPG 可打开；FIPG 差 | 产品级，不给通用返修规则 | 换圈即可 |
| 参数 | 只用 Henkel / ThreeBond 的定义与工序，不抄手机尺寸 | 手机结构尺寸不得挪用 | 槽深、压缩率、填充率有手册区间 |

## 相关案例

- [[三星 Galaxy Z Fold3 折叠屏防水结构]]
- [[O 形圈密封槽设计：填充率、压缩率与挤出间隙的五个数]]
- [[电子灌封（potting）：用灌封料阻断路径，对照可拆密封与涂覆]]
- 分类索引：[[05-密封与防护 索引]]

## 来源与核实记录

- 主来源：[ThreeBond Technical News No.91（超软质 UV-CIPG / TB3166）](https://www.threebond.co.jp/technical/technicalnews/Technical%20News91-web.pdf)（株式会社スリーボンド，文末参考文献指向 Technical News No.72，2009）——FIPG 与 UV-CIPG 工序先后、湿气 FIPG 固化时间课题、既有 CIPG 的压缩率限制与更软材料的开发目的
- 独立第二来源：[Henkel / Loctite Worldwide Sealing Guidelines for Cured-In-Place Gaskets](https://dm.henkel-dam.com/is/content/henkel/brochure-worldwide-sealing-guidelines-cured-in-place-gaskets-print-en)（2019-03-20）——CIPG 与 FIP 定义、静态密封分类
- 同一机构补充：[Worldwide Sealing Guidelines for Liquid Sealants](https://dm.henkel-dam.com/is/content/henkel/brochure-loctite-worldwide-sealing-guidelines-liquid-sealants)——厌氧与 RTV 类 FIPG 的设计章节目录，与 CIPG 指南对照
- 核实：2026-11-28 下载并阅读上述 PDF。三键中国站页面返回 500，未能作为中文主来源。未把 TB3166 试验光量和试样厚度写成通用装配参数。来源页中的个人姓名与电话未写入正文。
