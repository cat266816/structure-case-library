---
标题: "格莱圈活塞密封：内侧 O 形圈向外顶紧对称 PTFE 滑环，实现液压缸双向低摩擦密封"
一级分类: "05-密封与防护"
二级分类: ["往复动密封", "组合密封"]
应用产品: ["液压缸", "注塑机", "压力机", "挖掘机"]
材料: ["填充改性 PTFE", "NBR", "FKM"]
工艺: ["车削开缺口（径向缺口）"]
标签: ["格莱圈", "PTFE", "活塞密封", "液压缸", "双向密封"]
难度: "进阶"
来源平台: "厂商技术文章"
来源链接: "https://www.dyzv-bearing.com/knowledgeshow.php?titleid=38108&pid=&name=%E8%BD%B4%E6%89%BF%E7%9F%A5%E8%AF%86"
补充来源: ["http://sealall.co.th/Catalogue/Turcon-Glyd-Ring.pdf", "https://www.trelleborg.com/en/seals/Products-and-Solutions/Hydraulic-Piston-Seals/Turcon-Glyd-Ring"]
收录日期: 2027-01-01
评分: 4
核实状态: "已核实"
封面图: "附件/glyd-ring-pressure-notches.png"
tags: ["结构案例", "格莱圈", "PTFE", "活塞密封"]
---

# 格莱圈活塞密封：内侧 O 形圈向外顶紧对称 PTFE 滑环，实现液压缸双向低摩擦密封

> [!summary] 一句话概述
> 格莱圈把橡胶 O 形圈放在活塞外槽底部，用它向外顶紧一圈对称截面的 PTFE 滑环，使滑环低摩擦地贴合缸筒，并能在活塞两侧交替受压时密封。

## 配图

