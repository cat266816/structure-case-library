---
标题: "Framework Laptop 16 输入模块：底排滑出锁定，上排磁吸斜插入中板导槽"
一级分类: "06-拆解与可维修"
二级分类: ["模块化设计", "可更换输入模块"]
应用产品: ["Framework Laptop 16（Input Deck / Input Modules，不含 Expansion Bay 显卡模块，也不含 Laptop 13 扩展卡）"]
材料: ["模块壳体与中板材料牌号：来源未给出。Tom's Hardware 提到 Framework 计划调整触摸板和隔片底部的 teflon 位置以减小摩擦，但未给出牌号与厚度"]
工艺: ["输入模块热插拔：先向外拉出两处 Input Module 锁闩（露出红色为解锁），底排触摸板与隔片向底边滑出；上排键盘 / 数字键盘 / 隔片由强磁铁保持，用拉片提起，安装时略向下倾斜，把上沿滑进通风板下方，由磁铁和定位销落位，再推回锁闩"]
标签: ["Framework", "Laptop 16", "Input Modules", "热插拔", "磁吸", "模块化", "可维修"]
难度: "基础"
来源平台: "iFixit"
来源链接: "https://www.ifixit.com/Guide/How+to+Remove+and+Install+Input+Modules+for+your+Framework+Laptop+16/205709"
补充来源: ["https://guides.frame.work/Guide/How+to+Remove+and+Install+Input+Modules/311", "https://www.tomshardware.com/laptops/framework-laptop-16-review"]
收录日期: 2026-12-04
评分: 4
核实状态: "已核实（已打开 iFixit 指南 205709《How to Remove and Install Input Modules for your Framework Laptop 16》，与 Framework 官方指南 311 步骤一致：Input Modules 可热插拔；两个 Input Module 锁闩向外拉出、露出红色即解锁底排触摸板与隔片，将其向底边滑出；上排键盘 / 数字键盘 / 隔片由强磁铁保持，用拉片提起，安装时略向下倾斜并对准中板虚线，把上沿滑进通风板下方，磁铁与定位销落位后再锁上锁闩。触摸板可居左、中、右，但键盘居中时触摸板不能居左。iFixit API 记录该指南最近修改于 2026-02-03 20:53 UTC，即北京时间 2026-02-04 04:53。Framework 官网指南与 iFixit 为同一套官方步骤的不同托管，本篇不把二者计成两家独立机构。第二独立机构为已打开的 Tom's Hardware 评测：Andrew E. Freedman，2024-01-23；打开两侧锁闩、滑出触摸板和隔片、键盘斜插入后由磁铁落入连接器、用拉片挪动、再锁上甲板锁闩；并写明部分组合限制，以及「若其中一个部件坏了，更换很容易」。本篇不改写库内已有的 Expansion Bay 或 Laptop 13 扩展卡 / 磁吸边框案例。）"
封面图: "附件/framework16-input-modules-set.jpg"
tags: ["结构案例", "Framework", "Laptop 16", "Input Modules", "热插拔", "模块化"]
---

# Framework Laptop 16 输入模块：底排滑出锁定，上排磁吸斜插入中板导槽

> [!summary] 一句话概述
> Framework Laptop 16 把键盘甲板做成可热插拔的输入模块阵列：先向外拉出左右两处锁闩（露出红色表示解锁），底排的触摸板和隔片向底边滑出；上排的键盘、数字键盘或装饰隔片靠强磁铁保持，抓住拉片提起即可取下，装回去时略向下倾斜，让上沿滑进通风板下方，对准中板上的虚线和定位销，磁铁再把模块吸平。锁闩推回后，整组输入件在开机状态下也可以换。

## 配图

