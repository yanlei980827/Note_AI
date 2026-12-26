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
[2. Tcl不是只会写脚本——用自动化把自己从重复劳动中解放出来](#2-tcl不是只会写脚本用自动化把自己从重复劳动中解放出来)  
　　[2.1 Tcl 为什么成了 EDA 的通用语言](#21-tcl-为什么成了-eda-的通用语言)  
　　[2.2 三个底层特性，决定你写出来的是脚本还是程序](#22-三个底层特性决定你写出来的是脚本还是程序)  
　　　　[2.2.1 特性一：一切皆字符串](#221-特性一一切皆字符串)  
　　　　[2.2.2 特性二：方括号替换，花括号不替换](#222-特性二方括号替换花括号不替换)  
　　　　[2.2.3 特性三：list 是唯一的容器](#223-特性三list-是唯一的容器)  
　　[2.3 Collection 和 List 混用，是脚本崩掉的头号原因](#23-collection-和-list-混用是脚本崩掉的头号原因)  
　　[2.4 DC 自动化：把六个环节拆成可重跑的 proc](#24-dc-自动化把六个环节拆成可重跑的-proc)  
　　[2.5 PrimeTime：让 STA 报告自己出结论](#25-primetime让-sta-报告自己出结论)  
　　[2.6 五个高频坑，每一个都对应一次真实的调试时间](#26-五个高频坑每一个都对应一次真实的调试时间)  
　　　　[2.6.1 坑一：用 foreach 遍历 collection](#261-坑一用-foreach-遍历-collection)  
　　[2.7 错：拿到的是句柄字符串，属性命令作用不上 foreach c \[get\_cells -hier \*reg\*\] {     puts \[get\_attribute $c ref\_name\] }  # 对：专用遍历命令 foreach\_in\_collection c \[get\_cells -hier \*reg\*\] {     puts \[get\_attribute $c ref\_name\] }](#27-错拿到的是句柄字符串属性命令作用不上-foreach-c-get_cells-hier-reg-puts-get_attribute-c-ref_name-对专用遍历命令-foreach_in_collection-c-get_cells-hier-reg-puts-get_attribute-c-ref_name)  
　　　　[2.7.1 坑二：用 llength 数 collection](#271-坑二用-llength-数-collection)  
　　　　[2.7.2 坑三：花括号里写变量替换](#272-坑三花括号里写变量替换)  
　　　　[2.7.3 坑四：路径拼字符串不做转义](#273-坑四路径拼字符串不做转义)  
　　[2.8 错：路径里有空格时直接崩 set f \[open $out\_dir/$design.rpt w\]  # 对：用 file join 组装 set f \[open \[file join $out\_dir "${design}.rpt"\] w\]](#28-错路径里有空格时直接崩-set-f-open-out_dirdesignrpt-w-对用-file-join-组装-set-f-open-file-join-out_dir-designrpt-w)  
　　　　[2.8.1 坑五：脚本没有退出码](#281-坑五脚本没有退出码)  
　　[2.9 Python 管调度，Tcl 管工具](#29-python-管调度tcl-管工具)  
　　[2.10 一套能活过三个项目的框架长什么样](#210-一套能活过三个项目的框架长什么样)  
　　[2.11 这笔账怎么算](#211-这笔账怎么算)  
　　[2.12 写在最后](#212-写在最后)  
[3. System Level Test，开机后还测什么？](#3-system-level-test开机后还测什么)  
　　[3.1 系统环境给测试增加了什么](#31-系统环境给测试增加了什么)  
　　[3.2 一项负载怎样真正筛到问题](#32-一项负载怎样真正筛到问题)  
　　[3.3 失败要能复核，也要能归因](#33-失败要能复核也要能归因)  
　　[3.4 什么测试值得留在产线](#34-什么测试值得留在产线)  
[4. Linux常用命令：进目录、看日志、停仿真、切波形](#4-linux常用命令进目录看日志停仿真切波形)  
　　[4.1 目录](#41-目录)  
　　[4.2 看文件](#42-看文件)  
　　[4.3 搜索](#43-搜索)  
　　[4.4 复制、移动、删除](#44-复制移动删除)  
　　[4.5 重定向和管道](#45-重定向和管道)  
　　[4.6 终端快捷键](#46-终端快捷键)  
　　[4.7 跑 case 时怎么停](#47-跑-case-时怎么停)  
　　[4.8 切割波形](#48-切割波形)  
　　[4.9 环境变量和权限](#49-环境变量和权限)  
　　[4.10 速查](#410-速查)  
　　[4.11 总结](#411-总结)  
[5. 让 Vim 的 gf 更聪明](#5-让-vim-的-gf-更聪明)  
　　[5.1 一键跳转带 `${VAR}` 的源码路径](#51-一键跳转带-var-的源码路径)  
　　[5.2 解决方法](#52-解决方法)  
　　[5.3 原理说明](#53-原理说明)  
　　[5.4 效果对比](#54-效果对比)  
　　[5.5 适用场景](#55-适用场景)  
　　[5.6 更推荐的写法：只在相关文件类型中启用](#56-更推荐的写法只在相关文件类型中启用)  
　　[5.7 总结](#57-总结)  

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

---

# 2. Tcl不是只会写脚本——用自动化把自己从重复劳动中解放出来

> 来源：https://mp.weixin.qq.com/s/JBKoYT_AJhSFVqtlzHN7bQ
> 作者：芯智说
> update 2026/11/29 10 : 41

芯智说 · 数字IC设计实战 第10篇


     从"工具操作工"到"流程设计者"   

![手动与脚本耗时对比](MISC_AI_assets/image-0009.png)

     综合一轮 6.4 小时，其中真正需要工程师判断的部分不到 40 分钟。剩下的时间，你在等工具跑完、在把报告从文本里一行行抄进表格、在把同一套约束改十二遍只因为换了工艺角。   

     这不是效率问题，是分工问题——你把该交给机器的那部分，自己做了。   

     Tcl 在 IC 行业被误解得很深。很多人把它当成"跑流程的胶水语言"，写出来的脚本就是一堆命令按顺序排列。但 Tcl 真正的价值不在语法，在于它是所有主流 EDA 工具的共同控制层——你写的不是脚本，是把工具的行为重新定义了一遍。   

**核心判断：**自动化的门槛从来不是 Tcl 语法，而是你有没有想清楚"这个流程里哪些环节是可以被判定的"。能被判定的环节，才能被脚本接管。     

## 2.1 Tcl 为什么成了 EDA 的通用语言

     这不是历史偶然。EDA 工具需要一个嵌入式脚本引擎，要求三件事：能调用 C 函数、能处理字符串、能快速嵌入。Tcl 三样都满足，而且解释器极小，容易嵌进商业工具而不影响启动速度。   

     结果就是今天这个格局——Synopsys 的 DC、PT、ICC2、VCS，Cadence 的 Genus、Innovus，Siemens 的 Calibre，全部内嵌 Tcl 解释器。你在 DC 里学的 foreach\_in\_collection，在 PT 里是同一套语义；你在 PT 里学的 get\_attribute，在 Innovus 里换个名字但逻辑一样。   

![Tcl在EDA生态中的位置](MISC_AI_assets/image-0010.png)

     这意味着一个现实：你为一个工具写的自动化框架，迁移到另一个工具的成本，主要不在语法，而在工具私有命令的差异。把流程逻辑和工具命令分开写，框架就能跨项目、跨工具活下来。这一点后面第九节会展开。   

## 2.2 三个底层特性，决定你写出来的是脚本还是程序

     大部分人的 Tcl 水平停在一个平台上不去，不是不会命令，是没理解这三个特性。理解之后，排错顺序都会变。   

![Tcl三大底层特性](MISC_AI_assets/image-0011.png)

### 2.2.1 特性一：一切皆字符串

     Tcl 没有类型系统。变量里存的是字符串，列表也是字符串，命令返回的还是字符串。所谓"类型"只是命令层面的约定——lindex 把字符串当列表解释，expr 把它当数值解释。   

     这带来一个直接后果：**类型错误不会在赋值时报，只会在用的时候报**。所以 Tcl 脚本排错，第一件事永远是 puts 出变量实际内容，而不是猜类型。   

### 2.2.2 特性二：方括号替换，花括号不替换

     这是最高频的踩坑点。方括号内先执行命令、结果替换回原位；花括号内一切原样保留。同一个变量，两行代码两种结果：   

set n 10 puts {value: $n}   # 输出 value: $n，变量不替换 puts "value: $n"   # 输出 value: 10

     这条规则在写 if 条件时最容易翻车。Tcl 的 if 第二个参数按表达式求值，所以 if {$delay > $max\_delay} 里的花括号是对的——但如果你写成 if "$delay > $max\_delay"，替换发生在求值之前，字符串比较就会给你错误结果。   

### 2.2.3 特性三：list 是唯一的容器

     Tcl 没有数组、没有结构体、没有字典（Tcl 8.5 之后有 dict，但底层仍是字符串）。所有集合都落在 list 上。lappend 追加、lindex 取元素、lsort 排序，这三个命令覆盖了八成的数据处理场景。   

     但 list 有个代价：**它存的是字符串副本**。一个十万单元的网表，如果全转成 list，内存会翻好几倍。这就是下一节要说的分水岭。   

## 2.3 Collection 和 List 混用，是脚本崩掉的头号原因

![Collection与List的区别](MISC_AI_assets/image-0012.png)

     EDA 工具返回的设计对象不是字符串列表，而是 collection——工具内部的对象句柄集合。它不复制数据，只持引用，所以在大设计上内存和速度优势明显。但它也有自己的规矩：   

**遍历**　只能用 foreach\_in\_collection，普通 foreach 拿到的是句柄字符串

**计数**　只能用 sizeof\_collection，llength 的结果不可靠

**过滤**　用 filter\_collection，转成 list 再筛等于自己给自己加内存压力

     我在一个百万门级设计上做过对比：把 get\_cells -hier 的结果先转 list 再遍历，脚本峰值内存多占了约 2.1 GB，跑完多花 47 秒。改成全程 collection 操作，内存回到 300 MB 以内。这个差距在回归跑批时会成倍放大。   

## 2.4 DC 自动化：把六个环节拆成可重跑的 proc

![DC综合自动化的六个环节](MISC_AI_assets/image-0013.png)

     一个能用的综合脚本，不是命令堆叠，而是六个独立环节。每个环节都能单独重跑，这一步是能不能在项目里长期活下来的分界。   

proc run\_synth {design sdc out\_dir} {     file mkdir $out\_dir     set rpt "$out\_dir/rpt"     file mkdir $rpt      # 1 读入 RTL，glob 展开避免手写文件名     analyze -format verilog [glob ./rtl/\*.v]      # 2 展开并链接     elaborate $design     current\_design $design     link      # 3 加载约束     source $sdc      # 4 综合     set\_host\_options -max\_cores 8     compile\_ultra -gate\_clock -retime      # 5 报告，redirect 把输出直接写文件     redirect "$rpt/timing.rpt" { report\_timing -nworst 50 -max\_paths 50 }     redirect "$rpt/area.rpt"   { report\_area -hierarchy }     redirect "$rpt/power.rpt"  { report\_power -analysis\_effort high }     redirect "$rpt/qor.rpt"    { report\_qor }      # 6 输出网表与约束     write -format ddc     -hierarchy -output "$out\_dir/${design}.ddc"     write -format verilog -hierarchy -output "$out\_dir/${design}.vg"     write\_sdc -nosplit "$out\_dir/${design}.sdc"      puts "DONE $design" }

     这里有两个细节值得单说。redirect 比 report\_timing > file 更可靠——后者在部分工具版本里会把 stderr 混进去，报告里出现莫名其妙的行。另一个是 -gate\_clock -retime 不要无脑加：retime 会改变寄存器边界，如果你的流程下游有形式验证或手工 ECO，边界移动会让对比结果对不上。   

**一个容易被忽略的取舍：**不要追求"一条命令跑完全流程"。把六步拆开、每步留一个可单独调用的入口，比你写一个巨大的 main 有用得多。改约束的时候你只想重跑第 3 到第 5 步，不想等 RTL 重新 elaborate 一遍。     

## 2.5 PrimeTime：让 STA 报告自己出结论

![PrimeTime报告自动化](MISC_AI_assets/image-0014.png)

     STA 报告是最典型的"人眼劳动"：一份 report\_timing 输出几百条路径，工程师要做的是找出哪些路径组在恶化、哪几条是新出现的违例。这个判断过程完全可以脚本化。   

set\_app\_var sh\_enable\_page\_mode false set\_app\_var timing\_report\_unconstrained\_paths true  read\_verilog ./netlist/top.v current\_design top link\_design read\_sdc ./constraints/top.sdc update\_timing -full  # 取所有 setup 违例路径，用 collection 不转 list set vio [get\_timing\_paths -delay\_type max -slack\_lesser\_than 0 \          -max\_paths 1000 -nworst 1]  puts "setup violation paths: [sizeof\_collection $vio]"  set fp [open ./rpt/vio.csv w] puts $fp "slack,startpoint,endpoint,path\_group"  foreach\_in\_collection p $vio {     set slack [get\_attribute $p slack]     set sp    [get\_attribute [get\_attribute $p startpoint] full\_name]     set ep    [get\_attribute [get\_attribute $p endpoint]   full\_name]     set grp   [get\_attribute $p path\_group\_name]     puts $fp "$slack,$sp,$ep,$grp" } close $fp

     输出的 CSV 可以直接喂给 Excel 或者 pandas，按路径组做透视，一眼看出哪个时钟域在恶化。这一步替代的是原来 40 分钟的手工摘抄，实际耗时 30 秒。   

     更进一步是做版本对比：把上一版和这一版的 CSV 做差集，新增的违例路径单独列出来。这一步在 ECO 阶段特别有用——你不需要关心那些一直都在的违例，只需要盯新出现的。   

## 2.6 五个高频坑，每一个都对应一次真实的调试时间

![Tcl脚本的五个高频坑](MISC_AI_assets/image-0015.png)

### 2.6.1 坑一：用 foreach 遍历 collection

## 2.7 错：拿到的是句柄字符串，属性命令作用不上 foreach c [get\_cells -hier \*reg\*] {     puts [get\_attribute $c ref\_name] }  # 对：专用遍历命令 foreach\_in\_collection c [get\_cells -hier \*reg\*] {     puts [get\_attribute $c ref\_name] }

     这个错误的诡异之处在于：不报错，但结果为空或者乱码。因为 foreach 把 collection 当成一个整体，只循环一次。   

### 2.7.1 坑二：用 llength 数 collection

set cells [get\_cells -hier \*buf\*] puts [llength $cells]            # 结果不可靠，可能是 1 puts [sizeof\_collection $cells]  # 正确

### 2.7.2 坑三：花括号里写变量替换

     前面说过，这里补一个实际后果：用花括号包起来的条件表达式如果忘了加 $，或者反过来在双引号里做数值比较，都会得到"看起来跑通了但结论是错的"结果。这类 bug 最难查，因为它不崩。   

### 2.7.3 坑四：路径拼字符串不做转义

## 2.8 错：路径里有空格时直接崩 set f [open $out\_dir/$design.rpt w]  # 对：用 file join 组装 set f [open [file join $out\_dir "${design}.rpt"] w]

     项目路径里带空格、带中文、带括号的情况比你想象的多。用 file join 和 file normalize 是习惯问题，早养成早省事。   

### 2.8.1 坑五：脚本没有退出码

if {[catch {     source ./run\_synth.tcl } err]} {     puts stderr "FAILED: $err"     exit 1 } exit 0

     没有退出码的脚本，在回归流水线里等于一颗定时炸弹：综合失败了，下游照样拿着上一版的网表往下跑，等你发现的时候已经过去两天。用 catch 包住主流程，失败就 exit 1，是最低成本的保险。   

## 2.9 Python 管调度，Tcl 管工具

![Python与Tcl的分工](MISC_AI_assets/image-0016.png)

     到了多场景、多工具、多机并行的阶段，纯 Tcl 就开始难受了。Tcl 的字符串处理、并发、数据结构能力都偏弱，而这些恰好是 Python 的强项。   

     合理的分工是：Python 负责任务编排、并行分发、结果汇总、告警通知；Tcl 只负责在工具里执行命令、操作设计对象、生成报告。两层之间用文件和返回值通信，不要在 Python 里模拟 Tcl 语义。   

并行部分本身很短：用 `with ThreadPoolExecutor(max_workers=4) as ex` 建线程池，再用 `ex.map(run_corner, CORNERS)` 把四个工艺角一次性铺开，每个 run\_corner 只负责调一次 launch\_eda 并回收退出码。

`launch_eda` 是一层很薄的封装，内部只做三件事：拉起工具进程、把标准输出和标准错误一起重定向到日志、返回退出码。换工具只需要改这一个函数，上层调度逻辑一行都不用动。   

    这个模式下，Tcl 脚本变成"可执行单元"，Python 变成"调度器"。四个工艺角并行跑，总时间从串行的 25.6 小时压到 6.8 小时——前提是许可证数量够，这一点要先跟 IT 确认，不然并发会卡在 license 排队上。   

## 2.10 一套能活过三个项目的框架长什么样

![自动化框架的四层结构](MISC_AI_assets/image-0017.png)

     绝大多数自动化脚本活不过一个项目，原因是它把配置、流程、检查、报告揉在一个文件里。换个项目改一个参数，要动全身。   

     分层之后，改动只影响一层：换项目改配置层，换工具改流程层的命令封装，换验收标准改检查层。这个结构听起来很工程化，实际上就是四个目录的事。   

**配置层**　工艺角、设计参数、工具路径。全部落在一个文件里，其他地方不写死

**流程层**　步骤注册表、依赖检查、失败重试。每个步骤是一个 proc，有输入输出契约

**检查层**　结果校验、阈值告警、版本差异对比。这一层决定脚本是"跑完了"还是"跑对了"

**报告层**　汇总表、趋势图、归档。给人看的东西和给机器看的东西分开

     检查层是最容易被跳过的一层，也是最值钱的一层。一个只跑不查的脚本，产出的是"看起来成功的产物"，比没有脚本更危险。   

## 2.11 这笔账怎么算

![自动化的投入产出曲线](MISC_AI_assets/image-0018.png)

     以开头那条综合流程为例：手动一轮 6.4 小时，写脚本一次性投入约 9.5 小时（含调试），之后每轮 1.5 小时。每轮省 4.9 小时，复用不到两次就回本。   

     但回本不是重点。真正的收益在三件事上：一是流程一致性，不同人跑出来的结果可比；二是可追溯，每轮的报告和日志都在，出问题能倒查；三是能力沉淀，脚本是新人的入职文档——他读一遍就知道这个项目怎么跑。   

**一个提醒：**不要一开始就写框架。先把最痛的那一个环节写成脚本，跑通、用上三周、确认稳定，再抽第二层。上来就设计四层架构，通常的结果是框架写完项目结束了。     

## 2.12 写在最后

     Tcl 这门语言本身没什么可炫技的，它甚至算不上优雅。但它有一个别人替代不了的位置：它是你和 EDA 工具对话的唯一通道。   

     会写 Tcl 的人很多，能把流程抽象成"可判定环节"的人很少。前者是技能，后者是能力。区别在于：前者让你跑得快一点，后者让你不必一直跑。   

     下一篇会换个方向，聊点更靠近设计本身的东西。这个系列还没完，后面还有想写的题目，慢慢来。   

可以立刻做的三件事

**一、**翻出你这周手动做过三遍以上的操作，记下每一步的判定条件。有判定条件的那几步，就是第一个脚本的边界。

**二、**把脚本里所有 llength 和 foreach 检查一遍，看有没有作用在 collection 上。

**三、**给现有脚本加退出码。这一行改动，能省掉未来某次两天的排查。

芯智说 · 数字IC设计实战

---

# 3. System Level Test，开机后还测什么？

> 来源：https://mp.weixin.qq.com/s/t3oNalZYRxAy3tEoAqscLg?poc_token=HJCSC2ujP2PO8lDbLyt2ysBbpaq-Aq1P0bEAk2TD
> 作者：DMXAI
> update 2026/11/29 10 : 51

设想一颗SoC装上测试板，系统正常启动，程序也顺利退出。这次运行没有报错，但如果某个运算单元只在特定数据和工作条件下偶尔算错，启动日志未必会留下痕迹。程序没有触发那条路径，或者没有核对计算结果，测试时间再长也可能漏掉它。

系统级测试（System Level Test，SLT）让待测芯片在接近实际使用环境的板卡上运行负载，用于出厂或来料筛选。能开机只是第一步；还要设计负载和工作条件，让目标失效有机会出现，检查运算或接口结果，并把异常留成可复核的记录。DMXAI芯片验证

## 3.1 系统环境给测试增加了什么

晶圆测试和封装后的终测已经做了大量筛选。ATE可以运行扫描、存储器测试、参数测量和功能测试，也能针对部分路径做高速测试。到了SLT板上，芯片接上存储器和外设，运行较完整的软件负载；时钟、电源、温度和多个模块的活动会相互影响。有些问题只有这些条件凑在一起才会出现。

但“更像真实系统”不等于自动获得更高的缺陷覆盖。系统软件未必能控制到某个内部节点；扫描测试能检查的制造缺陷，也不一定能靠运行应用程序发现。两类测试可能筛到同一缺陷，也各有难以触及的地方。SLT要补哪一块，得从具体风险往回推，而不是把已有的开机测试延长几小时。

## 3.2 一项负载怎样真正筛到问题

回到开头的假设：如果目标是处理器偶发算错，测试首先得让相关计算路径工作。对多核处理器，可以让每个核执行有已知答案的运算，例如对固定输入计算校验值，再换几组输入和操作序列。每组预期结果要在测试前独立确定，不能让待测处理器沿同一条计算路径再算一份，拿自己的结果当标准答案。频率、电压、温度则选在产品承诺的工作范围内，观察失效是否只在某些条件下出现。普通系统启动虽然也用到了处理器，却未必执行了能激发这个失效的操作。

接着必须检查结果。一次运算返回了错误值，系统可能仍继续运行，程序也未必崩溃。采用已知答案的运算时，还得逐次核对输出和预期，才能发现程序没有报出的异常。Intel公开的DCDiag资料介绍了已知答案比较、跨核比较和逆变换等处理器错误检测方法。这些方法说明了软件怎样发现错误结果，不代表所有SoC的产线SLT都采用同一套程序。

测试负载与判定方法要一起设计。若关注高速接口，就不能只记“链路建立成功”；接口若提供错误计数、重试或重新训练记录，还应在规定流量下检查这些事件。若关注计算结果，单看程序是否退出同样不够。运行了什么、在什么条件下运行，以及出现异常时留下什么证据，三者缺一项，SLT的筛选能力都会打折。

![](MISC_AI_assets/image-0019.png)

## 3.3 失败要能复核，也要能归因

SLT一旦报错，不能只留下一个“Fail”。测试记录至少应能追到器件标识、板卡与插座、程序版本、输入数据、预期和实际结果，以及当时的频率、电压、温度。这样才能分辨同一器件是否在相近条件下反复出错，异常是否集中在某块板或某个测试站。

复测时可以换板、换插座，或让对照器件跑同一负载，观察失败跟着谁走。这些动作有助于区分器件失效与测试环境问题，却不是“一次复测通过就算没事”：这类临界失效本来就可能间歇出现。若把板卡接触不良当作坏片，良率会被拉低；若把可重复的芯片错误当成测试噪声，筛选这关就失去了意义。

## 3.4 什么测试值得留在产线

候选负载进入量产流程前，可以在试生产阶段把ATE与SLT结果关联起来，分析哪些失败只在SLT出现、哪些只是重复报出已知问题，再结合失效分析调整负载和判定规则。同一负载一味延长运行时间，新增发现可能逐渐变少；时间不能直接当作覆盖率。

扫描测试有针对故障模型的覆盖指标，SLT的长软件负载却很难用同一个百分比衡量。一项SLT负载要不要留在产线，得算一笔账：它能否提供前序测试没有得到的失效证据，误筛合格器件的风险有多大，报错能否复核，增加的测试时间和设备成本能否接受。

---

# 4. Linux常用命令：进目录、看日志、停仿真、切波形

> 来源：https://mp.weixin.qq.com/s/lQZeLbvJaIeN5KfbLF0JaA
> 作者：fifo的work小记
> update 2026/12/26 09 : 45

今天总结一下做SoC验证过程中Linux系统里常用的命令，都是干货，可以供大家后续查阅使用。

## 4.1 目录

| 命令 | 作用 |
| --- | --- |
| pwd | 打印当前目录的完整路径 |
| ls | 列出当前目录里的文件 |
| ls -l | 带权限、大小、时间的长列表 |
| ls -lh | 在 -l 的基础上，把大小换成 K、M、G |
| ls -lt | 按修改时间从新到旧排，最新的 log 在最上面 |
| ls -ltr | 从旧到新排，最新的落在最下面，挨着提示符 |
| cd 目录 | 进入该目录。cd .. 回到上一级，cd - 回到刚才的目录 |

路径有两种写法。以 / 开头的是绝对路径，从根目录算起。不以 / 开头的是相对路径，从当前目录算起。~ 表示自己的家目录。

![](MISC_AI_assets/image-0020.png)

图1 在仿真目录里用 pwd 和 ls -lth 查看当前位置和文件。-lth 就是 -lt 加上 -h，fsdb 和 log 的大小比较好读。

相对路径、.. 和软链接叠在一起时，用 realpath 得到去掉这些之后的绝对路径。工具安装目录经常是软链接，which 给出的路径和磁盘上的真实目录可能不一样。

```
realpath sim.log
realpath .
```

和路径有关的短命令还有这几个。realpath 把软链接展开；readlink -f 在不少老环境上做同一件事。

| 命令 | 作用 |
| --- | --- |
| basename 路径 | 只留最后一段文件名 |
| dirname 路径 | 只留文件所在的目录 |
| ln -s 目标 链接名 | 建一个软链接，不复制文件本身 |
| readlink -f 文件 | 展开软链接，得到绝对路径 |

## 4.2 看文件

短文件用 cat 直接打出来。长 log 用 less，可以上下翻，也可以搜索。

| 在 less 里 | 作用 |
| --- | --- |
| 空格 | 向下一页 |
| b | 向上一页 |
| /关键字 | 向下搜索，n 找下一个，N 找上一个 |
| g / G | 跳到文件开头 / 末尾 |
| Shift+F | 跟上文件末尾的新输出。Ctrl+C 停止跟随，回到翻页和搜索 |
| q | 退出 |

| 命令 | 作用 |
| --- | --- |
| head -n 20 file | 只看文件开头 20 行 |
| tail -n 50 file | 只看文件末尾 50 行，仿真结果通常在最后 |
| tail -f file | 文件还在往里写时，持续看新增的行。Ctrl+C 停止 |
| wc -l file | 数文件有多少行 |

仿真还在跑、log 还在往里写时，tail -f run.log 就能盯着末尾。也可以 less +F run.log，一打开就进入跟随；Ctrl+C 之后还留在 less 里，可以往回翻，用 / 搜刚才闪过去的那一行，再按 Shift+F 继续跟。只想盯着刷、不需要搜，用 tail -f 就够。

笔者一般会先 tail -n 50 run.log，看结尾是 PASS 还是已经出现 UVM\_ERROR、UVM\_FATAL，再决定要不要整份翻。

![](MISC_AI_assets/image-0021.png)

图2 用 less 查看 run.log。这里已经用 /UVM\_ERROR 搜过，命中的字会标出来。按 Shift+F 可以改成跟随新输出。

## 4.3 搜索

```
grep -n "UVM_ERROR" sim.log
grep -n -i "error" sim.loggrep -n "UVM_ERROR" run1.log run2.log
```

-n 带上行号，方便回到编辑器里定位。-i 忽略大小写。一次可以给多个文件。

只看报错那一行往往不够，还要看它前后几行。-A 是 After（后面几行），-B 是 Before（前面几行），-C 是前后都要。--color 把命中的字标出来。UVM\_ERROR 和 UVM\_FATAL 要一起找时，用 -E：

```
grep -n -C 2 --color=auto -E "UVM_ERROR|UVM_FATAL" sim.log
```

统计出现了几次，把结果交给 wc -l，或直接用 grep -c。不过文末 Report Summary 里的 UVM\_ERROR : 1 也会被算进去，次数可能比真正的报错行要多。看摘要往往更直接。

![](MISC_AI_assets/image-0022.png)

图3 在 log 里同时搜 UVM\_ERROR 和 UVM\_FATAL，带上行号和前后各两行。

要在整棵目录里按文件名找：

```
find . -name "*.log"
find . -name "simv"
```

. 表示从当前目录往下找。名字里的 \* 匹配任意一段字符。找最近一天改过的 log，加上 -mtime -1。

在目录里的 log 中搜内容，不必先一个个打开：

```
grep -r -n --include='*.log' "UVM_ERROR" .
find . -name "*.log" -mtime -1 | xargs grep -n "UVM_ERROR"
```

![](MISC_AI_assets/image-0023.png)

find 负责找文件，grep 负责在文件内容里找字。两件事不要混。

图4 先用 find 找出 log，再交给 grep 查 UVM\_ERROR。最后一条是在目录里递归统计命中行数。

## 4.4 复制、移动、删除

|  |  |
| --- | --- |
| 命令 | 作用 |
| mkdir -p a/b | 建立目录。-p 表示中间缺的目录一起建 |
| touch a.txt | 文件不存在就建一个空文件；已存在则只把修改时间改成现在 |
| cp a b | 把文件 a 复制成 b |
| cp -r dir1 dir2 | 复制整个目录 |
| mv a b | 改名，或把文件移到另一个目录 |
| rm file | 删除文件 |
| rm -r dir | 删除目录及其里面的内容 |

rm 没有回收站。路径写错会直接删掉。删除前先用 ls 看一眼要删的名字，尤其是名字里带 \* 的时候。

log 要打包带走时，gzip -k sim.log 会留下原文件，再生成 sim.log.gz。没有 -k 的老环境可以用 gzip -c sim.log > sim.log.gz。多个文件可以用 tar czf logs.tgz compile.log run.log。从 Windows 拷过来的脚本，换行有时是 CRLF，跑起来报错很奇怪，先 dos2unix run.sh 转一下。

## 4.5 重定向和管道

命令默认把结果打在屏幕上。> 改成写进文件，>> 追加到文件末尾，不会清掉原内容。

```
ls -lt > filelist.txt
grep -n "UVM_ERROR" sim.log > errors.txt
```

管道 | 把前一个命令的输出交给后一个命令。先列出进程，再只留含 simv 的行：

```
ps -ef | grep simv
```

命令失败时的报错走另一路，叫标准错误。要和正常输出写进同一个文件：

```
./simv > run.log 2>&1
```

既要写进文件，又想在屏幕上盯着看，用 tee。> 会先把文件清空；tee 默认也是覆盖写，要追加用 tee -a：

```
./simv +UVM_TESTNAME=axi_write_test 2>&1 | tee run.log
```

两条命令要前一条成功才跑后一条，用 && 连起来。

```
cd sim && ./simv > run.log 2>&1
```

## 4.6 终端快捷键

这些是 bash 自己的键，不是 Verdi 的键。

| 按键 | 作用 |
| --- | --- |
| Tab | 补全命令和路径。补不出时按两次，列出有哪些候选 |
| Ctrl+C | 给前台进程发中断，要求它停。仿真有机会把 log 收尾 |
| Ctrl+Z | 把前台进程暂停，不结束。之后用 fg 或 bg 接回去 |
| Ctrl+\ | 给前台进程发退出并尝试写 core。平时停仿真不用这个 |
| Ctrl+D | 在空行上表示输入结束。停进程用 Ctrl+C，不要用它代替 |
| Ctrl+L | 清屏，不影响正在跑的命令 |
| Ctrl+A / Ctrl+E | 光标移到本行开头 / 结尾 |
| Ctrl+U | 删掉光标前面的整行 |
| Ctrl+R | 在历史命令里往回搜。再按一次找更早的一条 |
| !! | 重复上一条命令 |

history 列出用过的命令。!编号 再执行其中一条。

## 4.7 跑 case 时怎么停

先分清这台终端里的前台，和已经放到后台、或者在另一台终端里的进程。

前台的 case，直接 Ctrl+C。这是中断信号，仿真进程可以自己退出，波形和 log 比较容易写完。

已经用 & 放到后台的，先 jobs 看编号，再按编号停。%1 就是 jobs 里的 1 号。

```
jobs
kill %1
```

进程不在这台终端里时，按命令行找到进程号。-a 把完整命令打出来，避免只看一个短名字看错人。

```
pgrep -af simv
ps -ef | grep simvkill 进程号
```

ps -ef 里，第二列是进程号。确认用户和命令行都是自己的这次仿真，再 kill。不带信号名时，kill 发的是终止信号，进程还能做收尾。等几秒再查一次。还在，才用 kill -9。-9 不能被进程接住，fsdb 可能停在半截。

```
kill -9 进程号
pgrep -af simv
```

![](MISC_AI_assets/image-0024.png)

图5 用 pgrep -af 按完整命令行确认进程。编号就是后面 kill 要用的进程号；同名的 grep、pgrep 自己那一行不要杀。

按名字停用 pkill。先用同样的关键字跑 pgrep，看到的每一行都会被 pkill 停掉。关键字写成这次 case 独有的一段，不要写成 sim、vcs 这种会命中别人任务的词。

```
pgrep -af my_case_name
pkill -f my_case_name
```

```
nohup ./simv > run.log 2>&1 &
```

脚本里再去启动 simv 时，Ctrl+C 有时只停了脚本，simv 还在。停完再用 pgrep -af simv 看一眼。

关终端或断开远程登录时，这台终端启动的进程会收到挂断信号，case 会跟着停。要留它继续跑，启动时加 nohup，并把输出写进文件。nohup 只保证关终端不停，不保证以后 kill 不停。

给一次运行加时间上限，用 timeout。到点它会先发终止信号。

```
timeout 2h ./simv > run.log 2>&1
```

case 看起来卡住时，先 top 或 free -h 看是不是 CPU、内存顶满了，再用 df -h 看磁盘是不是写满。磁盘满了，log 和 fsdb 都会停在半截。

## 4.8 切割波形

整份 fsdb 太大，或者只需要某一段时间、某一层模块时，用 fsdbextract 切出一份小的，不必重跑。时间要带单位。-s 是层次，-level 0 表示这一层和它下面的全部。-o 是新文件，不要写成和源文件同一个名字。

```
fsdbextract source.fsdb -bt 10us -et 20us -s /top/u_dut -level 0 -o part.fsdb
```

只要看几根信号在一段时间内的跳变、暂时不开 Verdi，用 fsdbreport 打成文本。-of h 是十六进制。

```
fsdbreport source.fsdb -bt 1000ns -et 1100ns -s /top/u_dut/state -of h -o state.txt
```

切之前先看磁盘。du 看这一个文件有多大，df 看目标目录还剩多少空间。

```
du -sh source.fsdb
df -h .
```

![](MISC_AI_assets/image-0025.png)

图6 切波形前先看源文件和磁盘空间，切完再用 du 对比新旧文件。-o 不要写成源文件的名字。图中的时间窗口只是示例，实际按 log 里的失败时间来定，单位以本机仿真 timescale 为准。

较新的 Verdi 里，同一类操作也可以走 waveutils，工具名是 extract。选项和 fsdbextract 不完全一样，常见写法是 --tool=extract，层次用 -scope 而不是 -s。具体以本机 waveutils --help 为准。

两份 fsdb 要在 Verdi 里一起看时，用 File 里的 Virtual File：同名信号要合成一条用 stitch，层次不同、只是放在一起看用 split。

大 fsdb 拷到本机或另一台机器，用 rsync -avP source.fsdb user@host:路径/ 或 scp。rsync 可以断点续传，中途断了再跑一次即可。

## 4.9 环境变量和权限

环境变量是给后续命令用的字符串，例如工具安装路径、license 路径。当前终端里用 export 设置。关掉终端就没了。要每次登录都有，再写进 shell 的启动文件。

```
echo $PATH
export PATH=/opt/tool/bin:$PATHwhich verdisource ~/.bashrc
```

echo 打印变量的值。which 告诉你实际会执行哪一个程序，路径不对时先看它。source 让当前终端立刻读入启动文件，不用重新登录。

脚本写完不能跑，多半是没有执行权限：

```
chmod +x run.sh
./run.sh
```

./ 表示当前目录。只写 run.sh，系统会去 PATH 里找，找不到当前目录里的脚本。

## 4.10 速查

| 要做的事 | 命令 |
| --- | --- |
| 我在哪，这里有什么 | pwd ， ls -lt 或 ls -lth |
| 真实绝对路径 | realpath 文件 |
| 只要文件名或所在目录 | basename ， dirname |
| 进入目录 | cd 目录 |
| 看长 log，跟上新输出 | less 文件 ， tail -f 文件 ， less +F 文件 |
| 在 log 里搜字 | grep -n "关键字" 文件 |
| 同时搜 ERROR 和 FATAL | grep -n -E "UVM\_ERROR|UVM\_FATAL" 文件 |
| 按名字找文件 | find . -name "\*.log" |
| 在目录里的 log 中搜 | grep -r --include='\*.log' "关键字" . |
| 建空文件，建软链接 | touch 文件 ， ln -s 目标 链接名 |
| 复制、改名、删除 | cp ， mv ， rm |
| 一边跑一边记 log | 命令 2>&1 | tee run.log |
| 前台停掉 | Ctrl+C |
| 后台或另一台终端里的仿真 | pgrep -af 关键字 ，然后 kill 进程号 |
| 还不退出 | kill -9 进程号 |
| 关终端后还要继续跑 | nohup 命令 > 文件 2>&1 & 或 tmux / screen |
| 给仿真加时间上限 | timeout 2h 命令 |
| 按时间切 fsdb | fsdbextract，带 -bt -et -s -level 0 -o |
| 看波形文件多大 | du -sh 文件 ， df -h . |
| 命令找不到 | which 命令名 ， echo $PATH |
| Windows 过来的脚本 | dos2unix 脚本 |

## 4.11 总结

今天简单更新一下Linux系统里terminal命令，万事开头难，打好基础，我们再由浅入深，深度了解SoC验证的流程及方法，谢谢阅读！

---

# 5. 让 Vim 的 gf 更聪明

> 来源：https://mp.weixin.qq.com/s/U9zqVD7HAFFvIDLvecD5ZQ
> 作者：摸鱼执行者
> update 2026/12/26 10 : 42

## 5.1 一键跳转带 `${VAR}` 的源码路径

在芯片验证环境里，我们经常会在 `filelist`、`Makefile` 或脚本配置中看到这类路径：

```
${DESIGN_HOME}/${RTL_DIR}/top.sv
${TEST_HOME}/${COMMON_DIR}/dut_wrapper.sv
```

这些路径本身没有问题。`${VAR}` 是常见的环境变量写法，在验证环境中非常自然。

但问题出现在 Vim 的 `gf` 跳转上。

当你把光标放在：

```
${DESIGN_HOME}/${RTL_DIR}/top.sv
```

然后按下 `gf`，希望 Vim 直接跳到对应源码文件时，Vim 可能会提示找不到文件，或者只识别到路径的一部分。

原因是：Vim 默认并不会把 `{` 和 `}` 当成文件名的一部分。 因此它在解析 `${DESIGN_HOME}` 这类路径时，可能会在花括号附近截断，导致 `gf` 无法识别完整路径。

## 5.2 解决方法

在你的 `.vimrc` 中加入一行配置：

```
set isfname+={,}
```

这行配置会把 `{` 和 `}` 加入 Vim 的“文件名字符集”中。

这样一来，Vim 在执行 `gf` 时，就能把下面这种路径作为一个整体识别：

```
${DESIGN_HOME}/${RTL_DIR}/top.sv
```

## 5.3 原理说明

Vim 的 `isfname` 选项用于定义：哪些字符可以被视为文件名的一部分。

默认情况下，`$` 通常可以被识别，但 `{` 和 `}` 不一定会被识别。 所以 `${VAR}` 这种写法在 shell、Makefile、filelist 中是合法路径表达，但在 Vim 的 `gf` 解析逻辑里，可能会被拆断。

通过：

```
set isfname+={,}
```

我们把 `{` 和 `}` 补进文件名字符集合中，`gf` 就能正确读取完整路径。

## 5.4 效果对比

配置前，`gf` 可能无法正确识别：

```
${DESIGN_HOME}/${RTL_DIR}/top.sv
```

配置后，Vim 可以把完整路径作为跳转目标：

```
${DESIGN_HOME}/${RTL_DIR}/top.sv
```

然后直接打开对应源码文件。

## 5.5 适用场景

这条配置尤其适合芯片验证环境，例如：

```
${PROJ_HOME}/rtl/top.sv
${DESIGN_HOME}/${IP_NAME}/src/core.sv
${TEST_HOME}/${COMMON_DIR}/dut_wrapper.sv
```

常见使用位置包括：

- `filelist.f`
- `Makefile`
- `run.f`
- `vcs` / `verdi` / `xrun` 相关脚本
- 自定义编译脚本或仿真脚本

## 5.6 更推荐的写法：只在相关文件类型中启用

如果你不希望全局修改 Vim 的文件名识别规则，也可以只针对验证环境常见文件启用：

```
autocmd BufRead,BufNewFile *.f,*.flist,Makefile,makefile setlocal isfname+={,}
```

这样只有在打开 `filelist` 或 `Makefile` 这类文件时，Vim 才会增强 `gf` 的路径识别能力。

## 5.7 总结

`gf` 是 Vim 中非常实用的源码跳转命令，但在芯片验证场景下，路径经常包含 `${VAR}` 形式的环境变量，默认规则并不总是够用。

只需要补一行配置：

```
set isfname+={,}
```

就能让 Vim 更好地识别验证环境中的源码路径。

这是一个很小的改动，但对日常浏览 `filelist`、追源码、查路径非常有帮助。
