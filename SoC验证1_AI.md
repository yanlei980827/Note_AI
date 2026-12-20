<!-- toc-start -->

# 目录

[1. 功能覆盖率从 0 到 1：初级验证工程师的第一张打卡清单](#1-功能覆盖率从-0-到-1初级验证工程师的第一张打卡清单)  
　　[1.1 写在最前](#11-写在最前)  
　　[1.2 三个词，先说人话](#12-三个词先说人话)  
　　[1.3 贯穿例子：一张 DMA 传输描述符](#13-贯穿例子一张-dma-传输描述符)  
　　[1.4 五步跑通第一个 covergroup](#14-五步跑通第一个-covergroup)  
　　[1.5 第 1 步：列点——清单从验证计划里抄](#15-第-1-步列点清单从验证计划里抄)  
　　[1.6 第 2 步：写清单——把纸上的点翻译成 covergroup](#16-第-2-步写清单把纸上的点翻译成-covergroup)  
　　[1.7 第 3 步：接进环境——sample 在 monitor 里调](#17-第-3-步接进环境sample-在-monitor-里调)  
　　[1.8 第 4 步：看报告——数字和空格子的意思](#18-第-4-步看报告数字和空格子的意思)  
　　[1.9 第 5 步：补缺口——先分诊，再开药](#19-第-5-步补缺口先分诊再开药)  
　　[1.10 这几个深坑，先知道名字就行](#110-这几个深坑先知道名字就行)  
　　[1.11 新人常见疑问速查](#111-新人常见疑问速查)  
　　[1.12 写在最后](#112-写在最后)  
[2. MHU验证入门与DB、Fast、FIFO通道配置](#2-mhu验证入门与dbfastfifo通道配置)  
[3. 后仿流程对hard macro的处理。](#3-后仿流程对hard-macro的处理)  
[4. bvalid 少保持了一拍，整条 AXI 总线当场去世](#4-bvalid-少保持了一拍整条-axi-总线当场去世)  
　　　　[4.0.1 现象：数据到了门口，门却打不开](#401-现象数据到了门口门却打不开)  
　　　　[4.0.2 真凶不在读通道，在写通道](#402-真凶不在读通道在写通道)  
　　　　[4.0.3 多米诺骨牌：从 B 通道到整条总线](#403-多米诺骨牌从-b-通道到整条总线)  
　　　　[4.0.4 元凶：那个 else 分支](#404-元凶那个-else-分支)  
　　　　[4.0.5 为什么这种 bug 特别阴险](#405-为什么这种-bug-特别阴险)  
　　　　[4.0.6 AXI 握手三条铁律](#406-axi-握手三条铁律)  
　　　　[4.0.7 自查清单：你的代码安全吗](#407-自查清单你的代码安全吗)  
　　　　[4.0.8 最稳妥的方案：别手搓](#408-最稳妥的方案别手搓)  
　　　　[4.0.9 工具：AXI 协议静态检查脚本](#409-工具axi-协议静态检查脚本)  
　　　　[4.0.10 最后](#4010-最后)  
[5. 景芯自研AXI Bus Matrix 共有 11 个测试用例集，36 个测试点](#5-景芯自研axi-bus-matrix-共有-11-个测试用例集36-个测试点)  
　　　　[5.0.1 SoC 多核处理器子系统](#501-soc-多核处理器子系统)  
　　　　[5.0.2 SoC 存储子系统](#502-soc-存储子系统)  
　　　　[5.0.3 SoC 时钟复位](#503-soc-时钟复位)  
　　　　[5.0.4 SoC 低功耗PMU](#504-soc-低功耗pmu)  
　　　　[5.0.5 SoC 启动全流程](#505-soc-启动全流程)  
　　　　[5.0.6 SoC高速接口](#506-soc高速接口)  
　　　　[5.0.7 SoC外设子系统](#507-soc外设子系统)  
　　　　[5.0.8 SoC中断与调试系统](#508-soc中断与调试系统)  

<!-- toc-end -->

---

# 1. 功能覆盖率从 0 到 1：初级验证工程师的第一张打卡清单

> 来源：https://mp.weixin.qq.com/s/8oa9X3D3-1iR1RDwUQlTfg
> 作者：芯中的视界
> update 2026/12/20 20 : 30

![](SoC验证1_AI_assets/image-0001.jpg)

> 验证计划上写着「功能覆盖率」，老员工甩来一句「写个 covergroup 收一下」，然后就没有然后了。这一篇不讲坑、不批判，只做一件事：带第一次碰覆盖率的你，把第一张「打卡清单」从零跑起来。

## 1.1 写在最前

默认你会搭 UVM 环境、写过 monitor 和 scoreboard，但从没正经建过功能覆盖率模型。全文只用一个例子——一张 DMA 传输描述符，从「列点」到「看报告补缺口」五步走完，每步的代码都是完整可编译的片段，照抄就能跑。covergroup 的语法细节以 vlsiverification.net 的 coverage 教程为准 [1]。

## 1.2 三个词，先说人话

功能覆盖率这套东西，术语一堆，其实就是一个打卡清单的故事。先把四个词翻译成人话，后面所有的语法都是这四句话的展开。

![](SoC验证1_AI_assets/image-0002.jpg)

covergroup 是一张打卡清单。团建打卡要列「去了哪些地方」，覆盖率打卡要列「设计的哪些行为必须出现过」。清单本身是一个类，你在里面登记每一件要打卡的事。

coverpoint 是清单上的一件「事」，比如「读操作发生过」「最大长度的包发过」。一件事下面再分格子：bin是格子，「读」「写」「搬移」各占一格，仿真里这个值出现一次，对应的格子就打一个勾。

cross 是组合打卡：单看「读操作打过」和「最大包打过」都不够，「读操作配最大包」这个组合也得见过。两个 coverpoint 一交叉，格子数相乘。sample 是打卡动作本身——清单写好了不会自动打勾，得你在正确的时机喊一声「打卡」。

报告里的覆盖率 = 打了勾的格子 ÷ 格子总数。整篇要学的就两件事：格子怎么切才有意义，以及打卡的时机怎么选才真实。

## 1.3 贯穿例子：一张 DMA 传输描述符

假设你负责验一个简化版 DMA 引擎：软件每发起一次传输，就递给它一张描述符，描述符长这样——操作类型 opcode 三种（RD 读内存给外设、WR 外设写进内存、COPY 内存搬内存），传输长度 len 合法范围 1 到 1024 字节，源通道 src 和目的通道 dst 各 4 个。规格里还有一条死规定：COPY 时源和目的不能是同一个通道，设计不支持。

对应的 transaction 类（完整可编译，验证环境里就是长这样）：

```
class dma_desc extends uvm_sequence_item;
  typedef enum {RD, WR, COPY} opcode_e;  rand opcode_e     opcode;  // RD:内存读给外设 WR:外设写进内存 COPY:内存搬内存  rand int unsigned len;     // 传输长度,单位字节  rand int unsigned src;     // 源通道号  rand int unsigned dst;     // 目的通道号  constraint c_legal {    len inside {[1:1024]};             // 规格:1~1024 字节    src inside {[0:3]};    dst inside {[0:3]};    !(opcode == COPY && src == dst);   // COPY 不允许源和目的同通道  }  `uvm_object_utils(dma_desc)  function new(string name = "dma_desc");    super.new(name);  endfunctionendclass
```

注意那个约束块——它同时就是后面列覆盖点的依据：规格里写了什么，清单里就查什么。

## 1.4 五步跑通第一个 covergroup

上手路径就五步：列点、写清单、接环境、看报告、补缺口。一步一个动作，走完你的第一张打卡清单就活了。

![](SoC验证1_AI_assets/image-0003.jpg)

## 1.5 第 1 步：列点——清单从验证计划里抄

动手写代码之前，先拿一张纸（或验证计划文档），把「这个描述符有哪些行为必须出现过」列成大白话。照着我们这个例子，列出来是四条：

1、每种操作类型都发过（RD / WR / COPY）；

2、长度的关键值都见过（最小 1、最大 1024、中间档）；

3、每个源通道、目的通道都被用过；

4、每种操作类型都配过最小包和最大包。

再加一条反面的：COPY 配同通道，一次都不许出现。

这张纸就是你的 covergroup 的需求文档。新人最容易犯的错是跳过这一步直接写代码，结果清单列的全是「代码好写的事」，而不是「验证计划要的事」。覆盖率的意义在清单本身，清单抄错了，后面全白干。

## 1.6 第 2 步：写清单——把纸上的点翻译成 covergroup

对照上一步的五条，逐个翻译。完整代码如下，关键行都有注释：

```
covergroup cg_dma_desc with function sample(dma_desc tr);
  // 第 1 条:操作类型,三种各一格,逐个点名  cp_opcode: coverpoint tr.opcode {    bins rd   = {RD};    bins wr   = {WR};    bins copy = {COPY};  }  // 第 2 条:长度。边界值单独点名,中间段合并带过  cp_len: coverpoint tr.len {    bins min1    = {1};          // 最小包,必须单独一格    bins max1024 = {1024};       // 最大包,必须单独一格    bins small   = {[2:255]};    // 中间档两桶带过    bins large   = {[256:1023]};  }  // 第 3 条:源/目的通道,bins ch[] 自动拆成 4 格  cp_src: coverpoint tr.src { bins ch[] = {[0:3]}; }  cp_dst: coverpoint tr.dst { bins ch[] = {[0:3]}; }  // 第 4 条:组合打卡。3 x 4 = 12 格,先算清规模再收  cr_op_len: cross cp_opcode, cp_len;  // 反面那条:COPY 配同通道,打中就是 bug,不是覆盖率  cr_copy_same: cross cp_opcode, cp_src, cp_dst {    ignore_bins not_copy = binsof(cp_opcode) intersect {RD, WR};    illegal_bins same0 = binsof(cp_opcode) intersect {COPY} &&                         binsof(cp_src) intersect {0} && binsof(cp_dst) intersect {0};    illegal_bins same1 = binsof(cp_opcode) intersect {COPY} &&                         binsof(cp_src) intersect {1} && binsof(cp_dst) intersect {1};    illegal_bins same2 = binsof(cp_opcode) intersect {COPY} &&                         binsof(cp_src) intersect {2} && binsof(cp_dst) intersect {2};    illegal_bins same3 = binsof(cp_opcode) intersect {COPY} &&                         binsof(cp_src) intersect {3} && binsof(cp_dst) intersect {3};  }endgroup
```

三个写法上的要点。

其一，bins 要自己点名，别吃默认值：不写 bins，工具按 auto\_bin\_max 默认切成 64 个桶 [1]，「最小包 1」会被摊进「1~16」这种大桶里，打没打过根本看不出来。

其二，illegal\_bins 是反着用的格子——别的格子打中涨覆盖率，它打中直接报错，相当于把「这个组合不该出现」写成了一条检查。

其三，cross 之前先算格子数，3×4=12 收得起；要是两个 64 桶的 coverpoint 交叉出 4096 格，先想想是不是切错了。

## 1.7 第 3 步：接进环境——sample 在 monitor 里调

清单写好了不会自己打勾，得有人在「事情真实发生」的那一刻喊打卡。这个人是monitor：它蹲在接口上，等一笔描述符的字段全部收齐、握手真正完成，先 sample 再广播。完整代码：

```
class dma_monitor extends uvm_monitor;
  `uvm_component_utils(dma_monitor)  uvm_analysis_port #(dma_desc) ap;  // 广播给 scoreboard 等订阅者  cg_dma_desc cg;                    // 打卡清单挂在这里  function new(string name, uvm_component parent);    super.new(name, parent);    ap = new("ap", this);    cg = new();                      // 清单出生在这里  endfunction  task run_phase(uvm_phase phase);    dma_desc tr;    forever begin      tr = collect_desc();  // 从接口收一个完整描述符(监控时序细节略)      cg.sample(tr);        // 字段收齐了才打卡——唯一正确的时机      ap.write(tr);         // 顺手广播出去    end  endtaskendclass
```

时机的讲究如下面一句话：driver 侧采的是「你想发什么」，monitor 侧采的是「设计真正收到什么」。你发了一万种组合，设计在接口上实际成立的可能只有一半——在 monitor 采，覆盖率说的才是设计的事。

## 1.8 第 4 步：看报告——数字和空格子的意思

仿真跑完，covergroup 的命中记录躺在 simv.vdb 里，用 urg 翻成报告（VCS 流程；别的仿真器命令不同，思路一样）：

```
# 仿真:vcs 编译带 -cm 开关,跑完得到 simv.vdb
# 出报告:urg -dir simv.vdb -report cov_report# 报告里每个 coverpoint 一行,你会看到类似:#  cp_opcode    100.0%   3/3  bins   三种操作都打过了#  cp_len        75.0%   3/4  bins   max1024 这格空着!#  cp_src       100.0%   4/4  bins#  cp_dst       100.0%   4/4  bins#  cr_op_len     66.7%   8/12 bins   COPY x max1024 没打过
```

报告只看两个东西：百分比看整体，空格子看缺口。百分比是汇报用的，空格子才是给你自己干活的清单——逐格点开，看哪格没打中。

![](SoC验证1_AI_assets/image-0004.jpg)

## 1.9 第 5 步：补缺口——先分诊，再开药

发现空格别急着加测试量，先分诊，缺口只有三种病因。

激励没到：随机约束下这个组合出现概率太低，那就定向补一笔。

约束太死：你的 constraint 把它排除了，比如 len 写成了 {[1:512]}，最大包永远发不出来——改约束。

bin切错：这格本来就不该存在或切法没意义，回去改清单。还有第四种：设计本来就到不了，那不叫缺口，走 waiver 流程，后续会讲。

最常见的「激励没到」，定向 sequence 补一刀，完整代码：

```
class dma_fill_hole_seq extends uvm_sequence #(dma_desc);
  `uvm_object_utils(dma_fill_hole_seq)  task body();    dma_desc tr;    // 报告说 COPY x max1024 这格空着,那就定向发二十笔    repeat (20) begin      tr = dma_desc::type_id::create("tr");      start_item(tr);      if (!tr.randomize() with { opcode == COPY; len == 1024; })        `uvm_fatal("RAND", "randomize failed")      finish_item(tr);    end  endtaskendclass
```

跑完这个 test，重新 urg 看一眼，那格打上勾了，收工。这就是完整的一圈：列点→写清单→接环境→看报告→补缺口，再回到看报告。

## 1.10 这几个深坑，先知道名字就行

覆盖率还有几个专门坑人的 option 和口径问题，新人阶段不用深究，但名字得听过，翻车时不至于蒙在鼓里：

weight 稀释——每个 covergroup 有权重，一个无关紧要的大组权重拉满，总覆盖率就被灌水虚高；

per\_instance / merge\_instances——多实例环境的合并口径，一个是加权平均、一个是取并集，搞混了报告根本看不懂；

option.goal——默认目标 100%，验证计划只要 90% 的组不改 goal 就永远报「未完成」。这三件事的展开和翻车现场都在下一篇，等你的清单跑起来之后再去读，刚好接上。

## 1.11 新人常见疑问速查

| 疑问 | 一句话答案 |
| --- | --- |
| sample() 到底什么时候调？ | 一个事务字段收齐、握手成立的那一刻，在 monitor 里显式调；别在 driver 侧采，那是「你想发的」不是「设计收到的」 |
| coverpoint 不写 bins 会怎样？ | 工具按 auto\_bin\_max 默认切 64 桶，边界值被摊进大桶，清单失去验证计划的语义——关键值必须自己点名 |
| 覆盖率 100% 是不是验完了？ | 只说明这张清单打满了；清单列得对不对，回验证计划核对，清单之外的事它一概没证 |
| 多个 test 的覆盖率怎么合起来看？ | urg 的 -dir 支持多个 vdb 一起 merge 出总报告；合并口径的坑见第 36 篇 |
| 某格一直打不满，先怀疑什么？ | 按顺序查：激励真发到了吗 → 约束是不是把它排除了 → bin 是不是切错了；设计到不了的走 waiver（第 37 篇） |

## 1.12 写在最后

功能覆盖率不神秘，它就是一张打卡清单——coverpoint 是要打卡的事，bin是格子，cross 是组合打卡，sample 是打卡动作。上手就五步：从验证计划列点，把点翻译成 covergroup，挂进 monitor 在事务收齐时 sample，用 urg 看报告找空格子，分诊后定向补激励。第一张清单跑通这一圈，后面就是熟练工。

参考：

[1] Functional Coverage https://www.vlsiverification.net/tutorials/coverage/;

---

# 2. MHU验证入门与DB、Fast、FIFO通道配置

> 来源：https://mp.weixin.qq.com/s/TGx_WHP4XmOxBc-m7Vf8fA
> 作者：芯想事珹
> update 2026/12/20 20 : 33

![](SoC验证1_AI_assets/image-0005.gif)

**MHU是什么？**

最近在做 MHU 的验证，先说一下这个模块用在哪。假设 SoC 里有两个处理器，A 把数据准备好了，要通知 B 去处理。A 可以把数据放到共享内存，再通过 MHU 通知 B。要传的东西本来就不多，比如一个状态值或一条短命令，也可以直接放进 MHU 的通道里，不一定要另开一块共享内存放 payload。

MHU 全称 Message Handling Unit。拿 A 发给 B 这一路来说，A 通过发送侧的 Postbox（PBX）写入，B 通过接收侧的 Mailbox（MBX）查看状态或读取数据。接收侧可以轮询，也可以在中断配置好以后等中断。Sender 和 Receiver 是按通信方向区分的；如果 B 也要主动发消息给 A，要有反向的通信路径。

跑 case 之前，我会先确认两端的寄存器都能访问、复位已经释放，以及准备测的通道确实有实现。下面说的是 MHU 的 DB、Fast 和 FIFO 三种通道。哪些扩展开了、开了几路、支持多宽的访问，都要按当前实例的配置来，不能直接套另一套环境的值。

**DB、Fast和FIFO怎么配？**

**01**

**DB：用一个 bit 通知对端**

DB 是 Doorbell。一个 DB 通道有 32 个 flag，哪一位代表什么由两边软件约定。比如约定 bit 3 表示共享缓冲区有新数据，Sender 就向该通道的 SET 写 1 << 3。Receiver 看 ST 的 bit 3，就知道要去看缓冲区了。再往同一位写一次 SET，如果前一次还没清掉，接收侧也不会因此多出一条排队的消息。

配置时先选通道和 flag。要走接收中断，先通过 MBX 的 MSK\_CLR 解开目标位的屏蔽。ST 看原始 flag，ST\_MSK 看屏蔽后的状态，所以做 mask case 时，可以让同一个 flag 在 ST 里为 1、在 ST\_MSK 里为 0。若还想观察回到 Sender 的 ACK 事件，发送前把 PBX 的 INT\_EN.TFR\_ACK 打开。通过汇总中断看这一路时，再配相应的 COMB\_EN。

看 DB 的收发波形，先看 rec\_db\_tfr\_intr（接收中断），再看 snd\_db\_ack\_intr（ACK 中断）。mbx\_intr 和 pbx\_int 分别是接收端和发送端的汇总中断。

![](SoC验证1_AI_assets/image-0006.png)

图1  Doorbell接收与ACK中断

发送端写 PBX\_SET 后，接收中断先拉高。接收端读 ST 确认是哪一个 flag，处理完后写 MBX\_CLR，清掉这个 flag，接收中断撤销。发送端随后收到 ACK；打开 ACK 中断使能时，就能看到 snd\_db\_ack\_intr 拉高。最后发送端写 PBX\_INT\_CLR，清掉自己的 ACK 中断状态。前一次清的是接收端的 flag，后一次清的是发送端的 ACK 状态。

**02**

**FST：直接给对端一个值**

FST 是我们用例里对 Fast Channel 的简称。Fast 每个通道保存最近写入的数据，单通道是 32 bit 还是 64 bit，要看 FCH\_CFG0.FCH\_WS。例如周期性地把一个状态值给对方，对方只关心最新值，就可以用 Fast。要是对方还没读，你在同一通道连续写了两次，就不能指望它把两笔都按顺序读出来。

配置上先读两端的 FCH\_CFG0，对一下通道数和 payload 位宽。要做接收中断检查，打开 MBX 的 FCH\_CTRL.INT\_EN。如果实现了 Fast 分组中断，并且用例要看 MBX 汇总，再通过 FCG\_INT\_EN 使能目标组参与汇总。测试哪一位组状态，要根据实际分组和所选通道算，不能把通道号直接当成组号。

例如 32-bit 配置下，PBX 向对应通道的 PAY 写 0x12345678。用分组中断的 case 可以先从组状态定位到通道，再读 MBX 的 PAY 比对数据。这个读操作会确认接收端该通道的传输，清掉对应的接收中断源，因此不能提前读 PAY，再回头查这个通道的中断状态有没有置位。Fast 没有返回给 Sender 的传输 ACK 事件，不走 DB 那套 CLR 和 TFR\_ACK 流程。

![](SoC验证1_AI_assets/image-0007.png)

图2  Fast 分组中断与 MBX 汇总

Fast 这张图看 rec\_fst\_tfr\_grp\_intr[3:0] 和 mbx\_intr。上面一根是组中断位图，0x7 表示组 0、1、2 都有中断，不是第 7 组。后面从 0x7 变成 0x6、再变成 0x4，组 0 和组 1 先后撤销，组 2 还在，所以 mbx\_intr 一直为高。图最右边，等最后一组也撤销，汇总中断才拉低。

**03**

**FIFO：多笔数据按顺序收**

要是接收端来不及马上读，而且前后几笔数据都得保留，就用 FIFO。配置之前先确认通道深度和两端支持的 PAY 访问宽度。从空队列开始跑时，接收侧 FFL 应为 0，发送侧 FFS 应等于 FIFO 深度。FFL 是已有多少字节，FFS 是还能写多少字节，这两个数都不是 word 个数。

发送侧先用 CTRL.TDM 选传输边界由谁管理。以软件设置标志为例，先写 FLG，再写 PAY：SOT 表示这笔传输从这里开始，EOT 表示到这里结束，ACK 表示这笔传输需要返回确认。接收侧则要先定 CTRL.RA\_EN：设为 1，读 PAY 同时出队；设为 0，读 PAY 只看队首，另写 FIFO\_POP 才会出队。用例如果要检查接收、确认或高低水位事件，再打开两侧各自需要的 INT\_EN 位；测水位还要配 TIDE，阈值也是按字节算。

拿 32-bit 自动出队用例举个例子。第一笔写 0x03020100，标记 SOT；第二笔写 0x07060504，标记 EOT 并请求 ACK。这两次写合起来是一笔 8 字节的传输。接收侧等 FFL=8，依次读取两个 PAY，每读一笔就读对应的 FLG 核对边界，读完确认 FFL=0。带 EOT 和 ACK 的数据出队后，Sender 才检查传输确认。要看确认了几笔，读的是 PBX 的 ACK\_CNT，它读一次就清，不能拿它来回轮询。

![](SoC验证1_AI_assets/image-0008.png)

图3  FIFO普通中断与Flush中断

FIFO 这张图把普通中断和专用 Flush 中断放在一起看。前面几段是 snd\_fifo\_intr 和 rec\_fifo\_intr 有变化，两根带 flush 的线都没拉高。到图的右侧，发送端的 snd\_fifo\_flush\_intr 和 snd\_fifo\_intr 同时为高，接收端的 rec\_fifo\_flush\_intr 仍然为低。普通 FIFO 中断拉高不一定就是 ACK；要分清是传输到达、ACK、水位还是 Flush 事件，还得看对应一侧的 INT\_ST。

**总结**

选哪个通道，主要看接收端需要保留什么。只告诉对方一件事发生了，用 DB；只需要读到最新的一个值，用 Fast；中间的每笔数据都要留下来并按顺序处理，用 FIFO。配完以后，DB 看置位和清除，Fast 看 PAY 和读取后的中断状态，FIFO 则要把数据顺序、水位和出队方式一起对上。

**END**

![](SoC验证1_AI_assets/image-0009.jpg)

---

# 3. 后仿流程对hard macro的处理。

> 来源：https://mp.weixin.qq.com/s/M2i4wPl7RKhrBkdS1OHgug
> update 2026/12/20 20 : 36
> **已截图**

hard macro 指具有确定的边界、面积、接口引脚的功能单元，一般对应前仿真中遇到的各种模拟单元。比如PLL、serdes、AVFS等。最近遇到在后仿过程中怎样去处理这些模拟单元的问题，查了一些资料，总结一下：

先说hard macro在后端中的应用流程，如下图所示：

1. PR布局布线过程中，使用Hard Macro对应的.lib文件和.db文件，生成PR网表，并产生SDF时序反标文件。过程中Hard Macro被例化，但不具备内部电路结构。

2. STA过程会使用SDF文件、.lib文件、PR网表来进行静态时序分析。由于Hard Macro被例化，且被当作blackbox，STA过程需要从对应.lib文件中提取引脚方向、时钟定义、时序弧（Timing Arc）以及各种约束信息。

3. GLS仿真使用PR网表、SDF文件来进行后仿真验证，其中涉及到SDF文件反标到PR网表的过程。这一过程中Hard Macro的实例会被IP供应商提供的行为级模型替换（验证手动替换）。

![](SoC验证1_AI_assets/image-0010.png)

有些行为模型中，没有用specify指定接口时序，这在一定程度上合理的，但是需要分类讨论。

| 分类 | 类型 | 是否需要 specify | 核心原因与处理方式 |
| --- | --- | --- | --- |
| **第一类：时钟与电压源** | PLL， AVFS， PVT | **不需要** | 它们是时钟/电压的来源，而非对数据进行组合逻辑处理。后仿中更关注锁定、频率和稳定行为，而非皮秒级的路径延迟。 |
| **第二类：高速并行接口** | PCIe， HBM， UCIe | **必须需要** | 这类 IP 工作频率极高，且包含大量的并行数据总线。必须通过 specify 块定义 IOPATH (输入输出延迟) 和 TIMINGCHECK (建立/保持时间) 来验证接口时序。 |
| **第三类：高速串行接口** | SerDes， LVDS | **视情况而定** | **PCS 层**：类数字逻辑，**必须需要** specify。 **PMA 层**：模拟特性强，**通常不需要** specify，而是提供行为模型。 |

对于没有提供specify的情况，必须由**芯片 STA 工程师书面确认**该接口的时序裕量充足。

---

# 4. bvalid 少保持了一拍，整条 AXI 总线当场去世

> 来源：https://mp.weixin.qq.com/s/0qoB7bNVVP1TTtz3-GJn1w
> 作者：潘伟涛
> update 2026/12/20 20 : 36

**摘要：** 一次代码小改动后，PCIe 读操作全部超时返回 0xFFFFFFFF。ILA 一看，读数据明明准备好了。排查半天发现：问题根本不在读通道，而是写通道的 bvalid 少保持了一个时钟周期，通过 AXI 互联的跨通道依赖，像多米诺骨牌一样把整条总线拽进了死锁。

---

那天下午，我改了一版 AXI-Lite 的 slave 握手逻辑，综合、上板、跑测试。

终端刷出一行 `0xFFFFFFFF`。

所有寄存器读出来都是 `0xFFFFFFFF`。

PCIe 超时的经典症状。

我换回老版本的代码，一切正常。再换回新版本，又是满屏 `0xFFFFFFFF`。

硬件没动过，综合没报错，区别只在一个文件的几行 Verilog。

**到底哪里写错了？**

---

### 4.0.1 现象：数据到了门口，门却打不开

工程背景是一个基于 PCIe 的网卡测试平台，FPGA 是 Xilinx Kintex-7 325T，主机通过 MMIO（也就是 AXI-Lite）访问 FPGA 内部寄存器。

插上 ILA，抓到的读操作现象让人困惑：

**第一步**，主机发起 AXI-Lite 读请求，arvalid 和 arready 成功握手。没问题。

**第二步**，rd\_en 脉冲送到外部模块，rd\_vld\_app 正常回应，rdata 收到了正确数据 `0x00000009`。没问题。

**第三步**，rvalid 拉高了。

**第四步**，rready 一直是 0。

rready 是上游 AXI 互联给我的，不是我控制的信号。

数据已经送到了家门口，但门永远不会打开。

**为什么？**

---

### 4.0.2 真凶不在读通道，在写通道

直觉会把你引向读通道，毕竟出问题的是读操作。但你在读通道上翻来覆去也找不到毛病——因为读通道确实没问题。

转机出现在我对比了两个版本的写通道 ILA 波形之后。

#### 4.0.2.1 正常版本——写操作

```
时钟拍  bvalid  bready
  511     1       0     ← bvalid 拉高, bready 还没来
  512     1       1     ← bvalid 保持住了, bready 到了, 握手成功
  513     0       0     ← 写事务正常完成
```

![](SoC验证1_AI_assets/image-0011.png)

#### 4.0.2.2 死锁版本——写操作

```
时钟拍  bvalid  bready
  512     1       0     ← bvalid 拉高, bready 还没来
  513     0       1     ← bvalid 已经没了! bready 才到, 扑了个空
```

![](SoC验证1_AI_assets/image-0012.png)

两个版本里 bready 都是晚来 1 拍。这是 AXI 互联的正常行为，完全合理。

差异在于 bvalid：

- 正常版本：**保持住了**，等到 bready 来了才拉低
- 死锁版本：**只冒了 1 拍的头**，bready 还没来就缩回去了

bvalid 和 bready 永远错开，B 通道的握手永远完不成。

然后，连锁反应开始了。

---

### 4.0.3 多米诺骨牌：从 B 通道到整条总线

你可能会问：bvalid 是写响应通道的信号，为什么会影响读通道的 rready？

这就涉及到 AXI 互联（Interconnect）内部一个很多人不了解的机制——**跨通道资源依赖**。

AXI 互联内部维护着事务追踪资源。一笔写事务发出去，互联会分配一个内部槽位来追踪它，直到 B 通道握手完成（bvalid & bready 都为 1）才释放。

当 B 握手永远完不成时，这个槽位永远不释放。槽位满了，互联就没有资源去处理后续的读事务——于是 rready 被压制为 0。

完整的死锁链条：

> bvalid 只保持 1 拍就拉低（**协议违规**）
>
> → bready 晚来 1 拍（互联正常行为）
>
> → B 通道握手永远完不成
>
> → 互联认为写事务仍在等待响应，内部槽位被占用
>
> → 互联资源锁定，rready 被压制为 0
>
> → rvalid = 1 但 rready = 0，读数据握手完不成
>
> → arready 无法恢复，后续所有读写全部卡死
>
> → PCIe 主机超时，返回 0xFFFFFFFF

**一个写响应信号少保持了一拍，整条总线就死了。**

---

### 4.0.4 元凶：那个 else 分支

翻出死锁版本的 bvalid 控制逻辑：

```
always @(posedge clk or posedge rst) begin
    if (rst)
        s_axil_bvalid <= 1'b0;
    else if (wvalid & wready)
        s_axil_bvalid <= 1'b1;
    else if (~s_axil_bvalid)
        s_axil_bvalid <= s_axil_bvalid;
    else
        s_axil_bvalid <= 1'b0;  // ← 就是这一行
end
```

最后那个 `else` 分支：当 bvalid 为 1 时，不管 bready 是不是 1，下一拍直接拉低。

来理一下这个 if-else 的执行路径：

- `rst`：复位清零，没问题
- `wvalid & wready`：写握手完成，bvalid 拉高，没问题
- `~s_axil_bvalid`：bvalid 为 0 时保持 0，没问题
- `else`：到这里意味着 bvalid 为 1 且没有新的写握手——**无条件拉低**

写这段代码的人大概觉得"bvalid 拉高 1 拍就够了，对面肯定能接住"。

**但 AXI 协议白纸黑字写着：不行。**

> **AXI 规范 A3.2.1**：一旦 VALID 信号拉高，必须保持到对应的 READY 也为高（握手完成）后才能拉低。

修复只需要改一行：

```
always @(posedge clk or posedge rst) begin
    if (rst)
        s_axil_bvalid <= 1'b0;
    else if (wvalid & wready)
        s_axil_bvalid <= 1'b1;
    else if (s_axil_bvalid & bready)
        s_axil_bvalid <= 1'b0;  // 握手完成才拉低
end
```

把 `else` 改成 `else if (bvalid & bready)`。就这么简单。

---

### 4.0.5 为什么这种 bug 特别阴险

回头想想，这个 bug 能藏这么久，有四个原因：

**第一，症状和根因隔着两个通道。**

你看到的是读超时，本能反应是查读通道。读通道一切正常，你就开始怀疑人生。能想到去查写通道的 bvalid，需要对 AXI 互联的内部机制有深入理解。

**第二，bvalid 确实拉高过。**

它不是没响应，而是响应了但没保持住。如果你在 ILA 里只看 trigger 帧附近几个点，很可能以为"bvalid 正常拉高过了"，不会注意到它只保持了 1 拍。

**第三，代码"看起来"没问题。**

`else if (~bvalid)` 保持、`else` 清零——结构工整，逻辑清晰，review 的时候很容易放过。它的问题不在代码结构，而在对协议语义的理解。

**第四，仿真大概率抓不到。**

如果你的 testbench 用的 BFM 是 bready 立即拉高（很多简化的 BFM 就是这样），那 bvalid 保持 1 拍完全够用，仿真永远通过。**只有真实互联的 bready 有延迟时，bug 才会暴露。**

---

### 4.0.6 AXI 握手三条铁律

从这个 bug 出发，重新审视 AXI 协议，有三条规则是绝对不能违反的：

**铁律一：VALID 拉高后，必须保持到 READY 也为高。**

这是本次 bug 的直接原因。适用于所有五个通道。违反后果：握手失败，死锁。

**铁律二：VALID 不能等 READY 来了才拉。**

也就是说，不能写 `assign rvalid = rready & data_ready` 这种东西。VALID 必须独立于 READY 产生。违反后果：组合环路，活锁。

**铁律三：VALID 为高期间，数据必须稳定。**

rvalid 为 1 时 rdata 不能变，awvalid 为 1 时 awaddr 不能变。违反后果：数据损坏。

**三条规则，五个通道，没有例外。**

---

### 4.0.7 自查清单：你的代码安全吗

如果你的工程里有手写的 AXI slave 逻辑，建议现在就做一次自查。

**必查项（致命级别）：**

搜索代码中所有 `bvalid`、`rvalid`、`awvalid`、`wvalid`、`arvalid` 的赋值逻辑。每一个将 VALID 拉低的分支，**必须**以 `valid & ready` 作为条件。如果你看到了不带 ready 的 `else` 分支直接清零——恭喜你，找到了一颗定时炸弹。

错误写法：

```
// 无条件清零
else
    bvalid <= 1'b0;

// 变体：看起来有保持逻辑，实际只保持 1 拍
else if (~bvalid)
    bvalid <= bvalid;
else
    bvalid <= 1'b0;
```

正确写法：

```
else if (bvalid & bready)
    bvalid <= 1'b0;
```

**建议项（隐患级别）：**

- `assign wready = wvalid` ：合法，但意味着零延迟握手、没有反压能力，可能引发时序问题
- 读通道完全依赖外部模块回应 rd\_vld，没有超时兜底：一旦外部模块不响应某个地址，读通道永久死锁
- 地址在 W 握手而非 AW 握手时采样：可能采到过期地址

---

### 4.0.8 最稳妥的方案：别手搓

正常版本为什么不出问题？因为它用了成熟的 `axil_ram` IP 来管理所有握手信号。用户逻辑只需要覆盖 rdata 和 rvalid 的输出，awready、wready、bvalid、arready 全部交给 IP 处理。

如果你一定要手搓 AXI 握手状态机，三个建议：

1. 写完后做一次专项 review，只看 VALID 信号的拉低条件
2. 仿真时给所有 READY 信号加 1~4 拍的随机延迟，别用"立即响应"的 BFM
3. 跑我们写的 AXI 协议检查脚本，自动扫描常见违规模式

---

### 4.0.9 工具：AXI 协议静态检查脚本

踩完坑之后我们写了一个 Python 脚本，可以对 Verilog 代码做静态扫描，自动检测常见的 AXI 协议违规：

```
# 扫描单个文件
python axi_protocol_checker.py your_slave.v

# 扫描整个 RTL 目录
python axi_protocol_checker.py ./rtl/

# 导出 Markdown 报告
python axi_protocol_checker.py ./rtl/ -o report.md
```

支持 8 条规则，覆盖 VALID 保持、VALID 依赖 READY、复位状态、数据稳定性、地址采样时序等。

对本次 bug 的原始代码跑一遍，输出：

```
[FATAL] [R1] L26 (s_axil_bvalid)
  s_axil_bvalid 在 else 分支中无条件拉低，
  未等待 bready 握手完成。
```

修复后再跑，FATAL 消失。

。

---

### 4.0.10 最后

一个 `else` 分支里少了一个 `& bready` 的条件。

就这么一个条件，让 bvalid 少保持了 1 拍。

这 1 拍，让 B 通道握手永远完不成。

B 通道完不成，AXI 互联的内部事务槽被永久占用。

事务槽满了，rready 被压制为 0。

rready 为 0，读数据握手完不成。

读握手完不成，arready 恢复不了。

所有后续读写全部卡死。

PCIe 超时，系统挂死。

**一拍之差，满盘皆输。**

AXI 协议不是建议，是契约。你违反了契约，总线不会给你报错——它只会用死锁来惩罚你。而且惩罚的方式，往往让你完全猜不到问题出在哪里。

希望这篇文章能帮你少踩一个坑。

在 FPGA 这个领域，一个人踩过的坑，不该让所有人再踩一遍。

---

*如果觉得有用，转发给你身边还在手搓 AXI 状态机的同事。说不定能救他一个下午。*

---

# 5. 景芯自研AXI Bus Matrix 共有 11 个测试用例集，36 个测试点

> 来源：https://mp.weixin.qq.com/s/Gk4o2G9S7UnWZfreNmJonQ
> 作者：验证局座
> update 2026/12/20 20 : 37

景芯SoC的自研AXI总线矩阵是实现低功耗片上互连的关键模块。它连接多个AXI主设备（Master）和多个AXI从设备（Slave），提供并行、高带宽的数据通路。

景芯自研AXI Bus Matrix 共有 11 个测试用例集 (Test)，涵盖 36 个测试点 (TC01~TC36)。测试用例集按功能分为: 冒烟测试、地址译码测试、仲裁测试、协议测试、错误/边界测试、基础Outstanding测试、突发Outstanding测试、深度Outstanding测试、乱序测试和AXI4全特性测试。

**测试用例与测试点对照表**

AXI FAB冒烟测试：

![](SoC验证1_AI_assets/image-0013.png)

**AXI FAB地址译码测试：**

![](SoC验证1_AI_assets/image-0014.png)

**AXI FAB仲裁测试：**

![](SoC验证1_AI_assets/image-0015.png)

**AXI FAB基础Outstanding测试：**

![](SoC验证1_AI_assets/image-0016.png)

****AXI FAB突发Outstanding测试：****

![](SoC验证1_AI_assets/image-0017.png)

******AXI FAB协议合规测试：******

![](SoC验证1_AI_assets/image-0018.png)

******AXI FAB错误边界测试：******

![](SoC验证1_AI_assets/image-0019.png)

****AXI FAB乱序测试：****

![](SoC验证1_AI_assets/image-0020.png)

****AXI FAB深度Outstanding测试：****

![](SoC验证1_AI_assets/image-0021.png)

****AXI FAB全特性测试：****

![](SoC验证1_AI_assets/image-0022.png)

景芯专家老师1v1辅导您做完景芯AI SoC HD6850全芯片设计验证，项目很大，一口气吃不成胖子。要报名参加TOP全芯片实战课程的需要面试通过才行，建议学员先报名参加实战橙色域子系统，掌握复杂子系统设计验证之后才参加全芯片TOP的设计验证DFT后端。

![](SoC验证1_AI_assets/image-0023.png)

全芯片设计包括AI SoC 系统架构、双核Cluster、Cache 架构、缓存一致性、PCIe、CXL、功耗、时序等内容，SoC 不是把 CPU、DDR、外设、总线简单连起来，而是让整个系统真正跑起来。包括但不限于以下内容：

1. SoC 顶层架构

从 CPU、DMA、存储、总线、外设、中断、调试、时钟复位、电源域等角度，拆解一个 SoC 应该如何规划、IP如何集成、地址空间如何规划、寄存器如何定义、仿真平台如何搭建、软件如何驱动硬件。

### 5.0.1 SoC 多核处理器子系统

- MMU、TLB、L1 Cache、L2 Cache、互联、CCU、SLC/LLC如何协同工作？
- **缓存一致性，**为什么多个CPU读写同一地址会出问题？
- ACE/CHI/MESI/MOESI是什么原理？

  用具体读写场景讲清楚 M / E / S / I / O 状态如何变化，为什么某些数据必须由某个 Cache 负责返回。
- ACE 和 AXI 的根本区别是什么？
- ACE一致性互联原理？

  理解ACE Port Adapter、Request Decoder、Snoop 广播、响应收集、数据返回、事务排序、RACK / WACK 等关键机制。

  ### ReadShared、ReadUnique、CleanUnique、MakeInvalid、WriteBack、CleanInvalid、ReadNoSnoop、WriteNoSnoop 等命令如何在系统中流动。
- CHI架构原理

  RNF、HNF、SNF、HN-I、SLC、SF、Directory、Home Node、Slave Node 的职责和数据流。
- 为什么要有 Snoop？为什么要有 Directory？

  为什么小系统可以广播？为什么大系统需要 Directory？Snoop Filter 到底在过滤什么？
- CCU一致性控制器设计

  ### 从功能、接口、状态机、事务表、Line Order Table、Barrier Engine、CMO Engine、Exclusive Monitor 等角度拆解 CCU。

  ### 2.1 Cache设计

  ### 理解Cache才能真正理解CPU性能、总线属性、多核一致性、MMU/ TLB、内存系统。

● Cache微架构，Tag RAM、Data RAM、Valid / Dirty 位、替换算法、写策略、Miss 处理、Evict 流程、Refill Buffer、Write Buffer、Victim Buffer，边界测试场景。

● Set / Way / Line

● Cache Hit / Miss

● Refill / Evict

● MSHR

● MESI / MOESI

● AXI4 Cacheable / Allocate / Shareable

● 虚拟 Cache 与物理 Cache

● MMU / TLB / Page Table / Cache 协同关系

从虚拟地址到物理地址，从页表查询到 TLB 命中，再到 VIPT / PIPT Cache 访问，完整打通地址翻译与缓存访问。

- L1 / L2 / LLC 多级 Cache 体系

私有 Cache、共享 Cache、SLC / LLC 的区别，以及它们在 SoC 中的位置。

- DMA与Cache一致性问题

  为什么 DMA 写内存后 CPU 可能读不到新数据？为什么需要 Cache Flush / Invalidate？硬件一致性如何解决这些问题？

3. SoC 总线互联子系统

NIC400/NOC/DW AXI等总线互联设计机制、原理及使用实战。

### 5.0.2 SoC 存储子系统

DDR/LPDDR/PSRAM/SRAM、NAND/NOR、EMMC的存储子系统设计实战。

### 5.0.3 SoC 时钟复位

系统时钟复位的设计

### 5.0.4 SoC 低功耗PMU

低功耗的设计

### 5.0.5 SoC 启动全流程

从上电、复位释放、BootROM、系统SRAM、DDR 初始化，到跳转 main，深刻理解芯片从上电到 main函数的完整链路，了解芯片是如何“唤醒”的。

### 5.0.6 SoC高速接口

- USB的高速接口设计、GMAC的接口设计
- PCIe 的 BAR、ATS、MSI-X、Ordering、Flush 怎么串成一条完整路径？
- CXL 为什么不是更快的 PCIe？它到底改变了什么系统架构？

### 5.0.7 SoC外设子系统

UART、SPI、I2C、GPIO、Timer等外设，不只是协议模块，而是软件、寄存器、总线接口、中断、状态机共同组成的软硬件协同系统。

### 5.0.8 SoC中断与调试系统

从中断源、中断控制器、CPU 响应、中断服务函数，到 JTAG、Trace、Debug Module，完整拆解 SoC 可观测、可调试的底层逻辑。

Part.**03**

********课程报名****微信，扫描咨询我们吧********

![图片](SoC验证1_AI_assets/image-0024.png)

![](SoC验证1_AI_assets/image-0025.png)

![](SoC验证1_AI_assets/image-0026.png)
