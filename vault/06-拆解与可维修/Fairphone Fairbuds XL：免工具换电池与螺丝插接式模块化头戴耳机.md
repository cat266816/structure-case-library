---
标题: "Fairphone Fairbuds XL：免工具换电池与螺丝插接式模块化头戴耳机"
一级分类: "06-拆解与可维修"
二级分类: ["模块化设计", "可维修设计"]
应用产品: ["头戴式耳机（Fairphone Fairbuds XL，以 2023 款为主）"]
材料: ["100% 再生塑料", "100% 再生铝（头梁底座等结构件）", "织物或 PU 皮革（耳垫）", "锂离子电池"]
工艺: ["卡扣装配", "旋转卡接", "螺钉固定", "插接式电连接"]
标签: ["Fairphone", "耳机", "模块化", "可换电池", "USB-C"]
难度: "入门"
来源平台: "厂商技术文章"
来源链接: "https://support.fairphone.com/api/v2/help_center/en-us/articles/11194907396369.json"
补充来源: ["https://support.fairphone.com/hc/en-us/articles/37795824788242-How-to-replace-the-battery-and-speaker-cover-on-Fairbuds-XL", "https://support.fairphone.com/hc/en-us/articles/37796878271890-How-to-replace-a-speaker-unit-on-Fairbuds-XL", "https://support.fairphone.com/hc/en-us/articles/37797597882770-How-to-replace-the-headband-cover-and-cable-Fairbuds-XL-2023", "https://support.fairphone.com/hc/en-us/articles/37797016865298-How-to-replace-the-headband-base-on-Fairbuds-XL", "https://www.fairphone.com/wp-content/uploads/2023/05/Press_Release_Fairbuds_XL.pdf", "https://arstechnica.com/gadgets/2023/05/fairphones-user-repairable-headphones-will-offer-spare-parts-through-its-app/", "https://www.ifixit.com/News/117206/were-now-scoring-wireless-headphones-for-repairability", "https://www.notebookcheck-cn.com/Fairbuds-XL.1411217.0.html"]
收录日期: 2027-01-01
评分: 4
核实状态: "已核实（Fairphone 官方维修指南与新闻稿核实模块连接方式；Ars Technica 核实发布时的 11 个模块；iFixit 核实免工具换电池和 USB-C 模块化连接；Notebookcheck 中文评测补充第二代兼容性）"
封面图: "附件/r39-b1-fairbuds-labeled.jpg"
tags: ["结构案例"]
---

# Fairphone Fairbuds XL：免工具换电池与螺丝插接式模块化头戴耳机

> [!summary] 一句话概述
> Fairbuds XL 把耳机拆成电池、扬声器、耳垫、头梁及其线缆等独立模块，左耳罩掀盖即可免工具换电池，扬声器与头梁则用螺钉、锁杆和内部 USB-C 线连接。

## 配图

