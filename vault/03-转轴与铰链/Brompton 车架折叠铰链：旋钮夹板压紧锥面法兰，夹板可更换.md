---
标题: "Brompton 车架折叠铰链：旋钮夹板压紧锥面法兰，夹板可更换"
一级分类: "03-转轴与铰链"
二级分类: ["折叠铰链", "夹紧锁"]
应用产品: ["Brompton 折叠自行车的车架主铰链与车把立管铰链"]
材料: ["原厂夹板与旋钮：Hands On Bike 写原厂为注塑树脂旋钮，夹板本身材料未给出牌号", "车架铰链法兰：来源未给出材料牌号"]
工艺: ["未注明"]
标签: ["Brompton", "折叠车", "铰链夹板", "锥面", "易损件"]
难度: "进阶"
来源平台: "厂商技术文章"
来源链接: "https://us.brompton.com/stories/guides/folding-bike-buyers-guide"
补充来源: ["https://handsonbike.blogspot.com/2017/07/brompton-m6r-imperium-cycle-hinge-clamps.html"]
收录日期: 2026-12-04
评分: 4
核实状态: "已核实（Brompton 官方买家指南：铰链夹是折叠机构核心，会磨损，官方另售 replacement hinge clamp plates；Hands On Bike 对原厂旋钮夹板压紧锥面、消除间隙的说明。官方车主手册与夹板 PDF 本批为 Cloudflare 拦截页，不是真正 PDF，未引用，因此未把『过中凸轮』写成已核实结构——打开的两篇都没有写 over-centre cam。间隙数值来源未给出）"
封面图: "附件/brompton-stock-clamp.jpg"
tags: ["结构案例"]
---

# Brompton 车架折叠铰链：旋钮夹板压紧锥面法兰，夹板可更换

> [!summary] 一句话概述
> Brompton 的车架和车把立管各有一处折叠铰链，打开骑行时用带旋钮的夹板压在两侧锥面法兰上，把铰链两侧夹紧、消除活动间隙；官方把铰链夹板当成会磨损、可以单独更换的零件。它不是普通销轴合页那种「穿销就能骑」的结构，也不是本批已经核实的「过中凸轮」锁——打开的官方指南和车主改装文都没有写 over-centre cam。

## 配图

