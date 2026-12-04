---
标题: "不锈钢螺纹咬死（Galling）：装配时钝化膜被擦破后冷焊卡死（对照氢脆延迟断裂）"
一级分类: "02-连接与紧固"
二级分类: ["反面案例", "螺纹连接"]
应用产品: ["不锈钢螺栓与螺母副", "食品与腐蚀环境紧固"]
材料: ["奥氏体不锈钢（Fastenal、Bodycote 均强调不锈钢最敏感）", "也会发生在铝、钛等能自生成氧化膜的合金（Fastenal）"]
工艺: ["螺纹滚压或切削", "装配拧紧", "可选 PTFE 等减摩涂层或表面硬化"]
标签: ["咬死", "Galling", "不锈钢", "冷焊", "反面案例"]
难度: "进阶"
来源平台: "厂商技术文章"
来源链接: "https://www.fastenal.com/fast/services-and-solutions/engineering/galling"
补充来源: ["https://www.fastenal.com/content/feds/pdf/Article%20-%20Galling.pdf", "https://www.bodycote.com/more-news/more-news-2020/how-to-reduce-galling-in-your-stainless-steel-fastener-applications/"]
收录日期: 2026-11-28
评分: 5
核实状态: "已核实"
封面图: "附件/galling-bodycote-demonstration.jpg"
tags: ["结构案例", "咬死", "Galling", "不锈钢"]
---

# 不锈钢螺纹咬死（Galling）：装配时钝化膜被擦破后冷焊卡死（对照氢脆延迟断裂）

> [!summary] 一句话概述
> 不锈钢螺纹在高接触压力下会擦破表面钝化膜，露出的金属凸点摩擦生热后发生冷焊，螺母与螺栓在装配当时就会卡死；这和氢脆「装后延迟断裂」不是同一件事。

## 配图

![[附件/galling-bodycote-demonstration.jpg]]
*图源：Bodycote《How to reduce galling in your stainless steel fastener applications》https://www.bodycote.com/more-news/more-news-2020/how-to-reduce-galling-in-your-stainless-steel-fastener-applications/ ；页面配图「Galling demonstration」，演示金属表面粘着磨损。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算、不换算成看似精确的值。

### 堆叠方案

方向：**从外螺纹到内螺纹的接触面（装配拧紧方向）**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 螺栓（外螺纹） | 不锈钢常见；也可为铝、钛等 | Fastenal 建议粗牙、2A/2B 配合，不要用细牙 | 拧入螺母或盲孔 | Fastenal《Galling》 |
| L2 | 螺纹接触面与氧化膜 | 不锈钢表面钝化膜 | 来源未给出膜厚 | 压力下膜被破坏后金属直接接触 | Fastenal；Bodycote |
| L3 | 螺母或内螺纹孔 | 常与螺栓同材，同材更容易咬死 | 来源未给出 | 螺纹副 | Fastenal：同材倾向更大 |
| L4（可选） | 润滑剂或 PTFE 等涂层 | 润滑剂 / PTFE 基涂层 | 来源未给出厚度 | 隔离金属、降低摩擦 | Fastenal；Bodycote 也把缺润滑列为因素 |

剖面示意：

