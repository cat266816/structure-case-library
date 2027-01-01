---
标题: "微软 Xbox Series X 分体双主板：铸造铝中心骨架两侧夹持主板并形成并行散热风道"
一级分类: "06-拆解与可维修"
二级分类: ["模块化设计", "可维修设计"]
应用产品: ["微软 Xbox Series X（2020）"]
材料: ["铸造铝", "铜", "导热材料", "橡胶"]
工艺: ["铸造（铝中心骨架）", "螺丝固定"]
标签: ["游戏主机", "中心骨架", "分体主板", "散热风道", "电磁屏蔽"]
难度: "高级"
来源平台: "iFixit"
来源链接: "https://www.ifixit.com/Teardown/Xbox+Series+X+Teardown/138451"
补充来源: ["https://www.digitalfoundry.net/articles/digitalfoundry-2020-constructing-xbox-series-x-a-revolution-in-console-design", "https://www.gcores.com/articles/122465", "https://en.wikipedia.org/w/index.php?title=Xbox_Series_X_and_Series_S"]
收录日期: 2027-01-01
评分: 5
核实状态: "已核实（iFixit 实拆与 Digital Foundry 对微软硬件工程人员的访谈交叉核实；机核为 Digital Foundry 的译文，Wikipedia 补充说明，不另计为完全独立来源）"
封面图: "附件/r39-b2-xbox-series-x-exploded.jpg"
tags: ["结构案例"]
---

# 微软 Xbox Series X 分体双主板：铸造铝中心骨架两侧夹持主板并形成并行散热风道

> [!summary] 一句话概述
> Xbox Series X 以铸造铝中心骨架为整机脊柱，高功率主板和南桥主板分装其两侧，顶部单只轴流风扇向上排出经多个并行通道进入的空气。

## 配图

