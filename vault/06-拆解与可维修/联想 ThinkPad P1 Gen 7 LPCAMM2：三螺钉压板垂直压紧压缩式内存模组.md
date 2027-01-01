---
标题: "联想 ThinkPad P1 Gen 7 LPCAMM2：三螺钉压板垂直压紧压缩式内存模组"
一级分类: "06-拆解与可维修"
二级分类: ["模块化设计", "可维修设计"]
应用产品: ["笔记本电脑（Lenovo ThinkPad P1 Gen 7）", "LPCAMM2 内存模组"]
材料: ["LPDDR5X 内存模组（模组底面为金色触点）", "铝合金（上下机身）"]
工艺: ["垂直压缩电连接", "螺钉压紧"]
标签: ["LPCAMM2", "CAMM2", "内存", "压缩连接器", "模块化", "ThinkPad"]
难度: "进阶"
来源平台: "iFixit"
来源链接: "https://www.ifixit.com/Guide/Lenovo+ThinkPad+P1+Gen+7+LPCAMM2+Memory+Replacement/172267"
补充来源: ["https://www.jedec.org/news/pressreleases/jedec-publishes-new-camm2-memory-module-standard", "https://psref.lenovo.com/syspool/Sys/PDF/ThinkPad/ThinkPad_P1_Gen_7/ThinkPad_P1_Gen_7_Spec.PDF", "https://www.notebookcheck-cn.com/ThinkPad-P1-7-LPCAMM2-Ultra.830871.0.html", "https://semiconductor.samsung.com/dram/module/lpcamm2/"]
收录日期: 2027-01-01
评分: 4
核实状态: "已核实（iFixit 拆装指南核实三螺钉与压缩连接器结构；JEDEC、联想 PSREF 与三星核实标准、机型配置和可拆性；中文 Notebookcheck 补充联想公布的空间与功耗数据）"
封面图: "附件/r39-b1-lpcamm-bracket.jpg"
tags: ["结构案例"]
---

# 联想 ThinkPad P1 Gen 7 LPCAMM2：三螺钉压板垂直压紧压缩式内存模组

> [!summary] 一句话概述
> ThinkPad P1 Gen 7 用可独立取出的压缩连接器夹在主板与 LPDDR5X 内存模组之间，再以三颗防脱螺钉通过压板垂直压紧，使低功耗内存仍可更换。

## 配图

