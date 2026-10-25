<!-- toc-start -->

# 目录

[1. 一颗高性能推理 AI SoC 是怎么设计的？从 NPU、存储到互联](#1-一颗高性能推理-ai-soc-是怎么设计的从-npu存储到互联)  
　　[1.1 NPU 之外，还有一整颗 SoC](#11-npu-之外还有一整颗-soc)  
　　[1.2 TOPS 只是 Compute Ceiling](#12-tops-只是-compute-ceiling)  
　　[1.3 数据放在哪里，决定了 Memory Hierarchy](#13-数据放在哪里决定了-memory-hierarchy)  
　　[1.4 LPDDR：容量和带宽是两个问题](#14-lpddr容量和带宽是两个问题)  
　　[1.5 NoC：有带宽，还要送得到](#15-noc有带宽还要送得到)  
　　[1.6 PCIe、Camera 和 Storage 是另一层数据流](#16-pciecamera-和-storage-是另一层数据流)  
　　[1.7 什么时候需要 C2C / D2D](#17-什么时候需要-c2c-d2d)  
　　[1.8 从 Workload 反推 SoC](#18-从-workload-反推-soc)  
　　[1.9 References](#19-references)  
　　　　[1.9.1 引用链接](#191-引用链接)  

<!-- toc-end -->

---

# 1. 一颗高性能推理 AI SoC 是怎么设计的？从 NPU、存储到互联

> 来源：https://mp.weixin.qq.com/s/QUMNyXXrGxIAJHfcnop3Sg
> 作者：烓围玮未
> update 2026/10/25 12 : 51


现在做一颗端侧 AI 芯片，NPU 往往是最容易被拿出来比较的指标。

100 TOPS、500 TOPS，甚至更高。

但真正开始做 SoC 架构以后，NPU 算力确定下来，问题其实才刚开始。

这些计算单元每个周期需要的数据从哪里来？Weight、Activation 和中间结果放在哪里？片上 SRAM 应该做多大？LPDDR 的容量和带宽够不够？多个 NPU、CPU、ISP、Codec 同时访问 Memory 时，NoC 能不能把数据送过去？摄像头、PCIe、NVMe、Ethernet 进来的流量，又会不会和 AI 计算抢资源？

机器人、智能汽车、工业视觉、边缘计算盒这类高性能端侧系统，和云端训练 GPU 面对的约束并不一样。

它们通常有明确的功耗和散热边界，要接真实 Sensor，要跑 CPU 软件，还可能同时承担 ISP、Codec、Storage、Network 等任务。很多产品甚至要求在几十瓦以内持续运行，而不是只追求一个短时间的峰值 Benchmark。

在这类芯片里，NPU 很重要，但它只是整个系统中的一个计算引擎。最后能跑出多少有效性能，要看计算、存储、数据搬运和 I/O 能不能一起工作。

端侧还多了一层约束：很多产品追求的不是实验室条件下的最高吞吐，而是在固定功耗、温度和实时性要求下持续运行。对汽车和机器人来说，稳定的 Latency、可预测的数据路径和系统余量，往往和 Peak Performance 同样重要。

![Figure 1](MISC_AI_assets/image-0001.png "Figure 1")

## 1.1 NPU 之外，还有一整颗 SoC

一颗典型的端侧 AI SoC，除了 NPU，通常还会有 CPU、DMA/Data Mover、NoC、Memory Controller，以及根据应用集成 ISP、Video Codec、PCIe、Ethernet、Storage 和各种 Sensor Interface。

以汽车和机器人为例，数据路径可能是：

```
Camera / Sensor
      ↓
ISP / Pre-processing
      ↓
Memory
      ↓
NPU
      ↓
CPU / Planning / Post-processing
```

与此同时，Video Codec 可能在读写同一片 Memory，CPU 在跑 Linux 或 RTOS，PCIe/NVMe 在搬模型和数据，网络接口还在收发其他业务流量。

所以端侧 AI SoC 和一块单纯的 AI Accelerator 有一个很明显的区别：它面对的是一整套真实系统 workload。

而这些 workload 往往还是同时发生的。Camera 不能因为 NPU 正在跑大模型就停下来；实时控制任务不能因为 DDR 正忙就无限等待；Codec 和 Display 也可能有稳定的吞吐要求。SoC 架构设计因此不仅要关心“峰值能跑多快”，还要关心这些模块一起工作时，系统还能不能稳定达到目标性能。

公开的端侧产品已经很能说明这个问题。

Qualcomm Snapdragon Ride Elite 是比较典型的异构 SoC：Oryon CPU、Adreno GPU、Hexagon NPU 和 Safety Island 放在同一平台里，分别承担不同类型的计算任务。[1]

NVIDIA DRIVE AGX Thor 走的是另一种路线，单颗 SoC 同时集成 Blackwell-class GPU/AI Compute、Arm CPU、PVA、ISP、Video Encode/Decode 和 64 GB LPDDR5X，Memory Bandwidth 最高 273 GB/s。[2]

Ambarella CV3-AD 又是另一类端侧架构：NVP 负责神经网络计算，GVP 承担传统视觉和 Radar Processing，并面向多传感器感知、融合和规划。[3]

这些产品的计算单元名字不同，但共同点很明确：端侧 AI SoC 面对的从来不是一条孤立的 NPU 数据流。

真正开始做架构时，第一步不应该是：

```
我有一个 500 TOPS NPU，
再给它配多少 DDR？
```

而应该先问：

```
目标 workload 到底是什么？
它需要多少计算？
每秒产生多少数据？
哪些数据能够复用？
哪些模块会同时访问 Memory？
```

后面的 NPU、SRAM、DDR 和 NoC，都是从这些问题继续往下推出来的。

## 1.2 TOPS 只是 Compute Ceiling

假设两颗芯片分别有 100 TOPS 和 500 TOPS。

如果只看 Peak Compute，后者当然高很多。但实际推理性能并不会因为 TOPS 增加 5 倍，就自动增加 5 倍。

原因很简单：计算单元必须有数据才能工作。

如果一个算子需要不断从外部 Memory 取数据，NPU 很快就可能等在 Memory 上；如果数据复用率很高，大量 Weight 和 Activation 可以留在片上，那么同样的外部带宽又可以支撑更多计算。

经典 Roofline Model 用 Operational Intensity 描述每搬一个 Byte 数据能够完成多少计算，并把可达到的性能写成 Compute Ceiling 与 Memory Bandwidth Ceiling 的共同约束。[4]

对 AI SoC 来说，可以把这个关系简单理解成：

```
                Peak NPU Compute
                       ──────────  Compute Ceiling
                      /
                     /
                    /  Memory-limited
                   /
          Data Reuse / Operational Intensity
```

![Figure 2](MISC_AI_assets/image-0002.png "Figure 2")

所以看到一个 NPU 的 TOPS，还不能直接推出它需要多少 GB/s 的 DDR 带宽。

同样是 100 TOPS：

- 一个 workload 如果数据复用充分，大量访问发生在片上 SRAM；
- 另一个 workload 如果工作集很大、复用率又低，就可能产生更多外存流量。

两颗芯片的 Peak TOPS 一样，实际需要的 Memory System 完全可以不同。

反过来也一样：两颗芯片的 Memory Bandwidth 接近，如果 NPU 的数据流组织、片上复用能力和算子利用率不同，最终有效性能也可能差很多。

所以真正做性能预算时，我更愿意把 TOPS 看成“这颗芯片最多能算到哪里”，然后再逐层检查：

```
Compute 能不能被利用？
数据能不能留在片上？
外存能不能及时补充？
NoC 能不能把数据送到？
```

任何一层不成立，后面的 Peak TOPS 都只是没有兑现的上限。

做 SoC 架构时，我一般会把这类问题拆成“计算预算”和“数据预算”两张表。前者告诉你理论上要多少 MAC/TOPS，后者告诉你这些计算每秒需要搬多少 Byte、其中多少能留在片上、多少最后会打到外部 Memory。两张表对不上，后面堆再多 NPU 单元也很难补回来。

Google 第一代 TPU 虽然是数据中心推理 ASIC，但它作为一个经典架构例子很有说明力：92 TOPS 的 8-bit Matrix Unit 配有 28 MiB 软件管理的片上 Memory。Google 在论文里分析过，如果给同一个 TPU 换成更高带宽的 GDDR5，Achieved TOPS 可以明显提升。[5]

MAC 没变，Peak TOPS 也没变，变的是数据供给能力。

所以 NPU 的 TOPS 更适合看成一条 Compute Ceiling，而不是已经兑现的系统性能。

## 1.3 数据放在哪里，决定了 Memory Hierarchy

如果 NPU 每做一次计算，都重新从 LPDDR 读取 Weight 和 Activation，这颗芯片很快就会遇到带宽和功耗问题。

高性能推理架构通常都会建立多级 Memory Hierarchy：

```
NPU Compute Array
       ↕
Register / Local Buffer
       ↕
Local SRAM / Shared SRAM / Cache
       ↕
NoC
       ↕
LPDDR / DDR
```

越靠近 Compute，容量通常越小，但访问延迟和能耗也越低。

片上 SRAM/Cache 的价值，不只是“比 DDR 快”。更重要的是让有复用价值的数据尽量留在计算附近。

从端侧功耗来看，这一点甚至比单纯降低 Latency 更重要。数据每往更远的层级移动一次，就要经过更长的数据通路、更大的存储阵列和更多互联节点。大量 AI 计算本身可能很规则，真正消耗系统资源的反而是 Weight、Activation 和 Intermediate Tensor 在不同层级之间来回移动。

所以很多 NPU 微架构会花很大力气做 Tiling、Double Buffer、Prefetch 或显式 Dataflow。它们看起来是 NPU 内部优化，背后的目标却非常统一：

> 尽可能让一次从外存搬进来的数据，在片上多用几次。

比如一块 Weight 从 LPDDR 搬进片上以后，如果能够被多个 Compute Tile 重复使用很多次，那么每一次片上复用都相当于少做一次外存访问。

Eyeriss 这类经典 AI Accelerator 研究很早就把 Data Movement 当成核心问题，通过 Local Storage、Shared SRAM 和支持数据复用的片上互联去减少 DRAM Access。[6]

但这里很容易走到另一个极端：

> 既然 SRAM 能减少 DDR Traffic，那是不是 SRAM 越大越好？

当然不是。

更大的 SRAM 会占用更多 Die Area，也会带来更多 Bank、Crossbar/NoC、时钟和功耗设计问题。如果它是显式 Scratchpad，还会把更多数据管理责任交给 Compiler/Runtime。

所以实际架构里会看到很多不同选择：

```
方案 A
NPU
 ↕
Large Explicit SRAM / Scratchpad
 ↕
LPDDR

方案 B
NPU
 ↕
Local Buffer + Cache
 ↕
Shared Fabric
 ↕
LPDDR

方案 C
Multiple NPU Tiles
 ↕
Distributed Local SRAM
 ↕
Shared NoC
 ↕
LPDDR
```

![Figure 3](MISC_AI_assets/image-0003.png "Figure 3")

这里没有一个脱离 workload 的标准答案，而且现实产品往往也不是三选一。一个 SoC 可能同时存在 Local Buffer、共享 SRAM 和 Cache，只是不同层级由硬件、Compiler 或 Runtime 管理的程度不同。

如果 workload 规则、编译期可预测，而且软件栈可以承担明确的数据调度，较大的 Scratchpad 往往能给出更确定的带宽和时序行为；如果模型和算子组合更多、动态性更强，Cache-oriented 的层级可能更容易保持通用性。

还有一种常见思路是把 SRAM 分散到多个 NPU Tile 周围。这样 Local Bandwidth 很高，但数据如何在 Tile 之间共享、是否需要 Multicast、全局 Buffer 放多大，又会变成 NoC 问题。

所以 SRAM 容量从来不是一个孤立参数。它一变，DDR Traffic、NoC Traffic、Compiler Mapping、Die Area 往往都会跟着变。

卷积、Transformer、BEV、VLM，不同算子的 Weight/Activation Reuse 都不一样；实时视觉和端侧 LLM 对 Memory Capacity、Latency 和 Bandwidth 的要求也不同。

架构设计真正关心的是：

> 哪些数据值得留在片上，以及留多久。

## 1.4 LPDDR：容量和带宽是两个问题

到了外部 Memory，又要先拆开两个经常被放在一起讨论的指标：

```
Memory Capacity  → 能不能放得下？
Memory Bandwidth → 能不能供得上？
```

![Figure 4](MISC_AI_assets/image-0004.png "Figure 4")

容量主要回答：

- Model Weight 能不能常驻；
- KV Cache 需要多少空间；
- Activation / Intermediate Buffer 有多大；
- 是否同时运行多个模型和其他业务。

带宽回答的是另一件事：

- 单位时间有多少 Weight/Activation 需要从外部 Memory 读取；
- 多个 NPU/ISP/CPU 是否同时访问；
- 片上复用以后，还有多少 Traffic 真正落到 LPDDR。

所以“一个 100 TOPS NPU 需要多少 GB/s”这个问题，本身缺少条件。

更合理的思路是先做一张 Data Movement Budget：

```
Workload 产生多少数据访问需求
        ↓
其中多少访问可以在片上复用 / 命中
        ↓
剩下多少真正形成 Off-chip Traffic
```

这不是一个可以直接相减得到答案的公式。实际流量还会受 Data Type、Batch、Context Length、模型结构、Tiling 和调度方式等影响。

举一个很简单的设计思路。假设某段 workload 每秒需要完成固定的运算量，如果每 1 Byte 外存数据平均只能支撑很少的运算，那么它自然更容易被 Memory Bandwidth 限制；如果经过 Tiling 和片上复用以后，同一个 Byte 可以支撑更多 MAC，那么相同 LPDDR 带宽就能支撑更高的 NPU 利用率。

这也是后面真正计算“100 TOPS 到底需要多少 DDR 带宽”时必须先知道的量：不是 TOPS 本身，而是 workload 在这套 Memory Hierarchy 下形成的有效 Data Reuse。

很多高性能端侧平台采用 LPDDR，也和这个场景有关。

端侧产品通常同时看五件事：

```
Capacity
Bandwidth
Power
Package / PCB
Cost
```

例如一个视觉推理 SoC 可能对带宽很敏感，但模型和工作集并没有大到必须使用极端 Memory Capacity；一个端侧 LLM/VLM 产品则可能首先被模型 Weight 和 KV Cache 容量推高 Memory Size。即使 NPU TOPS 接近，两种产品的 Memory 设计优先级也可能完全不同。

它不只追求带宽，还要考虑容量、功耗、封装、成本和整机形态。Jetson AGX Thor 的公开配置是 128 GB、256-bit LPDDR5X，带宽 273 GB/s；DRIVE AGX Thor 则是 64 GB LPDDR5X，同样最高 273 GB/s。[2][7]

两者的 Memory Capacity 不同，但 Bandwidth 可以接近。这本身就说明 Capacity 和 Bandwidth 是两个独立的系统设计维度。

当然，Memory Datasheet 上的峰值带宽也不是 NPU 最终能拿到的有效带宽。

中间还有 Memory Controller 和整颗 SoC 的互联。

## 1.5 NoC：有带宽，还要送得到

假设 LPDDR 接口理论上可以做到 273 GB/s。

这并不意味着 NPU 就能够长期获得 273 GB/s。

数据路径实际上是：

```
LPDDR
  ↓
Memory Controller
  ↓
NoC / Fabric
  ↓
DMA / Data Mover
  ↓
Local SRAM / NPU
```

与此同时，同一张 NoC 上可能还有：

```
CPU
ISP
Video Codec
PCIe
Storage
Ethernet
```

![Figure 5](MISC_AI_assets/image-0005.png "Figure 5")

端侧 AI SoC 的 NoC 设计，也不能只算一个 NPU Port 的峰值带宽。

甚至把所有 Master 的峰值带宽简单相加，也通常没有太大意义。真实系统里不同流量的 Burst Length、读写比例、并发时间、目标 Slave、Latency Requirement 都不一样。

例如：

```
NPU      → 高吞吐、长时间访问 Memory
ISP      → 稳定实时流
CPU      → 带宽不一定大，但某些访问要求低延迟
Codec    → 周期性高带宽
PCIe DMA → 突发式流量
```

如果这些流量在同一个 Memory Port 或 NoC Node 附近汇聚，理论总带宽看起来够，局部仍然可能形成热点。

假设一颗汽车 SoC 同时接入多路 Camera：

```
Camera → ISP → Memory
                   ↓
                  NPU
                   ↓
             CPU / Planning
```

同一帧图像可能先被 ISP 写入 Memory，再被 NPU 读取；某些结果还要被 CPU、Codec 或 Display 使用。多个 Camera Stream、多个 NPU Job 和系统业务又可能同时存在。

这里还有一个经常被架构阶段低估的问题：不同模块看到的“峰值带宽”并不会同时平均分布在整颗芯片上。某些时间窗口里，多个 Master 可能集中访问同一个 Memory Channel、同一段地址空间或同一个 NoC 方向。平均带宽没超，瞬时拥塞和局部热点仍然可能让 NPU 出现 Bubble。

这时候真正需要评估的是：

- 哪些数据流会同时出现；
- 哪些路径形成热点；
- NPU 与实时视频流量如何共享 Memory；
- 哪些流量看重 Throughput，哪些更在意 Latency；
- DMA/Data Mover 能不能提前把数据搬到正确的位置。

Ambarella 的公开资料还明确提到，CV3-AD 的自动驾驶 Software Stack 与 SoC 家族是协同设计的，目标之一就是让 perception、sensor fusion 和 path planning 更有效地运行在硬件上，同时降低 Arm CPU 的处理负担。[8]

这些公开产品并不能告诉我们应该照搬哪一种 NoC，但它们能说明一个很实际的问题：

> NoC 和 Memory System 应该匹配真正运行在芯片上的 Traffic Pattern。

高性能 AI SoC 的性能建模也不能等 RTL 出来以后才开始。架构阶段就应该先建立 Traffic Model：每个主要 Master 大概产生多少读写流量、什么时候并发、访问哪些 Memory Region，以及有没有必须保证的实时带宽。

否则到了后面发现 NPU 等在 NoC 上，再去增加某一级 Bus Width，往往已经不是最经济的修改方式。

Memory 有带宽，只是第一步；带宽能够在正确时间送到正确的 Consumer，才会转化成 NPU 利用率。

## 1.6 PCIe、Camera 和 Storage 是另一层数据流

端侧 AI SoC 里还有一个很容易混淆的比较：

```
LPDDR 200~300 GB/s
PCIe 只有几十 GB/s
```

于是很自然会问：

> PCIe 这么慢，怎么喂得动一个几百 TOPS 的 NPU？

问题在于，这两个带宽通常服务的不是同一层 Traffic。

LPDDR/DDR 主要承担计算过程中高频发生的：

```
NPU ↔ Weight
NPU ↔ Activation
NPU ↔ Intermediate Data
```

这些数据可能在一次推理里被反复访问。

而 PCIe、Camera、NVMe、Ethernet 更多承担 SoC 与外部世界之间的数据交换。不同产品里 PCIe 也可能连接 Sensor、NIC、Storage 或其他 Accelerator，所以不能简单把它只理解成 Host Interface。

这里最好再把端侧 I/O 分成几类看：

```
Sensor Input
Camera / Radar / Audio

Storage
NVMe / UFS

Host / Expansion
PCIe

Network
Ethernet
```

它们产生的 Traffic Pattern 也完全不同。Camera 更像持续流，NVMe 可能是大块 Burst，PCIe 可能用于外接 Sensor、NIC 或 Accelerator，Ethernet 又可能承担远端数据输入。

例如：

```
Camera       ─┐
NVMe / SSD   ─┤
PCIe         ─┼→ SoC → Memory / On-chip Buffer → NPU
Ethernet     ─┘
```

![Figure 6](MISC_AI_assets/image-0006.png "Figure 6")

因此设计时应该分别计算：

```
External / Sensor Traffic
```

和：

```
Compute-side Memory Traffic
```

而不是直接拿 PCIe Bandwidth 和 LPDDR Bandwidth 比大小。

Jetson AGX Thor 的公开接口就很有代表性：除了 273 GB/s LPDDR5X，还同时提供 Camera Interface、PCIe/NVMe，以及 5GbE 和 4×25GbE 等网络连接能力。[7] 这些接口对应的是不同的系统数据路径。

当然，如果产品本身就是大量 Host Streaming、P2P 或高速采集，PCIe/Ethernet 也完全可能成为瓶颈。

关键仍然是先知道 workload 的数据从哪里来、到哪里去。

例如一颗视觉 SoC 处理 8 路 Camera，Sensor Ingress 的原始带宽也许已经很可观，但同一帧经过 ISP 写入 Memory 后，NPU 又可能多次读取 Feature / Tensor。于是外部输入流量和内部计算流量并不是一回事，后者完全可能比前者大很多。

把这两个层次区分开以后，PCIe、Camera、LPDDR 和 NoC 的带宽预算才不会混在一起。

## 1.7 什么时候需要 C2C / D2D

很多端侧 AI SoC 仍然会优先做成 Monolithic Die。

这样在功耗、延迟、成本和系统复杂度上通常更直接。

但当 Compute、I/O、Memory Interface 和其他功能不断增多以后，单 Die 也会遇到现实的工程边界：

- Die Size；
- Yield；
- 不同模块适合的 Process Node；
- I/O 和 Memory PHY 占用；
- Power Delivery；
- Package；
- 产品系列的可扩展性。

到这个阶段，C2C/D2D 才有明确的架构价值。

而且端侧 C2C 不一定是为了把 NPU 算力做大。把高速 I/O、SerDes、Memory PHY 或某些模拟/安全模块拆到 Companion Die，同样可能是更现实的分割理由。

例如：

```
Compute Die
     ↕
   C2C / D2D
     ↕
I/O / Companion Die
```

或者：

```
Compute Die A
     ↕
   D2D
     ↕
Compute Die B
```

![Figure 7](MISC_AI_assets/image-0007.png "Figure 7")

需要强调的是，C2C 只是解决跨 Die 通信。

把两个 Die 连起来，不代表 Effective Performance 会自动翻倍。跨 Die Traffic、Memory Locality、Latency、Bandwidth，以及 Software/Runtime 怎样把任务放到不同 Die，都会影响最终效率。

所以对于端侧 AI SoC，C2C 不应该因为 Chiplet 现在很热，就先被写进架构。

只有当单 Die 的 Compute、I/O、Memory 或产品扩展真的遇到边界时，它才有明确价值。

端侧这里还有一个和云端很不一样的约束：Power 和 Thermal。

多一个 Compute Die，不只是多一些 TOPS，还意味着更多供电、更复杂的 Package、更高的散热压力，以及更多跨 Die 数据移动。对机器人、汽车和边缘盒子来说，系统能不能在目标温度和功耗下持续运行，往往比短时间跑出一个更高峰值更重要。

所以 Multi-die 在端侧首先是一个 System Trade-off，而不是一个“先进封装越多越高级”的选择。

## 1.8 从 Workload 反推 SoC

把这些关系放在一起，一颗端侧 AI SoC 的设计顺序就清楚多了。

不是先拿一堆 IP：

```
NPU
CPU
DDR
NoC
PCIe
```

然后想办法把它们连接起来。

更合适的顺序是：

```
1. Workload / Product Target
   模型 / 输入 / FPS / Latency / Power / Cost

           ↓

2. Compute
   TOPS / Data Type / Utilization

           ↓

3. Data Reuse
   Weight / Activation / KV / Intermediate

           ↓

4. On-chip Memory
   Local Buffer / SRAM / Cache

           ↓

5. External Memory
   Capacity + Effective Bandwidth

           ↓

6. On-chip Fabric
   NoC / DMA / QoS

           ↓

7. External I/O
   Camera / PCIe / Storage / Network

           ↓

8. Physical Partition
   Monolithic or C2C / D2D

           ↓

9. Effective Performance / Power / Cost / Margin
```

这里最后三个指标必须一起看。

端侧产品的性能目标通常不是一个无限功耗条件下的最高吞吐，而是在确定的 Power/Thermal Budget 内达到目标 FPS、Latency 或 Tokens/s。于是一个架构即使还能继续增加 NPU，也要判断新增 Compute 带来的性能收益，是否值得同步增加 SRAM、Memory BW、NoC BW 和功耗预算。

![Figure 8](MISC_AI_assets/image-0008.png "Figure 8")

NPU 给出的是 Compute Ceiling。

片上 Memory 决定哪些数据可以留在计算附近；LPDDR/DDR 决定剩下的数据能不能及时供给；NoC 和 Data Mover 决定这些带宽能不能真正送到 NPU；Camera、PCIe、Storage、Network 决定端侧数据怎样进入和离开系统；如果单 Die 不再合适，C2C/D2D 才把架构继续扩到多个 Die。

所以一颗高性能推理 AI SoC 难的地方，往往不是单独把某一个 IP 做得很强。

难点在于：针对目标 workload，把计算量、数据量、片上复用、外存访问和系统流量算清楚，再让每个子系统做到一个合理的量级。

这样 Peak TOPS 才有机会一步步变成真实的推理性能。

从这个角度看，设计一颗端侧 AI SoC，真正值得先算的并不是“我要放几个 NPU Core”，而是一张完整的数据账：

```
每秒要处理多少输入？
每个模型需要多少计算？
每个计算阶段要读写多少数据？
其中多少能留在片上？
多少必须访问 LPDDR？
哪些模块会同时抢 Memory？
哪些数据还要跨 PCIe / Network / C2C？
```

这些数字一旦大致清楚，NPU、SRAM、LPDDR、NoC 和 I/O 的规模才开始有依据。

反过来，如果 workload 还没有定义清楚，就直接先定 TOPS、DDR 位宽和 NoC Width，看起来每个 IP 都能独立做 Spec，最后却很容易得到一颗局部参数都不错、系统利用率并不高的芯片。

**技术很重要，技术背后的思想更重要！**

芯片设计中的很多问题，单看一个模块并不复杂，但放进完整系统后才会真正体现难度。

如果这篇文章对你的工作或学习有帮助，欢迎点赞、在看，也欢迎关注 x\_chip，后续一起讨论更多 SoC 架构与芯片设计实践。

## 1.9 References

[1] Qualcomm, *Snapdragon Ride Elite / Snapdragon Ride Platform*.
https://www.qualcomm.com/automotive/solutions/snapdragon-ride[1]

[2] NVIDIA, *DRIVE AGX Autonomous Vehicle Development Platform*.
https://developer.nvidia.com/drive/agx[2]

[3] Ambarella, *CV3-AD Automotive AI Domain Controller Family*.
https://www.ambarella.com/products/automotive/[3]

[4] Samuel Williams, Andrew Waterman, David Patterson, *Roofline: An Insightful Visual Performance Model for Floating-Point Programs and Multicore Architectures*, UC Berkeley.
https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.pdf[4]

[5] Norman P. Jouppi et al., *In-Datacenter Performance Analysis of a Tensor Processing Unit*, ISCA 2017 / Google Research.
https://research.google/pubs/in-datacenter-performance-analysis-of-a-tensor-processing-unit/[5]

[6] MIT Eyeriss Project, *Energy-Efficient Reconfigurable Accelerator for Deep Convolutional Neural Networks*.
https://www.rle.mit.edu/eyeriss-an-energy-efficient-reconfigurable-accelerator-for-deep-convolutional-neural-networks/[6]

[7] NVIDIA, *Introducing NVIDIA Jetson Thor, the Ultimate Platform for Physical AI*.
https://developer.nvidia.com/blog/introducing-nvidia-jetson-thor-the-ultimate-platform-for-physical-ai/[7]

[8] Ambarella, *Full Software Stack Optimized for CV3-AD Central AI Domain Controller Family*.
https://www.ambarella.com/news/ambarella-unveils-full-software-stack-for-autonomous-and-semi-autonomous-driving-optimized-for-its-cv3-ad-central-ai-domain-controller-family/[8]

[9] Hailo, *Hailo-10H AI Accelerator Product Brief*.
https://hailo.ai/hailo-files/hailo-10h-product-brief-en/[9]

---

**转载授权：欢迎全文转载，无需授权；请保留作者「烓围玮未」及来源「微信公众号：芯片设计进阶之路（x\_chip）」，不得冒充原创或歪曲原意。**

### 1.9.1 引用链接

[1]*https://www.qualcomm.com/automotive/solutions/snapdragon-ride*

[2]*https://developer.nvidia.com/drive/agx*

[3]*https://www.ambarella.com/products/automotive/*

[4]*https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.pdf*

[5]*https://research.google/pubs/in-datacenter-performance-analysis-of-a-tensor-processing-unit/*

[6]*https://www.rle.mit.edu/eyeriss-an-energy-efficient-reconfigurable-accelerator-for-deep-convolutional-neural-networks/*

[7]*https://developer.nvidia.com/blog/introducing-nvidia-jetson-thor-the-ultimate-platform-for-physical-ai/*

[8]*https://www.ambarella.com/news/ambarella-unveils-full-software-stack-for-autonomous-and-semi-autonomous-driving-optimized-for-its-cv3-ad-central-ai-domain-controller-family/*

[9]*https://hailo.ai/hailo-files/hailo-10h-product-brief-en/*
