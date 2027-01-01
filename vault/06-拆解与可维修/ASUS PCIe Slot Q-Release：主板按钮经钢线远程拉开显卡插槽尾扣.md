---
标题: "ASUS PCIe Slot Q-Release：主板按钮经钢线远程拉开显卡插槽尾扣"
一级分类: "06-拆解与可维修"
二级分类: ["模块化设计", "可维修设计", "远程解锁"]
应用产品: ["ASUS ROG Maximus Z690 Hero", "ASUS TUF 及 ROG 等支持 PCIe Slot Q-Release 的主板"]
材料: ["钢（初代传动钢线，4Gamers）"]
工艺: ["未注明"]
标签: ["主板", "PCIe", "显卡", "远程解锁", "拉线传动"]
难度: "进阶"
来源平台: "厂商技术文章"
来源链接: "https://www.asus.com.cn/support/faq/1047530/"
补充来源: ["https://dlcdnets.asus.com/pub/ASUS/mb/13MANUAL/E_MB_Installation_Guide_EM_WEB.pdf", "https://www.4gamers.com.tw/news/detail/50695/asus-rog-maximus-z690-hero-unboxing", "https://unikoshardware.com/2024/04/asus-q-design-pcie-slot-q-release.html", "https://www.tomshardware.com/news/asus-pcie-slot-q-release-z690", "https://news.xfastest.com/asus/102249/rog-pcie-q-release/"]
收录日期: 2027-01-01
评分: 4
核实状态: "已核实（ASUS 中文支持页与安装手册、4Gamers 开箱、UNIKO 及 Tom's Hardware 交叉核实按钮位置、解锁操作和分代差异）"
封面图: "附件/r39-b2-asus-pcie-qrelease-diagram.jpg"
tags: ["结构案例"]
---

# ASUS PCIe Slot Q-Release：主板按钮经钢线远程拉开显卡插槽尾扣

> [!summary] 一句话概述
> ASUS 把被大型显卡散热器遮住的 PCIe 插槽尾扣解锁动作，通过钢线等传动引到主板右侧的按钮，用户按按钮即可释放显卡。

## 配图

