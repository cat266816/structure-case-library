---
标题: "橡塑组合垫圈（Bonded Seal）：金属环限制压缩，橡胶环挤入密封"
一级分类: "05-密封与防护"
二级分类: ["组合垫圈", "垫片密封"]
应用产品: ["螺栓头下的静密封", "平行管螺纹螺塞、液压接头端面"]
材料: ["金属环 + 硫化或机械/化学结合的橡胶密封垫（Trelleborg、Parker Stat-O-Seal）", "橡胶可选 NBR、FKM 等（来源按系列给出，本篇不编造具体牌号清单）"]
工艺: ["金属环与橡胶硫化或模内结合（Parker 称 mechanically and/or chemically bonded）", "装在螺栓头或螺塞端面下，拧紧到金属环贴合"]
标签: ["组合垫圈", "Bonded Seal", "Dowty", "Stat-O-Seal", "端面密封"]
难度: "入门"
来源平台: "厂商技术文章"
来源链接: "https://www.trelleborg.com/-/media/tss-media-repository/tss_website/pdf-and-other-literature/catalogs/product_range_cn.pdf"
补充来源: ["https://www.trelleborg.com/en/seals/products-and-solutions/static-seals/bonded-seal", "https://www.valin.com/sites/default/files/2023/asset/document/parker-fastener-and-fitting-seals-catalog.pdf"]
收录日期: 2026-11-28
评分: 5
核实状态: "已核实（已打开特瑞堡《产品目录》中文版组合密封条目：金属环加橡胶密封垫，公制 M2.5–M125，压力 100 MPa，温度 −30 °C～+200 °C。打开特瑞堡英文 Bonded Seal 页核对「金属环与橡胶垫结合、用于螺纹和法兰接头」及自定心型号。打开经 Valin 转载的 Parker Fastener and Fitting Seals 目录 Stat-O-Seal 原理页：预计算干涉的泪滴形橡胶、金属环限制压缩并形成金属对金属接触，称为 controlled confinement sealing。特瑞堡与帕克为独立机构，压力数据分列。）"
封面图: "附件/parker-stat-o-seal-principle.png"
tags: ["结构案例", "组合垫圈", "Bonded Seal", "Dowty", "Stat-O-Seal"]
---

# 橡塑组合垫圈（Bonded Seal）：金属环限制压缩，橡胶环挤入密封

> [!summary] 一句话概述
> 组合垫圈（也常被叫作 Bonded Seal 或历史上的 Dowty 垫）是一个金属环，内缘硫化或结合一圈橡胶：拧紧螺栓或平行螺纹螺塞时，金属环先限制压缩量并承受载荷，橡胶被挤向螺栓杆和密封面，堵住泄漏路径。它不是单独一枚会被压扁的 O 形圈，也不是法兰上那种螺旋缠绕垫。

## 配图

