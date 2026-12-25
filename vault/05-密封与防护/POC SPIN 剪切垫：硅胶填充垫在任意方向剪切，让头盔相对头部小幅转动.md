---
标题: POC SPIN 剪切垫：硅胶填充垫在任意方向剪切，让头盔相对头部小幅转动
一级分类: 05-密封与防护
二级分类: ["跌落缓冲", "冲击缓冲"]
应用产品: ["POC 采用 SPIN 的头盔"]
材料: ["硅胶填充垫（road.cc）", "硅胶囊（Design & Innovation Award）"]
工艺: ["硅胶注入衬垫（BikeRadar）"]
标签: ["SPIN", "剪切垫", "硅胶", "头盔", "旋转冲击"]
难度: 进阶
来源平台: 其他
来源链接: https://road.cc/content/tech-news/227865-poc-ramps-helmet-safety-spin-rotational-impact-technology
补充来源: ["https://www.bikeradar.com/news/pocs-new-spin-padding-is-designed-to-protect-your-noggin", "https://design-innovation-award.com/winner/poc-spin-technology/"]
收录日期: 2026-12-25
评分: 4
核实状态: 已核实（2026-12-25 打开 road.cc、BikeRadar 与 Design & Innovation Award）
封面图: 附件/t30-spin-pads.jpg
tags: ["结构案例", "缓冲", "头盔", "剪切垫"]
---

# POC SPIN 剪切垫：硅胶填充垫在任意方向剪切，让头盔相对头部小幅转动

> [!summary] 一句话概述
> POC SPIN（Shearing Pad INside）在头盔内侧若干位置放置硅胶填充垫。斜向撞击时垫内硅胶剪切，允许头盔相对头部小幅转动，从而减少传到头部的旋转力。

## 配图

![[附件/t30-spin-pads.jpg]]
*图源：[road.cc《POC ramps up helmet safety with SPIN rotational impact technology》](https://road.cc/content/tech-news/227865-poc-ramps-helmet-safety-spin-rotational-impact-technology)。头盔内侧的蓝色剪切垫。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末。

## 结构原理

> 本节数字只写来源给出的；来源没有的写「来源未给出」。

### 堆叠方案

方向：从头盔外侧向头部。

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（外） | 头盔外壳与泡沫内衬 | 来源未给出 | 来源未给出 | 来源未给出 | 配图 |
| L2 | 布置在内侧若干位置的剪切垫 | 硅胶填充垫 | 垫的厚度和数量来源未给出 | 置于头盔内侧战略位置 | road.cc |
| L3（内） | 与头部接触的垫面 | 来源未给出 | 来源未给出 | 来源未给出 | — |

剖面示意：

```mermaid
flowchart TB
  A["L1 外壳与泡沫内衬"] --> B["L2 硅胶填充剪切垫"]
  B --> C["斜向冲击时垫内剪切"]
  C --> D["L3 贴头垫面"]
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| SPIN 剪切垫 | 多个，具体数量来源未给出 | 允许小范围相对转动并耗散旋转能量 | 硅胶 | road.cc、BikeRadar |
| 垫内硅胶囊 | 来源未给出数量 | 使垫能按规定方式运动 | 硅胶 | Design & Innovation Award：silicone bladders inserted into the pads |

### 装配顺序

> 来源没有给出装配步骤。

1. 在衬垫内放入硅胶囊（Design & Innovation Award）。
2. 把剪切垫放到头盔内侧的若干位置（road.cc）。
3. 固定方式来源未给出。

### 受力与运动分析

- **受力路径**：斜向冲击使头盔有相对头部转动的趋势。剪切垫允许小范围转动，road.cc 称这样可减少传到头部和脑部的力。
- **运动关系**：BikeRadar 写硅胶注入垫可在各个方向产生小幅剪切。垫本身剪切，而不是整片低摩擦塑料相对滑动。
- **失效风险**：剪切行程用尽后，垫不能继续提供相对运动（推断）。行程数值来源未给出。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 名称 | SPIN = Shearing Pad INside | road.cc、BikeRadar |
| 布置 | 放在头盔内侧战略位置 | road.cc |
| 运动 | 小范围转动，任意方向剪切 | road.cc、BikeRadar |
| 内部构造 | 垫内插入硅胶囊 | Design & Innovation Award |
| 剪切行程 | 来源未给出 | — |
| 垫厚 | 来源未给出 | — |

## 优缺点

**优点**
- 用局部垫处理旋转冲击，不必做成整圈滑层（road.cc）。
- road.cc 提到该方案旨在获得类似收益，同时避免限制贴合。

**缺点 / 代价**
- 垫的数量、厚度和允许剪切量来源未给出。
- 硅胶囊的密封和耐久性来源未给出。

## 可借鉴点

- 局部剪切垫可以放在需要相对运动的接触点，而不是覆盖整个内表面。
- 把“允许剪切的方向”和“剪切行程”分开规定；本案例来源只说明可多向剪切，未给行程。
- 区分硅胶剪切垫与硬质低摩擦滑片。

## 与库内类似案例的取舍

- 与 [[MIPS 头盔低摩擦滑动层：斜向撞击时相对滑动 10–15 mm]] 相比：MIPS 是低摩擦滑动层；SPIN 是硅胶填充垫自身剪切。
- 与 [[橡胶-金属硫化缓冲块：沙漏形与圆柱形机脚隔振器（对照橡胶膨胀螺母）]] 相比：后者是设备机脚上的硫化橡胶隔振块；本案例是头盔内侧的硅胶剪切垫。
- 与 [[TPU 包胶气囊角：拐角外凸空腔缓冲跌落冲击]]、[[PC 与 TPU 双层保护壳：硬背板抗弯与软边框包边吸能（对照气囊角）]] 相比：后两者靠外壳软胶或双层壳缓冲跌落；本案例不改变外壳，而在头盔内侧加剪切垫。

## 相关案例

- [[MIPS 头盔低摩擦滑动层：斜向撞击时相对滑动 10–15 mm]]
- [[安全帽 EPS 与 EPP 缓冲内衬：珠粒模压与硬壳堆叠]]
- [[橡胶-金属硫化缓冲块：沙漏形与圆柱形机脚隔振器（对照橡胶膨胀螺母）]]
- 分类索引：[[05-密封与防护 索引]]

## 来源与核实记录

- 主来源：[road.cc《POC ramps up helmet safety with SPIN rotational impact technology》](https://road.cc/content/tech-news/227865-poc-ramps-helmet-safety-spin-rotational-impact-technology)（媒体，英文）。2026-12-25 打开，核对 Shearing Pad INside、硅胶填充垫、内侧布置和配图。
- 交叉来源 1：[BikeRadar《POC's new SPIN padding is designed to protect your noggin》](https://www.bikeradar.com/news/pocs-new-spin-padding-is-designed-to-protect-your-noggin)（媒体，英文）。2026-12-25 打开，核对硅胶注入垫和各方向小幅剪切。
- 交叉来源 2：[Design & Innovation Award《POC SPIN technology》](https://design-innovation-award.com/winner/poc-spin-technology/)（奖项机构，英文）。2026-12-25 打开，核对垫内插入硅胶囊。
- 独立性：road.cc 与 BikeRadar 为不同媒体；Design & Innovation Award 为另一机构。三者都不是 POC 官网。
- 核实日期：2026-12-25（北京时间）。
