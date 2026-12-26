<!-- toc-start -->

# 目录

[1. AMBA 5 CHI 一致性互联规范·学习笔记](#1-amba-5-chi-一致性互联规范学习笔记)  
　　[1.1 引言（Introduction）](#11-引言introduction)  
　　　　[1.1.1 架构总览（Architecture overview）](#111-架构总览architecture-overview)  
　　　　[1.1.2 拓扑（Topology）](#112-拓扑topology)  
　　　　[1.1.3 术语（Terminology）](#113-术语terminology)  
　　　　[1.1.4 事务分类（Transaction classification）](#114-事务分类transaction-classification)  
　　　　[1.1.5 一致性总览（Coherence overview）](#115-一致性总览coherence-overview)  
　　　　[1.1.6 组件命名（Component naming）](#116-组件命名component-naming)  
　　　　[1.1.7 读数据来源（Read data source）](#117-读数据来源read-data-source)  
　　[1.2 事务（Transactions）](#12-事务transactions)  
　　　　[1.2.1 六条通道（Channels overview）](#121-六条通道channels-overview)  
　　　　[1.2.2 关键字段（Channel fields）](#122-关键字段channel-fields)  
　　　　[1.2.3 事务结构（Transaction structure）](#123-事务结构transaction-structure)  
　　　　[1.2.4 事务 ID 字段（Transaction identifier fields）](#124-事务-id-字段transaction-identifier-fields)  
　　　　[1.2.5 顺序（Ordering）](#125-顺序ordering)  
　　　　[1.2.6 请求重试（Request Retry）](#126-请求重试request-retry)  
　　[1.3 网络层（Network Layer）](#13-网络层network-layer)  
　　　　[1.3.1 系统地址映射（System address map）](#131-系统地址映射system-address-map)  
　　　　[1.3.2 节点 ID（Node ID）](#132-节点-idnode-id)  
　　　　[1.3.3 目标 ID 如何确定（Target ID determination）](#133-目标-id-如何确定target-id-determination)  
　　　　[1.3.4 网络层流程示例](#134-网络层流程示例)  
　　[1.4 一致性协议（Coherence Protocol）](#14-一致性协议coherence-protocol)  
　　　　[1.4.1 七态缓存模型（Cache line states）](#141-七态缓存模型cache-line-states)  
　　　　[1.4.2 请求类型（Request types）](#142-请求类型request-types)  
　　　　[1.4.3 监听类型（Snoop request types）](#143-监听类型snoop-request-types)  
　　　　[1.4.4 请求 → 监听的映射](#144-请求-监听的映射)  
　　　　[1.4.5 响应类型（Response types）](#145-响应类型response-types)  
　　　　[1.4.6 监听过滤器与目录](#146-监听过滤器与目录)  
　　[1.5 互联协议流（Interconnect Protocol Flows）](#15-互联协议流interconnect-protocol-flows)  
　　　　[1.5.1 读事务流（Read transaction flows）](#151-读事务流read-transaction-flows)  
　　　　[1.5.2 / 5.3 无数据 / 写事务流（要点）](#152-53-无数据-写事务流要点)  
　　　　[1.5.3 危险处理（Hazard handling）](#153-危险处理hazard-handling)  
　　[1.6 独占访问（Exclusive Accesses）](#16-独占访问exclusive-accesses)  
　　　　[1.6.1 原理](#161-原理)  
　　　　[1.6.2 监视器](#162-监视器)  
　　　　[1.6.3 独占事务](#163-独占事务)  
　　[1.7 缓存 Stashing（Cache Stashing）](#17-缓存-stashingcache-stashing)  
　　　　[1.7.1 两种形式](#171-两种形式)  
　　　　[1.7.2 Data Pull（数据拉取）](#172-data-pull数据拉取)  
　　　　[1.7.3 各节点职责（要点）](#173-各节点职责要点)  
　　[1.8 DVM 操作（DVM Operations）](#18-dvm-操作dvm-operations)  
　　　　[1.8.1 事务流](#181-事务流)  
　　　　[1.8.2 操作类型](#182-操作类型)  
　　[1.9 错误处理（Error Handling）](#19-错误处理error-handling)  
　　　　[1.9.1 两类错误](#191-两类错误)  
　　　　[1.9.2 RespErr 编码](#192-resperr-编码)  
　　　　[1.9.3 错误与事务结构](#193-错误与事务结构)  
　　　　[1.9.4 / 9.6 Poison 与 DataCheck](#194-96-poison-与-datacheck)  
　　　　[1.9.5 / 9.9 接口奇偶校验 与 硬件/软件错误](#195-99-接口奇偶校验-与-硬件软件错误)  
　　[1.10 服务质量（Quality of Service）](#110-服务质量quality-of-service)  
　　　　[1.10.1 概述](#1101-概述)  
　　　　[1.10.2 优先级值](#1102-优先级值)  
　　　　[1.10.3 用更高 QoS 重发](#1103-用更高-qos-重发)  
　　[1.11 系统调试、跟踪与监控（System Debug, Trace, and Monitoring）](#111-系统调试跟踪与监控system-debug-trace-and-monitoring)  
　　　　[1.11.1 DataSource（数据来源指示）](#1111-datasource数据来源指示)  
　　　　[1.11.2 SLC replacement hint（系统级缓存替换提示）](#1112-slc-replacement-hint系统级缓存替换提示)  
　　　　[1.11.3 MPAM（内存系统资源分区与监控）](#1113-mpam内存系统资源分区与监控)  
　　　　[1.11.4 Completer Busy（完成方忙闲）](#1114-completer-busy完成方忙闲)  
　　　　[1.11.5 Trace Tag（跟踪标签）](#1115-trace-tag跟踪标签)  
　　[1.12 内存标记（Memory Tagging）](#112-内存标记memory-tagging)  
　　　　[1.12.1 原理](#1121-原理)  
　　　　[1.12.2 消息扩展](#1122-消息扩展)  
　　　　[1.12.3 标记一致性（Tag coherency）](#1123-标记一致性tag-coherency)  
　　[1.13 链路层（Link Layer）](#113-链路层link-layer)  
　　　　[1.13.1 / 13.2 链路（Link）](#1131-132-链路link)  
　　　　[1.13.2 微片（Flit）](#1132-微片flit)  
　　　　[1.13.3 通道（Channel）与通道依赖](#1133-通道channel与通道依赖)  
　　　　[1.13.4 端口（Port）](#1134-端口port)  
　　　　[1.13.5 扩展端口带宽](#1135-扩展端口带宽)  
　　[1.14 链路握手（Link Handshake）](#114-链路握手link-handshake)  
　　　　[1.14.1 时钟与初始化](#1141-时钟与初始化)  
　　　　[1.14.2 L-Credit 流控](#1142-l-credit-流控)  
　　　　[1.14.3 低功耗信令（三个层级）](#1143-低功耗信令三个层级)  
　　　　[1.14.4 收发状态机](#1144-收发状态机)  
　　[1.15 系统一致性接口（System Coherency Interface）](#115-系统一致性接口system-coherency-interface)  
　　　　[1.15.1 / 15.2 握手](#1151-152-握手)  
　　　　[1.15.2 四个协议状态](#1152-四个协议状态)  
　　[1.16 属性、参数与广播信号（Properties, Parameters, and Broadcast Signals）](#116-属性参数与广播信号properties-parameters-and-broadcast-signals)  
　　　　[1.16.1 接口属性与参数](#1161-接口属性与参数)  
　　　　[1.16.2 可选广播信号](#1162-可选广播信号)  
　　　　[1.16.3 原子事务支持](#1163-原子事务支持)  
　　[1.17 附录（Appendices）](#117-附录appendices)  
　　　　[1.17.1 附录 A：消息字段映射（Message Field Mappings）](#1171-附录-a消息字段映射message-field-mappings)  
　　　　[1.17.2 附录 B：通信节点对（Communicating Nodes）](#1172-附录-b通信节点对communicating-nodes)  
　　　　[1.17.3 自检小问题](#1173-自检小问题)  
　　　　[1.17.4 答案](#1174-答案)  
[2. CHI总线概述1：Cache的基本介绍](#2-chi总线概述1cache的基本介绍)  
　　　　[2.0.1 Cache 是什么](#201-cache-是什么)  
　　　　[2.0.2 Cache 写命中策略](#202-cache-写命中策略)  
　　　　[2.0.3 Cache 写未命中策略](#203-cache-写未命中策略)  
　　　　[2.0.4 Cache Line 介绍](#204-cache-line-介绍)  
　　　　[2.0.5 Cache 地址映射方法](#205-cache-地址映射方法)  
　　　　[2.0.6 Cache 替换策略](#206-cache-替换策略)  

<!-- toc-end -->

---

# 1. AMBA 5 CHI 一致性互联规范·学习笔记

> 来源：https://mp.weixin.qq.com/s/hlz8lhGszmJ3lHW3J6ZggA
> 作者：Hope
> update 2026/12/13 20 : 05
> **已截图**

![](CHI_AI_assets/image-0001.png)

📖 本篇导读

本文完整整理《AMBA 5 CHI 一致性互联规范·学习笔记》，覆盖第1章至第17章，共17个章节。先看这份地图，能帮你快速定位想读的内容：

• **第1章**：引言：三层架构（协议/网络/链路）、分组层次（事务/消息/分组/微片）、节点类型（RN/HN/SN/MN）、七态缓存模型、事务分类、DMT/DCT/DWT

• **第2章**：事务：六通道（REQ/WDAT/SRSP/CRSP/RDAT/SNP）、关键字段（Opcode/TxnID/SrcID/ExpCompAck）、事务结构、ID 字段（ReturnNID/FwdNID/DBID）、CompAck 顺序、请求重试

• **第3章**：网络层：SAM 系统地址映射、Node ID、目标 ID 确定（请求按地址/响应按 SrcID/监听无 TgtID）、互联重映射与重试

• **第4章**：一致性协议：七态缓存模型（I/UC/UCE/UD/UDP/SC/SD）、请求/监听/响应类型、请求→监听映射、响应 Resp 位直接编码终态、监听过滤器

• **第5章**：协议流：DMT/DCT/双份回传三条数据路径、读写/原子流、危险处理（Home 串行化、CompAck 竞态）

• **第6章**：独占访问：LP monitor + PoC monitor、独占事务、ExOK/Normal OK、MakeReadUnique

• **第7章**：Cache Stashing：写时顺带 stash、独立 stash 请求、Data Pull

• **第8章**：DVM 操作：Non-sync/Sync 流、MN 广播 SnpDVMOp、操作类型

• **第9章**：错误处理：DERR/NDERR、RespErr 编码、Poison/DataCheck

• **第10章**：QoS：4 位优先级值、用更高 QoS 升级重发

• **第11章**：调试/跟踪/监控：DataSource/SLC replacement hint/MPAM/CBusy/TraceTag

• **第12章**：Memory Tagging：MTE 机制、Tag/TU/TagOp 字段、标记一致性

• **第13章**：链路层：Link/Flit/Channel/Port、四通道、通道依赖（无死锁规则）

• **第14章**：链路握手：L-Credit 信用流控、FLITPEND 时钟门控、低功耗信令

• **第15章**：系统一致性接口：SYSCOREQ/SYSCOACK 四相握手、四状态

• **第16章**：属性/参数/广播信号：属性声明能力、BROADCAST\* 信号、原子事务支持

• **第17章**：附录：消息字段映射、通信节点对

—— 以下进入正文 ——

## 1.1 引言（Introduction）

本章是整份 CHI 规范的总纲：先说 CHI 是什么、相比 ACE 最大的结构变化在哪（**分层 + 分组交换 + Home Node 集中仲裁**），再铺开贯穿全书的术语、节点类型、事务分类和七态缓存模型。读完这一章，你会对 CHI 的骨架有一个全局认识。

◆ 核心观点：CHI（Coherent Hub Interface）是 AMBA 的下一代一致性互联规范，用「**协议层 / 网络层 / 链路层三层分层**」取代了 ACE 的「扁平通道总线」，并把一致性裁决集中到一个专门的 **Home Node（HN）** 上——这让它比 ACE 更可扩展、能从小系统一直铺到大系统。

### 1.1.1 架构总览（Architecture overview）

CHI 是为「从中小到超大规模、由多个组件组成的系统」设计的一致性互联规范，组件可以是处理器、处理器簇、GPU、内存控制器、IO 桥、PCIe 子系统等。它把功能分成**三层**：

|  |  |  |
| --- | --- | --- |
| 层 | 通信粒度 | 职责 |
| Protocol 协议层 | Transaction（事务） | 最上层：在协议节点生成/处理请求与响应，定义缓存状态迁移、每种请求的事务流、协议级流控 |
| Network 网络层 | Packet（分组） | 把协议消息打包成分组，加上源/目的节点 ID 用于路由 |
| Link 链路层 | Flit（微片） | 网络设备之间的流控，管理链路通道保证无死锁切换 |

◆ 大白话：ACE 是一张「扁平的总线」——所有信号都挂在同一条线上，谁发谁收靠 VALID/READY 握手；CHI 则是一套「分层的邮政系统」——协议层负责「写什么内容」（事务），网络层负责「装信封写地址」（分组+路由），链路层负责「一车一车地搬」（微片流控）。分层的好处是每一层可以独立优化、独立扩展。

**关键特性一览**（这些后面各章展开）：可扩展、分层独立、**分组通信**、一切事务由互联里的 Home Node 协调监听与内存访问、**64 字节缓存行粒度**、支持 MESI 和 MOESI 两种缓存模型、支持监听过滤器/目录、原子操作与独占访问、数据搬移与放置（Stash）、DVM、请求重试、端到端 QoS、MTE、TrustZone、错误报告与数据投毒、电源感知。

### 1.1.2 拓扑（Topology）

![](CHI_AI_assets/image-0002.png)

图 1-1　示例互联拓扑（Example interconnect topologies）

CHI 基本**拓扑无关**，但有几种典型拓扑按需选择：

• **Crossbar（交叉开关）**：结构简单、天然有序、低延迟，适合节点少、线数还扛得住的场景；

• **Ring（环）**：布线效率与延迟的折中，延迟随环节点数线性增长，适合中型互联；

• **Mesh（网格）**：带宽最大但线数最多，模块化强，加行列即可扩展，适合大规模互联。

### 1.1.3 术语（Terminology）

CHI 的几个基础术语（分组层次最核心）：

|  |  |
| --- | --- |
| 术语 | 含义 |
| Transaction | 完成一次操作（读或写内存） |
| Message | 协议层交换单位，如 Request / Data response / Snoop request |
| Packet | 互联上端到端的传输单位，一条 Message 可能由 1~4 个 Packet 组成，每个 Packet 自带源/目的 ID 可独立路由 |
| Flit | 最小流控单位，一个 Packet 由一个或多个 Flit 组成（CHI 里 Packet = 单 Flit） |
| Phit | 物理层传输单位（CHI 里 Flit = 单 Phit） |

**三个「点」：**

• **PoS（Point of Serialization）**：互联内决定不同请求之间顺序的点；

• **PoC（Point of Coherence）**：保证所有能访问内存的代理都看到同一份副本的点，典型是 HN-F；

• **PoP（Point of Persistence）**：断电后写入仍能保存并恢复的点（若有，位于 PoC 之后）。

**节点与角色：**

|  |  |
| --- | --- |
| 术语 | 含义 |
| Requester / Master | 主动发起事务的代理（最上游） |
| Completer / Slave / Endpoint | 接收并完成事务的代理（最下游） |
| Protocol Credit / L-Credit | 协议层/链路层的「可接受」信用（流控凭据） |
| RN / HN / SN / MN | 请求节点 / 主节点 / 从节点 / 杂项节点（见 1.6） |
| Write-Invalidate 协议 | 写共享行前先失效所有共享副本（**CHI 就是写失效协议**） |

### 1.1.4 事务分类（Transaction classification）

CHI 的事务类型远多于 ACE，分七大类（**记住类别和命名规律即可，逐条编码见第 2 章速查**）：

|  |  |
| --- | --- |
| 类别 | 代表事务 |
| Read 读 | ReadNoSnp / ReadOnce / ReadClean / ReadNotSharedDirty / ReadShared / ReadUnique / ReadPreferUnique / MakeReadUnique 等 |
| Dataless 无数据 | CleanUnique / MakeUnique / Evict / Stash\* / CleanShared / CleanInvalid / MakeInvalid 等 |
| Write 写 | WriteNoSnpPtl/Full/Zero / WriteUniquePtl/Full / WriteBackPtl/Full / WriteCleanFull / WriteEvictFull 等 |
| Combined Write 组合写 | Write\*CleanSh / Write\*CleanInv 等（写 + 缓存维护一步完成） |
| Atomic 原子 | AtomicStore / AtomicLoad / AtomicSwap / AtomicCompare |
| Other 其它 | DVMOp / PrefetchTgt / PCrdReturn |
| Snoop 监听 | SnpOnce / SnpClean / SnpShared / SnpUnique / SnpPreferUnique / SnpMakeInvalid / SnpQuery / SnpDVMOp 等 |

**命名规律**：`Ptl` = 部分缓存行、`Full` = 整行、`Zero` = 全零写、`Fwd` = 转发（数据直接给请求方）、`*` = 一组事务的统称、`Sep` = 独立响应版本。这套后缀贯穿全书。

### 1.1.5 一致性总览（Coherence overview）

![](CHI_AI_assets/image-0003.png)

图 1-2　示例一致性模型（Example coherency model）

硬件一致性让组件共享内存而**无需软件缓存维护**。与 ACE 相同的铁律：**发生 store 时只能存在一份副本**；store 之后其它主方再各自取新副本。CHI 所有一致性以 **64 字节缓存行**为粒度，主内存不必时刻最新（只要在最后一个缓存副本消失前更新过即可）。

1.5.1 七态缓存模型（Cache state model）

![](CHI_AI_assets/image-0004.png)

图 1-3　缓存状态模型（Cache state model）

CHI 在 ACE 的「有效/唯一/干净」三维之上，**又加了一维「Full/Partial/Empty」**，于是从五态扩到七态：

|  |  |  |
| --- | --- | --- |
| 状态 | 缩写 | 含义 |
| Invalid | I | 不在缓存 |
| UniqueClean | UC | 独家 + 干净 + **整行** |
| UniqueDirty | UD | 独家 + 脏 + **整行** |
| SharedClean | SC | 共享 + 干净 + **整行** |
| SharedDirty | SD | 共享 + 脏 + **整行** |
| UniqueCleanEmpty | UCE | 独家 + 干净 + **空行**（0 字节有效） |
| UniqueDirtyPartial | UDP | 独家 + 脏 + **部分行**（部分字节有效） |

◆ 大白话：ACE 只有五态，因为 ACE 的缓存行要么整行有效、要么整行无效。CHI 的缓存行可以「**部分有效**」甚至「**空行**」，所以把 Unique 又细分出 UCE（空）和 UDP（部分脏）——这一维是为了支持更细粒度的数据搬移（比如 Stash、部分行写）而加的，也是 CHI 比 ACE 更精细的地方。凡名字不带 Partial/Empty 的状态默认是 Full（整行）。

### 1.1.6 组件命名（Component naming）

![](CHI_AI_assets/image-0005.png)

图 1-4　协议节点示例（Protocol node examples）

组件按协议节点类型分类（`-F` = 完全一致，`-D` = 带 DVM 的 IO，`-I` = 非一致 IO）：

|  |  |  |
| --- | --- | --- |
| 节点 | 分类 | 职责 |
| **RN** （Request Node） | RN-F | 带硬件一致性缓存的完全一致请求节点，能发所有事务、支持所有监听 |
|  | RN-D | 无一致性缓存、收 DVM 事务的 IO 一致节点 |
|  | RN-I | 无一致性缓存、不收 DVM、不需监听功能 |
| **HN** （Home Node） | HN-F | **完全一致主节点** ：含 PoC，负责监听相关 RN-F、汇总监听响应、给请求方回单一响应；是 PoS；可含目录/监听过滤器 |
|  | HN-I | 非一致主节点：处理 IO 子系统的有限事务子集，是 IO 请求的 PoS |
| **MN** （Misc Node） | - | 接收 DVM 事务、完成动作、回响应 |
| **SN** （Slave Node） | SN-F | 用于 Normal 内存的从节点 |
|  | SN-I | 用于外设或 Normal 内存的从节点 |

◆ 大白话：这是 CHI 相对 ACE 最本质的变化——**ACE 的「互联」是一大坨透明黑盒**，监听、仲裁、内存访问全搅在一起；CHI 把一致性裁决**集中到一个明确的 Home Node（HN-F）**上。请求节点 RN 只负责发事务，HN 负责「这个地址谁还有副本、要不要监听、数据从哪来」，从节点 SN 负责真正读写内存。职责分离后，HN 可以加目录/监听过滤器来大规模扩展。

### 1.1.7 读数据来源（Read data source）

![](CHI_AI_assets/image-0006.png)

图 1-5　读请求的可能数据来源（Possible Data providers for a Read request）

CHI 里一次 Read 的数据可能来自三处：**互联内的缓存、从节点 SN、对等 RN-F**。为省跳数、降带宽，CHI 定义了三种「直通」优化：

|  |  |
| --- | --- |
| 缩写 | 含义 |
| DMT（Direct Memory Transfer） | 从节点 SN 直接把数据发给请求方，绕过 HN |
| DCT（Direct Cache Transfer） | 对等 RN-F 直接把数据发给请求方（同时要通知 HN，有时还要给 HN 一份） |
| DWT（Direct Write-data Transfer） | 请求方直接把写数据发给从节点 |

◆ 记忆要点：CHI 的三根支柱——**① 三层分层**（协议/网络/链路，粒度从事务到分组到微片）；**② Home Node 集中式一致性**（HN-F 是 PoC/PoS，RN 发、HN 仲裁、SN 存取）；**③ 七态缓存模型**（在 ACE 五态上加 UCE/UDP 支持部分/空行）。再加一个「分组交换」的通信范式，就是 CHI 区别于 ACE 的全部骨架。后面第 2 章讲事务字段、第 3~5 章讲网络层与一致性协议与协议流（机制重点）、第 13~14 章讲链路层。

## 1.2 事务（Transactions）

本章是 CHI 的「通道 + 字段 + 事务结构」速查：节点之间怎么通信（**六条通道**）、分组里有哪些关键字段、一笔事务由哪些分组构成，以及顺序和重试机制。协议细节类内容，压缩成表。

◆ 核心观点：CHI 用「**六条通道 + 分组化字段 + CompAck 完成确认**」取代 ACE 的「五条通道 + RACK/WACK」。字段里 **Opcode 决定事务类型**，**TxnID/SrcID/TgtID 负责识别与路由**，**CompAck 负责事务顺序**——这三样是理解全部事务流的地基。

### 1.2.1 六条通道（Channels overview）

CHI 节点之间用**通道**通信（在 RN/SN 端映射到不同的物理收发通道）：

|  |  |  |  |
| --- | --- | --- | --- |
| 通道 | RN 端 | SN 端 | 用途 |
| REQ | TXREQ（出） | RXREQ（入） | 请求 |
| WDAT | TXDAT（出） | RXDAT（入） | 写数据 / 原子数据 / 监听数据 / 转发数据 |
| SRSP | TXRSP（出） | - | 监听响应、完成确认（CompAck） |
| CRSP | RXRSP（入） | TXRSP（出） | 完成方（Completer）的响应 |
| RDAT | RXDAT（入） | TXDAT（出） | 读数据 / 原子数据 |
| SNP | RXSNP（入） | - | 被监听的请求 |

◆ 大白话：ACE 是 5 条通道（AR/AW/W/B/R），CHI 换成 6 条**双向分组通道**。关键区别：CHI 多了专门的 **SNP（监听）通道**，且把「响应」细分成 SRSP（被监听方回）和 CRSP（完成方回）两条。因为 CHI 是分组交换、不是总线，所以每条通道本质是一条独立的分组流。

### 1.2.2 关键字段（Channel fields）

四类分组各有字段，但**决定事务结构的是少数几个**（表里标 `✓` 的会影响结构）：

|  |  |  |
| --- | --- | --- |
| 字段 | 位置 | 作用 |
| **Opcode** | REQ / SNP | **事务类型** ——最核心字段，决定整个事务结构 |
| TxnID | 各分组 | 事务 ID，把同一事务的所有分组关联起来（12 位，每请求方最多 1024 个 outstanding） |
| SrcID / TgtID | 各分组 | 源 / 目的节点 ID，用于路由 |
| Addr | REQ / SNP | 访问的内存地址 |
| Size | REQ | 数据大小，决定数据分组个数 |
| MemAttr | REQ | 内存属性（Cacheable/Device 等） |
| SnpAttr | REQ | 监听属性（如 LikelyShared 提示） |
| Order | REQ | 顺序要求（相对同一代理的其它请求） |
| AllowRetry | REQ | 是否允许目标回 Retry（重试） |
| ExpCompAck | REQ | 事务是否包含 CompAck（完成确认） |
| DoDWT | REQ | 是否支持直接写数据传递（DWT） |
| Excl | REQ | 是否独占访问 |

其余字段（QoS、Endian、MPAM、TraceTag、TagOp、RSVDC 等）是附加属性，不影响结构。

### 1.2.3 事务结构（Transaction structure）

一笔事务由「请求 → 可能的监听 → 数据/响应 → 完成确认」几个分组构成。以带 **DMT（直接内存传递）** 的可监听读为例：

1. RN-F 在 REQ 发可监听读（ReadClean/ReadNotSharedDirty/ReadShared/ReadUnique/ReadPreferUnique/MakeReadUnique）；

2. 互联（ICN）经 REQ 给 SN 发 ReadNoSnp；

3. SN 作为完成方，用 **CompData**（数据+响应合一）直接经 RDAT 把数据发给请求方（数据可多拍）；

4. 因 ExpCompAck=1，请求方用 **CompAck** 经 SRSP 回「事务完成」。

**DMT 限制**：请求方只能在所有可能用该 TxnID 的响应都回来后才能复用 TxnID；Home 只有在确定「无需发监听、或监听响应无脏数据、或转发监听不会把数据转给请求方」时才能发 DMT。

### 1.2.4 事务 ID 字段（Transaction identifier fields）

CHI 的 ID 体系比 ACE 丰富，专门支撑 DMT/DCT 等「数据直通」优化：

|  |  |
| --- | --- |
| 字段 | 作用 |
| TxnID | 请求方给事务编的号（12 位，唯一） |
| ReturnNID / ReturnTxnID | Home→SN 请求里带上，告诉 SN「数据响应发到哪、用什么 TxnID」（直通给请求方，或回给 Home） |
| FwdNID / FwdTxnID | Home→RN 的转发监听（Snp\*Fwd）里带上，告诉被监听方「转发数据发到原请求方」 |
| DBID | **完成方自己编的号** ，用它索引自己的请求结构（省得用 TxnID+SrcID 查表） |
| HomeNID | CompData 里带上，告诉请求方 CompAck 该发给哪个 Home |
| DataID / CCID | 标识事务内的各数据分组（CCID = 关键块偏移） |

◆ 大白话：DMT/DCT 的本质是「**数据不经过 Home 中转，直接从数据源飞到请求方**」。要做到这点，Home 必须提前把「数据该发谁、用什么事务号」告诉数据源——这就是 ReturnNID/ReturnTxnID 和 FwdNID/FwdTxnID 存在的意义。DBID 则让完成方用自己的内部编号，少一次查表。

### 1.2.5 顺序（Ordering）

**多副本原子性（Multi-copy atomicity）**：CHI 要求所有写请求都是多副本原子的——① 对同地址的所有写被串行化（所有请求方按相同顺序观察）；② 某地址的读不会返回某次写的值，直到所有请求方都观察到了那次写。

**完成响应与顺序**：不同响应提供不同的「可观察性」保证：

• 对 Cacheable 位置的读/写/原子事务，**CompData / DataSepResp / Comp** 响应保证「该事务对同地址的后续事务可观察」；

• 对 Device 位置，响应保证「对同端点地址范围的后续事务可观察」（范围大小实现定义）。

**完成确认（CompAck）**——这是 CHI 的顺序关键机制：

• 请求方设置 ExpCompAck=1 表示该事务会带 CompAck；

• **RN-F 收到 Comp 后、发 CompAck 之前，保证不会收到同地址的监听**；

• **HN-F 发 Comp 后、收到 CompAck 之前，不会再给同一 RN-F 发同地址的监听**（CopyBack 事务里 WriteData 充当隐式 CompAck）。

◆ 大白话：CompAck 就是 CHI 版的 RACK/WACK，但更精准——它是「请求方 ↔ Home」之间的一个握手：请求方喊「我收到响应了」（CompAck），Home 才敢发下一个同地址的监听。这保证了「响应」和「监听」到达请求方的顺序与 Home 发出的顺序一致，从而保证同地址事务被正确观察。

### 1.2.6 请求重试（Request Retry）

除 PCrdReturn 和 PrefetchTgt 外，**所有事务类型开头都可以有一个 Retry 序列**。请求方设 AllowRetry 允许目标回 Retry；目标用 RetryAck 确认。重试后的事务**不要求用同一个 TxnID**。

◆ 记忆要点：这一章记三张表就够——**六通道**（REQ/WDAT/SRSP/CRSP/RDAT/SNP）、**三关键字段**（Opcode 定类型、TxnID/SrcID/TgtID 定身份与路由、ExpCompAck 定顺序）、**CompAck 握手**（请求方收响应→发 CompAck→Home 才发下个监听）。其余字段编码是查表活，用到再翻。

## 1.3 网络层（Network Layer）

本章讲 CHI 的**网络层**——它只回答一个问题：**「这个分组该发到哪个节点？」**。靠的是系统地址映射（SAM）和节点 ID 两样东西。这是三层架构里的「装信封写地址」层。

◆ 核心观点：CHI 的路由核心是 **SAM（System Address Map）**——每个请求方（RN/HN）都有一张「地址 → 目标节点 ID」的表，发请求时查表得到 TgtID。请求靠地址路由到 HN，响应靠 SrcID/ReturnNID/FwdNID 路由回去，监听则**没有 TgtID**（Home 自己知道该监听谁）。

### 1.3.1 系统地址映射（System address map）

每个 Requester（RN 和 HN）都必须有一张 **SAM**，用来确定请求的目标 ID。SAM 最简单的形式就是「所有出站请求都指向一个固定节点」。SAM 必须**完整译码整个地址空间**，译码不到任何物理组件的地址建议送到一个能回错误的代理。SAM 的格式和结构是**实现定义**的（规范不管）。

### 1.3.2 节点 ID（Node ID）

• 互联上每个连到端口的组件分配一个 **Node ID**，标识分组的源和目的；

• 一个端口可分配多个 Node ID，但一个 Node ID 值只能给一个端口；

• NodeID 位宽**可变（7~11 位）**，一次实现固定一个值，且所有 NodeID 字段必须一致。

### 1.3.3 目标 ID 如何确定（Target ID determination）

**请求消息的 TgtID**：由 SAM 逻辑确定（SAM 可以在 RN 里，也可以在互联里——互联可以**重映射** RN 给的 TgtID）：

• 除 PCrdReturn 外：

• DVMOp → 按 Opcode 确定目标；

• 其它请求 → **地址 → 节点 ID 映射**（PrefetchTgt 用单独一张映射表，且总是指向 SN；其它请求指向 HN）；

• 用了预分配信用（credit）的请求 → 目标取自原请求 RetryAck 的 SrcID、或原请求的 TgtID；

• PCrdReturn → 目标必须匹配先前 PCrdGrant 的 SrcID。

**响应消息的 TgtID**：取自「触发该响应的那条消息」里的 SrcID / HomeNID / ReturnNID / FwdNID（例如 DataSepResp 用 ReturnNID，CompData 用 SrcID 或 ReturnNID，CompAck 用 Comp 的 SrcID 等）。

**监听请求没有 TgtID**——协议不定义监听如何寻址，这是**实现定义**的（Home 通过目录/监听过滤器决定监听哪个 RN）。

### 1.3.4 网络层流程示例

![](CHI_AI_assets/image-0007.png)

图 3-1　无重映射的目标 ID 分配（Target ID assignment without remapping）

![](CHI_AI_assets/image-0008.png)

图 3-2　带重映射的目标 ID 分配（Target ID assignment with remapping logic）

![](CHI_AI_assets/image-0009.png)

图 3-3　TgtID 重映射与重试请求（Remapping of TgtID and retried request）

**简单流程**：RN0 用内部 SAM 查得 TgtID=HN0 发请求 → HN0 再查自己的 SAM 决定目标 SN0 → SN0 回数据（数据响应的 TgtID 来自请求的 ReturnNID）→ RN0 收数据 → 若需要，RN0 用 HomeNID 定位 HN0 发 CompAck 完成事务。

**带互联重映射**：互联把 RN0 给的 TgtID=HN0 重映射成 HN1（其余分组的 TgtID 确定方式与简单流程相同）。

**带重试**：请求被 RetryAck + PCrdGrant 拒绝 → RN0 收到两者后重发（重发请求的 TgtID = RetryAck 的 SrcID 或原请求 TgtID，且**要再过一遍重映射逻辑**）。

◆ 大白话：网络层干的事和「邮政路由」一样——SAM 是「地址簿」（哪条街归哪个邮局），Node ID 是「邮局编号」。发信（请求）时查地址簿填收件人（TgtID），回信（响应）时按来信的寄件人地址（SrcID）或「请回寄到」（ReturnNID）填收件人。监听比较特殊——它是 Home 主动发出的，Home 自己心里有本「谁家可能有这封信的副本」的账（目录/监听过滤器），所以监听分组不需要写地址。

◆ 记忆要点：三句——**请求按地址（SAM）路由到 HN，响应按 SrcID/ReturnNID/FwdNID 路由回去，监听无 TgtID 由 Home 决定**。SAM 是网络层的灵魂，地址映射可以放 RN 也可以放互联（互联可重映射）。

## 1.4 一致性协议（Coherence Protocol）

本章是 CHI 的「一致性心脏」：**七态缓存模型**、请求/监听/响应三类消息的语义，以及它们之间的映射关系。相比 ACE 的五态，CHI 的机制核心是「**七态 + 转发监听 + 响应位直接编码终态**」——更精细，也更复杂。

◆ 核心观点：CHI 一致性协议的三个支柱——① **七态缓存模型**（在 ACE 五态上加了 UCE/UDP，支持「无数据的独占所有权」）；② **丰富的监听集**（每种监听都规定「必须把缓存行变成什么状态」，还有 Fwd 转发变体）；③ **响应 Resp 位直接编码请求方的最终缓存状态**（UC/SC/UD\_PD/SD\_PD），比 ACE 的 IsShared/PassDirty 更直白。

### 1.4.1 七态缓存模型（Cache line states）

CHI 的缓存状态（每个状态都定义了「收到要求数据的监听时怎么回应」）：

|  |  |  |  |
| --- | --- | --- | --- |
| 状态 | 含义 | 能否直接改 | 监听要数据时 |
| I | 不在缓存 | - | - |
| UC | 独家 + 干净 + 整行 | ✅ 无需通知 | 可回给 Home / 可转发给请求方 |
| UCE | 独家 + 干净 + **空行**（0 字节有效） | ✅ 无需通知 | **不许** 回数据、不许转发 |
| UD | 独家 + 脏 + 整行 | ✅ 无需通知 | **必须** 回给 Home / 可转发 |
| UDP | 独家 + 脏 + **部分行** | ✅ 无需通知 | **必须** 回 Home、**不许**转发（要合并） |
| SC | 共享 + 干净 | ❌ 先失效别人、拿独家 | 不强制回；转发时给请求方 |
| SD | 共享 + 脏 | ❌ 先失效别人、拿独家 | 必须回给 Home / 可转发 |

**相比 ACE 的两处升级：**

• **UCE（空行）**：拿到「无数据的独家所有权」——请求方在写之前先占坑（省带宽），此时没有一字节有效；

• **UDP（部分脏行）**：改了部分字节的独家行，驱逐时要和下一级缓存/内存的数据**合并**成完整行。

◆ 大白话：ACE 的缓存行只有「整行有效/整行无效」两种；CHI 允许「**空行**」和「**部分脏行**」。这是为了支持「写之前先拿独家权限、但先不取数据」的省带宽操作——请求方可能只写缓存行的一小部分，凭什么先把整行 64 字节都读进来？UCE/UDP 就是给这种「按需写」留的口子。可以只实现这七态的一个子集。

### 1.4.2 请求类型（Request types）

请求分五大类（事务语义，逐条字段见第 2 章）：

• **Read**：要数据响应，可能改变请求方和其它请求方的缓存状态；

• **Dataless**：无数据响应（CleanUnique/MakeUnique/Evict/Stash/CMO 等）；

• **Write / Combined Write**：数据从请求方流出（写 + 可选缓存维护一步完成）；

• **Atomic**：AtomicStore/Load/Swap/Compare，原子操作；

• **Other**：DVMOp / PrefetchTgt / PCrdReturn（无数据搬运）。

**缓存维护（CMO）五个事务**（对应 ACE 的 CleanShared/CleanInvalid/MakeInvalid + 持久化扩展）：

|  |  |
| --- | --- |
| 事务 | 完成响应保证 |
| CleanShared | 所有缓存副本变干净、脏副本写回内存 |
| CleanSharedPersist | 同上，但写到 **PoP（持久点）** 或最终目的地 |
| CleanSharedPersistSep | 同上，但拆成 Comp（到 PoC）+ Persist（到 PoP）两个响应 |
| CleanInvalid | 所有副本失效，脏副本写回内存 |
| MakeInvalid | 所有副本失效，脏副本**可丢弃** |

### 1.4.3 监听类型（Snoop request types）

监听由互联（响应请求、或内部缓存/监听过滤器维护）产生，作用于 RN-F 的缓存数据。关键分三类：

**读类监听（拿数据、尽量不改状态）：**

|  |  |
| --- | --- |
| 监听 | 要求 |
| SnpOnce | 拿最新副本，**尽量不改状态** |
| SnpClean | 拿干净副本，**不得留在 Unique** |
| SnpNotSharedDirty | 拿 SharedClean 副本，不得留 Unique |
| SnpShared | 拿 Shared 副本，不得留 Unique |
| SnpUnique | 拿 Unique 副本，**必须失效**（Must change to Invalid） |
| SnpPreferUnique | 拿 Unique，但被监听方是否配合取决于它是否在做独占序列 |

**失效类监听：**

|  |  |
| --- | --- |
| 监听 | 要求 |
| SnpCleanShared | 清掉脏副本（不得留 Dirty） |
| SnpCleanInvalid | 失效 + 取脏副本（**必须变 Invalid**） |
| SnpMakeInvalid | 失效 + **丢弃**脏副本（必须变 Invalid） |

**其它：** SnpStash\*/SnpUniqueStash/SnpMakeInvalidStash（建议被监听方去取副本）、SnpQuery（**探测状态、不改状态**）、SnpDVMOp（DVM 维护）。

**Fwd（转发）变体**：`Snp*Fwd` 是「数据直接转发给请求方」的监听（只能发给一个 RN-F），对应 DCT。被监听方可以把转发指示当提示，回对应的非转发版本。

### 1.4.4 请求 → 监听的映射

互联收到请求后决定发什么监听（表 4-5 的规律）：

|  |  |
| --- | --- |
| 请求 | 典型监听 |
| ReadClean / ReadNotSharedDirty / ReadShared / ReadUnique / ReadPreferUnique | SnpCleanFwd / SnpNotSharedDirtyFwd / SnpSharedFwd / SnpUniqueFwd / SnpPreferUniqueFwd |
| MakeReadUnique | SnpCleanInvalid（或 SnpUnique / SnpMakeInvalid） |
| CleanUnique | SnpCleanInvalid |
| MakeUnique | SnpMakeInvalid |
| CleanShared / CleanSharedPersist\* | SnpCleanShared |
| CleanInvalid | SnpCleanInvalid |
| MakeInvalid | SnpMakeInvalid |
| WriteUniqueFull / Zero | SnpMakeInvalid |
| WriteUniquePtl | SnpCleanInvalid 或 SnpUnique |
| Atomic\* | SnpUnique |
| DVMOp | SnpDVMOp |

**互联的自由度**（也是性能优化的空间）：

• 有**监听过滤器/目录**时，可跳过不必要的监听（缓存行不在任何 RN-F、或已在要求状态）；

• 可以自发产生监听（如监听过滤器反向失效）；

• 可以在多种等价监听里选（如 WriteUniquePtl 用 SnpCleanInvalid 或 SnpUnique，差别只是 SnpUnique 会从 UC 状态也多传一份数据）。

### 1.4.5 响应类型（Response types）

每个请求产生一个或多个响应。**读/原子的完成响应**带一个 `Resp` 字段，**直接编码请求方的最终缓存状态**：

|  |  |
| --- | --- |
| Resp | 含义 |
| CompData\_I（0b000） | 不能保留一致性副本 |
| CompData\_UC（0b010） | 终态可为 UC/UCE/SC/I（不传脏责任） |
| CompData\_SC（0b001） | 终态可为 SC/I（不传脏责任） |
| CompData\_UD\_PD（0b110） | 终态可为 UD/SD（**传脏责任**） |
| CompData\_SD\_PD（0b111） | 终态必须是 SD（传脏责任） |

◆ 大白话：这是 CHI 比 ACE 直白的地方。ACE 的响应是 IsShared/PassDirty 两位（要自己推结果状态）；CHI 的 `Resp` 位**直接说「你最终可以是 UC/SC/UD/SD 里的哪个」**，`_PD` 后缀表示「脏数据的写回责任转给你了」。请求方拿到 CompData\_UC 就知道自己可以独占、可以写；拿到 CompData\_SC 就知道只能共享、写前得再发事务。

### 1.4.6 监听过滤器与目录

CHI 支持在互联内用**监听过滤器（snoop filter）或目录（directory）**跟踪 RN-F 缓存里有哪些行——跟踪可以精确到「哪个 RN-F 有副本」，也可以粗略到「某个 RN-F 里有」。作用就是**过滤掉没必要的监听**：过滤器说这行不在任何 RN-F 里，互联就不发监听；或缓存行已在要求状态（如 ReadShared 且所有副本都已是 SC），也不发监听。

◆ 记忆要点：CHI 一致性协议记四件事——① **七态**（ACE 五态 + UCE 空行 + UDP 部分脏行，给「无数据占坑」留口子）；② **监听分三类**（读类拿数据、失效类清副本、Fwd 转发类直通）；③ **响应 Resp 位直接编码终态**（UC/SC/UD\_PD/SD\_PD）；④ **监听过滤器/目录**负责「少监听、快响应」。状态迁移的逐条表（4.7/4.8）是查表活，原理就是「请求方按 Resp 定状态、被监听方按监听要求变状态」。

## 1.5 互联协议流（Interconnect Protocol Flows）

本章用时序图讲清 CHI 里事务**到底怎么在节点之间流动**——重点是三种「数据直通」路径（DMT/DCT/双份回传）和「危险（hazard）怎么被 Home 串行化」。这是理解 CHI 性能与正确性的关键一章。

◆ 核心观点：CHI 的协议流核心是「**数据尽量不经过 Home 中转**」——能直通就直通（DMT 从内存直通、DCT 从对等缓存直通），而正确性靠「**Home 作为串行化点（PoS）把同地址事务一个个排队**」来保证。

### 1.5.1 读事务流（Read transaction flows）

5.1.1 无监听 + DMT（数据从内存直通请求方）

![](CHI_AI_assets/image-0010.png)

图 5-1　无监听的 DMT 读事务示例（DMT Read transaction example without snoops）

无监听的读（数据来自 SN），推荐 DMT：

1. RN-F → HN-F 发 Read；

2. HN-F → SN-F 发 Read（ID 字段按「数据发到哪」填写）；

3. **SN-F → RN-F 直接发数据**（CompData\_UC）；

4. RN-F → HN-F 发 CompAck 完成事务（同时释放 Home 里的请求）。

◆ 大白话：DMT 就是「从内存读数据时，SN 直接把数据快递给请求方，绕开 Home 这个中转站」。省一跳延迟、省 Home 的带宽。代价是 Home 要靠请求方的 CompAck 才知道「这笔事务结束了」，从而释放自己的资源。

5.1.2 有监听 + DMT

![](CHI_AI_assets/image-0011.png)

图 5-2　有监听、数据来自内存的 DMT 读事务（DMT Read transaction example with snoops and data from memory）

有监听但数据来自内存时，同样推荐 DMT：

1. RN-F0 → HN-F 发 Read；

2. HN-F → RN-F1 发 Snoop（如 SnpShared）；

3. **收到监听响应（确认没数据返回）后**，HN-F → SN-F 发 Read；

4. SN-F → RN-F0 直接发数据；

5. RN-F0 → HN-F 发 CompAck。

关键：Home **必须先等监听响应**（确认被监听方没有脏数据要交），才敢发 DMT 给 SN——否则数据会不一致。

5.1.3 DCT（数据从对等缓存直通请求方）

![](CHI_AI_assets/image-0012.png)

图 5-3　从 UC 态缓存行直接缓存传递（Direct Cache Transfer from cache line in UC state）

有监听且数据来自**对等缓存**时，推荐 DCT（用 Fwd 转发监听）：

1. RN-F0 → HN-F 发 ReadShared；

2. HN-F → RN-F1 发 **SnpSharedFwd**（带 FwdNID/FwdTxnID，指向 RN-F0）；

3. RN-F1 缓存行状态 UC→SC；

4. **RN-F1 → RN-F0 直接发数据**（CompData\_SC，HomeNID=HN-F）；

5. RN-F1 → HN-F 发 Snoop 响应（报告「数据已转发、我的终态、请求方可缓存的状态」）；

6. RN-F0 → HN-F 发 CompAck。

◆ 大白话：DCT 是「数据在**对等缓存**里，就让那个缓存直接把数据快递给请求方，同样绕开 Home」。FwdNID/FwdTxnID 就是 Home 在监听里塞的「收件人地址」，让被监听方知道该把数据发给谁。

5.1.4 双份回传（Double data return in DCT）

![](CHI_AI_assets/image-0013.png)

图 5-4　DCT 事务的双份数据回传（Double data return in a DCT transaction）

当被转发的缓存行是**脏**的（UD 态）时，被监听方要发**两份**数据：

1. 一份 CompData 转发给请求方 RN-F0；

2. 一份 SnpRespData\_SC\_PD 给 Home（**含脏数据 + 把写回责任转给 Home**）。

Home 收到这份脏数据后，再 WriteNoSnp 写回内存。这是「转发数据」和「写回脏数据」两件事的合流。

### 1.5.2 / 5.3 无数据 / 写事务流（要点）

• **Dataless**：无数据响应，Completer 回 Comp；带内存更新的（CleanUnique 类）要先让脏副本写回；

• **Write**：写数据从请求方流出；带监听的写（WriteUnique 类）先失效别人副本、再写内存；**CopyBack**（WriteBack/WriteClean）把脏行写回内存。

### 1.5.3 危险处理（Hazard handling）

![](CHI_AI_assets/image-0014.png)

图 5-25　RN-F 的 CopyBack-Snoop 危险示例（CopyBack-Snoop hazard at RN-F example）

![](CHI_AI_assets/image-0015.png)

图 5-26　无缓存状态变化的 CopyBack-Snoop 危险示例（CopyBack-Snoop hazard with no cache state change example）

![](CHI_AI_assets/image-0016.png)

图 5-27　Read-Read 请求危险示例（Read-Read request hazard example）

![](CHI_AI_assets/image-0017.png)

图 5-28　Read-CopyBack 危险示例（Read-CopyBack hazard example）

危险（hazard）= 两个到**同一缓存行**的事务撞在一起。CHI 的核心解法是 **Home 串行化**：

**CopyBack-Snoop 危险（RN-F 侧）**：监听撞上一个挂起的 CopyBack——监听**忽略危险**、照常读数据（状态 UD→SC），CopyBack 先被阻塞，等监听完成后 CopyBack 再继续（状态 SC→I）。协议要求 CopyBack 流程无论有没有监听危险都要一致完成。

**请求危险（HN-F 侧）**：多个到同一行的请求同时到 Home——Home **任意选一个先处理**（同源有顺序要求的才按到达顺序）。后处理的请求被阻塞，等前一个完成（CompData 发出 + CompAck 收到 + 必要时内存更新完成）才解禁。

**Read-CopyBack 危险**：类似 Read-Read，WriteBack 被阻塞直到在进行的 Read 完成。

**Request-CompAck 竞态**：请求完成后缓存行被静默驱逐、又发起一个同地址新请求，新请求比旧请求的 CompAck **先到 Home**——Home 检测到地址危险，阻塞新请求，直到 CompAck 到达释放旧请求、再解禁新请求。

◆ 大白话：所有这些危险的解法都指向同一句话——**Home（HN-F）是唯一的串行化点（PoS），同地址事务在它这里排队**。谁先到谁先走，后到的等着；「完成」的标志就是 CompAck（或 WriteData）。RN-F 侧的监听则「礼让」挂起的 CopyBack：监听先读，CopyBack 等监听完再写回。这套「排队 + 礼让」保证了同地址事务的全局一致顺序。

◆ 记忆要点：本章记三条数据路径——**DMT（内存直通）、DCT（对等缓存直通）、双份回传（脏行转发时同时给 Home 一份写回）**；再记一个原则——**正确性靠 Home 串行化，性能靠数据直通**。这就是 CHI 协议流的一体两面。

## 1.6 独占访问（Exclusive Accesses）

本章讲 CHI 的独占访问（对应 `LDREX`/`STREX`），机制与 ACE 的独占访问同源，但监视器按「**逻辑处理器 LP + PoC**」划分，事务上也多了 ReadPreferUnique / MakeReadUnique 两个新选项。

◆ 核心观点：独占访问靠**两个监视器**协作——每个逻辑处理器的 **LP monitor**（盯着"有没有别人改过"）和 Home 里的 **PoC monitor**（仲裁"独占写能不能通过"）。通过用 `ExOK` 响应、失败用 `Normal OK` 或 Shared 缓存状态表示。

### 1.6.1 原理

独占序列三步：**独占读（Exclusive Load）→ 算新值 → 独占写（Exclusive Store）**。若独占读之后地址被别的 LP 改过，独占写**必须失败**、数据不变、序列重来。支持两种位置：可监听（Snoopable）和非可监听（Non-snoopable）。

### 1.6.2 监视器

**可监听位置——两个监视器：**

|  |  |  |
| --- | --- | --- |
| 监视器 | 位置 | 作用 |
| LP monitor | 每个 LP（RN-F 内） | 独占读时置位；被「同地址的失效监听」或「同一 LP 的 store」复位 |
| PoC monitor | HN-F | 仲裁独占写通过/失败；记录「谁在做独占序列」，某 LP 独占写通过则复位其它所有 LP 的登记 |

**非可监听位置——单个 System monitor**：由 ReadNoSnp(Excl) 置位，被别的 LP 更新复位，放在 PoS 或端点设备上。

**PoC 监视器的替代**（Issue E 起不再强制 PoC monitor）：Home 可用**精确监听过滤器**或 **SnpQuery 监听**来判断请求方是否还持有该行。

### 1.6.3 独占事务

通过 `Excl` 位标识独占访问：

• **独占读**（可监听）：ReadClean / ReadNotSharedDirty / ReadShared / ReadPreferUnique；

• **独占写**（可监听）：CleanUnique / **MakeReadUnique**（Issue E 推荐优先用 MakeReadUnique）；

• **独占读/写**（非可监听）：ReadNoSnp / WriteNoSnp。

**通过/失败的判定：**

• CleanUnique(Excl) 用 `RespErr` 字段：**ExOK（0b01）= 通过**，Normal OK（0b00）= 失败；

• **MakeReadUnique(Excl) 不用 RespErr**：响应缓存状态为 **Shared = 失败**、**Unique = 请求方再用本地 LP monitor 判定**。

**独占写的行为（与 ACE 同源）：**

1. LP monitor 已复位 → 独占写失败、**不发事务**（省得无效地失效别家副本），重启序列；

2. 行是 Unique 且 monitor 置位 → 独占写通过，直接在本地写、不发事务；

3. 行是 Shared 且 monitor 置位 → 发 CleanUnique/MakeReadUnique(Excl)：ExOK → 再查 LP monitor（置位则通过、复位则失败重启）；Normal OK → 别人抢先了、失败重启。

**Home 判失败时**：若请求方丢了缓存行，Home 发 SnpPreferUnique(Fwd)/SnpNotSharedDirty(Fwd)/SnpClean(Fwd) 等帮请求方取回数据，但**不得发 SnpSharedFwd 或任何失效监听**，响应缓存状态不得是 SD。

◆ 记忆要点：CHI 独占访问 = ACE 独占访问 + 三个变化——① 监视器叫「LP monitor + PoC monitor」（按逻辑处理器分）；② 事务多了 **ReadPreferUnique / MakeReadUnique(Excl)**；③ 通过/失败用 `RespErr` 的 ExOK/Normal OK 或响应缓存状态（Shared=失败、Unique=看本地 monitor）。其余「置位/复位/失败重启」逻辑与 ACE 完全一致。

## 1.7 缓存 Stashing（Cache Stashing）

本章讲 **cache stashing** 机制：把数据「预埋」到**离使用点最近的缓存**里，等用到时直接命中，省一次读延迟。只适用于可监听内存，且**永远是性能提示、可被忽略**。

◆ 核心观点：Stash = 「把数据提前搬到某个缓存里等用」。两种形式——**写时顺带 stash**（WriteUniqueStash，写的时候就知道要埋哪）和**独立 stash 请求**（StashOnce，写与埋分离）。目标可以是 peer 缓存、peer 里的某个逻辑处理器（LPID）、或下一级/系统缓存。

### 1.7.1 两种形式

|  |  |  |
| --- | --- | --- |
| 形式 | 事务 | 用途 |
| 写时顺带 stash | WriteUniqueFullStash / WriteUniquePtlStash | 写数据时就知道要埋到哪个缓存 |
| 独立 stash 请求 | StashOnceUnique / StashOnceSepUnique / StashOnceShared / StashOnceSepShared | 写与埋分离（数据不是立即需要、或目标稍后才确定） |

• Unique 版本 = 埋的缓存行接下来要**写**；Shared 版本 = 接下来要**读**；

• Stash 目标：peer 缓存（NodeID）、peer 里的逻辑处理器（LPID）、或**不指定**（→ 下一级/系统缓存）。

### 1.7.2 Data Pull（数据拉取）

Stash 监听（SnpUniqueStash/SnpMakeInvalidStash/SnpStashUnique/SnpStashShared）发给目标后，目标可以在监听响应里带一个 **Data Pull**，等于「顺便再发一个读请求把数据取回来」：

|  |  |
| --- | --- |
| 监听 | Data Pull 隐含的读请求 |
| SnpUniqueStash / SnpMakeInvalidStash / SnpStashUnique | ReadUnique |
| SnpStashShared | ReadNotSharedDirty |

• Data Pull **可选**，目标不支持就可以忽略整个 stash（当普通监听处理）；

• 目标请求 Data Pull 时，Home 把「Stash 请求 + Data Pull 请求」**原子地当做一个请求**处理（不在中间插入同地址的其它请求）。

### 1.7.3 各节点职责（要点）

• **请求方**：写时顺带 stash 要带目标；独立 stash 按「要改/不改」选 Unique/Shared；

• **Home**：给指定目标发对应 Stash 监听；给其它共享方发 SnpUnique（失效）；无目标时预取到系统缓存；**即使放弃 stash 也要回 Comp**；

• **Stash 目标**：监听**不得改缓存状态**（纯提示）；有地址危险或有同地址未完成请求时不得请求 Data Pull；响应状态要么精确、要么回 SnpResp\_I（不精确）。

◆ 记忆要点：Stash 一句话——「**把数据提前埋到离使用点近的缓存，纯性能优化、可被忽略**」。核心机制是 **Data Pull**：目标收到 Stash 监听后，可以在响应里顺带「拉一把」把数据取回来（隐含 ReadUnique/ReadNotSharedDirty）。目标字段（StashNID/StashLPID）决定埋到哪个 peer/哪个逻辑处理器。

## 1.8 DVM 操作（DVM Operations）

本章讲 CHI 的 **DVM（分布式虚拟内存）操作**——用来在系统里广播「TLB 失效」「指令缓存失效」等维护操作，机制与 ACE 的 DVM 同源，但**由杂项节点（MN）统一广播**。

◆ 核心观点：CHI 的 DVM 靠一个专门的 **MN（Misc Node）** 做广播中枢——请求方发 DVMOp 给 MN，MN 再给所有 RN-F/RN-D 广播 SnpDVMOp。一个 DVMOp 会拆成**两段 SnpDVMOp（\_P1/\_P2）**。分 Non-sync（异步）和 Sync（同步）两种。

### 1.8.1 事务流

![](CHI_AI_assets/image-0018.png)

图 8-1　Non-sync 类型 DVM 事务流（Non-sync type DVM transaction flow）

![](CHI_AI_assets/image-0019.png)

图 8-2　Sync 类型 DVM 事务流（Sync type DVM transaction flow）

**Non-sync（异步）DVMOp**：

1. RN-F0 发 DVMOp(Non-sync) 给 MN；

2. MN 回 DBIDResp，RN 发 8 字节数据；

3. MN 向系统所有 RN-F/RN-D 广播 **SnpDVMOp**（两段 \_P1/\_P2，同 TxnID）；

4. 每个接收者完成动作后回 **SnpResp**（表示「已转发、已腾出资源」，**不代表操作完成**）；

5. MN 收齐所有 SnpResp 后回 Comp。

**Sync（同步）DVMOp**：流程同上，但接收者**必须等所有 DVM 相关操作都完成**才回 SnpResp，MN 据此回 Comp 表示「同步点达成」。

**关键约束**：请求方发 DVMOp(Sync) 之前，所有要由它保证完成的前序 DVMOp **必须先收到 Comp**。MN 可以对 Non-sync 提前回 Comp（降低往返延迟、多流水线），但必须保证 Non-sync 与后续 Sync 的顺序；Sync 的 Comp 必须等监听响应收齐。

### 1.8.2 操作类型

与 ACE 的 DVM 完全同源的六类操作（消息类型编码在 DVMOp 负载里）：

• **TLB Invalidate**：按 VA / ASID / 全部，可带 Leaf（只失效末级翻译）、Stage 1/2、Range（范围失效）、Level Hint；

• **Branch Predictor Invalidate**：分支预测器失效（全部 / 按 VA）；

• **Physical / Virtual Instruction Cache Invalidate**：指令缓存失效（物理 / 虚拟地址索引）；

• **Synchronization**：同步；

• **Hint**：提示。

其余细节（VMID/ASID、安全态、Guest OS/Hypervisor/EL3、地址位映射）与 ACE C12 一致，不再重复。

◆ 记忆要点：CHI 的 DVM 与 ACE 的区别只有「**广播方式**」——ACE 是互联直接经监听通道广播，CHI 是**集中到 MN 节点、由 MN 用 SnpDVMOp（两段）广播**。操作语义（TLB/BP/ICache 失效、Sync 同步、Non-sync 异步）两者一致。记住：**Non-sync 的 SnpResp 只表示"收到"、Sync 的 SnpResp 才表示"做完了"**。

## 1.9 错误处理（Error Handling）

本章讲 CHI 的错误报告机制：两类错误、`RespErr` 错误响应字段、以及「数据投毒（Poison）」和「数据校验（DataCheck）」两种子分组级检错手段。

◆ 核心观点：CHI 用 **RespErr 字段**在分组级报告错误，分两类——**DERR（数据错，访问对了地址但数据坏）** 和 **NDERR（非数据错，如访问不存在的地址、非法访问、不支持的事务）**。检错手段是 Poison（标记已坏的数据）和 DataCheck（校验码）。

### 1.9.1 两类错误

|  |  |  |
| --- | --- | --- |
| 类型 | 含义 | 典型场景 |
| DERR（Data Error） | 访问了正确地址，但数据内检出错误 | ECC/奇偶校验发现数据损坏 |
| NDERR（Non-data Error） | 与数据损坏无关的错误 | 访问不存在的地址、只读位置写、不支持的事务类型 |

Home 收到请求产生 DERR 时**必须继续把请求传播给 Slave**；产生 NDERR 时**可以**传播（但必须把 NDERR 回传给请求方）。

### 1.9.2 RespErr 编码

|  |  |  |
| --- | --- | --- |
| RespErr[1:0] | 名称 | 含义 |
| 0b00 | OK | 非独占访问成功（也用于独占访问失败） |
| 0b01 | EXOK | 独占访问读/写部分成功 |
| 0b10 | DERR | 数据错误 |
| 0b11 | NDERR | 非数据错误 |

**混合规则**：OK 和 EXOK 不得混用；OK/DERR 可混；EXOK/DERR 可混；OK/NDERR 可混（仅限同时有数据和响应的事务）；**EXOK/NDERR 不得混**。

### 1.9.3 错误与事务结构

• 所有事务即使带错误响应也必须**协议合规地完成**；

• 带 DMT 的错误处理与不带 DMT 相同；但**互联一旦检出错误，请求不得用 DMT/DCT**（因为请求/监听上无法传播错误）；

• 含数据的分组，源必须发够分组数（数据值可无效）。

### 1.9.4 / 9.6 Poison 与 DataCheck

• **Poison（投毒）**：标记「某组数据字节此前已损坏」。用于子缓存行数据错误（如 ECC 只能检不能纠时），让错误随数据一路传下去、最终在端点报告；

• **DataCheck**：检测 DAT 分组里的数据错误（ECC/校验码）。

两者互操作：DataCheck 检出错误 → 投 Poison → 数据带着「已坏」标记继续流。

### 1.9.5 / 9.9 接口奇偶校验 与 硬件/软件错误

• 接口奇偶校验信号可提供额外的传输层保护（字节奇偶校验）；

• 错误最终分两大类：**软件错误**（如软件编程错误导致的事务类型不匹配）和**硬件错误**（数据损坏等）。

◆ 记忆要点：CHI 错误处理一句话——「**RespErr 报告（OK/EXOK/DERR/NDERR），Poison 标记已坏数据，DataCheck 检出错误**」。核心原则是「**错误不中断事务流**」：带错的事务也要合规走完，DERR 不阻止传播，只有 NDERR 才可能不传播。

## 1.10 服务质量（Quality of Service）

本章讲 CHI 的 QoS 机制——用优先级值和信用机制保证事务的延迟/带宽需求。

◆ 核心观点：CHI 的 QoS 核心是一个 **4 位 QoS 优先级值（PV，0~15）**，值越大优先级越高。它由事务源分配（典型取决于源类型和流量类别），并配合信用机制控制请求流。

### 1.10.1 概述

QoS 方案可实现三种目标：某流的**最大延迟保证**、某请求流的**最小带宽保证**、或**尽力而为**的带宽/延迟。低延迟与吞吐保证主要由**事务端点**负责、中间互联配合。

### 1.10.2 优先级值

• 4 位 PV，由事务源分配，值越大优先级越高；

• 源可**动态调整** PV（根据累积延迟、所需吞吐指标）。

### 1.10.3 用更高 QoS 重发

• 允许把同一事务**用不同（通常更高）的 QoS 值再发一次**，Completer 当作多个不同请求处理；

• 若其中一笔收到 RetryAck，可取消该事务并归还信用。

◆ 记忆要点：QoS 一章就一个 4 位 PV + 一句「可升级重发」。记住「**值大优先级高、源可动态调、可升级重发**」即可，无复杂机制。

## 1.11 系统调试、跟踪与监控（System Debug, Trace, and Monitoring）

本章是一组**调试/跟踪/性能监控**特性的合集，不是统一机制，而是五个互相独立的字段，各自服务于一个观测或优化目的。

◆ 核心观点：CHI 在协议里内置了五个「观测/优化钩子」——**DataSource**（数据从哪来）、**SLC replacement hint**（系统级缓存替换提示）、**MPAM**（内存资源分区监控）、**Completer Busy**（完成方忙不忙）、**TraceTag**（跟踪标签）。都是辅助性字段，不影响正确性。

### 1.11.1 DataSource（数据来源指示）

读数据响应里带一个 `DataSource` 字段，表明这数据是从**哪来的**（本节点缓存 / 对等 RN-F / SN / 互联缓存等），用于性能分析与调试。跨 chip-to-chip 接口时有特殊处理。

### 1.11.2 SLC replacement hint（系统级缓存替换提示）

把请求方的**缓存替换提示**一路转发给互联里的系统级缓存（SLC），让它做更聪明的替换决策（比如「这行近期不会再用，先替换它」）。

### 1.11.3 MPAM（内存系统资源分区与监控）

`MPAM` 字段用于**在多个用户/虚拟化场景间高效划分内存资源并监控使用**（如缓存容量、内存带宽的隔离与计量）。可带 NS 变体，值沿事务传播。

### 1.11.4 Completer Busy（完成方忙闲）

`CBusy` 字段表示**完成方当前的活动水平**，供请求方/互联在资源紧张时做调度决策（典型场景：避免往已经忙不过来的完成方继续灌请求）。

### 1.11.5 Trace Tag（跟踪标签）

`TraceTag` 字段给分组打上**跟踪标签**，配合调试/性能测量工具追踪事务在系统里的流转。

◆ 记忆要点：这一章没有需要深究的机制，记住五个字段各司其职即可——**DataSource 看数据来源、SLC hint 帮替换、MPAM 分资源、CBusy 报忙闲、TraceTag 打标签**。它们共同点是「纯观测/优化、不碰正确性」。

## 1.12 内存标记（Memory Tagging）

本章讲 CHI 对 **Arm 内存标记扩展（MTE）** 的支持——一种运行时内存安全检查机制，用于发现**缓冲区溢出、释放后使用（use-after-free）**等常见内存错误。

◆ 核心观点：MTE 给内存里**每对齐的 16 字节**配一个 **4 位标记（Allocation Tag，分配标记）**。访问时请求方带上自己以为的 **Physical Tag（物理标记）**，两者一比对，不匹配就报错——访问照常进行，但错误被标记出来。CHI 通过 `Tag`/`TU`/`TagOp` 字段把标记随数据一起传。

### 1.12.1 原理

• 分配内存时给它打一个 **Allocation Tag**（4 位，随数据存）；

• 访问时请求方提供 **Physical Tag**（它认为该地址应有的标记）；

• 开启检查的访问，把 Physical Tag 与 Allocation Tag 比对，不匹配则**报错**（访问本身照常进行）；

• 只用于 **Normal WriteBack** 内存。

**支持的行为：**

• 读：可要求**同时返回数据 + Allocation Tag**（请求方自己比对；缓存只有数据、没标记时，要专门发一个「取数据+标记」的读）；

• 写：可带 Physical Tag 供完成方比对（不匹配要通知失败）；可**更新 Allocation Tag**（通常同时更新数据，也可只更新标记）；可传递脏/干净行而不查不改标记；

• 监听：返回数据时可附带 Allocation Tag（脏则必须回、干净可回可不回）；

• **CMO 必须同时作用于数据和标记**（清/失效标记跟着数据走）。

### 1.12.2 消息扩展

|  |  |  |
| --- | --- | --- |
| 字段 | 位置 | 作用 |
| Tag | DAT | 4 位标记组，每 16 字节一个 |
| TU（Tag Update） | DAT | 指示哪些 Allocation Tag 要更新 |
| TagOp（Tag Operation） | REQ/DAT/RSP | 对标记做的操作：0b00 Invalid / 0b01 Transfer / 0b10 Update / 0b11 Match-or-Fetch |

### 1.12.3 标记一致性（Tag coherency）

标记与数据**一起参与一致性**：标记的脏/干净状态跟随数据；读要求取标记时**不得用转发监听**（转发监听不传标记）；Stash 请求可把标记和数据一起 stash。

◆ 记忆要点：MTE 是「**给每 16 字节数据贴一个 4 位标签，访问时核验**」的内存安全机制。CHI 里就三件事——**Tag 字段传标记、TagOp 定操作（传/更新/匹配取）、标记与数据一起一致性**。它是 Issue F 之前的 E 版里就有的完整特性，验证 SoC 内存安全设计时需要理解。

## 1.13 链路层（Link Layer）

本章讲 CHI 三层架构最底下的**链路层**——它只做两件事：**定义分组/微片的格式**，以及**跨链路的流控**。这是「一车一车搬货」的物理搬运层。

◆ 核心观点：链路层的最小单位是 **flit（微片）**，节点和互联之间靠**链路（link）**连接。核心机制是 **L-Credit（链路信用）流控** + **通道依赖规则（保证无死锁）**——四类通道（REQ/RSP/SNP/DAT）之间严格规定「谁可以等谁」，从根上斩断环形等待。

### 1.13.1 / 13.2 链路（Link）

![](CHI_AI_assets/image-0020.png)

图 13-1　使用链路通信的系统（System using link based communication）

![](CHI_AI_assets/image-0021.png)

图 13-2　双向链路通信（Two-way link communication）

![](CHI_AI_assets/image-0022.png)

图 13-3　出站与入站链路（Outbound and inbound links）

• 微片在**发送方（TX）和接收方（RX）**之间传输，这条连接就是**链路**；

• 节点与互联之间双向通信需要**一对链路**（两条单向链路）；

• 发送方用来发分组的叫**出站链路**，接收方用来收分组的叫**入站链路**。

### 1.13.2 微片（Flit）

微片是链路层的**基本传输单位**，分组被格式化成微片传输。两种微片：

|  |  |
| --- | --- |
| 类型 | 用途 |
| Protocol flit（协议微片） | 负载里装一个协议分组（CHI 里**一个协议分组恰好映射到一个协议微片**） |
| Link flit（链路微片） | 链路维护消息（如停链序列里**归还 L-Credit**） |

### 1.13.3 通道（Channel）与通道依赖

链路层提供四类通道，映射到 RN/SN 的物理通道：

|  |  |  |  |
| --- | --- | --- | --- |
| 通道 | 用途 | RN 端 | SN 端 |
| REQ | 请求（读/写） | TXREQ | RXREQ |
| RSP | 无数据负载的响应（写完成）+ 监听响应/CompAck | RXRSP / TXRSP | TXRSP |
| SNP | 监听请求 | RXSNP | - |
| DAT | 有数据负载的消息（读完成、WriteData、监听数据） | TXDAT / RXDAT | RXDAT / TXDAT |

**通道依赖（无死锁的关键规则）：**

**RN 端：**

• 入站 SNP **必须**能前进，**不得**依赖出站 REQ 前进；

• 出站 RSP / DAT **可以**等入站 SNP（即先处理完监听再回响应）；

• 入站 RSP / DAT **必须**能独立前进，**不得**依赖任何其它通道（RN 必须能收下所有 Comp/CompData，而无需先发 CompAck）。

**SN 端：** 入站 REQ 必须能独立前进（不依赖出站 DAT）；入站 DAT 必须能独立前进。

◆ 大白话：这套「谁可以等谁」的规则是**防死锁**设计的精髓。想象一个环：RN 要等 REQ 前进才能处理 SNP，SN 又要等 DAT 前进才能处理 REQ……一旦形成环就死锁。规则强制「**入站响应和数据永远能吞下、监听永远能前进**」，这样任何一方手里的响应都能被对方消化，环就断不掉。

### 1.13.4 端口（Port）

![](CHI_AI_assets/image-0023.png)

图 13-4　链路、通道与端口的关系（Relationship between links, channels, and port）

**Port = 节点接口上所有链路的集合**（含 REQ/RSP/SNP/DAT 四条通道的收发链路、以及链路激活/流控信号）。一个 RN-F 的完整接口就是一个 Port。

### 1.13.5 扩展端口带宽

两种加带宽的方式：

• **多接口（Multiple interfaces）**：一个节点挂多个 Port（多条独立链路）；

• **单接口复制通道（Replicated channels）**：在一个接口里把某条通道复制多份（如两条 DAT 通道并行传数据）。

◆ 记忆要点：链路层记四件事——**link（TX-RX 对）、flit（协议微片=分组、链路微片=还信用）、四通道（REQ/RSP/SNP/DAT）、通道依赖（无死锁规则）**。再加一个 L-Credit 流控（第 14 章详述），就是完整的链路层。字段/微片格式表（13.9/13.10）是查表活，用到再翻。

## 1.14 链路握手（Link Handshake）

本章讲链路层的**流控与低功耗信令**——核心是 **L-Credit（链路信用）流控**，外加微片级时钟门控、链路激活/去激活、协议活动指示三套省电机制。

◆ 核心观点：CHI 链路层的流控是**基于信用（credit）**的——接收方先给发送方发「我还能收多少」的信用，发送方每发一个微片扣一个信用。这套机制替代了 VALID/READY 握手，能支持**流水线式**的高吞吐传输。

### 1.14.1 时钟与初始化

CHI 链路用统一的时钟（CLK），有复位（RESET）和初始化序列。初始化后收发双方才建立信用、开始传输。

### 1.14.2 L-Credit 流控

• **发一个微片，发送方必须先持有一个 L-Credit**（信用 = 接收方"我能收"的保证）；

• 接收方通过**拉高一拍 `LCRDV` 信号**发一个信用给发送方（每条通道一个 LCRDV）；

• 每传一个微片**消耗一个信用**；

• 接收方每次给的信用数：**最少 1、最多 15**；

• **接收方必须保证「发出去的信用一定能兑现」**——即给多少信用就能收多少微片；

• 链路激活时，接收方必须**及时**发信用，无需发送方做任何动作；

• **信用当拍不能使用**（收到信用要下一拍才生效）。

◆ 大白话：L-Credit 就是「**接收方的空位凭据**」。接收方有 N 个缓冲空位，就发 N 个信用；发送方手里攒着几个信用，就知道能连发几个微片而不怕接收方接不住。这比「发一个、握手确认一个」的 VALID/READY 快得多——发送方可以**一口气把手里所有信用对应的微片都发出去**（流水线），不用等逐拍确认。

### 1.14.3 低功耗信令（三个层级）

![](CHI_AI_assets/image-0024.png)

图 14-1　FLITPEND 指示下一周期有效微片（FLITPEND indicating a valid flit in next cycle）

|  |  |  |
| --- | --- | --- |
| 层级 | 机制 | 作用 |
| 微片级时钟门控 | `FLITPEND` 信号 | 提前一拍预告「下拍会不会发微片」，让接口相关寄存器可以门控时钟 |
| 链路激活/去激活 | 请求/应答握手 | 把接口带入安全状态，两侧进入门控/断电低功耗态 |
| 协议活动指示 | `SACTIVE` 信号 | 指示是否有事务在进行，供上层决定要不要用更低功耗手段 |

**FLITPEND 规则**：发送微片前一拍必须置位；置位后**允许**但不强制下拍发；去置位则下拍**必须不发**；可永久置位（无法预判时）；无信用也可置位；可置位后又不发再撤销。

### 1.14.4 收发状态机

链路的 TX 和 RX 各有状态机（RUN/STOP/ACTIVATE/DEACTIVATE 等），协调链路的激活、运行、去激活和停止。链路激活/去激活用请求-应答握手（LINKACTIVEREQ/LINKACTIVEACK），保证两侧同步进入/退出低功耗态。

◆ 记忆要点：链路层握手一句话——「**信用流控（L-Credit）+ 三套省电（FLITPEND 门控、链路激活/去激活、SACTIVE 活动指示）**」。L-Credit 是 ACE 没有的新机制（ACE 是 VALID/READY 握手），它让 CHI 能支撑更高的流水线吞吐。

## 1.15 系统一致性接口（System Coherency Interface）

本章讲 RN-F/RN-D **加入或退出系统一致性域**的握手机制——用两个信号 `SYSCOREQ` / `SYSCOACK` 做四相握手，让一个节点能动态地连入/脱离一致性。

◆ 核心观点：CHI 允许节点**动态加入/退出一致性**（省功耗、支持热插拔）。靠 `SYSCOREQ`（请求方要连接）+ `SYSCOACK`（互联确认）两个信号的四相握手，四个状态明确规定了每个状态下「能不能缓存一致数据、要不要响应监听」。

### 1.15.1 / 15.2 握手

![](CHI_AI_assets/image-0025.png)

图 15-1　系统一致性接口信号（System coherency interface signals）

![](CHI_AI_assets/image-0026.png)

图 15-2　系统一致性接口握手时序（System coherency interface handshake timing）

• RN-F/RN-D 拉高 `SYSCOREQ` 请求**连接**一致性，互联拉高 `SYSCOACK` 表示已启用；

• 拉低 `SYSCOREQ` 请求**断开**，互联拉低 `SYSCOACK` 确认；

• **始终由请求方发起**进出；

• **四相握手规则**：SYSCOREQ 只能在 SYSCOACK 同相时变化；SYSCOACK 只能在 SYSCOREQ 反相时变化。

### 1.15.2 四个协议状态

|  |  |  |  |
| --- | --- | --- | --- |
| 状态 | SYSCOREQ/SYSCOACK | 能否缓存一致数据 | 是否响应监听 |
| Coherency Disabled | 0/0 | ❌ | 不必 |
| Coherency Connect | 1/0 | ❌（还不能） | **必须** |
| Coherency Enabled | 1/1 | ✅ | 必须 |
| Coherency Disconnect | 0/1 | ❌ | 必须（互联不再发新监听） |

**关键规则**：请求方拉高 SYSCOREQ 时就必须能响应监听；在 SYSCOACK 变高前不得缓存一致数据；拉低 SYSCOREQ 前必须先完成所有可缓存事务。

◆ 记忆要点：SCI 就是「**SYSCOREQ/SYSCOACK 四相握手 + 四状态机**」。核心是**进出都要干净**——连接时先能响应监听才允许缓存，断开时先清空缓存才允许退出。这是 CHI 支持动态功耗管理和多芯片互连的基础。

## 1.16 属性、参数与广播信号（Properties, Parameters, and Broadcast Signals）

本章是 CHI 的「配置项速查」：接口的**属性/参数**（声明支持什么能力）、**可选广播信号**（控制事务是否往下游广播）、以及**原子事务支持**要求。

◆ 核心观点：CHI 用「属性（property）」声明组件的可选能力（如 DVM\_v8、Continuous\_Cache\_Line\_Read\_Data），用「广播信号（BROADCAST\*）」控制事务广播范围，用「参数」约定位宽等可配置项。都是配置/集成层面的东西，不碰一致性核心。

### 1.16.1 接口属性与参数

• 属性（property）用于声明组件的可选能力，默认关闭，声明即启用。典型属性如：

• `DVM_v8`（是否支持 DVMv8 消息）、`Continuous_Cache_Line_Read_Data`、`WriteEvict_Transaction` 等；

• 参数（parameter）约定位宽等可配置项（如 NodeID 宽度 7~11 位、数据总线宽度等），一次实现固定。

### 1.16.2 可选广播信号

控制事务是否广播到下游（对应 ACE 的 BROADCAST\* 信号，见 [CHI 第 16 章]）：

• `BROADCASTCACHEMAINTENANCE`（BCM）：缓存维护操作是否广播到下游缓存；

• `BROADCASTPERSIST`（BP）：持久化 CMO 是否广播；

• `BROADCASTINNER` / `BROADCASTOUTER`：Inner/Outer Shareable 事务是否广播。

### 1.16.3 原子事务支持

• **RN**：可只支持原子事务的子集；

• **互联**：必须在某处（通常是 HN-F/Slave）执行原子操作；

• **SN**：支持原子操作的从节点完成实际的读-改-写。

◆ 记忆要点：这一章是「集成参考」——属性声明能力、广播信号控传播、参数定位宽。真正做 SoC 集成时翻这一章，理解 CHI 核心机制（前三层 + 一致性协议）不需要逐条记。

## 1.17 附录（Appendices）

本章收录 CHI 规范附录里两则有参考价值的内容：**附录 A 消息字段映射**和**附录 B 通信节点对**。附录 C（修订历史）是纯变更记录，略去。

◆ 核心观点：附录 A 是「哪个字段出现在哪个分组/通道」的映射速查；附录 B 是「哪类节点给哪类节点发哪类事务」的合法配对表。都是集成/查表用的参考，不涉及新机制。

### 1.17.1 附录 A：消息字段映射（Message Field Mappings）

把每个协议字段（QoS、TgtID、SrcID、TxnID、Opcode、Addr、Resp、RespErr、DataID、BE、Data、Tag 等）映射到它出现的**分组类型**（Request / Snoop / Data / Response）和**通道**（REQ/SNP/DAT/RSP）。集成时用来核对「某个字段到底在哪个 flit 里」。

### 1.17.2 附录 B：通信节点对（Communicating Nodes）

列出各事务类型**合法/预期的通信节点对**，核心规律：

• **RN → ICN(HN-F/HN-I)**：请求方发起读/写/无数据/原子等请求（可监听事务 → HN-F，非可监听 → HN-I 或 HN-F）；

• **ICN(HN-F) → SN-F / ICN(HN-I) → SN-I**：Home 把事务传给从节点；

• **ICN(HN-F) → RN-F**：Home 给请求方发监听（SNP）；

• **RN-F → ICN(HN-F)**：监听响应（SRSP）；

• 例外：PrefetchTgt 总是指向 SN；DVMOp 指向 MN；PCrdReturn 指向先前 PCrdGrant 的源。

◆ 记忆要点：附录就是「**字段→分组**」和「**事务→节点对**」两张查表，理解一致性协议后需要集成时翻它。核心节点对规律一句话：**RN 发请求给 HN，HN 发监听给 RN-F、发事务给 SN，数据按 DMT/DCT 直通或经 HN 中转**。

### 1.17.3 自检小问题

1. CHI 的三层架构分别是什么？各自的通信粒度从粗到细怎么排？

2. CHI 的七态缓存模型相比 ACE 的五态多了哪两个状态？它们各自解决什么场景？

3. Home Node（HN-F）在一致性里扮演什么角色？DMT 和 DCT 是怎么绕过它、省下跳数的？

### 1.17.4 答案

1. 协议层（粒度=事务，生成/处理请求与响应、定义缓存状态迁移）、网络层（粒度=分组，打包 + 加源/目的节点 ID 路由）、链路层（粒度=微片，流控）。粒度从粗到细：Transaction → Message → Packet → Flit → Phit。

2. 多了 **UCE（Unique Clean Empty，空行）** 和 **UDP（Unique Dirty Partial，部分脏行）**。UCE 支持「写之前先占坑拿独家权限、但先不取数据」的省带宽操作；UDP 支持「只改了部分字节的独家行」，驱逐时要和下一级缓存/内存合并成完整行。

3. HN-F 是**一致性裁决中枢**：它是 PoC（保证所有代理看到同一份副本）和 PoS（同地址事务的串行化点），负责监听相关 RN-F、汇总监听响应、给请求方回单一响应，还可含目录/监听过滤器。DMT 让 SN 把数据**直接发给请求方**、DCT 让对等 RN-F 把数据**直接转发给请求方**（FwdNID/FwdTxnID 指定收件人），都绕开了 HN 中转、省一跳延迟和带宽；HN 靠请求方的 CompAck 才知道事务完成、释放资源。

---

# 2. CHI总线概述1：Cache的基本介绍

> 来源：https://mp.weixin.qq.com/s/auJ_n1O0mqfhlX-LMmjChw
> 作者：王昊宇
> update 2026/12/26 10 : 53

在学习 CHI 之前，必须先理解一个基础问题：**为什么系统中会出现一致性问题？**

答案其实和 Cache 直接相关。

现代 CPU 不会每次都直接访问 DDR。DDR 容量大，但访问延迟高；CPU 频率高，如果每条指令、每个数据都直接从 DDR 读取，性能会非常差。因此，CPU 内部会设计多级 Cache，用来缓存最近访问过的指令和数据。

Cache 的存在极大提升了系统性能，但也带来了一个问题：**同一份数据，可能同时存在于多个地方。**

例如：

```
DDR 中有一份数据
CPU0 的 D-Cache 中可能也有一份
CPU1 的 D-Cache 中可能也有一份
系统级 Cache 中也可能有一份
DMA / NPU / GPU 也可能访问这块内存
```

当多个模块同时访问同一片地址空间时，就需要考虑：

```
谁的数据是最新的？
谁可以修改？
谁需要失效？
谁需要写回？
```

这些问题就是后面 CHI 一致性协议要解决的核心问题。

所以在正式进入 CHI 之前，本章先介绍 Cache 的几个基础概念：

```
1. Cache 是什么
2. Cache 写命中策略：Write Back 和 Write Through
3. Cache 写未命中策略：Write Allocate 和 Write Non-Allocate
4. Cache Line 是什么
5. Cache 地址映射方法
6. Cache 替换策略
```

### 2.0.1 Cache 是什么

Cache 是位于 CPU 和主存之间的高速缓存。

它的作用可以概括为一句话：

```
把 CPU 最近可能使用的数据放在离 CPU 更近、更快的位置。
```

一个典型的多级存储结构如下：

```
CPU Core
   ↓
L1 I-Cache / L1 D-Cache
   ↓
L2 Cache
   ↓
L3 Cache / LLC
   ↓
  DDR
```

越靠近 CPU，访问速度越快，但容量越小；越靠近 DDR，容量越大，但访问延迟越高。

```
L1 Cache：速度最快，容量较小，通常每个 Core 私有
L2 Cache：容量比 L1 大，速度稍慢，可能私有也可能共享
L3 / LLC：容量更大，通常多个 Core 共享
DDR：容量最大，但访问延迟最高
```

### 2.0.2 Cache 写命中策略

当 CPU 写一个地址时，如果这个地址已经在 Cache 中，就叫 **Write Hit，写命中**。

写命中时，Cache 系统需要决定一个问题：

```
CPU 写 Cache 后，要不要立刻把数据写到下一级 Cache 或 DDR？
```

常见有两种策略：

```
Write Back
Write Through
```

Write Through 的含义是：

```
CPU 写 Cache 的同时，也把数据写到下一级存储。
```

例如：

```
CPU 写 L1 Cache
   ↓
L1 Cache 更新
   ↓
同时把数据写到 L2 / L3 / DDR
```

它的特点是：**Cache 和下一级存储始终保持较新的一致状态。**

```
CPU Write
   ↓
L1 Cache Hit
   ↓
更新 L1 Cache
   ↓
继续写下一级 Cache / Memory
```

优点：

```
一致性处理相对简单
下一级存储中的数据比较新
发生替换时不需要额外写回 dirty line
```

缺点：

```
写流量很大
每次写都要向下传递
性能和带宽压力较大
```

例如 CPU 对一个变量连续写 100 次，如果使用 Write Through，可能会向下一级产生 100 次写操作。

Write Back 的含义是：

```
CPU 写命中时，只更新 Cache，不立刻写下一级存储。
```

只有当这条 Cache Line 将来被替换出去时，如果它被修改过，才会写回下一级存储。

因此 Write Back Cache 中通常需要一个 **Dirty bit**。

```
Dirty = 0：Cache Line 是干净的，和下一级数据一致
Dirty = 1：Cache Line 被修改过，比下一级数据更新
```

写命中流程：

```
CPU Write
   ↓
L1 Cache Hit
   ↓
更新 L1 Cache
   ↓
设置 Dirty bit = 1
   ↓
暂时不写下一级
```

当这条 line 将来被替换时：

```
如果 Dirty = 0：
    直接丢弃

如果 Dirty = 1：
    先写回下一级 Cache / Memory
    再释放这个 Cache Line
```

Write Back 的优点：

```
减少写流量
性能更好
适合高频写操作
```

缺点：

```
一致性管理更复杂
下一级存储中的数据可能不是最新的
需要维护 dirty 状态
被替换时可能产生 writeback
```

这也是 Cache Coherency 问题产生的重要原因之一。

例如：

```
CPU 修改了某个数据
数据只在 D-Cache 中更新
DDR 中还是旧数据
DMA 如果直接读 DDR，就可能读到旧值
```

所以在一致性系统中，其他节点访问这块数据时，可能需要通过 Snoop 找到拥有最新 dirty 数据的 Cache。

### 2.0.3 Cache 写未命中策略

“写未命中”即 **Write Miss**。

也就是：

```
CPU 要写某个地址
但这个地址对应的 Cache Line 当前不在 Cache 中
```

这时 Cache 系统需要决定：

```
要不要先把这条 Cache Line 读进 Cache，然后再写？
```

常见策略有两种：

```
Write Allocate
Write Non-Allocate
```

Write Allocate 的含义是：

```
写 miss 时，先把对应的 Cache Line 从下一级存储读入 Cache，然后再修改 Cache 中的数据。
```

流程如下：

```
CPU Write
   ↓
Cache Miss
   ↓
从下一级读取整个 Cache Line
   ↓
填入 Cache
   ↓
修改其中对应的字节 / word
   ↓
如果是 Write Back Cache，则设置 Dirty bit
```

也就是说，即使 CPU 只是写其中 4 个字节，Cache 也通常会把整个 Cache Line 读进来。

例如 Cache Line 是 64B：

```
CPU 只写 4B
但系统可能先读入整个 64B Cache Line
然后修改其中 4B
```

Write Allocate 的优点是：

```
如果后续还会继续访问这个地址附近的数据，可以命中 Cache
适合具有局部性的写操作
```

缺点是：

```
如果这个地址只写一次，后面再也不用，就会浪费一次读 Cache Line 的开销
```

Write Allocate 通常和 Write Back 搭配使用：

```
Write Back + Write Allocate
```

这是现代 CPU D-Cache 中很常见的组合。

Write Non-Allocate 的含义是：

```
写 miss 时，不把这条 Cache Line 分配进 Cache，而是直接把写请求发送到下一级存储。
```

流程如下：

```
CPU Write
   ↓
Cache Miss
   ↓
不分配 Cache Line
   ↓
直接写下一级 Cache / Memory
```

这种方式也叫：

```
No Write Allocate
Write Around
```

它的优点是：

```
避免一次性写数据污染 Cache
减少无用的 Cache Line 填充
```

缺点是：

```
如果后续又访问同一地址，仍然会 miss
无法利用写后的局部性
```

Write Non-Allocate 常和 Write Through 搭配：

```
Write Through + Write Non-Allocate
```

因为既然写命中时都要写到下一级，那么写 miss 时也可以直接写下一级，不一定要把 line 拉进 Cache。

### 2.0.4 Cache Line 介绍

Cache Line 是 Cache 和内存之间数据搬运的基本单位。

CPU 访问内存时，看起来可能只是读写一个字节、一个 word 或一个 double word，但 Cache 和下一级存储之间通常按一整条 Cache Line 传输。

例如：

```
Cache Line Size = 64B
```

那么地址：

```
0x1000 ~ 0x103F
```

属于同一条 Cache Line。

如果 CPU 访问地址 `0x1004`，Cache miss 后，系统通常不是只读取 `0x1004` 对应的 4B，而是把：

```
0x1000 ~ 0x103F
```

整个 64B 拉入 Cache。

一条 Cache Line 不只有数据本身，还会有一些元信息。

可以抽象成：

```
Cache Line
├── Valid bit
├── Dirty bit
├── Tag
├── State bits
└── Data block
```

其中：

```
Valid bit：表示这条 Cache Line 是否有效
Dirty bit：表示这条 Cache Line 是否被修改过
Tag：用于判断这条 Cache Line 对应哪个内存地址
State bits：在一致性系统中表示 line 的一致性状态
Data block：真正缓存的数据
```

在普通 Cache 中，可能只需要 valid、dirty、tag。

在支持一致性的 Cache 中，还需要维护更多状态，例如：

```
Invalid
Shared Clean
Unique Clean
Unique Dirty
Shared Dirty
```

### 2.0.5 Cache 地址映射方法

Cache 比 DDR 小得多，所以一个内存地址进入 Cache 时，必须有一种规则决定：

```
这个地址的数据应该放到 Cache 的哪个位置？
```

这就是 Cache 的地址映射方法。

常见有三种：

```
1. 直接映射 Direct Mapped Cache
2. 全相联映射 Fully Associative Cache
3. 组相联映射 Set Associative Cache
```

现代 CPU 最常用的是 **组相联映射**。

Cache 访问时，地址通常被拆成三部分：

```
|        Tag        |      Index      |      Offset      |
```

它们的作用是：

| 字段 | 作用 |
| --- | --- |
| Offset | 选择 Cache Line 内部的字节 |
| Index | 选择 Cache 中的某个 set |
| Tag | 判断这个 set 里的数据是不是目标地址 |

假设：

```
Cache Line Size = 64B
```

那么：

```
Offset = log2(64) = 6 bit
```

也就是说，地址低 6 bit 用来选择一条 Cache Line 内部的具体字节。

#### 2.0.5.1 直接映射 Cache

直接映射的规则是：

```
一个内存 block 只能放到 Cache 中唯一一个位置。
```

假设 Cache 有 8 条 Cache Line：

```
Cache Line 0
Cache Line 1
Cache Line 2
Cache Line 3
Cache Line 4
Cache Line 5
Cache Line 6
Cache Line 7
```

与内存 block 的映射关系为：

```
Block 0  -> Cache Line 0
Block 1  -> Cache Line 1
Block 2  -> Cache Line 2
...
Block 7  -> Cache Line 7
Block 8  -> Cache Line 0
Block 9  -> Cache Line 1
```

可以看到：

```
Block 0 和 Block 8 都只能放在 Cache Line 0
```

如果程序反复访问 Block 0 和 Block 8，它们就会互相替换，导致频繁 miss。

直接映射的特点是：

```
硬件简单
访问速度快
Tag 比较器少
但是冲突 miss 严重
```

#### 2.0.5.2 全相联 Cache

全相联的规则是：

```
一个内存 block 可以放到 Cache 中任意一个位置。
```

也就是说，它没有固定 index。

访问时，需要把目标地址的 tag 和 Cache 中所有 line 的 tag 同时比较。

地址结构可以理解为：

```
|        Tag        |      Offset      |
```

因为没有 index，所以硬件需要做大规模并行比较。

全相联的特点是：

```
冲突 miss 最少
空间利用率最高
但是硬件代价最大
功耗和延迟也更高
```

所以全相联通常不适合做很大的数据 Cache。

它更常见于：

```
TLB
小型 buffer
Victim Cache
CAM 类结构
```

#### 2.0.5.3 组相联 Cache

组相联是直接映射和全相联之间的折中。

它的规则是：

```
Cache 被分成多个 set
每个 set 中有多个 way
一个内存 block 先根据 index 映射到某个 set
然后可以放在这个 set 中的任意一个 way
```

例如一个 4-way set associative Cache：

```
Set 0:
  Way 0
  Way 1
  Way 2
  Way 3

Set 1:
  Way 0
  Way 1
  Way 2
  Way 3

Set 2:
  Way 0
  Way 1
  Way 2
  Way 3
```

某个地址根据 index 映射到 Set 1，那么它只能放在：

```
Set 1 Way 0
Set 1 Way 1
Set 1 Way 2
Set 1 Way 3
```

不能放到 Set 0 或 Set 2。

组相联 Cache 的访问流程是：

```
CPU 访问地址
   ↓
用 Index 找到目标 Set
   ↓
同时读取该 Set 内所有 Way 的 Tag
   ↓
并行比较 Tag
   ↓
某个 Way 命中，则 Cache Hit
   ↓
全部不命中，则 Cache Miss
```

#### 2.0.5.4 组相联 Cache 示例

假设一个 Cache 参数如下：

```
Cache Size = 32KB
Cache Line Size = 64B
Associativity = 4-way
```

首先计算 Cache Line 总数：

```
32KB / 64B = 512 条 Cache Line
```

因为是 4-way，所以每个 set 有 4 条 line：

```
Set 数量 = 512 / 4 = 128 个 set
```

因此：

```
Offset = log2(64)  = 6 bit
Index  = log2(128) = 7 bit
```

如果地址宽度是 32 bit，那么：

```
Tag = 32 - 7 - 6 = 19 bit
```

所以地址拆分为：

```
| Tag 19 bit | Index 7 bit | Offset 6 bit |
```

整个 Cache 可以表示为：

```
128 sets × 4 ways × 64B = 32KB
```

### 2.0.6 Cache 替换策略

当发生 Cache miss 时，如果目标 set 里还有无效 way，那么可以直接把新的 Cache Line 放进去。

但如果目标 set 已经满了，就必须选择其中一个 way 踢出去。

这个被踢出去的 Cache Line 叫：

```
Victim Line
```

选择 victim line 的规则就是 Cache 替换策略。

#### 2.0.6.1 替换的基本流程

以组相联 Cache 为例：

```
CPU 访问地址
   ↓
Cache Miss
   ↓
根据 Index 找到目标 Set
   ↓
检查 Set 内是否有 invalid way
   ↓
如果有，直接填入 invalid way
   ↓
如果没有，根据替换策略选择 victim way
   ↓
如果 victim line 是 clean，直接丢弃
   ↓
如果 victim line 是 dirty，先 writeback
   ↓
新 Cache Line 填入 victim way
```

注意一个关键点：

```
替换只发生在当前 set 内。
```

即使别的 set 还有空 way，也不能把当前地址放过去。

#### 2.0.6.2 替换方法1：Random，随机替换

随机替换就是随机选择一个 way 作为 victim。

优点：

```
硬件简单
实现成本低
不会出现复杂状态维护
```

缺点：

```
可能踢掉马上要再次使用的数据
性能不可控
```

随机替换虽然听起来简单，但在某些场景下效果并不差，尤其是硬件成本要求较低时。

#### 2.0.6.3 替换方法2：先进先出

```
最早进入这个 set 的 Cache Line 最先被替换。
```

它不关心这条 line 最近有没有被访问，只看进入 Cache 的时间。

优点：

```
实现简单
只需要维护进入顺序
```

缺点：

```
可能把频繁访问的数据踢出去
不能很好反映数据的使用热度
```

#### 2.0.6.4 替换方法3：LRU，最近最少使用

LRU 全称是：

```
Least Recently Used
```

含义是：

```
优先替换最久没有被访问的 Cache Line。
```

它基于一个假设：

```
如果一条 Cache Line 很久没被访问，那么它未来短时间内也可能不会被访问。
```

LRU 的效果通常较好，但真正精确 LRU 的硬件开销比较大。

例如一个 8-way set，如果要精确记录 8 个 way 的访问新旧顺序，需要维护比较复杂的状态。

所以在现代 CPU 中，真正完全精确的 LRU 并不总是使用，尤其是在高相联度 Cache 中。

#### 2.0.6.5 替换方法4：Pseudo-LRU，伪 LRU

Pseudo-LRU 是 LRU 的近似实现。

它不精确记录所有 way 的完整访问顺序，而是用较少的状态位近似判断哪个 way 更久没被使用。

常见方式是 Tree-PLRU。

以 4-way 为例，可以抽象成：

```
          bit0
        /      \
     bit1      bit2
    /   \      /   \
 Way0 Way1  Way2 Way3
```

每次访问某个 way 时，更新路径上的 bit，表示这一侧刚被访问过。下次替换时，就沿着 bit 指向的方向选择一个相对较久未使用的 way。

Pseudo-LRU 的特点是：

```
硬件成本比精确 LRU 低
效果通常比随机替换好
是工程上常见的折中方案
```

#### 2.0.6.6 替换方法5：重引用间隔预测

现代较大的 Cache，尤其是 LLC，可能会使用更复杂的替换思想，例如 RRIP。

RRIP 全称是：

```
Re-Reference Interval Prediction
```

它关注的问题不是简单的“谁最久没用”，而是预测：

```
这条 Cache Line 未来多久之后会再次被访问？
```

每条 Cache Line 可以维护一个小的预测值，例如 RRPV：

```
RRPV 小：认为很快会再次访问，不容易被替换
RRPV 大：认为短期内不太会再次访问，优先被替换
```

这种策略可以缓解一种问题：

```
大量只访问一次的数据进入 Cache，污染原本有复用价值的数据。
```

所以 RRIP 类策略在大容量 Cache 中比较有意义。
