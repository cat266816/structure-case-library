---
标题: Kali LDL 低密度层：开孔粘弹条置于泡沫内衬与头部之间，在较低冲击下开始压缩
一级分类: 05-密封与防护
二级分类: ["跌落缓冲", "冲击缓冲"]
应用产品: ["Kali 采用 LDL 条状衬垫的头盔，资料以 Shiva 全盔测试为例"]
材料: ["Armourgel 开孔粘弹材料（The MTB Lab）"]
工艺: ["条状衬垫分布在头盔内；早期原型曾手工粘贴（The MTB Lab）"]
标签: ["Kali", "LDL", "粘弹", "头盔", "低能量冲击"]
难度: 进阶
来源平台: 厂商技术文章
来源链接: https://www.kaliprotectives.com/blogs/journal/what-is-an-ldl-and-why-your-next-helmet-should-have-one
补充来源: ["https://themtblab.com/2017/06/kali-protectives-concussions-and-ldl-real-world-data.html"]
收录日期: 2026-12-25
评分: 4
核实状态: 已核实（2026-12-25 打开 Kali LDL 说明与 The MTB Lab 文章）
封面图: 附件/t30-kali-ldl.jpg
tags: ["结构案例", "头盔", "缓冲", "LDL"]
---

# Kali LDL 低密度层：开孔粘弹条置于泡沫内衬与头部之间，在较低冲击下开始压缩

> [!summary] 一句话概述
> Kali LDL 是放在头盔泡沫内衬与头部之间的低密度层。The MTB Lab 描述的一种实现，是把 Armourgel 开孔粘弹材料做成条状，分布在头盔内，使其在较低冲击下就开始压缩，并能沿多个方向变形。Kali 官网也说明 LDL 还有较软 EPS 层、锥形双密度 EPS 和 ERT 软聚合物网格等做法，本篇以条状粘弹垫为准。

## 配图