![[附件/glyd-ring-pressure-notches.png]]
*图源：[Trelleborg](http://sealall.co.th/Catalogue/Turcon-Glyd-Ring.pdf)；左图为安装在活塞外槽中的格莱圈，上方是缸筒，滑环下方是被压缩的 O 形圈；右图标出缺口（Notches）及压力 p 作用于 O 形圈的方向。*

![[附件/glyd-ring-installed-section.png]]
*图源：[Trelleborg](https://www.trelleborg.com/en/seals/Products-and-Solutions/Hydraulic-Piston-Seals/Turcon-Glyd-Ring)；活塞外圆周密封槽内，上方蓝色滑环贴合缸筒，下方深色 O 形圈位于滑环内侧；两侧为支承环。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算、不换算成看似精确的值。不同厂商的参数仅代表各自资料，不可直接叠加成同一产品的额定值。

### 堆叠方案

方向：**沿径向由外向内：缸筒内壁 — PTFE 滑环 — O 形圈 — 活塞密封槽**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（最外） | 缸筒 | 钢、铸铁、不锈钢、钛等（Trelleborg 所列对偶材料） | 目录原文：适用于最大 2.700 mm 的缸径（该目录采用点作千位分隔） | 与滑环形成滑动密封面 | Trelleborg 目录 |
| L2 | 对称 PTFE 滑环 | 填充青铜、碳纤维或石墨的改性 PTFE；Trelleborg 为 Turcon 等 | 过盈配合；具体截面厚度随系列而定 | 嵌入活塞外圈沟槽 | 大连冶金；Trelleborg |
| L3 | O 形圈 | NBR、FKM；目录示例为 70 Shore A | 来源未给出统一尺寸，随沟槽选型 | 置于滑环内侧，径向受压 | 大连冶金；Trelleborg |
| L4（最内） | 活塞密封槽 | 来源未给出 | 沟槽符合 ISO 7425/1 | 槽侧壁限制密封件轴向移动 | Trelleborg |

剖面示意：

```mermaid
flowchart TB
 C["缸筒内壁"] --- S["对称 PTFE 滑环"]
 S --- O["内侧 O 形圈"]
 O --- P["活塞外圈密封槽"]
 F["任一侧介质压力"] -->|"压缩 O 形圈"| O
 O -->|"径向向外顶紧"| S
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| PTFE 滑环 | 1 | 主密封和摩擦件，承受滑动磨损 | 填充改性 PTFE | 大连冶金 |
| O 形圈 | 1 | 提供初始径向预紧，传递压力并补偿磨损 | 橡胶（NBR 或 FKM） | 大连冶金；Trelleborg |
| 活塞与缸筒 | 各 1（单级示意） | 活塞开槽容纳密封件，缸筒提供对偶密封面 | 见堆叠方案 | Trelleborg 图示 |

### 装配顺序

1. 按缸径、活塞结构和压力等级选用匹配系列，检查活塞槽是否符合 ISO 7425/1；具体尺寸查 Trelleborg 安装尺寸表。
2. 推断：先把 O 形圈放进活塞外圈槽底，再把 PTFE 滑环套到 O 形圈外侧，组成图中从槽底到缸筒的三层关系。两份来源均未给出逐步拆装工法。
3. 对称截面无需区分承压方向（大连冶金）。将带密封件的活塞装入缸筒，使滑环外圆与缸筒贴合。
4. 高压工况下检查活塞与缸筒之间的径向间隙，并按目录要求配置支承环。

### 受力与运动分析

- **受力路径**：无压或低压时，滑环自身过盈和 O 形圈的压缩量共同提供初始接触力。压力升高后，介质挤压 O 形圈，O 形圈把滑环更紧地推向缸筒；滑环两侧的径向缺口让突然变向或变压时的介质迅速作用于密封件。
- **运动关系**：活塞带着整组密封件沿缸筒往复运动，滑环外圆相对缸筒滑动，内圈 O 形圈主要承担弹性加载。对称截面允许两个方向交替承压。
- **失效风险**：O 形圈失去弹性会降低预紧和磨损补偿能力（推断）。Trelleborg 指出，最大允许径向间隙随工作压力和功能直径而变化；压力、速度、温度等最大值不能同时使用。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 工作压力 | 最高 60 MPa（Trelleborg Turcon Glyd Ring） | Trelleborg 目录 Technical Data |
| 速度与频率 | 最高 15 m/s；最高 5 Hz | Trelleborg 目录 Technical Data |
| 温度 | −45 °C 至 +200 °C，取决于 O 形圈材料 | Trelleborg 目录 Technical Data |
| 胶料示例 | Turcon M12 配 NBR 70 Shore A 时为 −30 至 +100 °C；配 FKM 70 Shore A 时为 −10 至 +200 °C | Trelleborg 目录 Table IX |
| 行程 | 推荐往复运动的行程至少为沟槽宽度的两倍，也适用于螺旋运动 | Trelleborg 目录 |
| 径向间隙 | 最大允许径向间隙 Smax 随压力和功能直径变化；压力大于 40 MPa 时，密封区域缸筒/活塞直径公差采用 H8/f8 或咨询厂商 | Trelleborg 目录 Table X 注释 |
| 摩擦 | 大连冶金：对称矩形滑环无需辨向；Trelleborg：启动时无黏滑效应，长时间停放后不会粘附对偶面 | 大连冶金；Trelleborg |

## 优缺点

**优点**
- 低摩擦，启动平稳
- 双向密封，安装不分方向
- O 形圈可持续补偿滑环磨损
- 可按介质选择滑环和 O 形圈材料组合

**缺点 / 代价**
- 由两个零件组成，沟槽需容纳两者
- 温度范围受所选 O 形圈限制
- 高压时仍需控制挤出间隙

## 可借鉴点

- 把承载摩擦的功能与提供弹性的功能分给两个零件：外层选低摩擦耐磨材料，内层选弹性回弹材料。
- 需要双向密封时优先考虑对称截面，可减少装配时的装反风险。
- 压力快速换向的系统，应检查介质能否迅速到达弹性预紧件。

## 与库内类似案例的取舍

| 对比项 | 本案例 | 库内案例 | 库内案例的结构 | 取舍 |
| --- | --- | --- | --- | --- |
| 与单独 O 形圈 | 滑动面是 PTFE 滑环，O 形圈在背后加载 | [[O 形圈密封槽设计：填充率、压缩率与挤出间隙的五个数]] | O 形圈直接压缩在沟槽和对偶面之间 | 需要低摩擦往复且要减少爬行时选格莱圈 |
| 预紧元件 | 橡胶 O 形圈提供径向弹力 | [[弹簧蓄能 PTFE 密封圈：塑料外套与金属弹簧的初始弹力]] | U 形塑料外套内装金属弹簧 | 耐高温或强腐蚀、不能用橡胶时可考虑弹簧蓄能密封 |
| 承压方向 | 对称滑环可承受双向压力 | [[往复运动 U 形圈：唇口朝向压力侧的活塞杆唇形密封]] | 弹性唇口朝向压力侧，单作用 | 活塞杆单向密封可用 U 形圈 |

## 相关案例

- [[O 形圈密封槽设计：填充率、压缩率与挤出间隙的五个数]]
- [[弹簧蓄能 PTFE 密封圈：塑料外套与金属弹簧的初始弹力]]
- [[往复运动 U 形圈：唇口朝向压力侧的活塞杆唇形密封]]
- [[O形圈挤出咬伤与安装锐边切伤：高压挤入间隙与装配时被锐边切开是两种失效]]
- [[活塞杆防尘刮油圈：装在缸盖外侧刮除带回的尘土与液膜]]
- 分类索引：[[05-密封与防护 索引]]

## 来源与核实记录

- 主来源：[什么是斯特封与格莱圈？_DYZV_大连冶金-大连冶金轴承股份有限公司](https://www.dyzv-bearing.com/knowledgeshow.php?titleid=38108&pid=&name=%E8%BD%B4%E6%89%BF%E7%9F%A5%E8%AF%86)（大连冶金轴承，2026-05-11）。2027-01-01 打开，核对格莱圈的矩形对称截面、填充 PTFE 材料、O 形圈预紧及双向密封原理。
- 第二独立机构：[Turcon Glyd Ring 产品目录](http://sealall.co.th/Catalogue/Turcon-Glyd-Ring.pdf)（Trelleborg，2011年1月版，经 Sealall 网站发布的原厂目录）。2027-01-01 打开，核对Turcon Glyd Ring 的结构、缺口、工况参数、胶料组合及安装沟槽。
- 补充来源：[Turcon® Glyd Ring® | Hydraulic Piston Seals | Trelleborg](https://www.trelleborg.com/en/seals/Products-and-Solutions/Hydraulic-Piston-Seals/Turcon-Glyd-Ring)（Trelleborg，发布日期未注明）。2027-01-01 打开，核对Turcon Glyd Ring 活塞密封产品及其结构图片。
- 配图下载地址：
  - glyd-ring-pressure-notches.png：[原始图片](http://sealall.co.th/Catalogue/Turcon-Glyd-Ring.pdf)
  - glyd-ring-installed-section.png：[原始图片](https://www.trelleborg.com/seals/-/media/tss-media-repository/tss_website/product-range-images/turcon_glyd_ring_piston/piston_turcon_glyd_ring_id.jpg?h=900&iar=0&w=1600&rev=6a47ac6fcd114f9b8d3d87a1e2e1c6dd&hash=9BBAC78D96DF6622C7AAEDCE94A08A9A)
- 配图已打开确认，下载文件经图片解码检查，尺寸与结构内容可用。
