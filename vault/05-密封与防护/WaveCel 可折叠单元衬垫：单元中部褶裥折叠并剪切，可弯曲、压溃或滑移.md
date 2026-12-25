---
标题: WaveCel 可折叠单元衬垫：单元中部褶裥折叠并剪切，可弯曲、压溃或滑移
一级分类: 05-密封与防护
二级分类: ["跌落缓冲", "冲击缓冲"]
应用产品: ["Bontrager / Trek 的 WaveCel 自行车头盔插件"]
材料: ["可热成型共聚物（Plastics Engineering）"]
工艺: ["专用设备成型头盔插件（Plastics Engineering）"]
标签: ["WaveCel", "单元衬垫", "头盔", "剪切", "缓冲"]
难度: 进阶
来源平台: 厂商技术文章
来源链接: https://www.trekbikes.com/cn/zh_CN/wavecel/
补充来源: ["https://road.cc/offroad/content/feature/what-is-wavecel-12243", "https://www.plasticsengineering.org/2023/05/heads-up-new-helmet-design-resists-brain-trauma-000292/", "https://www.downdays.eu/gear/background/the-story-of-wavecel/"]
收录日期: 2026-12-25
评分: 4
核实状态: 已核实（2026-12-25 打开 Trek 中文 WaveCel 页、road.cc、Plastics Engineering 与 Downdays）
封面图: 附件/t30-wavecel-interior.jpg
tags: ["结构案例", "缓冲", "头盔", "WaveCel"]
---

# WaveCel 可折叠单元衬垫：单元中部褶裥折叠并剪切，可弯曲、压溃或滑移

> [!summary] 一句话概述
> WaveCel 是装在头盔内侧的可折叠单元衬垫。Trek 中文页把它的响应分成柔性、扭弯和位移三步；独立资料补充每个单元中部有褶裥，冲击时折叠并剪切，因此它不是普通蜂窝，也不是 MIPS 那种低摩擦滑层。

## 配图