![[附件/t30-kali-ldl.jpg]]
*图源：[Kali《What is a Low Density Layer》](https://www.kaliprotectives.com/blogs/journal/what-is-an-ldl-and-why-your-next-helmet-should-have-one)。头盔内侧的绿色衬垫条。*

![[附件/t30-kali-sheet.png]]
*图源：同上。开孔材料片材特写。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末。

## 结构原理

> 本节数字只写来源给出的；来源没有的写「来源未给出」。

### 堆叠方案

方向：从头盔外侧向头部。

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（外） | 头盔外壳 | 来源未给出 | 来源未给出 | 来源未给出 | 配图 |
| L2 | 泡沫内衬 | EPS（Kali 讨论认证泡沫） | 来源未给出 | 来源未给出 | Kali |
| L3 | LDL 条状衬垫 | Armourgel 开孔粘弹材料 | 条的厚度和宽度来源未给出 | 置于泡沫内衬与头部之间；原型曾手工粘贴 | The MTB Lab |
| L4（内） | 头部 | — | — | 接触 LDL | The MTB Lab |

剖面示意：

```mermaid
flowchart TB
  A["外壳"] --> B["泡沫内衬"]
  B --> C["LDL 开孔粘弹条"]
  C --> D["头部"]
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 泡沫内衬 | 1 | 承担较高能量冲击 | EPS | Kali |
| LDL 条 | 多条，具体数量来源未给出 | 在较低冲击下压缩，并沿多个方向变形 | 开孔粘弹材料 | The MTB Lab |
| 外壳 | 1 | 分散外部冲击 | 来源未给出 | 配图 |

### 装配顺序

> 来源没有给出完整装配步骤。

1. 制成头盔泡沫内衬。
2. 把 LDL 条分布在泡沫内衬与头部之间（The MTB Lab）。
3. 早期原型由手工粘贴（The MTB Lab）。量产固定方式来源未给出。

### 受力与运动分析

- **受力路径**：冲击经外壳和泡沫传到 LDL，再传到头部。Kali 写普通 EPS 往往要到较高力才明显压缩，低密度材料在更低的力下就开始压缩吸能。
- **运动关系**：The MTB Lab 写 LDL 具有多向弹性，会在不同方向和不同大小的压力下伸展。它不是硬质滑片。
- **失效风险**：低密度层主要针对较低能量冲击；严重冲击仍依赖较密的泡沫（Kali）。条与条之间留有空隙以利通风，覆盖不连续（推断，依据条状分布）。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 位置 | 泡沫内衬与佩戴者头部之间 | The MTB Lab |
| 材料 | Armourgel 开孔粘弹材料，可透气、可重复冲击 | The MTB Lab |
| 形状 | LDL 条分布在头盔内，兼顾气流和舒适 | The MTB Lab |
| 官网列出的 LDL 形式 | 较软 EPS 层；Conehead 双密度 EPS 锥；ERT 软聚合物网格 | Kali |
| 测试 | The MTB Lab 转述 Armourgel 实验室 6 m/s 斜向冲击：Shiva 加 LDL 相对参照盔，峰值旋转加速度最多降低 20%，峰值线性加速度最多降低 30% | The MTB Lab |
| 条厚 | 来源未给出 | — |

## 优缺点

**优点**
- 在较低冲击下开始压缩，补充较硬 EPS 的工作范围（Kali）。
- 开孔结构有利于透气（The MTB Lab）。
- 可多向变形，不只做法向压缩（The MTB Lab）。

**缺点 / 代价**
- LDL 有多种实现，不能把条状粘弹垫当成所有 Kali 头盔的唯一结构（Kali）。
- 条的尺寸来源未给出。
- 较软 EPS 层形式通常会增加头盔厚度（Kali）。

## 可借鉴点

- 头盔内衬可以分成高能量泡沫和贴头的低密度层。
- 条状布置可在缓冲和通风之间留出通道。
- 写清具体是哪一种 LDL，避免把材料名称当成单一结构。

## 与库内类似案例的取舍

- 与 [[MIPS 头盔低摩擦滑动层：斜向撞击时相对滑动 10–15 mm]] 相比：MIPS 是硬质滑层；LDL 条是软的粘弹垫，靠压缩和多向变形。
- 与 [[安全帽 EPS 与 EPP 缓冲内衬：珠粒模压与硬壳堆叠]] 相比：后者是主缓冲泡沫；本案例是加在泡沫与头部之间的低密度条。
- 与本轮 POC SPIN 相比：SPIN 是硅胶填充剪切垫；LDL 是开孔粘弹条，重点是较低冲击下的压缩。
- 与 [[TPU 包胶气囊角：拐角外凸空腔缓冲跌落冲击]]、[[PC 与 TPU 双层保护壳：硬背板抗弯与软边框包边吸能（对照气囊角）]] 相比：后两者是电子产品外壳缓冲；本案例是头盔内衬分层。

## 相关案例

- [[MIPS 头盔低摩擦滑动层：斜向撞击时相对滑动 10–15 mm]]
- [[安全帽 EPS 与 EPP 缓冲内衬：珠粒模压与硬壳堆叠]]
- [[POC SPIN 剪切垫：硅胶填充垫在任意方向剪切，让头盔相对头部小幅转动]]
- 分类索引：[[05-密封与防护 索引]]

## 来源与核实记录

- 主来源：[Kali Protectives《What is a Low Density Layer and Why Your Next Helmet Should Have One》](https://www.kaliprotectives.com/blogs/journal/what-is-an-ldl-and-why-your-next-helmet-should-have-one)（厂商，英文，2025-07-10）。2026-12-25 打开，核对低密度层在较低力下开始压缩，以及三种 LDL 形式，并查看配图。
- 交叉来源：[The MTB Lab《Kali Protectives: Concussions and LDL – Real World Data》](https://themtblab.com/2017/06/kali-protectives-concussions-and-ldl-real-world-data.html)（媒体，英文）。2026-12-25 打开，核对 Armourgel 开孔粘弹材料、条状布置、位于泡沫与头部之间，以及测试数据。
- 独立性：Kali 为品牌方；The MTB Lab 为媒体。
- 核实日期：2026-12-25（北京时间）。
