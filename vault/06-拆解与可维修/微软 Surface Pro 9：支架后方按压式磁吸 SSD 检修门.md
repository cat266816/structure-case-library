---
标题: "微软 Surface Pro 9：支架后方按压式磁吸 SSD 检修门"
一级分类: "06-拆解与可维修"
二级分类: ["模块化设计", "可维修设计"]
应用产品: ["平板电脑（Microsoft Surface Pro 9，Wi-Fi 版）"]
材料: ["来源未给出"]
工艺: ["按压弹出", "磁吸保持", "斜插 M.2 与螺钉固定"]
标签: ["Surface", "SSD", "M.2 2230", "检修门", "磁吸", "可维修"]
难度: "入门"
来源平台: "厂商技术文章"
来源链接: "https://learn.microsoft.com/zh-cn/surface/service-guides/surface-pro-9/surface-pro-9-component-disassembly-and-reassembly"
补充来源: ["https://www.ifixit.com/News/68671/does-the-surface-pro-9-mark-a-turning-point-for-repairability-at-microsoft", "https://www.xda-developers.com/surface-pro-9-upgrade-storage/"]
收录日期: 2027-01-01
评分: 4
核实状态: "已核实（微软中文维修文档核实开门、螺钉和插拔步骤；iFixit 拆解核实磁吸盖板；XDA 核实 2230 规格及不同版本的开门差异）"
封面图: "附件/r39-b1-surface-ssd-door.jpg"
tags: ["结构案例"]
---

# 微软 Surface Pro 9：支架后方按压式磁吸 SSD 检修门

> [!summary] 一句话概述
> Surface Pro 9 在背面支架下方设置独立的磁吸 SSD 检修门，免工具按压即可打开，再卸下一颗螺钉就能更换 M.2 2230 固态硬盘，无需拆屏幕。

## 配图