![[附件/r39-b2-xbox-series-x-exploded.jpg]]
*图源：[iFixit](https://www.ifixit.com/Teardown/Xbox+Series+X+Teardown/138451)；散热鳍片、中心骨架、主板屏蔽等部件的分离状态*

![[附件/r39-b2-xbox-series-x-center-chassis.jpg]]
*图源：[iFixit](https://www.ifixit.com/Teardown/Xbox+Series+X+Teardown/138451)；拆出的中心骨架及其导热接触区域*

![[附件/r39-b2-xbox-series-x-heatsink.jpg]]
*图源：[iFixit](https://www.ifixit.com/Teardown/Xbox+Series+X+Teardown/138451)；铜均热板与铝散热鳍片组成的散热器*

> 图片版权归原作者或原发布机构所有，仅作个人学习收藏。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」。

### 堆叠方案

方向：以竖放主机为基准，横向从一侧主板穿过中心骨架到另一侧主板列层；顶部风扇沿竖直方向工作，单列在末层。

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 铜均热板与铝散热鳍片 | 铜、铝 | 来源未给出 | 贴合 SoC 主板，使用导热材料 | iFixit 第11–12步；Digital Foundry |
| L2 | 主计算板（SoC、GDDR6、供电） | 来源未给出 | 来源未给出 | 安装在中心骨架一侧 | Digital Foundry |
| L3（中心） | 中心骨架 CCS | 铸造铝 | 来源未给出 | 整机基础，其他部件围绕其向外装配 | Digital Foundry；iFixit 第9、12步 |
| L4 | 南桥 I/O 主板 | 来源未给出 | 来源未给出 | 安装在中心骨架另一侧；SSD 等经导热材料接触铝骨架 | Digital Foundry；iFixit 第8–9步 |
| L5 | 外侧电磁屏蔽罩 | 金属 | 来源未给出 | 覆盖另一侧主板，同时允许空气流通 | iFixit 第12步 |
| L6（顶部） | 单只轴流风扇 | 来源未给出 | 130 mm（iFixit） | 位于主机顶部，向上排气 | iFixit 第4步；Digital Foundry |

剖面示意（仅表示层次与连接关系，非按比例绘制）：

```mermaid
flowchart TB
  L1["L1 铜均热板与铝散热鳍片"]
  L2["L2 主计算板（SoC、GDDR6、供电）"]
  L3["L3（中心） 中心骨架 CCS"]
  L4["L4 南桥 I/O 主板"]
  L5["L5 外侧电磁屏蔽罩"]
  L6["L6（顶部） 单只轴流风扇"]
  L1 -->|"导热接触"| L2
  L2 -->|"固定于一侧"| L3
  L3 -->|"固定于另一侧"| L4
  L4 -->|"外侧覆盖"| L5
  L6 -->|"向上抽吸空气"| L3
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 中心骨架 CCS | 1 | 提供刚度、辅助屏蔽、吸收热量并帮助主板散热 | 铸造铝 | iFixit 第12步；Digital Foundry |
| 主计算板 | 1 | 承载 SoC、GDDR6 内存和电源调节器 | 来源未给出 | Digital Foundry |
| 南桥主板 | 1 | 承载 I/O 等较低速功能 | 来源未给出 | Digital Foundry；iFixit 第8步 |
| 顶部轴流风扇 | 1 | 从底部吸入空气并从顶部排出 | 来源未给出 | iFixit 第4、12步；Digital Foundry |
| 主散热器 | 1 | 铜均热板把 SoC 热量传给铝鳍片 | 铜、铝 | Digital Foundry；iFixit 第12步 |
| 黑色橡胶绑带 | 来源未给出 | iFixit 认为主要用于隔振降噪 | 橡胶 | iFixit 第6步 |
| 外壳固定螺丝 | 外壳入口处2颗绿色 T8；全机螺丝种类为标准 T8 | 固定外壳及内部部件 | 来源未给出 | iFixit 第4、14步 |

### 装配顺序

> 依据 Digital Foundry 所述「从中心骨架向外搭建」的原则，并结合 iFixit 拆解顺序反推；不代表微软工厂的完整装配工艺。

1. 以铸造铝中心骨架为基础，在两侧分别安装主计算板与南桥主板，并布置导热材料。
2. 安装主计算板一侧的铜均热板与鳍片散热器，以及另一侧的局部电磁屏蔽。
3. 围绕中心组件布置电源、光驱等模块；iFixit 拆解时先移开电源才能继续接近主板三明治。
4. 安装顶部风扇、底部构件和外壳。Digital Foundry 提到微软工程师现场从中心骨架开始逐件搭出整机。

### 受力与运动分析

- **受力路径**：内部部件的重量和连接载荷汇集到中心骨架，中心骨架提供整机刚度；上一代 Xbox 更依赖外围外骨骼和外壳屏蔽，这一代改为以内部中心件为脊柱（Digital Foundry）。
- **运动关系**：结构件之间无运行中的相对运动。气流竖放时从底部进入，分成多个并行区域流过散热鳍片和主板，再由顶部风扇排出；风扇自身旋转。
- **失效风险**：中心骨架同时承担结构和导热，导热材料老化或复装不到位会影响 SSD、供电模块的散热（推断）。SSD 需要较深拆解才能触及；光驱电路板与主板存在配对关系，SSD 更换也受软件限制（iFixit）。单风扇失效会影响整机排风（推断）。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 整机尺寸与重量 | 15.1 cm × 15.1 cm × 30.1 cm；体积 6.86 L；重量 4.45 kg | Digital Foundry 参数表 |
| 风扇 | 单只轴流风扇；直径 130 mm | Digital Foundry；iFixit 第4步 |
| 风量 | 微软称整机风量比上一代多70%，仅散热器风量多20% | Digital Foundry |
| SSD 规格 | M.2 2230，22×30 mm | iFixit 第9步；Digital Foundry |
| 可维修评分 | 7/10 | iFixit 第14步 |
| 中心骨架牌号、壁厚 | 来源未给出；来源仅说明为铝铸件，未明确写出压铸工艺 | Digital Foundry；iFixit |
| 螺丝扭矩、导风间隙 | 来源未给出 | 上述来源 |

## 优缺点

**优点**
- 一个铸件集成承载、导热、导风和辅助屏蔽，减少外围结构。
- 分板布置使热源分散，并形成并行风道。
- 进入内部后，风扇、光驱、电源和无线板较易单独更换，螺丝种类统一。

**缺点 / 代价**
- 专用中心铸件与定制主板绑定，不能像标准 PC 主板那样跨机箱更换（推断）。
- 外壳入口螺丝藏在贴纸和暗门下。
- 深层 SSD 拆装步骤多，软件配对限制了硬件模块化带来的维修收益。

## 可借鉴点

- 高热密度整机可评估「中心承力件兼作散热与导风件」，但要同时验证结构刚度和热接触。
- 把高功率器件与低速 I/O 分置两侧，让冷空气并联进入各热区，避免后级吸入前级热风。
- 屏蔽设计采用板级局部屏蔽，并为冷却气流留出通路。
- 规划维修顺序时，把易损或需升级部件放在浅层；同时检查固件配对是否抵消机械可拆性。

## 与库内类似案例的取舍对比

[[Framework Desktop 免工具面板与标准件模块化]] 使用标准 Mini-ITX 主板、标准 120 mm 风扇和可拆面板，优先考虑用户升级与跨机箱复用。Xbox Series X 为紧凑塔式体积定制中心铸件和双主板，结构与散热集成度更高，但部件通用性较低。消费升级型 PC 适合 Framework 路线；固定配置、追求体积和噪声平衡的整机适合 Xbox 路线。

[[Mac Pro 2019 旋转把手外壳锁与免工具模块锁]] 同样把整机做成可维护的塔式系统，但重点在整个外罩向上滑出以及免工具扩展模块。Xbox 的外壳仍需用 T8 螺丝拆开，维修便利性主要体现在内部模块划分。

## 相关案例

- [[Framework Desktop 免工具面板与标准件模块化]]
- [[Mac Pro 2019 旋转把手外壳锁与免工具模块锁]]
- 分类索引：[[06-拆解与可维修 索引]]

## 来源与核实记录

- 主来源：[Xbox Series X Teardown](https://www.ifixit.com/Teardown/Xbox+Series+X+Teardown/138451)（2020-11-10，iFixit）
- 补充来源：[Building Xbox Series X: why Microsoft redefined the console form factor](https://www.digitalfoundry.net/articles/digitalfoundry-2020-constructing-xbox-series-x-a-revolution-in-console-design)（2020-03-29，Digital Foundry（含微软工程人员访谈））
- 补充来源：[译介|创造XboxSeriesX：Microsoft重新定义主机造型的幕后故事](https://www.gcores.com/articles/122465)（2020-04-13，机核 GCORES（Digital Foundry 原文中文翻译））
- 补充来源：[Xbox Series X and Series S](https://en.wikipedia.org/w/index.php?title=Xbox_Series_X_and_Series_S)（访问于2027-01-01，Wikipedia）

- 核实：2027-01-01 打开 iFixit 拆解数据与图片、Digital Foundry 访谈文章、机核译文及英文 Wikipedia。
- 独立性：机核文章明确标注翻译自 Digital Foundry，因此与 Digital Foundry 合并计为一个来源。
- 初始 Xbox Series X 使用铜均热板；Wikipedia 提到后续改版改用铜热管，本篇记录的是 2020 年初版。
