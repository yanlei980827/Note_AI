<!-- toc-start -->

# 目录

[1. 专栏汇总](#1-专栏汇总)  
　　[1.1 UCIe 合集 | 芯片原力场](#11-ucie-合集-芯片原力场)  
[2. UCIe 2.0协议 -- FDI和RDI接口详解](#2-ucie-20协议-fdi和rdi接口详解)  
[3. 芯片原力场UCIe专题系列（3）：从 NPU 到 SRAM，AI 芯片如何用 UCIe 跨裸片传输 64 B 数据？](#3-芯片原力场ucie专题系列3从-npu-到-sramai-芯片如何用-ucie-跨裸片传输-64-b-数据)  
　　[3.1 先跟着这 64 B 走一遍](#31-先跟着这-64-b-走一遍)  
　　[3.2 DMA 怎么知道该往哪颗裸片写？](#32-dma-怎么知道该往哪颗裸片写)  
　　　　[3.2.1 地址的最高四位决定出口](#321-地址的最高四位决定出口)  
　　[3.3 B 的计算结果，为什么要传五拍？](#33-b-的计算结果为什么要传五拍)  
　　　　[3.3.1 同样叫 Flit，长度却不同](#331-同样叫-flit长度却不同)  
　　[3.4 一个 256 B Flit，能放下几笔请求？](#34-一个-256-b-flit能放下几笔请求)  
　　　　[3.4.1 三笔请求正好是 240 B](#341-三笔请求正好是-240-b)  
　　[3.5 Bridge 怎样把三笔请求拼起来？](#35-bridge-怎样把三笔请求拼起来)  
　　[3.6 在 FDI 上找到 W1 的每个字节](#36-在-fdi-上找到-w1-的每个字节)  
　　　　[3.6.1 看到数据，怎样判断这一拍发出去了？](#361-看到数据怎样判断这一拍发出去了)  
　　[3.7 数据第 3 拍就齐了，为什么还要等到第 5 拍？](#37-数据第-3-拍就齐了为什么还要等到第-5-拍)  
　　　　[3.7.1 先看正常接收](#371-先看正常接收)  
　　　　[3.7.2 如果 CRC1 出错](#372-如果-crc1-出错)  
　　[3.8 到了 Die B，数据落在哪个地址？](#38-到了-die-b数据落在哪个地址)  
　　　　[3.8.1 按事务号把收发两端对上](#381-按事务号把收发两端对上)  
　　[3.9 链路已经确认，DMA 能报完成吗？](#39-链路已经确认dma-能报完成吗)  
　　　　[3.9.1 换个块长，同样三笔请求要传多少字节？](#391-换个块长同样三笔请求要传多少字节)  
　　[3.10 Flit 再大一倍，划算吗？](#310-flit-再大一倍划算吗)  
　　　　[3.10.1 如果总有数据可发呢？](#3101-如果总有数据可发呢)  
　　　　[3.10.2 大块数据还会让谁等？](#3102-大块数据还会让谁等)  

<!-- toc-end -->

---

# 1. 专栏汇总

## 1.1 UCIe 合集 | 芯片原力场
> https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzY0MDYzODg5OQ==&action=getalbum&album_id=4824194000779886598&subscene=90&scenenote=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzY0MDYzODg5OQ%3D%3D%26mid%3D2247486292%26idx%3D1%26sn%3D1dd7efb433fc6234b172c30de494e02e%26chksm%3Df119b0cfc087643c7bb5b82736b3566ffab0536c963025449df48bfbc0e6c611e215958af152%26xtrack%3D1%26req_id%3D1797207651982457%26scene%3D90%26subscene%3D93%26sessionid%3D1797206358%26flutter_pos%3D30%26clicktime%3D1797207766%26enterid%3D1797207766%26finder_biz_enter_id%3D4%26ranksessionid%3D1797207652%26jumppath%3D20020_1797207696615%252CWebViewStubProxyUI_1797207697492%252C20020_1797207697632%252C50094_1797207759896%26jumppathdepth%3D4%26ascene%3D56%26fasttmpl_type%3D0%26fasttmpl_fullversion%3D8561519-zh_CN-zip%26fasttmpl_flag%3D0%26realreporttime%3D1797207766039%26devicetype%3Dandroid-34%26version%3D28005053%26nettype%3D3gnet%26abtest_cookie%3DAAACAA%253D%253D%26lang%3Dzh_CN%26session_us%3Dgh_5cdd5857f24f%26countrycode%3DCN%26exportkey%3Dn_ChQIAhIQhHy75rNrhj51L2e3PKcszBLfAQIE97dBBAEAAAAAAEjJItukLngAAAAOpnltbLcz9gKNyK89dVj06SnBk2U%252FkBXXlNlPzDKmd3OY0kO2d5UJGkNnEw2sZF%252Fcqg9wDAvPUAjNwUL0JpzhyGQd5Dhww6BKk3NiA5KkxNNub%252FSKYsA42KzjM94THG9pDauJ6%252FdhnKU2y0AxAR3R%252FI2ZT%252FVIxZ4ysoh%252FOs%252Bh86OVvoekiBDPRCKVfCL5WHotq2cMzy8Ff0FDHL1lcdCT6HFFcNihsoEliFziQov0pC2AFjz8NcSGK1vZ5QmTZJTTkQ6VimwKycc%253D%26pass_ticket%3DTTKXXr%252F2OEEgQOIRNi0Q0xsVEtQMPUZajKsx6UZUxsibQQdUnFicBcBOqAv2oH6b6s6PoUtUhgVkxjnRiin5xw%253D%253D%26wx_header%3D3&nolastread=1#wechat_redirect


# 2. UCIe 2.0协议 -- FDI和RDI接口详解

> 来源：https://mp.weixin.qq.com/s/nRfbycx2yMbyu7cfIKmhXw
> 作者：cpu arch
> update 2026/12/13 20 : 08
> **已截图**

本文介绍UCIe 2.0协议里的RDI接口和FDI接口。RDI和FDI的共同规则将作为一个单独的部分来介绍。信号的assertion表示0b到1b的转换，而信号的de-assertion表示1b到0b的转换。

1. Raw Die-Die Interface (RDI)

---

本节介绍RDI接口的信号和功能。单个实例可用于与单个Die-to-Die模块相关的配置 (一个Adapter用于一个模块)，或者单个实例用于配置多个模块被组合在一起用于单个逻辑Die-to-Die链路 (一个Adapter用于多个模块)。RDI配置举例如图10-1。

![](UCIE_AI_assets/image-0001.png)

RDI信号及说明见表10-1。所有信号与lclk同步。在表10-1中：

- pl\_\*表示信号从物理层驱动到D2D Adapter。
- lp\_\*表示信号从D2D Adapter驱动到物理层。

![](UCIE_AI_assets/image-0002.png)

![](UCIE_AI_assets/image-0003.png)

![](UCIE_AI_assets/image-0004.png)

![](UCIE_AI_assets/image-0005.png)

![](UCIE_AI_assets/image-0006.png)

Interface reset requirements

RDI没有为复位定义一个单独的接口信号；然而，要求RDI两端的逻辑实体处于同一复位域，且两端的复位源于同一源。

Interface clocking requirements

RDI要求接口两端在同一个时钟域。当不支持管理传输时，边带接口(\*cfg\*)的时钟域与主带信号相同。当支持管理传输时，允许边带接口处于单独的Mgmt\_clk域。

如果需要，每一端都可以在内部实例化clock-crossing FIFO，只要不违反接口本身的要求。

注意，在主数据路径上，Adapter不能反压物理层。例如，对于最大速度为16GT/s的64 lane模块，RDI可以在2GHz下运行64B宽以精确匹配带宽。

Dynamic clock gating

当pl\_state\_sts处于Reset、LinkReset、Disabled或PM时，Adapter和物理层允许动态时钟门控。注意，在LinkError状态下不允许门控时钟。对于UCIe的使用，如果目的是为处于错误状态的链路节省电力，则可以启用错误处理程序，以确保链接不会卡在LinkError状态中。

lp\_wake\_req/pl\_wake\_ack握手规则

Adapter可以通过断言lp\_wake\_req (与物理层中的lclk异步) 来请求移除物理层的时钟门控。物理层实现必须以pl\_wake\_ack (与lclk同步) 响应。在断言pl\_wake\_ack时，内部时钟解除门控的范围是特定实现的，但此时必须可用lclk来启用来自Adapter的RDI信号转换。Wake Req/Ack是一个完整的握手，当从Reset或PM状态转移时，它必须用于状态转移请求(在lp\_state\_req或lp\_linkerror上)。它还必须用于在边带接口上发送packet。

握手的规则：

1. Adapter断言lp\_wake\_req请求物理层解除时钟门控。

2. 物理层断言pl\_wake\_ack，表示门控时钟已经移除。在lp\_wake\_req断言和pl\_wake\_ack断言之间必须至少有一个时钟周期气泡。

3. 在pl\_wake\_ack信号de-assert之前，lp\_wake\_req必须de-assert。Adapter负责控制de-assert的特定场景。例如，在对状态请求执行握手时，允许保持lp\_wake\_req断言，直到它观察到所需的状态状态。当物理层处于不允许设置时钟门控的状态(即Active、LinkError或Retrain)，Adapter也可以保持lp\_wake\_req断言。

4. lp\_wake\_req不应该是物理层进行门控时钟的唯一考虑因素，它必须在进行全局/本地门控时钟之前考虑pl\_state\_sts和其他内部或链路需求。

5. 在为lp\_state\_req转换或lp\_linkerror转换执行lp\_wake\_req/pl\_wake\_ack握手时，允许 Adapter在更改lp\_state\_req或lp\_linkerror之前不等待pl\_wake\_ack。

6. 当对lp\_cfg转换执行lp\_wake\_req/pl\_wake\_ack握手时，Adapter在更改lp\_cfg或lp\_cfg\_vld之前必须等待pl\_wake\_ack。因为lp\_cfg对一个分组传输可能有多个转换，在传输开始之前，必须确保物理层时钟已打开。

pl\_clk\_req/lp\_clk\_ack握手规则

物理层允许在任何时候发起pl\_clk\_req/lp\_clk\_ack握手，Adapter必须做出响应。握手的规则：

1. 物理层断言pl\_clk\_req请求Adapter移除门控时钟。这可以在任何时候完成，并且独立于当前的RDI状态。

2. Adapter断言lp\_clk\_ack，表示门控时钟已经移除。在pl\_clk\_req断言和lp\_clk\_ack断言之间必须至少有一个时钟周期气泡。

3. pl\_clk\_req必须在lp\_clk\_ack之前de-assert。在完成握手所需的操作之后，物理层负责控制de-assert的具体场景。

4. pl\_clk\_req不应该是Adapter执行门控时钟的唯一考虑因素，它必须在执行主干/本地门控时钟之前考虑pl\_state\_sts和其他特定于协议的需求。

5. 物理层必须使用这种握手来确保Adapter已经观察到pl\_inband\_pres的转换。由于pl\_inband\_pres是一个电平信号 (一旦断言，它就会在链路操作的生命周期内保持断言状态)，物理层允许信号切换而无需等待lp\_clk\_ack。如果在初始链路启动期间进行此操作，强烈建议物理层保持pl\_clk\_req断言，直到状态从Reset转换到不允许门控时钟的状态为止。

![](UCIE_AI_assets/image-0007.png)

6. 物理层在从Reset或PM状态转到LinkError状态（当LinkError转换由物理层发生，而不是Adapter导致时）之前也必须执行此握手。它允许在状态改变之前断言pl\_clk\_req，在这种情况下，它必须保持断言状态，直到状态转换。在状态转换之后，还允许断言pl\_clk\_req，但在这种情况下，物理层必须等待lp\_clk\_ack，才能执行另一个状态转换。

7. 当状态为PM且远程链路伙伴请求PM退出时，物理层也必须执行此握手。要从Reset或PM状态退出到非LinkError状态，需要在状态改变之前断言pl\_clk\_req，在这种情况下，它必须保持断言状态，直到状态状态从Reset或PM转移。

8. 当门控时钟处于Reset状态时，由于pl\_inband\_pres=1，依赖动态门控时钟来节省功耗的 Adapter必须在门控时钟状态下等待。物理层将在转换pl\_inband\_pres时请求时钟门控制退出，Adapter必须在请求lp\_state\_req = active之前等待pl\_inband\_pres断言。如果pl\_inband\_pres在pl\_state\_sts = RESET时de-assert，则允许Adapter在将lp\_state\_req移至NOP后返回时钟门控状态。

9. 物理层也必须为发送到Adapter的边带通信执行此握手。在对pl\_cfg转换进行握手时，物理层必须等待lp\_clk\_ack才能更改pl\_cfg或pl\_cfg\_vld。因为对于一个分组传输，pl\_cfg可能有多个转换，所以必须确保在传输开始之前，Adapter时钟已经开启。

Data Transfer

当Adapter向物理层发送数据时，在断言lp\_irdy、pl\_trdy和lp\_valid时传输数据。图10-3展示了数据从Adapter传输到物理层的示例。数据在时钟周期1、2和5上传输。除非物理层明确保证，否则Adapter不应该假设pl\_trdy什么时候可以de-assert，或者在再次断言之前，它会保持多少个de-assert周期。

如果一个flit传输需要多个时钟周期，Adapter不允许在flit传输中间插入气泡。这意味着lp\_valid和lp\_irdy必须持续断言，直到flit传输完成。当然，由于pl\_trdy de-assert，数据传输可能会阻塞。

![](UCIE_AI_assets/image-0008.png)

在物理层向Adapter发送数据时，没有反压机制，每当断言pl\_valid时就传输数据。物理层允许在flit传输的中间插入气泡，并且Adapter必须能够处理。

注：允许使用lp\_irdy作为提前指示，表明有效数据即将发送，而物理层需要解除时钟门控，并在准备接收数据时断言pl\_trdy。图10-4和图10-5展示了两个例子。注意，pl\_trdy可能早在图10-4中的时钟周期1时就断言了。

![](UCIE_AI_assets/image-0009.png)

![](UCIE_AI_assets/image-0010.png)

RDI State Machine

![](UCIE_AI_assets/image-0011.png)

RDI bring up flow

图10-7展示了链路的第二阶段的示例流程，突出显示了RDI上的转换。这一阶段需要对RDI进行排序，以协调从RESET到active的状态转换。

1. 在物理层完成链路训练之后，它必须与Adapter进行pl\_clk\_req握手，并在RDI上反映pl\_inband\_pres=1。注：图中没有给出pl\_clk\_req握手。
2. 这是 Adapter请求活动状态的触发器。它必须执行前述的lp\_wake\_req握手。注：图中没有给出lp\_wake\_req握手。
3. 只有在采样lp\_state\_req = Active之后，物理层才必须向远程链路伙伴的物理层发送{LinkMgmt.RDI.Req.Active}边带消息。
4. 物理层必须响应{LinkMgmt.RDI.Req.Active}，使用{LinkMgmt.RDI.Rsp.Active}的边带消息{LinkMgmt.RDI.Rsp。只有在物理层从本地RDI采样lp\_state\_req = Active之后，才必须发送边带消息。
5. 一旦物理层发送和接收了{LinkMgmt.RDI.Rsp.Active}，必须将pl\_state\_sts转换为Active。
6. 这将打开 Adapter以过渡到bring up流程的stage 3。

![](UCIE_AI_assets/image-0012.png)

步骤3到5称为“Active Entry握手”，必须对每个进入active状态的入口执行。这里不考虑Active.PMNAK到active过渡，因为Active.PMNAK只是Active的子状态。

RDI PM flow

本节定义RDI PM进入、退出和中止flow的规则。L1和L2的规则相同，只是从L2退出是进入Reset状态，而从L1退出是进入Retrain状态。使用PM来表示L1或L2。“PM请求”的边带消息是{LinkMgmt.RDI.Req.L1}或{LinkMgmt.RDI.Req.L2}。"PM Response”边带消息是{LinkMgmt.RDI.Rsp.L1}或{LinkMgmt.RDI.Rsp.L2}。

- 无论哪种协议，PM入口或出口流在RDI上是对称的。一旦PM入口的条件满足，两个物理层都必须通过边带消息发出PM入口请求。一旦双方都收到有效的“PM Response”边带消息，PM entry就被认为是成功和完成的。图10-8展示了L1的示例流程。一旦RDI状态为PM，物理层可以将自身转换到节能状态(例如关闭PLL)。注意，边带逻辑和相应的锁相环需要保持在L1状态。
- 在Adapter向远程链接伙伴请求PM条目之前，Adapter中的所有 Adapter状态机(LSM)必须移动到相应的PM状态。PM中的Adapter LSM意味着Adapter的重试缓冲区必须是空的，并且不能有任何待调度的新flit(或Ack/Nak)。当Adapter向物理层请求PM入口时，主带上不应该有traffic。一旦RDI状态为PM并且边带上没有未完成的事务或响应，Adapter就允许对其边带逻辑进行时钟门控。在从链路转发侧带请求到Adapter之前，物理层必须进行pl\_clk\_req握手(如果pl\_clk\_req尚未断言或状态不是Active)。

![](UCIE_AI_assets/image-0013.png)

![](UCIE_AI_assets/image-0014.png)

2. Flit-Aware Die-to-Die Interface (FDI)

---

本节定义FDI接口的信号和功能。一个实例用于协议层到Adapter的连接。然而，一个Adapter可以使用多个FDI实例来承载多个协议栈，如图10-12。

![](UCIE_AI_assets/image-0015.png)

FDI信号如表10-3。所有信号与lclk同步。在表10-3中：

- pl\_\*表示信号从D2D Adapter到协议层。
- lp\_\*表示信号从协议层到D2D Adapter。

注意：使用与RDI相同的信号命名约定来强调RDI信号列表是FDI信号列表的一个子集。

![](UCIE_AI_assets/image-0016.png)

![](UCIE_AI_assets/image-0017.png)

![](UCIE_AI_assets/image-0018.png)

...

Interface reset requirements

FDI没有为复位定义一个单独的接口信号；然而，要求FDI两端的逻辑实体处于同一复位域，且两端的复位源于同一源。

Interface clocking requirements

FDI要求接口两端在同一个时钟域。当不支持Management Transport时，边带接口(\*cfg\*)的时钟域与主带信号相同。当支持Management Transport时，允许边带接口处于单独的Mgmt\_clk域。

在主数据路径上，协议层不能反压Adapter。

动态时钟门控

当pl\_state\_sts处于Reset、LinkReset、Disabled或PM状态时，Adapter和物理层允许动态时钟门控。注意，在LinkError状态下不允许门控时钟。对于UCIe的使用，如果目的是为处于错误状态的链路节省电力，则可以启用错误处理程序，以确保链接不会卡在LinkError状态中。

lp\_wake\_req/pl\_wake\_ack握手规则

协议层可以通过拉高lp\_wake\_req来请求移除Adapter的时钟门控。Adapter必须以pl\_wake\_ack (与lclk同步) 响应。

pl\_clk\_req/lp\_clk\_ack握手规则

Adapter允许在任何时候发起pl\_clk\_req/lp\_clk\_ack握手

Adapter拉高pl\_clk\_req请求协议层移除门控时钟。协议层拉高lp\_clk\_ack，表示门控时钟已经移除。

Data Transfer

当协议层向Adapter发送数据时，在lp\_irdy、pl\_trdy和lp\_valid都拉高时传输数据。图10-14展示了数据从协议层传到Adapter的示例。数据在时钟周期1、2和5上传输。

![](UCIE_AI_assets/image-0019.png)

Adapter向协议层发送数据时，没有反压机制，每当pl\_valid拉高时就传输数据。lp\_irdy可以提前拉高，表明有效数据即将发送。

pl\_flit\_cancel时序关系示例

本节的所有例子中，FDI的数据为64B，图中的“F0 Bytes”对应“Flit 0 Bytes”。

 

图10-15是延迟优化flit的pl\_flit\_cancel和pl\_data时序的例子，flit的CRC检查失败。在此示例中，Adapter通过在对应Flit half的最后一个数据块传输后一个时钟周期内断言pl\_flit\_cancel，从而取消了两个Flit half。允许Adapter在时钟周期5和6 de-assert pl\_valid，而不是取消该flit half。然而，这可能对Adapter中的物理设计timing margin有影响。pl\_flit\_cancel的使用允许Adapter执行CRC检查，而无需将CRC逻辑置于数据流的关键时序路径中，从而实现更高频率。在示例中，在replay flow之后，整个flit被传输到协议层，因为CRC检查通过。

![](UCIE_AI_assets/image-0020.png)

图10-16和图10-17展示了延迟优化flit的pl\_flit\_cancel和pl\_data在第二个flit CRC检查失败时时序关系的两种可能实现。在这两种情况下，flit的前一半由协议层消费，因为 Adapter没有取消它(在时钟周期3和4上传输的数据)。

![](UCIE_AI_assets/image-0021.png)

 

在第一种情况下(图10-16)，在replay之后，CRC通过，Adapter通过断言pl\_flit\_cancel来确保协议层不会再次消费前一半。在这种情况下，pl\_valid对整个flit进行断言，但只消耗了后一半，因为前一半在时钟周期(n+2)上被取消了。

 

在第二种情况下(图10-17)，在replay之后，CRC通过了，Adapter通过断言pl\_valid来确保协议层不会再次使用前一半。

图10-18展示了一个标准256B Flit的示例。在这种情况下，CRC字节被打包到Flit的末尾，因此如果其中任意一半出现CRC错误，整个Flit会被取消。在replay之后，CRC通过，整个Flit被发送到协议层。

![](UCIE_AI_assets/image-0022.png)

FDI State Machine

FDI状态机和RDI状态机一样。

![](UCIE_AI_assets/image-0023.png)

Rx\_active\_req/Sts握手

当Adapter LSM暴露给协议层时，Adapter能够在FDI上使用边带信息来协商进入Active状态。由于边带链路的运行速度比主带链路慢，Adapter需要保证协议层的接收器在响应来自远程链路伙伴的进入Active状态请求之前已经处于Active状态(尽管pl\_state\_sts还没转到Active)。Rx\_active\_req/sts的握手可以实现这一点。

 

当在UCIe上传输CXL协议时，ARB/MUX的功能是通过Adapter实现的并且CXL vLSM将会在FDI上可见。尽管ALMP在主带上传输，连接到协议层的接口依旧是FDI并且其遵循Rx\_active\_req/sts的握手规则。

 

Rx\_active\_req/sts握手规则如下：

1.Adapter(或ARB/MUX)拉高pl\_rx\_active\_req信号以触发协议层打开其接收端的数据路径来接收协议数据或Flit。此信号不影响发送端的数据路径(其必须等待pl\_state\_sts移到Active且依照pl\_trdy的规则)。pl\_rx\_active\_req只应在lp\_rx\_active\_sts=0且pl\_state\_sts处于Reset、Retrain或Active时有一个上升沿。

2.协议层在pl\_rx\_active\_req拉高且当其准备好接收数据时拉高lp\_rx\_active\_sts。在拉高lp\_rx\_active\_sts和拉高lp\_rx\_active\_sts之间需要至少一个时钟周期的间隔，以避免出现组合环。

3.当pl\_rx\_active\_req=1且lp\_rx\_active\_sts=1时，且如果pl\_state\_sts处于Reset、Retrain或Active时，接收器将处于Active状态。

4.pl\_rx\_active\_req只应在lp\_rx\_active\_sts=1时有一个下降沿。这必须触发协议层拉低lp\_rx\_active\_sts，这样完成了接收器从active状态的转换。

5.为了从Active状态平稳退出(如退出到PM，Retrain，LinkReset或Disabled状态)，pl\_rx\_active\_req和lp\_rx\_active\_sts都需要在pl\_state\_sts从Active转到其他状态之前拉低。

6.当pl\_state\_sts=Active时，如果pl\_rx\_active\_req=0，Adapter需要保证协议层将不会发送任何的Flit(例如，如果Adapter LSM或RDI处于Retrain状态时，但vLSM向协议层暴露的状态是Active，则可能发生这种情况)。因此，即使FDI上的状态始终保持Active状态，也允许执行此握手。

7.对于从Active状态到LinkError状态的转换，允许在pl\_rx\_active\_req拉低之前把pl\_state\_sts转移到LinkError状态，但是需要在pl\_state\_sts从LinkError转到其他状态之后方能把pl\_rx\_active\_req与lp\_rx\_active\_sts都拉低。

FDI Bring up flow

图10-20展示了链路bring up的stage 3，突出了FDI上的变化。此阶段需要在FDI上执行与链路状态从Reset转到Active相关的流程。如果使用了多个协议栈或ARB/MUX，对于每一个独立的协议栈都需要单独地执行相同的流程。在FDI上的流程将会以Adapter 0 LSM上的边带信号编码的方式讲述，对于Adapter 1 LSM则为Adapter 1发送相应的边带信号到其远程链路伙伴。

1.当Adapter在RDI上完成了转换到Active状态并且与远程链路伙伴成功实现参数协商后，其需要与协议层执行pl\_clk\_req握手并且在FDI上反映pl\_inband\_pres=1。注意，pl\_clk\_req握手过程并不会在图10-20中展示。

2.此为触发协议层请求转换到Active。允许协议层在请求转换到Active状态前等待pl\_protocol\_vld=1。其需要依照前述的lp\_wake\_req握手过程。注意，lp\_wake\_req握手流程不在图10-20中展示。

3.当采样到lp\_state\_req=Active后，Adapter需要在边带上向远程链路伙伴发送{LinkMgmt.Adapter0.Req.Active}。

4.Adapter需要在保证协议层接收器准备好时，以边带信号{LinkMgmt.Adapter.Rsp.Active}在边带上响应边带信号{LinkMgmt.Adapter.Req.Active}。边带信号{{LinkMgmt.Adapter0.Rsp.Active}需要在Adapter采样到pl\_rx\_active\_req=lp\_rx\_active\_sts=1时。如前所述，pl\_clk\_req握手也适用于pl\_rx\_active\_req；允许Adapter在bring up流程中保持pl\_clk\_req拉高(当其被pl\_inband\_pres拉高之后)。

5.如果没有使用ARB/MUX，当Adapter收到并发送了边带信号{LinkMgmt.Adapter0.Rsp.Active}之后，其需要把pl\_state\_sts转换为协议层的Active，并且可以开始传输Flit。

6. 如果使用了ARB/MUX，边带消息{LinkMgmt.Adapter0.Rsp.Active}的发送与接收将会使得ARB/MUX在主带上执行ALMP交换，并且最终把vLSM状态转移到Active。

 

上述步骤3到步骤6构成了FDI上的"Active Entry Handshake"，并且需要为每一次进入Active状态都执行一次。

![](UCIE_AI_assets/image-0024.png)

FDI PM Flow

此部分描述FDI的PM状态的进入与退出流程。这些规则对于L1或L2状态是相同的。退出L1是从Retrain进入到Active状态，退出L2则是从Reset再进入到Active状态。本节以L1为例介绍。“PM request”边带消息是{LinkMgmt.Adapter\*.Req.L1}或{LinkMgmt.Adapter\*.Req.L2}。“PM response”边带消息是{LinkMgmt.Adapter\*.Rsp.L1}或{LinkMgmt.Adapter\*.Rsp.L2}。在FDI上的流程会以Adapter 0 LSM上的边带message编码的方式介绍，对于Adapter 1 LSM则为Adapter 1发送相应的边带message到其远程链路伙伴。

 

- 在满足空闲时间标准后，协议层通过FDI请求进入PM。空闲时间的标准取决于实现。对于PCIe和CXL.io协议，当使用Adapter的retry buffer时，PM DLLP不用于协商PM的进入/退出。

- 如果在UCIe Flit模式下，则ARB/MUX存在于D2D Adapter中，并且它遵循CXL规范（256B Flit模式）的规则将vLSM带到相应的PM状态。注意，即使对于CXL 68B Flit，也使用与256B Flit相同的ALMP规则。这是UCIe的一个简化，因为ALMP总是经过retry buffer。一旦vLSM处于PM状态，ARB/MUX请求Adapter链路状态机进入相应的PM状态。Adapter链路状态机向PM的转换遵循与下面介绍的协议层和Adapter相同的规则。

- 如果协商为CXL或PCIe协议，则只有上行端口（UP）可以发起PM。这是使用从UP Adapter到下游端口（DP）Adapter的边带消息完成的。DP Adapter不能发起进入PM。CXL和PCIe协议需要PM支持。一旦UP收到有效的“PM Response”边带消息，PM条目就被认为是成功和完成的。CXL或PCIe协议的PM Entry在FDI和Adapter上的流程示例如图10-21。一旦所有协议层的FDI状态为PM，Adapter就可以请求在RDI上进行PM转换。

![](UCIE_AI_assets/image-0025.png)

- 如果协商为streaming协议，或者UCIe是Raw Format，或者在没有CXL或PCIe的主带上协商了管理传输协议，那么一旦进入PM的条件满足，双方Adapter必须通过边带消息发出PM请求。一旦双方都收到了有效的“PM Response”边带消息，PM entry就被认为是成功完成的。图10-22展示了对称协议的流程。一旦所有协议层的FDI状态为PM，Adapter就可以请求RDI上的PM转换。

- 协议层通过将lp\_state\_req转换为L1或L2，在阻塞任何新的协议层Flit传输后，请求进入PM。一旦发出请求，协议层不能改变该请求，直到它在pl\_state\_sts上观察到相应的PM状态、Retrain、Active.PMNAK或LinkError状态；除非是PCIe或CXL的DP协议层。一旦FDI状态被决定，Adapter必须首先将其恢复到Active状态，然后再处理来自协议层的新的PM请求。

- 如果结果是PM，并且协议层需要退出PM（或者有一个pending的协议层active请求来自远程链路伙伴），那么协议层必须通过请求lp\_state\_req = Active来启动FDI的PM退出流程。所有PM相关的握手必须在此之前完成(对于CXL/PCIe协议，这是当UP收到有效的“PM Response”边带消息时。对于对称协议，这是当双方Adapter收到有效的“PM Response”边带消息时)。

- 如果结果为Active.PMNAK，协议层必须在FDI上发起Active请求。一旦状态转移到Active，协议层被允许重新请求PM（如果仍满足PM进入的条件）。图10-23展示了PM abort流程。PM请求可以来自任何一方，这取决于配置。协议层必须在Active或Active.PMNAK状态下继续接收协议Flit。

- 允许PCIe或CXL的DP协议层将请求从PM更改为Active，而无需等待PM或active.PMNAK（DP FDI永远不会有pl\_state\_sts=active.PMNAK，因为它不发送PM request边带消息)；然而，如果在协议层更改其请求时，Adapter处于提交PM的过程中，则仍然有可能启动一个stallreq/ack并完成PM。这种情况下，协议层将看到pl\_state\_sts转换到PM，并允许继续请求新的状态请求。

- 如果结果为LinkError，则链路已断开，并复位任何outstanding的PM握手。

![](UCIE_AI_assets/image-0026.png)

- Adapter（对CXL或PCIe协议仅适用于UP端口），一旦在lp\_state\_req上采样PM请求，并与相应的协议层完成StallReq/Ack握手，且其retry buffer中没有请求PM的协议层Flit（所有pending的Ack都已收到），就会启动“PM request”边带消息。

- 如果Adapter LSM在等待“PM响应”边带消息时移动到Retrain，则它必须等待响应。一旦收到响应，它必须在请求新的PM之前转回Active状态。注意，向active的转换需要与远程链接伙伴进行active握手，这将导致远程伙伴退出PM。如果Adapter LSM在转换到Retrain之后收到“PM Request”边带消息，它必须立即使用{LinkMgmt.Adapter0.Rsp.PMNAK}进行响应。

 

注意：观察链路重训练的远程链路伙伴的精确时间是未知的；因此，对于这种情况，更安全的做法是转到active状态，并在必要时重做PM握手。在某些情况下，可能存在从PM退出并重新进入PM的小概率。

 

- 一旦Adapter接收到“PM请求”边带消息，它必须在2us内响应（时间仅在Adapter LSM处于active状态时计算）：

-如果其本地协议层在请求PM，它必须在与其协议层完成StallReq/Ack握手并且 retry buffer为空之后响应相应的“PM响应”边带消息。如果当前状态不是PM，则必须在响应边带消息后将pl\_state\_sts转换为PM。

-如果当前pl\_state\_sts = PM，则必须以“PM Response”边带消息响应。

-如果pl\_state\_sts = Active和lp\_state\_req = Active，在收到“PM请求”边带消息后保持这种方式**1us**，它必须响应{LinkMgmt.Adapter0.Rsp.PMNAK}边带消息。只有在所有相关状态机处Active状态时才计算时间。

- 如果Adapter收到“PM响应”边带消息，则必须将其本地FDI上的pl\_state\_sts转换为PM（如果当前处于Active）。

- 如果Adapter收到{LinkMgmt.Adapter0.Rsp.PMNAK}边带消息，它必须将本地FDI上的pl\_state\_sts转为Active.PMNAK(如果当前处于Active)。如果不处于Active，则不需要执行任何操作。允许在收到{LinkMgmt.Adapter0.Rsp.PMNAK}后至少2us retry PM握手（如果满足PM entry的条件）。或者如果它从远程链接伙伴那里收到了“PM请求”边带消息。

- PM退出由协议层在FDI上发起Active请求。RDI处于Active状态后，通过在边带上执行active握手来触发Adapter启动PM退出。图10-24显示了当Adapter LSM暴露时，PM退出FDI的流程。

-PM退出握手完成需要两个Adapter发送和接收{LinkMgmt.Adapter0.Rsp.Active}边带消息。完成此操作后，允许将Adapter LSM转为Active状态。

-如果pl\_state\_sts = PM并且收到{LinkMgmt.Adapter0.Req.Active}消息，Adapter必须发起与协议层的pl\_clk\_req握手，并将Adapter LSM转换为Retrain（对于L2退出，转换为Reset）。这必须触发协议层请求lp\_state\_req上的active，这反过来触发Adapter发送{LinkMgmt.Adapter0.Req.Active}边带消息发送给远程链路伙伴。

![](UCIE_AI_assets/image-0027.png)

3. Common rules for FDI and RDI

---

本节介绍FDI和RDI的通用规则，有任何的差异也会指出。上层（upper layer）指的是RDI的Adapter，以及FDI的协议层。下层（lower layer）是指RDI的物理层，FDI的Adapter。

 

因为Active.PMNAK是Active的子状态，适用于Active的所有规则也适用于Active.PMNAK;但不能从Active.PMNAK直接转到L1或L2，因为规则要求上层在再次请求PM之前请求转换到Active状态。

Byte Mapping for FDI and RDI

CXL.io Standard 256B Start Header Flit如图10-25。当数据宽度为64字节时，每个flit通过FDI或RDI进行4次数据传输。每个数据传输都称为一个Flit Chunk，在整个flit传输中按递增顺序编号。

![](UCIE_AI_assets/image-0028.png)

对于每次数据传输，对应flit的最低有效字节映射到FDI(或RDI)上的第0字节，flit的下一个字节映射到FDI(或RDI)上的第1字节，以此类推。在每个字节中，flit的字节的第0位映射到FDI(或RDI)上对应字节的第0位，以此类推。同样的映射适用于发送和接收方向。

 

例如，在Transfer 0中，该flit的第0字节映射到FDI(或RDI)的第0字节，该flit的第1字节映射到第1字节，以此类推。在transfer 1中，flit的第64字节映射到FDI(或RDI)的第0字节，flit的第65字节映射到FDI(或RDI)的第1字节，以此类推。如图10-26。

![](UCIE_AI_assets/image-0029.png)

 

如果FDI或RDI数据路径的宽度增加(或减少)，字节映射遵循相同的约定，即将flit字节的顺序递增映射到FDI(或RDI)字节的顺序递增。

 

接口的操作频率和数据宽度决定了FDI(或RDI)接口持续的最大带宽。例如，一个时钟频率为2 GHz的64B数据通路可以支持一个16 GT/s链路的高级封装配置。类似地，对于高级封装，要扩展到32 GT/s的链路速度，一个运行在2 GHz的128B数据通路将能够支持最大链路带宽。

 

对于多模块配置，发送或接收方向的FDI(或RDI)字节映射不会改变。物理层中的MMPL逻辑负责确保将字节按正确的顺序传输到正确的模块。为了解决模块命名约定等而进行的任何字节调整或重排都是MMPL逻辑的责任。

 

Stallreq/Ack Mechanism

Stallreq/ack机制被下层用于中断上层在Flit边界处的Flit传输。在RDI上，当从Active退出到Retrain、PM、LinkReset或Disabled状态时，必须使用Stallreq/ack机制。在FDI上，对于UCIe Raw Mode，当从Active退出到Retrain、PM、LinkReset或Disabled状态时，必须使用Stallreq/ack机制。在FDI上，对于UCIe Flit Mode，当从Active退出到PM时，必须使用Stallreq/ack机制。对于UCIe Flit Mode下从Active退出到其他状态时，Adapter只需要在状态转换前在Flit边界上拉低pl\_trdy信号即可。

 

对于所有的FDI与RDI的实现，Stallreq/ack机制都是强制实现的。lp\_stallack的拉高表明上层已经在Flit对齐边界上暂停了其流水线。

 

pl\_stallreq/lp\_stallack握手流程是一个four-phase的流程：

1.pl\_stallreq和lp\_stallack需要在domain reset退出前拉低。

2.只有在lp\_stallack为低时，pl\_stallreq才能拉高。

3.只有在lp\_stallack为高或者domain处于reset时，pl\_stallreq才能拉低。

4.lp\_stallack信号需要在pl\_stallreq拉高时发起一个上升沿。

5.lp\_stallack信号需要在pl\_stallreq拉低时或domain处于复位状态时发起下降沿。

6.当lp\_stallack拉高时，lp\_valid信号和lp\_irdy信号都需要拉低。

7.当pl\_stallreq拉高时，在接口上的任何数据都需要被物理层接收，直到lp\_stallack的上升沿。pl\_trdy并不需要持续拉高。

8.pl\_stallreq与lp\_stallack之间的逻辑路径必须包含至少一个触发器以防止组合循环。

9.一个完整的stallreq/stallack握手流程定义为完成所有的四个步骤：pl\_stallreq的上升沿，lp\_stallack的上升沿，pl\_stallreq的下降沿，lp\_stallack的下降沿。

10.强烈建议上层实现为lp\_stallack提供一个global free running时钟，这样即使其他逻辑处于门控时钟的条件下也能完成握手。

 

为了避免性能损失，建议在上述所有条件都满足时尽快完成握手。

State Request and Status

表10-4描述了lower layer在每一个接口状态时所考虑的请求。上层需要考虑接口状态，进行必要的修改。

 

在表10-4中横向的为请求，纵向的为状态。

- YES：表明此请求被物理层考虑进行下一次转换
- N/A：不适用
- Ignore：表明此请求被忽略并且对于下一次状态转换没有影响

![](UCIE_AI_assets/image-0030.png)

**Reset State rules**

Reset状态可以通过拉低接口reset信号或从LinkReset/Disable/LinkError/L2状态进入。在Reset状态，物理层允许开始初始化/链路训练的流程。

 

在上层发出请求之前，pl\_state\_sts不允许退出Reset状态。上层通过把lp\_state\_req信号从NOP编码值改为被允许的下一个状态编码值来请求从复位状态退出。

 

Reset状态转换的规则如下：

1.Reset -> Active：当观察到lp\_state\_req == Reset(NOP)至少持续一个周期且pl\_state\_sts指示Reset然后观察到lp\_state\_req == Active之后，下层将会触发转到Active状态。只有在进入Active状态的握手过程在链路上完成之后，才算转换到Active状态。对于RDI，当物理层与对端物理层发送并且接收到了回应的边带信息之后则视为转换完成。对于Adapter LSM，当Adapter与对端Adapter发送并且接收到了回应的边带信息之后则视为转换完成。对于ARB/MUX，当ARB/MUX与对端ARB/MUX发送并且收到了Active Status ALMP之后则视为转换完成。

2.Reset -> LinkReset：当观察到lp\_state\_req == Reset(NOP) 至少一个周期且pl\_state\_sts指示Reset然后观察到lp\_state\_req == LinkReset之后或收到来自远程链路伙伴发送的相关请求边带信息之后，下层将会触发转换到LinkReset状态。下层允许通过Active状态转到LinkReset状态，这种情况需要执行相应的Active退出流程。

3.Reset -> Disabled：当观察到lp\_state\_req == Reset(NOP) 至少一个周期且pl\_state\_sts指示Reset然后观察到lp\_state\_req == Disabled之后或收到来自远程链路伙伴发送的相关请求边带信息之后，下层将会触发转换到Disabled状态。下层允许通过Active状态转换到Disabled状态，这种情况需要执行相应的Active状态退出流程。

4.Reset -> LinkError：下层观察内部请求转换到LinkError的情况或lp\_linkerror信号的拉高以决定是否转换到LinkError。对于RDI，如果收到来自远程链路伙伴的相关请求的边带信号，则启动转换流程。

**Active State rules**

Active状态转换到其他状态的规则如下：

1. Active -> Retrain：当观察到lp\_state\_req == Retrain或当pl\_state\_sts == Active时收到来自内部发起的retrain请求，下层将会转到Retrain状态。此规则不适用于暴露于FDI上的CXL vLSM(使用Adapter执行重传的CXL Flit Mode时)。

2. Active->L1：当物理层处于Active状态时且进入PM的条件满足时，观察到lp\_state\_req == L1就可以进入L1状态。

3. Active->L2：当物理层处于Active状态时且进入PM的条件满足时，观察到lp\_state\_req == L2就可以进入L2状态。

 

允许有一个Active.PMNAK到Retrain/LinkReset/Disable/LinkError的转换，用于底层正在等待上层将请求改为active，并且相应的链路事件触发它的情况。不存在从Active.PMNAK状态过渡到L1或L2的场景。

**PM Entry/Exit rules**

参照FDI与RDI中描述的PM进入与退出流程。

 

**Retrain State rules**

如果发生了下列事件，Adapter将会在RDI上请求Retrain：

1. 当链路处于Active状态时，软件写入了Retrain bit。

2. 检测到的CRC错误或奇偶校验错误超出了阈值。决定这一点的算法是具体实现的。

3. 协议层请求Retrain（只适用于Raw Format）。

4. 其他实现的具体情况。

 

如果发生了下列事件，物理层将会在RDI上请求Retrain：

1. 检测到framing错误。

2. 远程物理层请求进入Retrain状态。

3. Adapter请求进入Retrain状态。

 

协议层不需要在FDI上请求进入Retrain，除非UCIe运行在Raw Format上。

 

RDI上的Retrain状态转换需要传播到Adapter LSM上。UCIe链路的Retrain状态转换不需要传播到CXL vLSM上。在进入到Retrain之后，UCIe Retimer的credit计数器需要复位到链路状态初始化时宣布的数值。Retimer需要在进入Retrain时转存或清空其正在传输的Flit或其内部传输缓冲区，并且其还需要触发远程UCIe链路的Retrain转换(触发过程通过封装外互联进行)。

 

进入Retrain状态将会复位相应状态机的电源管理状态，如果需要进入功耗管理状态，则其需要在接口进入Active之后重新开始进入PM的流程。如果有一个未完成的PM请求需要返回PM回应，则相应的状态机需要执行进入Active状态的握手流程以使当前状态机返回Active状态。

 

Retrain状态转换依照下列流程：

1.Retrain->Active：如果从L1状态进入的Retrain状态，底层将会在pl\_state\_sts == Retrain时观察到lp\_state\_req == Active之后执行进入Active状态的握手流程。如果从Active状态进入的Retrain状态，底层只会在观察到lp\_state\_req发生NOP->Active转变时开始执行握手流程。当进入Active状态的握手流程完成之后，底层将会转换进入到Active状态。在RDI上从Retrain状态退出到Active状态需要在物理层上完成进入Active状态握手流程。在FDI上从Retrain状态退出到Active状态需要确保RDI回到Active状态并且在Adapter上完成进入Active状态握手流程。

2.过渡状态：底层允许在pl\_state\_sts == retrain时观察到lp\_state\_req == LinkReset或lp\_state\_req == Disabled之后转换到Active状态。在进入了Active状态之后，允许底层转换到具体请求进入的状态。

 

注：之所以需要等待NOP->Active的转换，是因为要确保上层拥有一定的延迟进入Active状态的时间，以防万一出现等待其他的相关的边带握手信号传输情况。(例如奇偶校验相关的握手传输)

**LinkReset State rules**

LinkReset用于复位flow，用来跨UCIe链路传递设备/链路复位。(与PCIe中的HotReset相同，协议层必须使用它来传输SBR到设备)

 

在观察到来自协议层的LinkReset请求、接收到来自远程链路伙伴发来的请求进入LinkReset边带信号或其他具体实现的进入情况时，Adapter将会触发进入LinkReset的状态。实现时需要尽量在转到LinkReset状态时消耗尽Retry Buffer内的数据，但是需要保证不能超时。当FDI状态机进入到LinkReset后，协议层和Adapter需要排空其流水线和Retry Buffer。

如果所有FDI状态机和Adapter LSM都处于LinkReset状态，Adapter也需要触发RDI进入LinkReset状态。

 

LinkReset状态的转换规则如下：

1. LinkReset->Reset：底层将会依据内部发起的转到Reset状态的请求或在pl\_state\_sts == LinkReset且所有进入LinkReset状态的工作都完成之后检测到lp\_state\_req == LinkReset之后开始转换到Reset状态。

2. LinkReset->Disabled：底层将会在pl\_state\_sts == LinkReset时检测到lp\_state\_req == Disabled或依据内部发起的转换请求以开始转换到Disabled状态。

3. 过渡状态：PHY允许通过Reset状态作为过渡状态以进入LinkReset状态，这样的话，需要满足Reset退出的条件。

4. LinkReset->LinkError：底层将会在pl\_state\_sts == LinkReset时依据内部发起的转换请求或lp\_linkerror拉高以开始转换到LinkError状态。

**Disabled State rules**

当下列事件发生时，Adapter将会进入Disabled状态：

- 协议层请求进入Disabled状态
- 软件在对应的UCIe链路上写入Link Disable bit
- 远程链路伙伴通过边带消息请求进入Disabled状态
- 其他具体实现的情况

 

实现时必须尽量在转到Disabled状态时消耗尽Retry Buffer，但是要保证不能超时。当FDI状态机进入到Disabled之后，协议层和Adapter需要耗尽或清空其流水线与Flit的Retry Buffer。

 

如果所有FDI状态机和Adapter LSM都处于Disabled状态，Adapter也需要触发RDI进入Disabled状态。

 

Disabled状态的转换规则如下：

1. Disabled->Reset：底层将会依据内部请求或在pl\_state\_sts == Disabled且所有进入Disabled状态的工作都完成之后检测到lp\_state\_req == Active之后开始转到Reset状态。

2. Disabled->LinkError：物理层将会依据内部请求或在pl\_state\_sts == Disabled时观察到lp\_linkerror拉高以开始转换到LinkError状态。

**LinkError State rules**

在检测到内部LinkError或收到lp\_linkerror信号后，底层会进入LinkError状态。对于RDI，如果远程链路伙伴通过发送边带信号的方式请求进入LinkError状态时也会触发LinkError状态。在进入此状态前不需要完成stallreq/ack的握手过程。然而，对于LinkError状态不是最终停止状态的情况下，期望软件能够在清除错误状态寄存器之后重训练链路，并按照以下的规则：

- 如果底层决定执行pl\_stallreq/lp\_stallack握手，则其需要确保向上层持续地拉高pl\_trdy信号以耗尽正在传输的数据包。在底层存在无法纠正的内部错误下，这些数据包可能会被丢弃并且不会在链路上传输。
- 尽管pl\_trdy没有被拉高并且其在pl\_state\_sts上采样了至少一个时钟周期的LinkError，上层也需要在内部清理其数据路径。

 

底层需要在检测到有内部链路错误时进入LinkError状态，如：

Ø硬件捕捉到不可修正的错误或接收到来自上层的进入LinkError状态信号。

Ø远程链路终端请求进入LinkError状态。

 

LinkError状态的转换依照下列规则：

LinkError->Reset：当接收到内部的转移到Reset的请求(例如，拉高了复位信号，软件清除了触发错误的错误状态位)或在满足了转到Reset的条件且在pl\_state\_sts == LinkError时检测到lp\_state\_req == Active且lp\_linkerror=0之后，下层将会转到Reset。下层必须实现一个16ms的驻留时间以确保远程链路伙伴会由于超时而强行进入LinkError状态。(以覆盖发生了LinkError转换而sideband不起作用的情况)

**Common State rules**

此部分讲述从Active、Retrain、L1、L2状态退出到LinkReset、Disabled、LinkError状态的共同点。对于RDI，PM编码和规则对应于下面的L1。

需要遵循下列规则：

- [Active,Retrain,L1,L2]->LinkReset：下层通过观察到lp\_state\_req == LinkReset或内部请求转换到LinkReset或远程链路伙伴在边带发起LinkReset请求，从而转到LinkReset状态。
- [Active,Retrain,L1,L2]->Disabled：下层通过观察到lp\_state\_req == Disabled或在pl\_state\_sts == Active时内部请求转换到Disabled状态或远程链路伙伴在边带发起的进入Disabled请求，从而转到Disabled状态。
- [Active,Retrain,L1,L2]->LinkError：下层通过观察到lp\_linkerror拉高或内部请求转换到LinkError状态或远程链路伙伴在边带发起的进入LinkError请求，从而转到LinkError状态。RDI需要在把LinkError传播到所有Adapter LSM之前，进入到LinkError状态。

 

从状态机的视角来看，需要在相应状态传播到CXL vLSM之前先进入到LinkReset、Disabled、LinkError状态。这样保证了在从CXL vLSM的角度上认为这些状态处于“non-virtual”时依旧能够依照CXL的规则运行。

 

Adapter LSM可以转换到LinKReset或Disabled状态，而不需要RDI转换到相应的状态。在同一个物理链路/Adapter上运行的multi-protocol栈情况下，每一个协议栈都能够独立地进入这些状态，而不会在RDI上影响其他协议栈。

 

如果所有Adapter LSM已进入LinkReset/Disabled或LinkError状态，则RDI将会进入相应的状态。但如果Adapter LSM处于LinkError、Disabled或LinkReset状态的不同状态组合时，则RDI将会转到最高优先级的状态。状态的优先级从高到低排序如下：LinkError、Disabled、LinkRset。对于RDI上的LinkError/LinkReset/Disabled状态转换，物理层需要先启动相应的边带握手流程以讲远程链路伙伴转换到所需的状态。如果8ms之后没有从远程链路伙伴收到对此请求消息的响应，则RDI转到LinkError状态。

 

如果RDI转换到比当前Adapter LSM更高优先级的状态时，则其需要Adapter使用边带握手以将其传播到Adapter LSM，以确保与远程链路伙伴的状态转换。

 

在RDI从LinkError/LinkReset/Disabled转到Reset之后，物理层不能开始执行链路训练，除非其观察到来自Adapter的信号lp\_state\_req发生NOP->Active的转变或软件对Start Link Training bit写入1b。Adapter不能触发NOP->Active，除非其从协议层收到了此转换或来自内部的启动链路决定。如果协议层已经触发NOP->Active，Adapter需要在RDI上触发，尽管pl\_inband\_pres=0。因此如果协议层正在等待软件接入且期望阻止链路训练，其可以通过在FDI上延迟NOP->Active来实现。上层允许在给出了NOP->Active触发之后讲lp\_state\_req转换会NOP，以便在等待pl\_inband\_pres拉高时进行时钟门控。

Example flow diagrams

图10-30展示了进入与退出LinkReset的流程。在multi-protocol的场景下，允许每一个协议栈单独地进入LinkReset状态。RDI只在所有对应的Adapter LSM都处于LinkReset状态时才进入LinkReset状态。

![](UCIE_AI_assets/image-0031.png)

 

图10-31展示了协议层检测到不可纠正的内部错误时LinkError进入和退出的例子。

![](UCIE_AI_assets/image-0032.png)

 

图10-32展示了进入L2时在RDI上有Retrain的情况（即两个flow重叠），以及用于解决链路两侧状态的相应事件。

![](UCIE_AI_assets/image-0033.png)

 

RDI接口的L2退出示例：

![](UCIE_AI_assets/image-0034.png) 

参考： UCIe 2.0 spec

---

# 3. 芯片原力场UCIe专题系列（3）：从 NPU 到 SRAM，AI 芯片如何用 UCIe 跨裸片传输 64 B 数据？

> 来源：https://mp.weixin.qq.com/s/ek1jJGuxikJ6JRxq8EhKjw
> 作者：芯片原力场
> update 2026/12/20 20 : 33

一颗 AI 芯片上，Die A 的 NPU 算出 64 B 结果，要写到 Die B 的 SRAM。等这笔写请求到达 UCIe 接口时，它已经和另外两笔请求装进了同一个 256 B Flit。

如果把 Flit 加大到 512 B，甚至 1024 B，一次就能多带几笔请求。为什么不干脆做大一点？

【芯片原力场UCIe 系列专题】

[芯片原力场UCIe专题系列（1）：UCIe 架构解析：数据如何从一颗裸片传到另一颗？](https://mp.weixin.qq.com/s?__biz=MzY0MDYzODg5OQ==&mid=2247486256&idx=1&sn=013ef71e241079b6dcb3ee25055e0219&scene=21#wechat_redirect)

[芯片原力场UCIe专题系列（2）：UCIe 传输格式详解](https://mp.weixin.qq.com/s?__biz=MzY0MDYzODg5OQ==&mid=2247486278&idx=1&sn=c633442ae6629ba2a6ddcf0329cfb6ea&scene=21#wechat_redirect)

## 3.1 先跟着这 64 B 走一遍

三笔请求一共占 240 B。用 256 B 的 Flit，现在就能发。换成 512 B，立即发就用不到一半的空间。可要等下一笔，又得等多久？

先看中间那笔写请求 **W1** 走一遍，看看这 240 B 从哪儿来。图 1 左上角的 NPU 算完后，让 DMA 发起写操作。

![跨裸片写请求路径](UCIE_AI_assets/image-0035.png)

**图 1**W1 从计算裸片出发，经封装内互连，到达存储裸片。图中只画写请求方向。

两颗裸片各有一个 **NoC–UCIe Bridge**。在这个设计里，Bridge 承担 UCIe 协议层的功能。两端约定使用 Streaming 传输自定义 NoC 数据包，省去了先转成 PCIe TLP 的步骤。

Bridge 通过 FDI 把 Flit 交给 D2D Adapter，后者再通过 RDI 送往物理层（PHY）。

这条路径上有两次打包。第一次把写地址和数据装成 NoC Packet，第二次把几笔 Packet 装进 UCIe Flit。

## 3.2 DMA 怎么知道该往哪颗裸片写？

两颗裸片共用一个物理地址空间。DMA 发出 W1 时，给出的是系统地址 **0x8000\_1040**。根据地址选择出口的工作交给 NoC。

| 地址范围 | 目标设备 | 所属 Die |
| --- | --- | --- |
| 0x0000\_0000 ~ 0x0FFF\_FFFF | Local SRAM | Die A |
| 0x1000\_0000 ~ 0x1FFF\_FFFF | NPU Register | Die A |
| 0x8000\_0000 ~ 0x8FFF\_FFFF | Remote SRAM | Die B |
| 0x9000\_0000 ~ 0xFFFF\_FFFF | DDR | Die B |

### 3.2.1 地址的最高四位决定出口

下面只看 32 位地址范围内的译码。高四位为 8 的地址发往远端 SRAM，未单独列出的地址由 OTHER\_PORT 继续处理。

```
always_comb begin     case (addr[31:28])         4'h0: dst_port = LOCAL_SRAM;         4'h1: dst_port = NPU_REG;         4'h8: dst_port = UCIE_PORT;         default: dst_port = OTHER_PORT;     endcase end
```

0x8000\_1040 的最高四位是 8，命中 UCIE\_PORT。于是，NoC Router 将这笔写请求发往 Bridge。后面可以一直用事务号 **0x002B** 找到它。

| 属性 | 数值 |
| --- | --- |
| Operation | WRITE |
| Source ID | 0x03 |
| Destination ID | 0x12 |
| Transaction ID | 0x002B |
| Address | 0x8000\_1040 |
| Length | 64 B |
| Data | 0x00, 0x01, ... 0x3F |

为了在接收端逐字节核对，我们让数据从 0x00 递增到 0x3F。第一个字节应该落在目标地址，最后一个字节应该写到 0x8000\_107F。

## 3.3 B 的计算结果，为什么要传五拍？

Die B 收到数据后，要知道往哪里写、写多少、由谁发起，以及响应要回给哪笔请求。我们把这些信息放进一个 16 B 的 NoC 包头。

| 字段 | 位宽 | 内容 |
| --- | --- | --- |
| Opcode | 8 bit | WRITE |
| SrcID | 8 bit | 0x03 |
| DstID | 8 bit | 0x12 |
| Length | 8 bit | 64 |
| TxnID | 16 bit | 0x002B |
| Flags / Reserved | 16 bit | 属性信息 |
| Address | 64 bit | 0x8000\_1040 |
| 合计 | 128 bit | 16 B |

**16 B（Header）+ 64 B（Data）= 80 B**

假设 NoC 每拍传 128 bit，也就是 16 B。包头占第一拍，后四拍才是 NPU 的计算结果。SOP 和 EOP 分别标记一笔 Packet 的开始和结束。

![NoC五拍传输](UCIE_AI_assets/image-0036.png)

**图 2**依次发送 T0 至 T4。T0 的 SOP 为 1，T4 的 EOP 为 1，其余起止标记为 0。

### 3.3.1 同样叫 Flit，长度却不同

| 概念 | 本例大小 | 作用 |
| --- | --- | --- |
| NoC Flit | 16 B | NoC 内部传输单位 |
| NoC Packet | 80 B | 一笔完整的写请求 |
| UCIe Flit | 256 B | UCIe 链路传输和可靠性处理单位 |
| FDI Beat | 64 B | 片内接口每拍传输的数据量 |

前两行由这颗 SoC 的 NoC 设计决定。后两行描述本例的 UCIe 传输格式和片内接口。**Bridge 收到的是 80 B 一笔的请求，送出时却要按每拍 64 B 组织数据。** 它把包头放在哪儿，还得看 Flit 里哪些字节能用。

## 3.4 一个 256 B Flit，能放下几笔请求？

两端选择 Streaming 协议。先把六种格式放在一起，看看每种格式能留给上层多少空间。表中的“协议内容区”包括 NoC 自己的包头。

| 对比项目 | F1 | F2 | F3 |
| --- | --- | --- | --- |
| 格式 | Raw | 68B | End Header |
| FDI 每单元字节数 | 自定义 | 64 | 256 |
| 链路传输字节数 | 自定义 | 68 | 256 |
| 协议内容区 | 自定义 | 64B | 240B |
| Adapter Header | 无 | 2B | 2B |
| Adapter CRC | 无 | 2B | 4B |
| Reserved | 自定义 | 0B | 10B |
| 协议内容占比 | 100%\* | 94.12% | 93.75% |
| Adapter Retry 能力 | 不提供 | 支持 | 支持 |
| 128B 提前消费 | 自定义 | — | 否 |
| 最大速率超过32 GT/s | 可用 | 不支持 | 可用 |

| 对比项目 | F4 | F5 | F6 |
| --- | --- | --- | --- |
| 格式 | Start Header | 低延迟 | 低延迟增强 |
| FDI 每单元字节数 | 256 | 256 | 256 |
| 链路传输字节数 | 256 | 256 | 256 |
| 协议内容区 | 240B | 236B | 250B |
| Adapter Header | 2B | 2B | 2B |
| Adapter CRC | 4B | 4B | 4B |
| Reserved | 10B | 14B | 0B |
| 协议内容占比 | 93.75% | 92.19% | 97.66% |
| Adapter Retry 能力 | 支持 | 支持 | 支持 |
| 128B 提前消费 | 否 | 是 | 是 |
| 最大速率超过32 GT/s | 可用 | 可用 | 可用 |

\* Raw 透传上层交出的全部字节。100% 只表示适配层没有再加格式开销。上层自己安排的头、校验或填充仍会占空间。表中的可用性还取决于两端能力和协商结果。

### 3.4.1 三笔请求正好是 240 B

标准格式 F3 和 F4 各有 240 B，装三笔刚好用完。F5 的 236 B 差了 4 B。F6 有 250 B，装完三笔还剩 10 B。这里先按整笔装入计算。

**只看能否装下三笔，F3 和 F4 已经够用。** 选 F6 还有一个好处。前 128 B 到齐，接收端就能先验一次 CRC。

| Byte Offset | 内容 | 大小 |
| --- | --- | --- |
| B0–1 | Flit Header | 2 B |
| B2–125 | Protocol Payload | 124 B |
| B126–127 | CRC0 | 2 B |
| B128–253 | Protocol Payload | 126 B |
| B254–255 | CRC1 | 2 B |
| 总计 |  | 256 B |

顺着字节编号看，前半段有 124 B 协议空间，后半段有 126 B。中间的 CRC0 把这两段隔开了。排在第二位的 W1 恰好会跨过这道边界。

## 3.5 Bridge 怎样把三笔请求拼起来？

假设初始化时，两端已经协商好 Format 6。下表列出本例的链路配置和本地 FDI 位宽。Bridge 按这套配置打包。

| 参数 | 配置 |
| --- | --- |
| Protocol | Streaming |
| Flit Format | Format 6 |
| Flit Size | 256 B |
| FDI Width | 512 bit |
| Retry | Enable |
| Stack | Stack 0 |

![发送端Bridge](UCIE_AI_assets/image-0037.png)

**图 3**发送端 Bridge 的一种实现。实线传送数据，虚线传送调度、配置和打包控制信息。

NoC 送来的 Packet 先进入 FIFO。调度器查看包头和远端可用的接收空间，再决定哪些包可以发送。本例的 Credit Manager 管理两端 Bridge 自己约定的接收额度。

| Packet | TxnID | 大小 |
| --- | --- | --- |
| W0 | 0x002A | 80 B |
| W1（我们跟踪的请求） | 0x002B | 80 B |
| W2 | 0x002C | 80 B |

此时 W0、W1、W2 都在队列里。打包器按顺序放入三笔请求，再填上约定的 10 B 空闲内容。Flit Buffer 按 FDI 位宽依次送出。

如果队列里只有 W1，后面一直没有新请求呢？本例允许超时后发送，接收端按双方约定识别空闲位置。**等多久才发，是 Bridge 设计者要做的选择。**

## 3.6 在 FDI 上找到 W1 的每个字节

前半段的 124 B 协议空间里，W0 先占了 80 B，W1 的包头又占 16 B。第一次遇到 CRC 时，W1 只来得及放入 **124 − 80 − 16 = 28 B** 数据。

![W1分包与校验边界](UCIE_AI_assets/image-0038.png)

**图 4**W1 的包头和数据分布在两个半段里。FH 为 Flit 头，Pad 为填充。图中窄字段已放大。

发送端 FDI 宽 512 bit，每次有效传输 64 B。一个 256 B Flit 分四次送完。把这四次传输记作 C1 到 C4，图中每行从左往右读。

![FDI字节布局](UCIE_AI_assets/image-0039.png)

**图 5**四行共 256 B。橙色是 W1 包头，蓝色是它的 64 B 数据。色块宽度按字节数绘制。

W1 的包头从 B82 开始，前 28 B 数据排在 B98–125，跳过 CRC0，后 36 B 数据排在 B128–163。C4 留给 W2 最后的 52 B、10 B 填充和 2 B CRC1 位置。

### 3.6.1 看到数据，怎样判断这一拍发出去了？

```
assign fdi_tx_fire = lp_irdy &&                      lp_valid &&                      pl_trdy;
```

在 lclk 上升沿，三个信号同时为高才算传输。本例没有反压，四拍的 lp\_stream 都是 04h，表示 Stack 0 的 Streaming。协议层给适配层留出 CRC 位置，CRC 值由适配层随后填写。

## 3.7 数据第 3 拍就齐了，为什么还要等到第 5 拍？

发送端 D2D Adapter 填入由它负责的头字段，生成 CRC0、CRC1，管理序列号，并为启用的 Retry 保留重放所需的信息。PHY 经 RDI 接到数据，完成 Lane 映射和物理传输。

在 Die B 上，我们从接收端 FDI 重新计时，用 R1 到 R4 表示连续接收的四拍。假设接收端支持 pl\_flit\_cancel。每个 128 B 半段传完后的下一拍，协议层要检查该半段有没有被取消。

![接收与取消时序](UCIE_AI_assets/image-0040.png)

**图 6**同一笔 W1 的两条接收路径。R3 既收到最后 36 B，又要判断前半段是否有效。

### 3.7.1 先看正常接收

R2 结束时，W1 的包头和前 28 B 数据已经到达。R3 收到剩下的 36 B，前半段也在这一拍确认有效。此时 W0 可以交付，W1 还得留在 Bridge 里。

R4 收完后半段，R5 才知道它是否被取消。**数据收齐和允许提交，差了两拍。** 若没有取消，Bridge 就能把 W1 作为一笔完整写请求发给本地 NoC。

### 3.7.2 如果 CRC1 出错

R5 取消后半段时，Bridge 留下已经有效的包头和前 28 B 数据，丢弃本次收到的后 36 B。发送端重放整个 Flit。接收适配层可在重放时压低前半段的 pl\_valid，也可以送出后再取消它。

这样，W0 只写一次。重放的后半段通过检查后，W1 用新收到的 36 B 补齐。

## 3.8 到了 Die B，数据落在哪个地址？

接收端从线上的字节恢复出上层的写请求。Adapter 校验传输，Bridge 解释自定义包头，地址和目的端口最终由片内互连使用。

| 接收模块 | 具体操作 |
| --- | --- |
| PHY | 恢复各 Lane 上的数据 |
| Adapter | 检查 CRC、序列号，处理重传 |
| FDI | 将 Flit 数据交给 Protocol Layer |
| Flit Unpacker | 提取自定义 NoC Packet |
| RX Packet FIFO | 缓存完整且有效的 Packet |
| NoC Bridge | 根据地址和 DstID 重新注入 NoC |
| NoC Router | 路由到 SRAM Controller |
| SRAM Controller | 执行实际写入 |

### 3.8.1 按事务号把收发两端对上

| 字段 | 恢复后的内容 |
| --- | --- |
| Opcode | WRITE |
| SrcID | 0x03 |
| DstID | 0x12 |
| TxnID | 0x002B |
| Address | 0x8000\_1040 |
| Data | 0x00 ~ 0x3F |

SRAM Controller 使用本地偏移地址。用系统地址减去远端 SRAM 基址即可。

**0x8000\_1040 − 0x8000\_0000 = 0x1040**

| SRAM Offset | 写入数据 |
| --- | --- |
| 0x1040 | 0x00 |
| 0x1041 | 0x01 |
| 0x1042 | 0x02 |
| … | … |
| 0x105C | 0x1C |
| … | … |
| 0x107F | 0x3F |

现在能核对 W1 了。0x1040 写入 0x00，0x107F 写入 0x3F，前后正好覆盖 64 B。还有个问题，发起这笔写的 DMA 收到什么信号才算完成？

## 3.9 链路已经确认，DMA 能报完成吗？

在这个例子里，DMA 要等目标 SRAM 完成写入并返回响应。即使 UCIe 链路已经确认收到了 Flit，数据也可能还在接收端 Bridge 的队列里。

![链路确认和写响应](UCIE_AI_assets/image-0041.png)

**图 7**链路确认止于两端适配层。写响应由目标端产生，再经反向路径送回 DMA。图中箭头间距不代表时延。

发送端 Adapter 可以依据链路确认回收相应的重传资源。DMA 则根据上层返回的事务号 0x002B，结束 W1。这是本例给自定义写协议规定的完成条件。

### 3.9.1 换个块长，同样三笔请求要传多少字节？

现在把 W0、W1、W2 放在一起。三笔共 240 B。假设两端也能选择 F2，每个 68 B Flit 只装 64 B 协议内容。即使允许 Packet 跨 Flit 连续排列，三笔也至少需要 4 个 Flit，在线路上占 **4 × 68 B = 272 B**。

F6 用一个 256 B Flit 就够了，比前面少传 16 B。小块也有自己的好处。如果只有 W1，F2 只要发送两块，共 136 B，F6 仍要发满 256 B。

可见，哪种格式省带宽，跟打包器封口时手里有几笔请求有关。如果把块长再翻一倍，能省下多少？

## 3.10 Flit 再大一倍，划算吗？

假设第四笔一直没来。立即发走三笔请求，240 B 协议内容占 256 B 的 **93.75%**，换成 512 B、1024 B，就只占 **46.88%、23.44%**。其中 NPU 真正算出的数据始终是 192 B。

### 3.10.1 如果总有数据可发呢？

假设每块开销固定为 6 B，装满时从 256 B 增到 512 B，协议空间占比从 97.66% 升至 98.83%，只多了 1.17 个百分点。为此要付出多少代价？

| 块长 | 积累时间 | 单块重传量 | 256 个条目的容量 |
| --- | --- | --- | --- |
| 64 B | 1 拍 | — | — |
| 68 B | — | 68 B | 17 KiB |
| 128 B | 2 拍 | — | — |
| 256 B | 4 拍 | 256 B | 64 KiB |
| 512 B | 8 拍 | 512 B | 128 KiB |
| 1024 B | 16 拍 | 1024 B | 256 KiB |

三列独立估算。每拍积累 64 B，按整块容量计时。出错只重传一块。Retry Buffer 固定存 256 块，不计元数据。512 B、1024 B 及其固定开销均为假设，横线表示未比较。

分段校验让 W0 提前交付，却没有缩小整块重传的代价。实际缓存条目数还取决于带宽、往返延迟和 ACK 周期。

### 3.10.2 大块数据还会让谁等？

![仲裁等待](UCIE_AI_assets/image-0042.png)

**图 8**一个不可抢占的发送机会。B 在第 1 拍结束后就绪，假设当前块结束后立刻轮到 B。

假设协议 A 正在传大块数据，协议 B 突然发来高优先级的一致性请求。若只能在 Flit 边界重新仲裁，每拍传 64 B，B 要等的时间就从 3 拍变成 7 拍或 15 拍。即使 B 的优先级最高，也不能打断正在发送的块。这会影响 QoS 和尾延迟。

回到 W1。三笔请求合计 240 B，256 B 刚好四拍送完，W0 还能提前交付。再考虑与 PCIe、CXL 既有布局的衔接，256 B 是合理的折中。换一组请求长度和到达间隔，最合算的块长也会变。
