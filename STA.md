<!-- toc-start -->

# 目录

[1. STA中 timing path、startpoint/endpoint、path group是什么](#1-sta中-timing-pathstartpointendpointpath-group是什么)  
　　[1.1 Timing path：从一条边，到一个"段"](#11-timing-path从一条边到一个段)  
　　[1.2 Startpoint 和 endpoint 到底长什么样](#12-startpoint-和-endpoint-到底长什么样)  
　　[1.3 Path group：按捕获时钟给路径分桶](#13-path-group按捕获时钟给路径分桶)  
　　[1.4 实战里的几个判断要点](#14-实战里的几个判断要点)  
[2. STA分析中的timing borrow](#2-sta分析中的timing-borrow)  
　　[2.1 锁存器为什么能“借”出时间](#21-锁存器为什么能借出时间)  
　　[2.2 STA 里 borrow 是怎么算出来的](#22-sta-里-borrow-是怎么算出来的)  
　　[2.3 Borrow 不是万能药：hold、skew 与占空比的代价](#23-borrow-不是万能药holdskew-与占空比的代价)  
　　[2.4 工程实践：什么时候借、借多少](#24-工程实践什么时候借借多少)  

<!-- toc-end -->

---

# 1. STA中 timing path、startpoint/endpoint、path group是什么

> 来源：https://mp.weixin.qq.com/s/BzyQ3SglZei-uJZwpKY-yA
> 作者：最初的梦想
> update 2026/09/27 18 : 58

## 1.1 Timing path：从一条边，到一个"段"

在数字后端做静态时序分析（STA）时，整个设计会被展开成一张**时序图**：节点是 pin、port，边是单元延时弧和 net 延时。所谓的 `timing path`，就是这张图上从**起点**到**终点**的一条有向路径，用来描述一个信号必须在某个时钟沿之前/之后到达的完整传播过程。

![](STA_assets/image-0001.png)

一个标准寄存器到寄存器路径可以拆成三段：

1. **发射段**：从时钟源到发射寄存器的 clock pin。这一段决定信号什么时候被"打出去"。

2. **组合段**：从发射寄存器的 output（Q 端）经过组合逻辑和连线，到达捕获寄存器的 input（D 端）。

3. **捕获段**：从时钟源到捕获寄存器的 clock pin。这一段决定捕获沿什么时候来。

我们平时说的 setup 检查，本质上就是比较：

![T_{arrival} = T_{launch\_edge} + T_{clk\_launch} + T_{ck\rightarrow q} + T_{comb}](STA_assets/image-0002.png)

![T_{required} = T_{capture\_edge} - T_{setup}](STA_assets/image-0003.png)

只有当 ![T_{required} - T_{arrival} \geq 0](STA_assets/image-0004.png) 时，这条路径才算是过的。这里的起点不是任意一个 pin，而是**与时钟沿强绑定**的位置；终点也不是随便一个数据 pin，而是下一个时序单元要采样的地方。

## 1.2 Startpoint 和 endpoint 到底长什么样

![](STA_assets/image-0005.png)

很多人对 startpoint 和 endpoint 有误解，以为它们就是物理上的一根线。其实不然。在 PrimeTime、Tempus 这类工具里，startpoint 和 endpoint 是路径的**语义端点**，不是几何端点。

**Startpoint** 通常只有两类：

- 输入端口（input port）

- 时序单元被时钟驱动的 pin，比如寄存器或 latch 的 CK、CLK 引脚

**Endpoint** 通常也只有两类：

- 输出端口（output port）

- 时序单元的数据输入 pin，比如寄存器的 D 端

输入端口作为 startpoint 时，必须靠 `set\_input\_delay -clock` 给出一个相对于某个时钟的锚定时间；输出端口作为 endpoint 时，必须靠 `set\_output\_delay -clock` 给出外部要求的采样窗口。如果没有这两个约束，工具根本不知道该把这条路径往哪个时钟域里放，自然也算不出 slack。

同一个物理 pin 在不同路径里可能扮演不同角色。最典型的例子就是寄存器的 clock pin：对从时钟源到寄存器 clock pin 的**时钟路径**来说，这个 pin 是 endpoint；但对从该寄存器出发的**数据路径**来说，同一个 clock pin 又是 startpoint。这种"双重身份"经常让人在看 `report\_timing` 时产生困惑，本质上是因为路径类型变了。

## 1.3 Path group：按捕获时钟给路径分桶

![](STA_assets/image-0006.png)

当工具算完成千上万条 timing path 后，总需要一个**分类维度**来管理和优化。这个维度就是 `path group`。在 PrimeTime 的默认行为里，path group 是按**捕获时钟**来分的：同一条时钟域内的 reg2reg 路径会落在以该时钟命名的 group 里；跨时钟域路径则归到捕获端时钟对应的 group。

举个例子：路径由 `CLK\_A` 发射、被 `CLK\_B` 捕获，那么这条路径会被放进 `CLK\_B` 这个 path group。这个规则对排重和报违例非常关键，因为你不能只看总 WNS，而要打开每个 group 看各自的 worst path。

实际工程中常见的 group 大致有：

- **reg2reg**：最核心、数量最多，通常决定主频。

- **in2reg**：输入到寄存器，受 input delay 约束影响大。

- **reg2out**：寄存器到输出，受 output delay 约束影响大。

- **in2out**：纯组合穿通，往往被单独约束。

工具还允许用户用 `group\_path` 自定义分组。比如：

```tcl

group\_path -name CLK\_HIGH -weight 5

group\_path -name CLK\_LOW -weight 2

```

这里的 weight 是个容易踩坑的参数。它告诉优化器哪个 group 更值得花力气：高 weight 的 group 会得到更多优化资源；低 weight 的 group 即使还有 -30 ps 的 slack，也可能因为全局 WNS 看起来"还行"而被忽略。签核时如果只盯着总体 slack，很容易漏掉某个 weight 设置不合理的小 group。

## 1.4 实战里的几个判断要点

做 timing signoff 时，我通常会先跑一轮 `report\_timing -groups`，看看每个 group 的 worst slack 和 endpoint 分布，而不是直接看全局 TNS/WNS。因为有些路径看起来 slack 很大，其实是因为 group 分类错了，比如一条本该属于 `CLK\_A` 的跨时钟路径被错误地归到了 `CLK\_B`。

IO 路径是另一个重灾区。input delay 和 output delay 的数值直接决定 in2reg、reg2out 这两个 group 的松紧。如果约束给得太死，工具会把大量优化资源砸在 IO 上，反而让 reg2reg 的时序恶化；如果给得太松，芯片功能也许没问题，但接口时序会留不下 margin。

对于跨时钟域路径，最好显式声明为 false path 或 multicycle path，并单独建 group 管理。否则它们会被默认归到捕获时钟的 group 里，污染该 group 的时序报告，也让后端优化器做很多无用功。现代低功耗流程里，clock gating、level shifter、isolation cell 这类特殊路径也建议单独分组，方便在 signoff 阶段快速定位问题。

本文图片由AI辅助生成

---

# 2. STA分析中的timing borrow

> 来源：https://mp.weixin.qq.com/s/RB21zm6Q3__jJTElTz1J5w
> 作者：最初的梦想
> update 2026/10/25 12 : 47

## 2.1 锁存器为什么能“借”出时间

![](STA_assets/image-0007.png)

锁存器与触发器最大的不同，在于它有一段透明窗口。以正电平锁存器为例，当时钟为高电平时，输入端 ![D](STA_assets/image-0008.png) 到输出端 ![Q](STA_assets/image-0009.png) 几乎直通；只有时钟变低之后，![Q](STA_assets/image-0010.png) 才会锁存住 ![D](STA_assets/image-0011.png) 在下降沿附近的值。这个高电平区间就是透明窗口，宽度由时钟占空比决定。如果把时钟周期记为 ![T](STA_assets/image-0012.png)，占空比记为 ![d](STA_assets/image-0013.png)，那么透明窗口宽度就是 ![dT](STA_assets/image-0014.png)。

对组合逻辑来说，这意味着接收锁存器不再像边沿触发触发器那样，非得在时钟沿之前把数据送到位。只要数据能在透明窗口关闭之前到达，它就可以顺利通过；即便稍微晚一点，只要晚得不多，锁存器仍然可以“借用”下一个周期的时间，把有效锁存点从当前下降沿推到更晚的时刻。这个“晚得不多”的量就是 timing borrow。

借用时间的代价由谁来承担？显然是下游路径。假设数据在窗口关闭后才稳定下来，那么锁存器真正完成捕获、并把新的值送到 ![Q](STA_assets/image-0015.png) 端的时间，已经不再是下降沿，而是数据到达时刻。下游的组合逻辑因此少了一段可用时间。换句话说，timing borrow 本质上是把当前路径的 setup 压力转移到了后级路径，而不是凭空多出来的余量。

**关键公式**可以写成：

![T_{borrow} = \max(0,\ t_{arr} - t_{close})](STA_assets/image-0016.png)

其中 ![t_{arr}](STA_assets/image-0017.png) 是数据到达锁存器 ![D](STA_assets/image-0018.png) 端的实际时间，![t_{close}](STA_assets/image-0019.png) 是透明窗口关闭时刻。如果 ![t_{arr} \le t_{close}](STA_assets/image-0020.png)，借用量为零；一旦超过，差值就是被借走的时间。

## 2.2 STA 里 borrow 是怎么算出来的

![](STA_assets/image-0021.png)

在 STA 引擎看来，锁存器 borrow 的处理方式就是把一次 setup 检查拆成两段：第一段检查数据是否能在锁存器关闭前到达；第二段把实际锁存点当成新的发射点，继续往后做传播。

设前级发射沿在 ![t=0](STA_assets/image-0022.png)，组合逻辑延迟为 ![t_{comb}](STA_assets/image-0023.png)，锁存器透明窗口为 ![[0, dT]](STA_assets/image-0024.png)。数据到达时间为：

![t_{arr} = t_{clk\to Q} + t_{comb}](STA_assets/image-0025.png)

如果 ![t_{arr} \le dT](STA_assets/image-0026.png)，则锁存器在当前周期完成捕获，下游路径可用的完整时间为 ![T - dT + t_{arr}](STA_assets/image-0027.png)，也就是锁存器 ![Q](STA_assets/image-0028.png) 端随后即可开始驱动下级。如果 ![t_{arr} > dT](STA_assets/image-0029.png)，borrow 发生，借用量为 ![t_{arr} - dT](STA_assets/image-0030.png)。此时锁存器 ![Q](STA_assets/image-0031.png) 端真正开始驱动下级的时刻是 ![t_{arr} + t_{D\to Q}](STA_assets/image-0032.png)，而不是 ![dT + t_{D\to Q}](STA_assets/image-0033.png)。

实际工具并不会让 borrow 无限增长。设计人员和工艺库会通过 `set_max_time_borrow` 或库级属性来限制单级锁存器最多能借多少，通常这个值会小于不透明窗口，例如 ![0.25T \sim 0.35T](STA_assets/image-0034.png)。超过这个上限，STA 就会报 setup 违例。也就是说，borrow 只是把一条路径的违例“后移”，而不是消除；如果后级路径本身余量不足，整条链照样红灯。

borrow 还会影响时序报告的呈现方式。打开 PrimeTime 或 Tempus 的 latch report，你会看到两个关键量：`borrowed time` 和 `effective setup check`。前者表示当前路径实际借了多少，后者表示考虑 borrow 后下游路径被压缩的有效周期。分析时一定要同时看这两行，否则很容易误以为当前 latch 已经 clean，结果下游却挂了。

## 2.3 Borrow 不是万能药：hold、skew 与占空比的代价

很多人只记得 borrow 能缓解 setup，却忘了它对 hold 和时钟质量更敏感。对锁存器而言，hold 检查通常发生在透明窗口的开启沿：数据必须在 latch 刚刚打开之后继续稳定一段时间 ![t_{hold}](STA_assets/image-0035.png)，否则透明窗口内会出现毛刺或错误采样。用式子表达就是：

![t_{clk\to Q,min} + t_{comb,min} \ge t_{open} + t_{hold}](STA_assets/image-0036.png)

一旦 borrow 被加大，说明前级路径故意做得比较慢；但如果前级路径的 min delay 太小，锁存器刚打开时新数据就冲到 ![D](STA_assets/image-0037.png) 端，hold 违例会随之而来。所以在 latch-based 设计里，setup 和 hold 往往呈现跷跷板：你通过 borrow 放松 setup，就可能需要插入 delay cell 或调整逻辑来修 hold。

时钟占空比和抖动也是 borrow 的隐形杀手。透明窗口宽度 ![dT](STA_assets/image-0038.png) 直接决定了原始可借空间；如果时钟树在锁存器之间产生了占空比畸变，或者上升沿和下降沿到达时间不一致，那么 ![t_{open}](STA_assets/image-0039.png) 和 ![t_{close}](STA_assets/image-0040.png) 会相对移动。设想一个场景：锁存器的透明窗口本来应该是 ![0.5T](STA_assets/image-0041.png)，但因为 clock skew 导致下降沿提前了 50 ps，那么实际可借时间就少了 50 ps。在先进工艺下，这 50 ps 可能就是 setup 和 pass/fail 的分界线。

还有一个容易踩坑的地方是多级 latch 串联时的 borrow 叠加。第一级锁存器借走的时间会真实压缩第二级锁存器的可用时间，而第二级如果再借，就会继续向第三级转嫁。如果整条 latch 链都按照“最大 borrow”来设计，任何一个环节的时钟不确定性都会被放大。因此工程上常见做法是：对关键 borrow 路径单独设置 `set_max_time_borrow`，并留出 10% 到 15% 周期的 guard band，而不是让工具自由发挥。

## 2.4 工程实践：什么时候借、借多少

![](STA_assets/image-0042.png)

Timing borrow 最常见的应用场景，是用它来平衡半周期路径或流水线中的组合逻辑。比如一个处理器流水线段内有两段组合逻辑，前一段路径特别长、后一段比较短。在两段之间插入一个透明锁存器，让前一段适度 borrow 一点时间，后一段则利用剩余的完整半周期或更多时间，往往比单纯用触发器拆段更省面积、更省功耗。

另一个典型应用是脉冲锁存器（pulsed latch）。通过生成一个非常窄的透明脉冲，可以在保持类似触发器时序行为的同时，获得少量 borrow 能力。脉冲宽度通常只有 100 ps 到 300 ps 量级，可借空间很小，但足以吸收 clock skew 和局部工艺波动。这种设计在手机 SoC 的低功耗单元里不少见，因为它能在不增加太多复杂度的情况下，把寄存器数量降下来。

在 signoff 阶段，对待 borrow 最好的态度是“可控地借”。不要依赖工具自动借满，而是根据实际路径分布手动约束。具体做法包括：在 library 里对 latch cell 设定 `max_time_borrow`；在约束文件中对关键 latch 用 `set_max_time_borrow` 覆盖；对 borrow 路径跑单独的报告，确认下游 setup slack 仍然为正；同时检查 hold，避免因为 min delay 不足导致透明窗口内采样错误。如果一条路径的 borrow 超过半个周期，几乎可以肯定设计或约束出了问题，而不是找到了一个巧妙的时序优化。

本文图片由AI辅助生成