![[附件/r39-b1-surface-ssd-door.jpg]]
*图源：[微软 Surface Pro 9 维修文档](https://learn.microsoft.com/zh-cn/surface/service-guides/surface-pro-9/surface-pro-9-component-disassembly-and-reassembly)；按下 SSD 门顶部使其弹出*

![[附件/r39-b1-surface-door-install.jpg]]
*图源：[微软 Surface Pro 9 维修文档](https://learn.microsoft.com/zh-cn/surface/service-guides/surface-pro-9/surface-pro-9-component-disassembly-and-reassembly)；先将盖板一侧插入槽口，再按下另一侧*

![[附件/r39-b1-surface-ssd-screw.jpg]]
*图源：[微软 Surface Pro 9 维修文档](https://learn.microsoft.com/zh-cn/surface/service-guides/surface-pro-9/surface-pro-9-component-disassembly-and-reassembly)；用 3IP 螺丝刀拆卸固定 SSD 的单颗螺钉*

> 图片版权归原作者或原厂商所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算、不换算成看似精确的值。

### 堆叠方案

方向：**从平板背面（支架一侧）向内到主板**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 背面支架 | 来源未给出 | 开启约 90 度 | 合拢时遮住检修区域；展开后露出 SSD 门 | 微软；XDA |
| L2 | rSSD 检修门 | 来源未给出 | 来源未给出 | 一侧插入槽口，另一侧按下；磁吸保持 | 微软；iFixit |
| L3 | rSSD 固定螺钉 | 来源未给出 | 来源未给出；料号 13NL-5JN0V01 | 单颗 3IP（Torx-plus）螺钉 | 微软 |
| L4 | 可拆 SSD | 来源未给出；XDA 提及可选的散热屏蔽件 | M.2 2230 | 连接端插入主板 rSSD 连接器，另一端螺钉固定 | 微软；XDA |
| L5 | 主板 | 来源未给出 | 来源未给出 | 承载 SSD 连接器 | 微软 |

剖面示意（仅表示层叠关系，非实际比例）：

```mermaid
flowchart TB
  L1["L1 背面支架"]
  L2["L2 rSSD 检修门"]
  L3["L3 rSSD 固定螺钉"]
  L4["L4 可拆 SSD"]
  L5["L5 主板"]
  L1 --> L2 --> L3 --> L4 --> L5
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| rSSD 检修门 | 1 | 封闭并保护 SSD 仓 | 来源未给出 | 微软 |
| rSSD | 1 | 存储数据，可拆换 | 来源未给出 | 微软；XDA |
| rSSD 螺钉 | 1 | 固定 SSD，微软要求重复使用且勿损坏 | 来源未给出 | 微软 |
| 主板 rSSD 连接器 | 1 | 建立 SSD 与主板的电连接 | 来源未给出 | 微软 |
| 支架 | 1 | 支撑平板站立，同时隐藏检修门 | 来源未给出 | 微软 |

### 装配顺序

依据微软官方安装步骤。
1. 关机、断开电源，将屏幕朝下放在柔软的防静电垫上，支架展开约 90 度。按压旧门顶部，使其弹起后取下。
2. 如更换旧盘，先拧下 SSD 螺钉；SSD 会抬起约 15 度，捏住两侧以相同角度抽出。
3. 将新 SSD 的连接端以约 15 度插入主板连接器。微软维修文档要求更换为相同容量的微软 rSSD。
4. 用 3IP 螺丝刀拧紧螺钉至贴合，再旋转 45 度（1/8 圈），或直到完全固定。
5. 将检修门插入槽口并向下按合。
6. 按需要写入系统恢复镜像。

### 受力与运动分析

- **受力路径**：SSD 一端由连接器支撑，另一端由螺钉压在安装点上；外力经检修门边缘传到机身凹槽（推断）。
- **运动关系**：检修门：按下顶部后门弹出，再抬出；安装时先插入一侧，再压下另一侧。SSD：松开螺钉后绕连接器一端抬起约 15 度，再沿该角度直线抽出。正常使用时无相对运动。
- **失效风险**：螺钉损坏会影响复用；插拔角度不当可能损伤连接器（推断）；更换后需处理 BitLocker 和系统镜像。XDA 建议约 45 度插入，与微软的约 15 度不同，应以微软官方角度为准。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 开门方式 | Wi-Fi 版 Surface Pro 9：手指按下门顶部即弹出；Surface Pro 9 5G 版需用取卡针插入门上的孔 | 微软；XDA |
| 保持方式 | iFixit 描述为小型磁吸盖板；磁力来源未给出 | iFixit |
| SSD 固定 | 1 颗螺钉，3IP（Torx-plus）；XDA 称可用 Torx T3 | 微软；XDA |
| 插拔角度 | 微软约 15 度 | 微软 |
| 紧固 | 拧至贴合后再转 45 度；具体扭矩来源未给出 | 微软 |
| SSD 规格 | M.2 2230 | XDA |
| 整机维修评分 | iFixit 初评 7/10；2024 年 11 月更新为 8/10 | iFixit |
| 检修门材料、厚度、密封参数 | 来源未给出 | 上述来源 |
| 壁厚、配合间隙及具体受力值 | 来源未给出（本文已列明的参数除外） | 上述来源 |

## 优缺点

**优点**
- 更换存储不需要拆屏幕或打开整机。
- 检修门隐藏在支架下，保持背面外观完整。
- Wi-Fi 版开门无需工具。

**缺点 / 代价**
- 只解决存储的快速维护，其他部件仍需拆开整机。
- 微软维修文档限制更换相同容量的微软 SSD。
- 内存仍焊接在主板上。

## 可借鉴点

- 把高频维护或数据销毁相关部件布置在独立小门后，缩短维修路径。
- 利用支架、脚垫等已有外观件遮盖检修口。
- 小门可采用「一侧插舌 + 另一侧磁吸按压」结构，安装方向明确。
- 同一产品系列若有不同开门方式，应在文档中按型号区分，避免用户误撬。

## 与库内类似案例的取舍对比

与 [[Steam Deck 用户可更换 2230 SSD：单面规格、屏蔽罩转移与固定螺钉]] 相比，两者都用单颗螺钉固定 2230 SSD，但 Steam Deck 要打开整个后盖、拆主板防护板并断开电池，Surface Pro 9 只需从独立检修门进入。与同机的 [[微软 Surface Pro Kickstand 宽角摩擦铰链]] 相比，SSD 门是利用支架遮挡的便捷入口，而该铰链案例中更换铰链需拆下粘接屏幕。独立检修门适合功能单一、维护频繁的模块；若多个部件都需维护，整体可拆后盖更通用。

## 相关案例

- [[Steam Deck 用户可更换 2230 SSD：单面规格、屏蔽罩转移与固定螺钉]]
- [[微软 Surface Pro Kickstand 宽角摩擦铰链]]
- [[Valve Steam Deck OLED 可维修改版：金属螺纹柱、T6 Torx 与电池撬卡槽]]
- 分类索引：[[06-拆解与可维修 索引]]

## 来源与核实记录

- 主来源：[Surface Pro 9 组件反汇编和重新组装](https://learn.microsoft.com/zh-cn/surface/service-guides/surface-pro-9/surface-pro-9-component-disassembly-and-reassembly)（2025-07-21，微软 Microsoft Learn）
- 补充来源：[Does the Surface Pro 9 Mark a Turning Point for Repairability at Microsoft](https://www.ifixit.com/News/68671/does-the-surface-pro-9-mark-a-turning-point-for-repairability-at-microsoft)（2022-11-10，iFixit）
- 补充来源：[How to upgrade the storage on the Surface Pro](https://www.xda-developers.com/surface-pro-9-upgrade-storage/)（2022-10-18，更新于 2024-12-05，XDA Developers）
- 核实：2027-01-01 实际打开上述页面核对结构、拆装步骤与配图。来源未说明检修门是否为金属，因此正文不指定其材料。
