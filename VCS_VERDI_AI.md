<!-- toc-start -->

# 目录

[1. VCS用户手册中关于X-Propagation功能的介绍与限制](#1-vcs用户手册中关于x-propagation功能的介绍与限制)  
　　[1.1 目录](#11-目录)  
　　[1.2 X 传播简介](#12-x-传播简介)  
　　　　[1.2.1 合并模式](#121-合并模式)  
　　[1.3 技术补充：门级仿真与伪穷举双态仿真](#13-技术补充门级仿真与伪穷举双态仿真)  
　　　　[1.3.1 门级仿真（Gate-Level Simulation）](#131-门级仿真gate-level-simulation)  
　　　　[1.3.2 伪穷举双态仿真（Pseudo-Exhaustive 2-State Simulation）](#132-伪穷举双态仿真pseudo-exhaustive-2-state-simulation)  
　　　　[1.3.3 对比总结](#133-对比总结)  
　　[1.4 技术补充：为什么门级原语自带 X 传播语义](#14-技术补充为什么门级原语自带-x-传播语义)  
　　　　[1.4.1 RTL 仿真 vs 门级仿真的本质区别](#141-rtl-仿真-vs-门级仿真的本质区别)  
　　　　[1.4.2 门级原语自带 X 传播语义的原因](#142-门级原语自带-x-传播语义的原因)  
　　　　[1.4.3 一句话总结](#143-一句话总结)  
　　[1.5 运行 X 传播仿真的指南](#15-运行-x-传播仿真的指南)  
　　[1.6 仿真差异与调试](#16-仿真差异与调试)  
　　　　[1.6.1 仿真差异的常见来源](#161-仿真差异的常见来源)  
　　　　[1.6.2 配置文件](#162-配置文件)  
　　　　[1.6.3 调试方法](#163-调试方法)  
　　　　[1.6.4 调试注意事项](#164-调试注意事项)  
　　[1.7 限制](#17-限制)  
　　　　[1.7.1 完全不支持的特性](#171-完全不支持的特性)  
　　　　[1.7.2 存在限制的特性](#172-存在限制的特性)  
　　　　[1.7.3 在调用点禁用 Xprop 并设置父链的限制](#173-在调用点禁用-xprop-并设置父链的限制)  
　　　　[1.7.4 在子程序体内禁用 Xprop 的限制](#174-在子程序体内禁用-xprop-的限制)  
　　　　[1.7.5 类型与存储器支持](#175-类型与存储器支持)  
　　　　[1.7.6 其他限制](#176-其他限制)  
[2. VCS UCLI 单步调试：零时间死循环（Zero-time Infinite Loop）的定位方法](#2-vcs-ucli-单步调试零时间死循环zero-time-infinite-loop的定位方法)  
　　[2.1 问题现象](#21-问题现象)  
　　[2.2 问题分析](#22-问题分析)  
　　[2.3 为什么常规排查难以定位](#23-为什么常规排查难以定位)  
　　[2.4 利用 VCS UCLI 定位死循环](#24-利用-vcs-ucli-定位死循环)  
　　　　[2.4.1 单步调试流程](#241-单步调试流程)  
　　　　[2.4.2 本次问题定位结果](#242-本次问题定位结果)  
　　[2.5 调试经验总结](#25-调试经验总结)  
[3. Verdi学习笔记](#3-verdi学习笔记)  
　　[3.1 Verdi配置信息](#31-verdi配置信息)  
　　[3.2 配置文件](#32-配置文件)  
　　[3.3 配置优先级](#33-配置优先级)  
　　[3.4 常用配置](#34-常用配置)  
　　　　[3.4.1 信号左对齐](#341-信号左对齐)  
　　　　[3.4.2 字体大小](#342-字体大小)  
　　　　[3.4.3 波形样式](#343-波形样式)  
　　　　[3.4.4 跳转信号](#344-跳转信号)  
　　　　[3.4.5 nSchema](#345-nschema)  
　　[3.5 Verdi使用流程](#35-verdi使用流程)  
　　[3.6 产生fsdb文件](#36-产生fsdb文件)  
　　[3.7 打开verdi界面](#37-打开verdi界面)  
　　　　[3.7.1 **（1）code only**](#371-1code-only)  
　　　　[3.7.2 **（2）fsdb/ztdb/vf**](#372-2fsdbztdbvf)  
　　　　[3.7.3 -dbdir](#373-dbdir)  
　　[3.8 Verdi命令和快捷键](#38-verdi命令和快捷键)  
　　[3.9 Verdi常用命令](#39-verdi常用命令)  
　　[3.10 Verdi常用快捷键](#310-verdi常用快捷键)  
　　[3.11 Verdi常用技巧](#311-verdi常用技巧)  
　　[3.12 fsdb相关](#312-fsdb相关)  
　　　　[3.12.1 单独打开fsdb](#3121-单独打开fsdb)  
　　　　[3.12.2 切割fsdb文件](#3122-切割fsdb文件)  
　　　　[3.12.3 仿真自动切割fsdb文件](#3123-仿真自动切割fsdb文件)  
　　　　[3.12.4 Virtual Top](#3124-virtual-top)  
　　[3.13 打开verdi快一点](#313-打开verdi快一点)  
　　　　[3.13.1 **（1）环境变量**](#3131-1环境变量)  
　　　　[3.13.2 **（2）preload**](#3132-2preload)  
　　　　[3.13.3 **（3）smart\_load**](#3133-3smart_load)  
　　[3.14 代码显示](#314-代码显示)  
　　　　[3.14.1 显示信号值](#3141-显示信号值)  
　　　　[3.14.2 折叠代码](#3142-折叠代码)  
　　　　[3.14.3 假逻辑变灰](#3143-假逻辑变灰)  
　　　　[3.14.4 显示mem值](#3144-显示mem值)  
　　[3.15 波形显示](#315-波形显示)  
　　　　[3.15.1 波形变色](#3151-波形变色)  
　　　　[3.15.2 状态机名称](#3152-状态机名称)  
　　　　[3.15.3 握手拍数（数边沿）](#3153-握手拍数数边沿)  
　　　　[3.15.4 时钟频率值](#3154-时钟频率值)  
　　　　[3.15.5 带宽利用率](#3155-带宽利用率)  
　　　　[3.15.6 force信息](#3156-force信息)  
　　[3.16 Trace功能](#316-trace功能)  
　　　　[3.16.1 OneTrace Chain\_Driver](#3161-onetrace-chain_driver)  
　　　　[3.16.2 Trace X](#3162-trace-x)  
　　　　[3.16.3 Auto Trace](#3163-auto-trace)  
　　　　[3.16.4 TFV](#3164-tfv)  
　　[3.17 查找vio](#317-查找vio)  
　　　　[3.17.1 Trace X](#3171-trace-x)  
　　　　[3.17.2 xrca选项](#3172-xrca选项)  
　　　　[3.17.3 smartLog查看所有vio](#3173-smartlog查看所有vio)  
　　[3.18 nSchema](#318-nschema)  
　　　　[3.18.1 nSchema视图设置](#3181-nschema视图设置)  
　　　　[3.18.2 电路图找逻辑](#3182-电路图找逻辑)  
　　[3.19 点波形跳转到代码定义处](#319-点波形跳转到代码定义处)  
　　　　[3.19.1 普通方法](#3191-普通方法)  
　　　　[3.19.2 修改配置](#3192-修改配置)  
　　　　[3.19.3 同步按钮](#3193-同步按钮)  
[4. fsdb波形分析接口 -- NPI介绍](#4-fsdb波形分析接口-npi介绍)  
[5. 【仿真技巧】如何在后仿波形中查看状态机定义](#5-仿真技巧如何在后仿波形中查看状态机定义)  
[6. Verdi 设置改一次就丢？三步让它全项目通用](#6-verdi-设置改一次就丢三步让它全项目通用)  
　　[6.1 先搞清楚：Verdi 把你的设置存哪了](#61-先搞清楚verdi-把你的设置存哪了)  
　　[6.2 Verdi 是怎么找配置文件的](#62-verdi-是怎么找配置文件的)  
　　　　[6.2.1 ⚠️ 这里有个坑，90% 的人踩过](#621-这里有个坑90-的人踩过)  
　　[6.3 三步搞定（推荐方案）](#63-三步搞定推荐方案)  
　　　　[6.3.1 第 1 步：生成一份满意的配置文件](#631-第-1-步生成一份满意的配置文件)  
　　　　[6.3.2 第 2 步：搬到 home 目录](#632-第-2-步搬到-home-目录)  
　　　　[6.3.3 第 3 步：让环境变量指向它](#633-第-3-步让环境变量指向它)  
　　[6.4 进阶玩法：用 manage.rc 彻底隔离](#64-进阶玩法用-managerc-彻底隔离)  
　　[6.5 只想复用信号列表 / 窗口布局？](#65-只想复用信号列表-窗口布局)  
　　[6.6 配置没生效？这样排查](#66-配置没生效这样排查)  
　　[6.7 小结](#67-小结)  
[7. 【老刘炼芯】十款Synopsys芯片设计软件的部署](#7-老刘炼芯十款synopsys芯片设计软件的部署)  
[8. Verdi 查看 task 内部变量](#8-verdi-查看-task-内部变量)  
[9. VCS+Verdi 环境搭建](#9-vcsverdi-环境搭建)  

<!-- toc-end -->

---

# 1. VCS用户手册中关于X-Propagation功能的介绍与限制

> 来源：https://mp.weixin.qq.com/s/6fu-9hZZZs0sb6vYseVSxQ
> update 2026/08/16 03 : 10
---

## 1.1 目录

1. X 传播简介
2. 技术补充：门级仿真与伪穷举双态仿真
3. 技术补充：为什么门级原语自带 X 传播语义
4. 运行 X 传播仿真的指南
5. 仿真差异与调试
6. 限制

---

## 1.2 X 传播简介

设计人员使用 RTL（寄存器传输级）结构来描述硬件行为。然而，某些 RTL 仿真语义不足以精确地建模硬件行为。因此，仿真结果往往比实际硬件行为过于乐观或过于悲观。

Verilog 中条件结构的仿真语义，以及 STD\_LOGIC 和 STD\_LOGIC\_VECTOR 类型的仿真语义，连同布尔等式运算符和关系运算符，都不足以精确建模未初始化寄存器和上电复位值中固有的不确定性。当以 X 值建模的不确定状态成为控制表达式时，这一问题尤为突出。

标准 RTL 仿真会忽略 X 值控制信号的不确定性，并赋予可预测的输出值。因此，RTL 仿真通常无法检测出与 X 传播缺失相关的设计问题。然而，同样的设计问题却可以在门级仿真中被检测到。借助 RTL 仿真中的 X 传播支持，工程师可以节省调试 RTL 仿真与门级仿真结果差异所需的时间和精力。

Verilog 和 VHDL 控制结构的仿真语义不足以处理在 X 控制下执行的语句的歧义性。一种更精确的仿真模型是：分别用控制信号为 0 和 1 两种情况执行设计，然后合并结果。

门级仿真和伪穷举双态仿真是用于暴露 X 传播（Xprop）问题的两种技术。然而，随着设计规模增大，这些技术变得越来越昂贵且耗时，通常只能覆盖整体设计空间的一小部分。

VCS Xprop 仿真器提供了一种有效的仿真模型，使 Xprop 问题能够通过标准 RTL 仿真得以暴露。

### 1.2.1 合并模式

VCS Xprop 仿真器提供两种内置合并模式，可在编译时或运行时选择：

| 模式 | 说明 | 特点 |
| --- | --- | --- |
| xmerge | 比标准门级仿真更为悲观 | 保守估计，可能产生过多 X 值 |
| tmerge | 更接近实际硬件行为 | 更常用的模式 |

除上述两种合并模式外，还可以在运行时选择vmerge 模式来指定标准 RTL 语义，该模式实际上会禁用增强的 Xprop 语义，即经典的 Verilog 和 VHDL（乐观）行为。

---

## 1.3 技术补充：门级仿真与伪穷举双态仿真

> 本节是对"门级仿真和伪穷举双态仿真是用于暴露 X 传播（Xprop）问题的两种技术"这句话的详细解释。

### 1.3.1 门级仿真（Gate-Level Simulation）

门级仿真是将设计综合后的门级网表（gate-level netlist）作为仿真对象，而非 RTL 代码。

- 为什么能暴露 Xprop 问题？ 门级网表由真实的逻辑门（与门、或门、触发器等）组成，这些门级原语本身就具备 X 传播语义——即当输入为 X 时，输出会根据逻辑门的真实行为产生 X 或确定值。这与实际硅片行为更接近。
- 缺点： 门级仿真速度远慢于 RTL 仿真，且需要先完成综合，调试也更困难（门级代码可读性差）。

### 1.3.2 伪穷举双态仿真（Pseudo-Exhaustive 2-State Simulation）

这是一种通过将 X 值替换为 0 和 1 两种状态分别仿真，然后比较结果的技术。

- 原理： 对于设计中每个不确定的 X 值，分别用 0 和 1 代入运行仿真。如果两次仿真结果不同，说明该 X 值会影响输出，即存在 Xprop 问题。
- "伪穷举"的含义： 真正的穷举需要遍历所有 X 值的 0/1 组合（组合爆炸），而"伪穷举"采用启发式策略，尽量覆盖关键路径，但无法做到完全穷尽。
- 缺点： 随着设计规模增大，组合数量指数级增长，耗时极长，且只能覆盖设计空间的一小部分。

### 1.3.3 对比总结

| 特性 | 门级仿真 | 伪穷举双态仿真 |
| --- | --- | --- |
| 仿真对象 | 综合后的门级网表 | RTL 代码（将 X 替换为 0/1） |
| Xprop 检测能力 | 天然支持（门级原语自带 X 语义） | 通过 0/1 分别仿真后比较 |
| 速度 | 慢 | 较慢（需多次运行） |
| 覆盖率 | 取决于测试激励 | 受限于组合爆炸，覆盖率有限 |
| 可调试性 | 差（门级可读性低） | 较好（RTL 级别） |

VCS Xprop 仿真器的优势就在于：它不需要跑门级仿真或多次双态仿真，而是在RTL 仿真内部通过合并机制（xmerge/tmerge）自动模拟 X 传播行为，从而在速度和精度之间取得平衡。

---

## 1.4 技术补充：为什么门级原语自带 X 传播语义

> 本节是对"门级网表由真实的逻辑门（与门、或门、触发器等）组成，这些门级原语本身就具备 X 传播语义"的深入解释。

### 1.4.1 RTL 仿真 vs 门级仿真的本质区别

在 RTL 仿真中，条件语句（如 if-else、case）的求值方式是确定性的：

```
// RTL 代码
// RTL 代码
always @(*) begin    if (sel)        out = a;    else        out = b;end
```

当 sel = X 时，RTL 仿真器会选择 else 分支（因为 X 被当作"假"处理），输出 out = b。这显然是错误的——实际硬件中，sel 不确定意味着输出也应该不确定。

同样的逻辑综合成门级网表后，可能是一个二选一多路选择器（MUX）：

```
sel
          |    a ----|\          | >---- out    b ----|/
```

门级仿真中，这个 MUX 的行为由真值表决定：

| sel | a | b | out |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |
| X | 0 | 0 | 0 |
| X | 0 | 1 | X |
| X | 1 | 0 | X |
| X | 1 | 1 | 1 |

关键在于：当 sel = X 且 a ≠ b 时，MUX 输出为X（不确定）。这就是"X 传播语义"——X 被正确地传播到了输出。

### 1.4.2 门级原语自带 X 传播语义的原因

门级原语（AND、OR、NOT、MUX、DFF 等）在仿真器中是通过真值表定义的，这些真值表直接建模了实际硅片的行为：

| 门类型 | 示例 | 行为说明 |
| --- | --- | --- |
| 与门（AND） | `0 AND X = 0` （0 主导），`1 AND X = X`（X 传播） | 0 主导，1 放行 |
| 或门（OR） | `1 OR X = 1` （1 主导），`0 OR X = X`（X 传播） | 1 主导，0 放行 |
| 非门（NOT） | `NOT X = X` （X 传播） | 直接传播 |
| 触发器（DFF） | 时钟为 X 时，输出合并为 X | 控制信号不确定时输出不确定 |

这些行为是仿真器在门级原语层面硬编码的，不需要用户额外设置。

而 RTL 级别的 if-else、case 等是行为级描述，仿真器按照语言标准（Verilog/VHDL）的求值规则执行——这些规则在设计时为了仿真速度做了简化，没有考虑 X 值对控制流的影响。

### 1.4.3 一句话总结

> 门级原语的 X 传播语义来自其真值表对实际硅片行为的直接建模；而 RTL 仿真语义是语言标准为了简化和加速而做的近似，在处理 X 值时过于乐观。 VCS Xprop 的作用就是在 RTL 级别"模拟"门级真值表的行为，让 X 值得到正确传播，而无需付出门级仿真的速度代价。

---

## 1.5 运行 X 传播仿真的指南

在整个设计上启用 Xprop 会改变仿真行为，并可能导致仿真失败。为了便于在现有设计上部署，可以采用以下分治（divide-and-conquer）策略来调试失败：

- 每次仅对部分模块启用 Xprop。
- 查找并修复所有设计或测试平台（testbench）问题。
- 对下一组模块重复上述步骤。

每次仅对一个小模块启用 Xprop 仿真，可以使仿真失败的调试更加容易。然而，独立地解决所有小模块中的 Xprop 仿真问题，并不能保证整个设计能够无 Xprop 问题地完成仿真。可能需要多次迭代才能调试并修复所有问题。

---

## 1.6 仿真差异与调试

### 1.6.1 仿真差异的常见来源

启用 Xprop 后，仿真差异最常见的来源之一是不正确的初始化序列。这种行为通常由复位信号或时钟信号在 0 与 X 之间、1 与 X 之间的跳变所引起。

如果触发器对其时钟信号的上升沿敏感，当使用 Verilog 的 posedge 或 VHDL 的 clk'event 方式编写代码时，X 到 1 的跳变会触发该触发器，并将输入端的值传递到输出端。实际上，在这些情况下，RTL 结构会将 X 到 1 的跳变视为有效（真）。然而，在 Xprop 仿真中，同样的时钟跳变会导致触发器将输入和输出进行合并，可能产生一个未知值。因此，为了有效地将新值加载到触发器中，必须确保时钟信号具有有效且稳定的值。

### 1.6.2 配置文件

您可以通过配置文件指定各种 Xprop 行为。在 Xprop 配置文件中，可以指定 DUT（被测设计）的顶层模块，并在 DUT 实例树上启用 Xprop。Xprop 技术针对的是仿真实际硬件的设计（可综合 RTL 代码）。不可综合的模块或测试平台模块应通过配置文件从 Xprop 仿真中排除。

### 1.6.3 调试方法

在 RTL 级别调试仿真不匹配问题比在门级更容易，因为 RTL 描述更接近电路的实际功能意图。调试 RTL 仿真失败有多种方法。

1. 识别回归（regression）或测试失败。
2. 在启用波形导出的情况下重新运行测试。
3. 定位到测试失败点（断言、监视器）。
4. 将不匹配的信号回溯到其源头。
5. 确定问题的根本原因。

| 方法 | 说明 |
| --- | --- |
| dump 文件比较 | 比较通过测试和失败测试的 dump 文件，在失败点附近搜索差异 |
| 通过/失败对比 | 比较仿真通过和仿真失败时的测试情况，识别可能导致失败的代码修改 |
| 断言与监视器 | 实现足够数量的断言或测试平台监视器，任何偏离正确设计功能的行为都会触发检查器并给出运行时错误信息 |

### 1.6.4 调试注意事项

传统的 RTL 调试技术可用于调试 Xprop 仿真失败。但是，通常不应将启用和未启用 Xprop 的波形文件进行对比。这会导致多余且浪费的调试周期。例如：

- 在正常 RTL 模式下，复位一个器件可能需要 10ms。
- 而在 Xprop 模式下，由于复位信号不确定，复位或时钟可能需要 100ms。

如果比较两种仿真的波形文件，由于两个仿真彼此之间并非逐周期精确对应（cycle accurate），实际问题出现在比最初几次仿真不匹配之处更远的未来某个时间点。

大多数仿真调试工具能够自动将信号变化跨多个逻辑层级回溯到导致该变化的某个源头。这些调试工具与 RTL 行为密切相关。由于启用 Xprop 后 VCS 的信号更新方式有所不同，这些调试工具在 Xprop 仿真中可能无法准确运作。使用这些调试工具时可能需要进行一些手动干预。

推荐的调试方法是：实现足够数量的断言或测试平台监视器。采用此方法，任何偏离正确设计功能的行为都会触发其中一个检查器，并给出运行时错误信息。您可以从该错误信息开始调试仿真问题。

---

## 1.7 限制

### 1.7.1 完全不支持的特性

X 传播不支持以下 VCS 特性：

- `+vcs+initreg`

  选项（详见"初始化 Verilog 变量、寄存器和存储器"章节中的说明）。

### 1.7.2 存在限制的特性

X 传播对以下 VCS 特性的支持存在限制：

- Verilog 代码覆盖率
  代码覆盖率不会排除那些在 X 值控制下模糊执行的分支。因此，启用 Xprop 后，代码覆盖率结果可能会出现高估的情况。
- 非定常边界的循环
  具有变量边界的循环是不可综合的。Xprop 要求循环边界为常量或常量表达式，以便对循环进行插桩（instrument）。除了使用显式的四态类型变量外，返回非常量值的函数也会被视为非常量表达式。
- VHDL 特有的限制
  VHDL 代码中不支持延迟（delay）。

### 1.7.3 在调用点禁用 Xprop 并设置父链的限制

这些在调用点的限制不会阻止过程体的插桩。如果某个调用被判定为不可进行 Xprop 处理（non-xpropable），则其所有内部结构语句也将被禁用 Xprop。

| 限制项 | 原因 |
| --- | --- |
| wait() 语句 | 无法将延迟值与正常值进行合并 |
| 信号输出参数 | 合并在调用点尚未完成，调用点不能位于 Xprop 区域内 |
| 上层引用和外部名称 | 子程序内部无法确定应从哪个调用点上下文中使用合并结果 |
| 副作用（Side Effects） | 副作用无法被合并 |
| 带输出参数的未插桩子程序 | 未被插桩的子程序无法以非确定性方式执行 |

### 1.7.4 在子程序体内禁用 Xprop 的限制

- return 语句
  return 语句会立即执行，无论该分支是否以确定性方式执行。

  > 注意： 此限制仅适用于 Verilog 方法。对于 VHDL，当指定 `-xprop=flowctrl` 开关时，return 语句是受支持的。
- 动态 for 循环边界
  与进程中循环边界不能为动态的不同，子程序的这一规则有所放宽，因为非约束类型在调用点会被静态约束。此时循环可以按静态边界进行迭代，但从子程序内部来看，边界表现为动态的。
- 边沿（Edges）
  子程序内部不会检测时钟边沿。子程序中的触发器不会被推断。子程序中的时钟边沿被视为子程序内的普通条件。
- 与进程中不同，子程序周围的 `translate_on` 或 `translate_off` 不会抑制 Xprop。
- `xprop_on` 或 `xprop_off` 编译指示（pragma）不会在子程序中抑制 Xprop。

### 1.7.5 类型与存储器支持

| 类别 | 支持情况 |
| --- | --- |
| 复合类型 | 仅支持整型（integral）、`std_logic`、枚举（enum）、布尔（boolean）和记录（record）类型 |
| 存储器 MDA | 支持基于 `std_logic` 基类型的 MDA（`std_logic`、`std_ulogic`、`std_logic_vector`、`std_ulogic_vector`） |
| 非 `std_[u]logic` 多维数组 | 不支持 |
| 含不支持类型字段的记录 | 不支持 |

> 注意： 对于整型、枚举和布尔类型，只有在 `synopsys_sim.setup` 文件中包含 `XPROP_ANALYSIS_CHECK=true` 条目时，才会进行插桩。

### 1.7.6 其他限制

- 系统任务限制：`$set_x_prop`（Verilog 系统任务）或 `set_x_prop`（VHDL）不会触发进程块重新求值。因此，除非输入数据发生变化，否则输出不会反映新合并方案的行为。
- case 语句限制： 对于 `unique`/`priority` case 语句或带 default 分支的 case 语句，如果非常量 case 表达式的位宽超过 8 位，则不进行插桩。

---

# 2. VCS UCLI 单步调试：零时间死循环（Zero-time Infinite Loop）的定位方法

> 来源：https://mp.weixin.qq.com/s/m62iht_OvumFnQ9qoDG_uw
> 作者：旺财
> update 2026/08/16 23 : 03

## 2.1 问题现象

在验证过程中，向 DUT 配置某个复位寄存器后，整个仿真环境突然卡住。最初怀疑是 RTL 状态机进入异常状态，但进一步观察后发现问题并非如此。

仿真具体表现如下：

- Simulation Time 停止，时间步不再向前推进；
- 时钟停止翻转，所有时序逻辑停止运行；
- 波形停止更新，Monitor、Driver 等组件不再打印日志；
- 仿真进程没有退出，但始终停留在同一个时间点。

这一现象说明，仿真并不是运行得很慢，而是 **Simulator 已经无法继续推进时间（Time Freeze）**。

---

## 2.2 问题分析

遇到这类问题，首先需要判断是 RTL 功能异常，还是 Simulator 本身被阻塞。

最开始通过 Trace 信号逐级排查，希望定位是否有状态机无法退出。但很快发现，由于连时钟都已经停止翻转，RTL 已经没有机会继续执行，因此基本可以排除 RTL 状态机导致卡死的可能。

这时排查重点应转向 **零时间死循环（Zero-time Infinite Loop）**。

零时间死循环是指某个 Process 在循环（while/always/forever）中不断执行，但循环体内没有任何能够推进仿真时间的事件控制语句，例如：

- `@(posedge clk)`
- `wait`
- `#delay`
- `task`

Simulator 会持续执行当前 Process，而不会切换到其它 Process，也不会推进 Event Scheduling，因此整个仿真时间始终保持不变。

这类问题既可能出现在 RTL，也可能出现在 Testbench、BFM 或模拟模型（Model）中，其中模拟模型由于内部状态较多，也是比较常见的来源。

---

## 2.3 为什么常规排查难以定位

确定怀疑方向后，尝试从寄存器配置开始追踪，搜索相关信号以及寄存器的 Load 路径，但并没有直接定位到问题。

原因在于，本次问题并不是寄存器直接控制了死循环，而是寄存器配置经过多层逻辑转换后，修改了模拟模型内部的一个变量，最终导致该变量满足某个 `while` 循环的进入条件。

由于真正发生死循环的是模型内部变量，而不是 RTL 信号，因此仅依赖代码搜索或 Trace 信号，很难快速定位问题。

---

## 2.4 利用 VCS UCLI 定位死循环

对于这类问题，最有效的方法是借助 VCS 提供的 **UCLI（Unified Command Line Interface）** 进行单步调试。

### 2.4.1 单步调试流程

当仿真卡住后：

1. 在终端按下 **Ctrl + C** 中断仿真；
2. 进入 UCLI 命令行模式；
3. 执行：step

连续执行 `step` 后，VCS 会逐步显示当前正在执行的代码位置，包括：

- Module
- File
- Line Number
- Current Process

最终即可定位到发生死循环的代码块。

---

### 2.4.2 本次问题定位结果

最终定位到模拟模型中的一个 `forver` 循环。

进一步分析发现，由于寄存器配置后，一个延时变量被设置为 `0`，导致 `forever` 内部没有消耗时间的task，即没有任何事件控制语句，因此 Simulator 一直停留在该循环中执行，最终导致仿真时间停止推进。

相比于盲目 Trace 信号，UCLI 的单步调试能够直接定位当前正在执行的代码位置，是排查零时间死循环最有效的方法之一。

---

## 2.5 调试经验总结

零时间死循环通常同时满足两个条件：

1. **循环条件始终成立，无法退出；**
2. **循环体内没有任何能够推进仿真时间的语句。**

因此，当出现 **Simulation Time 不再增加** 时，不建议首先修改 RTL 或反复重新编译，而应优先判断 Simulator 是否进入了零时间死循环。

对于 Time Freeze 类问题，UCLI 的 `step` 调试比盲目 Trace 信号或全局搜索代码更加直接、高效，应作为首选的定位手段。

---

# 3. Verdi学习笔记

> 来源：https://www.cnblogs.com/xianyuIC/p/19356143
> 作者：咸鱼IC
> 发布时间：2025-12-16 11:10
> update 2026/08/22 08 : 03

之前有一篇博客《[VCS+DVE+Verdi+Makefile使用](https://www.cnblogs.com/xianyuIC/p/17473754.html "发布于 2023-06-11 22:20")》里涉及了一些 Verdi 工具的用法，这里 Copy 过来，再丰富一下更多的 Verdi 的知识。Verdi 最开始由 Novas 公司设计，2008 年被台湾的 EDA 厂家 SpringSoft（源笙）收购，2012 年 Synopsys（新思）收购了 SpringSoft 公司，此后 Verdi 才正式属于 Synopsys。Verdi 之前的版本叫 Debussy，二者都是 19 世纪的古典音乐大师，可能老板是个音乐迷吧，取了个大师名。

Verdi 不是仿真器，只能查看波形，查看波形时必须引入 fsdb 文件（.fsdb/.vf），该文件可由 EDA 工具的仿真器来实现（如 Synopsys 的 VCS，Cadence 的 irun/xrun，Mentor 的 Questa），这个过程也称为 Dump 波形文件。一共有两种方式可以产生 fsdb 文件：

- **Verilog****系统函数**
  - TB内手写，大多用这种方法。
- **Ucli/Tcl****接口脚本**
  - 快捷但较复杂，不利于新手

## 3.1 Verdi配置信息

## 3.2 配置文件

Verdi 的 GUI 选项或窗口变动后，会自动同步到当前运行目录的 ***novas.rc*** 和 ***novas.conf*** 文件中：

- novas.rc 存储着各种 preferences 选项，诸如“font”、“color”等；
- novas.conf 存储着窗口布局信息，诸如“dock/undock”、“maximize/restore”、“display/hide”等；

## 3.3 配置优先级

但是下次新开 verdi 会丢失这些配置，得重新配置。这是因为 verdi 按某种优先级去检索配置信息，如下所示：

```
//================================================ 1、命令指定
    -rcFile <filename>
    -guiConf <filename>
//================================================ 2、系统环境
    setenv NOVAS_RC <path>/novas.rc
    setenv NOVAS_GUICONF <path>/novas.conf
//================================================ 3、运行目录
    ./novas.rc
    ./novas.conf
//================================================ 4、HOME目录
    ~/novas.rc
    ~/novas.conf
//================================================ 5、安装目录
    <install_path>/etc/novas.rc
```

命令指定不常用，推荐第二个方法。我们设置好各种配置信息后，将当前目录下的 ***novas.rc*** 和 ***novas.conf*** 文件复制到 $HOME 目录下（verdi 自己也会产生配置文件在 $HOME下），然后在自己 ***.cshrc\_local*** 文件中指定环境变量，指向自己 $HOME 下的文件。这样不管什么目录打开 verdi，都是自己喜欢的配置。

## 3.4 常用配置

### 3.4.1 信号左对齐

Waveform界面的波形信号名默认右对齐，可以这样修改：

Tools >>> Preferences >>> Waveform >>> View Options，将 Alignment 改成”Left“。

### 3.4.2 字体大小

Verdi 默认字体较小，现在多是 2K/4K 屏，可以这样调大字体：

Tools >>> Preferences >>> General >>> Appearance，将 Font 改成 14，显示效果比较好。

### 3.4.3 波形样式

Vivado 自带的 iSim 工具显示的高电平波形有一层淡淡的涂色，使得读者很容易区分高电平和低电平，Verdi 中可以这样实现。

Tools >>> Preferences >>> Waveform >>> Value System，将 Item=1 行，Stipple 选一个图案，Shape 选”Rectangle(with outline)。

### 3.4.4 跳转信号

拖拽波形窗口的信号到代码窗口会自动跳转到Trace处，想实现跳转到该信号的”definition“处，需要这样设置：

Tools >>> Preferences >>> Source Code >>> Miscellaneous，将 Drop Signal Action 改成”Jump Declaration“。

### 3.4.5 nSchema

nSchema 窗口的 view 只能临时设置，建议到 Preference 处配置一下，即可永久生效：

- Tools >>> Preferences >>> Schematics >>> RTL，勾选”Enable Detailed RTL“；
- Tools >>> Preferences >>> Schematics >>> Display Options，根据自己喜好，勾选 View Options 下的方框；

## 3.5 Verdi使用流程

## 3.6 产生fsdb文件

在 testbench 中添加 verdi 系统函数，即可在执行 VCS 仿真时产生fsdb文件。

![](VCS_VERDI_AI_assets/image-0001.png)

更多 verdi 系统函数可以查看 verdi 官方手册，即下面这个：

![](VCS_VERDI_AI_assets/image-0002.png)

## 3.7 打开verdi界面

### 3.7.1 **（1）code only**

```
verdi -f filelist.f -top tb_top &
```

- -f：指定filelist文件；
- -top：指定top名；

### 3.7.2 **（2）fsdb/ztdb/vf**

```
verdi -ssf tb_top.fsdb -sswr signal.rc &
```

- -ssf：指定fsdb/ztdb/vf文件；
- -sswr：指定波形存储文件；

一般指定了 fsdb 文件就不用指定 filelist 和 top 了，这个指令是最使用的，工作中我多是用这个命令打开 DV 的波形。

### 3.7.3 -dbdir

有时候只指明 fsdb 文件，打开的 verdi 没有层次结构，或者缺些东西，那么需要指定 vcs 编译生成的库

```
verdi -ssf tb_top.fsdb -dbdir simv.daidir &
```

- -ssf：指定fsdb/ztdb/vf文件；
- -dbdir：指定编译数据库；

## 3.8 Verdi命令和快捷键

## 3.9 Verdi常用命令

Verdi 的操作技巧比较多，可以翻阅手册《Verdi and Siloti Command Reference》。

|  |  |
| --- | --- |
| **选项** | **说明** |
| -doc | 打开userGuide |
| -sv | 支持systemverilog语法 |
| +systemverilogext+.sv | 指定sv文件的后缀 |
| -ssv | 取消-v指定的library为lib cell |
| -ssy | 取消-y指定的library为lib cell |
| -ssz | 忽略`celldefine的compiler指令 |
| -top tb | 指定整个环境的top名称为tb |
| -vc | 支持DirectC语法 |
| -f | 指定文件列表 |
| -ssf | 指定波形文件 |
| -sswr | 指定signal.rc文件 |
| -preTitle | 指定GUI界面名称 |
| nologo | 关闭欢迎界面 |
| & | 使Verdi后台运行，不占用terminal |
| +define | 代码中没有指定Define，导致代码灰色，则可以打开verdi时指定 |

## 3.10 Verdi常用快捷键

Verdi 比较多快捷键，需要多多练习才能够掌握，下面是最常用的一些功能：

|  |  |
| --- | --- |
| **目标** | **快捷键** |
| 查看波形 | Ctrl+W |
| 100%显示 | f |
| 缩小波形 | z |
| 放大波形 | Z |
| 移动信号 | 中键选择位置+信号+M |
| 拷贝波形 | Ctrl+P |
| 粘贴波形 | 中间选择位置+Ins |
| 删除信号 | Del |
| 显示信号的绝对路径 | h |
| 重仿真后刷新波形 | L |
| 代码中出现当前时刻的值 | x |
| 直接添加信号 | g |
| 修改波形颜色 | c或t |
| 保存波形信号列表 | r |

更多知识可以查看一些博客总结：<https://blog.csdn.net/immeatea_aun/article/details/80961258>

## 3.11 Verdi常用技巧

## 3.12 fsdb相关

### 3.12.1 单独打开fsdb

使用命令`nWave xxx.fsdb &`即可。再用快捷键 G 添加信号。

### 3.12.2 切割fsdb文件

有时需要将 fsdb 文件提供给 AE 帮忙分析，但是 dump 下来的波形实在太大了，而且包含了很多不该透露的层次结构，这时就需要对 fsdb 文件进行切割，使用的命令是 “**fsdbextract**”。

```
fsdbextract source.fsdb -bt 10us -et 20us -s top/u_module1/u_module2/ -level 0 -o output.fsdb
```

- **source.fsdb：**需要切割的fsdb文件名
- **-bt：**begin time
- **-et：**end time
- **-s：**层次结构
- **-level 0：**该结构及其所有子层级
- **-o output.fsdb：**切割后的fsdb文件名

### 3.12.3 仿真自动切割fsdb文件

按仿真时间自动切割：

![image](VCS_VERDI_AI_assets/image-0003.png)

按现实时间自动切割：

![image](VCS_VERDI_AI_assets/image-0004.png)

### 3.12.4 Virtual Top

fsdb文件的产生源头包含”验证环境“+”DUT“，有的时候我们只有 DUT 代码，Verdi 打开 DUT 后加载该 fsdb 文件，拉信号波形时却报错说”List of Signal(s) Not Found“，那么只需要设置 Virtual Top 即可解决。

1. wave界面按”***g***“键打开”Get Signals“界面，找到”DUT“的 hierarchy 进行复制，如：`/anvu_uvmTestEnv_Top/x_Dut_x/xUser_Tested_NoCx`
2. 新建文本文件”vtop.map"，输入：`my_NOC = anvu_uvmTestEnv_Top.x_Dut_x.xUser_Tested_NoCx`，保存。
3. 重新打开Verdi，命令加上“`verdi -vtop vtop.map -f your_filelist -ssf your_fsdb &`"

注意：若 `.f` 文件中**包含了 `.map` 里指定的顶层模块源文件**（如 `anvu_uvmTestEnv_Top.v`），`-vtop` 选项会完全失效。

## 3.13 打开verdi快一点

### 3.13.1 **（1）环境变量**

1. `lscpu`查看系统支持的thread数量；
2. .cshrc\_local中设置环境变量`setenv FFR_MT_THREAD_COUNT n`，n为thread数量。
3. source ~/.cshrc\_local

### 3.13.2 **（2）preload**

Verdi 根据一个预先写好的配置文件去 load 用户指定的范围：

![image](VCS_VERDI_AI_assets/image-0005.png)

```
verdi -preload Config_file -dbdir ./simv.daidir
```

### 3.13.3 **（3）smart\_load**

Verdi 初始只 load 顶层，根据 debug 操作自动 load 相应范围：

```
verdi -smart_load_kdb -dbdir ./simv.daidir
```

## 3.14 代码显示

### 3.14.1 显示信号值

打开波形后，光标停在某个时刻，按一下 **x** 键，代码会显示这个时刻的值，方便阅读理解。

### 3.14.2 折叠代码

折叠代码可以让代码更方便阅读，不看的部分折叠住，只需要选中行，然后点击键盘的“+”或“-”来展开和折叠代码，如 always 块等。设置如下：

![image](VCS_VERDI_AI_assets/image-0006.png)

### 3.14.3 假逻辑变灰

View >>> Identify False Logic，可以将不活动的逻辑代码变灰，方便代码阅读。

![image](VCS_VERDI_AI_assets/image-0007.png)

### 3.14.4 显示mem值

![image](VCS_VERDI_AI_assets/image-0008.png)

## 3.15 波形显示

### 3.15.1 波形变色

- 按一下 **C** 键，可以选择波形颜色；
- 按一下 **T** 键，可以切换波形颜色；

### 3.15.2 状态机名称

打开波形后，拉好状态机信号，点击一下电路图的图标![image](VCS_VERDI_AI_assets/image-0009.png)，波形上就自动显示状态机名称了。

### 3.15.3 握手拍数（数边沿）

- wave 界面选中 clk、awvalid、awready 信号，右键 Logical Operation...，& 成一个新信号，命名”aw\_handshark"，然后选择“Create/Modify"；
- 鼠标选中刚刚创建的信号“aw\_handshark"，右键 Add/Remove >>> Add Counter Signal by >>> Any Change / Rising Edge / Failing Edge。

（如果需要outstanding值，可以将bvalid/bready如法炮制，二者进行逻辑相减即可）

### 3.15.4 时钟频率值

用鼠标左键将光标放在时钟上升沿起点，鼠标中间将另一个光标放在下一个时钟的上升沿，点击下面按钮即可显示时钟频率，这是最常用的办法了。

![image](VCS_VERDI_AI_assets/image-0010.png)

但是在变频 case 中，需要频繁这样操作很麻烦，那么可以用下面的方法将频率值打印出来。

1. 选中时钟，点击 Analog >>> Capture Frequency。
2. 选中新出现的波形，鼠标右键选择“Digital Waveform”

### 3.15.5 带宽利用率

1. 选中 rvalid 和 rready，点击 Logical Operation...，创建“&"的新信号。
2. 选中新信号，用光标确定时间段，右键点击 Signal Event Report...
3. 查看”Duty Cycle“，即是带宽利用率。

### 3.15.6 force信息

![image](VCS_VERDI_AI_assets/image-0011.png)

- 步骤一
  - 在 VCS 编译选项种加上”-debug\_access+f“或者”-debug\_access+all“
- 步骤二
  - 在 simv 运行选项中加上”+fsdb+force“
  - 或者，定义环境变量”setenv FSDB\_FORCE 1“

![image](VCS_VERDI_AI_assets/image-0012.png)

## 3.16 Trace功能

### 3.16.1 OneTrace Chain\_Driver

想 Trace A0，一个个 Trace 则会依次 A0 >>> A1 >>> A2 >>> A3 >>> A4，可以选中 A0，鼠标右键选择”OneTrace >>> Chain\_Driver“，直接追到底。

![image](VCS_VERDI_AI_assets/image-0013.png)

### 3.16.2 Trace X

波形中出现 X 态，可以右键选择”Trace X“，如果不对劲看看设置有没有问题。

![image](VCS_VERDI_AI_assets/image-0014.png)

结果会在下面三个地方显示出来：

![image](VCS_VERDI_AI_assets/image-0015.png)

此外，x 态问题也可以用选项 **xrca** 来帮助定位，见下文。

### 3.16.3 Auto Trace

![image](VCS_VERDI_AI_assets/image-0016.png)

### 3.16.4 TFV

大部分时候追波形都是点三个窗口来回看，一点点找 root cause：
![image](VCS_VERDI_AI_assets/image-0017.png)

可以试试 TFV（Temporal Flow View）的方式追波形：

![image](VCS_VERDI_AI_assets/image-0018.png)

具体用法：

![image](VCS_VERDI_AI_assets/image-0019.png)

如果不想一个个的点，那么可以选中信号，点击”Trace This Value“，直接显示所有：

![image](VCS_VERDI_AI_assets/image-0020.png)

Waveform上也可以点出这个界面：

![image](VCS_VERDI_AI_assets/image-0021.png)

## 3.17 查找vio

### 3.17.1 Trace X

波形中出现 X 态，可以右键选择”Trace X“，如果不对劲看看设置有没有问题。

![image](VCS_VERDI_AI_assets/image-0022.png)

### 3.17.2 xrca选项

**用途：**

- **手动模式：**
  - 经用信号列表捕获了未知数，用户给文件加上-signal\_file 选项；
  - xrca实用程序跟踪给定的未知因素并找到根本原因；
- **自动模式：**
  - 无需给出信号列表，xrca 实用程序将从导入 FSDB 文件中查找所有未知项，并从那时开始跟踪；

**例子：**

```
xrca -lca -dbdir simv.daidir -ssf rtl.fsdb
xrca -lca -ssf rtl.fsdb
xrca -lca -dbdir simv.daidir -ssf rtl.fsdb -signal_file signal.list
```

report 保存在 ./xrcaLog/xrca\_report.xml，更多选项可以用”xrca -lca -h“查看。

report 是 xml 格式，可以用 verdi 打开查看，命令是`verdi -apex -load_trace_report ./xrcaLog/xrca_report.xml &`

![image](VCS_VERDI_AI_assets/image-0023.png)

### 3.17.3 smartLog查看所有vio

（1）点击 smartLog

![image](VCS_VERDI_AI_assets/image-0024.png)

（2）选择 sim.log

![image](VCS_VERDI_AI_assets/image-0025.png)

（3）选择 Hyperlink Rule File

![image](VCS_VERDI_AI_assets/image-0026.png)

（4）查找 vio

![image](VCS_VERDI_AI_assets/image-0027.png)

（5）点击rule设置

![image](VCS_VERDI_AI_assets/image-0028.png)

![image](VCS_VERDI_AI_assets/image-0029.png)

（6）点击 vio 信息就会自动加载波形到需要时间段

![image](VCS_VERDI_AI_assets/image-0030.png)

## 3.18 nSchema

### 3.18.1 nSchema视图设置

nSchema 的原始视图直接改 view 只能单次生效，可以在 Preference 处设置，即可永久生效：

![image](VCS_VERDI_AI_assets/image-0031.png)

![image](VCS_VERDI_AI_assets/image-0032.png)

具体功能不啰嗦了，自己多点点点吧，有时候比代码好看些~

### 3.18.2 电路图找逻辑

后仿比较难点代码，可以打开一个新的电路图：

![image](VCS_VERDI_AI_assets/image-0033.png)

右边代码的信号往左边拖，可以更方便的看来源：

![image](VCS_VERDI_AI_assets/image-0034.png)

## 3.19 点波形跳转到代码定义处

### 3.19.1 普通方法

双击波形，或者用鼠标将信号拖拽到代码框里，可以跳转到该信号的”trace“处，而不是信号的”definition“处。这时需要继续操作：

- 点击鼠标右键选择”Signal >>> Show Signal Definition“，可以到达信号定义处；
- 或者，点击 Message 框，会呈现刚刚选中的信号的”definition“处和”trace“处，双击”definition“处可以到达代码定义点；

### 3.19.2 修改配置

修改 Preference，就可以实现跳转到该信号的”definition“处了，如下所示：

![image](VCS_VERDI_AI_assets/image-0035.png)

这样设置后，双击波形还是到达信号的”trace“处，但是用鼠标将信号拖拽到代码框里，就能到达信号的”definition“处了。这样想到哪就到哪，非常方便。

### 3.19.3 同步按钮

点亮两个方框的同步按钮，再点击波形信号，代码就会自动同步到定义处了。

![image](VCS_VERDI_AI_assets/image-0036.png)

参考资料：

[1] [Bilibili 【芯片EDA技术席老师】](https://space.bilibili.com/627172006/lists/757549?type=season)

[2] [Bilibili 【新思小课堂】](https://space.bilibili.com/1833312766/lists/1467161?type=season)

[3] [芯片验证日记 Verdi用法小节](https://mp.weixin.qq.com/s/ddw2Ala_Yf2VU1tNAjBPpA)

---

# 4. fsdb波形分析接口 -- NPI介绍

> 来源：https://mp.weixin.qq.com/s/e74xzGVvzVdArMx271diqg
> 作者：cpu arch
> update 2026/08/29 13 : 32

fsdb波形读取和解析主要有以下几种方式：

1. 打开Verdi GUI界面，手动查找信号和分析。
2. 使用Synopsys的命令行工具（fsdbreport、fsdb2vcd），不需要加载verdi GUI。
3. 使用Synopsys的NPI接口，不需要加载verdi。

本文主要介绍Synopsys的NPI编程接口，全称为Native Programming Interface，其功能比fsdbreport和fsdb2vcd更加全面和强大，并且不需要加载verdi GUI来手动分析。官方文档和使用参考一般在安装路径下的/verdi/doc/VC\_Apps\_NPI.pdf和/verdi/share/npi/等路径。

NPI接口可以让用户调用实现特定的自动化功能，例如trace driver/load，抓取parameter、port、signal信息等，用户可以通过自动化脚本实现带宽、延迟统计、debug定位、信号trace等功能，极大提高工作效率。

NPI支持C/C++接口和TCL接口，也支持Python。NPI包含了Language model、Netlist Model、Text Model、Power Model、FSDB Model、Coverage Model等模型和功能。并且提供了很多库和函数接口可以直接调用，非常方便。

参考链接里提供了一些使用示例，脚本代码都是开源的，有感兴趣的可以尝试一下。

参考：

[我给AI写了一套"芯片验证SOP"，它真的帮我抓到了bug](https://mp.weixin.qq.com/s?__biz=Mzg4MzU2NTc4Ng==&mid=2247483659&idx=1&sn=e414339b2a20ed79fac544034d77d3c7&scene=21#wechat_redirect)

[xwave：一个让 AI 能直接查波形的命令行工具](https://mp.weixin.qq.com/s?__biz=Mzg4MTc1NzQ2MQ==&mid=2247503809&idx=1&sn=73f1cc7717851bd21e47b1658e79e30b&scene=21#wechat_redirect)

---

# 5. 【仿真技巧】如何在后仿波形中查看状态机定义

> 来源：https://mp.weixin.qq.com/s/54N3dNiyuPf9RltJnny34A
> 作者：验证能量站
> update 2026/09/27 19 : 00
> **已截图**

在前仿中，我们可以使用Verdi自带的状态机显示功能在波形中显示状态机定义：

![](VCS_VERDI_AI_assets/image-0037.jpg)

但是也经常会遇到后仿波形中无法显示状态机定义的场景，因为后仿网表（gate-level netlist）中已经没有RTL中定义的enum、状态机变量名，状态机被打散成一堆单bit状态位寄存器，我们只能看到二进制值，而看不到诸如 INIT/IDLE/ACT/SLP 这样的状态定义名称。如此会影响我们的debug效率，本文分享两种方法，用于在后仿波形中查看状态机定义。

方法一：使用 Verdi 的 alias 功能

Verdi中nWave窗口选中信号，点击Waveform -> Signal Value Radix -> Edit Alias 会出现如下的对话框：

![](VCS_VERDI_AI_assets/image-0038.png)

- Alias Table为设置的别名表的名字；
- 表格中Alias为要显示的字母（填写状态机定义的parameter即可）；
- 表格中 Value 为对应的数值（填写给 parameter 赋的值即可）；
- 表格中Background Color为显示的颜色（可填可不填）；
- 点击最下面的Apply即可将信号不同的值显示为对应的别名；
- Save as 可以保存当前编辑好的 alias file；
- Append 可以打开之前保存的 alias file

方法二：enum + $cast + bind

如下图代码所示：

![](VCS_VERDI_AI_assets/image-0039.png)

- 1. 声明和RTL中状态机定义一致的枚举类型
- 2. 定义一个interface用于debug

  · 先把DUT内部的真实状态寄存器引到接口内的logic变量

  · 再用枚举类型enum声明的\_dbg信号做类型转换
- 3. 将定义好的interface bind到对应的模块上面
- 4. 只需要把此文件`include到top\_tb中即可，无需例化和额外处理
- 5. 这样我们在Verdi中直接查看\_dbg信号就可以看到状态定义

注意：

- 此方法前仿、后仿都可以使用，都属于非入侵式调试手段，例如RTL中对状态寄存器进行了一些特殊处理（如加了ecc编码）导致无法显示状态定义，也可使用此方法辅助；
- 后端综合后cur\_st等信号可能会被优化、改名、层次变化，要注意assign路径的正确修改；
- 后端综合更有可能把cur\_st打散成单bit寄存器，可将这些单bit寄存器使用位拼接符拼接起来进行assign，效果是一样的。

![](VCS_VERDI_AI_assets/image-0040.gif)

****---- THE END ----****

**【  如上分享 ~ 敬请交流 】**

关注本公众号👇，获取更多芯片知识

欲渡关山，何惧狂澜，风生水起，正好扬帆

---

# 6. Verdi 设置改一次就丢？三步让它全项目通用

> 来源：https://mp.weixin.qq.com/s/ffUuDBfkzE1nWFtt_YgVqg
> 作者：芯片设计验证
> update 2026/10/25 11 : 43
> **已截图**

> 在项目 A 里好不容易把字体、配色、Tab 宽度都调舒服了，切到项目 B 打开 Verdi——一夜回到解放前。
>
> 如果你也被这件事折磨过，那今天这篇五分钟就能一劳永逸。

---

## 6.1 先搞清楚：Verdi 把你的设置存哪了

答案可能出乎意料——就存在你运行verdi命令时的那个当前目录里。

而且它不是一个大杂烩文件，而是分成两个：

| 文件 | 存的内容 |
| --- | --- |
| `novas.rc` | Preferences 里的设置：字体、颜色、Tab 宽度、各类显示选项 |
| `novas.conf` | 窗口布局：dock / undock、最大化 / 还原、显示 / 隐藏 |

也就是说，你在哪个目录下敲的 verdi，退出时设置就往哪个目录写一份。项目一换，目录一换，自然就"失忆"了。

---

## 6.2 Verdi 是怎么找配置文件的

Verdi 启动时会按固定顺序去找配置，找到第一个就不再往下找：

```
                                                     1. 命令行参数   -rcFile       / -guiConf      2. 环境变量     $NOVAS_RC           / $NOVAS_GUICONF      3. 当前目录     ./novas.rc          / ./novas.conf      4. HOME 目录    ~/novas.rc          / ~/novas.conf      5. 安装目录     /etc/novas.rc      
```

### 6.2.1 ⚠️ 这里有个坑，90% 的人踩过

很多人第一反应是"那我把 novas.rc 拷到 home 目录不就行了？"

不行。

注意看第 3 条和第 4 条的顺序——当前工作目录的优先级高于$HOME。你只要在某个项目目录里跑过一次 Verdi，那个目录就会自动生成一份 novas.rc。于是你精心放在 home 下的那份配置，永远轮不到被读取，形同虚设。

结论：想让配置跨项目通用，必须靠NOVAS\_RC环境变量。它的优先级在当前目录之上，才能压制住每个项目里自动生成的那份。

---

## 6.3 三步搞定（推荐方案）

### 6.3.1 第 1 步：生成一份满意的配置文件

打开 Verdi，Tools → Preferences，把字体、颜色、Tab 宽度、波形显示选项等全部调到你顺手的状态。

然后关闭 Verdi——这时设置才会落盘到当前目录的 novas.rc 和 novas.conf。

### 6.3.2 第 2 步：搬到 home 目录

```
   
      
      
    
          cp ./novas.rc   ~/novas.rc      cp ./novas.conf ~/novas.conf   
  
```

### 6.3.3 第 3 步：让环境变量指向它

csh / tcsh（写在 ~/.cshrc）：

```
                           setenv NOVAS_RC      /home/yourname/novas.rc      setenv NOVAS_GUICONF /home/yourname/novas.conf      
```

bash / zsh（写在 ~/.bashrc）：

```
                                export NOVAS_RC=”$HOME/novas.rc”      export NOVAS_GUICONF=”$HOME/novas.conf”      
```

> ⚠️ 建议写绝对路径，别偷懒用 `~` 或 `$HOME`——部分 shell 和工具组合下可能展开不到，导致配置静默失效。

改完 source 一下配置文件，重新打开 Verdi，从此无论你在哪个项目目录下启动，吃到的都是同一套设置。

---

## 6.4 进阶玩法：用 manage.rc 彻底隔离

上面的方案还有一个小瑕疵：你在某个项目里临时改的设置，退出时还是会写回当前目录的 novas.rc。下次进这个项目，就变成"上次的临时样子"，而不是你的标准预设了。

想要"基础预设只读 + 临时改动隔离"，用 -managercFile 参数。

manage.rc 内容示例：

```
                                                                          @Manage rc file Version 1.0      [File]      default_file = /home/yourname/verdi_default.rc      working_file = ./novas.rc      [Load]      default_file      [Save]      working_file = MODIFIED_KEY      
```

- `default_file`

  ：只读，每次启动都加载，放你的标准设置
- `working_file`

  ：本次会话的改动存这里，不会污染 `default_file`

启动时加参数，建议直接做成 alias 一劳永逸：

```
                         alias verdi='verdi -managercFile /home/yourname/manage.rc'      
```

哪天觉得某个临时改动挺好用、想升级成长期预设，就把 working\_file 里对应的行拷到 default\_file 里。这样既稳定又能迭代，体验非常干净。

---

## 6.5 只想复用信号列表 / 窗口布局？

这两个是单独存的，不属于 novas.rc，别搞混：

- 信号列表：波形窗口 `File → Save Signal`（快捷键 `Shift+S`）存成 `.rc` 文件；下次通过 `File → Restore Signal`（快捷键 `R`）加载，或者命令行直接 `verdi -ssf xxx.fsdb -ssr signal.rc`
- 整个会话（含窗口布局、缩放、marker）：`File → Save Session As...`，下次 `Load Session` 或用 `-ssr` 参数加载

> 小技巧：可以为不同调试场景各存一份 `.rc`——比如"看数据通路"一份、"调状态机"一份，需要时一键切换视图，省掉反复拖信号、分组的时间。

---

## 6.6 配置没生效？这样排查

不确定 Verdi 到底加载了哪份配置，加个参数让它在启动时把检索过程打印出来：

```
                         verdi -rcdebug ...      
```

另外优先检查两点：

1. 项目目录里是不是残留了 `novas.rc`——它是抢在你 home 配置前面的头号嫌疑犯
2. `NOVAS_RC`

   到底有没有生效——`echo $NOVAS_RC` 看一眼，别只顾着改 `.cshrc` 忘了 `source`

---

## 6.7 小结

| 需求 | 做法 |
| --- | --- |
| 基础设置全项目通用 | 拷 `novas.rc` / `novas.conf` 到 home + 设 `NOVAS_RC` / `NOVAS_GUICONF` |
| 预设不被临时改动污染 | 用 `-managercFile` + manage.rc |
| 复用信号列表 | `Save Signal` / `Restore Signal`（`Shift+S` / `R`） |
| 复用完整布局 | `Save Session As...` / `-ssr` |
| 排查加载了哪份 | `verdi -rcdebug` |

五分钟配置一次，之后每个项目打开就是熟悉的样子。这种"一次投入、长期复利"的小事，其实最值得花时间做。

---

你还有哪些私藏的 Verdi 效率技巧？欢迎在评论区交流。

---

# 7. 【老刘炼芯】十款Synopsys芯片设计软件的部署

> 来源：https://mp.weixin.qq.com/s/0T_R-qI2XYkfhUN_p5D5EQ
> 作者：老刘记事儿
> update 2026/10/25 11 : 44

【摘要】

- 示例了十款Synopsys芯片设计软件（VCS、Verdi、Spyglass、DC、Formality、FC、ICC2、PrimeTime、LC、Hspice）在AlmaLinux中的详细安装配置过程。

- 展示了Synopsys License认证与开机自启动服务在AlmaLinux中的配置方法，包含对 SELinux 导致 systemd 服务 203/EXEC 报错的完整排查过程。
- 演示了十款Synopsys软件的启动验证方式，可确认软件配置与License状态。
- 利用AI根据本文说明生成了十款Synopsys软件的自动化部署Bash（Shell）脚本，可快速实现批量软件安装、配置与卸载，支持AlmaLinux、CentOS 7和Ubuntu系统（已在 CentOS 7.9 中实测确认）。

【引言】

本篇是老刘从零开始自建ASIC芯片开发服务器学习全栈芯片开发流程的首篇自学笔记，第一用途是供老刘自己存档经验教训，第二用途是公开出来供有缘人部署参考。因此老刘个人专用的用户名路径等信息文中不作提示请自行甄别替换，背景原因叙述尽量简要直接给结论，读者不明白的可自行搜索确认，也欢迎高手路过批评指教。

老刘已安装配备的是AlmaLinux 8.10系统，根据AI提示，对于Synopsys套件版本，在AlmaLinux 8中最推荐2023年的版本。这是对Synopsys套件版本稳定性、AlmaLinux系统兼容性、未来AI ASIC全自动开发脚本部署的接口成熟性等因素综合考量后的结论。因此老刘决定尽量统一选用2023.12作为安装版本。

全栈芯片开发流程先从数字前端设计学起，老刘这里决定先安装下表所列的十款Synopsys软件及其安装引导与License许可工具，其中除SCL选择2025.03版本以外，Installer版本选择为5.9，其余软件包版本均为2023.12。

![](VCS_VERDI_AI_assets/image-0041.png)

对于芯片设计小白，也可阅览上表简单了解各个软件的分工用途。

其中，DC（Design Compiler）的安装包名称为《syn\_vV-2023.12-SP3》。

应优先安装使用ICC2，如无旧工艺设计需求不必装ICC；ICC/ICC2 和 DC 的版本年份尽可能对齐以确保数据流兼容。

Fusion Compiler与DC和ICC2的功能存在重叠，这是由于Fusion Compiler是新一代从RTL到物理版图的全能型工具，尤其对7nm以下的先进工艺的PPA优化具有显著优势，而DC+ICC2流程在传统工艺节点上经历过长期验证更为成熟稳定。

如果设计或验证代码中包含VHDL，就必须得用VCS-MX。老刘这里暂时先只装VCS，可支持Verilog和System Verilog。

Synopsys软件包为商业软件，其最终用户许可协议（EULA）明确规定，客户不得复制、转让或分发其许可产品。这也是数字芯片设计入门门槛高的一大因素，如果不依赖单位平台付费，连完整的软件安装包都不易获取，更不要说授权认证了。老刘对Synopsys软件的安装使用没有商业目的，纯属学习研究。文中涉及的商业软件请通过官方正规渠道购买或申请正版授权。

本文中棕色字体为在AlmaLinux系统命令终端中敲入的指令，蓝色字体为对文件的编辑内容。

（一）安装Synopsys 软件

1.1 Synopsys Installer

下载好安装包软件后，现在开始安装，把所有软件安装包拷贝至AlmaLinux中的《/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/》目录下，而后先装《installer\_v5.9》：

cd /home/liumin/下载/AlmaLinux\_ASIC/Synopsys/installer\_v5.9

chmod +x SynopsysInstaller\_v5.9.run

./SynopsysInstaller\_v5.9.run

输入installer目标安装位置完成安装：

/mnt/asic/Software/Synopsys/installer

![](VCS_VERDI_AI_assets/image-0042.png)

1.2 Synopsys 软件通用安装流程

Synopsys 各软件均可通过 Synopsys Installer 安装，流程高度一致：

（1）在《~/.bashrc》中预先设定环境变量“\*\*\*\_HOME”和“PATH”，并重加载使之生效：

vim ~/.bashrc

```
export ***_HOME=******
export PATH=${***_HOME}/bin:$PATH……
```

source ~/.bashrc

（2）切换到installer目录下，运行installer：

cd /mnt/asic/Software/Synopsys/installer

./installer

（3）输入各软件安装包所在目录地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/\*\*\*\*

（4）输入目标安装路径，首次填入后即可记忆为默认地址，此后安装其他软件时可直接回车确认：/mnt/asic/Software/Synopsys

（5）填写Site ID number [000]，老刘这里是用默认值，可直接回车确认：000

（6）输入 yes 确认，完成该软件安装。

1.3 设定bashrc

为省去通用安装流程中的第（1）步，即每次重复打开《~/.bashrc》文件添加设定并重新source加载的麻烦，我们可以一次性预填写好该文件中所需的环境变量声明内容。

老刘这里的样例如下：

vim ~/.bashrc

```
# AlmaLinux
export TERM=xterm# Synopsys License Environmentexport Synopsys_DIR=/mnt/asic/Software/Synopsysexport SCL_VERSION=2025.03export LM_LICENSE_FILE=$Synopsys_DIR/scl/$SCL_VERSION/admin/license/Synopsys.datexport SNPSLMD_LICENSE_FILE=30000@liuminexport SCL_HOME=$Synopsys_DIR/scl/$SCL_VERSION/linux64export PATH=$SCL_HOME:$PATHexport FLEXLM_DIAGNOSTICS_PATH=$Synopsys_DIR/scl/$SCL_VERSION/admin/logs/# Report Missing Featuresexport FLEXLM_DIAGNOSTICS=3# 添加别名方便管理alias snps-license='$Synopsys_DIR/scl/${SCL_VERSION}/admin/license/start_license.sh'# Synopsys VCSexport VCS_HOME=$Synopsys_DIR/vcs/V-2023.12-SP1export PATH=$VCS_HOME/bin:$VCS_HOME/amd64/bin:$PATH# Synopsys Verdiexport VERDI_HOME=$Synopsys_DIR/verdi/V-2023.12-SP2export PATH=$VERDI_HOME/bin:$PATH# Synopsys Spyglassexport SPYGLASS_HOME=$Synopsys_DIR/spyglass/V-2023.12-SP1/SPYGLASS_HOMEexport PATH=$SPYGLASS_HOME/bin:$PATH# Synopsys DCexport DC_HOME=$Synopsys_DIR/syn/V-2023.12-SP3export PATH=$DC_HOME/bin:$PATH# Synopsys Formalityexport FM_HOME=$Synopsys_DIR/fm/V-2023.12-SP3export PATH=$FM_HOME/bin:$PATH# Synopsys Fusion Compilerexport FC_HOME=$Synopsys_DIR/fusioncompiler/V-2023.12export PATH=$FC_HOME/bin:$PATH# Synopsys ICC2export ICC2_HOME=$Synopsys_DIR/icc2/V-2023.12-SP3export PATH=$ICC2_HOME/bin:$PATHalias icc2='icc2_shell -gui'# Synopsys PrimeTimeexport SYNOPSYS_DGCOM_ROOT=$SCL_HOMEexport PT_HOME=$Synopsys_DIR/prime/V-2023.12-SP5-1export PATH=$PT_HOME/bin:$PATH# Synopsys Library Compilerexport LC_HOME=$Synopsys_DIR/lc/V-2023.12-SP3export PATH=$LC_HOME/bin:$PATH# Synopsys Hspiceexport HSPICE_HOME=$Synopsys_DIR/hspice/V-2023.12-SP2/hspiceexport PATH=$HSPICE_HOME/bin:$PATH# Synopsys VIPexport DESIGNWARE_HOME=$Synopsys_DIR/vip/V-2023.12export PATH=$DESIGNWARE_HOME/bin:$PATH
```

其中：

（1）“30000@liumin”是 License 服务端口@主机名，主机名须与本机实际 hostname 及 License 文件中登记的取值一致（见2.1节）。

（2）SCL的 PATH 声明不带“/bin” 。

（3）SPYGLASS\_HOME文件路径与其他软件存在差异，须留意。

（4）对于PrimeTime，须在《~/.bashrc》文件中添加SYNOPSYS\_DGCOM\_ROOT、PT\_HOME 和 PATH 声明。

（5）须留意 HSPICE\_HOME 的路径结构与其他软件工具略有不同。

（6）关于 Synopsys VIP 的环境变量声明，此处为预填，后续会对Synopsys VIP 进行专题介绍。

重新加载生效：source ~/.bashrc

1.4 SCL的安装配置

这里首先以SCL许可工具的安装作为完整示例，其余软件安装流程与之类似，将只提示安装差异点，不再赘述通用流程部分。

（1）因已预设定《~/.bashrc》，此步骤跳过。

（2）切换到installer目录下，安装SCL：

cd /mnt/asic/Software/Synopsys/installer

./installer

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/scl\_v2025.03

（4）输入目标安装路径：/mnt/asic/Software/Synopsys

（5）填写Site ID number [000]：000

（6）输入 yes 确认，完成SCL安装。

完成SCL安装后，建议在安装其他软件之前，先行完成License认证（详见2.1章节）。以避免在长耗时的软件安装过程完毕后，才发现License认证存在异常。

1.5 VCS的安装配置

只提示差异项：

（3）输入安装包存放地址为：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/vcs\_vV-2023.12-SP1

输入 which vcs 可确认生效：

![](VCS_VERDI_AI_assets/image-0043.png)

1.6 Verdi的安装配置

只提示差异项：

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/verdi\_vV-2023.12-SP2

（6）安装向导会询问是否创建 Verdi 附加组件符号链接，输入 yes，回车，yes 确认，完成 Verdi 安装。

![](VCS_VERDI_AI_assets/image-0044.png)

![](VCS_VERDI_AI_assets/image-0045.png)

可输入 which verdi 确认生效：

![](VCS_VERDI_AI_assets/image-0046.png)

1.7 Spyglass的安装配置

只提示差异项：

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/spyglass\_vV-2023.12-SP1

需输入Spyglass Docs文档包即《spyglass\_vV-2023.12-SP1\_docs.tar.gz》所在目录位置：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/spyglass\_vV-2023.12-SP1/

可输入 which spyglass 确认生效：

![](VCS_VERDI_AI_assets/image-0047.png)

安装完毕后，在《/mnt/asic/Software/Synopsys/》目录下会出现两个安装目录：《spyglass》和《ufe\_optional\_spyglass-vcs》。

其中 ufe\_optional\_spyglass-vcs 是 SpyGlass 工具的一个可选功能组件包，它的核心作用是让 SpyGlass 能够调用 VCS 的编译器来处理加密的 RTL 代码。

1.8 DC的安装配置

只提示差异项：

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/syn\_vV-2023.12-SP3

可输入 which dc\_shell 确认生效：

![](VCS_VERDI_AI_assets/image-0048.png)

1.9 Formality的安装配置

只提示差异项：

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/fm\_vV-2023.12-SP3

可输入 which formality 确认生效：

![](VCS_VERDI_AI_assets/image-0049.png)

1.10 Fusion Compiler的安装配置

只提示差异项：

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/fusioncompiler\_vV-2023.12

可输入 which fc\_shell 确认生效：

![](VCS_VERDI_AI_assets/image-0050.png)

1.11 ICC2的安装配置

只提示差异项：

须先确认ICC2的环境依赖库是否齐全，如无则自动补充安装：

sudo dnf install libnsl libXScrnSaver libXtst libXrender fontconfig expat -y

（1）在1.3节中已预填的.bashrc声明中，需要注意如下情况：

对于AlmaLinux 8.10系统，由于其内部xterm-256color terminfo数据库与Synopsys软件的终端初始化库不完全兼容，为避免 ICC2 的 GUI 界面启动时出现“Information: Term was not able to be set up using xterm-256color . Using "xterm" by default instead. (CLE-10)”警告信息，需向《~/.bashrc》文件中添加设定：export TERM=xterm。

此外，如果不声明alias icc2='icc2\_shell -gui'，则启动ICC2的图形界面须分为两步，先输入“icc2\_shell”启动 ICC2 后，再输入“gui\_start”命令。而声明之后，只需要输入“icc2”命令即可启动 ICC2 图形界面。

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/icc2\_vV-2023.12-SP3

可输入 which icc2\_shell 确认生效：

![](VCS_VERDI_AI_assets/image-0051.png)

1.12 PrimeTime的安装配置

只提示差异项：

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/Prime\_vV-2023.12-SP5-1

（5）需根据安装提示，提供 SYNOPSYS\_DGCOM\_ROOT 路径：

/mnt/asic/Software/Synopsys/scl/2025.03/linux64

可输入 which primetime 或 which pt\_shell 确认生效：

![](VCS_VERDI_AI_assets/image-0052.png)

1.13 LC的安装配置

只提示差异项：

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/lib\_compiler\_vV-2023.12-SP3

（6）安装向导会询问是否工具启动时就检查License，这里选 Yes。

再次输入 yes 确认，完成Library Compiler安装。

![](VCS_VERDI_AI_assets/image-0053.png)

可输入 which lc\_shell 确认生效：

![](VCS_VERDI_AI_assets/image-0054.png)

1.14 Hspice的安装配置

只提示差异项：

（3）输入安装包存放地址：

/home/liumin/下载/AlmaLinux\_ASIC/Synopsys/hspice\_vV-2023.12-SP2

可输入 which hspice 确认生效：

![](VCS_VERDI_AI_assets/image-0055.png)

（二）License认证与配置

2.1 License认证

命名hostname并确认：

sudo hostnamectl set-hostname liumin

hostname

![](VCS_VERDI_AI_assets/image-0056.png)

查看hostid：ip addr

![](VCS_VERDI_AI_assets/image-0057.png)

如以上两图所示，需将hostname（liumin）和hostid值（00\*\*\*\*\*\*\*\*d0）记录下来，用于申请License文件授权。

License 文件请通过官方正规渠道或公司授权获得。

老刘的Synopsys License 文件命名为《Synopsys.dat》。

将《Synopsys.dat》拷贝至AlmaLinux环境中的 “/mnt/asic/Software/Synopsys/scl/2025.03/admin/license”目录下。

而后回到AlmaLinux环境中，先安装LSB（Linux Standard Base）兼容层，以避免运行lmgrd时出现“bash: ./lmgrd: 没有那个文件或目录”的报错：

sudo dnf install redhat-lsb-core -y

明确下License文件和Log文件的目录结构，要有层次规矩，不要乱放：

![](VCS_VERDI_AI_assets/image-0058.png)

启用License服务：

cd /mnt/asic/Software/Synopsys/scl/2025.03/linux64/bin

./lmgrd -c /mnt/asic/Software/Synopsys/scl/2025.03/admin/license/Synopsys.dat -l /mnt/asic/Software/Synopsys/scl/2025.03/admin/logs/snps\_license.log

效果如下，SCL License认证成功。

![](VCS_VERDI_AI_assets/image-0059.png)

中间日志有很多内容……

![](VCS_VERDI_AI_assets/image-0060.png)

![](VCS_VERDI_AI_assets/image-0061.png)

检查确认License状态：

./lmstat -a -c /mnt/asic/Software/Synopsys/scl/2025.03/admin/license/Synopsys.dat

以下响应状态为正常，可打开《snps\_license.log》文件进一步检查确认：

![](VCS_VERDI_AI_assets/image-0062.png)

![](VCS_VERDI_AI_assets/image-0063.png)

2.2 License服务开机自启动

2.2.1 编写SCL License命令脚本

为了使用方便，得搞个SCL License服务的开机自启动脚本。

这分为两步，第一步先编写《start\_license.sh》命令脚本：

vim /mnt/asic/Software/Synopsys/scl/2025.03/admin/license/start\_license.sh

粘贴以下内容并保存文件：

```
#!/bin/bash
# Synopsys License Server Startup Script
SCL_BIN=/mnt/asic/Software/Synopsys/scl/2025.03/linux64/binLICENSE_FILE=/mnt/asic/Software/Synopsys/scl/2025.03/admin/license/Synopsys.datLOG_FILE=/mnt/asic/Software/Synopsys/scl/2025.03/admin/logs/snps_license.log
mkdir -p $(dirname ${LOG_FILE})
start() {    echo "Starting Synopsys License Server..."    echo "License file: ${LICENSE_FILE}"    echo "Log file: ${LOG_FILE}"    ${SCL_BIN}/lmgrd -c ${LICENSE_FILE} -l ${LOG_FILE}    sleep 2    ${SCL_BIN}/lmstat -a -c ${LICENSE_FILE}}
stop() {    echo "Stopping Synopsys License Server..."    ${SCL_BIN}/lmdown -c ${LICENSE_FILE} -q    echo "License server stopped."}
status() {    ${SCL_BIN}/lmstat -a -c ${LICENSE_FILE}}
restart() {    stop    sleep 2    start}
case "$1" in    start) start ;;    stop) stop ;;    restart) restart ;;    status) status ;;    *) echo "Usage: $0 {start|stop|restart|status}"; exit 1 ;;esac
```

为脚本添加可执行权限：

chmod +x /mnt/asic/Software/Synopsys/scl/2025.03/admin/license/start\_license.sh

测试确认《start\_license.sh》脚本运行没问题：

./lmdown -c /mnt/asic/Software/Synopsys/scl/2025.03/admin/license/Synopsys.dat -q

cd /mnt/asic/Software/Synopsys/scl/2025.03/admin/license

./start\_license.sh start

./start\_license.sh status

![](VCS_VERDI_AI_assets/image-0064.png)

2.2.2 创建systemd服务实现开机自启动

第二步创建systemd服务《snps-license.service》实现开机自启动：

sudo vim /etc/systemd/system/snps-license.service

粘贴以下内容并保存文件：

```
[Unit]
Description=Synopsys License ServerAfter=network-online.targetWants=network-online.target
[Service]Type=forkingUser=liuminGroup=liumin
#增加10秒网络依赖启动延时ExecStartPre=/bin/sleep 10
ExecStart=/mnt/asic/Software/Synopsys/scl/2025.03/admin/license/start_license.sh startExecStop=/mnt/asic/Software/Synopsys/scl/2025.03/admin/license/start_license.sh stopRestart=on-failureRestartSec=30
[Install]WantedBy=multi-user.target
```

该服务脚本里老刘根据自身应用条件情况，设置了开机10秒后的网络依赖启动延时和30秒的systemd服务重启延时，这是可以根据应用条件变化修订的参数。

而后输入以下指令，分别为：

sudo systemctl daemon-reload

sudo systemctl enable snps-license.service

sudo systemctl start snps-license.service

执行snps-license.service服务状态确认：

sudo systemctl status snps-license.service

snps-license.service服务正常运行的状态效果：

![](VCS_VERDI_AI_assets/image-0065.png)

2.2.3 解除systemd服务的SELinux运行限制

执行snps-license.service服务状态确认时，有可能会发现“status=203/EXEC”报错。这可能是由于AlmaLinux 默认启用了 SELinux，会严格执行安全策略，使任何未被明确允许的操作都会被阻止，从而导致此类出错。

![](VCS_VERDI_AI_assets/image-0066.png)

查看 SELinux 状态：getenforce

确认返回值为 Enforcing：

![](VCS_VERDI_AI_assets/image-0067.png)

分析审查日志，如果 audit2why 显示 Missing type enforcement (TE) allow rule，则确认是 SELinux 策略问题：

sudo ausearch -m avc -ts recent | audit2why

如以下指令测试确认能使snps-license.service生效，不再出现“status=203/EXEC”报错，也可确定是因SELinux因素导致。

sudo setenforce 0

sudo systemctl restart snps-license.service

sudo systemctl status snps-license.service

确认是SELinux因素引起，则可为整个 scl/2025.03 目录树添加规则为“usr\_t”，并标记核心二进制文件和启动脚本为“bin\_t”，即“可执行文件”类型：

sudo semanage fcontext -a -t usr\_t "/mnt/asic/Software/Synopsys/scl/2025.03(/.\*)?" 2>/dev/null || \

sudo semanage fcontext -m -t usr\_t "/mnt/asic/Software/Synopsys/scl/2025.03(/.\*)?"

sudo semanage fcontext -a -t bin\_t "/mnt/asic/Software/Synopsys/scl/2025.03/linux64/bin/(.\*)?" 2>/dev/null || \

sudo semanage fcontext -m -t bin\_t "/mnt/asic/Software/Synopsys/scl/2025.03/linux64/bin/(.\*)?"

sudo semanage fcontext -a -t bin\_t "/mnt/asic/Software/Synopsys/scl/2025.03/admin/license/start\_license.sh" 2>/dev/null || \

sudo semanage fcontext -m -t bin\_t "/mnt/asic/Software/Synopsys/scl/2025.03/admin/license/start\_license.sh"

重新递归应用新的 SELinux 上下文规则：

sudo restorecon -Rv /mnt/asic/Software/Synopsys/scl/2025.03/

![](VCS_VERDI_AI_assets/image-0068.png)

检查关键文件《lmgrd》的上下文是否正确（应显示 bin\_t）：

ls -lZ /mnt/asic/Software/Synopsys/scl/2025.03/linux64/bin/lmgrd

返回 Enforcing 状态，重新验证确认snps-license.service服务使能正常：

sudo setenforce 1

sudo systemctl restart snps-license.service

sudo systemctl status snps-license.service

这样Synopsys 软件的License认证服务开机自启动设定就完成了，接下来可以逐个测试确认已安装软件的启动运行状态。

（三）Synopsys软件启动验证

本节任务为测试验证在AlmaLinux中各个Synopsys软件是否可正常启动，确认有无License授权或环境依赖异常。

3.1 VCS启动验证

验证VCS是否安装成功，通常可以采取跑通一个简单仿真示例的方式。VCS流程输出波形文件还可以传递用于后一道工序 Verdi 的部署验证。

为此，老刘创建了一个《vcs\_smoke》测试用例，其结构如下图所示：

![](VCS_VERDI_AI_assets/image-0069.png)

《vcs\_smoke》测试用例虽小，却也五脏俱全。

《run\_smoke.sh》是VCS编译运行指令脚本，可以 echo 打印出运行状态信息。

![](VCS_VERDI_AI_assets/image-0070.png)

《smoke.f》是filelist文件列表。作为极简测试用例，只包含二选一选择器逻辑《nf6\_mux2.v》用于VCS启动验证，并为其配套简单的测试激励模块《tb\_nf6\_mux2.v》。

![](VCS_VERDI_AI_assets/image-0071.png)

![](VCS_VERDI_AI_assets/image-0072.png)

![](VCS_VERDI_AI_assets/image-0073.png)

脚本已设置构建好，只需要输入两条指令即可完成VCS编译：

cd /home/liumin/Workspace/LM\_Synopsys\_Scripts/install/verify/vcs\_smoke

bash run\_smoke.sh

![](VCS_VERDI_AI_assets/image-0074.png)

![](VCS_VERDI_AI_assets/image-0075.png)

如以上附图所示，可确认VCS正常启动运行，且顺利完成编译生成了《nf6\_mux2.fsdb》波形文件可用于Verdi仿真。

这里的截图报错是老刘特意选取用作说明示例的。从打印Log可以看出，截图中License缺乏 “VCS-BASE-COMPILE” 和 “VCS-BASE-RUNTIME” 特性，编译运行时会出现Error报错，最终是利用 “VCSCompiler\_Net” 和 “VCSRuntime\_Net” 特性完成编译运行流程的。这是由于VCS V-2023.12支持新旧两种命名体系，会优先尝试签出新命名体系 “VCS-BASE-COMPILE” 和 “VCS-BASE-RUNTIME”，未成功时才会切换并签出旧式FlexNet命名体系下的 “VCSCompiler\_Net” 和 “VCSRuntime\_Net” 特性。两套命名体系的编译运行特性本质上并无不同，因此用户对于此类Error报错不必担忧。

![](VCS_VERDI_AI_assets/image-0076.png)

3.2 Verdi启动验证

有了VCS编译运行生成的《nf6\_mux2.fsdb》波形文件，可以直接运行以下指令启动 Verdi 仿真界面，确认 Verdi 功能正常可用。

verdi -ssf ./result/nf6\_mux2.fsdb -dbdir ./work/simv\_smoke.daidir -top tb\_nf6\_mux2

![](VCS_VERDI_AI_assets/image-0077.png)

在没有前置VCS编译运行结果可用的情况下，也可在License Debug模式下确认 Verdi 已完成认证可正常启动：

verdi -licdebug 2>&1 | head -n80

日常使用时也可直接输入 verdi 启动软件界面。

![](VCS_VERDI_AI_assets/image-0078.png)

3.3 Spyglass启动验证

完成认证处理后，输入 spyglass 即可启动 Spyglass软件界面。

![](VCS_VERDI_AI_assets/image-0079.png)

3.4 Design Compiler启动验证

输入 design\_vision 即可启动 Design Compiler软件界面。

![](VCS_VERDI_AI_assets/image-0080.png)

![](VCS_VERDI_AI_assets/image-0081.png)

从Design Compiler启动信息来看，老刘的这台ASIC开发电脑的8GB内存太少了，看起来很容易撑爆。

于是老刘一发狠心从闲鱼花了730大洋淘了个长城32GB DDR4 3200内存条。

—— 但是后续跑《a9soc》工程的实践证明，32GB这点内存空间远远不够。

这里可以提前剧透一下，老刘的后续实测表明，在《a9soc》大型SOC芯片工程中跑《ddr3\_fast\_test》仿真，所需占用的内存空间甚至会超出293GB，这不是普通台式机能承受得了的。

![](VCS_VERDI_AI_assets/image-0082.png)

没办法，在这内存价格上天的时代，想继续玩下去，老刘只能大出血买ASIC专用服务器了。具体详情此处不表，看官可有待来篇。

3.5 Formality启动验证

AlmaLinux 8.10系统默认缺乏C Shell，要使用Formality先得安装csh，否则启动Formality时会出现类似“/bin/csh: 解释器错误: 没有那个文件或目录ERROR: Unknown or unsupported platform ''”的报错：

sudo dnf install tcsh

而后输入 formality 启动软件界面：

![](VCS_VERDI_AI_assets/image-0083.png)

License中缺乏 Formality-NewTech2 特性出现报错：

检查了下，确实 License 中缺乏这项特性：

grep -i "Formality-NewTech2" /mnt/asic/Software/Synopsys/scl/2025.03/admin/license/Synopsys.dat

grep -i "Formality" /mnt/asic/Software/Synopsys/scl/2025.03/admin/license/Synopsys.dat

![](VCS_VERDI_AI_assets/image-0084.png)

问了下AI，原来 Formality-NewTech2 特性是Formality 工具用来支持较新工艺节点（如 7nm、5nm 及以下）先进优化技术的特定License Feature。

太高端了，老刘当前阶段顶多玩到22nm，先不装不要紧。

3.6 Fusion Compiler启动验证

输入 fc\_shell -gui 即可启动 Fusion Compiler软件界面。

![](VCS_VERDI_AI_assets/image-0085.png)

3.7 ICC2启动验证

由于已在《~/.bashrc》中自定义声明，输入 icc2 即可启动软件界面：

![](VCS_VERDI_AI_assets/image-0086.png)

3.8 PrimeTime启动验证

输入 pt\_shell -gui 或 primetime 即可启动 PrimeTime 软件界面。

![](VCS_VERDI_AI_assets/image-0087.png)

3.9 LC启动验证

输入 lc\_shell -gui 即可启动 Library Compiler 软件界面。

![](VCS_VERDI_AI_assets/image-0088.png)

3.10 Hspice启动验证

输入 hspice -I 即可确认软件安装与License配置正常。

![](VCS_VERDI_AI_assets/image-0089.png)

（四）AI生成自动化部署脚本

其实这类软件安装部署的活儿非常适合AI同学来干，而非人工处理。老刘坚持软件的首次安装部署由自己完成并保留详尽记录，只是因为在这一过程中可以更熟悉并自定义软件部署的层次结构与风格，了解AlmaLinux的环境特性。

在将带有个人风格喜好的经验教训说明（本文）作为自定义安装规范喂给AI后，再次部署就可以完全由AI所生成的脚本全自主完成本文内容，并且是能合乎个人心意、能高效达成目标、能节省Token避免走弯路的。

在豆包AI的帮助下（你没看错，就是那个爱戴红围脖平时嬉皮笑脸的豆包小妹），老刘生成了本文内容所对应的可适用于AlmaLinux、CentOS 7和Ubuntu三类Linux系统的 Synopsys 软件自动化安装Bash（Shell）脚本。

![](VCS_VERDI_AI_assets/image-0090.png)

![](VCS_VERDI_AI_assets/image-0091.png)

![](VCS_VERDI_AI_assets/image-0092.png)

除需root 权限的步骤（依赖库 / License 部署等）脚本在自动 sudo 提权时需用户按提示输入密码之外，无需其他人工干预。建议运行脚本前执行“sudo -v”指令。

运行该脚本前须先将《install.conf.example》改名为《install.conf》，并根据自身情况设置用户名、路径、软件安装包版本、License文件特性等配置信息。

![](VCS_VERDI_AI_assets/image-0093.png)

![](VCS_VERDI_AI_assets/image-0094.png)

目前老刘已在CentOS Linux release 7.9.2009系统中完成测试的指令效果如下：

（1）安装部署全部Synopsys软件且不立刻部署校验License，日志文件中只保留本次运行内容，过往日志信息予以清空。安装过程中可随时“Ctrl + C”中止任务，再次重复此指令时会自动跳过已安装软件，继续执行未完成的安装过程：

bash install\_all.sh --all --skip-license --clean-log

![](VCS_VERDI_AI_assets/image-0095.png)

![](VCS_VERDI_AI_assets/image-0096.png)

从上图可以看出，在老刘这台测试电脑上，十款 Synopsys 芯片设计软件利用Bash（Shell）脚本不间断地执行自动化安装，仍需耗时长达44分钟，如果由人手动操作，则耗时更长耗力更巨。十款 Synopsys 软件安装后空间占用95.9GB，应注意预留充足的硬盘空间。

（2）卸载所有Synopsys芯片设计软件及其安装认证组件。该指令默认在每删除一个组件时均会交互式询问用户确认操作，如不希望逐项确认，可添加 --force 条件。

bash uninstall\_all.sh

![](VCS_VERDI_AI_assets/image-0097.png)

![](VCS_VERDI_AI_assets/image-0098.png)

![](VCS_VERDI_AI_assets/image-0099.png)

（3）License 一键部署与校验：

sudo bash license/setup\_license.sh

![](VCS_VERDI_AI_assets/image-0100.png)

示例脚本工程已上传Github，放在《LM\_Synopsys\_Scripts》仓库的《install》目录下：

https://github.com/patton016/LM\_Synopsys\_Scripts

不方便上GitHub的话，自动化部署脚本也可以从此地址下载：

https://www.fpga.pw/download/LM\_Synopsys\_Scripts\_Install.rar

您也可以关注本公众号回复“Synopsys Install”或“Synopsys安装”获得压缩包下载链接。

由于条件所限，老刘目前仅在CentOS Linux release 7.9.2009系统中对该脚本予以了自动化运行测试确认PASS。当前脚本主要用于满足老刘自身的软件部署需求，如逢有兴趣的朋友愿意共同参与优化维护，甚为欢迎！

【总结】

本篇笔记示例了十款Synopsys芯片设计软件及其安装引导、License工具在AlmaLinux 8.10系统中的部署过程，其中除SCL选择2025.03版本以外，Installer版本选择为5.9，其余软件包版本均为2023.12。

Synopsys 各软件均可通过 Synopsys Installer 安装，遵循模板化的通用安装流程，仅部分细节和环境依赖的处理略有区别，执行安装动作前应预配置《~/.bashrc》环境变量声明。

可通过创建“命令脚本+systemd服务”的方式实现Synopsys License认证服务的开机自启动运行，为此须留意解除因AlmaLinux 默认启用 SELinux导致的文件操作权限受限问题。

演示了各项Synopsys软件的启动运行方式，确认License授权与软件运行环境依赖均已完成部署，其中为VCS的启动验证制作了极简测试用例《vcs\_smoke》。

最后利用AI生成了十款Synopsys软件的自动化部署Bash（Shell）脚本，并在 CentOS 7.9 中进行了实测确认。该脚本可适用于AlmaLinux、CentOS 7和Ubuntu三类Linux系统，支持十款Synopsys软件的批量安装配置与卸载。

须特别提出的是，Synopsys软件编译尤其在跑大型ASIC设计时非常吃电脑内存，有可能需要数百GB内存，应综合考虑自身应用情况予以足额配备。

环境搭好，接下来就是一个个工具一步步流程，好好学习了。

千里之行，始于足下。老刘的炼芯之路（ASIC全栈开发），才刚刚开始~

【萧伯纳语录】

世上有所成就的人，都是主动寻找自己想要的环境；如果找不到，就自己创造出来。

The people who get on in this world are the people who get up and look for the circumstances they want, and, if they can't find them, make them.

--------------------------------

老刘记事儿更多精彩请访问：

www.fpga.pw

欢迎订阅关注公众号，留言交流：

---

# 8. Verdi 查看 task 内部变量

> 来源：https://mp.weixin.qq.com/s/QYBV09udkpu7MzVgjCtKGg
> 作者：除夕之夜啊
> update 2026/10/25 12 : 53

任务（task）可以用来描述共同的代码段，并在模块内任意位置被调用，让代码更加的直观易读。task 更像一个过程，过程内一般按顺序执行，完成各种逻辑控制。

调试 testbench 中的 task 时，新手可能会遇到一些问题。典型的问题有两个，一个是 task 内部声明使用的变量为什么不能在 Verdi 波形中查看，另一个是 task 输出端连接的信号为什么不随 task 内部赋值变量的变化而变化。本节将对这两个问题进行讲解说明。

---

**Verdi 查看 task 内部变量**

◆ 创建一个简单的 task，包含内部变量 reg 和 output，如下所示。

```
//varialbes

in task
       task reg_in_task  ;              output [7:0]       data_test1 ;              reg [7:0]              data_test2 ;              begin                     #100 ;                     data_test1 = 8'h13 ;                     data_test2 = 8'h24 ;                     #100 ;                     data_test1 = 8'h1a ;                     data_test2 = 8'h2b ;              end       endtask
```

◆ 在 testbench 的 initial 语句中调用该task，并定义变量 data\_test1\_t，连接到该 task 输出端，如下所示。

```
`timescale
1
ns/
1
ps
module test ;   ......       reg [7:0]       data_test1_t ;       initial begin              reg_in_task(data_test1_t) ;       endendmodule
```

◆ 使用 simv 进行仿真，不用添加特殊选项，如下所示。

```
./simv -ucli -i wave_gen.tcl -l sim.
log
```

◆ 打开 Verdi 和 fsdb 波形文件，添加 task 内部的变量 data\_test1 和输出端 data\_test2 时，会提示相关信号无法找到。

![](VCS_VERDI_AI_assets/image-0101.png)

◆ 为解决上述问题，使用 simv 进行仿真时需要添加特殊选项 +fsdb+functions，如下所示。

```
./simv +fsdb+
functions
 -ucli -i wave_gen.tcl -l sim.log
```

◆ 此时再在 Verdi 中添加 task 内部的变量 data\_test2 和输出端 data\_test1，其变化过程会在波形上显示，如下所示。

![](VCS_VERDI_AI_assets/image-0102.png)

◆ 小结：VCS 仿真时，需要在 simv 仿真时添加 fsdb+functions 参数，才可在 Verdi 中打开 fsdb 波形并查看 task 内部变量的变化情况。

---

**TASK 操作全局变量**

◆ 上述仿真波形中，细心的读者可能会看到，虽然连线信号 data\_test1\_t 连接的是 task 输出端，但是 data\_test1\_t 并不随 task 输出端的变化而变化。

![](VCS_VERDI_AI_assets/image-0103.png)

◆ 这是因为 testbench 中的代码一般是顺序执行，并没有对应的实际硬件结构。所以 task 输出端连接的对应信号不可以理解为连续赋值，而是理解为一个返回值。即 task 执行完毕时，只返回输出端连接的信号一个最终结果。所以，data\_test1\_t 只会在 task 结束时 (对应200ns) 被赋值为 8'h1a，并不会体现中间的变化过程。

◆ 如果一个信号在 task 中的变化能够体现在 task 外部，则该信号需要定义为全局变量。即信号需要定义在 task 外部，但是在 task 内部中驱动。

上述示例中，删除输出端 data\_test1，并在 task 中直接对全局变量 data\_test1\_t 进行赋值驱动。

```
`timescale

1ns/1ps
module test ;
    reg [7:0]       data_test1_t    //varialbes in task    task reg_in_task  ;        reg [7:0]              data_test2 ;        begin           #100 ;           data_test1_t = 8'h13 ;           data_test2   = 8'h24 ;           #100 ;           data_test1_t = 8'h1a ;           data_test2   = 8'h2b ;       end    endtask
    initial begin       reg_in_task ;    endendmodule
```

◆ 仿真结果如下。此时全局变量 data\_test1\_t 的变化过程并不局限于 task 内部。

![](VCS_VERDI_AI_assets/image-0104.png)

◆ testbench 不用“Think In Hardware”，写法比较自由。在多个 task 中对同一个全局变量信号进行多驱动也是没有问题的，只要时间轴上分开驱动事件的先后顺序即可。

◆ 上述示例中再增加一个 task ，用以驱动全局信号 data\_test1\_t，则代码和仿真结果如下。这里不再分析。

```
task task_mult_drive  ;
        begin            #150 ;            data_test1_t = 8'hc8 ;        end    endtask
    initial begin        task_mult_drive ;    end
```

![](VCS_VERDI_AI_assets/image-0105.png)

◆ 小结：task 执行完毕时，只返回输出端连接的信号一个最终结果。如果 task 中信号的变化过程能够在 task 外部实时体现，则该信号也需要定义在 task 外部。

![](VCS_VERDI_AI_assets/image-0106.png)

---

# 9. VCS+Verdi 环境搭建

> 来源：https://mp.weixin.qq.com/s/HJC1BTo6DwPJJ_jtQ8dHMQ
> 作者：除夕之夜啊
> update 2026/10/25 12 : 53

本次安装教程中，VCS 与 Verdi 软件安装在 Win10 系统下虚拟机的 Linux (Ubuntu) 系统中。虚拟机版本为 VMware-workstation-full-12.5.6，Linux 系统版本为 ubuntu-14.04-desktop-amd64。建议大家选择新版本的 Ubuntu 系统，库文件会比较完整，安装步骤类似，但安装过程会更加顺利。本人比较怀（懒）旧（惰），所以选择此版本。

---

安装流程

Synopsys 工具的安装流程一般为：

◆ 安装 Linux 系统

◆ 安装 installer 工具，用于启动安装 Synopsys 工具

◆ 安装具体的 IC 工具，例如 VCS、Verdi、DC 等工具

◆ 安装 SCL 工具， 用于统一管理 License

◆ 修改环境设置，激活工具

本次 VCS+Verdi 安装过程与 《DC 综合教程》的《1.2 DC 环境搭建》一节中 DC 安装过程基本一致，只有工具安装包和环境设置有所不同。

当 Linux 系统已经安装破解好 DC 综合环境时，只需要再安装 VCS 和 Verdi 工具、并修改环境变量即可，无需再安装 installer 和 SCL 工具。所以建议首先参考 DC 安装教程。

本次 VCS/Verdi 安装时，DC 环境已经安装完毕。但为了照顾更多的学者，这里剪辑式的给出 Synopsys 工具 VCS 与 Verdi 安装的完整流程。

---

安装包下载

本次环境搭建大概需要 6 个安装包，公众号内回复：synopsys pkg 获取相关资源。

![](VCS_VERDI_AI_assets/image-0107.png)

---

虚拟机-Linux 系统安装

如果系统已经安装 Linux 环境，此步骤可以忽略。

![](VCS_VERDI_AI_assets/image-0108.png)

虚拟机安装路径 vmware-12.5.6 下有 4 个文件，如下图所示。

首先在 Win10 下安装 Vmware，然后解压 vm10keygen.rar 运行里面的 exe 文件进行破解，最后在虚拟机中指定 Ubuntu 镜像文件 (iso 文件) 安装 Linux 系统。

Ubuntun 系统内存建议 8G+，硬盘空间建议 200G+ 。

本教程着重讲述 VCS/Verdi 安装过程，虚拟机与 Linux 的系统安装不再详细展开。

---

installer 安装

如果系统已经安装 installer 环境，此步骤可以忽略。

Synopsys 的相关工具都是通过 Synopsys Installer 工具安装的，所以在安装 VCS/Verdi 之前，首先需要安装 Installer 工具。

◆ 在 Linux 下创建如下路径，用于存放安装包（注意和自己环境匹配）：

```
/home/will/synopsys_tools/install_pkg
```

◆ 将 Win10 下解压的 synopsysinstaller\_v5.0 文件夹复制到上述 Linux 安装包路径下，并切换到 synopsysinstaller\_v5.0 目录，超级权限运行：

```
sudo
 ./SynopsysInstaller_v5.
0
.run
```

此过程比较顺利，大概如下所示。如果提示缺少相关库，可自行查阅对应库的安装方法，比较简单。

![](VCS_VERDI_AI_assets/image-0109.png)

◆ Installer 安装完成后，当前路径下会生成一个脚本文件 setup.sh，直接运行，出现以下 Synopsys Installer 的启动界面，则表示安装成功。

```
./setup.sh
```

![](VCS_VERDI_AI_assets/image-0110.png)

---

VCS 安装

不同 IC 工具安装时，选择不同的安装包。

◆ 安装包复制与安装路径创建：

将 Win10 下解压的 vcs\_mx\_vO-2018.09-SP2 文件夹复制到 Linux 安装包路径下：

```
/home/will/synopsys_tools/install_pkg
```

创建 VCS 安装路径为：

```
/home/will/synopsys_tools/VCS_2018_SP2
```

相关文件复制时，在 Win10 与 Vmware 间使用 Ctrl+C 、Ctrl+V 的方式即可。

安装包路径和 DC 安装路径可任意创建。为避免安装过程中的权限问题，将 synopsys\_tools 文件夹权限全部打开：

```
sudo
 chmod
777
 /home/will/synopsys_tools
```

◆ 切换到 synopsysinstaller\_v5.0 路径，运行 setup.sh，点击 Start 按钮：

![](VCS_VERDI_AI_assets/image-0111.png)

◆ 设置下 Site Administrator 即可，其他保持默认值，点击 Next:

![](VCS_VERDI_AI_assets/image-0112.png)

◆ 设置 VCS 安装包路径，点击 Next:

![](VCS_VERDI_AI_assets/image-0113.png)

◆ 设置 VCS 环境安装路径，点击 Next:

![](VCS_VERDI_AI_assets/image-0114.png)

◆ 选择安装 VCS 软件，点击 Next:

![](VCS_VERDI_AI_assets/image-0115.png)

◆ 确认没有问题，点击 Next:

![](VCS_VERDI_AI_assets/image-0116.png)

◆ 点击授权开始安装 VCS 工具：

![](VCS_VERDI_AI_assets/image-0117.png)

◆ 下图为安装完成的界面，点击 Finish 即可：

![](VCS_VERDI_AI_assets/image-0118.png)

◆ 因为 VCS 安装完成后还没有破解，会出现以下界面，直接点击 Dismiss 即可。

![](VCS_VERDI_AI_assets/image-0119.png)

---

Verdi 安装

◆ 除了不同的安装包和安装路径，Verdi 安装与 VCS 几乎完全一致，这里不再赘述。

---

破解步骤 1: SCL 安装

如果系统已经安装 SCL 环境，此步骤可以忽略。

SCL (Synopsys Common License) 软件为 Synopsys License 统一管理工具。当该软件破解完成后，Synopsys 相关工具安装后，指定下相关 PATH 变量就可以直接使用。此过程虽然有些麻烦，但可谓是一劳永逸。

◆ 安装包复制与安装路径创建：

将 Win10 下解压的 scl\_v2018.06 文件夹复制到 Linux 安装包路径下：

```
/home/will/synopsys_tools/install_pkg
```

创建 SCL 安装路径为：

```
/home/will/synopsys_tools/SCL
```

◆ SCL 工具的安装，和 VCS 安装过程基本类似，这里不再赘述。

---

破解步骤 2: License 生成

如果系统生成过 license，此步骤可以忽略。

◆ Linux 系统下输入以下命令，获取 hostname 与 HWaddr 信息。

```
hostname
ifconfig
```

![](VCS_VERDI_AI_assets/image-0120.png)

◆ Win10 下解压 scl\_v2018.06 文件夹，并双击打开 scl\_keygen.exe 程序。如果此程序被杀毒软件或防火墙报警或删除，需要关闭杀毒软件或添加信任。

![](VCS_VERDI_AI_assets/image-0121.png)

◆ 将下图中的 HOST Name 改为 Ubuntu 中的 hostname 值，将 Host ID Daemon 与 HOST ID Feature 改为 Ubuntu 中的 HWaddr 值，Port 端口保持默认。点击 Generate ：

![](VCS_VERDI_AI_assets/image-0122.png)

◆ Generate 完成后，该路径下会产生一个 Synopsys.data 的文件。文本文档方式打开，修改第二行数据如下所示，注意和 Linux 下 SCL 的安装路径匹配。

![](VCS_VERDI_AI_assets/image-0123.png)

---

破解步骤 3: 激活

◆ 在 Linux 系统的 /home/will (对应系统路径 ~) 路径下打开 .bashrc 文件，在末尾增加以下内容，注意安装路径、hostname 以及端口号的对应。之后安装其他 Synopsys 的工具时，仿照 VCS 相关设置语句即可。

![](VCS_VERDI_AI_assets/image-0124.png)

◆ source 脚本 .bashrc，并输出 PATH 变量，可见 PATH 中增加了工具安装的路径信息。

```
source
 .bashrc
echo $PATH
```

![](VCS_VERDI_AI_assets/image-0125.png)

◆ 使用以下命令，确认当前 shell 环境是否为 bash，如果是 dash，需要进行以下设置。

```
# 确认当前 shell 环境
echo $0# 如果当前不是 bash，使用以下命令设置。sudo dpkg-reconfigure dash
```

◆ 使用以下命令，设置对应的端口，端口号需要与上述步骤中保持一致。

```
firewall-cmd --zone=
public
 --
add
-port=
27000
/tcp --permanent
firewall-cmd --reload
```

◆ 使用 lmg\_synopsys 命令进行激活，出现以下不能识别 Synopsys 环境的 lmgrd 命令。使用 ls 命令也能确认此文件存在。

```
sudo
 lmg_synopsys
```

![](VCS_VERDI_AI_assets/image-0126.png)

◆ 安装 Linux LSB (Linux Standards Base)，便可解决以上问题。LSB 是 Linux 标准化领域中事实上的标准，制定了应用程序与运行环境之间的二进制接口。

```
apt-
get
 install lsb
sudo lmg_synopsys
```

---

破解步骤 4: 补丁

因为此次安装之前已经安装好 DC 环境，所以过程中没有出现过缺少相关文件的提示。但是以防万一，也将 DC 安装时缺少的文件提示及处理方法内容保留如下，欢迎参考。

◆ 启动时缺少 csh 环境，直接安装即可：

```
sudo apt-
get
 install csh
```

◆ 启动时还缺少 libtiff.so.3 库文件，这是因为工具调用的库文件版本相对较老。找到最新版本的库文件，并切换到对应目录下，直接复制或链接到当前 Linux 的对应版本并修改名字即可。

```
sudo

ln

-sf

libtiff
.so
.5

libtiff
.so
.3
```

![](VCS_VERDI_AI_assets/image-0127.png)

◆ 启动时还缺少 libmng.so.1 库文件，采用直接链接的方式：

```
sudo

ln

-sf

libmng
.so
.2

libmng
.so
.1
```

![](VCS_VERDI_AI_assets/image-0128.png)

---

VCS 启动

◆ 创建一个简单的 Verilog 设计，文件名为 and12.v：

```
module

and12(
   input   a,   input   b,   output  z);   assign z = a&b ;endmodule
```

◆ 查看 g++/gcc 版本：

```
ll /usr/bin/g++
/usr/
bin/gcc
```

![](VCS_VERDI_AI_assets/image-0129.png)

◆ VCS 对应 g++/gcc 版本一般为 4.4，当 Linux 系统下 g++/gcc 版本与 VCS 不匹配时，会出现以下多个相似的错误：

![](VCS_VERDI_AI_assets/image-0130.png)

◆ Linux 系统安装 4.4 版本的 g++/gcc：

```
sudo

apt-get

install

gcc-4
.4

g
++
-4
.4
```

◆ 使用以下简单的 vcs 命令对单个文件 and12.v 进行编译：

```
vcs

-full64 \
-P ${Verdi_HOME}/share/PLI/VCS/LINUX64/novas.tab \${Verdi_HOME}/share/PLI/VCS/LINUX64/pli.a \-cpp /usr/bin/g++-4.4 -cc /usr/bin/gcc-4.4 \and12.v
```

◆ 编译结果如下，没有 Error，初步确认 VCS 安装正确。

![](VCS_VERDI_AI_assets/image-0131.png)

---

Verdi 启动

◆ 直接使用 verdi 命令，查看文件 and12.v 的 Verilog 代码：

```
verdi

and12
.v
 &
```

◆ Verdi 启动界面如下，初步确认 Verdi 安装正确。

![](VCS_VERDI_AI_assets/image-0132.png)

![](VCS_VERDI_AI_assets/image-0133.png)