![[附件/r39-b2-asus-pcie-qrelease-diagram.jpg]]
*图源：[ASUS 官方支持](https://www.asus.com.cn/support/faq/1047530/)；按下右侧 Q-Release 按钮，确认插槽卡扣被压下，再垂直向上取出显卡*

![[附件/r39-b2-asus-pcie-qrelease-photo.jpg]]
*图源：[4Gamers](https://www.4gamers.com.tw/news/detail/50695/asus-rog-maximus-z690-hero-unboxing)；ROG Maximus Z690 Hero 的 PCIe 插槽及末端卡扣，周围可见邻近的 M.2 散热片*

> 图片版权归原作者或原发布机构所有，仅作个人学习收藏。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」。

### 堆叠方案

方向：主板平放时从上到下列出显卡与插槽；传动机构则沿主板平面，从插槽尾端延伸到内存槽附近的按钮。

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（最上） | 显卡及散热器 | 来源未给出 | 来源未给出 | 金手指插入 PCIe x16 插槽；挡板另固定于机箱 | ASUS；XFastest |
| L2 | PCIe x16 插槽及尾端卡扣 | 来源未给出 | 来源未给出 | 插槽固定在主板；尾扣勾住显卡边缘 | ASUS 官方支持 |
| L3 | 传动件（初代为钢线） | 钢线（4Gamers） | 来源未给出 | 连接按钮与插槽卡扣 | 4Gamers |
| L4 | 远程释放按钮或后续型号的横杆 | 来源未给出 | 来源未给出 | 布置在靠近内存槽的主板区域；需占用 PCB 空间和安装孔 | Tom's Hardware；UNIKO |
| L5（最下） | 主板 PCB | 来源未给出 | 来源未给出 | 承载插槽、按钮及传动机构 | UNIKO |

剖面示意（仅表示层次与连接关系，非按比例绘制）：

```mermaid
flowchart TB
  L1["L1（最上） 显卡及散热器"]
  L2["L2 PCIe x16 插槽及尾端卡扣"]
  L3["L3 传动件（初代为钢线）"]
  L4["L4 远程释放按钮或后续型号的横杆"]
  L5["L5（最下） 主板 PCB"]
  L1 -->|"插入并被锁定"| L2
  L4 -->|"按压驱动"| L3
  L3 -->|"拉动解锁"| L2
  L2 -->|"固定"| L5
  L4 -->|"固定"| L5
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| PCIe x16 插槽 | 主槽位1个 | 承载并连接显卡 | 来源未给出 | ASUS |
| 插槽尾端卡扣 | 1 | 保持显卡不脱离插槽 | 来源未给出 | ASUS |
| Q-Release 按钮 | 1 | 提供远离显卡遮挡区的解锁输入 | 来源未给出 | ASUS；Tom's Hardware |
| 连接钢线 | 来源未给出 | 把按钮动作传至卡扣；4Gamers 描述的是 Z690 初代 | 钢 | 4Gamers |
| 后续型号的释放横杆 | 部分型号1个 | 以更大接触面的横杆替代圆形小按钮，例如 BTF 型号 | 来源未给出 | UNIKO；ASUS 官方支持 |

### 装配顺序

> 来源未给出工厂装配顺序。以下为装卡步骤，以及按官方说明整理的拆卡步骤。

1. 在系统断电状态下，将显卡对准主 PCIe x16 插槽并插入，使尾端卡扣扣住显卡。UNIKO 称初代机构在安装显卡时卡扣会弹起并锁定。
2. 固定显卡挡板并连接电源线（常规装机步骤，推断）。
3. 拆卡时先断电，解除机箱挡板上的固定；按钮式一手按下 Q-Release 按钮，另一手确认尾扣已压下或稍微抬起显卡。
4. 确认解锁后，沿垂直于主板的方向向上取出显卡。
5. 若为 ASUS 中文页所述的横杆式，向下压横杆至听到咔哒声即可解锁；不要手动把横杆拉回，取出显卡后横杆会自动回到直立锁定位置。

### 受力与运动分析

- **受力路径**：显卡重量及其在运输、振动中的载荷由 PCIe 插槽、尾端卡扣和机箱挡板共同承担（推断）。解锁时，手指压力作用在按钮上，初代通过钢线传递拉力，使尾扣离开显卡边缘。
- **运动关系**：初代：按按钮使尾扣向下压开；UNIKO 称松开按钮后卡扣不会立即回弹，需手动拉起或重新安装显卡才复位。第二代改为水平拉开卡扣；第三代横杆沿用水平释放；Q-Release Slim 则取消按钮，从靠近后置 I/O 的一端倾斜拔出显卡。各代不能混用同一操作方法。
- **失效风险**：未确认卡扣释放就硬拔显卡，可能损坏插槽或显卡（推断）。远距离传动增加零件，并占用 PCB 面积和开孔位置；UNIKO 认为这是 ROG ITX 主板未能采用该设计的原因之一。钢线松脱或卡滞会导致按钮无法解锁（推断）。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 按钮位置 | 靠近 DDR4/DDR5 内存槽 | Tom's Hardware |
| 传动方式 | Z690 初代通过连通的钢线拉开卡扣 | 4Gamers |
| 拆卡方向 | 垂直向上（按钮式）；Slim 另按倾斜方式 | ASUS 官方支持；ASUS 手册第61–62页 |
| 适用限制 | 4Gamers 称 Z690-I 因尺寸过小未设置 | 4Gamers |
| 按钮行程、操作力 | 来源未给出 | 上述来源 |
| 钢线直径、尾扣保持力 | 来源未给出 | 上述来源 |

## 优缺点

**优点**
- 解锁点移出显卡散热器、CPU 散热器和 M.2 散热片的遮挡区域。
- 减少用手指或工具伸入狭窄位置扳动尾扣的需要。
- 保留原有尾端卡扣的保持功能，只改变解锁输入位置。

**缺点 / 代价**
- 占用主板空间，小型主板较难布置。
- 按钮式通常需要一手按按钮、一手拔卡。
- 不同代际的复位方式不同，用户需要查看对应说明。

## 可借鉴点

- 当锁扣会被相邻部件遮挡时，可用拉线或连杆把操作点移到可见、可达的位置。
- 远程传动应设置明确的解锁确认点，例如本例要求确认尾扣已压下。
- 优先在布局早期为按钮和传动路径预留空间，避免与散热片、接口冲突。
- 同一名称下若有多代机构，维护文档应按代际分别说明复位方法。

## 与库内类似案例的取舍对比

[[PCIe x16 插槽尾部卡扣：显卡插入后尾端锁舌扣住，拔卡前按下或侧推锁舌]] 需要用户直接按压或侧推插槽末端的锁舌，结构简单、零件少；在显卡较小且周围空间充足时已经够用。Q-Release 保留尾扣功能并增加远程传动，适合大型显卡和高散热片主板，代价是空间和复杂度。

[[SODIMM 双侧释放卡扣：斜插入槽后下压锁止（对照焊接 LPDDR）]] 用模块两侧的卡扣直接锁定，拆卸时向两侧拨开，卡扣本身就会把模块抬起。它适合两侧可直接接触的内存；若锁点被遮挡，则更适合 Q-Release 这类间接操作。

## 相关案例

- [[PCIe x16 插槽尾部卡扣：显卡插入后尾端锁舌扣住，拔卡前按下或侧推锁舌]]
- [[SODIMM 双侧释放卡扣：斜插入槽后下压锁止（对照焊接 LPDDR）]]
- 分类索引：[[06-拆解与可维修 索引]]

## 来源与核实记录

- 主来源：[[主板]主板PCIe插槽Q-Release功能介绍](https://www.asus.com.cn/support/faq/1047530/)（最近更新2025-11-17，ASUS 中国）
- 补充来源：[Motherboard Installation Guide（E27635，Revised Edition V9）](https://dlcdnets.asus.com/pub/ASUS/mb/13MANUAL/E_MB_Installation_Guide_EM_WEB.pdf)（2026-01，ASUS）
- 补充来源：[華碩ROG Maximus Z690 Hero開箱：擁有PCIe 5.0 M.2擴充槽與顯卡快拆設計的全能主機板](https://www.4gamers.com.tw/news/detail/50695/asus-rog-maximus-z690-hero-unboxing)（访问于2027-01-01，4Gamers）
- 补充来源：[華碩最強 Q-Design 之四代 PCIe Slot Q-Release 的演變](https://unikoshardware.com/2024/04/asus-q-design-pcie-slot-q-release.html)（2024-04-14，UNIKO's Hardware）
- 补充来源：[Asus Z690 Q-Release Button Makes GPU Removal a Breeze](https://www.tomshardware.com/news/asus-pcie-slot-q-release-z690)（2021-10-26，Tom's Hardware）
- 补充来源：[ROG PCIe 插槽 Q-Release 新設計：獨立退卡按鈕拆顯卡不再手卡卡](https://news.xfastest.com/asus/102249/rog-pcie-q-release/)（2021-10-28，XFastest）

- 核实：2027-01-01 打开 ASUS 中文支持页、ASUS 安装手册、4Gamers、UNIKO、Tom's Hardware 和 XFastest。
- UNIKO 明确说明其分代回顾部分基于作者印象，因此正文只采用与结构相关的概述。钢线传动的证据来自 4Gamers 对 Z690 的描述，不推定所有后代都使用相同钢线。