![[附件/r39-b1-lpcamm-bracket.jpg]]
*图源：[iFixit LPCAMM2 更换指南](https://www.ifixit.com/Guide/Lenovo+ThinkPad+P1+Gen+7+LPCAMM2+Memory+Replacement/172267)；三颗防脱螺钉固定的 LPCAMM2 压板*

![[附件/r39-b1-lpcamm-module.jpg]]
*图源：[iFixit LPCAMM2 更换指南](https://www.ifixit.com/Guide/Lenovo+ThinkPad+P1+Gen+7+LPCAMM2+Memory+Replacement/172267)；捏住边缘垂直提起内存模组，露出底面触点*

![[附件/r39-b1-lpcamm-connector.jpg]]
*图源：[iFixit LPCAMM2 更换指南](https://www.ifixit.com/Guide/Lenovo+ThinkPad+P1+Gen+7+LPCAMM2+Memory+Replacement/172267)；取下的压缩连接器与主板金色接触区*

> 图片版权归原作者或原厂商所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算、不换算成看似精确的值。

### 堆叠方案

方向：**从笔记本底面（底盖一侧）向内到主板**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 底盖 | 铝合金 | 来源未给出 | 6 颗防脱十字螺钉加周边卡扣 | iFixit；联想 PSREF |
| L2 | LPCAMM2 压板及三颗螺钉 | 来源未给出 | 来源未给出 | 螺钉孔对准后按模组上标注顺序拧紧 | iFixit |
| L3 | LPCAMM2 内存模组 | LPDDR5X；底面金色触点 | 来源未给出 | 对准定位销平放在压缩连接器上 | iFixit |
| L4 | 压缩连接器（含弹性触点） | 来源未给出 | 来源未给出 | 单向防呆；定位销插入主板孔 | iFixit |
| L5 | 主板接触区 | 来源未给出 | 来源未给出 | 主板固定于机身，具体方式来源未给出 | iFixit |

剖面示意（仅表示层叠关系，非实际比例）：

```mermaid
flowchart TB
  L1["L1 底盖"]
  L2["L2 LPCAMM2 压板及三颗螺钉"]
  L3["L3 LPCAMM2 内存模组"]
  L4["L4 压缩连接器（含弹性触点）"]
  L5["L5 主板接触区"]
  L1 --> L2 --> L3 --> L4 --> L5
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| LPCAMM2 内存模组 | 1（单连接器、双通道） | 承载可更换 LPDDR5X 内存 | LPDDR5X | 联想 PSREF |
| 压缩连接器 | 1 | 在主板与模组之间建立可分离的电接触 | 来源未给出 | iFixit |
| 压板 | 1 | 把压紧力分布到内存模组 | 来源未给出 | iFixit；功能分布为推断 |
| 压板防脱螺钉 | 3 | 提供压缩预紧力 | 来源未给出 | iFixit |
| 电池 | 1 | 供电；更换内存前需整体取下 | 来源未给出 | iFixit |
| 底盖 | 1 | 封闭机身底部 | 铝合金 | iFixit；联想 PSREF |

### 装配顺序

下列步骤依据 iFixit 的重装说明。
1. 关机并断电，拆除底盖；取下由 6 颗防脱螺钉固定的电池（该机电池只能通过整体移除来断开）。
2. 捏住压缩连接器边缘，按唯一允许的方向放入，使定位销进入主板孔，确认连接器平整贴合。
3. 捏住内存模组边缘，对准定位销，平放到压缩连接器上；不要触摸底面金色触点。
4. 将压板放在模组上，对准螺钉孔。
5. 按模组标注的顺序拧紧三颗螺钉；iFixit 示例为中间 → 左 → 右，拧到贴紧即可，不得过紧。
6. 装回电池并拧紧 6 颗螺钉，装回底盖，沿侧边和转角按压使卡扣复位，再固定底盖螺钉。

### 受力与运动分析

- **受力路径**：三颗螺钉的预紧力传至压板，再经内存模组压缩连接器的弹性触点，最后由主板接触区承受；螺钉松开会解除压缩（推断自堆叠与拆装步骤）。
- **运动关系**：连接器、模组和压板均沿主板法向垂直装入或取出，没有 SODIMM 的斜插与下压翻转过程；定位销和单向防呆限制面内移动及装反。
- **失效风险**：抓握弹性触点会使其弯曲而导致接触失效；皮肤油脂污染触点会影响导电；螺钉过紧可能损坏模组；连接器未落平时应检查方向。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 标准 | JEDEC JESD318（2023-12-05 发布）规定 CAMM2 的电气与机械要求，涵盖 DDR5 与 LPDDR5/5X | JEDEC |
| 兼容性限制 | DDR5 与 LPDDR5/5X 使用共同的连接器设计，但引脚定义不同，安装方式也有意区分，防止装错模组 | JEDEC |
| 本机容量 | 1 个 LPCAMM2 连接器，双通道，最高 64GB LPDDR5X-7500，可升级 | 联想 PSREF |
| 紧固 | 3 颗十字防脱螺钉；拆卸顺序不限，安装按模组标记顺序；扭矩来源未给出 | iFixit |
| 触点清洁 | 误触后拟继续使用时，用 >90% 异丙醇和无绒布清洁 | iFixit |
| 空间与功耗 | 转述联想说法：相较 DDR5 SODIMM 节省 64% 空间，有功功率降低 61% | Notebookcheck CN |
| 模组外形尺寸、接触压力 | 来源未给出 | 上述来源 |
| 壁厚、配合间隙及具体受力值 | 来源未给出（本文已列明的参数除外） | 上述来源 |

## 优缺点

**优点**
- 保留 LPDDR 的低功耗特性，同时让内存可拆换，区别于焊接式板载 LPDDR。
- 单模组提供双通道；联想称相较 DDR5 SODIMM 节省空间。
- 压缩连接器本身可单独拆下更换。

**缺点 / 代价**
- 相比 SODIMM 双侧卡扣，增加了压板和三颗螺钉，装配需遵守拧紧顺序。
- 本机更换内存前必须拆除整个电池。
- 弹性触点精细，且本机只有一个连接器，扩展容量需更换整块模组。

## 可借鉴点

- 多触点板对板压缩连接可采用「独立连接器 + 定位销防呆 + 刚性压板」的组合。
- 在零件表面直接标出拧紧顺序，并在装配文件中区分拆卸与安装的顺序要求。
- 检查压板拆下后，连接器是否会随模组带起；应规定只能抓取边缘的操作区域。

## 与库内类似案例的取舍对比

与 [[SODIMM 双侧释放卡扣：斜插入槽后下压锁止（对照焊接 LPDDR）]] 相比：SODIMM 先斜插边缘金手指，再下压并由两侧卡扣锁住，拆装不需要拧内存本身的螺钉，但插槽会占用高度；LPCAMM2 把触点布置在模组底面，以压板和螺钉提供垂直预紧力，适合希望使用 LPDDR 且节省主板空间的薄型或高性能笔记本。若产品更看重低成本、免工具的内存拆装，SODIMM 仍更直接。

## 相关案例

- [[SODIMM 双侧释放卡扣：斜插入槽后下压锁止（对照焊接 LPDDR）]]
- [[ThinkPad T480 整张键盘作为可选服务 CRU：两颗螺丝滑出后拔排线]]
- [[Framework Laptop 13 主板整板更换：升级 CPU 即换带预装散热片的主板模块]]
- 分类索引：[[06-拆解与可维修 索引]]

## 来源与核实记录

- 主来源：[Lenovo ThinkPad P1 Gen 7 LPCAMM2 Memory Replacement](https://www.ifixit.com/Guide/Lenovo+ThinkPad+P1+Gen+7+LPCAMM2+Memory+Replacement/172267)（创建于 2024-04-24，iFixit）
- 补充来源：[JEDEC Publishes New CAMM2 Memory Module Standard](https://www.jedec.org/news/pressreleases/jedec-publishes-new-camm2-memory-module-standard)（2023-12-05，JEDEC）
- 补充来源：[ThinkPad P1 Gen 7 Product Specifications Reference（PSREF）](https://psref.lenovo.com/syspool/Sys/PDF/ThinkPad/ThinkPad_P1_Gen_7/ThinkPad_P1_Gen_7_Spec.PDF)（页面日期未记录，联想）
- 补充来源：[联想ThinkPad P1 7代首次采用全球首款LPCAMM2内存和英特尔酷睿Ultra处理器](https://www.notebookcheck-cn.com/ThinkPad-P1-7-LPCAMM2-Ultra.830871.0.html)（2024-04-24，Notebookcheck CN）
- 补充来源：[LPCAMM2 | DRAM](https://semiconductor.samsung.com/dram/module/lpcamm2/)（访问页标注 2026-12-23，三星半导体）
- 核实：2027-01-01 实际打开上述页面核对结构、拆装步骤与配图。JEDEC 新闻稿中的 2.85 mm 与 7.5 mm 是针对可堆叠单通道连接器的标准说明，未当作本机尺寸。
