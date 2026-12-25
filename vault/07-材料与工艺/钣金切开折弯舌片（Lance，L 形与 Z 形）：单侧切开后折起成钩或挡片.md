---
标题: 钣金切开折弯舌片（Lance，L 形与 Z 形）：单侧切开后折起成钩或挡片
一级分类: 07-材料与工艺
二级分类: ["钣金"]
应用产品: ["钣金件上的挂钩、定位与限位挡片（Conic）", "卡扣连接、层板挂钩、通风、线束固定、挡块、过线口（Wilson Tool）", "钣金平面上固定物体的卡钩（技术邻）"]
材料: ["未注明（Conic 未指定；Wilson Tool 按低碳钢/铝与不锈钢分别给宽度和角度公差建议）"]
工艺: ["钣金冲压成形（数控冲床 Lance & Form 模具；技术邻：卡钩一般要开模，样品或小批量可先在 NCT 冲床冲出工艺孔再用小模具冲出）"]
标签: ["舌片", "lance", "卡钩", "L 形折弯", "Z 形折弯"]
难度: 进阶
来源平台: 厂商技术文章
来源链接: https://www.conic.co.jp/en/tech/forming_tools/vol15.html
补充来源: ["https://www.conic.co.jp/en/tech/forming_tools/vol14.html", "https://www.conic.co.jp/en/tech/forming_tools/pdf/LANCE_L_BENDING.pdf", "https://www.conic.co.jp/en/tech/forming_tools/pdf/LANCE_Z_BENDING.pdf", "https://wilsontool.com/en-us/resources/design-basics-of-lance-forms", "https://www.jishulink.com/post/1861431"]
收录日期: 2026-12-18
评分: 4
核实状态: 已核实（Conic vol14、vol15 页面及两份 PDF、Wilson Tool 页面、技术邻 1861431 均于 2026-12-18 本轮打开核对）
封面图: 附件/a3-lance-l-conic-sheet.png
tags: ["结构案例", "舌片", "卡钩", "钣金"]
---

# 钣金切开折弯舌片（Lance，L 形与 Z 形）：单侧切开后折起成钩或挡片

> [!summary] 一句话概述
> 切开折弯舌片（Lance）是在钣金中间沿舌片轮廓切开三边，再把舌片向上折起：折一次成 L 形（L-bending），折两次成 Z 形（Z-bending），用来做挂钩、定位或限位挡片（Conic），也可做卡扣连接、层板挂钩、通风口、线束固定（Wilson Tool）。它和桥形切口的区别是：舌片只有根部与母板相连，端部是自由端；桥形切口两端都连着母板。

## 配图