![[附件/t30-wavecel-interior.jpg]]
*图源：[Downdays《The Story of WaveCel》](https://www.downdays.eu/gear/background/the-story-of-wavecel/)。头盔内侧可见波浪状单元衬垫。*

![[附件/t30-wavecel-exploded.png]]
*图源：[Plastics Engineering《Heads Up: New Helmet Design Resists Brain Trauma》](https://www.plasticsengineering.org/2023/05/heads-up-new-helmet-design-resists-brain-trauma-000292/)。头盔分解图，黄色层为单元衬垫。*

![[附件/t30-wavecel-sheet.jpg]]
*图源：同上。单元片材特写，可见重复的波浪形单元。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末。

## 结构原理

> 本节数字只写来源给出的；来源没有的写「来源未给出」。

### 堆叠方案

方向：从头盔外侧向头部。

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（外） | 头盔外壳及 EPS | 来源未给出外壳材料 | 来源未给出 | 来源未给出 | Trek 中文页说明部分型号后部仍为 EPS |
| L2 | WaveCel 插件：三维单元结构，单元中部有褶裥 | 可热成型共聚物 | 厚度需控制在十分之一毫米以内（Plastics Engineering）；单元尺寸来源未给出 | 作为插件装入头盔内部 | Plastics Engineering、Trek |
| L3（内） | 贴头一侧 | 来源未给出 | 来源未给出 | 来源未给出 | — |

剖面示意：

```mermaid
flowchart TB
  A["L1 外壳与部分 EPS"] --> B["L2 WaveCel 单元插件"]
  B --> C["单元先柔性，再折叠，再位移"]
  C --> D["L3 贴头一侧"]
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| WaveCel 插件 | 1 套，覆盖范围因型号而异 | 吸收线性和角度冲击能量 | 可热成型共聚物 | Trek 中文页、Plastics Engineering |
| EPS 后部或周边 | 因型号而异 | 未覆盖 WaveCel 的区域仍按 EPS 特性工作 | EPS | Trek 中文页 |

### 装配顺序

> 来源没有给出用户装配步骤。以下按制造与布置描述整理。

1. 用可热成型共聚物在专用设备上制成插件（Plastics Engineering）。
2. 把插件装到头盔内部。Trek 写明：部分型号覆盖前部、顶部和侧面，后部为 EPS；另一些型号前、后、顶、侧都覆盖。
3. 插件与外壳的具体固定方式来源未给出。

### 受力与运动分析

- **受力路径**：冲击先到达外壳，再进入 WaveCel。Trek 中文页：第一步，蜂窝结构的柔性减轻初始摩擦；第二步，每个小单元像汽车保险杠一样折叠；第三步，位移把能量从头部引向其他方向。
- **运动关系**：Plastics Engineering 写每个单元中部的褶裥在冲击下折叠并剪切。road.cc 把三种动作写成 flex、crumple 或 glide。Downdays 写该结构不仅像泡沫一样压缩，还可以剪切并允许相对转动，同时对这种转动施加阻力。
- **失效风险**：未覆盖插件的周边或后部仍接近 EPS（Trek 中文页）。Trek 也写明没有任何头盔能完全防止受伤。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 三步响应 | 柔性、扭弯、位移 | Trek 中文页 |
| 单元细部 | 每个单元中部有褶裥，冲击时折叠并剪切 | Plastics Engineering |
| 几何特性 | 设计具有负泊松比：从上压缩时，侧面也会收缩 | Plastics Engineering |
| 厚度控制 | 厚度需可重复到十分之一毫米以内 | Plastics Engineering |
| 质量代价 | road.cc 写 WaveCel 增重仅 53 g | road.cc |
| 覆盖范围 | 因型号而异，部分后部仍为 EPS | Trek 中文页 |
| 单元尺寸 | 来源未给出 | — |

## 优缺点

**优点**
- 同一衬垫可以弯曲、折叠和位移，兼顾线性和角度冲击（Trek、road.cc）。
- 单元可剪切，而不只是法向压缩（Plastics Engineering、Downdays）。

**缺点 / 代价**
- 部分型号后部仍是 EPS，保护并不在整个内表面相同（Trek 中文页）。
- 制造要求厚度重复到十分之一毫米，工艺要求高（Plastics Engineering）。
- 单元壁厚和节距来源未给出。

## 可借鉴点

- 若要同时处理法向压缩和切向转动，可在单元中部预留褶裥，让单元先弯、再折、再剪切。
- 插件不必铺满整个内腔，但要在说明里标出仍由 EPS 承担的区域。
- 负泊松比单元在压缩时侧向也收缩，布置时要给侧向变形留空间（推断，依据负泊松比描述）。

## 与库内类似案例的取舍

- 与 [[MIPS 头盔低摩擦滑动层：斜向撞击时相对滑动 10–15 mm]] 相比：MIPS 是低摩擦滑动层，靠相对滑动；WaveCel 是带褶裥的单元衬垫，靠单元折叠和剪切，不是单独的滑片。
- 与 [[安全帽 EPS 与 EPP 缓冲内衬：珠粒模压与硬壳堆叠]] 相比：EPS/EPP 是珠粒泡沫；WaveCel 是共聚物单元插件。
- 与 [[VICIS 头盔的弧形晶格衬垫：弹性体晶格屈曲吸能，外层网格加固]] 相比：VICIS 是打印杆件晶格；WaveCel 是热成型的波浪状单元，单元中部有褶裥。
- 与 [[TPU 包胶气囊角：拐角外凸空腔缓冲跌落冲击]] 和 [[PC 与 TPU 双层保护壳：硬背板抗弯与软边框包边吸能（对照气囊角）]] 相比：后两者是电子产品外壳的软胶角或硬软分层；本案例是头盔内衬的可折叠单元。

## 相关案例

- [[MIPS 头盔低摩擦滑动层：斜向撞击时相对滑动 10–15 mm]]
- [[安全帽 EPS 与 EPP 缓冲内衬：珠粒模压与硬壳堆叠]]
- [[VICIS 头盔的弧形晶格衬垫：弹性体晶格屈曲吸能，外层网格加固]]
- 分类索引：[[05-密封与防护 索引]]

## 来源与核实记录

- 主来源：[Trek 中国《WaveCel 头盔》](https://www.trekbikes.com/cn/zh_CN/wavecel/)（厂商，中文）。2026-12-25 打开，核对柔性、扭弯、位移三步，以及不同型号的覆盖范围。
- 交叉来源 1：[road.cc《What is WaveCel》](https://road.cc/offroad/content/feature/what-is-wavecel-12243)（媒体，英文）。2026-12-25 打开，核对 V 形共聚物层，以及 flex、crumple、glide 和 53 g。
- 交叉来源 2：[Plastics Engineering《Heads Up: New Helmet Design Resists Brain Trauma》](https://www.plasticsengineering.org/2023/05/heads-up-new-helmet-design-resists-brain-trauma-000292/)（行业媒体，英文）。2026-12-25 打开，核对可热成型共聚物、单元中部褶裥、负泊松比和厚度公差，以及配图。
- 交叉来源 3：[Downdays《The Story of WaveCel》](https://www.downdays.eu/gear/background/the-story-of-wavecel/)（媒体，英文）。2026-12-25 打开，核对压缩之外还可剪切，并查看内侧配图。
- 独立性：Trek/Bontrager 为品牌方；road.cc、Plastics Engineering、Downdays 为不同媒体机构。
- 核实日期：2026-12-25（北京时间）。