![[附件/r39-b1-fairbuds-labeled.jpg]]
*图源：[Ars Technica](https://arstechnica.com/gadgets/2023/05/fairphones-user-repairable-headphones-will-offer-spare-parts-through-its-app/)；Fairbuds XL 分解图，标注头梁、线缆、电池、扬声器等模块*

![[附件/r39-b1-fairbuds-parts.jpg]]
*图源：[Ars Technica](https://arstechnica.com/gadgets/2023/05/fairphones-user-repairable-headphones-will-offer-spare-parts-through-its-app/)；拆散后的耳机各部件*

![[附件/r39-b1-fairbuds-exploded.jpg]]
*图源：[iFixit](https://www.ifixit.com/News/117206/were-now-scoring-wireless-headphones-for-repairability)；iFixit 耳机维修评分文章中的 Fairbuds XL 爆炸图*

> 图片版权归原作者或原厂商所有，仅作个人学习收藏；出处见文末「来源与核实记录」。

## 结构原理

> 本节所有数字只写来源里给出的；来源没有就写「来源未给出」，不估算、不换算成看似精确的值。

### 堆叠方案

方向：**以左耳罩为主，从耳罩外侧盖向内；另列头梁连接链**

| 层级 | 零件 | 材料 | 厚度/尺寸 | 固定方式 | 依据 |
| --- | --- | --- | --- | --- | --- |
| L1 | 扬声器外盖 | 来源未给出（外壳塑料多使用再生塑料） | 来源未给出 | 卡扣；从上到下按压扣合 | Fairphone 电池指南 |
| L2 | 电池包（仅左耳） | 锂离子电池 | 800 mAh | 按朝向放入腔体并轻压；通过标准插头连接 | Fairphone |
| L3 | 扬声器单元 | 来源未给出 | 40 mm 动圈单元 | 每侧 2 颗十字螺钉固定到头梁底座；顶部插座接内部 USB-C | Fairphone |
| L4 | 头梁底座 | 再生铝 | 来源未给出 | 滑入头梁框架，银色锁杆下压锁定 | Fairphone |
| L5 | 头梁框架、内部线缆与头梁盖 | 来源未给出 | 来源未给出 | 线缆穿入头梁槽道，2023 款头梁盖可翻开 | Fairphone |
| L6 | 耳垫（朝向耳朵的一侧） | 织物或 PU 皮革 | 来源未给出 | 对准箭头后旋转至卡入 | Fairphone |

剖面示意（仅表示层叠关系，非实际比例）：

```mermaid
flowchart TB
  L1["L1 扬声器外盖"]
  L2["L2 电池包（仅左耳）"]
  L3["L3 扬声器单元"]
  L4["L4 头梁底座"]
  L5["L5 头梁框架、内部线缆与头梁盖"]
  L6["L6 耳垫（朝向耳朵的一侧）"]
  L1 --> L2 --> L3 --> L4 --> L5 --> L6
```

### 零件清单

| 零件 | 数量 | 功能 | 材料 | 依据 |
| --- | --- | --- | --- | --- |
| 电池包 | 1 | 供电 | 锂离子 | Fairphone |
| 扬声器单元 | 2（左、右） | 发声并容纳多数电子元件 | 来源未给出 | Fairphone；Ars Technica |
| 扬声器固定螺钉 | 每侧 2 | 连接扬声器与头梁底座 | 来源未给出 | Fairphone |
| 头梁底座 | 2（依左右耳结构） | 连接扬声器与头梁 | 再生铝 | Fairphone |
| 内部扬声器互连线 | 1 | 连接左右扬声器 | 来源未给出 | Fairphone |
| 耳垫 | 2 | 贴耳并参与佩戴 | 织物或 PU 皮革 | Fairphone |
| 机械密封垫 | 来源未给出 | 维持防护，不依赖周边胶 | 来源未给出 | Fairphone |

### 装配顺序

依据 Fairphone 官方安装步骤整理。
1. 关机。将内部 USB-C 线穿入头梁框架的槽道，再把头梁盖滑到线缆和框架上。
2. 将头梁底座滑入头梁框架，向下压银色锁杆锁定，合上头梁盖。
3. 把内部 USB-C 线插入扬声器顶部插座。
4. 对准头梁底座与扬声器的安装孔，用两颗十字螺钉固定；2023 款用 Phillips #00，2025 款用 Phillips #0。
5. 按型号要求的朝向放入左耳电池并轻压。2023 款带「yours to open, yours to keep」字样的一面朝上。
6. 从上到下按压扬声器盖，直到卡扣扣合。
7. 对准耳垫与扬声器上的箭头，旋转至咔哒锁紧。

### 受力与运动分析

- **受力路径**：佩戴时头梁的夹持和重量载荷经头梁底座、两颗螺钉传到扬声器单元，再传到耳垫（推断）。电气连接由独立的插接线缆完成，机械连接与电气连接分离。
- **运动关系**：耳垫绕耳罩轴线旋转装卸；扬声器盖沿边缘掀起；头梁底座沿头梁方向滑入，锁杆抬起解锁、压下锁定；耳罩在使用中可折叠。
- **失效风险**：内部 USB-C 未插到底会影响音频连接；电池方向错误会影响安装；替换右扬声器需要重新配对；按键、充电口、主 PCB 等仍需送修。

## 设计要点与参数

| 要点 | 内容 | 依据 |
| --- | --- | --- |
| 模块数量 | 发布时 Ars Technica 记为 11 个模块化部件；当前 Fairphone 支持页列出 9 类可更换备件 | Ars Technica；Fairphone |
| 电池 | 800 mAh，左耳罩内，免焊接更换 | Fairphone |
| 防护 | IP54；依靠机械密封垫和密封声学腔，重新拧紧螺钉即可，无需工厂重新封胶 | Fairphone |
| 跨代兼容 | 2025 款备件向后兼容 2023 款 | Fairphone |
| 重量与驱动 | 330 g；40 mm 动圈单元 | Fairphone 新闻稿 |
| 用户不可更换范围 | 耳机按键、USB-C 充电口、摇杆、主 PCB、麦克风、螺钉及副 PCB 需送 Fairphone 维修中心 | Fairphone |
| 螺钉扭矩、锁杆尺寸 | 来源未给出 | 上述来源 |
| 壁厚、配合间隙及具体受力值 | 来源未给出（本文已列明的参数除外） | 上述来源 |

## 优缺点

**优点**
- 最常消耗的电池可免工具更换，且不影响出厂降噪校准所需的密封（iFixit）。
- 头梁的衬垫、支撑结构和跨接耳罩线缆可分别更换。
- 跨代保持接口兼容，旧耳机可升级扬声器。

**缺点 / 代价**
- 多个可拆接口增加零件数量；耳机重量 330 g。
- 部分核心电子部件仍只能送修。
- 发布时 Fairphone 未承诺备件供应年限。

## 可借鉴点

- 按磨损频率安排维修层级：高频更换件用免工具卡扣，低频更换件用标准螺钉。
- 模块之间把承力连接和电气插接分开，便于单独更换线缆。
- 将声学密封布置在常规维修路径之外。
- 在电池和耳垫上印方向文字或箭头，降低装错概率。

## 与库内类似案例的取舍对比

与 [[AirPods Max 磁吸耳垫：垂直取下与对准吸合的用户可更换模块]] 相比，AirPods Max 只把耳垫做成磁吸快拆，耳垫以下仍有特殊螺钉和胶；Fairbuds XL 的耳垫采用旋转卡接，但模块化深入到电池、扬声器和头梁。与 [[Fairphone 6 螺丝模块化（屏、电池、摄像头、USB-C）]] 相比，两者同属 Fairphone 的螺钉模块化思路，耳机则进一步利用头梁锁杆和内部 USB-C 连接左右两侧。磁吸适合需要频繁、快速取下的单一外观件；螺钉加锁杆适合需要承受持续机械载荷的多模块产品（推断）。

## 相关案例

- [[AirPods Max 磁吸耳垫：垂直取下与对准吸合的用户可更换模块]]
- [[Fairphone 6 螺丝模块化（屏、电池、摄像头、USB-C）]]
- [[Framework Desktop 免工具面板与标准件模块化]]
- 分类索引：[[06-拆解与可维修 索引]]

## 来源与核实记录

- 主来源：[How to replace parts on your Fairbuds XL](https://support.fairphone.com/api/v2/help_center/en-us/articles/11194907396369.json)（Fairphone 支持页，更新于 2026-11-23，Fairphone）
- 补充来源：[How to replace the battery and speaker cover on Fairbuds XL](https://support.fairphone.com/hc/en-us/articles/37795824788242-How-to-replace-the-battery-and-speaker-cover-on-Fairbuds-XL)（2026-08-04，Fairphone）
- 补充来源：[How to replace a speaker unit on Fairbuds XL](https://support.fairphone.com/hc/en-us/articles/37796878271890-How-to-replace-a-speaker-unit-on-Fairbuds-XL)（2026-08-04，Fairphone）
- 补充来源：[How to replace the headband, cover, and cable (Fairbuds XL 2023)](https://support.fairphone.com/hc/en-us/articles/37797597882770-How-to-replace-the-headband-cover-and-cable-Fairbuds-XL-2023)（2026-08-04，Fairphone）
- 补充来源：[How to replace the headband base on Fairbuds XL](https://support.fairphone.com/hc/en-us/articles/37797016865298-How-to-replace-the-headband-base-on-Fairbuds-XL)（2026-08-04，Fairphone）
- 补充来源：[Fairphone’s modular headphones show audio products can be long-lasting and fair](https://www.fairphone.com/wp-content/uploads/2023/05/Press_Release_Fairbuds_XL.pdf)（2023-05-11，Fairphone）
- 补充来源：[Fairphone’s user-repairable headphones will offer spare parts through its app](https://arstechnica.com/gadgets/2023/05/fairphones-user-repairable-headphones-will-offer-spare-parts-through-its-app/)（2023-05-11，Ars Technica）
- 补充来源：[We’re Now Scoring Wireless Headphones for Repairability](https://www.ifixit.com/News/117206/were-now-scoring-wireless-headphones-for-repairability)（日期未确认，iFixit）
- 补充来源：[对抗一次性消费文化的耳机——Fairbuds XL（第二代）评测](https://www.notebookcheck-cn.com/Fairbuds-XL.1411217.0.html)（2026-09-29，Notebookcheck CN）
- 核实：2027-01-01 实际打开上述页面核对结构、拆装步骤与配图。不同时间的来源对可更换部件的计数口径不同，本文并列记录。