![[附件/parker-stat-o-seal-principle.png]]
*图源：[Parker Fastener and Fitting Seals Catalog（经 Valin 转载，CSS-6431/USA）](https://www.valin.com/sites/default/files/2023/asset/document/parker-fastener-and-fitting-seals-catalog.pdf) Stat-O-Seal「How the Stat-O-Seal Works」页。泪滴形橡胶的自由高度大于金属环厚度，提供预定压缩而又不超出弹性极限。拧紧后金属环与对侧面形成金属对金属接触，橡胶只能向内挤向螺栓杆和密封面，堵住外泄路径（图中标 BLOCKED LEAKAGE PATH、METAL TO METAL CONTACT、VISIBLE RETAINER EDGE）。帕克称之为 controlled confinement sealing。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节数字只写来源里给出的；特瑞堡与帕克的压力、尺寸范围分列。

### 堆叠方案

方向：**沿螺栓或螺塞轴线，从螺头/螺塞端面到被压的平面**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 螺栓头或螺塞六角头 | 紧固件材料 | 头部直径须大于帕克所说的最大 E 直径（目录提醒，具体表见原页） | 旋合压紧 | Parker Stat-O-Seal 原理页 |
| L2 | 橡胶密封垫（与金属环结合） | 弹性体；特瑞堡称「橡胶密封垫」 | 自由高度大于金属环厚度（Parker：pre-calculated interference，teardrop shaped） | 硫化或机械/化学结合在金属环内缘 | Parker；Trelleborg 英文页 |
| L3 | 金属环（限制环 / retainer） | 金属 | 特瑞堡目录：公制 M2.5–M125，英制 1/8–2 1/2 in | 被压到与对侧面金属接触，限制压缩 | Trelleborg 中文目录「组合密封」；Parker |
| L4 | 被密封平面（阀体、法兰或箱壁） | 金属 | 来源未给出通用粗糙度 | 作为密封座和金属止点 | 两家说明 |

剖面示意：

```mermaid
flowchart TB
  H["螺栓头 / 螺塞"] --> M["金属环：限制压缩并传力"]
  H --> R["橡胶圈：被挤向杆部和平面"]
  M -->|"金属对金属"| F["被压平面"]
  R -->|"堵住泄漏路径"| F
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 金属环 | 1 | 限制压缩、承受螺栓载荷、对中（自定心型还有橡胶定心唇） | 金属 | Trelleborg；Parker |
| 橡胶密封垫 | 1，与金属环成一体 | 被挤入间隙形成密封 | 弹性体 | 同上 |
| 螺栓或平行螺纹螺塞 | 1 | 提供压紧力 | 紧固件 | 应用说明 |
| 密封平面 | 1 | 作为座面 | 金属 | 同上 |

特瑞堡英文页还列出 GM 500（用于 ISO 1179 管接头与耦合）、GM 500 Self-centering 等型号组，说明存在自定心变体；中文目录未在该条目展开自定心唇的尺寸，故不编造唇高。

### 装配顺序

1. 确认端口是平行螺纹或螺栓通孔的平面，而不是靠牙侧密封的锥管螺纹（锥管螺纹不靠这种垫圈作为主密封）。
2. 把组合垫圈套在螺栓或螺塞上，橡胶朝向（或按该系列图示朝向）密封面；自定心型则利用橡胶唇对中。
3. 拧紧到金属环与对侧面贴合。Parker 强调这是预定压缩，金属环形成另一条承载路径，橡胶不会被无限制压溃。
4. Parker 还提醒：紧固件头部直径应始终大于最大 E 直径，以保持这一原理。具体拧紧扭矩见该目录后续扭矩表，本篇不把未核对外的表值抄错；需要时查原表。

### 受力与运动分析

- **受力路径**：介质压力想从螺栓头或螺塞端面与平面之间漏出；橡胶被限制在金属环内侧，只能填满这条缝。螺栓预紧由金属环和头部承担，不把全部载荷压在橡胶上。
- **运动关系**：静密封，装配后无相对运动。
- **失效风险**：头部太小，压不到金属环的设计位置（Parker 写明要大于 E 直径）；把组合垫圈用在没有端面的锥管螺纹上；橡胶老化或过压切伤；把特瑞堡 100 MPa 与帕克按螺栓材料和尺寸列出的 psi 表折成一条「通用压力」。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 结构 | 金属环与橡胶密封垫结合，用于螺纹和法兰接头 | Trelleborg 英文页；中文目录 |
| 特瑞堡尺寸与工况 | 公制 M2.5–M125，英制 1/8–2 1/2 in；压力 100 MPa（14,500 psi）；温度 −30 °C～+200 °C（−20 °F～+390 °F） | 特瑞堡《产品目录》中文版「组合密封」条 |
| 压缩控制 | 橡胶自由高度大于金属环厚度，拧紧到金属贴合即止；controlled confinement sealing | Parker Stat-O-Seal 原理页 |
| 结合方式 | 橡胶与金属机械和/或化学结合；部分系列有 Splined/Coined 机械结合，避免橡胶脱落 | 同上 |
| 是否需在法兰上加工 O 形圈槽 | Parker：No machined O-ring grooves are required in the mating flange | 同上 |
| 帕克各系列许用压力 | 目录另有按紧固件材料和直径列出的 psi 表，本篇不把未整表核对的数摘成通例；与特瑞堡 100 MPa 分列 | Parker 高压考虑页 |
| 橡胶材料的具体配方、环厚公差 | 来源未在已打开页给出完整通用表 | — |

## 优缺点

**优点**
- 金属环把压缩「封顶」，橡胶不容易被拧成永久扁平
- 不必在零件上再开 O 形圈槽，适合螺栓头下和螺塞端面
- 一体件，不会像两件式垫圈那样丢掉橡胶圈（Parker 特意对比这一点）

**缺点 / 代价**
- 只能用在有平面可压的场合，替代不了锥管螺纹的牙侧密封
- 金属环外径和头部直径必须匹配，选小了会失去止点
- 高压许用值随螺栓材料和尺寸变化，不能拿某一目录的 100 MPa 套到所有规格

## 可借鉴点

- **需要「可重复拆的端面密封、又不想开 O 圈槽」时，优先考虑组合垫圈**
- **拧到金属贴合为止**，不要把橡胶当可无限压缩的垫
- **平行管螺纹的端面圈可以就是这种 Bonded Seal**（Offshore Norge 在管螺纹篇也举例 Dowty），但本篇只讨论垫圈本身
- 和普通 O 圈比：O 圈要靠槽深控制压缩；这里靠金属环

## 与库中相似案例对比

| 对比项 | 本案例 | [[O 形圈密封槽设计：填充率、压缩率与挤出间隙的五个数]] | [[金属缠绕垫片：金属带与填料螺旋缠绕，内环与外环的作用]] |
| --- | --- | --- | --- |
| 限制压缩的方式 | 金属环与对侧面贴合 | 槽深和填充率 | 内环、外环作止点 |
| 使用位置 | 螺栓头下、平行螺纹螺塞端面 | 环形沟槽 | 管法兰面 |
| 密封材料 | 与金属环结合的橡胶 | 整圈 O 形橡胶 | 金属带 + 石墨/PTFE |
| 是否要开槽 | 一般不必 | 必须按手册开槽 | 靠法兰面型式，不靠 O 圈槽 |

## 相关案例

- [[O 形圈密封槽设计：填充率、压缩率与挤出间隙的五个数]]
- [[金属缠绕垫片：金属带与填料螺旋缠绕，内环与外环的作用]]
- [[锥管螺纹（NPT／R）与平行管螺纹（G／BSPP）的密封差别]]
- 分类索引：[[05-密封与防护 索引]]

## 来源与核实记录

- 主来源（中文）：[特瑞堡密封系统《产品目录》](https://www.trelleborg.com/-/media/tss-media-repository/tss_website/pdf-and-other-literature/catalogs/product_range_cn.pdf)「组合密封」条（2019 年 10 月版目录页码约第 74 页）——结构一句定义、M2.5–M125、100 MPa、−30 °C～+200 °C
- 独立第二来源：[Parker Fastener and Fitting Seals Catalog](https://www.valin.com/sites/default/files/2023/asset/document/parker-fastener-and-fitting-seals-catalog.pdf)（Parker Hannifin，经 Valin 转载）——Stat-O-Seal 限制压缩原理图
- 补充：[Trelleborg Bonded Seal 英文产品页](https://www.trelleborg.com/en/seals/products-and-solutions/static-seals/bonded-seal)——与中文目录同属特瑞堡，不作为第二机构。
- 核实：2026-11-28 打开中文目录相应条目、英文产品页及帕克目录原理页。压力参数分列。