![[附件/a3-lance-l-conic-sheet.png]]
*图源：[Conic《LANCE (L-BENDING)》成形模具技术资料 PDF](https://www.conic.co.jp/en/tech/forming_tools/pdf/LANCE_L_BENDING.pdf) 上半部分（对应页面 [Conic vol15](https://www.conic.co.jp/en/tech/forming_tools/vol15.html)）；左侧为 L 形舌片样件照片，右侧为「无预冲孔成形」与「预冲孔后成形」的俯视和剖面，标出舌片宽度 A、高度 H、弯曲半径 R 及无预冲孔时的侧面斜角 D°。原 PDF 页等比例栅格化并裁去页脚，未改绘*

![[附件/a3-lance-z-conic-sheet.png]]
*图源：[Conic《LANCE (Z-BENDING)》成形模具技术资料 PDF](https://www.conic.co.jp/en/tech/forming_tools/pdf/LANCE_Z_BENDING.pdf) 上半部分（对应页面 [Conic vol14](https://www.conic.co.jp/en/tech/forming_tools/vol14.html)）；Z 形舌片样件照片及无预冲孔/预冲孔后成形的俯视与剖面，舌片端部再折一次形成 Z 形。处理方式同上*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算。

### 堆叠方案

方向：**垂直于板面，从折起的舌片自由端到母板**。

| 层级 | 零件/部位 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（折起端） | 舌片自由端：L 形时为折起的直片；Z 形时端部再折一次，形成与板面近似平行的端部 | 与母板同材 | 90° 舌片高度（top to top）至少为板厚的 1.5 倍（Wilson Tool）；其余来源未给出 | 根部与母板一体 | Conic L/Z 剖面；Wilson Tool |
| L2 | 舌片根部弯曲区（半径 R） | 与母板同材 | 来源未给出 R 值 | 与母板一体 | Conic 剖面标注 R |
| L3 | 母板：舌片原位置留下三边切开形成的开口 | 来源未给出 | 来源未给出 | — | Conic 俯视图 |

剖面示意（文字，非尺寸图）：

```mermaid
flowchart TB
  A["L1 舌片自由端（L 形或 Z 形）"] --> B["L2 根部弯曲区 R"]
  B --> C["L3 母板（舌片处留下开口）"]
  D["被挂/被挡的零件或线束"] -.挂靠或限位.-> A
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 带舌片的钣金件 | 1 | 提供挂钩、定位或限位 | 来源未给出 | Conic、Wilson Tool |
| 舌片（L 形或 Z 形） | 按设计 | 挂住、卡住或挡住配合件、线束 | 与母板同材 | Conic「Used for hook, positioning and stopper」 |
| 配合件（零件、线束、层板等） | 来源未给出 | 被舌片挂住或限位 | 来源未给出 | Wilson Tool 用途列举 |

### 装配顺序

> 以下按来源描述整理成形顺序。

1. 可选：先在舌片端部或周围预冲孔（Conic「Forming after pre-hole」；Wilson Tool：90° 舌片视应用和材料可能需要在舌片周围或前方预冲）。
2. 模具沿舌片轮廓切开三边，同时把舌片向上折起（Conic：成形方向向上，向下成形会发生动作问题；Wilson Tool 同样建议向上成形）。
3. L 形：折一次；Z 形：折两次，端部再弯一次（Conic 图示）。
4. 把配合件挂到舌片上或靠在舌片上定位（推断：按用途描述）。

### 受力与运动分析

- **受力路径**：被挂或被挡的零件对舌片施加力，经舌片根部弯曲区传到母板（推断）。
- **运动关系**：舌片本身为静态特征；若作为卡扣使用，配合件装入时舌片可能弹性变形后回弹卡住（推断）。
- **失效风险**：无预冲孔成形时，若侧面斜角 D 不足，可能出现误切条料的问题（Conic NOTE 2）；向下成形时舌片在卸料时可能被弯折（Wilson Tool）。根部反复受力可能疲劳（推断）。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 无预冲孔时的侧面斜角 | 为防止误切条料，角度 D 必须大于 2°（推荐大于 5°） | Conic L/Z NOTE 2 |
| 预冲孔 | 预冲孔可提高模具寿命 | Conic NOTE 3 |
| 成形方向 | 向上成形；向下成形会出现动作问题（Conic）；Wilson Tool 称向下成形模具不自卸料，卸料时舌片可能被弯折，无法保证成形 | Conic NOTE 4；Wilson Tool 开头说明 |
| 舌片宽度 | 低碳钢和铝：宽度为材料厚度的 1.5 倍；不锈钢：2 倍；宽度小于 0.070"（1.78 mm）可能撕裂 | Wilson Tool |
| 90° 舌片高度 | 高度（top to top）至少为材料厚度的 1.5 倍 | Wilson Tool「Lance & Forms of 90°」 |
| 脱模斜度 | < 90° 舌片的大工位模具每侧应加 5° 斜度以利卸料 | Wilson Tool「Lance & Form < 90°」 |
| 角度公差 | 90° 舌片可保持 +0°/−3°（低碳钢和铝）、+0°/−5°（不锈钢） | Wilson Tool |
| 用途 | 挂钩、定位、限位（Conic）；< 90°：卡扣连接、层板挂钩、通风、装饰、线束；90°：通风、挡块、过线口（Wilson Tool） | 各来源 |
| 板厚适用范围 | 来源未给出 | — |

## 优缺点

**优点**
- 与母板一体成形，不增加挂钩或挡片零件（Conic 用途描述）。
- L 形、Z 形可按挂接方式选择；Z 形端部可形成近似平行于板面的卡槽（推断，依据 Conic Z 形剖面）。
- 可用于卡扣连接、线束固定、通风等多种用途（Wilson Tool）。

**缺点 / 代价**
- 舌片处留下开口，影响密封或外观（推断）。
- 需要专用成形模具；技术邻指出钣金中间的卡钩一般要开模，不能用折床折出。
- 成形方向受限，向下成形不利于卸料（Conic、Wilson Tool）。

## 可借鉴点

- 需要在钣金平面上挂线束或挡定位件时，优先考虑一体舌片，减少零件数量。
- 设计时确定是否预冲孔：预冲孔提高模具寿命（Conic）；无预冲孔时侧面斜角 D > 2°（推荐 > 5°）。
- 舌片宽度按材料区分：低碳钢/铝 1.5 倍板厚，不锈钢 2 倍板厚（Wilson Tool）。
- 与模具厂确认成形方向为向上。
- 图纸上写清舌片形状（L 或 Z）、高度和角度公差。

## 与库内类似案例的取舍对比

- 与 [[钣金冲压百叶窗：先切开再顶起仍连在板上的通风罩]]：百叶窗顶起后的罩体两端仍与板相连或呈罩状，以通风为主；舌片三边切开、只有根部相连，端部自由，可做钩或挡片。
- 与 [[钣金插舌与槽（Tab and Slot）：自定位拼装并避开尖角应力集中]]：插舌是板边伸出的平面凸舌，插入另一件的槽；舌片是板中间切开后折起的立体特征。
- 与 [[钣金折弯件设计规则：最小弯曲半径与预留切口]]：该篇讲折弯处的通用半径与切口规则；本篇讲板中间切开并折起的舌片特征及其专用参数。
- 与本轮 [[钣金桥形切口（Bridge、lance form）：两侧切开、中间拱起成桥，用于插板连接、卡线或导板]]：桥两端连母板，舌片一端自由。

## 相关案例

- [[钣金冲压百叶窗：先切开再顶起仍连在板上的通风罩]]
- [[钣金插舌与槽（Tab and Slot）：自定位拼装并避开尖角应力集中]]
- [[钣金折弯件设计规则：最小弯曲半径与预留切口]]
- [[钣金桥形切口（Bridge、lance form）：两侧切开、中间拱起成桥，用于插板连接、卡线或导板]]（本轮同批收录）
- 分类索引：[[07-材料与工艺 索引]]

## 来源与核实记录

- 主来源：[Conic《LANCE (L-BENDING)》技术指南页](https://www.conic.co.jp/en/tech/forming_tools/vol15.html) 及 [PDF](https://www.conic.co.jp/en/tech/forming_tools/pdf/LANCE_L_BENDING.pdf)、[Conic《LANCE (Z-BENDING)》技术指南页](https://www.conic.co.jp/en/tech/forming_tools/vol14.html) 及 [PDF](https://www.conic.co.jp/en/tech/forming_tools/pdf/LANCE_Z_BENDING.pdf)（英文，日本 Conic，同一机构）。2026-12-18 打开，核对用途（hook、positioning、stopper）、无预冲孔时 D > 2°（推荐 > 5°）、预冲孔提高模具寿命、只向上成形及样件照片与剖面。
- 交叉来源 1：[Wilson Tool《Design Basics of Lance & Forms》](https://wilsontool.com/en-us/resources/design-basics-of-lance-forms)（英文，2020-11-05）。2026-12-18 打开，核对 < 90° 与 90° 舌片的用途、宽度建议、90° 高度 ≥ 1.5 倍板厚、每侧 5° 斜度、角度公差及向上成形建议。
- 交叉来源 2：[技术邻《【产品设计】钣金件常用的结构设计形式，钩，桥，弹片。。。你都听说过吗？》](https://www.jishulink.com/post/1861431)（中文，2022-04-01）。2026-12-18 打开，核对第 1 节「钩」：钣金中间的卡钩冲压前有的需先开工艺孔，一般要开模，不能用折床折出；边上的卡钩可用折床折出。该文卡钩配图分辨率过低，未采用。
- 独立性：Conic、Wilson Tool、技术邻为 3 个不同机构。主来源为英文；本组其他篇多为中文主来源。
- 排除线索：Conic PDF 页脚含厂商地址、电话、邮箱，配图已裁去页脚。
- 核实日期：2026-12-18（北京时间）。