```mermaid
flowchart TB
  A["拧紧：螺纹面高压"] --> B["钝化膜被擦破"]
  B --> C["金属凸点直接接触，摩擦热上升"]
  C --> D["冷焊咬死，无法拆出"]
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 螺栓 | 1 | 外螺纹承力件 | 不锈钢等 | Fastenal |
| 螺母或螺纹孔 | 1 | 内螺纹配对面 | 常为不锈钢；也可用异种合金降低咬死倾向 | Fastenal |
| 润滑或减摩涂层 | 按需 | 降低摩擦、隔离金属 | 润滑剂或 PTFE 基涂层；Bodycote 另介绍表面硬化 | Fastenal；Bodycote |

### 装配顺序

1. 清洁螺纹，按规定使用润滑或确认涂层完好。Fastenal 强调润滑是最有效的预防措施之一，但会改变扭矩–预紧力关系。
2. 用较低的扳手速度拧入。Fastenal 写：安装本身就会因摩擦生热，速度越快热量越大，越容易咬死。
3. 尽量避免使用自锁螺母（prevailing torque），尤其是尼龙嵌件锁紧螺母；若必须使用，Fastenal 建议尽量减少伸出螺母的螺纹圈数。该文还写，Fastenal 通常会给不锈钢尼龙嵌件螺母加蜡，但蜡受热影响，时间长了可能消失。
4. 一旦开始咬死，不要继续加大扭矩。Fastenal：继续拧可能导致螺栓扭断或滑牙；严重时螺母与螺栓完全焊住，无法拆下。

### 受力与运动分析

- **受力路径**：拧紧时螺纹牙侧承受法向压力和切向摩擦力。Fastenal 写：压力破坏保护氧化膜后，金属高点互相暴露，摩擦增大，两者结合产生的热量足以把螺母和螺栓熔接在一起。Bodycote 把咬死定义为压缩载荷下滑动表面的摩擦与粘着共同造成的机械磨损，后果是螺纹损伤、紧固件折断、接头削弱和螺栓卡死。
- **运动关系**：装配过程中内外螺纹相对旋转并轴向前进。一旦冷焊，相对运动被锁死。
- **失效风险**：与氢脆对照——咬死发生在装配当时，氢脆是装夹后延迟断裂。Fastenal 还指出一个容易误判的点：已经咬死的螺母和螺栓可能仍能通过螺纹、材料和力学性能的全部检验，只是无法配在一起工作。盲孔中的螺钉也常受影响（Bodycote）。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 定义 | 高压下的冷焊 / 粘着磨损，不锈钢尤其敏感 | Fastenal；Bodycote |
| 同类材料 | 同合金配对比异种合金更容易咬死 | Fastenal |
| 异种配对例 | 400 系螺母配 316 螺栓可以减轻咬死，但会降低组件整体耐蚀性 | Fastenal。Bodycote 未给这一组合，故只记 Fastenal |
| 牙型 | 用粗牙和 2A/2B 配合，不用细牙；粗牙公差更大、更能耐受搬运损伤 | Fastenal |
| 表面 | 滚压螺纹通常比切削螺纹更光，摩擦更小 | Fastenal |
| 润滑与涂层 | 润滑最有效；PTFE 基涂层能显著降低摩擦系数，但必须改用相应的扭矩–预紧关系 | Fastenal |
| 安装速度 | 降低扳手速度以减少摩擦热 | Fastenal。来源未给出转速上限 |
| 锁紧螺母 | 尽量避免自锁螺母，尼龙嵌件不锈钢副最常见 | Fastenal |
| 表面硬化（Bodycote） | Kolsterising 把表面硬度提高到通常高于 1000 HV，并宣称保持基体耐蚀性 | 仅 Bodycote 给出该工艺与「通常 >1000 HV」，Fastenal 未写，故分列 |

## 优缺点

**优点**
- 预防手段明确：润滑或减摩涂层、粗牙、低速、避免同材加自锁螺母，都可以在不改主体材料的情况下降低风险
- 异种不锈钢配对在部分场合可用（Fastenal 给出 400 系配 316 的例子）

**缺点 / 代价**
- 润滑会改变扭矩与预紧力的关系，按干态扭矩拧可能预紧不足或过大
- 异种材料配对可能牺牲耐蚀性
- 一旦严重咬死，往往只能破坏拆解，无法无损取出
- 检验合格并不保证不会咬死（Fastenal）

## 可借鉴点

- 不锈钢对不锈钢、又无润滑、还用电动工具高速拧细牙，是最需要事先拦截的组合
- 在图纸上写清：润滑种类、是否允许自锁螺母、推荐粗牙，以及扭矩要以润滑状态为准
- 不要把「装配当时卡死」和「装后过几小时才断」当成同一种失效；后者见氢脆篇
- 尼龙嵌件锁紧螺母在不锈钢副上要特别谨慎，这与库内 Nyloc 防松篇的使用场景要分开看

## 与库中相似案例对比

| 对比项 | 本案例 | [[高强度螺栓氢脆：电镀后若不去氢会在装夹后延迟脆断（对照螺纹咬死）]] | [[尼龙嵌件锁紧螺母（DIN 985 Nyloc）：预紧力矩、120°C 上限与安装方向]] |
| --- | --- | --- | --- |
| 时机 | 装配拧紧当时 | 装夹后数小时到数周才断 | 安装后靠嵌件摩擦防松 |
| 机制 | 钝化膜破坏后冷焊 | 氢原子在拉应力下导致延迟脆断 | 尼龙圈提供 Prevailing torque |
| 外观 | 螺纹粘连，可能扭断 | 平齐脆断，几乎无塑性变形 | 本身不是咬死，但会增加摩擦热 |
| 关系 | 本篇 | 对照「装后延迟断」 | Fastenal 指出该类螺母最容易诱发不锈钢咬死 |

## 相关案例

- [[高强度螺栓氢脆：电镀后若不去氢会在装夹后延迟脆断（对照螺纹咬死）]]
- [[尼龙嵌件锁紧螺母（DIN 985 Nyloc）：预紧力矩、120°C 上限与安装方向]]
- [[全金属锁紧螺母（DIN 980）：三点变形与金属嵌片的预紧力矩防松]]
- 分类索引：[[02-连接与紧固 索引]]

## 来源与核实记录

- 主来源：[Fastenal《Thread Galling》](https://www.fastenal.com/fast/services-and-solutions/engineering/galling) 及同文 PDF [Article - Galling](https://www.fastenal.com/content/feds/pdf/Article%20-%20Galling.pdf)（Rev. 3-4-09）。2026-11-28 经页面与 PDF 打开核对：冷焊定义、氧化膜破坏机制、粗牙 2A/2B、润滑与 PTFE、低速、避免尼龙嵌件锁紧螺母、同材与 400 系配 316 的说明。curl 对该域返回 403，正文以实际打开的页面为准。
- 第二独立机构：[Bodycote《How to reduce galling in your stainless steel fastener applications》](https://www.bodycote.com/more-news/more-news-2020/how-to-reduce-galling-in-your-stainless-steel-fastener-applications/)。2026-11-28 打开，核对咬死是摩擦加粘着的机械磨损、缺润滑/细牙/锁紧螺钉/表面偏软等因素，以及 Kolsterising 通常高于 1000 HV 的表述。配图下载自该页「Galling demonstration」。未把 Bodycote 的硬度数与 Fastenal 合并。
- 已打开但降权使用：myquicksample.cn 2026-10-14 一文也讨论咬死，但日期新、口吻像整理稿，其「转速 ≤15 rpm」「Ra ≤1.6」等独特数字未能被 Fastenal 或 Bodycote 交叉，故不引用。该站与 zcjtech 同属盈锋志诚嘉，不作为第二独立机构。
- 核实：2026-11-28 打开上述来源。对照氢脆篇，只强调「当时卡死」与「延迟断裂」的差别。

