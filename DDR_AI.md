<!-- toc-start -->

# 目录

[1. CPU 读一个地址，数据到底是怎么从 DDR 回来的？](#1-cpu-读一个地址数据到底是怎么从-ddr-回来的)  
　　[1.1 ——一次 Read，如何穿过整个 SoC？](#11-一次-read如何穿过整个-soc)  
　　[1.2 先把一个最容易说错的点钉死：Cache Miss 不等于访问 DDR](#12-先把一个最容易说错的点钉死cache-miss-不等于访问-ddr)  
　　[1.3 很多图会画成 CPU → AXI → DDR Controller，但别把示意图当成普遍结构](#13-很多图会画成-cpu-axi-ddr-controller但别把示意图当成普遍结构)  
　　[1.4 到了内存侧，地址开始换一种语言](#14-到了内存侧地址开始换一种语言)  
　　[1.5 理解 DRAM，最容易犯的错是把它想成一块很大的 SRAM](#15-理解-dram最容易犯的错是把它想成一块很大的-sram)  
　　[1.6 目标 Row 已经打开：Row Hit](#16-目标-row-已经打开row-hit)  
　　[1.7 Bank 当前没有打开目标 Row：先 ACT](#17-bank-当前没有打开目标-row先-act)  
　　[1.8 同一个 Bank 打开的是另一个 Row：Row Conflict](#18-同一个-bank-打开的是另一个-rowrow-conflict)  
　　[1.9 既然 Row Hit 少了一段开销，Scheduler 会不会专门“捡 Hit”？](#19-既然-row-hit-少了一段开销scheduler-会不会专门捡-hit)  
　　[1.10 很多图到 DRAM 把数据吐出来就画句号，我不建议这么画](#110-很多图到-dram-把数据吐出来就画句号我不建议这么画)  
　　[1.11 把路径压成一张图](#111-把路径压成一张图)  
　　[1.12 这张路径图最实际的用途，是改掉一种性能排查习惯](#112-这张路径图最实际的用途是改掉一种性能排查习惯)  
　　[1.13 最后收成 5 句话](#113-最后收成-5-句话)  
　　[1.14 下一篇就盯 Row Hit / Row Empty / Row Conflict](#114-下一篇就盯-row-hit-row-empty-row-conflict)  
　　[1.15 技术依据 / 参考资料](#115-技术依据-参考资料)  
　　　　[1.15.1 引用链接](#1151-引用链接)  
[2. DDR为什么不是接上就能用？](#2-ddr为什么不是接上就能用)  
　　[2.1 DDR不是一颗孤立的存储芯片](#21-ddr不是一颗孤立的存储芯片)  
　　[2.2 上电后，还需要初始化](#22-上电后还需要初始化)  
　　[2.3 DDR训练，核心是找到可靠采样窗口](#23-ddr训练核心是找到可靠采样窗口)  
　　[2.4 为什么换板、换颗粒可能出问题](#24-为什么换板换颗粒可能出问题)  
　　[2.5 验证不能只看能不能读写](#25-验证不能只看能不能读写)  
[3. LPDDR5/5X SDRAM 8.1核心解析：有效突发长度与命令时序约束（8.1-8.2）（Command Constraint and AC Timing）](#3-lpddr55x-sdram-81核心解析有效突发长度与命令时序约束81-82command-constraint-and-ac-timing)  
[4. 【读手册】由浅入深，理解DDR Prefetch](#4-读手册由浅入深理解ddr-prefetch)  
　　[4.1 Memory Cell 组织形式](#41-memory-cell-组织形式)  
　　[4.2 Bank Size](#42-bank-size)  
　　[4.3 Row, Column and Width](#43-row-column-and-width)  
　　[4.4 什么是 Prefetch？](#44-什么是-prefetch)  
　　[4.5 Prefetch 的实现](#45-prefetch-的实现)  

<!-- toc-end -->

---

# 1. CPU 读一个地址，数据到底是怎么从 DDR 回来的？

> 来源：https://mp.weixin.qq.com/s/7fglKiJ6TOE6I_vB95M-Bg
> 作者：烓围玮未
> update 2026/08/16 03 : 02
> **已截图**

## 1.1 ——一次 Read，如何穿过整个 SoC？

CPU 读一个地址。

写在 C 里可能只是一行代码。命中 L1 时，这件事很快就结束了；但如果它一路 miss，最后真的要去 DRAM 拿数据，这条 Load 会把 SoC 里一串模块都拉进来：

```
Cache
→ On-chip Interconnect
→ Address Decode / Memory Controller
→ DDR PHY / DRAM
→ 再沿返回路径回到 CPU
```

这一篇先把范围收窄。TLB、Coherence 细节、DDR Training、完整 Timing 参数都先不展开，只沿着一条最终访问 DRAM 的 Read Path 走一遍。

先看全局图。

![图1｜一次 DRAM-bound CPU Read 的高层路径](DDR_AI_assets/image-0015.png "图1｜一次 DRAM-bound CPU Read 的高层路径")

---

## 1.2 先把一个最容易说错的点钉死：Cache Miss 不等于访问 DDR

CPU 发出 Load，第一站通常还是 Cache。

如果数据就在 L1，DDR 根本不会参与。L1 miss 之后也一样，下一步可能是 L2、LLC、System Cache，或者一致性系统里的其他数据源。[1]

所以这条路径更接近：

```
CPU Load
    ↓
L1 Cache
 ├── Hit  → 数据返回
 └── Miss
        ↓
Lower-level / System Cache / Coherence
 ├── Hit / Found → 数据返回
 └── 仍无法满足
        ↓
DRAM-bound Request
```

这里最值得记的其实很简单：

> **Miss 只说明这一层没找到，不说明下一站就是 DDR。**

memory attributes 也会改变路径。比如 non-cacheable 场景就不一定按上面的 cacheable 路径走。为了不把文章拉到 MMU 和 Memory Attribute 里，后面统一讨论一个典型场景：cacheable Load 最终需要访问外部 DRAM。

![图2｜CPU Read 不等于 DDR Read](DDR_AI_assets/image-0016.png "图2｜CPU Read 不等于 DDR Read")

---

## 1.3 很多图会画成 CPU → AXI → DDR Controller，但别把示意图当成普遍结构

从处理器侧走向内存侧，中间一定要经过片上互连，但这段互连叫什么、怎么组织，取决于 SoC。

有的系统能看到 AXI fabric，有的会用 CHI / NoC，也有 Controller 直接接在 NoC-native interface 后面。

所以本文统一把它抽象成：

```
CPU / Cache System
        ↓
On-chip Interconnect
        ↓
Memory System
```

这张图只想表达一件事：这不是一根“地址线”。

Request 可能在这里经历 routing、arbitration、buffering 和 backpressure。多个 Master 同时访问内存时，它们共享的不只是 DDR，前面的路径也在共享。

这篇先不拆 NoC 和 Arbitration。只要先把这个直觉留下来：**请求到达 DDR Controller 之前，系统里已经可能发生排队。**

---

## 1.4 到了内存侧，地址开始换一种语言

CPU 和软件看到的是 System Physical Address。

DRAM 端最终需要的却是另一组东西：哪个 Rank、哪个 Bank、哪个 Row、哪个 Column。

中间怎么转换，别背成一张固定 bit 表。

在真实 SoC 里，路径可能是：

```
System Physical Address
          ↓
Address Decode / Remap
          ↓
Controller / Channel Interleave
          ↓
Target Memory Controller
          ↓
Controller-side DRAM Address Mapping
          ↓
Rank / Bank Group / Bank / Row / Column ...
```

这里有个很容易被框图误导的点：**Controller/Channel 的选择不一定全部发生在某一个 Memory Controller 内。**

例如，多 Memory Controller 系统可以在 NoC 一侧先做 interleave，把不同地址片段送到不同的物理 DDR Controller。[2] 请求到了目标 Controller 后，再继续做它负责的 DRAM Address Mapping。

所以更稳的说法不是“Memory Controller 把地址变成 Channel/Bank/Row”，而是：

> **Memory System 最终要把系统地址落到具体的 DRAM 位置；这件事在哪一级完成多少，取决于 SoC 实现。**

而且 Mapping 本身也常常是可配置的。AMD 的文档就明确给出不同 mapping，并指出不存在适合所有 workload 的 one-size-fits-all 方案。[3]

这不是一个只存在于文档里的细节。两个在线性地址上看起来很近的请求，经过 interleave 和 mapping 之后，可能落到不同 Controller / Bank，也可能反复撞在同一个 Bank 的不同 Row。

后面 Row Hit / Row Conflict 的差别，就是从这里开始埋下的。

![图3｜System Physical Address 如何进入 DRAM 地址世界](DDR_AI_assets/image-0017.png "图3｜System Physical Address 如何进入 DRAM 地址世界")

---

## 1.5 理解 DRAM，最容易犯的错是把它想成一块很大的 SRAM

先只看一个 Bank。

```
            DRAM Bank
        ┌─────────────┐
Row 0   │             │
Row 1   │   Cell      │
Row 2   │   Array     │
 ...    │             │
        └──────┬──────┘
               ↓
          Open Row
               ↓
          Column Read
```

访问某个 Row 之前，要先把它打开；同一个 Bank 同一时刻只有一个 Row 处于 open 状态。

这就带来三种完全不同的情况。

![图4｜一个 DRAM Bank 与 Row Buffer](DDR_AI_assets/image-0018.png "图4｜一个 DRAM Bank 与 Row Buffer")

## 1.6 目标 Row 已经打开：Row Hit

```
Target Row already open
        ↓
      READ
        ↓
等待 Read / CAS Latency
        ↓
      Data
```

Row Hit 省掉的是 Row 切换。

它并不意味着 READ 发出去以后数据立刻出现。CAS / Read Latency 还在，其他 DDR timing 也还在。[4]

这一点图里最好直接画出来。否则一个“READ → Data”的简图，很容易把“少了一段开销”误读成“这段访问没有延迟”。

---

## 1.7 Bank 当前没有打开目标 Row：先 ACT

```
ACT
 ↓
等待 tRCD
 ↓
READ
 ↓
等待 Read / CAS Latency
 ↓
Data
```

这里 `tRCD` 先按最朴素的方式理解：ACTIVATE 一个 Row 之后，到能够对它发 READ / WRITE 之间，要满足相应的最小时序要求。

完整 DDR Timing 很大，这篇没必要全塞进来。先抓住一点：**DRAM 命令之间不是“发完下一拍就随便继续”。**

---

## 1.8 同一个 Bank 打开的是另一个 Row：Row Conflict

假设现在打开的是 Row A，要读的却在 Row B。

基本机制会多出 Row 切换：

```
当前 open：Row A
        ↓
      PRE
        ↓
    等待 tRP
        ↓
      ACT Row B
        ↓
    等待 tRCD
        ↓
      READ
        ↓
等待 Read / CAS Latency
        ↓
      Data
```

对比就很直接了：

```
Row Hit
READ
```

```
Row Conflict
PRE → ACT → READ
```

差别不在“Hit”这个名字听起来更快，而在于 Conflict 暴露了额外的 close/open Row 操作和对应 timing。

这张图也只能理解到这里，不能拿它当逐周期 RTL 模板。真实 Controller 还要处理 scheduler、page policy、refresh、其他 pending request、column timing 等；Auto-Precharge 也可能改变后续是否还需要显式 PRE。[5]

![图5｜Row Hit、Row Empty、Row Conflict 三条机制路径](DDR_AI_assets/image-0019.png "图5｜Row Hit、Row Empty、Row Conflict 三条机制路径")

---

## 1.9 既然 Row Hit 少了一段开销，Scheduler 会不会专门“捡 Hit”？

Controller 前面通常不只有一笔 Request。

它可能同时看着多笔 pending request，并在 ordering / timing 允许的范围内调度或重排。[6][7]

把这件事抽象一下：

```
多个 Pending Request
        ↓
Controller Scheduler
        ↓
选择下一笔可以推进的请求 / 命令
```

这里别从“可以重排”再推一步，得出“所有 DDR Controller 都是 Row-Hit-First”。

官方资料能证明的是：Controller 会看 pending request，会做调度/重排，也会利用 page state、command overlap 等机会提高接口效率。[6][7]

至于具体是 FR-FCFS、什么优先级、怎么兼顾 QoS 和公平性，那是 Controller Microarchitecture 的下一层问题。本文不替所有实现下统一结论。

这也是我更愿意把 Memory Controller 看成“调度点”，而不只是一个 Request→DDR Command 的格式转换器。

---

## 1.10 很多图到 DRAM 把数据吐出来就画句号，我不建议这么画

DDR 侧真正开始返回数据后，典型路径可以抽象成：

```
DRAM
  ↓
DQ / DQS
  ↓
DDR PHY
  ↓
Memory Controller
  ↓
On-chip Interconnect
  ↓
Cache / Load Path
  ↓
CPU
```

DQ 是数据总线，DQS 用于读写数据采样相关的 strobe。[8]

`Memory Controller + DDR PHY` 也只是常见的架构分层，不是所有芯片必须物理拆成两个独立 IP。[9]

重点是：**DRAM Data Ready 不是这条 CPU Read 的终点。**

数据还要经过 PHY、Controller 和片上互连回到处理器侧。在本文聚焦的典型 cacheable、read-allocate 场景里，它通常还会参与 cache line refill，最后原始 Load 才完成。

![图6｜DRAM 数据返回 CPU 的路径](DDR_AI_assets/image-0020.png "图6｜DRAM 数据返回 CPU 的路径")

到这里，一条真正走到 DRAM 的 Read 才算追完整。

---

## 1.11 把路径压成一张图

```
CPU Load
   ↓
Address / Memory Attributes
   ↓
Private Cache
   ↓ miss
Lower-level / System Cache / Coherence
   ↓
若没有更近的数据副本满足
   ↓
DRAM-bound Request
   ↓
On-chip Interconnect
   ↓
System Address Decode / Remap / Interleave
   ↓
Target Memory Controller
   ↓
DRAM Address Mapping
   ↓
Bank / Row / Column ...
   ↓
Controller Scheduler
   ↓
当前目标 Row 状态？
   ├── Hit      → READ
   ├── Closed   → ACT → READ
   └── Conflict → PRE → ACT → READ
   ↓
Read / CAS Latency + 其他必要 timing
   ↓
DRAM Data
   ↓
DQ / DQS
   ↓
DDR PHY
   ↓
Memory Controller
   ↓
On-chip Interconnect
   ↓
Cache / Load Completion
   ↓
CPU 获得数据
```

![图7｜CPU → DDR → CPU 完整 Memory Read Map](DDR_AI_assets/image-0021.png "图7｜CPU → DDR → CPU 完整 Memory Read Map")

这张图要加一个很重要的阅读说明：

> **它是功能路径，不是逐周期波形。**

真实 CPU 可以有 non-blocking cache，同时挂着多笔 outstanding miss，甚至还有 prefetch 在并行推进。[10] 所以不要把图理解成“一条 Load 独占整条链路，走完以后下一条才能开始”。

框图负责把因果关系捋直，不能替代微架构时序。

---

## 1.12 这张路径图最实际的用途，是改掉一种性能排查习惯

看到“DDR 带宽不够”，第一反应如果只看 MT/s，往往看得太靠后了。

沿着今天这条路径，至少可以把问题先分成几层：

```
On-chip Interconnect
↓
Outstanding / Request Supply
↓
Memory Controller Scheduling
↓
Bank / Row Access Pattern
```

这不是固定 Debug SOP，这篇也不展开 Outstanding 或 NoC 性能模型。

它只是把排查视角从“DDR 频率够不够”往前拉：**请求有没有持续送到内存侧？Controller 有没有足够并行机会？访问模式是不是一直在制造 Row 切换？**

Row Conflict 就是一个很直观的例子。它比 Row Hit 多暴露一段 Row close/open 相关命令和 timing 压力，但这也不等于“一次 Conflict 固定多 X ns”。

多个 Bank 可以并行，Controller 会调度，其他流量也可能隐藏或放大这段开销。

所以看到理论带宽和实测吞吐之间有差距时，别急着把锅只扣在 DDR 频率上。先沿 Memory Path 看是哪一层没有把后面的能力喂起来。

---

## 1.13 最后收成 5 句话

1. **CPU Read 不等于 DDR Read。**
   某一级 Cache Miss 只说明这一层没找到，数据仍可能来自更低层 Cache 或其他一致性数据源。
2. **DRAM-bound Request 要先穿过片上 Memory System。**
   AXI、CHI、NoC 都可能出现，具体结构取决于 SoC。
3. **System Physical Address 最终还要落到 DRAM 的 Bank / Row / Column 等地址维度。**
   Controller/Channel selection 和 mapping 在哪里完成多少，是实现问题，不是固定模板。
4. **访问 DDR 不是固定成本。**
   Row Hit、Row Empty、Row Conflict 暴露的 Row 操作不同；Row Hit 也仍然有 READ/CAS latency。
5. **DRAM 把数据送上 DQ，不代表 CPU Read 已经结束。**
   返回路径还要经过 PHY、Controller、Interconnect 和 Cache / Load Completion。

把这五句话连起来，CPU → DDR → CPU 的 Read Path 就有了骨架。

---

## 1.14 下一篇就盯 Row Hit / Row Empty / Row Conflict

这篇只把三个状态放到了完整路径里，还没有回答一个更具体的问题：

> **Row Hit 到底省了多少东西？Row Empty 和 Row Conflict 为什么不能混成一个“Row Miss”？**

下一篇把 Bank、Row Buffer、Address Mapping 和 Scheduler 放到一起，专门拆这件事。

它也是继续理解 DDR Scheduler、Outstanding、QoS，以及“理论带宽为什么跑不满”的一个很好入口。

————————————————————————————————

转载说明：欢迎全文转载，无需授权；请保留作者「烓围玮未」及来源「微信公众号：芯片设计进阶之路（x\_chip）」，不得冒充原创或歪曲原意。

---

## 1.15 技术依据 / 参考资料

1. Arm, *Using Streamline to Guide Cache Optimization* — L1 refill 的数据源可以来自 L2、更远缓存或 main memory。
   https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/using-streamline-to-guide-cache-optimization[1]
2. AMD, PG313, *Memory Controller Interleaving* — NoC NMU 可跨多个 DDR Controller 做 interleaving，并把子事务路由到对应物理 Controller。
   https://docs.amd.com/r/en-US/pg313-network-on-chip/Memory-Controller-Interleaving[2]
3. AMD, PG313, *DRAM Address Mapping* — System physical address 到 DRAM row/column/bank/bank-group 的 mapping 通常可编程，不存在 one-size-fits-all mapping。
   https://docs.amd.com/r/en-US/pg313-network-on-chip/DRAM-Address-Mapping[3]
4. Intel, *System Memory Timing Support* — tCL、tRCD、tRP 等主内存 timing 定义与支持值。
   https://edc.intel.com/content/www/us/en/design/ipla/software-development-platforms/client/platforms/alder-lake-desktop/12th-generation-intel-core-processors-datasheet-volume-1-of-2/001/system-memory-timing-support/[4]
5. AMD, PG353, *Autoprecharge* — Controller 的 AutoPrecharge / look-ahead 行为示例。
   https://docs.amd.com/r/en-US/pg353-versal-acap-soft-ddr4-mem-ip/Autoprecharge[5]
6. AMD, PG313, *Memory Controller Feature Summary* — 支持 out-of-order command execution 以提升 SDRAM efficiency。
   https://docs.amd.com/r/en-US/pg313-network-on-chip/Memory-Controller-Feature-Summary[6]
7. AMD, PG353, *Controller Head of Line Blocking and Look Ahead* — 根据 page status 处理 page hit / page open，并允许多事务命令交错。
   https://docs.amd.com/r/en-US/pg353-versal-acap-soft-ddr4-mem-ip/Controller-Head-of-Line-Blocking-and-Look-Ahead[7]
8. Intel, *DDR4 Memory Interface* — DQ/DQS 与数据采样接口说明。
   https://edc.intel.com/content/www/us/en/design/products/platforms/details/raptor-lake-s/13th-generation-core-processors-datasheet-volume-1-of-2/003/ddr4-memory-interface/[8]
9. AMD, PG313, *PHY Architecture* — Memory Controller / calibration logic 与 dedicated PHY 的接口关系。
   https://docs.amd.com/r/en-US/pg313-network-on-chip/PHY-Architecture[9]
10. AMD, UG585, *Level 1 Caches* — Cortex-A9 L1 D-cache non-blocking，并支持多个 outstanding cache miss。
    https://docs.amd.com/r/en-US/ug585-zynq-7000-SoC-TRM/Level-1-Caches[10]

### 1.15.1 引用链接

[1]*https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/using-streamline-to-guide-cache-optimization*

[2]*https://docs.amd.com/r/en-US/pg313-network-on-chip/Memory-Controller-Interleaving*

[3]*https://docs.amd.com/r/en-US/pg313-network-on-chip/DRAM-Address-Mapping*

[4]*https://edc.intel.com/content/www/us/en/design/ipla/software-development-platforms/client/platforms/alder-lake-desktop/12th-generation-intel-core-processors-datasheet-volume-1-of-2/001/system-memory-timing-support/*

[5]*https://docs.amd.com/r/en-US/pg353-versal-acap-soft-ddr4-mem-ip/Autoprecharge*

[6]*https://docs.amd.com/r/en-US/pg313-network-on-chip/Memory-Controller-Feature-Summary*

[7]*https://docs.amd.com/r/en-US/pg353-versal-acap-soft-ddr4-mem-ip/Controller-Head-of-Line-Blocking-and-Look-Ahead*

[8]*https://edc.intel.com/content/www/us/en/design/products/platforms/details/raptor-lake-s/13th-generation-core-processors-datasheet-volume-1-of-2/003/ddr4-memory-interface/*

[9]*https://docs.amd.com/r/en-US/pg313-network-on-chip/PHY-Architecture*

[10]*https://docs.amd.com/r/en-US/ug585-zynq-7000-SoC-TRM/Level-1-Caches*

---

# 2. DDR为什么不是接上就能用？

> 来源：https://mp.weixin.qq.com/s/YJiSCAFmd4htdBL0GzLJEA
> 作者：芯片验证
> update 2026/09/15 22 : 07

芯片刚回片时，系统启动卡住，很多人第一反应会看BootROM、JTAG、软件镜像。但在复杂SoC里，如果DDR没起来，Bootloader、Linux、驱动和应用往往都会失去继续运行的基础。

memory test过不了，Bootloader加载失败，Linux启动到一半崩掉，或者数据偶发错误，表面看都是“内存不能用”。往下查，问题可能牵涉DDR Controller、PHY、DRAM颗粒、PCB走线、电源、时钟和训练参数。

DDR不是一颗接上线就自动工作的普通外设。软件最后看到的是一段内存地址，硬件背后却是一条高速、强时序约束、带有明显模拟特性的数字链路。

DDR能稳定工作，依赖的不是某一条读写命令，而是上电复位、Controller配置、PHY训练、时序校准、板级信号质量和软件初始化流程共同形成闭环。DMXAI芯片验证

## 2.1 DDR不是一颗孤立的存储芯片

从软件角度看，DDR很容易被理解成一段连续地址空间。CPU、DMA或NPU访问某个地址，数据读出来或者写进去，好像这块内存已经自然存在。

但从芯片工程角度看，这条路径并不简单。一次DDR访问通常要经过片上互连、DDR Controller、DDR PHY，再通过封装和PCB连接到外部DRAM颗粒。中间既有协议命令，也有高速数据采样；既有数字控制逻辑，也有延迟、阻抗、电源噪声和时钟相位。

所以DDR问题经常不像普通寄存器错误那样直接。一个配置bit写错，可能表现为训练失败；一组时序参数不匹配，可能表现为偶发数据错误；板级或电源问题，也可能只在某些温度、电压或频率条件下暴露。

## 2.2 上电后，还需要初始化

DDR上电后，不能马上当作普通内存使用。系统需要先让电源、复位和参考时钟满足要求，再由初始化软件或硬件流程配置Controller、PHY和DRAM内部模式寄存器，让两端对工作方式形成一致理解。

这些配置通常包括工作频率、突发长度、CAS latency、ODT、驱动强度、刷新策略、地址映射和rank/bank组织等。不同DDR、LPDDR或GDDR系统的细节不同，但核心问题相似：Controller、PHY和存储器必须知道彼此按照什么规则通信。

今天主要从复杂SoC和板级Bring-up角度理解DDR。不同DDR、LPDDR或GDDR系统的初始化、训练和校准流程并不完全相同；HBM在封装形态和通道组织上又有自己的特点，我们暂不展开讨论。具体实现要以芯片架构、PHY IP、DRAM规范和板级设计为准。

## 2.3 DDR训练，核心是找到可靠采样窗口

DDR初始化之后，很多系统还要做training或calibration。它要解决的不是“能不能发出信号”，而是接收端能不能在正确的时间窗口里稳定采到正确的数据。

DDR接口速率很高，数据、时钟和strobe之间的相位关系非常关键。读数据时，PHY要找到合适的采样点；写数据时，也要保证数据到达DRAM时落在可接受窗口内。常见训练内容会涉及读写leveling、DQS/DQ延迟调整、Vref校准和数据眼图窗口搜索。

如果训练没过，系统通常连最基本的大容量内存访问都站不住。如果训练勉强通过但margin很小，问题可能更难定位：低频能跑，高频不稳；室温能跑，高低温失败；小数据量测试通过，长时间压力测试出错。

DDR training通过，只能说明当前条件下找到了一组可用参数，不代表所有频率、电压、温度和负载组合下都有足够margin。

真正麻烦的不是DDR完全不能访问，而是它看起来能用，却在特定负载、温度、电压、地址模式或运行时间后才暴露错误。

## 2.4 为什么换板、换颗粒可能出问题

很多工程师在FPGA Prototype或板级Bring-up中会遇到这种情况：Controller RTL没变，初始化代码大体也没变，但换一块板、换一组DRAM颗粒或者换一个频率点，DDR就不稳定了。

原因在于DDR不是只由RTL决定。PCB走线长度、阻抗控制、拓扑结构、端接方式、电源完整性、参考时钟质量、封装寄生参数和DRAM颗粒特性，都会影响最终可用窗口。对高速内存来说，板级和物理条件不是外围细节，而是功能能否稳定成立的一部分。

这也解释了为什么DDR Bring-up通常需要结合示波器、PHY状态寄存器、训练日志、memory test和压力测试一起看。软件报一个内存错误，背后不一定是软件bug，也不一定是Controller功能错，可能是整个内存通道没有足够margin。

| 现象 | 可能原因 |
| --- | --- |
| Training失败 | PHY参数、时钟、复位、电源或板级信号问题 |
| 低频能跑，高频失败 | 时序margin不足 |
| 室温正常，高低温失败 | PVT条件下可用窗口变窄 |
| 小测试通过，压力测试失败 | 数据模式、地址模式或长时间稳定性问题 |

## 2.5 验证不能只看能不能读写

Pre-Silicon阶段，DDR Controller会用VIP、协议检查、随机激励和覆盖率验证命令顺序、刷新、仲裁、低功耗、错误处理和AXI等系统接口行为。PHY和真实电气特性相关的部分，则通常需要结合PHY IP模型、厂商验证方案和硅后测试一起考虑。

对复杂SoC来说，还要验证DDR如何进入真实启动链路。BootROM或Bootloader什么时候初始化DDR？训练失败后系统如何报告或回退？地址映射是否和软件、MMU、DMA、NPU和安全区域一致？多个master同时访问时，内存系统是否还能保持一致性和性能预期？

FPGA Prototype和Emulation可以提前跑通部分Boot Flow、固件、驱动、memory test和系统软件，帮助团队在Tapeout前发现很多集成问题。但它们不能等价替代真实硅片上的电源噪声、封装、PCB、PVT条件和DRAM颗粒差异。

DDR验证要确认的不是“某个地址能不能读回来”，而是芯片在真实启动、真实负载和真实系统约束下，能不能把外部内存变成稳定可用的系统资源。

DMXAI芯片验证DDR不是接好线就能直接使用的普通外设，而是Controller、PHY、DRAM、PCB、电源、时钟和软件初始化共同组成的高速内存子系统。真正让DDR稳定工作的，不只是读写命令，而是上电复位、模式配置、训练校准、信号质量和系统验证共同形成闭环。

我们关注芯片研发、SoC验证、FPGA原型验证和半导体人才等方向，分享技术内容与职位信息。欢迎关注我们。

---

# 3. LPDDR5/5X SDRAM 8.1核心解析：有效突发长度与命令时序约束（8.1-8.2）（Command Constraint and AC Timing）

> 来源：https://mp.weixin.qq.com/s/AN9QNbNHjk_D70YC4WZXww
> 作者：YouGetMore
> update 2026/10/25 12 : 48

JEDEC JESD209-5C 第8章定义了 LPDDR5 的命令约束和交流时序。本文聚焦有效突发长度（BL/n）的定义与各类命令时序约束，这些参数是控制器命令调度和时序设计的核心依据。

8.1 有效突发长度（BL/n）定义

表339定义了有效突发长度 BL/n 的概念。

表 339 — Effective Burst Length (BL/n) Definition

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WCK:CK Ratio | Bank ORG | Bank to Bank Constraints | WCK frequency | Burst Length (BL) | BL/n | BL/n\_min | BL/n\_max |
| 2:1 | 16B Mode | Any Bank to Bank | 1600 Mhz ≤ | BL16 | 4tCK (BL/4) | 4tCK (BL/4) | 4tCK (BL/4) |
| BL32 | 8tCK (BL/4) | 8tCK (BL/4) | 8tCK (BL/4) |
| 8B Mode | Any Bank to Bank | 1600 Mhz ≤ | BL32 | 8tCK (BL/4) | 8tCK (BL/4) | 8tCK (BL/4) |
| MRR, WFF, 8 RFF, RDC | 1600 Mhz ≤ | BL16 | 8tCK (BL/2) | 8tCK (BL/2) | 8tCK (BL/2) |
| 4:1 | 16B Mode | Any Bank to Bank | 1600 Mhz ≤ | BL16 | 2tCK (BL/8) | 2tCK (BL/8) | 2tCK (BL/8) |
| BL32 | 4tCK (BL/8) | 4tCK (BL/8) | 4tCK (BL/8) |
| BG Mode | Same BG | 1600 Mhz > | BL16 | 4tCK (2BL/8) | 2tCK (BL/8) | 4tCK (2BL/8) |
| Different BG | 2tCK (BL/8) |
| Same BG | BL32 | 8tCK (2BL/8) | 6tCK (1.5BL/8) | 8tCK (2BL/8) |
| Different BG | 2tCK (0.5BL/8) |
| 8B Mode | Any Bank to Bank | Any freq | BL32 | 4tCK (BL/8) | 4tCK (BL/8) | 4tCK (BL/8) |
| MRR, WFF, 8 RFF, RDC | Any freq | BL16 | 4tCK (BL/4) | 4tCK (BL/4) | 4tCK (BL/4) |

注 1：BL/n 为列到列最小周期时间 tCCD(min)。

注 2：BL/n\_min 为 DQ 总线上的最小突发数据传输时间。

注 3：BL/n\_max 为允许下一次列阵列周期所需的列阵列周期时间。

注 4：BL/n、BL/n\_min 与 BL/n\_max 是 CK 域中的参数。

注 5：在 8B 或 16B 模式下，BL/n、BL/n\_min 与 BL/n\_max 相同。

注 6：BG 模式下同一 BG 内时，BL/n = BL/n\_max > BL/n\_min。

注 7：BG 模式下不同 BG 之间时，BL16 满足 BL/n=BL/n\_min < BL/n\_max；BL32 满足 BL/n < BL/n\_min < BL/n\_max。

注 8：8B 模式下，对 MRR、WFF、RFF 与 RDC 命令，WCK2CK SYNC Off 及 ODT/Non-target ODT 采用常规写/读操作时序（BL32）。

 

LPDDR5 支持多种突发长度配置，BL/n 表示经过 Bank/Bank Group 地址映射后的有效突发长度。实际的物理突发长度取决于 MR 寄存器中的配置和 Bank 组织模式。

下图展示了 BG 模式、CKR=4:1、BL32 配置下的写时序示例，说明了 BL/n、BL/n\_min 和 BL/n\_max 的关系。

![](DDR_AI_assets/image-0022.png)

图 290 — Write Timing Diagram (BG Mode, CKR=4:1, BL32)

从图中可以看到，在 BG 模式下，BL/n\_max 为8个 CK 周期，BL/n\_min 为6个 CK 周期，而实际的 BL/n 为2个 CK 周期。这些参数定义了写操作中数据突发的有效时间窗口。

8.2 命令时序约束

命令时序约束根据 Bank 组织模式（BG、16B、8B）和 Bank 关系（同 Bank、同 BG 不同 Bank、不同 BG）分为多组参数表。

BG 模式

表340定义了同 BG 同 Bank 的命令时序约束。

表 340 — Command Timing Constraints for Same Banks in Same Bank Group

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Next CMD Current CMD | ACTIVE | READ | WRITE | MASK WRITE | PRECHARGE |
| ACTIVE | Illegal | RU(tRCD/tCK) | RU(tRCD/tCK) 2 tRTW | RU(tRCD/tCK) | RU(tRAS/tCK) |
| READ (BL16 or BL32) | Illegal | BL/n | 2 tRTW | BL/n\_min + 1 RU(tRBTP/tCK) |
| WRITE (BL16) | Illegal | WL + BL/n\_max + RU(tWTR\_L/tCK) | BL/n | 4BL/n\_max | WL + BL/n\_min + 1 + RU(tWR/tCK) |
| WRITE (BL32) | 2.5BL/n\_max |
| MASK WRITE (BL16) | Illegal | WL + BL/n\_max + RU(tWTR\_L/tCK) | BL/n | 4BL/n\_max | WL + BL/n\_min + 1 + RU(tWR/tCK) |
| PRECHARGE | RU(tRP/t CK) | Illegal | Illegal | Illegal | 2 |

注 1：参见 7.4.4。

注 2：读转写时序（tRTW）随以下配置而变化：增强型 NT-ODT 控制（MR0 OP[0]）、Bank/Bank Group 组织（MR3 OP[4:3]）、WCK 与 CK 频率比（MR18 OP[7]）、DQ 总线接收端片上终结（MR11 OP[2:0]）、非目标 DQ 总线接收端片上终结（MR41 OP[7:5]）、读 DQS（MR20 OP[1:0]）、写链路 ECC 控制（MR22 OP[5:4]）、WCK-RDQS\_t/Parity 训练（MR46 OP[2]），以及基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]）。参见 8.2.2 中的读转写时序（tRTW）表。

 

表341定义了同 BG 不同 Bank 的命令时序约束。

表 341 — Command Timing Constraints for Different Banks in Same Bank Group

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Next CMD Current | ACTIVE | READ | WRITE | MASK WRITE | PRECHARGE |
| ACTIVE | RU(tRRD/t CK) | 1 | 1 | 1 | 1 |
| READ (BL16 or BL32) | 1 | BL/n | 1 tRTW | 1 tRTW | 1 |
| WRITE (BL16) | 1 | WL + BL/n\_max + RU(tWTR\_L/tCK) | BL/n | BL/n\_max | 1 |
| WRITE (BL32) |
| MASK WRITE (BL16) | 1 | WL + BL/n\_max + RU(tWTR\_L/tCK) | BL/n | BL/n\_max | 1 |
| PRECHARGE | 1 | 1 | 1 | 1 | 2 |

NOTE 1 Read to Write Timing (tRTW) varies depending on an enhanced NT-ODT control (MR0 OP[0]), Bank/Bank Group Organization (MR3 OP[4:3]), WCK to CK frequency ratio (MR18: OP[7]), DQ Bus Receiver On-Die-Termination (MR11 OP[2:0]), Non-Target DQ Bus Receiver On-Die-Termination (MR41 OP[7:5]), Read DQS (MR20 OP[1:0]), Write link ECC Control (MR22 OP[5:4]), WCK-RDQS\_t/Parity Training (MR46 OP[2]), and Read/Write-based WCK-RDQS\_training mode (MR26 OP[7]). Refer to the Read to Write Timing (tRTW) tables in 8.2.2.

 

表342定义了不同 BG 的命令时序约束。

表 342 — Command Timing Constraints for Different Banks in Different Bank Gro

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Next CMD Current | ACTIVE | READ | WRITE | MASK WRITE | PRECHARGE |
| ACTIVE | RU(tRRD/t CK) | 1 | 1 | 1 | 1 |
| READ (BL16 or BL32) | 1 | BL/n | 1 tRTW | 1 tRTW | 1 |
| WRITE (BL16) | 1 | WL + BL/n\_min + RU(tWTR\_S/tCK) | BL/n | BL/n | 1 |
| WRITE (BL32) |
| MASK WRITE (BL16) | 1 | WL + BL/n\_min + RU(tWTR\_S/tCK) | BL/n | BL/n | 1 |
| PRECHARGE | 1 | 1 | 1 | 1 | 2 |

注 1：读转写时序（tRTW）随以下配置而变化：增强型 NT-ODT 控制（MR0 OP[0]）、Bank/Bank Group 组织（MR3 OP[4:3]）、WCK 与 CK 频率比（MR18 OP[7]）、DQ 总线接收端片上终结（MR11 OP[2:0]）、非目标 DQ 总线接收端片上终结（MR41 OP[7:5]）、读 DQS（MR20 OP[1:0]）、写链路 ECC 控制（MR22 OP[5:4]）、WCK-RDQS\_t/Parity 训练（MR46 OP[2]），以及基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]）。参见 8.2.2 中的读转写时序（tRTW）表。

 

8B 模式

表343定义了8B 模式下同 Bank 的命令时序约束。

表 343 — Command Timing Constraints for Same Banks in 8B Mode

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Next CMD Current | ACTIVE | READ | WRITE | MASK WRITE | PRECHARGE |
| ACTIVE | Illegal | RU(tRCD/tCK) | RU(tRCD/tCK) | RU(tRCD/tCK) | RU(tRAS/tCK) |
| READ (BL32) | Illegal | BL/n | 2 tRTW | 2 tRTW | BL/n + 1 RU(tRBTP/tCK) |
| WRITE (BL32) | Illegal | WL + BL/n + RU(tWTR/tCK) | BL/n | 4BL/n | WL + BL/n + 1 + RU(tWR/tCK) |
| MASK WRITE (BL32) | Illegal | WL + BL/n + RU(tWTR/tCK) | BL/n | 4BL/n (4:1) 2BL/n (2:1) | WL + BL/n + 1 + RU(tWR/tCK) |
| PRECHARGE | RU(tRP/tCK) | Illegal | Illegal | Illegal | 2 |

NOTE 1 Refer to 7.4.4.

NOTE 2 Read to Write Timing (tRTW) varies depending on an enhanced NT-ODT control (MR0 OP[0]), Bank/Bank Group Organization (MR3 OP[4:3]), WCK to CK frequency ratio (MR18: OP[7]), DQ Bus Receiver On-Die-Termination (MR11 OP[2:0]), Non-Target DQ Bus Receiver On-Die-Termination (MR41 OP[7:5]), Read DQS (MR20 OP[1:0]), Write link ECC Control (MR22 OP[5:4]), WCK-RDQS\_t/Parity Training (MR46 OP[2]), and Read/Write-based WCK-RDQS\_training mode (MR26 OP[7]). Refer to the Read to Write Timing (tRTW) tables in 8.2.2.

 

表344定义了8B 模式下不同 Bank 的命令时序约束。

表 344 — Command Timing Constraints for Different Banks in 8B Mode

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Next CMD Current | ACTIVE | READ | WRITE | MASK WRITE | PRECHARGE |
| ACTIVE | RU(tRRD/tCK) | 1 | 1 | 1 | 1 |
| READ (BL32) | 1 | BL/n | 1 tRTW | 1 tRTW | 1 |
| WRITE (BL32) | 1 | WL + BL/n + RU(tWTR/tCK) | BL/n | BL/n | 1 |
| MASK WRITE (BL32) | 1 | WL + BL/n + RU(tWTR/tCK) | BL/n | BL/n | 1 |
| PRECHARGE | 1 | 1 | 1 | 1 | 2 |

注 1：读转写时序（tRTW）随以下配置而变化：增强型 NT-ODT 控制（MR0 OP[0]）、Bank/Bank Group 组织（MR3 OP[4:3]）、WCK 与 CK 频率比（MR18 OP[7]）、DQ 总线接收端片上终结（MR11 OP[2:0]）、非目标 DQ 总线接收端片上终结（MR41 OP[7:5]）、读 DQS（MR20 OP[1:0]）、写链路 ECC 控制（MR22 OP[5:4]）、WCK-RDQS\_t/Parity 训练（MR46 OP[2]），以及基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]）。参见 8.2.2 中的读转写时序（tRTW）表。

 

16B 模式

表345定义了16B 模式下同 Bank 的命令时序约束。

表 345 — Command Timing Constraints for Same Banks in 16B Mode

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Next CMD Current CMD | ACTIVE | READ | WRITE | MASK WRITE | PRECHARGE |
| ACTIVE | Illegal | RU(tRCD/tCK) | RU(tRCD/tCK) | RU(tRCD/tCK) | RU(tRAS/tCK) |
| READ (BL16 or BL32) | Illegal | BL/n | 2 tRTW | 2 tRTW | BL/n + 1 RU(tRBTP/tCK) |
| WRITE (BL16) | Illegal | WL + BL/n + RU(tWTR/tCK) | BL/n | 4BL/n | WL + BL/n + 1 + RU(tWR/tCK) |
| WRITE (BL32) | 2.5BL/n |
| MASK WRITE (BL16) | Illegal | WL + BL/n + RU(tWTR/tCK) | BL/n | 4BL/n | WL + BL/n + 1 + RU(tWR/tCK) |
| PRECHARGE | RU(tRP/tCK) | Illegal | Illegal | Illegal | 2 |

NOTE 1 Refer to 7.4.4.

NOTE 2 Read to Write Timing (tRTW) varies depending on an enhanced NT-ODT control (MR0 OP[0]), Bank/Bank Group Organization (MR3 OP[4:3]), WCK to CK frequency ratio (MR18: OP[7]), DQ Bus Receiver On-Die-Termination (MR11 OP[2:0]), Non-Target DQ Bus Receiver On-Die-Termination (MR41 OP[7:5]), Read DQS (MR20 OP[1:0]), Write link ECC Control (MR22 OP[5:4]), WCK-RDQS\_t/Parity Training (MR46 OP[2]), and Read/Write-based WCK-RDQS\_training mode (MR26 OP[7]). Refer to the Read to Write Timing (tRTW) tables in 8.2.2.

 

表346定义了16B 模式下不同 Bank 的命令时序约束。

表 346 — Command Timing Constraints for Different Banks in 16B Mode

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Next CMD Current | ACTIVE | READ | WRITE | MASK WRITE | PRECHARGE |
| ACTIVE | RU(tRRD/tCK) | 1 | 1 | 1 | 1 |
| READ (BL16 or BL32) | 1 | BL/n | 1 tRTW | 1 tRTW | 1 |
| WRITE (BL16) | 1 | WL + BL/n + RU(tWTR/tCK) | BL/n | BL/n | 1 |
| WRITE (BL32) |
| MASK WRITE (BL16) | 1 | WL + BL/n + RU(tWTR/tCK) | BL/n | BL/n | 1 |
| PRECHARGE | 1 | 1 | 1 | 1 | 2 |

注 1：读转写时序（tRTW）随以下配置而变化：增强型 NT-ODT 控制（MR0 OP[0]）、Bank/Bank Group 组织（MR3 OP[4:3]）、WCK 与 CK 频率比（MR18 OP[7]）、DQ 总线接收端片上终结（MR11 OP[2:0]）、非目标 DQ 总线接收端片上终结（MR41 OP[7:5]）、读 DQS（MR20 OP[1:0]）、写链路 ECC 控制（MR22 OP[5:4]）、WCK-RDQS\_t/Parity 训练（MR46 OP[2]），以及基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]）。参见 8.2.2 中的读转写时序（tRTW）表。

 

读到写时序（tRTW）

读到写时序 tRTW 是控制器命令调度中最复杂的时序约束之一。它取决于增强 NT-ODT（Non-Target ODT）控制能力和多个 MR 寄存器设置。

增强 NT-ODT 控制通过 MR0 OP[0] 选择：

- MR0 OP[0]=0B：SDRAM 支持 DQ 和 RDQS 使用相同的 NT-ODT 开关延迟

- MR0 OP[0]=1B：SDRAM 支持 DQ 和 RDQS 使用独立的 NT-ODT 开关延迟

影响 tRTW 的 MR 设置包括：

- MR3 OP[4:3]：Bank/Bank Group 组织

- MR18 OP[7]：WCK 到 CK 频率比

- MR11 OP[2:0]：DQ 总线接收器片上端接

- MR41 OP[7:5]：非目标 DQ 总线接收器片上端接

- MR20 OP[1:0]：读 DQS 配置

- MR22 OP[5:4]：写链路 ECC 控制

- MR46 OP[2]：WCK-RDQS\_t/Parity 训练

- MR26 OP[7]：读/写基 WCK-RDQS 训练模式

不支持增强 NT-ODT 控制时的时序

表347至表349定义了不支持增强 NT-ODT 控制时（MR0 OP[0]=0B）的读到写时序约束。

表 347 — Same/Different Banks in Same Bank Group (BG Mode)

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Use RDQS\_t as Input | RDQS MR20 OP[1:0] | NT-ODT MR41 OP[7:5]: | ODT MR11 OP[2:0]: | CKR MR18: OP[7]: | tRTW | Unit | Note |
| Disable | Enable | Disable | Disable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Enable | Disable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Disable | Enable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Enable | Enable | Enable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1 |
| Enable | Enable | Disable | Disable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,4,5 |
| Enable | Enable | Enable | Disable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,4,5 |
| Enable | Enable | Disable | Enable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2 |
| Enable | Enable | Enable | Enable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2 |

注 1：tWCK2DQO(max) 依据 MR18 OP[3]（WCK 频率模式设置）取 tWCK2DQO\_LF(max) 或 tWCK2DQO\_HF(max)：MR18 OP[3]=0B 取 tWCK2DQO\_LF(max)，MR18 OP[3]=1B 取 tWCK2DQO\_HF(max)。

注 2：使用 RDQS\_t 作为输入 Enable 的条件：写链路 ECC（MR22 OP[5:4]=01B）、或 FIFO RDQS 训练（MR46 OP[2]=1B）、或基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]=1B）。

注 3：BG 模式不支持禁用 RDQS。

注 4：若并非“MR24 OP[2:0]=000B 且 MR24 OP[6:4]=000B”（即 DFEQL 和/或 DFEQU 使能）时，tRTW 需额外增加 1nCK。

注 5：当逐引脚 DFE 控制（MR41 OP[0]=1B，即逐引脚 DFE 使能）时，tRTW 需额外增加 1nCK。

 

表 348 — Different Banks in Different Bank Group (BG Mode)

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Use RDQS\_t as Input | RDQS MR20 OP[1:0] | NT-ODT MR41 OP[7:5]: | ODT MR11 OP[2:0]: | CKR MR18: OP[7]: | tRTW | Unit | Note |
| Disable | Enable | Disable | Disable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Enable | Disable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Disable | Enable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Enable | Enable | Enable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1 |
| Enable | Enable | Disable | Disable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,4,5 |
| Enable | Enable | Enable | Disable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,4,5 |
| Enable | Enable | Disable | Enable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2 |
| Enable | Enable | Enable | Enable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2 |

注 1：tWCK2DQO(max) 依据 MR18 OP[3]（WCK 频率模式设置）取 tWCK2DQO\_LF(max) 或 tWCK2DQO\_HF(max)：MR18 OP[3]=0B 取 tWCK2DQO\_LF(max)，MR18 OP[3]=1B 取 tWCK2DQO\_HF(max)。

注 2：使用 RDQS\_t 作为输入 Enable 的条件：写链路 ECC（MR22 OP[5:4]=01B）、或 FIFO RDQS 训练（MR46 OP[2]=1B）、或基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]=1B）。

注 3：BG 模式不支持禁用 RDQS。

注 4：若并非“MR24 OP[2:0]=000B 且 MR24 OP[6:4]=000B”（即 DFEQL 和/或 DFEQU 使能）时，tRTW 需额外增加 1nCK。

注 5：当逐引脚 DFE 控制（MR41 OP[0]=1B，即逐引脚 DFE 使能）时，tRTW 需额外增加 1nCK。

 

表 349 — Same/Different Banks in 16B/8B Mode

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Use RDQS\_t as Input | RDQS MR20 OP[1:0] | NT-ODT MR41 OP[7:5]: | ODT MR11 OP[2:0]: | CKR MR18: OP[7]: | tRTW | Unit | Note |
| Disable | Disable | Disable | Disable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Disable | Disable | Disable | 4:1 |
| Disable | Disable | Enable | Disable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Disable | Enable | Disable | 4:1 |
| Disable | Disable | Disable | Enable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Disable | Disable | Enable | 4:1 |
| Disable | Disable | Enable | Enable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Disable | Enable | Enable | 4:1 |
| Disable | Enable | Disable | Disable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Disable | Disable | 4:1 |
| Disable | Enable | Enable | Disable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Enable | Disable | 4:1 |
| Disable | Enable | Disable | Enable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Enable | Disable | Enable | 4:1 |
| Disable | Enable | Enable | Enable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+2 | nCK | 1 |
| Disable | Enable | Enable | Enable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1 |
| Enable | Enable | Disable | Disable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,3,4,5 |
| Enable | Enable | Enable | Disable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,3,4,5 |
| Enable | Enable | Disable | Enable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2,3 |
| Enable | Enable | Enable | Enable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2,3 |

注 1：tWCK2DQO(max) 依据 MR18 OP[3]（WCK 频率模式设置）取 tWCK2DQO\_LF(max) 或 tWCK2DQO\_HF(max)：MR18 OP[3]=0B 取 tWCK2DQO\_LF(max)，MR18 OP[3]=1B 取 tWCK2DQO\_HF(max)。

注 2：使用 RDQS\_t 作为输入 Enable 的条件：写链路 ECC（MR22 OP[5:4]=01B）、或 FIFO RDQS 训练（MR46 OP[2]=1B）、或基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]=1B）。

注 3：使用 RDQS\_t 作为输入 Enable 仅支持 CKR=4:1。

注 4：若并非“MR24 OP[2:0]=000B 且 MR24 OP[6:4]=000B”（即 DFEQL 和/或 DFEQU 使能）时，tRTW 需额外增加 1nCK。

注 5：当逐引脚 DFE 控制（MR41 OP[0]=1B，即逐引脚 DFE 使能）时，tRTW 需额外增加 1nCK。

 

支持增强 NT-ODT 控制时的时序

表350至表352定义了支持增强 NT-ODT 控制时（MR0 OP[0]=1B）的读到写时序约束。

表 350 — Same/Different Banks in Same Bank Group (BG Mode)

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Use RDQS\_t as Input | RDQS MR20 OP[1:0] | NT-ODT MR41 OP[7:5]: | ODT MR11 OP[2:0]: | CKR MR18: OP[7]: | tRTW | Unit | Note |
| Disable | Enable | Disable | Disable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Enable | Disable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Disable | Enable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Enable | Enable | Enable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Enable | Enable | Disable | Disable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,4,5 |
| Enable | Enable | Enable | Disable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,4,5 |
| Enable | Enable | Disable | Enable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2 |
| Enable | Enable | Enable | Enable | 4:1 | RL+BL/n\_max+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2 |

注 1：tWCK2DQO(max) 依据 MR18 OP[3]（WCK 频率模式设置）取 tWCK2DQO\_LF(max) 或 tWCK2DQO\_HF(max)：MR18 OP[3]=0B 取 tWCK2DQO\_LF(max)，MR18 OP[3]=1B 取 tWCK2DQO\_HF(max)。

注 2：使用 RDQS\_t 作为输入 Enable 的条件：写链路 ECC（MR22 OP[5:4]=01B）、或 FIFO RDQS 训练（MR46 OP[2]=1B）、或基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]=1B）。

注 3：BG 模式不支持禁用 RDQS。

注 4：若并非“MR24 OP[2:0]=000B 且 MR24 OP[6:4]=000B”（即 DFEQL 和/或 DFEQU 使能）时，tRTW 需额外增加 1nCK。

注 5：当逐引脚 DFE 控制（MR41 OP[0]=1B，即逐引脚 DFE 使能）时，tRTW 需额外增加 1nCK。

 

表 351 — Different Banks in Different Bank Group (BG Mode)

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Use RDQS\_t as Input | RDQS MR20 OP[1:0] | NT-ODT MR41 OP[7:5]: | ODT MR11 OP[2:0]: | CKR MR18: OP[7]: | tRTW | Unit | Note |
| Disable | Enable | Disable | Disable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Enable | Disable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Disable | Enable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Enable | Enable | Enable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Enable | Enable | Disable | Disable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,4,5 |
| Enable | Enable | Enable | Disable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,4,5 |
| Enable | Enable | Disable | Enable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2 |
| Enable | Enable | Enable | Enable | 4:1 | RL+BL/n\_min+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2 |

注 1：tWCK2DQO(max) 依据 MR18 OP[3]（WCK 频率模式设置）取 tWCK2DQO\_LF(max) 或 tWCK2DQO\_HF(max)：MR18 OP[3]=0B 取 tWCK2DQO\_LF(max)，MR18 OP[3]=1B 取 tWCK2DQO\_HF(max)。

注 2：使用 RDQS\_t 作为输入 Enable 的条件：写链路 ECC（MR22 OP[5:4]=01B）、或 FIFO RDQS 训练（MR46 OP[2]=1B）、或基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]=1B）。

注 3：BG 模式不支持禁用 RDQS。

注 4：若并非“MR24 OP[2:0]=000B 且 MR24 OP[6:4]=000B”（即 DFEQL 和/或 DFEQU 使能）时，tRTW 需额外增加 1nCK。

注 5：当逐引脚 DFE 控制（MR41 OP[0]=1B，即逐引脚 DFE 使能）时，tRTW 需额外增加 1nCK。

 

表 352 — Same/Different Banks in 16B/8B Mode

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Use RDQS\_t as Input | RDQS MR20 OP[1:0] | NT-ODT MR41 OP[7:5]: | ODT MR11 OP[2:0]: | CKR MR18: OP[7]: | tRTW | Unit | Note |
| Disable | Disable | Disable | Disable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Disable | Disable | Disable | 4:1 |
| Disable | Disable | Enable | Disable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Disable | Enable | Disable | 4:1 |
| Disable | Disable | Disable | Enable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Disable | Disable | Enable | 4:1 |
| Disable | Disable | Enable | Enable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Disable | Enable | Enable | 4:1 |
| Disable | Enable | Disable | Disable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Disable | Disable | 4:1 |
| Disable | Enable | Enable | Disable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL | nCK | 1,4,5 |
| Disable | Enable | Enable | Disable | 4:1 |
| Disable | Enable | Disable | Enable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Enable | Disable | Enable | 4:1 |
| Disable | Enable | Enable | Enable | 2:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1 | nCK | 1 |
| Disable | Enable | Enable | Enable | 4:1 |
| Enable | Enable | Disable | Disable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,3,4,5 |
| Enable | Enable | Enable | Disable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)-WL+1 | nCK | 1,2,3,4,5 |
| Enable | Enable | Disable | Enable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2,3 |
| Enable | Enable | Enable | Enable | 4:1 | RL+BL/n+RU(tWCK2DQO(max)/tCK)+RD(tRPST/tCK)-ODTLon- RD(tODTon(min)/tCK)+1+1 | nCK | 1,2,3 |

注 1：tWCK2DQO(max) 依据 MR18 OP[3]（WCK 频率模式设置）取 tWCK2DQO\_LF(max) 或 tWCK2DQO\_HF(max)：MR18 OP[3]=0B 取 tWCK2DQO\_LF(max)，MR18 OP[3]=1B 取 tWCK2DQO\_HF(max)。

注 2：使用 RDQS\_t 作为输入 Enable 的条件：写链路 ECC（MR22 OP[5:4]=01B）、或 FIFO RDQS 训练（MR46 OP[2]=1B）、或基于读/写的 WCK-RDQS 训练模式（MR26 OP[7]=1B）。

注 3：使用 RDQS\_t 作为输入 Enable 仅支持 CKR=4:1。

注 4：若并非“MR24 OP[2:0]=000B 且 MR24 OP[6:4]=000B”（即 DFEQL 和/或 DFEQU 使能）时，tRTW 需额外增加 1nCK。

注 5：当逐引脚 DFE 控制（MR41 OP[0]=1B，即逐引脚 DFE 使能）时，tRTW 需额外增加 1nCK。

 

增强 NT-ODT 控制为控制器提供了更灵活的时序调度能力，允许在读写切换时优化 ODT 切换时序，从而缩短 tRTW 延迟，提高总线利用率。

---

# 4. 【读手册】由浅入深，理解DDR Prefetch

> 来源：https://mp.weixin.qq.com/s/QbrxYsPqWXzy7P6MoMosOA
> 作者：闷仙
> update 2026/12/26 10 : 44

> 博主最近在学习 DDR 相关的知识，后续会更新一些学习总结到这个 DDR 这个合集，欢迎大家阅读，另外，PCIe 的内容肯定会持续更新的，总之，点点关注就对啦😊~

下图是某一款 DDR4 的手册上的 Function Block Diagram，那么，这里面的 131072 x 128 x 64 是什么意思呢？

![center](DDR_AI_assets/image-0023.gif)

“这不是 Memory Cell 的数量么？”

这确实是 Memory Cell 的数量，但是，为什么是 131072 x 128 x 64，不是 131072 x 1024 x 8，不是别的其他形式呢？

我们一步一步分析一下。

## 4.1 Memory Cell 组织形式

## 4.2 Bank Size

![center](DDR_AI_assets/image-0024.png)这个颗粒的总容量是 2 Gig x 8，其中 x 8 表示位宽是 8 (可以想象成出水口的宽度)，即一次传输可以获得 8 bit，2Gig 表示要读或者写完全部 memory 需要 2Gig 次传输，因此，这个颗粒总的大小就是 16 Gig 个比特（不是字节）。

这 16 Gig bit 分成了 4 个 Bank group，每个 Bank group 又包括 4 个 Bank （这些概念大家如果不熟没关系，后面博主会写文章介绍的，这里我们只需要关注容量大小即可）。

那么，很明显，每个 Bank 的 size 是

我们上面看到的 131072 x 1024 x 8，就是一个 Bank 的 memory array 的 size：

## 4.3 Row, Column and Width

注意到，这个 DDR4 颗粒的 Row（行）数是

Column(列)数是

![center](DDR_AI_assets/image-0025.png)

而位宽我们前面说过了，是 8bit：

![center](DDR_AI_assets/image-0026.png)

这个组织形式是三维的，类似于：

![center](DDR_AI_assets/image-0027.png)按照这个组织形式，DDR 的容量，或者说是 Memory Cell 的数量应该是：

那为什么手册里的形式是

呢？

这就是因为Prefetch的存在。

## 4.4 什么是 Prefetch？

在 DDR 内部，操作都是基于单沿的，只有在上升沿才会触发操作；而外部的 I/O 模块是双沿操作，上升沿和下降沿都可以传输数据，因此，即使内部和外部的频率一致（DDR 时代），DDR 内部也需要 prefetch 的操作，一次要获取到两次传输所需要的数据，所以 DDR 的 prefetch 是 2n。

到了 DDR2，外部 I/O 的频率翻倍，但是内部频率没有变，因此 prefetch 除了要填补单沿对双沿的劣势之外，还需要弥补频率差所造成数据空洞，所以 DDR2 的 prefetch 是 4n。

到了 DDR3，就需要 8n 的 prefetch。

而 DDR4 沿用了 DDR3 的 8n prefetch，但是引入了 bank group （后面的文章会讲）的概念来弥补数据空洞。

有同学可能有疑问，那为什么不能同步提高 DDR 内部的工作频率呢？这个主要是因为 DDR 内部的操作受限于电容、运放等元器件的特性，很难工作在很高的频率上，就算 clock 频率拉上去了，由于这些元器件响应没有那么快，造成很多时钟周期在空转（干等），反而会增加功耗。

## 4.5 Prefetch 的实现

Prefetch 是通过增加内部 Memory Array 的位宽，而减少 column 的数量来实现的。

以本文提到的 DDR4 颗粒为例，外部 I/O 的位宽是 8，那么内部 Memory Array 的位宽就变成 8x8=64, 这样一次就能去到 64 bit，而 column 的数量由原来的 1024 变成 1024 / 8 = 128.

这也就是

变成的原因。

表现在组织形式上，如下：

![center](DDR_AI_assets/image-0028.png)

问题又来了，内部的 column 变成了 128，只需要 7bit 的地址就够了，但是列地址是 10bit 呀，怎么办？

很简单，我们只需要把列地址中的低 3 位抽出来，用高 7 位作为内部的列寻址即可，而低 3 位连接到 I/O 模块，用来决定读取或者存入具体哪一个 bit，比如说，读取列地址 0-7 的时候，其实读取的是内部同一个 64 bit，只是在往外输出数据的时候，再决定具体输出这 64 bit 中的哪 8bit。

![center](DDR_AI_assets/image-0029.png)

**OK，这就是这篇文章的主要内容，喜欢的请点赞关注😊，其实博主的其他文章写的也挺用心的，方便的时候也可以看一下~**

> 往期主要内容：
>
> [由浅入深，理解DDR Write Leveling](https://mp.weixin.qq.com/s?__biz=Mzg4Mzg3NTMxMA==&mid=2247483892&idx=1&sn=f5b24b3f87123667b9ef6d4cbff5f6a9&scene=21#wechat_redirect)
>
> [由浅入深，理解DDR ZQ Calibration](https://mp.weixin.qq.com/s?__biz=Mzg4Mzg3NTMxMA==&mid=2247483950&idx=1&sn=e5aa17c6733fa838e834f2e17fc48f95&scene=21#wechat_redirect)
>
> [深入理解 PCIe Polarity Inversion (极性反转)](https://mp.weixin.qq.com/s?__biz=Mzg4Mzg3NTMxMA==&mid=2247483871&idx=1&sn=a11c5a58a9e740144d0243af07568ba2&scene=21#wechat_redirect)
>
> [（尽量）形象生动地讲解PCIe Flow Control（有福利）](https://mp.weixin.qq.com/s?__biz=Mzg4Mzg3NTMxMA==&mid=2247483833&idx=1&sn=71c8c2abad830c8efbb8ecca0c12f46e&scene=21#wechat_redirect)
>
> [PCIe流控系列：认识Credit的载具（InitFC和UpdateFC）](https://mp.weixin.qq.com/s?__biz=Mzg4Mzg3NTMxMA==&mid=2247483845&idx=1&sn=9d3094e452e55cc230eb5b60dd6f5318&scene=21#wechat_redirect)
>
> [【干货】 PCIe Hot Reset流程及自动触发脚本分享](https://mp.weixin.qq.com/s?__biz=Mzg4Mzg3NTMxMA==&mid=2247483800&idx=1&sn=0129ee10340a8afc0a4ecb1801e6af11&scene=21#wechat_redirect)
>
> [【干货】再聊PCIe Reset，以及脚本分享](https://mp.weixin.qq.com/s?__biz=Mzg4Mzg3NTMxMA==&mid=2247483817&idx=1&sn=b1105ec89a7ce172e68caeb710aeaeb5&scene=21#wechat_redirect)
