<!-- toc-start -->

# 目录

[1. 专栏汇总](#1-专栏汇总)  
　　[1.1 STA | IC手艺人](#11-sta-ic手艺人)  
　　[1.2 STA | 漫谈芯片与编程](#12-sta-漫谈芯片与编程)  
[2. STA中 timing path、startpoint/endpoint、path group是什么](#2-sta中-timing-pathstartpointendpointpath-group是什么)  
　　[2.1 Timing path：从一条边，到一个"段"](#21-timing-path从一条边到一个段)  
　　[2.2 Startpoint 和 endpoint 到底长什么样](#22-startpoint-和-endpoint-到底长什么样)  
　　[2.3 Path group：按捕获时钟给路径分桶](#23-path-group按捕获时钟给路径分桶)  
　　[2.4 实战里的几个判断要点](#24-实战里的几个判断要点)  
[3. STA分析中的timing borrow](#3-sta分析中的timing-borrow)  
　　[3.1 锁存器为什么能“借”出时间](#31-锁存器为什么能借出时间)  
　　[3.2 STA 里 borrow 是怎么算出来的](#32-sta-里-borrow-是怎么算出来的)  
　　[3.3 Borrow 不是万能药：hold、skew 与占空比的代价](#33-borrow-不是万能药holdskew-与占空比的代价)  
　　[3.4 工程实践：什么时候借、借多少](#34-工程实践什么时候借借多少)  
[4. 建立/保持时间到底怎么来的？从触发器内部结构讲透](#4-建立保持时间到底怎么来的从触发器内部结构讲透)  
[5. Setup 和 hold，看的不是同一个沿](#5-setup-和-hold看的不是同一个沿)  
[6. 静态时序分析（STA）·学习笔记](#6-静态时序分析sta学习笔记)  
　　[6.1 静态时序分析概述](#61-静态时序分析概述)  
　　　　[6.1.1 为什么需要时序验证](#611-为什么需要时序验证)  
　　　　[6.1.2 动态仿真 vs 静态时序分析](#612-动态仿真-vs-静态时序分析)  
　　　　[6.1.3 STA 在实现流程中的位置](#613-sta-在实现流程中的位置)  
　　　　[6.1.4 STA 的基本流程](#614-sta-的基本流程)  
　　[6.2 时序约束的物理根源：setup/hold 与亚稳态](#62-时序约束的物理根源setuphold-与亚稳态)  
　　　　[6.2.1 D 触发器的内部结构](#621-d-触发器的内部结构)  
　　　　[6.2.2 setup/hold 时间的定义](#622-setuphold-时间的定义)  
　　　　[6.2.3 亚稳态（Metastability）](#623-亚稳态metastability)  
　　　　[6.2.4 时钟到输出的两种延时](#624-时钟到输出的两种延时)  
　　[6.3 时序路径的四类](#63-时序路径的四类)  
　　　　[6.3.1 什么是时序路径](#631-什么是时序路径)  
　　　　[6.3.2 四类时序路径](#632-四类时序路径)  
　　　　[6.3.3 路径组（Path Group）](#633-路径组path-group)  
　　[6.4 时钟与时钟约束](#64-时钟与时钟约束)  
　　　　[6.4.1 create\_clock 定义时钟](#641-create_clock-定义时钟)  
　　　　[6.4.2 时钟波形与参数](#642-时钟波形与参数)  
　　　　[6.4.3 skew、jitter 与 uncertainty](#643-skewjitter-与-uncertainty)  
　　　　[6.4.4 生成时钟与时钟分组](#644-生成时钟与时钟分组)  
　　[6.5 setup/hold 检查与 slack 计算](#65-setuphold-检查与-slack-计算)  
　　　　[6.5.1 setup 约束的推导](#651-setup-约束的推导)  
　　　　[6.5.2 hold 约束的推导](#652-hold-约束的推导)  
　　　　[6.5.3 arrival time 与 required time](#653-arrival-time-与-required-time)  
　　　　[6.5.4 slack 与最小周期](#654-slack-与最小周期)  
　　[6.6 I/O 与设计约束（SDC）](#66-io-与设计约束sdc)  
　　　　[6.6.1 输入输出延迟](#661-输入输出延迟)  
　　　　[6.6.2 负载与驱动](#662-负载与驱动)  
　　　　[6.6.3 设计规则约束](#663-设计规则约束)  
　　[6.7 时序例外](#67-时序例外)  
　　　　[6.7.1 多周期路径（multicycle path）](#671-多周期路径multicycle-path)  
　　　　[6.7.2 虚假路径（false path）](#672-虚假路径false-path)  
　　　　[6.7.3 最大/最小延时约束](#673-最大最小延时约束)  
　　[6.8 延迟计算与工艺角](#68-延迟计算与工艺角)  
　　　　[6.8.1 单元延时与线延时](#681-单元延时与线延时)  
　　　　[6.8.2 min/typ/max 与工艺角](#682-mintypmax-与工艺角)  
　　　　[6.8.3 OCV 与 CRPR](#683-ocv-与-crpr)  
　　[6.9 时序报告与违例修复](#69-时序报告与违例修复)  
　　　　[6.9.1 report\_timing 报告解读](#691-report_timing-报告解读)  
　　　　[6.9.2 setup 违例怎么修](#692-setup-违例怎么修)  
　　　　[6.9.3 hold 违例怎么修](#693-hold-违例怎么修)  
　　　　[6.9.4 时序签核 checklist](#694-时序签核-checklist)  
[7. 芯片时序分析：Setup和Hold的两种时序风险](#7-芯片时序分析setup和hold的两种时序风险)  
　　[7.1 同一个时钟沿，两端在做不同的事](#71-同一个时钟沿两端在做不同的事)  
　　[7.2 Setup：数据最晚什么时候到](#72-setup数据最晚什么时候到)  
　　[7.3 Hold：下一份数据最早什么时候到](#73-hold下一份数据最早什么时候到)  
　　[7.4 时钟偏斜怎样改变时序裕量](#74-时钟偏斜怎样改变时序裕量)  
　　[7.5 两种违例的修复方向](#75-两种违例的修复方向)  
　　[7.6 时序报告里的几个数怎样看](#76-时序报告里的几个数怎样看)  
[8. Pre-CTS 与 Post-CTS：时钟树综合前后时序分析有什么区别](#8-pre-cts-与-post-cts时钟树综合前后时序分析有什么区别)  
　　[8.1 Pre-CTS：我们看到的是“带预算的理想时钟”](#81-pre-cts我们看到的是带预算的理想时钟)  
　　[8.2 Post-CTS：真实时钟树把估算拉回地面](#82-post-cts真实时钟树把估算拉回地面)  
　　[8.3 SDC 里真正会变的那几行](#83-sdc-里真正会变的那几行)  
　　[8.4 工程阶段不同，信的指标也不一样](#84-工程阶段不同信的指标也不一样)  
[9. (B1-37) 不给激励，静态时序分析(STA) 怎样覆盖全部时序路径](#9-b1-37-不给激励静态时序分析sta-怎样覆盖全部时序路径)  
[10. PT timing report中的符号——&、*、r、f……](#10-pt-timing-report中的符号rf)  
[11. 【时序篇】——时序路径与报告](#11-时序篇时序路径与报告)  
　　[11.1 建立检查](#111-建立检查)  
　　[11.2 触发器至触发器路径](#112-触发器至触发器路径)  
　　[11.3 输入至触发器路径](#113-输入至触发器路径)  
　　[11.4 触发器至输出路径](#114-触发器至输出路径)  
　　[11.5 输入至输出路径](#115-输入至输出路径)  
　　[11.6 保持检查](#116-保持检查)  
　　[11.7 触发器至触发器路径](#117-触发器至触发器路径)  
　　[11.8 输入至触发器路径](#118-输入至触发器路径)  
　　[11.9 触发器至输出路径](#119-触发器至输出路径)  
　　[11.10 输入至输出路径](#1110-输入至输出路径)  
　　[11.11 总结](#1111-总结)  

<!-- toc-end -->

---

# 1. 专栏汇总
## 1.1 STA | IC手艺人
> https://mp.weixin.qq.com/mp/appmsgalbum?__biz=Mzk0MTMxNzQwMg==&action=getalbum&album_id=4751959466286546949&subscene=159&subscene=&scenenote=https%3A%2F%2Fmp.weixin.qq.com%2Fs%2FGrmfn8BoJ3xFOir1khAQKQ&mid=2247483997&idx=1&nolastread=1#wechat_redirect

## 1.2 STA | 漫谈芯片与编程
> https://mp.weixin.qq.com/mp/appmsgalbum?__biz=Mzg4NzcyMzU2Mg==&action=getalbum&album_id=4218890434438905861&subscene=90&scenenote=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg4NzcyMzU2Mg%3D%3D%26mid%3D2247486564%26idx%3D1%26sn%3D1fa4266b173f1e8562472d8e6530a2e3%26chksm%3Dcebb4c4d2b800d5cc1eb2abf277974382175344f9056f19cc39d29bfa72f18cda7fb1c0948ff%26xtrack%3D1%26req_id%3D1796813908070675%26scene%3D90%26subscene%3D93%26sessionid%3D1796813952%26flutter_pos%3D0%26clicktime%3D1796813953%26enterid%3D1796813953%26finder_biz_enter_id%3D4%26ranksessionid%3D1796813908%26jumppath%3D1146_1796813906594%252C1101_1796813947527%252C1001_1796813949705%252C50094_1796813952440%26jumppathdepth%3D4%26ascene%3D56%26fasttmpl_type%3D0%26fasttmpl_fullversion%3D8558358-zh_CN-zip%26fasttmpl_flag%3D0%26realreporttime%3D1796813953993%26devicetype%3Dandroid-34%26version%3D28005051%26nettype%3D3gnet%26abtest_cookie%3DAAACAA%253D%253D%26lang%3Dzh_CN%26session_us%3Dgh_f64fe0a5e425%26countrycode%3DCN%26exportkey%3Dn_ChQIAhIQe92lcQVrPfW5kwwhMnvyGxLxAQIE97dBBAEAAAAAAIJbKgh%252F11UAAAAOpnltbLcz9gKNyK89dVj0H%252FGK61SqVP%252BAdlE8LL5wsRFrF7qMg2sWacvo%252FGW06nC8Z%252F7fH6z9IDnhTlhk90cRwb%252B6WHI8D317TjPjtc7XdKZTyDNYevhleqhQgcCtHDhUEMbF3yaYiLgChLIAVR73yM8%252FnXK26KwrrU8McaBc7mzm28mTDNwACU19%252FFx2wb5aUu3YAEkcbf6hq9ZEnCWZx1fnD00FEthuSUsbac686onDkQlk0YRRRFEoItbK9rerWCAUtIRjW8NSo%252F7hOXBF6LcZhTE1hzj8dAI%253D%26pass_ticket%3Dy97gl7uqxftoUKBBojT%252B3CyqJRE7anwfqxHEY1YBQeeO8NRDMGP3LN6nMscGPIq4dUA1rjAI0XkJGMlZ0rvEaA%253D%253D%26wx_header%3D3&nolastread=1#wechat_redirect



# 2. STA中 timing path、startpoint/endpoint、path group是什么

> 来源：https://mp.weixin.qq.com/s/BzyQ3SglZei-uJZwpKY-yA
> 作者：最初的梦想
> update 2026/09/27 18 : 58

## 2.1 Timing path：从一条边，到一个"段"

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

## 2.2 Startpoint 和 endpoint 到底长什么样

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

## 2.3 Path group：按捕获时钟给路径分桶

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

## 2.4 实战里的几个判断要点

做 timing signoff 时，我通常会先跑一轮 `report\_timing -groups`，看看每个 group 的 worst slack 和 endpoint 分布，而不是直接看全局 TNS/WNS。因为有些路径看起来 slack 很大，其实是因为 group 分类错了，比如一条本该属于 `CLK\_A` 的跨时钟路径被错误地归到了 `CLK\_B`。

IO 路径是另一个重灾区。input delay 和 output delay 的数值直接决定 in2reg、reg2out 这两个 group 的松紧。如果约束给得太死，工具会把大量优化资源砸在 IO 上，反而让 reg2reg 的时序恶化；如果给得太松，芯片功能也许没问题，但接口时序会留不下 margin。

对于跨时钟域路径，最好显式声明为 false path 或 multicycle path，并单独建 group 管理。否则它们会被默认归到捕获时钟的 group 里，污染该 group 的时序报告，也让后端优化器做很多无用功。现代低功耗流程里，clock gating、level shifter、isolation cell 这类特殊路径也建议单独分组，方便在 signoff 阶段快速定位问题。

本文图片由AI辅助生成

---

# 3. STA分析中的timing borrow

> 来源：https://mp.weixin.qq.com/s/RB21zm6Q3__jJTElTz1J5w
> 作者：最初的梦想
> update 2026/10/25 12 : 47

## 3.1 锁存器为什么能“借”出时间

![](STA_assets/image-0007.png)

锁存器与触发器最大的不同，在于它有一段透明窗口。以正电平锁存器为例，当时钟为高电平时，输入端 ![D](STA_assets/image-0008.png) 到输出端 ![Q](STA_assets/image-0009.png) 几乎直通；只有时钟变低之后，![Q](STA_assets/image-0010.png) 才会锁存住 ![D](STA_assets/image-0011.png) 在下降沿附近的值。这个高电平区间就是透明窗口，宽度由时钟占空比决定。如果把时钟周期记为 ![T](STA_assets/image-0012.png)，占空比记为 ![d](STA_assets/image-0013.png)，那么透明窗口宽度就是 ![dT](STA_assets/image-0014.png)。

对组合逻辑来说，这意味着接收锁存器不再像边沿触发触发器那样，非得在时钟沿之前把数据送到位。只要数据能在透明窗口关闭之前到达，它就可以顺利通过；即便稍微晚一点，只要晚得不多，锁存器仍然可以“借用”下一个周期的时间，把有效锁存点从当前下降沿推到更晚的时刻。这个“晚得不多”的量就是 timing borrow。

借用时间的代价由谁来承担？显然是下游路径。假设数据在窗口关闭后才稳定下来，那么锁存器真正完成捕获、并把新的值送到 ![Q](STA_assets/image-0015.png) 端的时间，已经不再是下降沿，而是数据到达时刻。下游的组合逻辑因此少了一段可用时间。换句话说，timing borrow 本质上是把当前路径的 setup 压力转移到了后级路径，而不是凭空多出来的余量。

**关键公式**可以写成：

![T_{borrow} = \max(0,\ t_{arr} - t_{close})](STA_assets/image-0016.png)

其中 ![t_{arr}](STA_assets/image-0017.png) 是数据到达锁存器 ![D](STA_assets/image-0018.png) 端的实际时间，![t_{close}](STA_assets/image-0019.png) 是透明窗口关闭时刻。如果 ![t_{arr} \le t_{close}](STA_assets/image-0020.png)，借用量为零；一旦超过，差值就是被借走的时间。

## 3.2 STA 里 borrow 是怎么算出来的

![](STA_assets/image-0021.png)

在 STA 引擎看来，锁存器 borrow 的处理方式就是把一次 setup 检查拆成两段：第一段检查数据是否能在锁存器关闭前到达；第二段把实际锁存点当成新的发射点，继续往后做传播。

设前级发射沿在 ![t=0](STA_assets/image-0022.png)，组合逻辑延迟为 ![t_{comb}](STA_assets/image-0023.png)，锁存器透明窗口为 ![[0, dT]](STA_assets/image-0024.png)。数据到达时间为：

![t_{arr} = t_{clk\to Q} + t_{comb}](STA_assets/image-0025.png)

如果 ![t_{arr} \le dT](STA_assets/image-0026.png)，则锁存器在当前周期完成捕获，下游路径可用的完整时间为 ![T - dT + t_{arr}](STA_assets/image-0027.png)，也就是锁存器 ![Q](STA_assets/image-0028.png) 端随后即可开始驱动下级。如果 ![t_{arr} > dT](STA_assets/image-0029.png)，borrow 发生，借用量为 ![t_{arr} - dT](STA_assets/image-0030.png)。此时锁存器 ![Q](STA_assets/image-0031.png) 端真正开始驱动下级的时刻是 ![t_{arr} + t_{D\to Q}](STA_assets/image-0032.png)，而不是 ![dT + t_{D\to Q}](STA_assets/image-0033.png)。

实际工具并不会让 borrow 无限增长。设计人员和工艺库会通过 `set_max_time_borrow` 或库级属性来限制单级锁存器最多能借多少，通常这个值会小于不透明窗口，例如 ![0.25T \sim 0.35T](STA_assets/image-0034.png)。超过这个上限，STA 就会报 setup 违例。也就是说，borrow 只是把一条路径的违例“后移”，而不是消除；如果后级路径本身余量不足，整条链照样红灯。

borrow 还会影响时序报告的呈现方式。打开 PrimeTime 或 Tempus 的 latch report，你会看到两个关键量：`borrowed time` 和 `effective setup check`。前者表示当前路径实际借了多少，后者表示考虑 borrow 后下游路径被压缩的有效周期。分析时一定要同时看这两行，否则很容易误以为当前 latch 已经 clean，结果下游却挂了。

## 3.3 Borrow 不是万能药：hold、skew 与占空比的代价

很多人只记得 borrow 能缓解 setup，却忘了它对 hold 和时钟质量更敏感。对锁存器而言，hold 检查通常发生在透明窗口的开启沿：数据必须在 latch 刚刚打开之后继续稳定一段时间 ![t_{hold}](STA_assets/image-0035.png)，否则透明窗口内会出现毛刺或错误采样。用式子表达就是：

![t_{clk\to Q,min} + t_{comb,min} \ge t_{open} + t_{hold}](STA_assets/image-0036.png)

一旦 borrow 被加大，说明前级路径故意做得比较慢；但如果前级路径的 min delay 太小，锁存器刚打开时新数据就冲到 ![D](STA_assets/image-0037.png) 端，hold 违例会随之而来。所以在 latch-based 设计里，setup 和 hold 往往呈现跷跷板：你通过 borrow 放松 setup，就可能需要插入 delay cell 或调整逻辑来修 hold。

时钟占空比和抖动也是 borrow 的隐形杀手。透明窗口宽度 ![dT](STA_assets/image-0038.png) 直接决定了原始可借空间；如果时钟树在锁存器之间产生了占空比畸变，或者上升沿和下降沿到达时间不一致，那么 ![t_{open}](STA_assets/image-0039.png) 和 ![t_{close}](STA_assets/image-0040.png) 会相对移动。设想一个场景：锁存器的透明窗口本来应该是 ![0.5T](STA_assets/image-0041.png)，但因为 clock skew 导致下降沿提前了 50 ps，那么实际可借时间就少了 50 ps。在先进工艺下，这 50 ps 可能就是 setup 和 pass/fail 的分界线。

还有一个容易踩坑的地方是多级 latch 串联时的 borrow 叠加。第一级锁存器借走的时间会真实压缩第二级锁存器的可用时间，而第二级如果再借，就会继续向第三级转嫁。如果整条 latch 链都按照“最大 borrow”来设计，任何一个环节的时钟不确定性都会被放大。因此工程上常见做法是：对关键 borrow 路径单独设置 `set_max_time_borrow`，并留出 10% 到 15% 周期的 guard band，而不是让工具自由发挥。

## 3.4 工程实践：什么时候借、借多少

![](STA_assets/image-0042.png)

Timing borrow 最常见的应用场景，是用它来平衡半周期路径或流水线中的组合逻辑。比如一个处理器流水线段内有两段组合逻辑，前一段路径特别长、后一段比较短。在两段之间插入一个透明锁存器，让前一段适度 borrow 一点时间，后一段则利用剩余的完整半周期或更多时间，往往比单纯用触发器拆段更省面积、更省功耗。

另一个典型应用是脉冲锁存器（pulsed latch）。通过生成一个非常窄的透明脉冲，可以在保持类似触发器时序行为的同时，获得少量 borrow 能力。脉冲宽度通常只有 100 ps 到 300 ps 量级，可借空间很小，但足以吸收 clock skew 和局部工艺波动。这种设计在手机 SoC 的低功耗单元里不少见，因为它能在不增加太多复杂度的情况下，把寄存器数量降下来。

在 signoff 阶段，对待 borrow 最好的态度是“可控地借”。不要依赖工具自动借满，而是根据实际路径分布手动约束。具体做法包括：在 library 里对 latch cell 设定 `max_time_borrow`；在约束文件中对关键 latch 用 `set_max_time_borrow` 覆盖；对 borrow 路径跑单独的报告，确认下游 setup slack 仍然为正；同时检查 hold，避免因为 min delay 不足导致透明窗口内采样错误。如果一条路径的 borrow 超过半个周期，几乎可以肯定设计或约束出了问题，而不是找到了一个巧妙的时序优化。

本文图片由AI辅助生成

---

# 4. 建立/保持时间到底怎么来的？从触发器内部结构讲透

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

# 5. Setup 和 hold，看的不是同一个沿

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

---

# 6. 静态时序分析（STA）·学习笔记

> 来源：https://mp.weixin.qq.com/s?__biz=MzYzNzk3NjkwNA==&mid=2247484510&idx=1&sn=afb1810da2e4fc7a6ff6f2b5729f4ec4&chksm=f0e9ac79c79e256f9600b8f5f3ad2f9328acfb4404ac781fc03d33366456be7c31e574382177&scene=178&cur_album_id=4649514985524854785&search_click_id=#rd
> 作者：Hope
> update 2026/12/13 19 : 42
> **已截图**

![](STA_assets/image-0049.png)

📖 本篇导读

本文完整整理《静态时序分析（STA）·学习笔记》，覆盖第1章至第9章，共9个章节。先看这份地图，能帮你快速定位想读的内容：

• **第1章**：STA 概述：为什么需要时序验证、动态仿真 vs 静态分析、实现流程位置、五步基本流程

• **第2章**：setup/hold 的物理根源：D 触发器结构、aperture time、亚稳态、t\_ccq/t\_pcq

• **第3章**：四类时序路径：起点+组合逻辑+终点、reg-to-reg 最核心、路径组

• **第4章**：时钟约束：create\_clock、skew/jitter/uncertainty、生成时钟、时钟分组

• **第5章**：两条核心不等式：setup 用 max、hold 用 min、slack = required − arrival

• **第6章**：I/O 与设计约束：set\_input/output\_delay、set\_load/set\_drive、DRC 硬约束

• **第7章**：时序例外：multicycle path、false path、set\_max/min\_delay

• **第8章**：延迟计算与工艺角：cell+net delay、min/typ/max、setup 用 max、hold 用 min、OCV/CRPR

• **第9章**：报告与修复：report\_timing 解读、setup 修慢 hold 修快、签核 checklist

—— 以下进入正文 ——

## 6.1 静态时序分析概述

在动手跑时序分析之前，先搞清楚一件事：**为什么芯片设计里非要 STA（Static Timing Analysis，静态时序分析）不可**，它和"拿仿真器跑波形"有什么区别，又在整个实现流程里站在哪个位置。

◆ 核心观点：时序问题（setup/hold 违例）是芯片"功能对但跑不动/跑不稳"的根源。STA 用**穷举所有时序路径 + 计算延时**的方式，在不动仿真的情况下把整颗芯片的时序全部检查一遍，是数字前端到后端都绕不开的硬技能。

### 6.1.1 为什么需要时序验证

数字电路的正确性分两层：

1. **功能正确**——逻辑上 1+1 是不是等于 2；

2. **时序正确**——信号有没有在时钟沿到来前"赶到"、并稳定足够久。

功能仿真（RTL 仿真）只能证明第 1 层。就算逻辑完全正确，只要某个寄存器在时钟沿采样时数据还没稳定（setup 违例），或者数据保持时间不够（hold 违例），芯片照样会出错——而且这种错**随工艺、电压、温度（PVT）漂移**，仿真还复现不出来。

所以必须有一套专门的机制来验证时序，这就是时序分析存在的意义。

### 6.1.2 动态仿真 vs 静态时序分析

|  |  |  |
| --- | --- | --- |
| 维度 | 动态仿真（如 GLS） | 静态时序分析（STA） |
| 是否要测试激励 | 要，靠输入向量驱动 | 不要，与激励无关 |
| 覆盖度 | 只覆盖跑到的路径 | **穷举所有路径** |
| 速度 | 慢（逐拍仿真） | 快（图遍历 + 计算） |
| 能验功能 | 能 | 不能（只算延时） |
| 能验时序 | 部分（依赖激励覆盖） | 完整 |
| 结果 | 波形 | 时序报告 + slack |

一句话：**仿真验"对不对"，STA 验"快不快、稳不稳"**。两者互补，不互相替代。STA 的代价是它只关心时序、不关心功能，而且可能悲观（把一些实际不会同时翻转的路径也算成违例，称为 false path）。

### 6.1.3 STA 在实现流程中的位置

![](STA_assets/image-0050.png)

图 1-1　PrimeTime 在实现流程中的位置（Implementation flow using PrimeTime）

STA 不是只在最后做一次，而是**在实现流程的多个阶段反复做**：

1. **综合后（post-synthesis）**——网表刚由 RTL 综合出来，用线负载模型（wireload model）估算线延时，先粗查一遍时序是否收敛；

2. **布局布线后（post-route）**——真实布局和走线出来，用**寄生参数提取（SPEF）**得到真实 RC，再精确查；

3. **签核（signoff）**——用最悲观的工艺角（多模式多角 MMMC）做最终判定，过了才能流片。

PrimeTime 作为**独立的签核级 STA 工具**，和综合工具 Design Compiler、布局布线工具 IC Compiler 用的是同一套约束（SDC）和库（.db），所以能在各个阶段无缝接力。

### 6.1.4 STA 的基本流程

不管在哪个阶段，STA 的核心动作都是这五步：

1. **读入设计**——门级网表（Verilog/VHDL 或 .db/.ddc）+ 标准单元库（含 cell 的时序弧和延时）；

2. **反标寄生参数**——读 SDF 或 SPEF，把线延时/RC 挂到网表上；

3. **定义约束**——用 SDC 写时钟（create\_clock）、输入输出延迟（set\_input\_delay/set\_output\_delay）、时序例外等；

4. **执行分析**——工具把设计拆成一条条时序路径，算每条路径的到达时间（arrival time）和要求时间（required time）；

5. **报告结果**——report\_timing 打出最差的路径，看 slack 是正是负，负的就是违例。

这五步，就是后面 8 章要逐层展开的内容。

◆ 记忆要点：STA 是**与激励无关、穷举所有路径**的时序验证方法，与功能仿真互补。它在综合后、布局布线后、签核前反复执行，核心五步是「读设计 → 反标寄生 → 定义约束 → 分析 → 报告」。

## 6.2 时序约束的物理根源：setup/hold 与亚稳态

STA 里最核心的两个词——setup 和 hold——不是工具拍脑袋定的，而是**从 D 触发器的物理结构里长出来的**。这一章把源头讲透，后面所有 slack 公式都是它的推论。

◆ 核心观点：D 触发器靠"主锁存器 + 从锁存器"在时钟沿采样，采样要稳定，就要求数据在沿前稳定一段时间（setup）、沿后保持一段时间（hold）。违反它就进入**亚稳态**，输出既不是 0 也不是 1，要随机地晃一段时间才稳定。

### 6.2.1 D 触发器的内部结构

D 触发器（边沿触发）本质是两个电平敏感锁存器串起来：

• **主锁存器**：时钟为低时透明，把 D 传进去；时钟变高时锁住；

• **从锁存器**：时钟为高时透明，把主锁存器的值传到 Q。

时钟从低变高的那一瞬间，主锁存器"关门"、从锁存器"开门"，完成一次采样。要采得准，就要求 D 在关门前后都别乱动——这正是 setup/hold 的由来。

### 6.2.2 setup/hold 时间的定义

![](STA_assets/image-0051.png)

图 2-1　D 触发器的 setup/hold 时序约束（D flip-flop input timing constraints）

• **Setup time（建立时间，t\_setup）**：时钟沿**之前**，数据必须已经稳定的最短时间；

• **Hold time（保持时间，t\_hold）**：时钟沿**之后**，数据必须继续保持稳定的最短时间；

• **Aperture time（孔径时间，t\_a）**：沿前后数据都必须稳定的总窗口，`t_a = t_setup + t_hold`。

也就是说，在时钟沿附近一个宽度为 t\_a 的窗口内，数据是**不允许变化**的；变化了就可能采错。setup/hold 是时序分析要守住的两条底线。

### 6.2.3 亚稳态（Metastability）

![](STA_assets/image-0052.png)

图 2-2　违反输入时序导致亚稳态（Metastability）

如果 D 在采样窗口内变化，触发器内部两个交叉耦合的反相器会进入一种**既非稳定 0、也非稳定 1** 的中间电平——这就是**亚稳态**。

亚稳态的三个特点：

1. **输出悬在中间**：Q 不是干净的 0 或 1，可能是个中间电压；

2. **最终随机收敛**：经过一段不确定的时间后，Q 会随机地跳到 0 或 1，跳成哪个无法预测；

3. **收敛时间不定**：可能很快，也可能拖很久，极端情况导致后续电路采到错误值。

亚稳态是**跨时钟域（CDC）**问题的物理基础——之前 CDC 专题里两拍同步器要防的就是它。在单时钟域里，它主要表现为 setup/hold 违例的后果。

### 6.2.4 时钟到输出的两种延时

![](STA_assets/image-0053.png)

图 2-3　t\_ccq 与 t\_pcq 两种时钟到输出延时（Flip-flop output timing）

数据被正确采样后，还要从 Q 输出传播出去，这里也有两个关键延时：

• **t\_pcq（Propagation delay，传播延时）**：时钟沿之后，Q **最晚**在多长时间内稳定到新值；

• **t\_ccq（Contamination delay，污染延时）**：时钟沿之后，Q **最早**在多长时间后才开始变化（之前保持旧值不变）。

一句话：`t_ccq` 是"旧值还能撑多久"（下限），`t_pcq` 是"新值最晚多久到"（上限）。这两个量分别决定了 hold 检查和 setup 检查的下界和上界——第 5 章会看到，setup 用 t\_pcq（最坏、最慢），hold 用 t\_ccq（最好、最快）。

◆ 记忆要点：setup/hold 是 D 触发器采样的物理要求，aperture time = setup + hold。违反它 → 亚稳态 → 输出随机收敛。t\_pcq 是输出"最晚稳定"，t\_ccq 是输出"最早变化"，分别喂给 setup 和 hold 检查。

## 6.3 时序路径的四类

STA 的第一步，是把整颗芯片"拆"成一条条**时序路径**。路径怎么定义、分几类，决定了工具检查什么、你修什么。

◆ 核心观点：一条时序路径 = 一个**起点（startpoint）** + 一段组合逻辑 + 一个**终点（endpoint）**。按起点/终点是"触发器还是端口"，路径分成四类：reg-to-reg、input-to-reg、reg-to-output、input-to-output。工具穷举的就是这四类路径。

### 6.3.1 什么是时序路径

![](STA_assets/image-0054.png)

图 3-1　时序路径示意（Timing paths）

时序路径的**起点**是信号从哪"发射"出来，**终点**是信号在哪被"采样"。可能的起点和终点只有两种：

• **起点**：寄存器的时钟端（reg），或芯片的输入端口（input）；

• **终点**：寄存器的数据端（reg），或芯片的输出端口（output）。

每一条路径都要满足：**信号从起点出发、穿过组合逻辑、到达终点所需的时间，必须小于等于时钟给你的时间预算**。预算不够就是违例。

### 6.3.2 四类时序路径

![](STA_assets/image-0055.png)

图 3-2　四类时序路径（Path types）

按起点/终点的组合，正好四类：

|  |  |  |  |
| --- | --- | --- | --- |
| 路径类型 | 起点 → 终点 | 检查什么 | 典型场景 |
| **reg-to-reg** | 触发器 CLK → 触发器 D | 内部逻辑延时是否满足时钟周期 | 流水线级间组合逻辑 |
| **input-to-reg** | 输入端口 → 触发器 D | 外部信号能否及时到达内部寄存器 | 芯片接收外部数据 |
| **reg-to-output** | 触发器 CLK → 输出端口 | 内部数据能否及时送出芯片 | 芯片输出结果 |
| **input-to-output** | 输入端口 → 输出端口 | 纯组合路径（无寄存器） | 组合逻辑直通 |

其中 **reg-to-reg 是最常见、最核心**的一类——芯片绝大多数路径都是寄存器之间穿过组合逻辑。后两类（涉及端口）需要额外用输入/输出延迟约束来建模外部环境（第 6 章）。

### 6.3.3 路径组（Path Group）

工具不是把四类路径混在一起排名，而是按**终点时钟**归成一个个**路径组（path group）**：

• 同一个组里的路径，共享同一组时序要求，一起参与 slack 排序；

• 报告时每个组挑出最差（slack 最小）的路径，方便定位是哪条时钟域、哪类路径出了问题；

• 默认会有 `clock clk` 组（reg-to-reg）、`default` 组（端口相关）等。

理解了"路径 = 起点 + 组合逻辑 + 终点"，后面所有 slack 计算、违例修复，都是针对某一条具体路径讲的。

◆ 记忆要点：时序路径 = 起点（reg/input）+ 组合逻辑 + 终点（reg/output），共四类，reg-to-reg 最核心。工具按终点时钟分路径组，逐组排序找最差路径。端口相关路径要靠输入/输出延迟约束来建模外部环境。

## 6.4 时钟与时钟约束

STA 的一切都围绕时钟展开：工具需要先知道时钟长什么样（周期、占空比），才能判断数据有没有"按时到达"。这一章讲怎么用 SDC 把时钟定义给工具。

◆ 核心观点：时钟约束是整个时序约束的地基。`create_clock` 定义时钟的周期和波形；时钟的 **skew（偏斜）、jitter（抖动）、uncertainty（不确定性）** 会吃掉时序预算，必须建模进去；分频产生的**生成时钟**也要显式定义，否则工具不知道它和源时钟的关系。

### 6.4.1 create\_clock 定义时钟

最核心的命令是 `create_clock`，把某个端口或引脚声明为时钟源：

```tcl

create\_clock -name clk -period 10 [get\_ports clk]

```

• `-period 10`：时钟周期 10ns（对应 100 MHz）；

• `-name clk`：给时钟起名，之后约束里用这个名字引用；

• `[get_ports clk]`：时钟源头，通常是输入端口。

如果时钟不是 50% 占空比，用 `-waveform` 指定边沿时刻：

```tcl

## 周期 10ns，上升沿在 0ns，下降沿在 6ns（60% 高电平）

create\_clock -name clk -period 10 -waveform {0 6} [get\_ports clk]

```

`-waveform {rise fall}` 里第一个数是第一个上升沿，第二个数是第一个下降沿。

### 6.4.2 时钟波形与参数

![](STA_assets/image-0056.png)

图 4-1　时钟波形（Clock waveform）

一个时钟周期内，工具真正关心的是**两个采样沿之间给了多少时间**：

• **period（周期 T）**：相邻两个上升沿（或下降沿）之间的时间；

• **duty cycle（占空比）**：高电平占周期的比例，影响"电平敏感"路径的时间预算；

• **waveform（波形）**：上升沿/下降沿的具体时刻，定义了 duty cycle。

setup 检查用"一个周期"做预算：数据在这个沿发射、下个沿采样，中间的 T 就是最大可用时间。所以**周期直接决定芯片能跑多快**。

### 6.4.3 skew、jitter 与 uncertainty

理想时钟是方波、所有寄存器同时翻转，但真实时钟有各种不理想：

|  |  |  |
| --- | --- | --- |
| 术语 | 含义 | 影响 |
| **skew（偏斜）** | 同一时钟到达不同寄存器的**时间差**（空间上） | 正 skew 帮 setup、害 hold；负 skew 反之 |
| **jitter（抖动）** | 同一寄存器时钟沿**每次出现时刻的波动**（时间上） | 周期变得不确定，吃掉时序预算 |
| **latency（延迟）** | 时钟源到寄存器时钟端的传播延迟 | 影响数据到达时间的对齐 |
| **uncertainty（不确定性）** | skew + jitter 的**总预算**，用 `set_clock_uncertainty` 设 | 从可用周期里扣除 |

约束写法：

```tcl

set\_clock\_uncertainty 0.3 [get\_clocks clk]   # 扣掉 0.3ns 的不确定性

```

`set_clock_uncertainty` 就是告诉工具"时钟没你想的那么准，给我留点余量"，最终体现在 required time 上。

### 6.4.4 生成时钟与时钟分组

很多时钟不是从端口直接进来，而是**由内部逻辑分频/倍频产生**的，要用 `create_generated_clock` 定义：

```tcl

## 由 clk 二分频得到的生成时钟，挂在分频器输出引脚

create\_generated\_clock -name clk\_div2 -source [get\_ports clk] \

-divide\_by 2 [get\_pins u\_div/q]

```

• `-source`：指明它从哪个时钟来；

• `-divide_by 2`：分频倍数；

• 工具据此推导出生成时钟的周期和相位。

此外，多个时钟之间的关系要用 `set_clock_groups` 声明：

```tcl

## 声明 clk1 和 clk2 是异步的，不互相检查时序

set\_clock\_groups -asynchronous -group {clk1} -group {clk2}

```

• **异步（asynchronous）**：两个时钟之间**不检查**任何时序路径（跨时钟域，由 CDC 处理）；

• **同步（synchronous）**：有确定的相位关系，正常检查；

• **逻辑互斥（exclusive）**：同一时刻只有一个有效（如多路选择时钟），也不互相检查。

不声明时钟关系，工具默认把所有时钟当同步，会对本不该检查的跨域路径报一堆假违例——这就是之前 CDC 专题讲的"要显式声明异步域"在 STA 里的落地。

◆ 记忆要点：`create_clock` 定周期/波形是地基；skew/jitter 用 `set_clock_uncertainty` 统一扣预算；分频时钟用 `create_generated_clock -source` 关联源时钟；多时钟用 `set_clock_groups` 声明同步/异步/互斥，避免假违例。

## 6.5 setup/hold 检查与 slack 计算

前面讲了 setup/hold 是什么、时钟怎么定义，这一章把它们合成**两条不等式**——这是 STA 的核心公式，slack 就是这两条不等式的余量。

◆ 核心观点：setup 检查用**最大延时**（t\_pcq + t\_pd），要满足 `T ≥ t_pcq + t_pd + t_setup`；hold 检查用**最小延时**（t\_ccq + t\_cd），要满足 `t_ccq + t_cd ≥ t_hold`。setup 决定最高频率、违例可降频解决；hold 与频率无关、违例降频也没用，只能加缓冲。

### 6.5.1 setup 约束的推导

![](STA_assets/image-0057.png)

图 5-1　setup 约束推导：T ≥ t\_pcq + t\_pd + t\_setup

两个相邻触发器 R1 → R2，R1 在时钟沿发数据，R2 在**下一个**时钟沿采样。数据要走的路：

1. R1 的时钟沿到了，经过 t\_pcq 才把新数据送到 Q；

2. Q 上的数据穿过组合逻辑 CL，花 t\_pd（最大传播延时）；

3. 到达 R2 的 D 端，必须在 R2 时钟沿**之前 t\_setup** 就稳定。

所以总耗时 = `t_pcq + t_pd + t_setup`，它必须**小于等于一个时钟周期 T**：

```

T ≥ t\_pcq + t\_pd + t\_setup

```

这就是 **setup 约束**。它是"最坏情况"约束——全部用最大延时算。周期 T 越小（频率越高），这条越难满足，所以 **setup 违例限制的是最高工作频率**。

### 6.5.2 hold 约束的推导

![](STA_assets/image-0058.png)

图 5-2　hold 约束推导：t\_ccq + t\_cd ≥ t\_hold

hold 关心的是**最小延时**——数据不能"来得太早"，否则会冲掉 R2 正在采样的旧值：

1. R1 时钟沿后，Q **最快**在 t\_ccq 后就开始变（污染延时）；

2. 新数据穿过组合逻辑的**最短**路径 t\_cd（contamination delay）；

3. 到达 R2 的 D 端，必须**在 R2 时钟沿之后 t\_hold 才允许变**。

所以最短路径耗时 `t_ccq + t_cd` 必须**大于等于 t\_hold**：

```

t\_ccq + t\_cd ≥ t\_hold

```

这是"最好情况"约束——全部用最小延时算。注意这条不等式里**没有 T**，也就是说 **hold 违例与时钟频率无关**：不管跑多慢，只要最短路径太快，hold 就违例。

### 6.5.3 arrival time 与 required time

![](STA_assets/image-0059.png)

图 5-3　setup/hold 检查示意（Setup and hold checks）

工具不直接套上面的公式，而是把每条路径算成两个时间，相减得 slack：

• **Arrival time（到达时间）**：数据实际到达终点 D 端的时间 = 起点发射时间 + 路径延时；

• **Required time（要求时间）**：数据**最晚必须**到达的时间 = 采样沿时间 − t\_setup（setup 检查时）。

工具沿路径逐级累加延时得到 arrival，再根据时钟沿和约束算出 required，两者一减：

```

slack = required time − arrival time

```

• **slack ≥ 0**：满足时序，越大余量越足；

• **slack < 0**：违例，负得越多越严重。

setup 检查里 required 往前扣 t\_setup，hold 检查里 required 往后加 t\_hold，方向相反，所以同一个电路要分别做两次检查。

### 6.5.4 slack 与最小周期

![](STA_assets/image-0060.png)

图 5-4　逻辑太快→hold 违例、太慢→setup 违例

把 setup 公式变形，就能算出芯片能跑的**最高频率**：

```

T\_min = t\_pcq + t\_pd + t\_setup

f\_max = 1 / T\_min

```

而 hold 公式里没有 T，说明：

• **setup 违例** → 降低频率（加大 T）就能解决，代价是芯片变慢；

• **hold 违例** → 降频**没用**，只能往最短路径上**加缓冲（buffer）**，把 t\_cd 拉大。

这就是为什么实际工程里"修 hold 要插 buffer、修 setup 要优化逻辑/降频"。violation 波形图上能直观看到：组合逻辑太快 → hold 违例，太慢 → setup 违例，中间是安全窗口。

◆ 记忆要点：两条铁律——`T ≥ t_pcq + t_pd + t_setup`（setup，用 max），`t_ccq + t_cd ≥ t_hold`（hold，用 min）。slack = required − arrival，负即违例。setup 违例降频可解、限最高频率；hold 违例与频率无关、只能插 buffer。

## 6.6 I/O 与设计约束（SDC）

内部 reg-to-reg 路径只要有时钟约束就能查，但**芯片边界上的路径**（in-to-reg、reg-to-out）还缺"外部环境"的信息——工具不知道芯片外面的信号什么时候来、负载有多重。这一章补上这些约束。

◆ 核心观点：输入输出约束的本质是**给芯片边界建模外部环境**：`set_input_delay` 描述外部信号到达芯片端口的延时，`set_output_delay` 描述输出到外部寄存器还要走的延时；`set_load`/`set_drive` 建模负载和驱动能力；max\_transition/max\_capacitance/max\_fanout 是工艺的"设计规则约束"，不是时序预算，违例必须修。

### 6.6.1 输入输出延迟

![](STA_assets/image-0061.png)

图 6-1　设计级时序约束（Design-level timing constraints）

`set_input_delay` / `set_output_delay` 都**相对于某个时钟**给出，单位是时间：

```tcl

## 外部数据相对 clk 有 2ns 延迟到达 chip 的 din 端口

set\_input\_delay -clock clk 2.0 [get\_ports din]

## 芯片输出 dout 之后，外部寄存器还要 3ns 才采到（含外部 setup）

set\_output\_delay -clock clk 3.0 [get\_ports dout]

```

它们的含义：

• **set\_input\_delay = 外部逻辑的延时 + 外部寄存器的 t\_pcq**——数字越大，说明外部数据"来得越晚"，留给芯片内部的时间越少；

• **set\_output\_delay = 芯片外部还要走的延时 + 外部寄存器的 t\_setup**——数字越大，芯片输出必须"越早送出"。

这两条把"芯片 + 外部电路"拼接成一个完整的 reg-to-reg 路径，工具才能算端口的 arrival/required time。

### 6.6.2 负载与驱动

输出端接多大的负载、输入端被谁驱动，直接决定延时，所以要建模：

```tcl

set\_load 0.5 [get\_ports dout]              # 输出端接 0.5pF 电容负载

set\_driving\_cell -lib\_cell BUFX1 [get\_ports din]  # 输入端被 BUFX1 驱动

set\_drive 0.1 [get\_ports din]              # 或用驱动电阻 0.1 建模驱动能力

```

• `set_load`：给输出端口挂电容，影响输出转换时间和输出延时；

• `set_driving_cell`：指定输入端由某个库单元驱动，工具用它查输入延时；

• `set_drive`：用"驱动电阻"近似建模，更粗略但简单。

### 6.6.3 设计规则约束

还有一类约束**不是时序预算，而是工艺制造/可靠性要求**，统称设计规则约束（DRC）：

|  |  |  |
| --- | --- | --- |
| 约束 | 命令 | 含义 |
| 最大转换时间 | `set_max_transition` | 信号翻转不能太慢，否则功耗/噪声/延时都恶化 |
| 最大电容 | `set_max_capacitance` | 一个节点上的负载电容不能超限，否则驱动不动 |
| 最大扇出 | `set_max_fanout` | 一个输出最多接多少个输入 |

时序约束（setup/hold）违例可以通过调时钟、插流水级来权衡；但 **DRC 违例是硬约束**，代表电路可能根本工作不正常或不可靠，必须修复（换更强的驱动单元、加 buffer 拆分扇出）。

◆ 记忆要点：`set_input_delay`/`set_output_delay` 用外部延时把芯片边界拼成完整路径；`set_load`/`set_driving_cell`/`set_drive` 建模负载与驱动；max\_transition/max\_cap/max\_fanout 是设计规则硬约束，违例必修。三类合起来才是完整的 SDC 约束。

## 6.7 时序例外

默认情况下，工具假设每条路径都必须在**一个时钟周期**内完成。但真实设计里有很多路径"不该按一个周期查"——多周期运算、永远不激活的组合路径等。这些要靠**时序例外（timing exceptions）**告诉工具"这条路径特殊对待"。

◆ 核心观点：时序例外是"把默认约束改掉"的手段：`set_multicycle_path` 告诉工具某条路径允许花多个周期；`set_false_path` 直接告诉工具某条路径**不检查**；`set_max_delay`/`set_min_delay` 用绝对延时替代周期约束。用对了能消除假违例，用错了会掩盖真问题。

### 6.7.1 多周期路径（multicycle path）

![](STA_assets/image-0062.png)

图 7-1　多周期路径的 setup 检查（Multicycle path setup）

有些运算天然需要多个周期——比如乘法器要 2 拍、慢速总线要 3 拍。如果工具还按"1 周期"检查，就会报假 setup 违例。

```tcl

## 数据从 R1 到 R2 允许用 2 个周期

set\_multicycle\_path 2 -setup -from R1 -to R2

set\_multicycle\_path 1 -hold  -from R1 -to R2

```

关键细节：

• **setup 多周期**：`-setup 2` 表示数据可以用 2 个周期到达（发射沿之后第 2 个采样沿才查）；

• **hold 多周期**：setup 改完之后，**hold 检查的沿也自动跟着移**，通常要配套设 `-hold 1` 把 hold 检查沿拉回正确的沿，否则 hold 会误报。

简单记：**setup 设成 N 个周期，hold 就设成 N−1**（即 `-hold 1` 对应 setup 2、`-hold 2` 对应 setup 3）。

### 6.7.2 虚假路径（false path）

有些路径**在功能上永远不会发生**，或者发生与否**不影响正确性**，检查它们纯属浪费时间、还报假违例。典型场景：

• **测试模式路径**：scan 链、测试时钟下的路径，正常功能时不激活；

• **跨异步时钟域**：已经用同步器处理过的 CDC 路径，时序本来就不相关；

• **互斥信号**：两个不会同时有效的信号之间的路径。

```tcl

## 声明从 clk1 域到 clk2 域的路径为 false path（异步，不检查）

set\_false\_path -from [get\_clocks clk1] -to [get\_clocks clk2]

## 声明 scan 使能相关的路径不检查

set\_false\_path -through [get\_pins scan\_enable]

```

注意：false path 和 `set_clock_groups -asynchronous` 有重叠——后者是"整个时钟组之间都不查"，前者更精细（可以只指定 `-through` 某根线）。

### 6.7.3 最大/最小延时约束

有时候不想用"相对时钟周期"来约束，而是直接给一条**绝对延时**：

```tcl

set\_max\_delay 5.0 -from [get\_ports din] -to [get\_ports dout]  # 这条路径最长 5ns

set\_min\_delay 1.0 -from [get\_ports din] -to [get\_ports dout]  # 最短也不能短于 1ns

```

• `set_max_delay`：等价于"这条路径的 setup 预算就是 5ns"（不管时钟多少）；

• `set_min_delay`：等价于"这条路径至少要有 1ns 延时"（用于 hold、或纯组合路径）。

这类约束常用于**没有时钟的纯组合路径**（in-to-out）或**跨时钟但需要定绝对延时的接口**。

◆ 记忆要点：多周期路径 `set_multicycle_path N -setup` 配 `-hold N-1`；假路径 `set_false_path` 直接不查（异步域、scan、互斥信号）；`set_max_delay`/`set_min_delay` 用绝对延时替代周期约束。例外是双刃剑——消除假违例，但也可能掩盖真问题，要谨慎。

## 6.8 延迟计算与工艺角

前面所有公式里的 t\_pd、t\_ccq 这些延时，到底是怎么算出来的？为什么同一个设计要"跑好几个角"？这一章讲延时的来源和工艺角（corner）的体系。

◆ 核心观点：路径延时 = **单元延时**（cell delay，查库表）+ **线延时**（net delay，靠寄生 RC）。库里的延时是 min/typ/max 三个值，对应不同 PVT 组合；**setup 用最慢的 max 角、hold 用最快的 min 角**。工艺偏差用 OCV/CRPR 建模，避免过度悲观或漏报。

### 6.8.1 单元延时与线延时

一条路径的总延时拆成两部分：

1. **Cell delay（单元延时）**：信号穿过一个逻辑门/触发器内部的时间。它由**输入转换时间（input slew）**和**输出负载电容（load）**决定，工具从标准单元库的延时表（查表插值）得到。

2. **Net delay（线延时）**：信号沿金属连线传播的时间，由连线的**寄生电阻电容（RC）**决定。综合阶段用线负载模型（wireload）**估算**，布局布线后用 SPEF 提取的**真实 RC**。

```

路径延时 = Σ cell delay + Σ net delay

```

其中 net delay 在先进工艺里占比越来越大（线延迟超过门延迟），所以布局布线后的 STA 才真正准。

### 6.8.2 min/typ/max 与工艺角

![](STA_assets/image-0063.png)

图 8-1　最坏条件下的 setup 检查（Setup check using worst-case conditions）

![](STA_assets/image-0064.png)

图 8-2　最好条件下的 hold 检查（Hold check using best-case conditions）

同一个单元，延时不是定值，而是随 **PVT（Process 工艺、Voltage 电压、Temperature 温度）** 变化。库里给每个时序弧存三档：

|  |  |  |
| --- | --- | --- |
| 档位 | 含义 | 用在 |
| **max（慢角）** | 延时最大（慢工艺/低电压/高温） | **setup 检查** （最坏情况） |
| **min（快角）** | 延时最小（快工艺/高电压/低温） | **hold 检查** （最坏情况） |
| **typ（典型）** | 标称值 | 参考 |

为什么这样配？因为：

• **setup** 要"数据来得别太晚"，最危险的是所有延时都**最大**（慢角）；

• **hold** 要"数据别来得太早"，最危险的是所有延时都**最小**（快角）。

所以正确做法是**两个角都跑**：max 角验 setup、min 角验 hold。只跑 typ 会漏掉两边的真实风险。

### 6.8.3 OCV 与 CRPR

工艺偏差不仅是"整片芯片统一快或统一慢"，更麻烦的是**同一片芯片上，不同位置的单元快慢不一致**——这叫 **On-Chip Variation（OCV，片上偏差）**。

• **OCV**：对 setup 检查，把数据路径的延时"往大了放"、时钟路径的延时"往小了放"（或反之），用一个**减免系数（derate）**模拟片上偏差；

• **CRPR（Clock Reconvergence Pessimism Removal）**：时钟树上前半段是**共用的**（同一段 buffer 同时驱动发射和采样寄存器），这部分偏差不该算两次。CRPR 把这部分"过度悲观"的减免去掉，让结果更准。

之后还有更精细的 **AOCV（Advanced OCV，按路径深度给不同 derate）** 和 **POCV（Parametric OCV，用统计分布）**，本质都是"更精准地建模片上偏差，避免悲观又不漏报"。

◆ 记忆要点：延时 = cell delay（查库）+ net delay（寄生 RC）。库存 min/typ/max 三档，setup 用 max（慢角）、hold 用 min（快角），两个角都要跑。片上偏差用 OCV 建模、CRPR 去掉共有时钟路径的重复悲观，进阶有 AOCV/POCV。

## 6.9 时序报告与违例修复

前面全是"原理"，这一章落地到"操作"——怎么读 report\_timing 报告、见到 setup/hold 违例怎么修、签核前要过哪些检查。

◆ 核心观点：`report_timing` 报告的关键是**起点、终点、路径延时、slack** 四个要素。setup 违例修"慢"——优化逻辑、减级数、降频、加大驱动；hold 违例修"快"——往最短路径插 buffer、加大延时。签核前还要用 `check_timing` 查约束是否完整。

### 6.9.1 report\_timing 报告解读

`report_timing` 是 STA 最常用的命令，把最差的一条路径打印出来。一条典型的 setup 报告长这样：

```

Startpoint: reg\_a/Q (rising edge-triggered flip-flop clocked by clk)

Endpoint:   reg\_b/D (rising edge-triggered flip-flop clocked by clk)

Path Group: clk

Path Type:  max

Point                       Incr      Path

-----------------------------------------------------------

clock clk (rise edge)        0.00      0.00

clock network delay (ideal)  0.00      0.00

reg\_a/CK (DFF)               0.00      0.00 r

reg\_a/Q (DFF)                0.15      0.15 r

U1/Z (NAND)                  0.20      0.35 f

U2/Z (NOR)                   0.18      0.53 r

reg\_b/D (DFF)                0.00      0.53 r

data arrival time                    0.53

clock clk (rise edge)                10.00

library setup time                  -0.10

data required time                   9.90

-----------------------------------------------------------

slack                                9.37  (MET)

```

读法：**从上往下逐级累加延时**得到 arrival time（0.53），**从时钟周期 10ns 里扣掉 setup 要求 0.10ns** 得到 required time（9.90），两者相减 = slack（9.37）。正数 `MET` 表示满足，负数 `VIOLATED` 表示违例。

### 6.9.2 setup 违例怎么修

setup 违例 = 数据来得太慢（slack < 0）。修法围绕"**减小数据路径延时**"或"**放宽预算**"：

1. **优化逻辑**：减少组合逻辑级数、改用更快的单元、拆分大扇出；

2. **插入流水级**：把长组合路径拆成多拍，代价是多一拍延迟（改变功能时序）；

3. **降低频率**：加大时钟周期，直接放宽预算（最简单，但芯片变慢）；

4. **加大驱动/换强单元**：减小 cell delay 和转换时间；

5. **调整约束**：确认是真实路径再修（先排除 false path / multicycle）。

### 6.9.3 hold 违例怎么修

hold 违例 = 数据来得太快（最短路径太短）。**降频没用**（hold 与频率无关），唯一方向是"**把最短路径拉长**"：

1. **插入缓冲（buffer）**：在最短路径上插 buffer，增加 t\_cd；

2. **加大单元延时**：换更慢的单元；

3. **修 clock skew**：调整时钟树让采样沿"晚一点"到；

4. **检查多周期约束**：hold 多周期设错常导致假 hold 违例（第 7 章的 `-hold N-1`）。

记住方向：**setup 修"慢"、hold 修"快"**，两者手法正好相反。

### 6.9.4 时序签核 checklist

正式签核（signoff）前，用 `check_timing` 检查约束是否完整，并逐项核对：

• [ ] 所有时钟都已 `create_clock`，没有"未定义时钟"的端口；

• [ ] 所有输入/输出端口都有 input/output delay；

• [ ] 异步时钟域已用 `set_clock_groups -asynchronous` 或 `set_false_path` 隔离；

• [ ] 多周期路径已声明 `set_multicycle_path`（含配套 hold）；

• [ ] max 角验 setup、min 角验 hold，两个角都跑过；

• [ ] 所有 DRC（max\_transition/max\_cap/max\_fanout）违例已清；

• [ ] 报告里的 slack 全部 ≥ 0（或剩余的违例已逐条确认并豁免）。

◆ 记忆要点：report\_timing 看「起点→终点→路径延时→slack」；slack = required − arrival，正 MET 负 VIOLATED。setup 违例修慢（优化逻辑/插流水/降频/强驱动），hold 违例修快（插 buffer/加延时），方向相反。签核前 check\_timing 查约束完整性，max/min 两角都跑。

---

# 7. 芯片时序分析：Setup和Hold的两种时序风险

> 来源：https://mp.weixin.qq.com/s/9eZi2nHPt6kwGbtl69xcAg
> 作者：DMXAI
> update 2026/12/26 09 : 36

两个触发器之间的组合逻辑，即使功能完全正确，数据也可能因为时序问题被错误采样。数据到得太晚，接收触发器来不及采样前一拍发出的结果。下一拍的数据来得太早，又可能干扰接收触发器正在进行的采样。

芯片设计中的Setup（建立时间）和Hold（保持时间）检查，就是为了给触发器的采样留出足够的时间。我们以一条常见的寄存器间路径为例，看看这两个时间要求是怎样约束电路的。

## 7.1 同一个时钟沿，两端在做不同的事

假设触发器A的输出Q经过一段组合逻辑接到触发器B的输入D。两者使用同一个时钟，都是上升沿触发，每拍传输一次数据。

第一个上升沿到来时，A采样自己的输入，经过一段时钟到输出的延迟（Clock-to-Q），Q端才发生相应变化。数据还要走过组合逻辑和连线，最后到达B的D端。等下一个上升沿到来，B就应该采到这份数据。

触发器内部的采样电路对输入数据的稳定时间有一定要求。对于本文讨论的、具有正建立时间和正保持时间的触发器，D端的数据必须在采样沿之前提前稳定，并在采样沿之后继续保持一段时间。建立时间和保持时间的具体数值由触发器的电路特性决定，可以从相应的时序库中获得。

在理想RTL仿真中，寄存器更新和数据传递通常没有实际门级延迟。到了物理实现阶段，时钟和数据都需要时间才能走到目的端，采样能否成功也就成了需要单独检查的问题。

## 7.2 Setup：数据最晚什么时候到

假设时钟周期为1ns（对应1GHz），B的Setup时间为0.10ns。第一个时钟沿在0ns时到达A，下一个时钟沿在1ns时到达B，暂时认为时钟到达两个触发器的延迟相同。

B要求数据提前0.10ns稳定，因此A发出的数据最晚必须在0.90ns到达B的D端。假设从A的时钟沿到B的D端，经过Clock-to-Q、组合逻辑和连线的最大延迟为0.95ns，就晚了0.05ns。

时序报告中的Slack（时序裕量）用来表示实际时序与要求之间还剩多少时间。对于Setup检查，用要求到达时间减去数据最晚到达时间即可得到裕量。

Setup Slack = 1 − 0.10 − 0.95 = −0.05ns

负值说明这条路径存在Setup违例。在本文的简化条件下，将时钟周期增加到1.2ns，数据便有了更长的传播时间，Setup裕量也由−0.05ns变成了+0.15ns。

## 7.3 Hold：下一份数据最早什么时候到

0ns的时钟沿到来时，B正在采样A上一拍送来的数据。与此同时，A也在采样自己的输入，准备发出下一份数据。

如果B的Hold时间为0.08ns，那么在0ns之后的0.08ns内，D端的原有数据还必须保持稳定。A新发出的数据不能早于这段时间结束时到达B。

假设这条路径包含Clock-to-Q在内的最小延迟为0.10ns，新数据最早在0.10ns到达，Hold裕量为：

Hold Slack = 0.10 − 0.08 = +0.02ns

这条路径满足Hold要求。若最小延迟缩短到0.05ns，裕量就会变成−0.03ns。此时D端过早发生变化，B可能无法可靠地采到原有数据。

在时钟偏斜和路径延迟不变的情况下，降低时钟频率可以改善Setup裕量，但无法解决这条路径的Hold违例。DMXAI芯片验证

![](STA_assets/image-0065.png)

## 7.4 时钟偏斜怎样改变时序裕量

实际芯片里的时钟由时钟树送到各个触发器。两条分支的连线长度、缓冲器和负载通常不同，同一个时钟沿到达A和B的时间也可能不同。这个到达时间之差就是时钟偏斜（Clock Skew）。

把时钟偏斜定义为B的时钟到达时间减去A的时钟到达时间。仍使用前面的1ns周期，假设B的时钟比A晚到0.10ns，其他条件保持不变。现在A的发送时钟沿仍在0ns，B在1.10ns采样，Setup的最晚数据到达时刻就变成了1.00ns。

原本0.95ns到达的数据已经能够赶上采样，Setup裕量变为+0.05ns。但B在0.10ns时也有一个属于当前周期的采样沿，原有数据必须保持到0.18ns。新数据最早仍在0.10ns到达，因此Hold裕量变为−0.08ns。

| 条件 | Setup裕量 | Hold裕量 |
| --- | --- | --- |
| 1ns周期、无偏斜 | −0.05ns | +0.02ns |
| 1.2ns周期、无偏斜 | +0.15ns | +0.02ns |
| 1ns周期、B的时钟晚到0.10ns | +0.05ns | −0.08ns |

这些都是假设的简化算例。真实时序分析会在不同工艺、电压、温度条件下考虑数据和时钟路径的延迟，还要计入时钟不确定性等因素。文中使用的普通同域单周期关系，也需要根据实际时钟及多周期等约束调整。

![](STA_assets/image-0066.png)

## 7.5 两种违例的修复方向

如果Setup违例主要是因为数据路径太慢，可以通过调整组合逻辑、优化布局布线或采用合适的标准单元减小最大延迟。若系统允许增加流水线级数和传输周期数，还可以加一级流水，把过长的组合逻辑拆到不同周期中。这样做也需要调整上层的控制和数据对齐关系。

Hold违例则可能需要增加数据路径的最小延迟。例如，在ASIC的物理实现中，可以在需要修复的分支上插入缓冲器或延迟单元，让新数据晚一些到达。若问题来自时钟偏斜，还可以调整时钟树，但同一个触发器往往连接着多条数据路径，改变它的时钟到达时间会影响其他路径。

增加数据延迟通常也会占用Setup的时间预算。像前面那条路径，即使Hold通过，如果Setup已经没有多少裕量，再增加延迟就可能引入新的Setup违例。OpenROAD的时序修复流程也考虑这个问题，默认限制修复Hold时插入的缓冲器不能造成新的Setup违例。每次物理修改后，需要重新检查受影响路径的两类时序。

## 7.6 时序报告里的几个数怎样看

以Vivado的时序汇总报告为例，最大延迟分析和最小延迟分析分别有自己的裕量统计。对于本文讨论的寄存器数据路径，可以关注这几个指标。

| 指标 | 含义 |
| --- | --- |
| WNS（Worst Negative Slack） | 最大延迟分析中的最差裕量，可能为正值或负值 |
| TNS（Total Negative Slack） | 将每个违例端点最差的负裕量相加 |
| WHS（Worst Hold Slack） | 最小延迟分析中的最差裕量 |
| THS（Total Hold Slack） | 每个Hold类违例端点最差负裕量的总和 |

例如，WNS为−0.05ns、TNS为−30ns，表示最差端点的最大延迟检查缺少0.05ns，而所有违例端点的最差负裕量累计为−30ns。还要结合违例端点数量，才能了解问题涉及的范围。

修复时序违例时，需要打开具体路径报告，核对发送与接收触发器、采用的时钟沿、数据延迟、时钟偏斜和裕量计算。同时也要检查时钟定义、输入输出延迟和时序例外是否符合实际设计。没有被正确约束的路径，可能根本没有进入应有的检查范围。

---

# 8. Pre-CTS 与 Post-CTS：时钟树综合前后时序分析有什么区别

> 来源：https://mp.weixin.qq.com/s/UCnK9VvsdmO21EQThxiitA
> 作者：最初的梦想
> update 2026/12/26 09 : 37

## 8.1 Pre-CTS：我们看到的是“带预算的理想时钟”

![](STA_assets/image-0067.jpg)

在**时钟树综合（CTS）**之前，综合和布局工具还没有为每个触发器插入实际的时钟缓冲器和连线，所有触发器的时钟引脚看到的通常是 `create_clock` 定义的一个理想边沿。这个边沿从概念上的根节点出发，延迟基本为零，或者只是一个经验性的 `set_clock_latency` 预估值。换句话说，Pre-CTS 阶段并没有真实的 clock path，工具只能用“理想时钟 + 不确定性预算”来近似未来的真实情况。

为了让这种近似不至于过度乐观，工程师会把**时钟不确定性**（`set_clock_uncertainty`）打得比较大。这个预算里通常包含几部分：时钟树本身的 skew、PLL/时钟源 jitter、PVT 偏差、以及留给 CTS 和后端签核的一份 guardband。以一颗 1GHz 左右的 SoC 为例，Pre-CTS 的 setup uncertainty 常见取值在 **80~150ps**，hold uncertainty 可能在 **20~50ps**；频率更高或工艺更先进时，这个预算还要再宽一些。hold 之所以通常比 setup 小，是因为 hold 对全局抖动不敏感，但对两个触发器之间真实的时钟 skew 很敏感；如果预算给得太松，反而会让数据路径 unnecessarily 变慢。

`set_clock_latency` 在 Pre-CTS 阶段也扮演重要角色。I/O 约束中的 `set_input_delay` 和 `set_output_delay` 都需要知道芯片端口到内部第一级/最后一级触发器之间的时钟到达时间。如果 CTS 之前完全不预估这个延迟，端口时序和内部流水线会脱节。多数项目会把 source latency 设成 0，network latency 给一个经验值，例如 **200~400ps**，并在 Post-CTS 时用真实传播值替换。

这种预算机制自带两面性。估算太乐观，Post-CTS 之后 setup 会大面积报错；估算太悲观，又会让综合和布局阶段过度插入缓冲、选择更慢的 cell、甚至多放流水线级数，白白牺牲面积和功耗。所以 Pre-CTS 的 uncertainty 怎么定，通常是一个项目 kickoff 阶段就定下的经验数字，而不是随手拍出来的。

## 8.2 Post-CTS：真实时钟树把估算拉回地面

![](STA_assets/image-0068.jpg)

CTS 完成后，时钟网络里已经有真实的缓冲器、反相器、金属连线和 RC 延迟。此时 STA 工具需要被告知停止“理想时钟”假设，改用 `set_propagated_clock [all_clocks]`，让时钟边沿从根节点实际传播到每个叶子触发器。于是 launch clock path 和 capture clock path 的延迟不再是一个统一预算，而是两条真实的路径：它们的 cell delay、net delay、slew 衰减、串扰影响都会被逐条计算。

最大的变化是**已知的 skew 分量从不确定性预算里被剥离出来**。Pre-CTS 的 uncertainty 里包含对 skew 的猜测；Post-CTS 的 skew 已经由真实 clock tree 决定，因此 `set_clock_uncertainty` 应当下降，通常只剩下 jitter、SI 噪声 margin 和少量 guardband。对同一个 1GHz 设计，Post-CTS 的 setup uncertainty 可能降到 **30~60ps**，hold uncertainty 可能只剩 **10~20ps**。如果仍然保留 Pre-CTS 的百皮秒级 uncertainty，签核会过度悲观，导致不必要的 ECO。

真实时钟树还带来了**共路径悲观去除（CPPR）**的问题。在理想模型里，launch 和 capture 时钟路径彼此独立，STA 会分别对它们取 worst-case early/late；实际上，两条时钟路径在到达最近公共点之前走的是同一段金属和缓冲器，不可能一边取最快工艺角、另一边取最慢工艺角。Post-CTS 分析通常要启用 CPPR，把这一段共同路径的重复悲观修掉。Pre-CTS 阶段因为没有真实树结构，CPPR 要么关闭，要么只能做非常粗糙的估算。

另外，CTS 本身会引入工程优化选项。工具可以做**useful skew**：故意让某些触发器早到或晚到一点，用来吃掉关键路径上的 setup slack；但这又会恶化 local hold，需要在 hold 修复阶段补回去。时钟门控（clock gating）的检查也从理想的 `set_clock_gating_check` 变成真实的 setup/hold 对钟控门与时钟沿的时序要求。Post-CTS 还要看时钟信号的 slewrate：缓冲器驱动不足会导致时钟过渡时间恶化，进一步影响 cell delay 和功耗。

## 8.3 SDC 里真正会变的那几行

Pre-CTS 和 Post-CTS 的 SDC 文件大体一致，但有几行会明显改变含义：

- `set_clock_uncertainty`

  ：Pre-CTS 包含 skew + jitter + guardband；Post-CTS 只保留 jitter + SI margin +  residual guardband。setup 和 hold 的数值通常分别下调。
- `set_clock_latency`

  ：Pre-CTS 是经验预估，用于对齐 I/O 和内部时序；Post-CTS 用真实传播延迟，很多时候 network latency 不再手动设置，只保留 source latency 用于顶层或接口模型。
- `set_propagated_clock`

  ：Post-CTS 必须加上，否则工具仍按理想时钟计算，签核结果无效。
- `set_clock_transition`

  ：Pre-CTS 常在根节点给一个理想 transition；Post-CTS 应该移除或只作用于输入端口，让工具用真实 RC 计算。
- `set_timing_derate -clock`

  ：Post-CTS 的 OCV/POCV  derate 直接作用于 launch 和 capture 时钟路径，对 setup/hold 影响极大。Pre-CTS 阶段即使设置了 clock derate，也因为 clock path 是理想模型而意义有限。
- CPPR 相关设置：Post-CTS 启用，例如 PrimeTime 里的 `set_clock_uncertainty -cppr` 或 `update_timing -full` 后做 pessimism reduction。Pre-CTS 通常关闭。

这些差异意味着不能把 Pre-CTS 的 SDC 原封不动拿到 Post-CTS 去 signoff。签核团队会维护一份 Post-CTS 专用 SDC，并定期与前端 SDC 做 diff 审核。

## 8.4 工程阶段不同，信的指标也不一样

![](STA_assets/image-0069.jpg)

Pre-CTS 时序分析的本质是**趋势判断和早期预算**。它用于 RTL 综合评估、逻辑级数检查、流水线阶段划分、宏模块摆放、IO ring 规划。你能接受的误差是几十到上百皮秒，重点是不要让架构方向出错。这个阶段的 WNS/TNS 如果出现小幅负数，通常不需要 panic，只要不确定度预算留得合理，后面还有 CTS 和物理优化空间。

Post-CTS 则是**签核阶段的事实标准**。时钟树已定，数据路径也大致收敛，任何负 slack 都需要真实的修复手段：useful skew 调整、数据路径 ECO、cell sizing、VT swap、hold buffer 插入、时钟线 shielding、甚至局部重新布线。一个常见的现场是：Pre-CTS 看起来 setup 还有不少 margin，CTS 一插完突然就红了几百条 path。原因往往是真实 skew 的分布恰好和几条关键数据路径的 launch/capture 配对撞上了，而 Pre-CTS 用的是一个平均预算，无法刻画这种空间相关性。

另一个容易忽视的坑是多工艺角。时钟树延迟在不同 PVT 下的变化并不只是等比例缩放；低温快角下 clock buffer 驱动强、net RC 小，某些 path 的 hold 会变紧；高温慢角下 setup 变紧。Post-CTS 必须在所有签核 corner 上同时看过，而不是只修某一个角。

本文图片由AI辅助生成

---

# 9. (B1-37) 不给激励，静态时序分析(STA) 怎样覆盖全部时序路径

> 来源：https://mp.weixin.qq.com/s/QBe8LVQL4LYEVT-tF8_1eg
> 作者：祝壹零
> update 2026/12/26 09 : 43

![](STA_assets/image-0070.jpg)

一颗芯片的门级回归跑了几千个测试，带着 SDF 反标的延迟，在目标频率下全部通过。交给签核时，STA 却在 ECC 纠错路径上报出 setup 违例：只有读出数据带单 bit 错误、同时访问落在某一组 bank 时，这条路径才会被激活。回归里没有一个用例同时满足这两个条件，所以它在波形里从未翻转过。

仿真没有激活的路径，STA 为什么能查到？它并没有给电路任何激励。

原因在于 STA 根本不计算逻辑值。它把电路看成一张有向图，只沿着图传播"跳变最晚什么时候到"这一个量；每个节点从所有输入里取最大值往后传，一遍扫描就隐含地覆盖了经过这个节点的全部路径，计算量随电路规模线性增长。代价是它不知道哪些路径在功能上不可能出现，也回答不了功能对不对。

这篇讲清三件事：STA 怎样不靠激励覆盖全部路径，这种做法带来哪些悲观，以及哪些问题仍然只能交给仿真。

01 两种方法算的是不同的量

动态仿真算的是逻辑值随时间的变化。给定一组激励，仿真器按事件驱动的方式推进：某个输入变了，就计算受影响的门在什么时刻输出什么值，再把新产生的事件排进队列。门级仿真加上 SDF 反标的延迟后，波形里的时间是真实的，但它只能说明这组激励激活了的那些路径表现如何。

STA 算的是时间本身，不关心值。它假设每个时序起点都可能发生上升或下降跳变，只问两件事：跳变最晚什么时候到达每个寄存器的 D 端，最早什么时候到达。某一拍里信号是 0 还是 1，它不需要知道。

打个比方，仿真像跟车记录：选定几辆车，记下它们各自走了哪条路、几点到达每个路口，没被选中的车走过的路，记录里没有。STA 像在每个路口立一块牌子，只写"所有可能经过这里的车，最晚几点到"。按顺序把全部路口算完，就知道终点最晚几点会有车到，不用一辆一辆地跟。

02 时序图上的到达时间传播

STA 先把网表转换成时序图（timing graph）：节点是单元的 pin，边是 timing arc。单元内部从输入 pin 到输出 pin 的边叫 cell arc，延迟由 Liberty 库中的查找表给出，表的两个索引是输入 transition 和输出负载电容，表格点之间做插值；单元之间的连线叫 net arc，延迟由 SPEF 中的寄生 RC 算出。上升和下降分开计算，arc 的 unateness（positive、negative 或 non-unate）决定输入的上升跳变对应输出的哪一种跳变。

![](STA_assets/image-0072.jpg)

传播从时序起点开始，起点是寄存器的时钟端和设计的输入端口。工具按拓扑顺序处理每个节点，节点的到达时间（arrival time）取它所有输入边上"上游到达时间加边延迟"的最大值。图 1 里，U3 有两个输入，一路在 0.25 ns 到达，一路在 0.40 ns 到达，做 setup 分析时 U3 只把 0.40 ns 加上自身延迟往后传，0.25 ns 那一路不再参与后面的计算。信号到达终点 FF2 的 D 端是 0.65 ns。

另一侧从捕获时钟出发计算要求时间（required time）：时钟周期 1.00 ns 减去 FF2 的 setup 时间 0.08 ns，得到 0.92 ns。slack 等于要求时间减到达时间，这里是 +0.27 ns，为正表示满足。hold 检查用的是同一张图，改为在每个节点取最早到达时间，再与捕获沿加 hold 时间比较。

这种做法叫 graph-based analysis（GBA），它的效率全部来自"取最大值"这一步：一个节点之后的计算只依赖这一个数，不需要知道它来自哪条路径。图 1 右侧是一个极端但并不罕见的结构：k 级两路分叉再汇聚，路径数是 2^k，节点数只有 3k+1。k 等于 20 时有一百多万条路径，图里只有 61 个节点。STA 每条边只处理一次，运行时间随边数线性增长。仿真要说明这一百多万条路径都没有问题，就得逐一构造能激活它们的激励，其中很多路径需要几个控制信号同时取特定值，随机测试几乎碰不到，开头的 ECC 路径就属于这一类。

报告时序路径时，工具从违例最严重的终点出发，沿着"取到最大值的那条输入边"往回追溯，把最差路径逐级列出来；需要更多路径时，再按 slack 排序展开。报告里逐条列出的路径只是结果的展示，计算在传播阶段已经完成。

03 不看逻辑值的代价：悲观

STA 不推算逻辑值，也就无法判断一条路径在功能上能不能被激活。图 2 左侧是一个典型例子：两级 mux 共用同一个选择信号 S，慢路径 A 经过第一级 mux 需要 S=1，第一级的输出经过第二级 mux 需要 S=0。两个条件不能同时成立，A 穿过两级 mux 到达寄存器的这条路径在功能上不存在，STA 照样把它当作最差路径报告。这类路径叫 false path。

处理办法有两种：修改结构，让功能上真实的最差路径成为图上的最差路径；或者在 SDC 里用 set\_false\_path -through 把它排除。另一类常见的例外是 multicycle path：数据每隔几拍才更新一次，捕获端也只在对应的周期采样，可以用 set\_multicycle\_path 放宽检查。芯片有多种工作模式时，用 set\_case\_analysis 把模式信号固定为常数，STA 沿常数传播，把这个模式下不可能翻转的路径排除掉。

这些例外都是设计者告诉 STA 的，STA 自己不会验证它们是否成立。一条写错的 false path 会让真实的违例从报告里消失，签核报告却是干净的。

悲观还有一个来源在 GBA 本身。汇聚节点向后传播的是最大到达时间和最差 transition，二者可能来自不同的输入，下游单元按这个最差 transition 查表，算出的延迟偏大。path-based analysis（PBA）沿被报告的那一条路径重新计算 transition 和延迟，去掉这部分悲观量。PBA 慢得多，通常只对 GBA 结果里 slack 接近零或略负的路径做，避免为实际不存在的违例插 buffer、加大单元。

![](STA_assets/image-0074.jpg)

04 STA 看不到的，仍然要交给仿真

STA 能给出的结论是：在约束成立的前提下，所有被约束的路径在所有分析过的 corner 下满足时序。约束之外、时序之外的问题，它回答不了：

- 功能是否正确。逻辑写错了，STA 照样能把错误的逻辑算得很准。功能由 RTL 仿真和形式验证负责。
- 时序例外是否成立。false path 和 multicycle path 的前提是功能上的条件，带 SDF 的门级仿真可以在具体场景里检查这些条件，形式工具也能验证其中一部分。
- 复位、初始化和 X 传播。RTL 仿真对 X 的处理偏乐观，门级仿真更接近实际电路，复位序列和上电过程通常要在门级再确认一次。
- 异步时钟域之间的数据传递。异步时钟之间一般设为 clock group 或 false path，STA 不再检查；同步器是否存在、结构是否正确，要用 CDC 工具检查。

反过来，门级仿真也代替不了 STA。它覆盖的路径取决于激励，每个 corner 要单独跑一遍反标仿真，几千万门的规模下一轮就要几天，不可能把签核要求的十几个甚至几十个 corner 组合都跑完。实际流程里，门级仿真只跑少量关键场景，时序签核以 STA 为准。

05 四个常见错误

|  |  |  |  |
| --- | --- | --- | --- |
| 常见错误 | 典型表现 | 后果 | 正确做法 |
| 用门级仿真加 SDF 代替 STA 签核 | 回归全部通过，就认为频率达标 | 没被激活的关键路径漏检，硅片上出现时序失效 | 时序签核以 STA 为准，门级仿真用来检查复位、X 传播和时序例外 |
| 为消除违例随手加例外 | false path、multicycle path 越加越多，没有功能依据，也没有评审 | 真实违例被屏蔽，报告干净而芯片出错 | 每条例外写明成立的功能条件并评审，用仿真或形式工具核对 |
| 只看 GBA 结果就动手修 | 大量 slack 略负的路径全部插 buffer、加大单元 | 面积和功耗上升，还可能引出新的违例 | 对接近零的违例先跑 PBA，确认后再修 |
| 忽略未约束的路径 | 报告里没有违例，但部分端口或时钟没有约束 | 这些路径根本没有被检查 | 签核前用 check\_timing 和未约束路径报告确认覆盖完整 |

06 写在最后

STA 不靠激励覆盖全部路径，靠的是只传播时间、不计算逻辑值，并在每个节点取最大值。这个选择让它快、覆盖完整，也让它多报功能上不可能出现的路径，并且完全依赖设计者给出的约束。仿真的情况正好相反：它看到的每个结果都真实发生过，看到的范围却由激励决定。

所以 STA 报告干净的前提是约束正确，而约束是否正确，又要回到功能上去确认。你的项目里现有的 false path 和 multicycle path，有多少条能说清楚它成立的功能条件？

![](STA_assets/image-0076.jpg)

--完结--

---

# 10. PT timing report中的符号——&、*、r、f……

> 来源：https://mp.weixin.qq.com/s/Y-bWOXgalkYvBR6oThK0cg
> 作者：景桓老师
> update 2026/12/26 09 : 50
> **已截图**

PT timing report的时候，Incr列后面总跟着一些符号——&、\*、r、f……这些符号告诉你**这段延迟从哪来、信号往哪跳**。搞懂它们，看report的时候心里才有底。

先看一张典型的PT report：

![](STA_assets/image-0077.png)

注意Incr列和Path列末尾的那些小标记。下面分开说。

一、Incr列：&、\*、+、H —— 延迟从哪来

这些符号表示当前这段增量延迟的计算方式，也就是**反标状态**。

![](STA_assets/image-0078.png)

&**RC网络反标**（SPEF/ITF抽取的寄生参数）后端布局布线后，读入SPEF跑STA

\***SDF反标**（Standard Delay Format）用其他工具导出的SDF做signoff

+**集总RC模型**（Lumped RC）早期综合阶段，没有版图信息

H**混合反标**（Hybrid）同一段路径上多种反标混用

举个例子，这行：

U1/Z (BUFX2)    0.152 &   0.485 f

0.152 是这段增量延迟，后面的 & 说明这个值是PT读入SPEF后，按真实RC网络算出来的。如果是 \* ，那就是直接从SDF文件里读出来的固定值，PT不再重新计算。

注意，假设后面没有符号？那是因为早期综合阶段还没反标寄生参数，延迟靠wire load model估算，所以不标任何符号。

二、Path列：r、f —— 信号往哪跳

r 和 f 出现在Path列末尾，表示信号到达该点时的**跳变方向**：

- **r**

  = rising，上升沿
- **f**

  = falling，下降沿

这决定了PT用cell的哪个查找表来算延迟。同一个buffer，rise delay和fall delay可能差几十ps，看错了方向，debug的时候就容易跑偏。

有些report模板也会用 ^ 和 v 表示rise/fall，本质一样，只是写法不同。

**三、实际怎么看**

拿到一份report，先扫两列：

1. **扫Incr列的符号**

   —— 全是 & 说明是post-layout带SPEF的signoff环境；全是 \* 说明用的SDF反标；如果混着H ，要警惕是不是部分节点没反标上。
2. **扫Path列的r/f**

   —— 确认关键路径的跳变方向，尤其是setup/hold margin特别紧的时候，rise和fall的延迟差异可能就是那几ps的slack来源。

景芯小哥总结：**&/\*/+ 告诉你延迟"怎么算的"，r/f 告诉你信号"往哪跳"**。看到 & 是真实RC，看到 \* 是SDF反标值，这是signoff阶段最常见的两种状态。

![](STA_assets/image-0079.png)

![](STA_assets/image-0080.png)

---

# 11. 【时序篇】——时序路径与报告

> 来源：https://mp.weixin.qq.com/s/w39GT0E5Ja3gVluk8_CnGA
> 作者：芯人杂货铺
> update 2026/12/26 09 : 51
> **已截图**

![](STA_assets/image-0081.png)

在一般的时序电路中，前级触发器（Flip-flop）在一个有效时钟沿产生数据，后级触发器则在下一个有效时钟沿采样数据，该数据大约有一个时钟周期的时间来传输，如果这两个触发器之间没有其他组合逻辑，且在物理上靠得比较近，通常很容易满足建立与保持的要求。

但在实际情况中，前后两级触发器之间，通常存在其他组合逻辑才能构成完整的功能，而且由于各种原因，触发器之间的物理距离可能比较远。

所以，在综合RTL代码时，工具会计算各个时序路径，以满足时序约束的要求为目标，尽量优化电路。如果时序无法满足约束要求，我们可以通过时序报告来定位问题，进而再优化代码设计，再次综合，如此不断反复迭代，直至所有时序电路都满足要求。

所以，了解时序路径的计算方法，并能读懂时序报告，是数字芯片前端设计工程师的必备技能。本文将对各种时序路径的计算原理以及时序报告进行介绍，读完本文，将会对芯片时序有更进一步的理解。

时序路径主要分为触发器至触发器路径（Flip-flop to Flip-flop Path）、输入至触发器路径（Input to Flip-flop Path）、触发器至输出路径（Flip-flop to Output Path）以及输入至输出路径（Input to Output Path）四类。

下面分别讲解这四种路径的建立检查与保持检查的路径计算及其报告。

## 11.1 建立检查

## 11.2 触发器至触发器路径

在下图的例子中，UFF0是发射（Launch）触发器，UFF1是捕获（Capture）触发器，它们的时钟接口都由同一个时钟CLKM驱动，且均为上升沿有效。

其中Tlaunch为时钟源到UFF0时钟接口的延时，Tcapture为时钟源到UFF1的延时，Tck2q为从UFF0时钟CK的有效沿到输出数据接口Q的延时（该参数由器件的库文件定义），Tdp为UFF0输出数据Q到UFF1输入数据D的组合逻辑延时，Tsetup为UFF1器件的建立时间要求（由器件库文件定义）。

![](STA_assets/image-0082.png)

由上面的时序图可以看出，UFF0的发射时刻为Tlaunch，经过Tck2q时间后到达UFF0的Q接口（类似地，后面用UFF0/Q来表示），再经过Tdp后到达UFF1/D，即到达UFF1/D的时刻为Tlaunch+Tck2q+Tdp.

需要注意的是，如果这两级触发器由同一个时钟驱动，捕获时钟沿一般情况是在发射沿的后一个时钟周期（特殊情况后续将会有专题介绍），因此，UFF1的捕获沿在Tcapture时刻后再延后一个时钟周期Tcycle。而UFF1的建立时间要求数据必须在捕获时钟沿的前Tsetup时刻准备好，所以UFF1要求其D输入时刻不能晚于Tcapture+Tcycle-Tsetup.

结合上面两点，得到以下的时序要求的计算公式：

![](STA_assets/image-0083.png)

理解透上面公式的推理过程后，我们就可以读懂下面时序报告的基本计算过程了。

![](STA_assets/image-0084.png)

从报告的前两行可以得知，这是一个寄存器至寄存器的时序路径，分析起始点与结束点分别对应于UFF0与UFF1，它们都被同一个时钟CLKM的上升沿触发。Path Group即时序路径组，根据捕获时钟来分类，因此为CLKM。Path Type为max表示数据传输的路径延时按最大的计算，也就是分析其慢路径，对应于建立时间检查，类似地，后面可以看到，Path Type为min对应于保持时间检查。

时序报告的正文主要由3列组成，第一列Point表示时序路径中各个分析的节点；第二列Incr表示上个节点到本节点的延时，即路径延时的增量；第三列Path表示到本节点累加后的总延时；第三列后的r表示该节点由时钟的上升沿触发，f表示该节点由时钟的下降沿触发。

报告正文的第一段为UFF0发射的数据，实际到达下级UFF1/D的时间。从时钟源CLKM的上升沿开始计算，括号中rise edge表示上升沿触发，Incr与Path数值自然为0；

clock network delay后的ideal表示该报告是设计比较早期的时序检查，未考虑实际的时钟延时，所以从时钟源CLKM到UFF1/CK的延时为0。在设计后期，时钟树建立后，该延时一般为非0值，且括号中的ideal将变为propagated.

UFF0/Q对应的延时为前文提到的从CK接口到Q输出延时Tck2q，为0.16，单位为ns，除非有特别规定。括号中DFF表示对应节点的器件为触发器。

后面两行的NR2与BUFF分别表示为二输入或非门器件（NOR2）与缓冲器（Buffer）对应的延时，分别为0.04ns与0.05ns. 将前面所有延时累加起来，最后得到数据到达时间（data arrival time）0.26ns.

报告正文的第二为捕获触发器UFF1/D的要求时间。上面提到，由于UFF0与UFF1同由CLKM触发，因此捕获时钟沿一般是发射沿后面一个时钟沿，所以要求时间的起始点为CLKM的时钟周期Tcycle，由报告中可以看到Tcycle=10ns.

clock uncertainty表示时钟的不确定度，通常由时钟抖动或者约束裕量决定，该数据在时序约束文件中定义，后续会有专题介绍。时钟不确定度说明捕获时钟沿可能提前或者延后到来，按照悲观的原则，分析其提前到来的情况，因此该值为负，对要求时间起减小作用。

Library set up time为UFF1的建立要求时间Tsetup，分析工具从UFF1对应的DFF库文件中提取得到。该值要求数据提早到来，因此对要求时间起减小作用，为负值。

最后累加得到的要求时间（data arrival time）为9.66ns。

用要求时间减去实际到达时间，得到9.41ns，该值为正说明数据比要求时间提前到达，时序裕量slack为正，即满足（MET）时序检查要求。

至此，逐一介绍了时序报告中大部分的含义，后续不同类型的时序路径报告中有很多是类似的，为节省篇幅，后面仅讲解本小节未提到的条目内容。

## 11.3 输入至触发器路径

下图中的DUA为待进行时序分析的设计模块，UFF2的捕获触发器，其输入数据D来源不再是前文中那样来自同一设计中另一个触发器，而是从模块的输入端口（Input Port），即下图中的INA。

这情况下，如果INA的数据在本设计中没有对应的时钟源，因此在时序约束文件中会定义一个虚拟时钟（Virtual Clock），并定义从该虚拟时钟沿到INA的最大与最小延时值，下图中最大延时为2.55ns，最小为1.1ns。

![](STA_assets/image-0085.png)

![](STA_assets/image-0086.png)

![](STA_assets/image-0087.png)

注意上面时序报告中的第一行Startpoint已经变为INA，括号中也说明了input port ...，第二行仍为UFF2，说明该时序路径为输入至触发器的时序路径。

input external delay为2.55ns，即上述约束的最大输入延迟值。该延时值可以看作在本设计以外的发射寄存器的Tlaunch+Tck2q+Tdp。

另外，如果INA的数据由本设计某个时钟源触发产生，则不需要约束虚拟时钟，但其分析方法相同。

本报告中其他内容与上节触发器到触发器的时序报告类似，在此不再赘述。

## 11.4 触发器至输出路径

类似于前面输入至触发器路径，触发器至输出路径存在于发射触发器在本设计内，数据最终输送至输出接口，而非本设计内部的触发器，如下图所示。

同样的，如果该数据在外部捕获的时钟沿非本设计中的时钟沿，则需要约束一个虚拟时钟，同时约束该数据从输出接口到外部下级触发器的D接口最大与最小延时，下图中这两个数值分别2.5ns与5.1ns.

![](STA_assets/image-0088.png)

![](STA_assets/image-0089.png)

![](STA_assets/image-0090.png)

![](STA_assets/image-0091.png)

从上面的时序报告中的第二行括号中的output port ...得知，该时序路径为触发器至输入路径。

需要注意的是，在这类路径分析时，data arrial time的时间为数据从发射时钟沿到输出端口的延时，上面报告中为0.33ns.

而输入最大延时以负值体现在要求时间的output external delay行，即-5.10ns，表示该数据在本模块以外还要再经过该时间后才能到达下级触发器的D端，因此对数据要求更早地到达输出端口，对要求时间起减小作用。

## 11.5 输入至输出路径

假如本设计模块中，某类时序路径为纯组合逻辑，发射触发器与捕获触发器均不在模块中，则为输入至输出时序路径。

如下图所示，输入INB端口的数据经过组合逻辑后，输出到POUT输出端口。与前两类分析方法类似，结合了输入延时与输出延时的最大与最小值约束，虚拟时钟约束（如有需要）。

![](STA_assets/image-0092.png)

![](STA_assets/image-0093.png)

![](STA_assets/image-0094.png)

![](STA_assets/image-0095.png)

上面报告中的Startpoint一行中的input port与Endpoint一行中的output port表示该时序路径为输入至输出路径，其余报告内容与前文类似。

## 11.6 保持检查

## 11.7 触发器至触发器路径

下图为触发器至触发器的时序示意图，由检查要求的定义得知，UFF0当前拍发射的数据，不能过早到来，以免影响UFF1捕获前一拍数据的保持要求。

![](STA_assets/image-0096.png)

UFF0发射的数据，到达UFF1/D的时刻为Tlaunch+Tck2q+Tdp，而UFF1上一拍数据的保持要求为Tcapture+Thold。当前拍数据必须晚于上拍数据的保持要求时间，因此，可以得到以下保持检查的计算公式。

![](STA_assets/image-0097.png)

由上面时序图与计算公式得知，保持检查的时间点，位于前后两级触发器的同一个时钟沿（如果这两个触发器由同一个时钟沿触发），这与建立检查不一样（建立检查相差了一个时钟周期），理解这一点非常重要。

完成保持检查计算公式的推理后，接着尝试阅读下面时序报告中的内容。

![](STA_assets/image-0098.png)

![](STA_assets/image-0099.png)

与建立检查不同的是，Path Type变为min，表示数据延时计算时，采用最小的方式，也说明该报告是保持检查时序报告。

前面说到，保持检查在两个触发器的同一个时钟沿，因此，在计算data required time时，起始时间点与data arrival time的起始时间点一样，都是0，这与建立时序报告不同（建立检查报告二者相差一个时钟周期）。

library hold time为UFF1对应的库文件定义的时间参数，即Thold。

上面报告中，数据到达时间为0.33ns，保持检查要求晚于0.19ns到来，用要求时间减去到达时间，得到-0.14ns，表示数据比要求来得更晚，所以满足保持检查，时序裕量slack为0.14ns，符合（MET）要求。

对比建立时序报告可以发现，当都满足时序要求时，slack均大于零，但data required time减去data arrival time的结果符号却相反，这是由于二者要求的定义不同，建立检查要求数据不能晚于某时刻到来，而保持检查要求数据不能早于某时刻到来，需要注意，上述“某一时刻”是不同的要求时间。

## 11.8 输入至触发器路径

与建立检查类似，当报告中Startpoint为输入端口时，该报告是输入至寄存器路径的报告。

![](STA_assets/image-0100.png)

![](STA_assets/image-0101.png)

input external delay与建立检查不同，这里取其最小(min)值计算。其他延迟值也是取对应器件库文件中的最小值。该报告其他各个项目的含义与前文提到的一样，在此不再重复说明。

## 11.9 触发器至输出路径

类似地，根据Endpoint为output port判断，该报告是触发器至输出路径的时序报告。output external delay也是取其最小值。

该报告的其他各项含义在前文已经提到过，不再赘述。

![](STA_assets/image-0102.png)

![](STA_assets/image-0103.png)

## 11.10 输入至输出路径

类似地，当Startpoint与Endpoint分别是input port与output port时，说明是输入至输出路径的时序报告。input external delay与external delay都彩最小值计算。

![](STA_assets/image-0104.png)

报告中各项的含义在前面都有讲述，在此不再重复。

## 11.11 总结

本文详细介绍了建立检查与保持检查的计算公式原理，并解读了各自四类时序路径的报告。

如果能够完全掌握这些知识点，基本可以自行阅读时序报告，定位一般的时序问题了。

当然，仅作为简单的举例说明，上面未引入诸如多时钟周期、异步时钟分析、时序约束等进阶内容，后续将会有专门文章进行讲述，欢迎继续关注与留意。