![[附件/framework16-input-modules-set.jpg]]
*图源：[iFixit 指南 205709：How to Remove and Install Input Modules for your Framework Laptop 16](https://www.ifixit.com/Guide/How+to+Remove+and+Install+Input+Modules+for+your+Framework+Laptop+16/205709) 配图。图中可见键盘、数字键盘、LED Matrix 隔片、装饰隔片，以及带两侧隔片的触摸板模块。官方指南把这些统称为 Input Modules，用来定制 Input Deck。*

![[附件/framework16-input-latch-unlocked-red.jpg]]
*图源：同一份 iFixit 指南中「Unlock / Lock the Input Modules」步骤配图。用指甲把输入模块锁闩向外拉出后，锁闩露出红色，表示底排触摸板和隔片已解锁。推回锁闩后红色被挡住，模块被重新锁住。*

![[附件/framework16-input-module-angled-install.jpg]]
*图源：同一份 iFixit 指南中上排隔片的安装步骤配图。模块略向下倾斜，上沿准备滑入通风板下方。指南要求对准中板上的虚线，放平后让磁铁把模块拉到位，并确认定位销进入模块、模块坐平。*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算、不换算成看似精确的值。

### 堆叠方案

方向：**从掌托底边向上，先是被锁闩约束的底排，再是磁吸的上排，最上面是通风板与中板导引。** 这是整机输入甲板的分区，不是又一块扩展卡的插拔教材。

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1（靠近用户的底边） | 左右各一处 Input Module 锁闩 | 来源未给出 | 锁闩行程、断面：来源未给出。解锁状态以露出红色为标志 | 向外拉出解锁，向内推回锁定；只直接锁住底排（触摸板模块和触摸板隔片） | iFixit / Framework 指南 Step「Unlock / Lock」 |
| L2 | 触摸板模块 + 触摸板隔片（底排） | 来源未给出。Tom's Hardware 称 Framework 计划调整触摸板和隔片底部 teflon 的位置，以减小摩擦、改善拼缝对齐 | 模块长宽、触控区尺寸：来源未给出 | 解锁后向笔记本电脑底边滑出并抬离；安装时先平放在切槽上使卡子对准，再下压并向上滑，与底边齐平 | iFixit Step 3–5、13–15；Tom's Hardware：those just slide out |
| L3 | 键盘、数字键盘、RGB Macropad、LED Matrix 或装饰隔片（上排） | 来源未给出 | 键盘键程：Tom's Hardware 写 Framework 称 1.5 mm travel，这是按键手感，不是模块锁紧尺寸。磁铁数量、磁吸力：来源未给出 | 强磁铁保持。拆除时抓住底部拉片，逐渐加力提起，避免模块突然弹出。安装时略向下倾斜，对准中板虚线，把上沿滑进通风板下方，放平后由磁铁拉到位，定位销进入模块 | iFixit Step 7–12；Tom's Hardware：put it in at an angle and lower it magnetically into connectors |
| L4 | 中板（Mid Plate）上的虚线、定位销，以及上方的通风板 | 来源未给出 | 虚线间距、销径：来源未给出 | 为上排模块提供对位；上沿被通风板压住，防止模块向上脱出 | iFixit「dotted lines on the Mid Plate」「alignment pegs」「ventilation plate」 |
| L5 | 甲板上的电连接器 | 来源未给出 | 针数、节距、是否热插拔专用连接器：来源未给出 | Tom's Hardware 写键盘斜放入后由磁铁落入连接器。官方指南声明模块可在不关机的情况下安装和拆除 | Tom's Hardware；iFixit 引言：hot-swappable, without turning off your laptop |

剖面示意：

```mermaid
flowchart TB
  Latch["L1 左右锁闩，拉出见红即解锁底排"] --> Bottom["L2 触摸板与隔片：向底边滑出"]
  Latch -.-> Top["L3 上排模块：拉片克服强磁铁"]
  Top --> Mid["L4 中板虚线 + 定位销 + 通风板下沿"]
  Top --> Conn["L5 甲板连接器（可热插拔，针数未给出）"]
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| Input Module 锁闩 | 2（左右各一） | 解锁或锁住底排模块 | 来源未给出 | iFixit Step 2、16 |
| 触摸板模块 | 1 | 指针输入，可放在左、中、右 | 来源未给出 | iFixit Step 1；Tom's Hardware |
| 触摸板隔片 | 指南按左右各一描述，用于填补触摸板两侧空位 | 填满底排宽度 | 来源未给出 | iFixit Step 1、3–4 |
| 键盘模块 | 1，可居左、中、右 | 主键输入 | 来源未给出。Tom's Hardware：白光背光为标准，RGB 背光另购，当时仅英语 | iFixit；Tom's Hardware |
| 数字键盘 / RGB Macropad / LED Matrix / 装饰隔片 | 按配置选配 | 填满上排剩余宽度，或提供宏按键、灯光 | 来源未给出 | iFixit 引言列出这些类型；Tom's Hardware 给出部分售价，但不作为结构参数 |
| 拉片 | 数字键盘 / 隔片：指南写底部一块拉片；键盘：沿底部两块拉片 | 提供克服磁铁的施力点 | 来源未给出 | iFixit Step 7、9 |
| 中板虚线、定位销、通风板 | 随中板 | 上排对位与向上防脱 | 来源未给出 | iFixit Step 10、12 |

组合限制（必须按原文保留，不要推广成未写明的规则）：

- 触摸板可在左、中、右；但若要把触摸板放在左侧，键盘不能装在中间。iFixit 原文：for the Touchpad Module to be on the left, the keyboard can't be installed in the center.
- Tom's Hardware 补充：键盘居中时，触摸板只能居中或偏右，不能偏左；键盘居右时，不能同时把键盘放在中或左（评测原句针对该种布置）；键盘居左时，触摸板可以居中或居左。

### 装配顺序

拆除（官方指南）：

1. 用指甲把两处 Input Module 锁闩向外拉出，直到露出红色。这一步解锁的是底排。
2. 把触摸板隔片向笔记本电脑底边滑动并抬离；另一侧隔片同样操作。
3. 把触摸板模块向底边滑动，断开连接后抬离。
4. 抓住数字键盘或隔片的拉片，逐渐加力提起，克服强磁铁后取下。键盘则用沿底部的两块拉片。
5. 需要进入机内时，Tom's Hardware 写还要继续拆中板螺钉等，那已超出输入模块本身；本篇只写甲板模块。

安装（官方指南，顺序与拆除相反）：

1. 把上排模块略向下倾斜，对准中板上的一条（隔片）或两条（键盘）虚线。
2. 将模块上沿滑进通风板下方，放平，让磁铁把它拉到位。检查定位销是否进入模块、模块是否坐平；否则取下重来。数字键盘需要两倍的空位宽度。
3. 把触摸板隔片放到位置上，底边略微探出，再向顶部方向滑入固定。
4. 把触摸板模块平放在切槽上，使卡子对准，下压并滑到与底边齐平。
5. 把两处锁闩推回，锁定底排。

### 受力与运动

- 底排：锁闩解锁后，模块沿前后方向滑动，靠卡子与滑入行程保持；锁闩提供防止滑出的最终约束。滑动力、卡子尺寸：来源未给出。
- 上排：主要保持力是强磁铁。指南特别警告要逐渐加力，避免模块猛然弹出。磁吸力数值：来源未给出。
- 上沿伸进通风板下方，限制模块向上脱出；定位销限制平面内错位。
- 电连接随模块落位完成。Tom's Hardware 把它写成磁铁把键盘放入连接器。插拔寿命、是否允许带电插拔的电气条件：除官方「可在不关机时安装和拆除」外，来源未给出。
- 拼缝对齐依赖模块坐平和底部减摩。Tom's Hardware 观察到模块之间可见缝隙，有时会对不齐；并转述 Framework 将调整 teflon 位置。这是装配公差问题，不是锁闩失效。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 底排保持 | 滑入卡子加左右锁闩；锁闩见红表示解锁，再沿前后方向滑出 | iFixit 指南 205709 |
| 上排保持 | 强磁铁 + 拉片 + 上沿伸进通风板下方；略向下倾斜再放平 | iFixit 指南 205709 |
| 对位 | 中板虚线与定位销；安装角度写成 slightly downward | iFixit 指南 205709 |
| 热插拔 | 官方允许不开机箱、不关机安装和拆除 | iFixit 引言；Tom's Hardware |
| 更换时间/难度 | 约 2–5 分钟，难度 Very easy | iFixit 指南 |
| 连接器针数、磁铁规格、锁闩载荷 | 来源未给出 | 已打开来源均未给出 |


- **同一块甲板用两套完全不同的保持方式。** 底排要承受掌托推力和点击，用滑入卡子加左右锁闩；上排要频繁换键盘或宏模块，用强磁铁、拉片和通风板下沿，换件时不必先碰锁闩。
- **热插拔被写成正式能力，而不只是「免工具」。** 官方允许不开机箱、不关机更换输入件，目标是使用中改布局，以及「坏一块换一块」（Tom's Hardware）。
- **用中板虚线和定位销做无工具对位。** 安装角度被明确写成 slightly downward，先入上沿再放平，避免先吸住导致销对不进。
- **组合不是任意拼积木。** 触摸板与键盘的左右位置互相约束，官方和评测都要求先查布局表。
- **本输入甲板与 Expansion Bay、Laptop 13 侧边扩展卡不是同一接口。** 本篇只写 Input Modules。

## 优缺点

**优点**

- 键盘、触摸板、隔片、宏模块都可以在几分钟内更换，指南标注约 2–5 分钟、难度 Very easy。
- 坏一块只换一块，不必拆整张键盘排线或整机上盖（对照需要螺丝的整张键盘 CRU）。
- 底排机械锁与上排磁吸分工清楚：锁闩只管容易被手掌推挤的一行。
- 热插拔让布局调整不必重启。

**缺点与风险**

- 上排强磁铁在拉起时可能突然脱开，指南为此要求逐渐加力。
- 模块之间有可见拼缝，评测认为对齐有时会差一丁点。
- 允许的键盘 / 触摸板位置组合有限制，装错会让用户误以为锁闩或磁铁坏了。
- 连接器针数、磁铁规格、锁闩载荷都未公开，设计复用时缺少定量依据。
- Tom's Hardware 认为整机（输入模块 + 扩展卡 + Expansion Bay）的复杂度已经偏高，输入甲板只是其中一层。

## 可借鉴点

- 在同一操作面上混合「滑动 + 锁闩」和「倾斜磁吸 + 上沿插入」两种模块，按载荷方向选择保持方式。
- 用颜色（露出红色）表达解锁状态，比只靠手感更不容易漏锁。
- 给强磁铁模块提供明确的拉片，并在步骤里写「逐渐加力」，减少弹飞和掉落。
- 把对位信息做在中板（虚线、定位销）上，而不是只写在说明书里。
- 若模块之间有拼缝，减摩和定位要一起设计，否则外观会暴露公差。
- 热插拔要在指南首页写明，而不是让用户猜能不能带电操作。

## 与库内类似案例的取舍对比

| 对比项 | 本案例：Framework Laptop 16 输入模块 | [[ThinkPad T480 整张键盘作为可选服务 CRU：两颗螺丝滑出后拔排线]] |
| --- | --- | --- |
| 更换单位 | 键盘、触摸板、隔片、宏模块可分别热插拔 | 整张键盘作为一块 CRU |
| 固定 | 底排锁闩 + 上排强磁铁、通风板下沿、定位销 | 两颗螺丝，滑出后再拔排线 |
| 是否要求关机 | 官方写可在不关机时安装和拆除 | 作为服务件更换，需按服务流程操作，不是使用中热插拔 |
| 何时选它 | 要把输入区做成可改布局、可单独报修的甲板 | 只要把整张键盘做成维修件，不需要运行中换模块 |

再对照 [[Framework Laptop 16 Expansion Bay 滑出式显卡模块]]：Expansion Bay 是机身尾部的显卡/壳模块，与 Input Deck 不是同一套锁闩和磁铁。也对照 [[Framework 笔记本模块化扩展卡与磁吸边框]]：那是 Laptop 13（及同族）侧边扩展卡和装饰边框，不要和 16 的输入甲板写成一篇。

另可对照 [[SODIMM 双侧释放卡扣：斜插入槽后下压锁止（对照焊接 LPDDR）]] 的「先斜插入再落位」，与上排键盘「略向下倾斜再被磁铁拉平」在动作上相似，但 SODIMM 不是用户热插拔的输入模块。

## 相关案例

- [[ThinkPad T480 整张键盘作为可选服务 CRU：两颗螺丝滑出后拔排线]]
- [[Framework Laptop 16 Expansion Bay 滑出式显卡模块]]
- [[Framework 笔记本模块化扩展卡与磁吸边框]]
- [[SODIMM 双侧释放卡扣：斜插入槽后下压锁止（对照焊接 LPDDR）]]
- 分类索引：[[06-拆解与可维修 索引]]

## 来源与核实记录

- 主来源：[iFixit 指南 205709：How to Remove and Install Input Modules for your Framework Laptop 16](https://www.ifixit.com/Guide/How+to+Remove+and+Install+Input+Modules+for+your+Framework+Laptop+16/205709)（热插拔声明、锁闩见红、底排滑出、上排拉片与强磁铁、倾斜安装、中板虚线与定位销、组合限制；配图已下载。API modified_date 对应 2026-02-03 20:53 UTC）
- 同产品官方核对：[Framework 指南 311：How to Remove and Install Input Modules](https://guides.frame.work/Guide/How+to+Remove+and+Install+Input+Modules/311)（步骤与 iFixit 指南一致，不另计独立机构）
- 第二独立机构：[Tom's Hardware：Framework Laptop 16 review](https://www.tomshardware.com/laptops/framework-laptop-16-review)（Andrew E. Freedman，Published 23 January 2024；打开两侧锁闩、滑出触摸板和隔片、键盘斜插入后磁吸落入连接器、拉片挪动、再锁上甲板锁闩；组合限制；部件损坏时容易更换；1.5 mm 键程与 teflon 调整只作评测转述）
- 核实：2026-12-04 打开上述页面并下载 iFixit 步骤图。未把 Expansion Bay 或 Laptop 13 扩展卡内容写入本篇结构参数。