![[附件/brompton-stock-clamp.jpg]]
*图源：[Hands On Bike《Brompton M6R: Imperium Cycle Hinge Clamps》](https://handsonbike.blogspot.com/2017/07/brompton-m6r-imperium-cycle-hinge-clamps.html)（2017-07）；原厂夹板松开后会绕铰链转动，与车架对不齐，并且没有让使用者感知「已经松到可以折叠」的限位*

![[附件/brompton-replace-clamp.jpg]]
*图源：[Brompton《Folding bike buyer's guide》](https://us.brompton.com/stories/guides/folding-bike-buyers-guide)；官方配图「Person replacing hinge clamps on Brompton bike」，与正文「if they do wear out we also sell replacement hinge clamp plates」相对应*

![[附件/brompton-clamp-compare.jpg]]
*图源：Hands On Bike 同上；原厂夹板与一套售后夹板并排，作者写 stock clamp 的夹板看起来明显更厚。本篇只借用这张图看原厂夹板形态，不把售后件的结构写成原厂设计*

> 图片版权归原作者所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

### 堆叠方案

方向：**从车架（或立管）两侧的铰链法兰，到夹板，再到旋钮。折叠销轴在法兰中心，夹紧力垂直于锥面。**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 车架（或车把立管）一侧铰链法兰 | 来源未给出牌号 | 来源未给出外径与锥角 | 与另一侧法兰构成可折叠关节 | Brompton 指南：main frame 与 handlebar 两处铰链夹；Hands On Bike：frame 与 handlepost |
| L2 | 对侧铰链法兰，带锥面（tapered surfaces） | 来源未给出 | 锥角、配合间隙：来源未给出毫米值 | 两法兰对合后由夹板压紧 | Hands On Bike：press the clamp against the tapered surfaces of the frame. This removes any free play between the joints |
| L3 | 夹板（hinge clamp plate） | 原厂厚度大于作者所比的一套售后件（定性，无毫米数） | 原厂一对夹（车架+立管）重量：Hands On Bike 称 stock 为 105 grams a pair | 骑行时压在两侧锥面上；松开后应能转开，让关节自由折叠 | Hands On Bike；Brompton：replacement hinge clamp plates |
| L4 | 旋钮（hinge clamp knob） | Hands On Bike：injection molded resin（注塑树脂） | 来源未给出螺纹规格 | 旋转旋钮，把夹板压向锥面；每次使用都相当于重新调紧，作者认为因此日常不必另做间隙调整 | Hands On Bike |
| L5 | 折叠铰链的销轴 / 关节本体 | 来源未给出 | 来源未给出 | 松开夹板后，前轮可向后折、车把可放下 | Brompton 折叠顺序 |

剖面示意：

```mermaid
flowchart TB
  F1["法兰 A"] --- PIN["折叠销轴"]
  PIN --- F2["法兰 B（锥面）"]
  C["夹板"] -->|"旋钮压紧"| F1
  C -->|"压在锥面上，消除间隙"| F2
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 车架主铰链 | 1 | 把前三角折到车架一侧 | 未注明 | Brompton：Unscrew hinge clamp on main frame |
| 车把立管铰链 | 1 | 把车把放下 | 未注明 | Brompton：Undo the hinge clamp for the handlebar |
| 夹板 | 每处 1，官方可作为易损件单独买 | 压紧两侧法兰 | 未注明牌号 | Brompton：replacement hinge clamp plates |
| 旋钮 | 每处 1 | 施加压紧力 | 原厂为注塑树脂 | Hands On Bike |
| 销轴 | 来源未给出结构分解 | 折叠转动中心 | 未注明 | 由「关节 / joints」推断为销接，销径来源未给出，不编造 |

### 装配顺序

> 日常折叠按官方指南；夹板更换按「会磨损、可单买」这一事实，具体拆装扭矩来源未给出。

**日常折叠（Brompton 指南中的顺序，只摘与铰链夹有关的步）**

1. 拧开车架主铰链上的夹。
2. 前轮向后折并挂到车架上。
3. 再松开车把铰链夹，让车把落到位置。
4. 展开时反向操作，把两处夹重新拧紧。官方要求好的夹应当 snug, strong and don't rattle。

**夹紧原理（Hands On Bike 对原厂的描述）**

1. 夹板跨在铰链两侧。
2. 旋转旋钮，夹板压向车架的锥面，消除关节间隙。
3. 松开时，原厂没有「已经松到位」的挡位，旋钮转多了，夹板还会自己转歪，展开前要再对正。这是原厂操作上的特点，不是来源给出的故障尺寸。

### 受力与运动分析

- **受力路径**：骑行时的踏力和车架载荷经两侧法兰传递。夹板提供的是把两法兰压在锥面上的预紧，用来消除自由间隙；它不是把销轴「焊死」，而是靠锥面贴合来去旷量。预紧力数值：来源未给出。
- **运动关系**：夹紧时关节应无相对转动；松开后绕销轴折叠。车架与立管是两处独立铰链。
- **失效风险**：官方承认夹板会磨损，并出售替换夹板，说明它是故意做成可更换的消耗件。间隙毫米值、磨损极限：打开的指南没有给出数字，不编造。夹不紧会 rattling；树脂旋钮的手感和耐久，Hands On Bike 认为偏「不豪华」，但不等于官方承认提前失效。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 锁紧方式 | 旋钮驱动夹板，压在锥面上，消除关节间隙 | Hands On Bike |
| 易损件 | 官方出售 replacement hinge clamp plates，承认 daily use 下仍可能磨损失效 | Brompton 指南 |
| 原厂一对夹重量 | 105 g（车架+立管一对，Hands On Bike 称重） | Hands On Bike |
| 旋钮材料 | 注塑树脂 | Hands On Bike |
| 过中凸轮 | 本批已打开的官方指南与 Hands On Bike 均未描述 over-centre / 凸轮锁。官方手册与夹板规格 PDF 被 Cloudflare 拦截，不能当成已读 | 简报要求：失败来源勿假装 |
| 间隙检查数值 | 来源未给出 | — |

## 优缺点

**优点**
- 锥面加夹板，每次锁紧都在消除间隙，不必另备复杂的调整垫
- 夹板可单独更换，不必换整根车架
- 两处铰链把整车折到官方所说的「20 秒内可折」（官方对整套折叠动作的表述）

**缺点 / 代价**
- 原厂松开时没有明确挡位，夹板会转歪，操作步骤比某些快拆夹更琐碎（Hands On Bike）
- 树脂旋钮的手感与耐久是主观吐槽点，设计时仍要按官方的可更换策略准备备件
- 夹不紧会响、会旷，属于使用维护项

## 可借鉴点

- **折叠销和骑行锁要分开**：销管转动，夹板管消除间隙，不要指望光靠销的过盈去骑行
- **把夹板做成可更换件**：官方已经用售卖替换件承认它是磨损件
- **没有读到的机构不要写**：本批没有打开写「过中凸轮」的手册，就不能把凸轮锁写成事实
- 和普通销轴合页比：合页只给转动，Brompton 必须再加一套可反复锁紧的夹

## 与库中相似案例对比

| 对比项 | 本案例（Brompton 锥面夹板锁） | 普通销轴合页 | [[升程合页：螺旋面把开门旋转变成轴向抬升，越过地毯，并分左右手]] |
| --- | --- | --- | --- |
| 锁紧 | 旋钮夹板压锥面，消除间隙 | 通常无骑行级锁紧，门可以自由转 | 无夹板，靠螺旋面抬升 |
| 易损件 | 官方夹板可单独更换 | 销和轴套 | 螺旋轴管，视型号 |
| 运动 | 松开后折叠；锁紧后应无旷量 | 持续转动 | 边转边升 |
| 未核实项 | 过中凸轮、间隙毫米值未写 | — | 以该篇已打开样本为准 |

## 相关案例

- [[升程合页：螺旋面把开门旋转变成轴向抬升，越过地毯，并分左右手]]
- 分类索引：[[03-转轴与铰链 索引]]

## 来源与核实记录

- 主来源：[Brompton《Folding bike buyer's guide》](https://us.brompton.com/stories/guides/folding-bike-buyers-guide)——铰链夹是折叠机构的核心，应 snug、不 rattling；磨损失效后可买 replacement hinge clamp plates；折叠顺序中先松车架夹再松车把夹
- 独立第二来源：[Hands On Bike《Brompton M6R: Imperium Cycle Hinge Clamps》](https://handsonbike.blogspot.com/2017/07/brompton-m6r-imperium-cycle-hinge-clamps.html)（2017）——原厂旋钮夹板压锥面、消除 free play，树脂旋钮，原厂一对 105 g。文中售后套件只作对照，不写成原厂结构
- 排除：官方手册与夹板 PDF 本批为 Cloudflare / 验证页，不是真正 PDF，未引用
- 核实：2026-12-04 打开上述页面。未编造凸轮机构和间隙毫米值。
