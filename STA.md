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
[3. 建立/保持时间到底怎么来的？从触发器内部结构讲透](#3-建立保持时间到底怎么来的从触发器内部结构讲透)  
[4. Setup 和 hold，看的不是同一个沿](#4-setup-和-hold看的不是同一个沿)  

<!-- toc-end -->

---

# 专栏汇总
## STA 
> https://mp.weixin.qq.com/mp/appmsgalbum?__biz=Mzk0MTMxNzQwMg==&action=getalbum&album_id=4751959466286546949&subscene=159&subscene=&scenenote=https%3A%2F%2Fmp.weixin.qq.com%2Fs%2FGrmfn8BoJ3xFOir1khAQKQ&mid=2247483997&idx=1&nolastread=1#wechat_redirect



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

---

# 3. 建立/保持时间到底怎么来的？从触发器内部结构讲透

> 来源：https://mp.weixin.qq.com/s/mDkM-vBKB5Viu2CX-3M3cw
> 作者：青禾
> update 2026/11/29 11 : 37
> **已截图**

不是简单的理解两个定义，而是看清一场“数据 vs 时钟”的赛跑

结论：setup/hold 不是工艺厂随手定的两个数，而是触发器内部传输门、反相器和正反馈环路的物理约束。setup 是“数据要提前到，赶在时钟关门前把主锁存器的节点推到足够大的压差”；hold 是“时钟关门后，数据别急着变，别把刚锁住的值冲掉”。它们随 PVT 变化，STA 靠库表查，不靠公式硬算；hold 与频率无关，setup 随频率收紧。

▍ 01　一条 -0.02 ns 的 hold 违例

时序报告里躺着一条 hold 违例：-0.02 ns。讨论时有人说，这么小，降点频率就过去了；也有人说，后端再优化一下线延迟就行。只有负责 signoff 的同事坚持要修——因为 hold 和频率无关，降频根本救不了它。

后来在 FF corner、低温、高压的条件下复现了：同一条路径，在慢角看不出问题，在快角却因为数据来得太快、时钟关得太晚，把捕获触发器冲了。量产后如果赶上这批工艺和温度，就是批次性风险。

这件事说明一个道理：setup/hold 不是工具里可以随便调的参数，也不是“时序报告里的两个数字”，而是触发器能不能正确采样一个数据的物理边界。要真正理解它们，得把触发器拆开看。

同步设计的所有时序公式，都建立在“每个触发器都满足 setup/hold”这个前提上。这个前提一旦被打破，后面所有的功能、协议、状态机都失去了意义。

▍ 02　难点：四个反直觉

setup/hold 的定义只有两句话，但真正理解它，要跨过四个反直觉。

**难点一：它不是“数据稳定”，而是“内部节点建立压差”。**很多人以为 setup/hold 是“数据必须稳定”的时间要求。这只说对了一半。真正的要求是：数据要在触发器内部把主锁存器的节点推到足够大的电压差，让正反馈在时钟关门后能可靠地把它锁死。稳定只是表象，内部压差才是本质。

**难点二：hold 可以是负的。**有些标准单元的 hold time 是负的，于是有人觉得“负 hold 就不用管了”。负 hold 的真正含义是：数据可以在时钟沿之前就变化，只要不早于一个负的时间点。它仍然是一个约束，只是方向反过来；STA 仍然要按库里的值检查。

**难点三：setup 和 hold 怕的 corner 相反。**setup 最差通常在慢角（SS、低压、高温），因为数据路径慢，所以检查的是最远的路径，最大的路径都没有违例，最小的路径肯定不会违例；hold 最差通常在快角（FF、高压、低温），因为数据路径太快、时钟路径相对太慢，所以检擦的是最小的路径，同理，最小路径延迟最小。用同一个 corner 去签核 setup 和 hold，是常见的错误。先进工艺还可能出现温度反转，必须用 MCMM 多角多模签核。

**难点四：时钟路径会改变有效窗口。**时钟不是理想的。时钟树的 skew、transition、PLL jitter 都会改变“有效窗口”。STA 里的 clock uncertainty 不是工具随便加的余量，而是把这些物理效应折算成的一个可计算项。skew 对 setup 和 hold 的作用方向还相反。

▍ 03　原理：从触发器内部讲起

3.1 主从结构：两个锁存器 + 传输门

一个典型的 D 触发器由主锁存器、从锁存器和两组传输门组成。CLK=0 时，TG1 导通、TG2 断开，主锁存器透明，从锁存器保持；CLK=1 时，TG1 断开、TG2 导通，主锁存器保持，从锁存器透明。数据就在这两个状态之间被“接力”传下去。

![](STA_assets/image-0043.png)

图 1　主从 D 触发器：CLK=0 时主透明，CLK=1 时从透明

关键在那个“锁存器”三个字。它不是一根导线，而是两个反相器首尾相连构成的正反馈环。数据进来后，环路上的微小压差会被正反馈不断放大，最终锁成 0 或 1。setup/hold 的本质，就是保证这个放大过程有足够的时间和足够干净的起点。

3.2 setup：数据要在“关门”前建立压差

数据从 D 端进来，经过 TG1 和输入反相器，驱动主锁存器的内部节点。这个节点不是瞬间跳到 0 或 1 的，它需要给寄生电容充电，需要让正反馈环把压差建立起来。

如果数据来得足够早，主节点在时钟上升沿到来前就已经有足够大的压差，TG1 一关，正反馈就能可靠地把它锁死。如果数据来得太晚，主节点在关门时还停在平衡点附近，触发器就可能进入亚稳态——输出既不是 0，也不是 1，而要等一段时间才随机倒向一边。

所以 setup time 的定义是：从数据有效到时钟沿之间，必须留出的最小时间。它大致由三部分组成：

t\_su ≈ t\_TG + t\_inv + t\_reg

t\_TG 是传输门的延迟，t\_inv 是输入反相器的延迟，t\_reg 是正反馈环把压差建立到可识别程度所需的时间。t\_reg 近似等于 τ·ln(ΔV/ΔV0)：初始压差越小，建立越慢。这就是为什么数据越晚到，越危险。

也正因为如此，setup time 会随器件速度、负载、时钟斜率、VDD、温度变化。它不是一颗芯片的固定常数，而是标准单元在特定工作条件下的表征结果。

3.3 hold：关门后数据不能“撞车”

时钟沿到来后，TG1 需要时间才能真正关断。如果 D 在这个瞬间立刻变化，变化会通过 TG1 的寄生电容、电荷注入等途径耦合到主节点，把刚刚建立起来的压差冲掉。hold time 就是时钟沿之后，数据必须保持稳定的最小时间，保证主节点不被干扰。

hold 的本质是一场“时钟路径 vs 数据路径”的赛跑：时钟关得越早、数据变得越晚，越安全；反过来，时钟关得晚、数据来得快，就容易出问题。

这也解释了一个反直觉的现象：hold 可以是负的。如果时钟路径足够快、TG1 关得足够早，数据在时钟沿之前变化也不会影响主节点，标准单元就会表征出一个负的 hold time。负 hold 不是“没有约束”，而是“约束的方向反过来了”：数据可以早于时钟沿变化，但不能早于那个负的时间点。

3.4 窗口、clk-to-Q 与采样

setup 和 hold 合在一起，构成一个围绕时钟沿的窗口 T\_w = t\_su + t\_h。数据如果在这个窗口内跳变，触发器就可能进入亚稳态；窗口外跳变，采样就是安全的。

![](STA_assets/image-0044.png)

图 2　数据在窗口内到达，主节点 M 停在中间，Q 可能晚一拍或进入亚稳态

时钟沿之后，Q 也不是立刻更新的。从时钟沿到 Q 稳定输出，需要 clk-to-Q 延迟 t\_cq，它同样与负载、slew、PVT 有关。setup 检查的是“数据要在下一个时钟沿前到达”，hold 检查的是“数据不能在当前时钟沿后立刻变化”，两者检查的是不同方向的同一场赛跑。

3.5 从触发器到 STA：公式为什么长这样

把上面的事情放到两个触发器之间，就得到 STA 的 setup/hold 检查。如图 3，FF1 在时钟沿发射数据，经过组合逻辑，到达 FF2 的 D 端；FF2 在下一个时钟沿捕获。

![](STA_assets/image-0045.png)

图 3　同一个时钟，两条路径：数据路径与时钟路径

setup 检查：数据必须在捕获沿之前到达，并留出 t\_su 的余量。写成不等式：

Tclk + t\_skew ≥ t\_cq + t\_comb(max) + t\_su

hold 检查：数据在捕获沿之后不能立刻变化，要留出 t\_h 的余量。写成不等式：

t\_cq + t\_comb(min) − t\_skew ≥ t\_h

这里的 t\_skew 定义为“捕获时钟到达时间 − 发射时钟到达时间”。正的 skew 让捕获沿来得更晚，对 setup 有利，对 hold 不利；负的 skew 则相反。这就是为什么 useful skew 可以修 setup，但可能把 hold 修坏。

另一个重要结论是：hold 的式子里没有 Tclk。所以 hold 违例不能靠降频解决，只能靠加延迟、调 skew、换单元或改布局。setup 的式子里有 Tclk，频率越高，留给数据路径的时间越少，setup 越难收敛。

3.6 PVT 与 lib 表：setup/hold 到底从哪来

在标准单元库里，setup/hold 不是用公式算出来的，而是 characterization（表征）出来的：给单元加不同的输入斜率、输出负载、电压、温度，扫描数据和时钟的相对位置，找到“刚好能正确采样”的边界，再把结果做成二维或三维查找表。

所以同一个触发器，在不同 corner 下的 setup/hold 是不同的。下面是一组示意值，只用来理解趋势，不是某个工艺的真实数据：

| corner | t\_su（ns） | t\_h（ns） | 说明 |
| --- | --- | --- | --- |
| SS / 0.72 V / 125℃ | 0.12 | 0.03 | setup 最差 |
| TT / 0.80 V / 25℃ | 0.08 | 0.02 | 典型 |
| FF / 0.88 V / -40℃ | 0.05 | 0.01 | hold 最差 |

表 1　setup/hold 随 corner 变化的示意。真实签核请查工艺厂 .lib，不要用这里的数字。

先进工艺里还可能遇到温度反转：高温下器件反而更快，setup 的最差角不一定是高温。这也是为什么signoff 要用 MCMM，把多个 corner、多个模式一起跑，而不是拍一个“典型值”。

3.7 五个常见误区

• **误区一：**setup/hold 是触发器制造出来的缺陷。它们不是缺陷，而是双稳态电路正常工作的物理条件。

• **误区二：**hold 违例很小，降频就能过。hold 与 Tclk 无关，降频只会让 setup 变好，对 hold 没有任何帮助。

• **误区三：**负 hold 的单元不用检查。负 hold 仍然是约束，只是允许数据在时钟沿前变化；STA 仍要按库值检查。

• **误区四：**异步信号不用管 setup/hold。同步器的第一级仍然是触发器，MTBF 里的决断时间 t\_r 就与 t\_su 有关。

• **误区五：**RTL 仿真过了就没问题。RTL 只有 0/1，不建模时序；setup/hold 违例只能在门级、STA 或硅片上看到。

▍ 04　使用场景：哪里会碰到 setup/hold

setup/hold 不是只在“寄存器到寄存器”的路径上出现。只要有一个触发器在采样，就有窗口；只要信号与时钟的相对关系不确定，就要检查。

| 场景 | 检查什么 | 常见坑 |
| --- | --- | --- |
| 寄存器到寄存器 | 组合路径的 setup/hold | 只修 setup，忽略 hold |
| 输入接口 | 外部器件的 t\_su/t\_h + input delay | 没算板级走线和时钟抖动 |
| 输出接口 | output delay + 外部建立/保持 | 对外部器件的窗口理解错 |
| 跨时钟域同步器 | 第一级触发器的 t\_su/t\_h 与 MTBF | 以为打两拍就与 t\_su 无关 |
| 存储器接口 | SRAM 读写窗口、地址/数据对齐 | 读窗口和写窗口混为一谈 |
| 扫描 / DFT | scan shift 的 hold、lockup latch | shift 时时钟偏斜导致 hold 违例 |
| 复位 | recovery/removal | 把复位当普通数据，不做同步释放 |
| 低功耗 / DVFS | 不同电压频率下的 t\_su/t\_h | 只按标称电压签核 |

其中最容易忽略的是复位和扫描。复位的 recovery/removal，本质就是异步复位信号相对于时钟的 setup/hold；扫描链的 shift 阶段，时钟偏斜会让相邻触发器之间出现 hold 问题，所以需要 lockup latch。

低功耗场景也要特别注意：DVFS 切换电压频率后，单元的 t\_su/t\_h 会变，签核必须覆盖所有工作点，不能只按最高频率或标称电压跑一遍。

▍ 05　实现：怎么查、怎么修

5.1 先学会读 lib 表

STA 工具不会“算”setup/hold，它查的是标准单元库里的约束表。一个简化后的 lib 片段长这样：

```
timing() {
    related_pin      : "CK";
    timing_type      : setup_rising;
    rise_constraint (scalar) { values("0.08"); }
    fall_constraint (scalar) { values("0.06"); }
}

timing() {
    related_pin      : "CK";
    timing_type      : hold_rising;
    rise_constraint (scalar) { values("0.02"); }
    fall_constraint (scalar) { values("-0.01"); }
}
```

真实库里通常是二维表：行是数据 slew，列是输出 load，每个格子一个值。工具根据实际 slew/load 插值，再叠加 OCV/AOCV/POCV 的 derate，得到最终用于 slack 计算的数。

看到负的 hold 值不要惊讶，那是单元本身的特性；工具会照常代入公式，只是约束变松了。

5.2 修 setup 的手段

• **降频：**最直接但代价最大，只适合救急。

• **流水线：**在长组合路径中间插寄存器，把一级逻辑拆成两级。

• **retiming：**把寄存器往后挪，让前一级组合逻辑变短、后一级变长，重新分配延迟。

• **减逻辑：**减少逻辑级数，换更快的标准单元，优化高扇出。

• **useful skew：**让捕获时钟晚到一点（正 skew），但一定要回头检查 hold。

• **物理优化：**调整布局，缩短关键路径的线延迟。

5.3 修 hold 的手段

• **加延迟：**在数据路径上插 delay buffer，增加 min path 延迟。

• **调 skew：**让捕获时钟早到或发射时钟晚到，改变 skew 方向。

• **换单元：**换更慢的单元、更低驱动强度的单元，或增加负载。

• **改布局：**把发射和捕获触发器拉开距离，增加线延迟；但要注意不要引入新的 setup 问题。

• **不要降频：**hold 不能靠降频解决。降频只改善 setup，对同一时钟沿的 hold 检查没有影响。

5.4 约束与检查

• **clock uncertainty：**PLL jitter、clock tree skew、OCV 余量，都要折算进 clock uncertainty。

• **IO 约束：**输入输出接口要写清 input delay / output delay，否则工具不知道外部窗口。

• **derate：**setup 用 max delay、hold 用 min delay；OCV/AOCV/POCV 按工艺要求设置。

• **MCMM：**setup 和 hold 要分别用各自的最差 corner 签核，不能只跑一个 TT。

• **CDC：**CDC 路径不要用普通 STA 的 setup/hold 结论，要按同步器结构单独检查。

▍ 06　工程要点

把上面所有内容压缩成八条，可以直接贴到项目 checklist：

• **分角：**setup 怕慢角，hold 怕快角；不要用同一个 corner 签核两者。

• **记结论：**hold 与频率无关，hold 违例不能靠降频解决。

• **看库值：**负 hold 仍然是约束，按库值检查，不要跳过。

• **分路径：**setup 修 max path，hold 修 min path；修 skew 时两个方向都要复查。

• **约束全：**时钟 uncertainty 要覆盖 jitter、skew、OCV，不能凭感觉填。

• **场景全：**接口、复位、扫描、低功耗工作点，都要纳入 setup/hold 检查。

• **别漏 CDC：**同步器第一级仍有 setup/hold，MTBF 的 t\_r 与它直接相关。

• **别只看仿真：**RTL 仿真通过不等于时序通过，最终以 STA + 门级 + 硅片为准。

▍ 07　面试回答

这道题几乎每场面试都会问，但大多数人只能背出“数据要在时钟沿前后稳定”。下面给你可以直接用的回答。

**先从结构说：主从 D 触发器由两个锁存器和传输门组成，锁存器本质是交叉耦合反相器构成的正反馈环。数据来了以后，要把主节点充到足够大的压差，正反馈才能把它锁死；如果数据来得太晚，时钟关门时主节点还在平衡点附近，就会进入亚稳态。这就是 setup 的物理来源。hold 是另一个方向：时钟沿之后，TG1 关断需要时间，如果数据立刻变化，会通过寄生电容耦合过来，把主节点冲掉。再说 STA：setup 检查数据在捕获沿之前到达，公式里有 Tclk；hold 检查同一沿之后数据不变，公式里没有 Tclk，所以 hold 不能靠降频修。最后说 corner：setup 最差在慢角，hold 最差在快角，先进工艺还要考虑温度反转，签核用 MCMM。**

常见追问与答题要点：

| 追问 | 回答要点 |
| --- | --- |
| setup 和 hold 的本质区别？ | setup 管“数据来得够不够早”，hold 管“数据变得够不够晚”。 |
| 为什么 hold 与频率无关？ | hold 检查同一时钟沿附近的竞争，式子里没有 Tclk。 |
| 负 hold 是什么意思？ | 允许数据在时钟沿前变化；仍是约束，只是方向相反。 |
| setup 最差在什么 corner？ | 慢角：SS、低压、高温（先进工艺注意温度反转）。 |
| hold 最差在什么 corner？ | 快角：FF、高压、低温。 |
| 时钟 skew 对 setup/hold 的影响？ | 捕获沿晚到帮 setup、害 hold；反之亦然。 |
| 异步复位要检查什么？ | recovery/removal，本质是复位相对时钟的 setup/hold。 |
| RTL 仿真能发现 setup/hold 吗？ | 不能，RTL 不建模时序；要靠 STA、门级和硅片。 |

▍ 08　收尾

setup/hold 不是两个需要背下来的定义，而是一条从晶体管到 STA 的因果链：传输门和反相器的延迟，决定了主节点能不能建立压差；正反馈的时间常数，决定了建立需要多久；时钟和数据的赛跑，决定了窗口；最后才是 STA 里的两个不等式。

理解了这条链，你就不会再把 hold 违例当成“降频就能过”的小问题，也不会在面试里只背一句“数据要稳定”。

---

# 4. Setup 和 hold，看的不是同一个沿

> 来源：https://mp.weixin.qq.com/s/Grmfn8BoJ3xFOir1khAQKQ
> 作者：青禾
> update 2026/11/29 16 : 17
> **已截图**

launch / capture edge 的配对关系，沿配错了，arrival 和 required 算得再准也没用

单周期路径，setup 配 launch 沿 N → capture 沿 N+1；hold 配 launch 沿 N → capture 沿 N。多周期时，setup 到 N+k，hold 到 N+k-1，hold 不再和 launch 同沿。沿的编号由 clock waveform、相位、反相、generated clock 和 multicycle 一起决定。先确认这对沿，再算 arrival/required；沿错了，slack 再漂亮也是假的。

▍ 01　slack 不对，先别怀疑数据

同一路径，setup 报 -0.10，hold 报 +0.60。工程师第一反应是“data 太长”，于是去加流水、换单元；但 hold 这么松，反而说明数据并不慢，问题可能出在 capture 沿用错了。

`report_timing` 里 launch clock 和 capture clock 两列，就是沿关系的入口。很多人只看 arrival/required，跳过这两列，直接开始修路径。

沿关系不是细节，是第一性问题：它决定 required 用哪个时间点。沿错了，公式越熟，错得越自信。

▍ 02　一条时钟，两种配对

先看一条 50% 占空比的时钟。上升沿编号 0、1、2，下降沿编号 0.5、1.5；每个周期有两个有效边沿，但触发器只认其中一个。

![](STA_assets/image-0046.png)

图 1　同一串时钟沿：setup 用 N → N+1，hold 用 N → N，multicycle 用 N → N+k

单周期路径的默认配对是：

• **setup：**launch 沿 N，capture 沿 N+1；数据有一个完整周期传播。

• **hold：**launch 沿 N，capture 沿 N；数据不能在同一个沿之后太早变化。

如果 capture 寄存器是下降沿触发，它的有效沿是 0.5、1.5；setup 的 capture 就不是“N+1 的上升沿”，而是“同周期的下降沿”。沿的编号必须跟着有效沿走。

“N”是第几个有效沿，不是第几拍。一个周期只有一个上升沿和一个下降沿，半周期路径会在同一个周期里用到两个沿；这时还按“拍”数，就会数错。

举个具体的：周期 2ns，上升沿在 0、2，下降沿在 1、3。launch 是上升沿 0；如果 capture 也是上升沿，setup 看 2，hold 看 0；如果 capture 是下降沿，setup 看 1，hold 也要按下降沿的有效沿去看，不能因为周期是 2ns 就把 capture 放到 2。

▍ 03　沿的编号由什么决定

同一张网表，换一个 clock 定义，沿的编号就可能变：

• **waveform：**`create_clock -waveform {0 0.5}` 定义了 0 上升、0.5 下降；改 waveform 就改了沿的位置。

• **相位：**capture clock 滞后 90°，下一个有效沿从 T 变成 0.25T；相位不是“延后一点”，是换了一个沿。

• **反相：**反相或下降沿触发器，有效沿平移半个周期；同一个时钟，capture 沿可能落在 0.5T。

• **generated clock：**divide-by-2 的 generated clock，下一个沿是 2T；写 `-edges` 时还可以选任意边沿。

• **latency：**source/network latency 只改时间，不改编号；它让沿变晚，但不会把 N 变成 N+1。

把 latency 和 edge index 分开看：前者改 arrival/required 的数值，后者改用哪两个沿。两件事都错，数字会差得离谱。

waveform 和 latency 经常被混在一起：waveform 决定沿在周期里的位置，latency 决定整条时钟晚到多少。前者改配对，后者改数值；90° 相位可能让 setup 从 1.0T 变成 0.25T，而 0.1ns latency 只是把两个沿都往后推 0.1ns。

▍ 04　四种关系

把常见的配对关系列成表：

| 关系 | launch | capture | 典型场景 | 约束方式 |
| --- | --- | --- | --- | --- |
| 单周期 setup | N | N+1 | 普通 reg2reg | 默认 |
| 单周期 hold | N | N | 普通 reg2reg | 默认 |
| 半周期 | 上升 N | 同周期下降 | 反相时钟 / 半周期路径 | 由 waveform 决定 |
| 多周期 | N | N+k | 慢数据 / 多拍运算 | set\_multicycle\_path |
| 异步 | 无固定 | 无固定 | CDC | clock groups / false path |

半周期那一行的 hold，仍在同一对有效沿上检查；具体 capture 沿由 waveform 和工具决定，不要手算成 N+1。

表里最容易被忽略的是半周期和异步：半周期不是“半个周期一定更松”，它可能让 setup 少一半时间；异步不是“沿对不上”，而是根本没有稳定的沿关系，不能套 N+1。

▍ 05　默认配对为什么不同

setup 用 N+1，是因为数据需要一个完整周期从 launch 传到 capture；hold 用 N，是因为要保证同一个沿捕获时，数据不会在沿后太早变化。

反过来说：setup 用 N，required 少一个周期，会出现假违例；hold 用 N+1，hold 多一个周期，真违例会消失。前者让你白修，后者让你漏修。

这套默认配对有三个前提：同一个时钟、同一个有效沿、单周期。打破任何一个，配对就要重算。

默认配对是工具按这三个前提推出来的约定，不是物理定律。波形、例外、multicycle 任何一项变了，工具会重新选沿；你要做的是确认它选的对不对。

▍ 06　多周期：hold 不是永远同沿

多周期不是把 setup 和 hold 一起乘 N。setup 到 N+k，hold 到 N+k-1。

例如 k=2：launch 在 0，setup 的 capture 在 2T，hold 的 capture 在 1T。hold 检查的是 1T 那个沿，不是 0；如果只把 setup 改成 2、hold 没跟着改，还停在 0，就会过约束，报一堆假 hold。

只写 `-setup 2` 不写 `-hold 1`，不同工具/版本的默认行为可能不同；显式写两条，再在报告里确认。hold 写成 N 会过约束，写成 N-2 会过乐观。

```
# k=2：setup 两拍，hold 一拍
set_multicycle_path 2 -setup -to [get_pins u_dsp/P_reg*/D]
set_multicycle_path 1 -hold  -to [get_pins u_dsp/P_reg*/D]
```

对象要换成你的路径；重点是 setup 和 hold 两条都写，并在报告里确认 capture 沿真的落在 1T。

多周期的 hold 是 setup capture 的前一拍，不是 launch 的同一拍；这也是为什么只改 setup 的 multicycle，hold 的 slack 会跟着变。

▍ 07　相位、反相、generated clock 的坑

同一个 launch 沿，换一个 capture clock，下一个沿就变了：

![](STA_assets/image-0047.png)

图 2　同一个 launch 沿，base / +90° / 反相 / 二分频的下一个 capture 沿

• **base：**下一个沿在 1.0T，标准单周期。

• **+90°：**下一个沿在 0.25T，required 直接少 0.75T。

• **反相：**下一个沿在 0.5T，变成半周期路径。

• **二分频：**下一个沿在 2.0T，如果还按 T 算，required 会差一个周期。

两个时钟同频但不同源，不算同步；不能假设固定沿关系，应该用 clock groups 或 false path。

generated clock 要注意 `-source` / `-edges`：source 指向主时钟的源，edges 才按主时钟的波形数；source 指错，`-divide_by 2` 可能从错误的沿开始分频，capture 沿整体偏移，整条路径的 required 都错。

▍ 08　一个例子：下降沿被当成上升沿

500MHz、T=2ns，launch 是上升沿 0，data 1.6ns，clk-Q 0.1ns，setup 0.05ns，uncertainty 0.05ns。

capture 是下降沿 1.0ns：

```
arrival  = 0.1 + 1.6 = 1.7
required = 1.0 - 0.05 - 0.05 = 0.9
slack    = 0.9 - 1.7 = -0.8
```

如果误以为 capture 是下一个上升沿 2.0ns：

```
required = 2.0 - 0.05 - 0.05 = 1.9
slack    = 1.9 - 1.7 = +0.2
```

同一条路径，从 -0.8 变成 +0.2，只因为沿取错。这不是工具误差，是配对错误；如果按 +0.2 签核，硅上就会带着 -0.8ns 的违例。

所以看到负 slack，先确认 capture 触发器的有效沿，再去怀疑 data path。

hold 的沿不要用 setup 的沿替代：setup 看的是“下一拍”，hold 看的是“同一对有效沿”；如果 capture 是下降沿，hold 也要按下降沿的有效沿去检查，不能因为 setup 用了 2.0 就把 hold 也放到 2.0。

▍ 09　报告里怎么确认沿

按这个顺序查，不要用 slack 反推沿：

![](STA_assets/image-0048.png)

图 3　从 launch 沿到 capture 沿的五步核对流程

• **第 1 步：**launch clock 是哪一个，上升沿还是下降沿；

• **第 2 步：**capture clock 是哪一个，有效沿在哪；

• **第 3 步：**两个时钟同源吗？相位、反相、分频关系是什么；

• **第 4 步：**单周期、半周期还是多周期；

• **第 5 步：**套配对，回报告核对 launch/capture 两列。

如果报告不显示 edge，就用 clock waveform 和触发器的触发沿自己推。别用 slack 反推沿——那等于用结论证明前提。

如果只显示 clock 名字，不显示 edge，就看 clock waveform 和触发器类型；如果连 clock 名字都相同，确认是不是同一个 clock object，同名不同源是经典坑。

还要检查 exception：multicycle、false path、clock groups 会不会改掉默认配对。例外写错，沿关系也会错。

▍ 10　常见错误

边沿关系这块，错误很集中：

• **setup 用同沿：**setup 也用同一个沿，required 少一个周期，假违例。

• **hold 用下一沿：**hold 也用下一个沿，hold 多一个周期，真违例被盖掉。

• **下降沿当上升沿：**capture 是下降沿触发，却按上升沿算。

• **相位当整周期：**90° 相位当成 full cycle，required 多算 0.75T。

• **分频沿取错：**divide-by-2 的下一个沿还取 T，少算一个周期。

• **multicycle 只设一半：**多周期只写 setup，不写 hold。

• **generated 定义错：**generated clock 的 `-source` / `-edges` 指错。

• **异步当同步：**异步时钟当同步，硬套 N+1。

• **不看报告头：**只看 slack，不看 launch/capture 两列。

▍ 11　面试回答

这道题常以“setup 和 hold 有什么区别”开头，面试官想听的是沿配对，而不是公式。

**30 秒版**　单周期路径，setup 是 launch N → capture N+1，hold 是 launch N → capture N；多周期时 setup 到 N+k，hold 到 N+k-1。沿的编号由 waveform、相位、反相、generated clock 决定；沿配错，slack 就没有意义。

**2 分钟版**　先讲默认：setup 需要一个完整周期传播，所以看下一个 capture 沿；hold 看同一个 capture 沿，防止数据在沿后太早变化。再讲变化：下降沿触发器把有效沿挪半周期；90° 相位把下一个沿挪到 0.25T；二分频把下一个沿挪到 2T；多周期把 setup 挪到 N+k、hold 挪到 N+k-1。最后讲核对：报告里先看 launch/capture 两列，再看 exception 有没有改配对。

常见追问与答题要点：

| 追问 | 回答要点 |
| --- | --- |
| setup 和 hold 为什么不用同一个沿？ | setup 看数据最晚到达，hold 看数据最早变化；一个用下一沿，一个用同沿。 |
| 多周期的 hold 为什么是 N+k-1？ | hold 要卡在 setup capture 的前一拍，不能跟着 setup 一起乘 k。 |
| 下降沿触发器怎么配？ | 用 falling edge 作为 capture 沿，setup 可能是半周期，具体看 waveform。 |
| 90° 相位差怎么算？ | 下一个 capture 沿在 0.25T，required 相应减少。 |
| 二分频的 capture 沿在哪？ | 下一个沿是 2T，不是 T；用 generated clock 的 waveform 确认。 |
| 报告里先看什么？ | launch clock / capture clock 两列，再看 multicycle/false path。 |

▍ 12　收尾

沿配对是 first-order 问题，公式是 second-order。先问哪两个沿，再问 required 是多少。

单周期：setup N→N+1，hold N→N；多周期：setup N→N+k，hold N→N+k-1。把这两行记住，再去处理相位、反相和分频。

下次看到 slack 不对，先看报告头的 launch/capture，再看 capture 触发器是上升沿还是下降沿。沿对了，数字才有意义。

沿关系错了，后面所有 arrival/required 都是错的；沿关系对了，再去算 OCV、CPPR、SI，才有意义。

关联阅读：[建立/保持时间到底怎么来的？从触发器内部](https://mp.weixin.qq.com/s?__biz=Mzk0MTMxNzQwMg==&mid=2247483966&idx=1&sn=858bde8cfc0ea6ab4116be527a254f77&scene=21#wechat_redirect) [时序违例怎么修？setup/hold 修复手段](https://mp.weixin.qq.com/s?__biz=Mzk0MTMxNzQwMg==&mid=2247483964&idx=1&sn=e043fd61c1a5a77af4afe01f118ea76a&scene=21#wechat_redirect)

如果这篇对你有帮助，欢迎收藏、转发给正在看时序报告的同事。
