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
[10. Verdi 快速查看 RTL 和 ENV 中的数组，别再一格一格数了（实操篇）](#10-verdi-快速查看-rtl-和-env-中的数组别再一格一格数了实操篇)  
　　[10.1 写在最前](#101-写在最前)  
　　[10.2 进门三件事：编译、dump、开窗](#102-进门三件事编译dump开窗)  
　　[10.3 找到那个窗口：Tools → Memory/MDA](#103-找到那个窗口tools-memorymda)  
　　[10.4 弹出窗口后需要的三个步骤：加进来、跳变化、跟光标](#104-弹出窗口后需要的三个步骤加进来跳变化跟光标)  
　　[10.5 数据不用眼看：fsdbreport 报表](#105-数据不用眼看fsdbreport-报表)  
　　[10.6 验证环境侧：事务条，队列的波形替身](#106-验证环境侧事务条队列的波形替身)  
　　[10.7 翻车速查表](#107-翻车速查表)  
　　[10.8 写在最后](#108-写在最后)  
[11. Verdi 快速查看 RTL 和 ENV 中的数组，别再一格一格数了（方法篇）](#11-verdi-快速查看-rtl-和-env-中的数组别再一格一格数了方法篇)  
　　[11.1 写在最前](#111-写在最前)  
　　[11.2 波形里翻不到数组，先别怀疑工具](#112-波形里翻不到数组先别怀疑工具)  
　　[11.3 波形的正确打开方式：Memory/MDA 窗口](#113-波形的正确打开方式memorymda-窗口)  
　　[11.4 仿真别跑完：交互式看数组](#114-仿真别跑完交互式看数组)  
　　[11.5 验证环境里的数组：有些天生进不了波形](#115-验证环境里的数组有些天生进不了波形)  
　　[11.6 翻车速查表](#116-翻车速查表)  
　　[11.7 写在最后](#117-写在最后)  
[12. Verdi 看波形，窗口标题里的路径被 “...” 折叠了？一个勾选框搞定](#12-verdi-看波形窗口标题里的路径被-折叠了一个勾选框搞定)  
　　[12.1 我先走了三条弯路](#121-我先走了三条弯路)  
　　[12.2 真正的解法](#122-真正的解法)  
　　[12.3 两个配套动作，让它好用](#123-两个配套动作让它好用)  
　　[12.4 顺带两条通用经验](#124-顺带两条通用经验)  
　　[12.5 一句话总结](#125-一句话总结)  
[13. 验证环境的宏，在 Verdi 里现形](#13-验证环境的宏在-verdi-里现形)  
　　[13.1 写在最前](#131-写在最前)  
　　[13.2 `uvm\_info 展开后的真身](#132-uvm_info-展开后的真身)  
　　[13.3 UVM 库自带的版本宏](#133-uvm-库自带的版本宏)  
　　[13.4 +define+ 切 testbench 分支，怎么确认走对了哪条](#134-define-切-testbench-分支怎么确认走对了哪条)  
　　[13.5 模拟器宏：每家一个暗号](#135-模拟器宏每家一个暗号)  
　　[13.6 翻车速查表](#136-翻车速查表)  
　　[13.7 写在最后](#137-写在最后)  
[14. 用 Verdi 调试宏定义，真的不要太好用](#14-用-verdi-调试宏定义真的不要太好用)  
　　[14.1 写在最前](#141-写在最前)  
　　[14.2 宏的隐身术：波形里查不到的名字](#142-宏的隐身术波形里查不到的名字)  
　　[14.3 悬停与 Expand Macro：按一下 M 键，宏原地展开](#143-悬停与-expand-macro按一下-m-键宏原地展开)  
　　[14.4 Macro Utility：哪个分支真的编进了设计](#144-macro-utility哪个分支真的编进了设计)  
　　[14.5 +define 与 KDB：改了宏没生效，先想想快照](#145-define-与-kdb改了宏没生效先想想快照)  
　　[14.6 翻车速查表](#146-翻车速查表)  
　　[14.7 写在最后](#147-写在最后)  
[15. 没有验证环境，照样 Verdi 查看代码：一个 list 文件，让 Verdi 帮你看层次、查空驱空载](#15-没有验证环境照样-verdi-查看代码一个-list-文件让-verdi-帮你看层次查空驱空载)  
　　[15.1 验证方法学 · Verdi 静态检查篇](#151-验证方法学-verdi-静态检查篇)  
　　[15.2 写在最前](#152-写在最前)  
　　[15.3 先说场景：代码到了，环境没到](#153-先说场景代码到了环境没到)  
　　[15.4 list 文件：Verdi 的入场券](#154-list-文件verdi-的入场券)  
　　[15.5 nTrace 逛层次：像逛目录一样逛代码](#155-ntrace-逛层次像逛目录一样逛代码)  
　　[15.6 两种最便宜的错：空驱与空载](#156-两种最便宜的错空驱与空载)  
　　[15.7 Driver 和 Load：点两下就见分晓](#157-driver-和-load点两下就见分晓)  
　　[15.8 翻车速查表](#158-翻车速查表)  
　　[15.9 写在最后](#159-写在最后)  
[16. 两份波形差在哪：Verdi 多波形比对，从肉眼 diff 到一键扫全场](#16-两份波形差在哪verdi-多波形比对从肉眼-diff-到一键扫全场)  
　　[16.1 写在最前](#161-写在最前)  
　　[16.2 什么时候需要两份波形对打](#162-什么时候需要两份波形对打)  
　　[16.3 肉眼级：一个窗口装下两份波形](#163-肉眼级一个窗口装下两份波形)  
　　[16.4 信号级：Waveform Compare 让 Verdi 替你对](#164-信号级waveform-compare-让-verdi-替你对)  
　　[16.5 全场级：nCompare 几条命令一锅端](#165-全场级ncompare-几条命令一锅端)  
　　[16.6 多波形比对翻车现场速查](#166-多波形比对翻车现场速查)  
　　[16.7 写在最后](#167-写在最后)  
[17. 谁动了我的信号：波形上看不出的 force，Verdi 一眼看穿](#17-谁动了我的信号波形上看不出的-forceverdi-一眼看穿)  
　　[17.1 写在最前](#171-写在最前)  
　　[17.2 force 的隐身术：波形上分不清谁在驱动](#172-force-的隐身术波形上分不清谁在驱动)  
　　[17.3 一个仿真开关：+fsdb+force](#173-一个仿真开关fsdbforce)  
　　[17.4 Verdi 波形里的紫色暗号](#174-verdi-波形里的紫色暗号)  
　　[17.5 一条命令捞全场：fsdbreport -find\_forces](#175-一条命令捞全场fsdbreport-find_forces)  
　　[17.6 force debug 翻车现场速查](#176-force-debug-翻车现场速查)  
　　[17.7 写在最后](#177-写在最后)  
[18. Synopsys VCS编译选项总结](#18-synopsys-vcs编译选项总结)  
[19. VCS单步法和三步法详解](#19-vcs单步法和三步法详解)  
　　[19.1 三个阶段](#191-三个阶段)  
　　[19.2 单步法](#192-单步法)  
　　[19.3 三步法](#193-三步法)  
　　[19.4 命令、中间文件对照](#194-命令中间文件对照)  
　　[19.5 选项写在哪一步](#195-选项写在哪一步)  
　　[19.6 filelist、波形和仿真怎么跑](#196-filelist波形和仿真怎么跑)  
　　[19.7 什么时候用哪一种](#197-什么时候用哪一种)  
　　[19.8 总结](#198-总结)  
[20. Verdi Protocol Debug mode 协议调试模式，从开关到链路一次用透](#20-verdi-protocol-debug-mode-协议调试模式从开关到链路一次用透)  
　　[20.1 写在最前](#201-写在最前)  
　　[20.2 为什么需要 Protocol Debug Mode](#202-为什么需要-protocol-debug-mode)  
　　[20.3 开工前先把开关打对](#203-开工前先把开关打对)  
　　[20.4 打开协议调试模式](#204-打开协议调试模式)  
　　[20.5 在环境配置文件中找到开启VIP输出：master和slave的配置都要设enable\_xml\_gen=1。](#205-在环境配置文件中找到开启vip输出master和slave的配置都要设enable_xml_gen1)  
　　[20.6 事务视图怎么读](#206-事务视图怎么读)  
　　[20.7 联动 debug：从异常事务到 RTL](#207-联动-debug从异常事务到-rtl)  
　　[20.8 翻车现场速查表](#208-翻车现场速查表)  
　　[20.9 写在最后](#209-写在最后)  

<!-- toc-end -->

---

# 专栏 
## 使用 Verdi 的小技巧 | icsoc
> https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzAwMzQ5MTU5OQ==&action=getalbum&album_id=2308310280138899462&subscene=1&scenenote=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzAwMzQ5MTU5OQ%3D%3D%26mid%3D2649747911%26idx%3D1%26sn%3D1446223c9488ceed2d8cf5857d4dd3d6%26chksm%3D832103a7b4568ab15cb90bd7c69b63e467c3f4b7c8995b3668ba7ea1810018612f5b29fe9bcc%26cur_album_id%3D2308310280138899462%26scene%3D1%26subscene%3D10000%26sessionid%3D1780798063%26clicktime%3D1780800238%26enterid%3D1780800238%26ascene%3D56%26fasttmpl_type%3D0%26fasttmpl_fullversion%3D8289220-zh_CN-zip%26fasttmpl_flag%3D0%26realreporttime%3D1780800238718%26devicetype%3Dandroid-34%26version%3D280048a2%26nettype%3DWIFI%26abtest_cookie%3DAAACAA%253D%253D%26lang%3Dzh_CN%26countrycode%3DCN%26exportkey%3Dn_ChQIAhIQbgmxIEqvlYLsDjeALhxOwBLiAQIE97dBBAEAAAAAAJpxCvd4YLAAAAAOpnltbLcz9gKNyK89dVj0XN7JXiT3MsDgfvF4v6vtlOXESF5UGK0bd3uCtcXwfL55b9zMFrXfiAn1H10O5qlCKk8ErVu5QYFxaY8ncqBXcx%252B3%252Byh7oLiN28CmYG27UkvzmqFCYJuOZCFpOAQukWIBCBH7JQGzg74jQclVI2o3YFIoRbajsfov2BhnlY%252BP4sL1kcTDCp6nv9EHWM7GNzVwxF4e4mMLVJtknY6tXM8Yp2b9KF460s6MKHMEy7kr%252BfifNxR%252BpT8Q4OrYjpQ%253D%26pass_ticket%3DONfRcj4gWs3kBRKWoaZWVb9aUcgR5U0n4X3l8c%252FIwVq2eB0UUXK6kLxL6xqHzHU4%26wx_header%3D3&nolastread=1#wechat_redirect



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

---

# 10. Verdi 快速查看 RTL 和 ENV 中的数组，别再一格一格数了（实操篇）

> 来源：https://mp.weixin.qq.com/s/RmCa9qMt5Zym85xKmkWJHg
> 作者：芯中的视界
> update 2026/11/29 10 : 52
> **已截图**

![](VCS_VERDI_AI_assets/image-0134.jpg)

[验证环境里的数组，别再一种用到底](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483824&idx=1&sn=bf1d71c28c2fa46a3ec384debd5429a8&scene=21#wechat_redirect)

[Verdi 快速查看 RTL 和 ENV 中的数组，别再一格一格数了（方法篇）](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483847&idx=1&sn=217576afbba207652b88c74717a91917&scene=21#wechat_redirect)

> 上一篇把「数组要怎么才能被看见」的几条路各点了一遍；这一篇是操作手册，每一步都写得可以照着敲——照着敲一遍，Verdi 看数组就从「现场翻菜单」变成肌肉记忆。

## 10.1 写在最前

先接上一篇。《Verdi 快速查看 RTL 和 ENV 里的数组，别再一格一格数了（方法篇）》回答的是「路有几条」；这一篇回答「Verdi 这条路怎么走到头」。

我的观点：工具的价值在肌肉记忆，不在知识点。

范围先划清：这一篇的主角是 RTL 和 验证环境侧的定形数组——memory、多维数组（MDA）。队列、动态数组这些运行时容器，上一篇已经说过它们天生进不了波形，这篇不重复；只在最后给一个 Verdi 侧的补偿视角，把验证环境的数据也接上。

## 10.2 进门三件事：编译、dump、开窗

Memory/MDA 窗口搜不到数组，九成的案子都翻在进门这三件事上。按顺序办：

事一：编译开关。VCS 编译时要加上 -debug\_pp ；录 MDA 还需要 +memcbk——这条是官方文档写明的配套开关 [1]。编译开关没开，后面 dump 选项加得再全也是白搭。

事二：dump 语句。两条路线按需选。

全家桶路线：$fsdbDumpvars(0, "top\_tb", "+all")，memory、MDA、struct 一把全录。

定点路线：只想录一个数组，用 $fsdbDumpMDA(depth, instance)——比如 $fsdbDumpMDA(1, dut.i\_pram)，只录这一个实例的二维数组值。

```
// 全家桶：memory、MDA、struct 一把全录
initial begin  $fsdbDumpfile("sim.fsdb");  $fsdbDumpvars(0, tb_top, "+all");end// 定点：只录这一个数组，别的不陪跑initial begin  $fsdbDumpMDA(1, dut.i_pram);end
```

事三：开窗。仿真跑完，verdi -ssf sim.fsdb 直接上手。顺带一句老规矩：MDA 只有 FSDB 支持，VCD 不支持 [2]——上一篇有说过。

## 10.3 找到那个窗口：Tools → Memory/MDA

1、dump 办齐了，拉下数组相关信号，nWave 里看到的还是那根总线——正常，数组内容的家不在这。如下图所示：

![](VCS_VERDI_AI_assets/image-0135.png)

2、nWave 菜单栏 → Tools → Memory/MDA。注意它的归属——这个窗口是 nWave 的配套，不是独立工具；它跟着波形会话走，重跑仿真后的刷新逻辑也归 nWave 一套管。

![](VCS_VERDI_AI_assets/image-0136.png)

![](VCS_VERDI_AI_assets/image-0137.png)

为什么藏这么深？我的理解：它的默认场景本来就小众——大多数 debug 看单信号就够，数组的快照视图是给「内容型数据」准备的侧厅。用得少，所以不占主界面。

![](VCS_VERDI_AI_assets/image-0138.jpg)

那个窗口藏在 nWave 的 Tools 菜单里

## 10.4 弹出窗口后需要的三个步骤：加进来、跳变化、跟光标

窗口开了是张空表。三招把它用起来，才是王道：

第一招：信号图标，把数组加进来。

1. 打开之后先点窗口里的信号图标：

![](VCS_VERDI_AI_assets/image-0139.png)

2. 从层次树里把 memory 捞进来，内容按地址一行一行展开。两个通用快捷键：源码里选中信号按 Ctrl+W 直接拉进波形；波形里按 G 就是 get signal。

![](VCS_VERDI_AI_assets/image-0140.png)

3. 加完数组信号，如下图所示：

![](VCS_VERDI_AI_assets/image-0141.png)

第二招：Display Range 箭头，跳到上/下一处变化。点 Display Range 左边的两个箭头，一键落到上一处或下一处 memory 值变化的地方 。箭头按两下，直接到改写现场。

![](VCS_VERDI_AI_assets/image-0142.png)

第三招：Sync Cursor Time，窗口跟着光标走。Time 菜单里勾上 Sync Cursor Time，窗口就同步显示 nWave 光标所指时刻的数据。勾上之后，光标停在哪个时刻，窗口里就是哪个时刻的数组快照——左边波形看时序，右边窗口看数组内容，两个视图对同一根时间轴说话。

1、点击 Time --> Sync Cursor Time

![](VCS_VERDI_AI_assets/image-0143.png)

2、 0ns 时数组状态：

![](VCS_VERDI_AI_assets/image-0144.png)

3、nwave 中光标变化后，数组状态：

![](VCS_VERDI_AI_assets/image-0145.png)

再送一个小招：波形里双击 struct 可以原地展开——packed struct 也是定形数组的一家子，成员一个个看，不用整根总线一起扛。

## 10.5 数据不用眼看：fsdbreport 报表

窗口虽好，有两类活它干不了。一是量太大——几千行地址、几十万次变化的深 buffer，窗口翻页翻到眼花；二是要进脚本——回归完了想拿数组数据做比对，鼠标点出来的值进不了 pipeline。这时候把数据从 Verdi 里请出来，用报表。

fsdbreport 就是干这个的：「使用 fsdbreport 成功之后会生成一个 report.txt 文件，里面记录了目标信号的所有值」。它不打开 Verdi、不加载波形，一条命令把值随时间的变化史落成文本 ：

```
# 时间窗内，目标信号的所有值
fsdbreport sim.fsdb -s /system/addr -bt 1000ps -et 2000ps# 总线只看切片fsdbreport sim.fsdb -s "/system/addr[7:4]"# 条件采样：只在 clock 为高时记账fsdbreport sim.fsdb -strobe "/system/clock==1" -s /system/data
```

报表拿到手，diff、grep、喂给 python 随意——回归环境里批量核对数组内容，比人肉点窗口快一个量级，还不容易错。

窗口和报表之外，还有一条懒人路：nTrace 里查看 mem 数据，把 MEM 信号拖至窗口，即可打开。

![](VCS_VERDI_AI_assets/image-0146.png)

![](VCS_VERDI_AI_assets/image-0147.jpg)

单个地址的变化史：拖进窗口就能看

## 10.6 验证环境侧：事务条，队列的波形替身

[验证环境里的队列，别只会 push 和 pop](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483794&idx=1&sn=0f992b21fb8a68cf0b1fd0a13db2e8ba&scene=21#wechat_redirect)

队列篇说过：scoreboard 的期望值队列天生进不了波形，dump 选项表里没有它们的名字。但 Verdi 给验证环境留了一条专用通道——事务条（transaction bar）。

原理一句话：事务在跑的过程中被录进 FSDB，nWave 里就以彩色横条的形式显示在原始信号波形的上方——什么时刻发生了什么事务，点开横条，面板里字段值全有（addr、data、strb、resp……）。这里只强调它的数据视角：队列里排队等对账的那些事务对象，波形看不见，事务条看得见——事务条就是队列在波形世界的替身。

```
// env/test 里：全组件打开记录
uvm_config_db#(uvm_object_wrapper)::set(  this, "*", "recording_detail", UVM_FULL);// tb_top 里：照常 dump，事务条自动出现在 nWave$fsdbDumpfile("sim.fsdb");$fsdbDumpvars(0, tb_top);$fsdbDumpon;
```

还有一条格式底线：UVM 事务数据只有 FSDB 支持，VCD 不支持 [1]——事务条刚需的团队，波形格式从第一天就别选错。

## 10.7 翻车速查表

| 现象 | 第一怀疑 | 怎么修 |
| --- | --- | --- |
| Memory/MDA 窗口搜不到数组 | dump 没带 +all，或编译没开 +memcbk / -debug\_pp | 查 dump 语句和 vcs 命令行 |
| FSDB 疯长，其实只想看一个数组 | 全家桶把不相干的都录了 | 换 $fsdbDumpMDA(1, 实例路径) 定点录 |
| 几百行地址里找哪行被改写 | 还在肉眼翻 | Display Range 箭头跳上/下一处变化 |
| 窗口内容不跟波形光标走 | 没开同步 | Time → 勾上 Sync Cursor Time |
| 重跑仿真后，Verdi 里的信号布局全没了 | 关掉重开，白费一次布局 | File → Reload FSDB，组、进制、颜色、marker 全保留 |
| 事务条一条都不出现 | recording\_detail 没设 UVM\_FULL | env 里 set 到 "\*"，dump 别关 [1] |

## 10.8 写在最后

这一篇把 Verdi 看数组的操作顺序梳理清楚：

进门三件事——编译开关、dump 选项、verdi -ssf；

窗口三招——加进来、跳变化、跟光标；

数据量大了——走 fsdbreport 报表；

验证环境的事务流——交给事务条。

照着敲一遍，下次 debug 不用再一行一行看了。

参考： [1] Synopsys Verdi Guide（EcrioniX）

---

# 11. Verdi 快速查看 RTL 和 ENV 中的数组，别再一格一格数了（方法篇）

> 来源：https://mp.weixin.qq.com/s/g0aN65IbVVDA0dWUTfZ1qA
> 作者：芯中的视界
> update 2026/11/29 10 : 53
> **已截图**

![](VCS_VERDI_AI_assets/image-0148.jpg)

[验证环境里的数组，别再一种用到底](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483824&idx=1&sn=bf1d71c28c2fa46a3ec384debd5429a8&scene=21#wechat_redirect)

[验证环境里的队列，别只会 push 和 pop](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483794&idx=1&sn=0f992b21fb8a68cf0b1fd0a13db2e8ba&scene=21#wechat_redirect)

[验证环境的宏，在 Verdi 里现形](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483816&idx=1&sn=2522d09ffa6a1da429081ee99c7d7cb2&scene=21#wechat_redirect)

> 看单个信号，波形是万能的；看数组，很多人就只会打印了。RTL 里的 memory 在 nWave 里只剩一根总线，验证环境里的期望值队列更是连波形都进不去。其实工具给数组留了一整套专用通道——dump 选项、专用窗口、交互式查看，一路都有安排，只是开关默认没开、菜单藏在深处。这一篇把 RTL 侧和验证环境侧的数组查看一次说全，顺带告诉你哪些数组天生看不见，趁早死心。

## 11.1 写在最前

芯片里的数据很少以单比特形态活着：寄存器堆、深 buffer、参考模型、scoreboard 的对账表——全是数组。数组看不清，等于拿着手电筒进仓库，只照得亮门口一格。

看数组翻车，九成不是 Verdi 不行，而是三个环节各有一道门没推开：dump 没带它、窗口没开对、类型天生进不了波形。这一篇按这个顺序排查，四条路走完，数组在你的环境里就没有黑箱了。

## 11.2 波形里翻不到数组，先别怀疑工具

第一道门在 dump。$fsdbDumpvars 默认不录数组和存储器——只录普通的 wire 和 reg。想让 memory、多维数组（MDA）进 FSDB，dump 时得加 +all 或 +mda：

```
initial begin
  $fsdbDumpfile("sim.fsdb");  $fsdbDumpvars(0, tb_top, "+all", "+mda");end
```

tcl 脚本里写 fsdbDumpvars 0 "top\_tb" "+all" 也一样，只是少了分号。选项展开讲三条：

"+all" 是全家桶：memory、MDA、packed array、struct、union、packed structure 一把全带，单独的 "+mda"、"+struct" 都被它覆盖。只想录 packed 维度可以省空间用 "+mda+packedOnly"，代价是 unpacked 索引进不来——后面查数组的某一行就查不成了。

编译侧有配套开关：VCS 用户录 MDA 时可能需要编译选项 +memcbk，官方文档写明了这一条。dump 选项加得再全，编译开关没开，照样录不进去。

格式认准 FSDB：多维数组只有 FSDB 支持，VCD 不支持 [1]。拿着 VCD 想看数组，方向从根上就错了。

![](VCS_VERDI_AI_assets/image-0149.jpg)

数组想进 FSDB，先领进门证

## 11.3 波形的正确打开方式：Memory/MDA 窗口

dump 带上了数组，nWave 里还是只看到一根总线？正常——数组内容的家不在这。Verdi 为数组开了专用窗口：nWave 菜单 Tools → Memory/MDA 。

用法三步，都是这个窗口的精髓：

第一步，Get Signals 把数组加进窗口。打开窗口后先点信号图标，把要看的 memory 从层次树里捞进来，内容按地址一行一行展开，哪行是啥一目了然。

第二步，用 Display Range 左边的两个箭头。它们一键跳到上一处 / 下一处数组值变化的地方——几百行的寄存器堆被改写了哪行，箭头按两下就到位，比在波形里肉眼翻高效一个量级。

第三步，Time 菜单里勾上 Sync Cursor Time。勾上之后窗口跟着 nWave 的光标走：光标停在哪个时刻，窗口里显示的就是那个时刻的数组快照。看波形猜写入时序，和看数组确认写入内容，从此在两个窗口里同步进行。

![](VCS_VERDI_AI_assets/image-0150.jpg)

Memory/MDA 窗口：光标走到哪，数组看到哪

## 11.4 仿真别跑完：交互式看数组

有些问题等不到仿真结束：初始化灌进寄存器堆的值对不对，跑一半就想确认。这时候别盯着 FSDB，用交互式仿真，DVE 和 Verdi 都支持。

Verdi 的路子有个坑：同样在源码里选中数组，右键 Debug Memory → Show Memory Contents，确认几步弹窗后 memory 窗口出来。坑在于交互式里 run 一段时间后，窗口不会自动刷新——得按原步骤重新加载一次，才能看到新值。

![](VCS_VERDI_AI_assets/image-0151.jpg)

交互式：仿真没跑完，数组先看为敬

## 11.5 验证环境里的数组：有些天生进不了波形

UVM 环境里数组用得更凶：reference model 的期望值、scoreboard 的对账队列、一批 cfg 配置。

这一侧先泼冷水：dump 选项表承诺的是 memory、MDA、packed array、struct、union——全是编译期就定形的东西。队列、动态数组这类运行时才长出来的容器，选项表里根本没有它们的名字；与其赌工具的隐藏行为，不如直接换路。

两条路按伤害排序：

第一路，交互式。Verdi 的 testbench debug 本来就是为 SVTB/UVM 准备的：完整源码支持，能逐步执行复杂的 testbench 代码，配合交互式仿真控制分析类成员 [2]。断点停在出错那一刻，展开对象看数组成员，比翻 log 快。

第二路，打印兜底。`uvm\_info 加 foreach 循环，或者用 UVM printer 把整个对象 sprint 出来。上一篇刚讲过 `uvm\_info 展开后的真身——消息丢失先查实参位，这里正是它的用武之地。

还有一个真正的盲区要记牢：稀疏数组，比如 reg [7:0] memory [bit[63:0]] 这种关联数组写法——工具明确不支持查看，DVE 和 Verdi 的交互式都看不了。这种别较劲，直接回到打印。

![](VCS_VERDI_AI_assets/image-0152.jpg)

稀疏数组：工具留的盲区，打印兜底

## 11.6 翻车速查表

| 现象 | 第一怀疑 | 怎么确认 |
| --- | --- | --- |
| Memory/MDA 窗口里搜不到数组 | dump 没带 +mda/+all，或编译没开 +memcbk | 查 tb 里的 $fsdbDumpvars 选项和 vcs 命令行 |
| nWave 里数组只剩一根总线 | 没打开专用窗口 | Tools → Memory/MDA，Get Signals 加进来 |
| 几百行地址里找哪行被改写 | 在肉眼看 | Display Range 箭头跳上/下一处变化 |
| 窗口内容不跟波形光标走 | 没开同步 | Time → 勾上 Sync Cursor Time |
| 交互式里 memory 值不更新 | Verdi 窗口不自动刷新 | 重新 Show Memory Contents 加载一次 |
| 关联数组/队列怎么都看不到 | 天生进不了波形 | 回到打印：`uvm\_info + foreach |

## 11.7 写在最后

数组是验证工程师每天的对手：寄存器堆、cache、流水 buffer、参考模型，全是它。看不清数组就 debug，等于仓库摸黑。

四条路排个优先级：能后仿就后仿——dump 选项加对，Memory/MDA 窗口用熟；跑一半要确认就交互式；动态容器老老实实打印；稀疏数组直接死心。

下一篇出完整 Verdi 查看数组使用的示例！

参考：

[1] Synopsys Verdi Guide（EcrioniX）

[2] Verdi 自动化调试系统（Synopsys 官网）

---

# 12. Verdi 看波形，窗口标题里的路径被 “...” 折叠了？一个勾选框搞定

> 来源：https://mp.weixin.qq.com/s/M8klnthkuCo6A4SCuyDQ7w
> 作者：芯片设计验证
> update 2026/11/29 10 : 54
> **已截图**

做仿真回归时，经常要同时开好几个 nWave 窗口，对照不同 case 的波形。Verdi 会在窗口标题里显示当前加载的文件路径，但只要目录层级一深，中间就会被折叠成一串省略号：

```
/project/..。/a_test/verilog.vf
```

中间被吃掉的很多时候是关键信息；只剩末尾一截，基本等于没显示。

## 12.1 我先走了三条弯路

**第一条：以为它是信号层次路径。**

去按 `H`（View → Hierarchical Name）。结果发现那是管左侧信号名列表的——把 `cnt` 变成 `top.u_dut.u_cnt.cnt` 那种完整层次名，对标题栏毫无作用。这是 Verdi 里两个最容易混淆的“路径”：**信号层次路径**归 H 键管，**文件路径**归标题栏管，是两回事。

**第二条：以为是窗口不够宽。**

Undock、最大化、拉宽，省略号纹丝不动。因为它压根不是“显示不下”，是 Verdi **主动截断**的。

**第三条：上网搜答案，差点掉坑。**

搜到一篇看起来很专业的回答：去 Preferences → General → Window Title 改显示格式，还给出了一个可以写进 `novas.rc` 的配置键。写得有模有样，差点照改——后来确认这是 AI 生成的内容，那个配置键查无出处，纯编造。往 rc 文件里手写来路不明的键，轻则不生效，重则配置损坏。

## 12.2 真正的解法

`Tools → Preferences`，顶部搜索框输入 `title`，找到这一项：

> **Truncate File Path in Window Title**（位于 Docking and Framework → Miscellaneous 下）

**取消勾选**，标题立刻恢复完整路径。

这个选项名本身就把话说透了：File Path 被 **Truncate** 了——是 Verdi 的一个主动行为，所以才有开关可关。

## 12.3 两个配套动作，让它好用

**1. 持久化，别换个目录就丢。**

这个勾选状态会随设置写进运行目录下的 `novas.rc` （对应code: truncateFilePathInTitleBar = FALSE）。

Verdi 按下面的优先级读配置：

```
-rcFile 启动参数 > $NOVAS_RC > ./novas.rc > ~/novas.rc > $VERDI_HOME/etc/novas.rc
```

固化成全局默认：

```
cp ./novas.rc ~/novas.rc
export NOVAS_RC=~/novas.rc      # csh: setenv NOVAS_RC ~/novas.rc
```

**2. 完整路径太长，多窗口会互相挤。**

取消截断后，路径深的 case 标题非常长，开三四个窗口时标题栏反而更难认。两个解法：

```
# 给标题加个短前缀，一眼认出 case
verdi -f ./verilog.vf -ssf ./wave.fsdb -preTitle "a_test" &
```

或者用 `Windows → Dock to New Container` 给每个容器命名，按 case 分组管理窗口。

治本的办法是别让路径那么长：用相对路径或软链接打开波形和文件列表，标题自然清爽。

## 12.4 顺带两条通用经验

**Preferences 顶部有搜索框。** 找开关别在左侧树里一层层翻，直接搜 `title`、`path`、`font` 这类关键词，一秒定位。这次就是靠它找到的。

**别信“看起来很专业”的搜索结果。** 那篇让改 rc 的答案是 AI 编的，格式越像教程越要留个心眼——动手改配置文件之前，先验证键名是否真的存在于官方文档。

---

## 12.5 一句话总结

> **Tools → Preferences → 搜 `title` → 取消勾选 `Truncate File Path in Window Title`。**

标题完整路径，从此告别 `...`。

---

# 13. 验证环境的宏，在 Verdi 里现形

> 来源：https://mp.weixin.qq.com/s/k9Opj1yNXmCj0xhV3396mQ
> 作者：芯中的视界
> update 2026/11/29 11 : 01
> **已截图**

![](VCS_VERDI_AI_assets/image-0153.png)

[用 Verdi 调试宏定义，真的不要太好用](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483784&idx=1&sn=0c2c3307eae8ed78a00245ffc5104b42&scene=21#wechat_redirect)

> 上一篇写了 RTL 侧的宏：波形里只有 32 没有 WIDTH，用 Expand Macro 原地展开就能看清真身。这次换个角度——验证环境（testbench/UVM）里宏用得比 RTL 还凶，`uvm\_info 一天写几百遍，UVM 库自己就是宏堆出来的。宏看着顺手，出事的时候也一样不讲道理：消息莫名不打印、版本分支走错、+define+ 设了没生效。这一篇，把验证环境侧的宏放进 Verdi 里，让它现出原形。

## 13.1 写在最前

`define 是预处理阶段的一刀文本替换，展开完就消失，编译过的代码里不再有宏的名字。上一篇说过 KDB 不存宏，改宏必重编。所以观察宏最好的姿势不是脑补，是打开预处理之后的代码。

验证环境侧的宏有个特点：大部分不是你写的，是UVM库写的。你写 `uvm\_info、`uvm\_error 用得飞起，展开后长什么样，多数人没看过。真到消息丢失、行为诡异的时候，脑子里全是浆糊。

这一篇用三个真实问题串起来：`uvm\_info 展开后的真身、UVM 库自带的版本宏、+define+ 切分支怎么确认走对了。看的是 UVM 2020-3.2 的库源码（accellera 官方仓库）[1]，Verdi 操作沿用上一篇那套：选中代码，M 键展开，不再重复讲。

## 13.2 `uvm\_info 展开后的真身

先写一句日常的：

```
// 现在要打印这条消息
`uvm_info("CMD_SEQ", "sending cfg write", UVM_HIGH)
```

仿真跑完，这条消息死活不出来。第一反应是 verbosity 不够——对了一半。M 键展开，看到真身：

```
// `uvm_info 的定义（uvm_message_defines.svh，节选）
`define uvm_info(ID, MSG, VERBOSITY) \   begin \     if (uvm_report_enabled(VERBOSITY, UVM_INFO, (ID))) \       uvm_report_info((ID), (MSG), (VERBOSITY), \                       uvm_file(), uvm_line(), "", 1); \   end
```

注意几个细节。`uvm\_info(ID, MSG, UVM\_HIGH) 三个参数没有"宏参数自动绑定"这种东西——展开就是逐个替换。ID、MSG、VERBOSITY 原样填进 uvm\_report\_info 的对应实参位。这就是为什么宏用错了编译器只会报一个很陌生的错：报错位置在展开后的 uvm\_report\_info，不在你写的 `uvm\_info。

uvm\_report\_info 还多带了几个实参：uvm\_file()、uvm\_line()。这两个也是宏，展开成 `\_\_FILE\_\_ 和 `\_\_LINE\_\_ [1]。所以每条 report 都自带出处，Verdi 里点开消息能看到 file/line；如果你从单测环境里"include"进来的文件路径乱了，line number 指错地方，多半是 include 路径在作怪。

再看那句 if：`uvm\_info 的开销在报告对象这一层统一处理——verbosity 过滤、action 过滤都在 uvm\_report\_enabled 里完成 [1]。一句话总结展开后的形状：一个 begin 块，包着一个带判断的报告调用。M 键展开一次，看一眼 uvm\_report\_enabled 的实参位，ID 和 verbosity 有没有写反，一目了然。

最经典的翻车：`uvm\_info 的第二、三个实参写反。宏按文本替换填坑，ID 位塞进了消息字符串，编译能过（或者报个莫名其妙的类型错）。展开一看实参位，坑里埋的是什么清清楚楚。

## 13.3 UVM 库自带的版本宏

第二个问题：跨项目、跨年代的环境。同事拷来一个老 VIP，注释写着"UVM 1.1 时代"。

UVM 库的 src 目录下，uvm\_version.svh 有宏的身影：

```
`define UVM_VERSION_STRING "UVM 2020.3.2"
`define UVM_MAJOR_REV 2020`define UVM_MINOR_REV 3// 你也可以在源码里看到完整版本号：// `UVM_VERSION_STRING 是一个字符串
```

还有三个更常见的，用来隔离老代码：

```
`ifdef UVM_POST_VERSION_1_2
  // 新代码路径：1800.2 时代的写法`else  // UVM 1.2 时代的写法`endif
```

这类宏（UVM\_POST\_VERSION\_1\_1、UVM\_POST\_VERSION\_1\_2）在 UVM 2020 库里默认已定义 [1]。也就是说，老 VIP 里"为兼容 UVM 1.2 而写的代码，在 2020 库里默认被排掉，走的是 1800.2 新分支。行为对不对另说，你至少得知道当前库把哪些分支关掉了。

![](VCS_VERDI_AI_assets/image-0154.png)

![](VCS_VERDI_AI_assets/image-0155.png)

上述示例所使用的较新版本：UVM-1.2

只需在 Verdi 里确认两步：

- nSchema/nEditor 打开 uvm\_version.svh(也可以在Verdi中直接搜索)，M 键看这几个宏的展开；
- 再用 Macro Utility 跑一个报告（上一篇讲过的三个 log 工具），active 宏清单里直接搜 UVM\_POST\_VERSION——搜到了就是定义了，没搜到就是没定义。
- ![](VCS_VERDI_AI_assets/image-0156.png)
- ![](VCS_VERDI_AI_assets/image-0157.png)

翻车点就在这：你嘴上说的"我们用 UVM 1.2"和编译时实际 `include 进来的库，未必是同一个库。

## 13.4 +define+ 切 testbench 分支，怎么确认走对了哪条

第三个问题最常见。testbench 里用宏切分支：

```
// 长测分支
`ifdef LONG_TEST  // 发 4000 笔交易，封 24 小时`else  // 冒烟：发 10 笔就收工`endif
```

makefile/vcs 命令行上：vcs ... +define+LONG\_TEST。跑出来的 log 看着像长测，又不太像。宏分支这东西，走错不报错，只是悄悄走了另一条。

上一篇的结论直接搬过来用，这里给完整闭环：

第一步，命令行确认：vcs.log 里搜 +define+。

第二步，代码里确认：打开写 `ifdef 的那个文件，找到这一行，Ctrl+D 看它上下有没有 `else；

第三步，M 键展开 LONG\_TEST 附近那段代码——展开出来的内容如果包含 `else 分支的代码，说明 LONG\_TEST 没定义；展开出来是长测代码，才是真走了长测。

第四步，KDB 一致性：fsdb 是用这份编译产物录的，KDB 也是；如果改了 +define+ 没重新编译，fsdb 和 KDB 描述的就是两个世界，看到的层次、信号，全是旧世界的。

还有一个隐藏坑：UVM 库自身的默认配置也是用宏分割的。uvm\_macros.svh 里有一批 `ifndef 包着的配置宏（UVM\_MAX\_STREAMBITS 默认 4096、UVM\_DEFAULT\_TIMEOUT 默认 9200s 等），+define+ 可以在命令行上覆盖它们 [1]。覆盖生效与否，同样用第三步的展开法确认——默认值这个概念在宏的世界里不存在，只存在"这条编译命令上有没有 +define+"。

![](VCS_VERDI_AI_assets/image-0158.png)

![](VCS_VERDI_AI_assets/image-0159.png)

![](VCS_VERDI_AI_assets/image-0160.png)

## 13.5 模拟器宏：每家一个暗号

最后一个冷知识，看库源码 uvm\_macros.svh 时常撞见(用过S家VIP也会经常撞见)：

```
// Questa 的暗号
`ifdef MTI  // Questa 专属的路径`endif// VCS 的暗号`ifdef VCS  // VCS 专属的路径`endif
```

UVM 是通用库，三家模拟器各有暗号宏（MTI、VCS、INCA 等），UVM 靠这些宏在不同工具下编译出不同的内部实现。这些宏由模拟器编译时自动定义，不用你写 +define+。排查 UVM 库在不同模拟器下行为不一致的 bug 时，先 Macro Utility 搜一遍：哪些工具暗号是 active，库里对应的那段实现是不是你正在看的这段。

![](VCS_VERDI_AI_assets/image-0161.png)

![](VCS_VERDI_AI_assets/image-0162.png)

## 13.6 翻车速查表

| 现象 | 第一怀疑 | 在 Verdi 里怎么确认 |
| --- | --- | --- |
| `uvm\_info 消息不打印 | ID/MSG/verbosity 实参位写反 | M 键展开，看 uvm\_report\_enabled 实参位 |
| 老 VIP 行为和文档对不上 | 版本分支宏（UVM\_POST\_VERSION\_1\_2）关掉了老代码 | Macro Utility 报告里搜 UVM\_POST\_VERSION，展开看走哪支 |
| 长测分支跑了 10 笔就收工 | +define+ 没写进编译命令 | vcs.log 搜 +define+，展开 LONG\_TEST 处代码看真假 |
| UVM 默认超时不是 9200s | UVM\_DEFAULT\_TIMEOUT 被命令行 +define+ 覆盖 | 展开库源码里的默认值，对比编译命令 |
| 同环境不同模拟器行为不一致 | MTI/VCS/INCA 各编出不同实现 | Macro Utility 搜工具暗号宏，看走了哪段实现 |

## 13.7 写在最后

验证环境的宏和 RTL 的宏是同一个东西，但藏得更深：

一半是你写的，

一半是 UVM 库自带的，

还有一半是模拟器偷偷定义的。

三层混在一起，靠记忆猜永远猜不全。

参考：

[1] uvm-core 官方库源码 uvm\_message\_defines.svh / uvm\_version.svh / uvm\_macros.svh（accellera-official/uvm-core）

[2] 上一篇《用 Verdi 调试宏定义，真的不要太好用》

[3] Verification Academy UVM 1.2 版本资料

---

# 14. 用 Verdi 调试宏定义，真的不要太好用

> 来源：https://mp.weixin.qq.com/s/qoJm7lwROQXiWiHs9FhExA
> 作者：芯中的视界
> update 2026/11/29 11 : 10
> **已截图**

![](VCS_VERDI_AI_assets/image-0175.jpg)

[没有验证环境，照样 Verdi 查看代码：一个 list 文件，让 Verdi 帮你看层次、查空驱空载](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483771&idx=1&sn=81cbc3277885f362e76aa2a28e135040&scene=21#wechat_redirect)

> 上一篇聊了验证环境还没搭好时，怎么用一份 list 文件让 Verdi 先看层次、查空驱空载。这一篇回到更日常的场景：RTL 里满天飞的 `define 宏。波形里查不到、lint 报错指向展开后的代码、条件编译分支傻傻分不清——这些让人头大的时刻，Verdi 其实备了一整套专门的姿势。

## 14.1 写在最前

宏在 RTL 工程里的地位很微妙：人人都在用，却很少有人把它当成 debug 对象。参数宏 `define、条件编译 `ifdef、编译开关 +define+，三种形态搅在一起，出了问题第一反应大多是 grep——找到定义，人肉展开，逐层比对。

这套手工流程，在嵌套宏和几十个分支面前很快就会失控。这篇把 Verdi 里跟宏相关的四件事摆开：宏内容怎么看、宏怎么原地展开、哪些条件编译分支真的编进了设计、以及为什么改了宏 Verdi 里却没变化。每件都有现成入口，按几下键盘的事。

## 14.2 宏的隐身术：波形里查不到的名字

宏是预处理指令，文本替换发生在编译最前面的一步。仿真数据库里躺着的，是替换之后的结果——代码写的是 assign a = `WIDTH + 1，波形里能看到的只有 32 + 1。想在波形窗口里搜宏名？永远搜不到。

```
`define WIDTH 32
assign a = `WIDTH + 1;   // 预处理之后，只剩 32，没有 WIDTH`ifdef FPGA_PROT  assign clk = clk_pll;  // 分支一：真的编进去了吗？`else  assign clk = clk_rtl;  // 分支二：可能根本没编进来`endif
```

麻烦不止波形一处。lint 的报错常落在展开之后的位置，提示语里补一句 expanded from macro，你得自己反查回源码；条件编译更隐蔽——没编进去的分支，在源码里看着和编进去的没有任何区别。肉眼分辨，全靠脑补。

![](VCS_VERDI_AI_assets/image-0176.jpg)

## 14.3 悬停与 Expand Macro：按一下 M 键，宏原地展开

最简单的姿势是把光标悬停在源码里的宏名上，Verdi 直接给出这个宏的定义内容。

更进一步，选中宏，Source 菜单里点 Expand Macro——或者直接按M 键，宏在源码里原地展开；再按一下收起。嵌套宏一层套一层的，用展开标记旁的 +/- 逐层收放，展开到哪一层、收回到哪一层，自己说了算。

展开出来的代码带着标注，顺着它 trace 信号、下钻层次都不受影响。还有一个容易被忽略的入口：View→Macro Folder，能把当前文件乃至整个设计里所有用到的宏列成一张清单——几百个文件的设计里宏到底有多少、谁在用谁，一眼摊开。

![](VCS_VERDI_AI_assets/image-0177.jpg)

## 14.4 Macro Utility：哪个分支真的编进了设计

条件编译是另一个重灾区。`ifdef 层层嵌套，再加上命令行传进来的 +define+，光是"这行代码到底编没编进去"就够肉眼对半天。

Verdi 的 Macro Utility 就是干这个的：Tools→vc apps→Utility 里打开 macro utility，三个报告工具，各自生成一份 log，把宏的使用情况、每个条件编译分支的 active / inactive 状态直接列出来。哪条路真编进了设计、哪条路只是躺在源码里，log 里一眼分明。

![](VCS_VERDI_AI_assets/image-0178.png)

![](VCS_VERDI_AI_assets/image-0179.png)

参考图片

![](VCS_VERDI_AI_assets/image-0180.jpg)

## 14.5 +define 与 KDB：改了宏没生效，先想想快照

最后一个问题最劝退：明明改了宏定义，或者加了一个 +define+，Verdi 里却纹丝不动。

原因不玄：Verdi 浏览的 KDB 是预处理之后的快照，宏在 KDB 生成那一刻就已经全部展开——KDB 里根本不存宏。所以任何 `define 的修改、任何 +define+ 的增减，都必须重新编译 KDB，再用 verdi -kdb 打开，才会生效。

```
#宏、+define+ 有改动：先重编 KDB
vcs -kdb -f flist.f +define+SIM_FAST# 再用新 KDB 打开 Verdiverdi -kdb &
```

跨个领域对照：C 那边用 gdb 调宏，也要 gcc -g3 把宏信息额外存进调试库，才有 macro expand 可用。一个道理：宏不进数据库，工具就都抓瞎。

## 14.6 翻车速查表

| 症状 | 解法 |
| --- | --- |
| 想知道宏展开成什么，在脑内人肉对 | 选中宏按 M 键原地展开，+/- 逐层收放 |
| 设计里有哪些宏、谁在用，心里没数 | View→Macro Folder，当前文件或整个设计一张清单 |
| `ifdef 分支多，分不清哪段编进去了 | Macro Utility 报告 active / inactive，log 一眼分明 |
| 改了 `define / +define+，Verdi 没变化 | KDB 不含宏，重编 KDB 再 verdi -kdb |
| 仿真和 Verdi 看到的行为对不上 | KDB 快照与编译选项不同步，核对 +define+ 一致后重编 |

## 14.7 写在最后

回看这一篇，其实是三招一念：

看宏，Macro Folder；

展宏，M 键；

辨分支，Macro Utility；

外加一条 KDB 心法——宏不进 KDB，改宏必重编。

把这套姿势焊进肌肉记忆，宏再怎么隐身，也藏不过 Verdi 的眼睛。

---

# 15. 没有验证环境，照样 Verdi 查看代码：一个 list 文件，让 Verdi 帮你看层次、查空驱空载

> 来源：https://mp.weixin.qq.com/s/h4TgkV9b74etfQLGBTLhcw
> 作者：芯中的视界
> update 2026/11/29 11 : 11
> **已截图**

![](VCS_VERDI_AI_assets/image-0181.jpg)

## 15.1 验证方法学 · Verdi 静态检查篇

> 这一篇聊一个更"原始"的场景：验证环境八字还没一撇——没有 testbench、没有 driver、没有用例——RTL 代码却已经躺进了你的工作目录。别干等着，一个 list 文件加 Verdi，代码层次、空驱、空载，先看个七七八八。

## 15.2 写在最前

每个验证工程师大概都遇到过这样的局面：RTL 同事说"代码已经推到服务器了，环境你们先搭着"，然后一转头，环境要两周才能跑起来第一版用例。

这两周里你能干什么？刷文档？等联调？其实有一件事现在就能做：把设计先看懂。而看懂设计不靠脑补，靠工具——Verdi 加一个 filelist，不需要任何验证环境，就能把代码层次、每个信号的驱动和负载，摊在桌面上。

这篇讲的就是这套"没有环境的静态姿势"。它不能代替 lint，不能代替用例，但它能让你在环境就绪之前，对设计建立手感，还能顺手捞出一批低级但致命的连接问题。

## 15.3 先说场景：代码到了，环境没到

正常流程里，Verdi 是跟着仿真结果一起出场的：跑完 regression，挂上 fsdb，verdi -ssf 打开波形看信号。这套姿势的前提是——验证环境已经能跑。

但 Verdi 本质上是一个"设计浏览器"。它浏览的是 KDB（编译数据库），而不是波形。波形只是它的一个视图。换句话说：只要能把设计编译出来，Verdi 就能用，跟有没有 testbench 一点关系都没有。

而编译一个设计只需要两样东西：源文件清单（filelist，也就是常说的 list 文件）和顶层模块名。这两样，设计同事交付 RTL 的时候通常都有现成的——他们跑综合、跑 lint，用的就是同一份清单。

## 15.4 list 文件：Verdi 的入场券

list 文件就是一页路径清单，把所有 RTL 源文件和 include 目录列出来。综合脚本、lint 脚本、仿真脚本用的都是它，所以你几乎不用自己动手写，找到设计同事要一份就行。

```
// flist.f
+incdir+../rtl/include../rtl/soc_top.sv../rtl/core/core_top.sv../rtl/core/alu/alu.sv../rtl/bus/axi_adapter.sv../rtl/periph/uart/uart_top.sv...
```

拿它启动 Verdi，一行命令：

```
# 第一次：用 filelist 编译设计并打开 Verdi
verdi -sverilog -f flist.f -top soc_top &# 之后：复用编译好的 KDB，秒开verdi -kdb soc_top.kdb &
```

注意这里没有任何仿真动作：不用 elaborate testbench，不用跑用例，自然也不需要验证环境。设计被编译成 KDB 数据库后，nTrace 直接打开，你可以像逛代码一样逛设计。

![](VCS_VERDI_AI_assets/image-0182.jpg)

一个 list 文件，三件事：看层次、查空驱、查空载

一个 list 文件，能干三件事：看代码层次、查空驱信号、查空载信号。后面三节一件件来。

## 15.5 nTrace 逛层次：像逛目录一样逛代码

没有验证环境的时候，"看代码层次"最土的办法是拿 vim 一个文件一个文件翻，看到例化语句再手工跳过去——翻半小时，脑子里的结构图还是残缺的。

Verdi 里这件事是图形化的。打开 nTrace 后，左上角就是设计的层次树：顶层模块在下，例化的子模块一级级往下排，跟文件管理器一个体验。点开任何一级，右边源码窗口直接跳到对应的例化位置。

更要紧的是它跟 nSchema 的联动：nSchema 能把 RTL 画成原理图，模块之间的连接关系、每个端口的走向，一目了然。源码视图和原理图视图之间可以互跳（cross-probe），点哪追哪。

这套东西不需要仿真数据撑腰。它的价值在于：环境还在搭的时候，你已经知道这个 SoC 有几个子系统、总线挂在哪、数据通路上有几个 FIFO——等环境就绪，你写的用例是踩在设计结构上的，不是踩在文档想象上的。

## 15.6 两种最便宜的错：空驱与空载

把设计加载进来之后，最值得先做的一件事是查信号连接。而信号连接问题里，最便宜也最常见的两类，是空驱和空载。

空驱（undriven）：一个信号声明了、也被人用了，但没有任何逻辑驱动它。它在仿真里的值永远是 z 或者 x——不是出错，是"从头到尾没人管"。典型来源：例化时端口忘了连线、assign 写错了左值、复位逻辑漏了某一拍。

空载（unloaded）：一个信号有驱动、有逻辑、也在勤勤恳恳地翻转，但没有任何下游用它。计算照做，功耗照耗，结果无人接收。它不报错，甚至不影响仿真结果——但它可能意味着你的连线画错了，本该接到 B 模块的输出悬空了；也可能真是一段预留逻辑，白烧面积。

![](VCS_VERDI_AI_assets/image-0183.jpg)

空驱：没人驱动，永远是 z；空载：算了半天没人用

为什么说这两类错"最便宜"？因为它们的发现成本几乎为零——不需要用例踩到，不需要波形回溯，加载完设计点几下就能筛出来。而它们漏到后端的代价却不便宜：空驱信号流到综合，可能被优化成常量，问题被无声吞掉；空载逻辑流到功耗分析，就是一笔糊涂账（lint 工具对这类问题都有对应规则，比如 Verilator 的 lint 模式会给出 UNDRIVEN 一类警告 ）。

对于独立模块，linting 本身就很简单：

```
verilator --lint-only -Wall 芯中的视界.v
```

--lint-only： 告诉 Verilator 进行 lint 但不生成任何仿真输出
-Wall： 打开额外的风格检查

分工上讲：lint 是签核工具，项目里程碑上跑一遍、出报告、走流程；Verdi 是工程师的手术刀，随用随查、当场定位。环境没好的这两周，恰好是手术刀的主场。

## 15.7 Driver 和 Load：点两下就见分晓

具体怎么查？nTrace 里每个信号都能问两个问题：谁驱动我（Driver），谁用我（Load）。

在源码窗口或信号窗口里选中一个信号，点工具栏的 Driver 图标（快捷键 Ctrl+D），nTrace 会直接跳到驱动这个信号的源头语句；点 Load 图标（Ctrl+L），则高亮所有使用这个信号的地方。

![](VCS_VERDI_AI_assets/image-0184.jpg)

顺藤摸瓜：D 查驱动，L 查负载

于是判断变得非常直白：

- 选中一个输入端口，点Driver，没结果——这个端口没人驱动，空驱实锤；
- 选中一个内部信号，点Load，没结果——这个信号算了半天没人用，空载实锤；
- 配合 nSchema 的原理图视图，未连接的 pin 在图上直接可见，扫一眼就能挑出来 。

顺手的查法是按模块过：从顶层开始，把每个模块的端口表拉出来，输入查 D、输出查 L，一个模块两分钟。第一遍扫下来，你不但收获一张问题清单，还顺带把整个设计的接口关系过了一遍——比读十遍文档都扎实。

查出来的结果也别急着全报 bug：有些空载是设计有意预留的（下一版要接的模块），有些空驱是 tie-off 计划交给网表处理。判断权在设计手里，你的价值是把清单摆出来，让每个悬空点都被"知道"。

## 15.8 翻车速查表

| 症状 | 多半是 | 解法 |
| --- | --- | --- |
| verdi 打开后层次树是空的 | -top 指错，或 top 文件不在 list 里 | 核对 -top 名字；确认 flist 把顶层文件也列了 |
| 点信号没反应、cross-probe 失效 | 设计不是用 -f 或 -kdb 加载的 | 用 -sverilog -f flist.f 或 -kdb 重新启动 |
| 点 Driver 找不到驱动 | 端口只声明没驱动，空驱 | 回 RTL 补驱动；确属预留就注释说明 |
| 点 Load 找不到负载 | 输出没人用，空载 | 核对下游连线；真是预留就登记在案 |
| 改了代码，Verdi 里没变化 | KDB 还是旧快照 | 重新用 -f 编一遍，或重新加载 KDB 再看 |

## 15.9 写在最后

这篇讲的姿势很朴素：环境没好，不代表只能干等。找设计要一份 list 文件，verdi 一行命令把设计加载进来，先逛层次、再过端口，空驱空载两头一筛——两周的"空窗期"，其实够你把设计的骨架摸得很熟。

---

# 16. 两份波形差在哪：Verdi 多波形比对，从肉眼 diff 到一键扫全场

> 来源：https://mp.weixin.qq.com/s/PuYeOHRtMbRCZLwuvYPzFg
> 作者：芯中的视界
> update 2026/11/29 11 : 47
> **已截图**

![](VCS_VERDI_AI_assets/image-0185.jpg)

仿真调试 · 多波形比对篇

> 上一篇讲了 UVM 新加的 Polling API，让 DUT 信号一变就来喊你。这一篇再插播一个波形调试的实战话题：同一颗 DUT 跑了两遍，两份 FSDB 摆在面前，差异到底藏在上千个信号里的哪一格？肉眼逐行对线，对到天亮也未必对得完——其实 Verdi 早就备好了从同窗叠放到一键扫全场的整套工具链，只是大多数人的用法还停留在开两个窗口来回切。

## 16.1 写在最前

先看两个每天都在发生的场景。第一个：回归里一个 case 挂了，而你昨天刚改了一行 RTL。老板问的第一个问题永远是——改动前后，波形从哪个信号、哪个时刻开始不一样的？第二个：客户现场抓回来一份波形，你在本地环境里复现了一遍，复现得像不像，得拿信号级比对说话，不能靠「我感觉差不多」。

这两个场景要的都是同一句话：第一处分叉在哪个信号、哪个时刻。分叉点上游全一致、下游开始不一致，问题就锁死在分叉附近。第一分叉点，是波形 debug 的黄金起点。

麻烦在于，人眼干不了找分叉这个活：信号成百上千，时刻动辄百万级，肉眼扫一遍必漏；两次 run 的时间起点稍有偏差，逐行对线就全废了。这一篇讲三层姿势：把两份波形装进同一个窗口肉眼比对；用 nWave 的 Waveform Compare 做信号级精确比对；用 nCompare 在命令行里把全场信号一锅端。

## 16.2 什么时候需要两份波形对打

先把场景摆全，看看你手里那份工作是不是属于这一类：

改RTL前后：改动最小化验证，要证明这次修改只影响预期范围，其余行为一个 bit 都没动；

插ECO之后：综合后网表对 RTL 的等价性出了疑点，两边各跑一遍波形对比关键路径；

不同 seed 或参数的两次 run：本该一致的配置跑出了不一样的结果，要定位从哪一步开始分道扬镳；

客户现场 vs 本地复现：复现得像不像，比对报表说了算；

golden run 当「波形级断言」用：预期行为应当一致的两遍仿真，任何差异都是 bug 嫌疑人。

共同点只有一个：两份波形里藏着「本该一致却不一致」的东西，而它自己不会跳出来喊你。让机器找分叉，人只盯着分叉看，才是对的分工。

## 16.3 肉眼级：一个窗口装下两份波形

最朴素也最快的一招，是打开 Verdi 的时候把两份 FSDB 一起喂进去：

verdi -dbdir simv.daidir -ssf run1.fsdb run2.fsdb

![](VCS_VERDI_AI_assets/image-0186.jpg)

源路径：https://ecrionix.org/tools/verdi/

![](VCS_VERDI_AI_assets/image-0187.jpg)

两组信号都会进 signal panel。接下来把两次 run 的同名信号挑出来，相邻行摆放，上下对照着看——pass run 和 fail run 的同一段行为差异，肉眼一眼就能扫出来或者进入 tool 中，选择 waveform compare 中的compare 2 signals（红色为diff部分，下一节要讲内容）。

![](VCS_VERDI_AI_assets/image-0188.jpg)

![](VCS_VERDI_AI_assets/image-0189.jpg)

一个窗口装两份波形，同名信号相邻排，差异一眼可见

一个不起眼但很救命的细节：开了多个 FSDB 之后，在源码窗口用 Ctrl + W 添加信号，加进去的是「主波形」。

肉眼级的适用面很清楚：关键信号就那么几个、时间范围大致已知的时候，它最快。局限同样清楚：信号一多必漏；两次 run 的 dump 起点差几个 ns，逐行对线就看走眼；看到的差异说不清是值错了还是晚了一拍。

## 16.4 信号级：Waveform Compare 让 Verdi 替你对

肉眼对不动的，交给机器。在 nWave 里选中要比对的信号，Tools → Waveform Compare，Verdi 会逐时刻比对两份波形里对应信号的值，把差异直接标出来。这不是什么隐藏彩蛋，Synopsys 官方对 Verdi 的功能清单里写得明明白白：识别 FSDB 文件间不一致的高性能波形比较引擎。

![](VCS_VERDI_AI_assets/image-0190.jpg)

![](VCS_VERDI_AI_assets/image-0191.jpg)

仿真波形真实示例

![](VCS_VERDI_AI_assets/image-0192.jpg)

差异交给机器：相同的跳过，只看红色的地方

和肉眼 diff 的本质区别在于：它按时刻逐跳变地比，一个边沿都不放过，也不存在「看走眼」。适合你已经锁定了某个模块、某段时间窗口，要精确确认差异形态的场合——比如确认一个信号是晚了一拍，还是值整个错了。这两种差异的 debug 方向完全不同，肉眼对线时最容易被混为一谈。

## 16.5 全场级：nCompare 几条命令一锅端

真正的回归场景是：一个模块成百上千个信号，你压根不知道差在哪。逐个选中去 Waveform Compare 不现实，这时候轮到 nCompare——命令行里的批量波形比对工具：

1. set referenceFSDB run\_golden.fsdb

2. set testFSDB run\_new.fsdb

3. cmpOpenFsdb $referenceFSDB $testFSDB

4. cmpSetCmpOption -glitch T -x T -z T -tolerance 100 -valuetolerance 0

5. cmpSetSignalPair tb\_top.dut -level 0 -type BOUNDARY

6. cmpCompare

六行命令，逐行拆开：

cmpOpenFsdb：定下谁是参考波形、谁是被测波形，一主一从；

cmpSetCmpOption：比对开关与容差。-glitch / -x / -z 控制毛刺、x 态、z 态参不参与比较；-tolerance 100 是时移容差——被测信号比参考早跳或晚跳 100 个时间单位以内，都算一致；-valuetolerance 0 是值容差，这里一个 LSB 都不让；

cmpSetSignalPair：圈定比对范围。层次给到哪个模块，-level 0 表示该层次以下所有层次全比；-type BOUNDARY 表示只比模块的输入输出边界信号，也可以按 IN / OUT / INOUT / NET / REG 细选；

cmpCompare：开跑，差异结果按层次和时间排序输出。

![](VCS_VERDI_AI_assets/image-0193.jpg)

nCompare：几条命令，全场信号一锅端

容差是 nCompare 的灵魂。全零起步的话，时钟的相位差、无害的小毛刺全给你报出来，差异报表比波形还长，等于没法用。合理的姿势是先按设计实际的时钟偏移和毛刺水平给容差，让报表先收敛到「真的可疑」的差异，再逐步收紧容差复比，逼近真凶。

两个进阶点：两次 run 的顶层例化名不一致时，nCompare 有 renaming rule 做信号名映射，不至于因为改了个 u\_dut 名字全场漏比；它还支持 batch mode，可以直接塞进回归脚本，回归跑完顺手把比对报表生成好。完整命令都在《Verdi and Siloti Command Reference》手册的 Appendix D: nCompare File and Comparison Formats 一章里，容差、触发器、映射规则能调的旋钮比这篇讲的多得多。

## 16.6 多波形比对翻车现场速查

照例把常见的坑收成一张表，对号入座：

| 症状 | 根因 | 爬法 |
| --- | --- | --- |
| 比对报表几千条差异，根本看不过来 | 容差全零，时钟相位差和无害毛刺全被报出来 | 按实际时钟偏移给 -tolerance，毛刺用 -glitch 关掉，先收敛再收紧 |
| 两份波形肉眼对不齐，越看越糊涂 | 两次 run 的 dump 起点或时间刻度不同 | 放弃逐行对线，用 Waveform Compare 让机器按时刻比 |
| 报表说全都一致，可 bug 明明还在 | -level 给浅了，或 -type 只比了边界信号，内部 NET / REG 没进比对 | -level 0 全层次，-type 按 IN / OUT / INOUT / NET / REG 逐类扩 |
| 两次 run 信号名对不上，比对报错或漏比 | 顶层例化名不同，同名匹配失配 | 用 renaming rule 做名字映射，两边对齐再比 |
| 拿到一堆 diff，不知道从哪条看起 | 没找第一分叉点，在各处差异里乱转 | 按时间排序先看最早分叉，上游一致下游不一致的区间才是主战场 |

## 16.7 写在最后

总结这一篇的三层姿势：肉眼级，一个窗口装两份波形，同名信号相邻排；信号级，nWave 里选中信号 Tools →WaveformCompare；全场级，nCompare容差调好，几条命令扫全场。三层递进，目标只有一个：找分叉这种活交给机器，人只盯着第一处分叉看。

还有一种本篇没讲的方法，打开verdi-->windows--> Dock to 方法，建立独立空间进行波形比对。如有需要请留言。

---

# 17. 谁动了我的信号：波形上看不出的 force，Verdi 一眼看穿

> 来源：https://mp.weixin.qq.com/s/uiIIpOAl5xQOrGzoGVZtSg
> 作者：芯中的视界
> update 2026/11/29 11 : 53
> **已截图**

![](VCS_VERDI_AI_assets/image-0194.jpg)

仿真调试 · force 信号篇

> 上一篇我们把 agent 封进 env，验证平台算是搭起来了。这一篇插播一个仿真里的实战技巧：testbench 里 force 了 DUT 内部信号之后，波形上根本分不清这个值是前级电路驱动的还是 force 驱动的，debug 极其痛苦。其实 Verdi 早就把答案画在波形上了，只是大多数人都没注意。

## 17.1 写在最前

先看一个每天都在发生的场景：SoC 仿真挂了，你打开波形，顺着出问题的信号往前追。追了三层组合逻辑，每一级的输入输出都对得上，逻辑没毛病。折腾两个小时，最后发现这个信号是被 testbench 里一句 force 按住的——跟前级电路半毛钱关系都没有。

问题在于：波形只画 0 和 1，不画这个值是谁给的。前级驱动的跳变和 force 驱动的跳变，在 nWave 里长得一模一样。force 在波形上是隐身的。

这篇就讲三件事：怎么让 FSDB 把 force 信息记下来、Verdi 波形里用什么暗号标出 force、以及怎么一条命令把全场所有 force 捞成一张清单。

## 17.2 force 的隐身术：波形上分不清谁在驱动

force 在 testbench 里太常用了：故障注入的时候把某个信号强拉成固定值；某个模块有已知 bug，先 force 绕过接着验证别的；或者覆盖率造不出来的场景，直接 force 进去看看 DUT 什么反应。

force 语句本身没毛病，毛病出在事后 debug。仿真跑完打开波形，那个被按住的信号就是一条平平无奇的线——它老老实实显示 1，但这个 1 到底是前级算出来的，还是 force 拍上去的，波形上没有任何区别。

![](VCS_VERDI_AI_assets/image-0195.jpg)

force 一把按住，波形上根本看不出是谁在驱动

更隐蔽的坑是回归场景：几百条 case 里只有几条挂了，你不知道是 RTL 的问题，还是某条 case 的 testbench 里忘了 release。挨个翻 testbench 源码？一个项目里 force 散在十几个文件里，翻到天黑。

所以需要的不是「少用 force」，而是让 force 在波形上现形。

## 17.3 一个仿真开关：+fsdb+force

先说结论：FSDB 默认不记录force 信息。你 dump 出来的波形里只有信号的最终值，force 这个「动作」本身被丢掉了。所以 Verdi 里想看到 force，第一步是让仿真把 force 信息写进 FSDB。

编译照旧，Verdi 需要的 KDB 别落下（debug\_access 与 KDB 一个都不能少）：

vcs -full64 -sverilog -debug\_access=all \

-kdb \

-f filelist.f -o simv

testbench 里的 dump 也照旧：

initial begin

fsdbDumpfile("force.fsdb");

fsdbDumpvars(0, tb);

end

关键在仿真运行这一步，加上+fsdb+force这个 runtime 参数（运行时加上 +fsdb+force，force 信息才会进 FSDB）：

./simv +fsdb+force

这个参数的意思很直白：让 Verdi 的 FSDB dumping 把 force 事件（哪个信号、什么时刻、被按成什么值、什么时候 release）一并记录下来。不加这个参数，后面一切都是白搭——FSDB 里压根没有 force 的记录，Verdi 想标也标不出来。

代价是 FSDB 会稍微大一点、仿真稍微慢一点，但比起 debug 时两眼一抹黑，这个代价可以忽略。

## 17.4 Verdi 波形里的紫色暗号

FSDB 里有了 force 信息，Verdi 打开波形就能看出门道了：

verdi -dbdir simv.daidir -ssf force.fsdb

![](VCS_VERDI_AI_assets/image-0196.jpg)

在 nWave 里，被 force 过的信号身上会出现一套紫色标记，记住三个暗号：

1. 紫色虚线——信号被 force 的整个区间，波形用紫色虚线显示，跟正常驱动的黑色实线一眼分开。

2. 向下的紫色箭头——force 语句生效的那个时刻点，箭头朝下，意思是「从这一拍起，这个信号被按住了」。

3. 向上的紫色箭头——release 生效的时刻点，箭头朝上，意思是「从这一拍起，松手了，信号恢复前级驱动」。

![](VCS_VERDI_AI_assets/image-0197.jpg)

Verdi 波形里的紫色暗号：虚线、向下箭头、向上箭头

有了这套标记，debug 路径整个反过来：先看信号身上有没有紫虚线。有，直接去查 testbench 的 force；没有，才轮到查前级电路。先排除外力，再怀疑内伤，这个顺序能省掉一大半无效排查。

## 17.5 一条命令捞全场：fsdbreport -find\_forces

波形上逐个点开看，适合单信号排查。但回归挂了的时候，你需要的是全场的 force 清单——这次仿真里到底 force 过哪些信号、什么时候按的、按成什么值、有没有 release。

fsdbreport 就是干这个的：

![](VCS_VERDI_AI_assets/image-0198.jpg)

fsdbreport force.fsdb -find\_forces -s "/\*" -level 0 -o force\_list.txt

三个参数说清楚：

-find\_forces：提取 force/release 信息；

-s "/\*"：指定层次路径，这里从顶层开始；

-level 0：0 表示指定层次及其以下所有层次都搜，一个不落。

输出的 force\_list.txt 里，每条记录包含信号的完整层次路径、force 生效的时刻和按成的值、以及 release 的时刻。拿这张清单对着挂掉的 case 过一遍：该 force 的 force 了没有？值对不对？该 release 的是不是没 release——回归里最常见的 force 翻车，十有八九是最后这一条。

![](VCS_VERDI_AI_assets/image-0199.jpg)

一条命令，全场 force 捞干净

## 17.6 force debug 翻车现场速查

把常见的几个坑收成一张表，照着对号入座：

| 症状 | 根因 | 爬法 |
| --- | --- | --- |
| 波形上完全看不出 force 痕迹 | 仿真没加 +fsdb+force，FSDB 里根本没记录 | 仿真命令补上参数重跑；回归脚本里把它固化进去 |
| 信号恒为固定值，查前级查不到问题 | 信号被 testbench force 住了 | 看有没有紫色虚线和向下箭头；有就直接翻 testbench |
| 回归只有个别 case 挂，行为诡异 | 某条 case 的 force 忘了 release，或 release 时机错了 | fsdbreport 捞清单，查每条 force 的 release 时刻是否为空 |
| force 写了但 DUT 毫无反应 | force 的层次路径错了，或信号被综合/仿真优化掉 | 清单里核对信号完整层次路径和 force 值 |

## 17.7 写在最后

总结一下这一篇的三个动作：仿真加 +fsdb+force 让 FSDB 记住 force；波形上认紫色虚线和上下两个箭头；批量排查用 fsdbreport -find\_forces 捞清单。三个动作都不复杂，但没用过的人第一次遇到 force 相关的诡异问题，大概率要在前级电路里白白转上几个小时。

---

# 18. Synopsys VCS编译选项总结

> 来源：https://mp.weixin.qq.com/s/DFyGawG7B2uFB9D8c8iS0g
> 作者：cpu arch
> update 2026/12/13 20 : 10
> **已截图**

在数字芯片设计中，常用的仿真工具有Mentor公司的Modelsim，Synopsys公司的VCS(Verilog Compiler Simulator)，还有Cadence的Incisive均可以对RTL代码进行仿真验证。

VCS工具会将Verilog/SystemVerilog等文件进行编译，生成可执行文件simv，执行simv即可得到仿真结果。本文介绍常用的VCS仿真选项。

-f filename

指定文件列表的文件名（例如-f rtl.f），文件中可包括源代码文件的路径和名称等。

-full64

在64-bit模式下编译。

-sverilog

支持System Verilog。

-top xxx

指定顶层模块名。

+v2k

支持Verilog-2001标准。

-l filename

指定记录VCS编译和运行信息的log文件名，例如vcs.log。

-timescale=time\_unit/time\_precision

在VCS命令行中，如果不包括`timescale的源代码文件在最前面，VCS会停止编译。使用-timescale选项为这些在前面且又没有`timescale的源文件指定timescale。例如-timescale=1ns/1ps。

-o name

指定编译生成的可执行文件的名称，默认是simv。

-Mdir=directory

指定一个目录让VCS存储编译产生的文件，默认是csrc。例如-Mdir=/sim。

-xlrm itf\_xmr\_hc

将顶层模块的interface unconnected报告为warning，而不是error。

-h

列举常用的选项和参数。

+error+n

将编译时运行的NTB错误增加到N。

+define+macro\_name=value

定义一个宏，与源文件中的`ifdef配合，=value是可选的。

+csdf+precompile

在VCS编译源代码时预先SDF文件。

+notimingcheck

编译时忽略时序检查。

+nospecify

忽略specify块中定义的所有模块路径延迟和时序检查。这对于功能验证非常有用，可以加速仿真并专注于逻辑正确性。

+lint=PCWM

开启lint检查Port connect width mismatch。

+lint=TFIPC-L

开启lint检查Too few instance port connections。

+libext+extension

让VCS在verilog库路径下搜索指定的扩展名文件，与-y配合。例如+libext+.sv+.v+.V+.vp。

-assert svaext

**启用SystemVerilog 断言（SVA）扩展。-assert svaext通常与-lca 选项搭配。例如，要启用过程式并发断言，通常需要同时添加-lca -assert svaext 两个选项。-lca作为功能“总闸”，而 -assert svaext 则专门打开SVA的扩展特性。**

-ntb\_opts uvm-1.2

使用uvm-1.2。

参考：

1. VCS User Guide

2.[【EDA】 VCS一些仿真option整理（干货）](https://mp.weixin.qq.com/s?__biz=MzI0Nzc3ODA1Mg==&mid=2247484965&idx=1&sn=db1a1aaccf27ba93dcf93b14c84d2d20&scene=21#wechat_redirect)

---

# 19. VCS单步法和三步法详解

> 来源：https://mp.weixin.qq.com/s/LENyqGuMX0YagowKoAihmw
> 作者：fifo的work小记
> update 2026/12/13 20 : 05
> **已截图**

VCS 内部做三件事：分析源码、精化层次和跑仿真。差别在于用户敲几条命令、中间结果落在哪。手册里把「一条 vcs 编完再跑 simv」叫做 two-step flow，国内验证里习惯叫单步法。另一种是vlogan 或 vhdlan 先分析、vcs 再精化、simv 再跑，手册叫 VCS MX 或 UUM three-step flow，国内叫三步法。

可以先把它想成搭积木。分析是检查积木、按盒子分类放好；精化是按说明书从顶层把整座模型搭起来，得到可执行文件 simv；仿真是让模型跑起来。单步法把检查和组装放在同一条流水线上一次做完；三步法可以分批分盒先备好，组装时只报顶层名。仿真永远是单独跑 simv。记住，单步法不是简单的「一条命令连仿真也做完了」，那只是后面要说的 `-R`。

单步法适合纯 Verilog 或 SystemVerilog、文件不多、还不需要拆库。三步法适合 VHDL 混编、多库、VIP 和 RTL 要分开增量编译、以及厂商 IP 明确要求 MX 流程的场合。

## 19.1 三个阶段

| 阶段 | 做什么 |
| --- | --- |
| 分析 Analysis | 按编译单元做语法和语义检查，结果写入库。Verilog 或 SystemVerilog 用 vlogan，VHDL 用 vhdlan。产物主要是 AN.DB |
| 精化 Elaboration | 从顶层模块把实例树绑起来，解析参数、generate、接口连接，生成可执行文件 simv，以及 simv.daidir |
| 仿真 Simulation | 运行 simv。+UVM\_TESTNAME、fsdb dump、UVM verbosity 都在这一步才生效 |

报错先看发生在哪一步。分析阶段是语法、找不到 include、宏没定义。精化阶段是顶层模块找不到、端口对不上、参数绑定失败。仿真阶段才是 UVM factory 找不到测试名、objection 在时间 0 结束、波形没 dump。

![](VCS_VERDI_AI_assets/image-0200.png)

图1 三个阶段在两种流程里分别落在哪条命令上。单步法把分析和精化藏在同一条 vcs 里，三步法把它们拆开，仿真两边都是 simv。

## 19.2 单步法

用户只发一条编译命令。vcs 自己完成分析和精化，当前目录下生成 simv。然后再跑。

```
vcs -full64 -sverilog -timescale=1ns/1ps \
    +incdir+. +incdir+../tb \    -ntb_opts uvm-1.2 \    -debug_access+all -kdb \    -f filelist.f \    -top tb \    -o simv \    -l compile.log
./simv +UVM_TESTNAME=apb_smoke_test \       +UVM_VERBOSITY=UVM_LOW \       -l sim.log
```

vcs 后面跟的是源文件或 `-f` 文件列表。`-top` 指定精化起点。不写 `-top` 时，VCS 按默认规则选顶层，文件一多就容易选错。顶层名是模块名，不是文件名：`tb.sv` 里的模块如果叫 `tb_top`，就要写 `-top tb_top`。`-o` 指定可执行文件名，默认仍是 simv。

还有一种更短的写法：编译完立刻仿真。

```
vcs -full64 -sverilog -R -f filelist.f -top tb \
    +UVM_TESTNAME=apb_smoke_test
```

`-R` 把 simv 立刻拉起来。调试一条小用例可以。回归里不要这样写：编译失败和仿真失败会混在同一份日志里，也无法在同一份 simv 上换 `+UVM_TESTNAME` 连跑多个测试。

单步法的增量编译默认是开的。只改了一个 `.sv`，再跑同一条 vcs，工具会尽量只重编改过的单元，但仍会重新精化整棵树。`+define`、timescale、debug 开关变了，增量结果可能是错的，这时要把 simv、csrc、AN.DB、simv.daidir 一起删掉再编。

## 19.3 三步法

分析和精化分开。分析阶段可以按库、按 VIP、按 RTL 分多次 vlogan。精化阶段只给出顶层模块名，不再把 `.v` 或 `.sv` 再列一遍。vcs 这一行不要再跟源文件，再跟一遍等于把两套流程混起来，报错会很难读。

纯 SystemVerilog 的最小写法：

```
vlogan -full64 -sverilog -timescale=1ns/1ps \
       +incdir+. -f filelist.f \       -l vlogan.logvcs    -full64 -timescale=1ns/1ps \       -debug_access+all -kdb \       tb \       -o simv \       -l elab.log./simv +UVM_TESTNAME=apb_smoke_test -l sim.log
```

```
vlogan -full64 -sverilog -ntb_opts uvm-1.2
vlogan -full64 -sverilog -ntb_opts uvm-1.2 \       +incdir+. -f filelist.f -l vlogan.logvcs    -full64 -ntb_opts uvm-1.2 tb -l elab.log./simv +UVM_TESTNAME=apb_smoke_test -l sim.log
```

带 UVM 时，先单独分析 UVM 库，这一条后面不要跟用户源文件。然后再分析自己的 filelist。三条命令都要带同一套 `-ntb_opts`。缺任何一步，UVM 宏或类就会找不到。

`-ntb_opts` 的取值随库版本变化，常见是 `uvm`、`uvm-1.1`、`uvm-1.2`、`uvm-ieee`。项目里定一个，三步都写同一个，不要自己再把一份 `uvm_pkg.sv` 加进 filelist。两份 UVM 编进同一次精化，后面会出现类对不上的错。

![](VCS_VERDI_AI_assets/image-0201.png)

图2 三步法可以按库分开分析，精化时只报顶层名。UVM 要先单独分析，那一条后面不要跟用户源文件。

VHDL，或 VHDL 与 Verilog 混编，必须走三步。Verilog 用 vlogan，VHDL 用 vhdlan，逻辑库和磁盘目录写在 `synopsys_sim.setup` 里。

```
WORK     > DEFAULT
DEFAULT  : ./workVIP_LIB  : ./vip_lib
```

```
vhdlan -full64 -work VIP_LIB vip_pkg.vhd
vlogan -full64 -sverilog -work work -f verilog.fvcs    -full64 tb./simv
```

`-work` 指定分析进哪一个逻辑库。vcs 精化时按 `synopsys_sim.setup` 去这些目录里找已经分析过的单元。工具会依次读安装目录、家目录和当前目录里的这份文件，后读到的覆盖先读到的。当前目录没有时，单元会落到默认位置，可能不是你以为的那个目录。也可以用环境变量 `SYNOPSYS_SIM_SETUP` 指向一份自备的 setup。写了 `-work` 但 setup 里没有这个逻辑库，分析就会失败。

`-full64` 从分析到仿真都要带上。分析用 64 位、精化用默认 32 位，库会对不上。

## 19.4 命令、中间文件对照

| 对比 | 单步法 | 三步法 |
| --- | --- | --- |
| 分析 | 藏在 vcs 里 | vlogan 或 vhdlan，可多次、可按库 |
| 精化 | 仍在同一条 vcs 里 | vcs 后面只写顶层名，不再列源文件 |
| 仿真 |  |  |
| filelist | `vcs -f filelist.f` | `vlogan -f filelist.f` |
| UVM | vcs 上写 `-ntb_opts` | 先单独 `vlogan -ntb_opts`，再用户源，vcs 上再写一次 |
| 混编 VHDL | 基本不用单步 | vhdlan + vlogan + vcs |
| 增量 | 改一个文件仍会重新精化整树 | 可先只重分析改过的库，再精化 |
| 适用 | 小环境、纯 SV、临时试一条 | SoC、VIP、多库、厂商要求 MX 的 IP |

| 名字 | 来自哪一步 |
| --- | --- |
| AN.DB | 分析数据库。三步法里 vlogan 的主要产物。清掉它等于丢掉已经分析过的单元 |
| csrc | 精化时生成的 C 中间代码 |
| simv | 可执行仿真器。拷到另一台机器时，同目录的 simv.daidir 也要带上 |
| simv.daidir | 精化信息、debug 和 Verdi 需要的数据。只拷 simv、不拷它，仿真或开波形会失败 |
| compile.log / vlogan.log / elab.log | 各步自己的日志。报错先看对应那一份，不要只翻仿真 log |
| ucli.key、\*.fsdb、\*.vpd | 仿真阶段产生，和编译方式无关 |

选项变了却还用旧的 AN.DB 或 simv.daidir，是三步法里最常见的「明明改了没生效」。timescale、`+define`、`-debug_access`、`-full64`、`-ntb_opts` 这类变过之后，把 AN.DB、csrc、simv、simv.daidir 一起删掉再编。拷贝 simv 去另一台机器或另一个目录，simv.daidir 必须一起拷。只拷二进制会在启动或开 Verdi 时失败。

![](VCS_VERDI_AI_assets/image-0202.png)

图3 各步落下的中间文件。拷贝 simv 时必须带上 simv.daidir；编译选项变了，这几样要一起清掉再编。

## 19.5 选项写在哪一步

同一串字符，写错位置就不会按你想的生效。

| 选项 | 写在分析或精化 | 写在 simv 上 |
| --- | --- | --- |
| `-sverilog` 、`+incdir`、`-f`、`` `include `` 搜索路径 | 要 | 无效 |
| `+define+MACRO=1` | 要。源码里的 ifdef 靠它 | 无效。运行期的 plusarg 是另一回事 |
| `-timescale` | vlogan 和 vcs 都建议写上 | 无效 |
| `-ntb_opts uvm-1.2` | 三步都要 | 无效 |
| `-debug_access` 、`-kdb` | 精化要带。单步就写在那条 vcs 上 | 不能事后补。没带就编过，想看波形只能重编 |
| `-top` 或精化目标名 | 精化 | 无效 |
| `+UVM_TESTNAME` 、`+UVM_VERBOSITY` | 无效 | 要 |
| `+fsdb+` 、dump 控制、UCLI | `-debug` 一类要在精化打开 | 具体 dump 开关在运行期 |
| `-l` 日志文件 | 可以，记的是编译日志 | 可以，记的是仿真日志，不要和编译日志用同一个名字 |

`+define` 和 plusarg 不要混。`+define+DEBUG` 在编译期裁剪源码。`+DEBUG` 是仿真时的 plusarg，要用 `$test$plusargs` 或 `uvm_cmdline_processor` 去读。单步法里两者都写在同一条命令里时，更容易写错位置。

`-timescale=1ns/1ps` 建议分析、精化都写。源文件自己还有 `` `timescale `` 时，以文件内部为准，多个文件单位不一致会在精化时报错或给出意外延迟。项目里定一套单位，RTL 和 TB 不要各写各的。

编译日志和仿真日志不要都叫 `vcs.log`。分析失败时你还在翻仿真那一份，会漏掉真正的句子。

![](VCS_VERDI_AI_assets/image-0203.png)

图4 编译期开关和运行期 plusarg 不是一回事。`+define` 写在分析或精化，`+UVM_TESTNAME` 写在 simv 上；`-debug_access` 没在精化时带上，事后不能补。

## 19.6 filelist、波形和仿真怎么跑

`-f` 文件里一行一个源文件或再嵌一个 `-f`。注释用 `//` 或 `#`，具体以所用 VCS 版本为准。包要写在引用它的模块前面。UVM 的测试类所在的 package 必须被分析到，并且类上要有 `uvm_component_utils`，否则 `+UVM_TESTNAME` 在仿真开始时报 factory 找不到类，不是编译失败。这不是单步或三步的差别。

```
+incdir+../tb
+incdir+../vip../tb/tb_pkg.sv../tb/apb_pkg.sv../rtl/dut.v../tb/tb.sv
```

`include &quot;xxx.svh&quot; </code> 的文件不要再作为独立编译单元写进 filelist，否则会重复定义。package 用`import`，不要用`include` 把整个 package 正文插进另一个文件。

`三步法里有一个容易忽略的点：vlogan 没分析到顶层模块，vcs tb`

就会在 DEFAULT 库里找不到 tb。单步法把文件都塞给 vcs，这个问题少一些。改三步法的 filelist 之后，先看 vlogan.log 里是否真的编进了顶层。并行 make 时，vlogan 之间若有 package 依赖，也要有顺序：VIP 没分析完就开始分析引用它的 TB，会在分析阶段失败。

要给 Verdi 用，精化时加 `-kdb`，需要看到内部信号时加 `-debug_access+pp` 或 `+all`。这些开关会加编译时间和 simv 体积。回归用的 simv 不要带 `+all`。看波形的 simv 和回归的 simv 分开编。

```
vcs -full64 -kdb -debug_access+all tb
./simv +UVM_TESTNAME=apb_smoke_testverdi -ssf novas.fsdb -dbdir simv.daidir
```

仿真里要dump fsdb，源码或运行选项里还要有 `$fsdbDumpfile` 和 `$fsdbDumpvars`，或厂商提供的 plusarg。只有 `-kdb` 没有 dump，Verdi 只能看结构，看不到时间上的值。

同一份 simv 可以换测试名连跑，不必每条测试都重新精化。这是 UVM 回归的基本用法，单步法和三步法在这一步没有区别。编的是环境，跑的是用例。

```
./simv +UVM_TESTNAME=apb_smoke_test +UVM_VERBOSITY=UVM_LOW -l smoke.log
./simv +UVM_TESTNAME=apb_err_test   +UVM_VERBOSITY=UVM_LOW -l err.log
```

| 选项 | 作用 |
| --- | --- |
| `+UVM_TESTNAME=名字` | 工厂按这个字符串创建测试 |
| `+UVM_VERBOSITY=UVM_LOW` | 日志冗余度 |
| `+UVM_TIMEOUT=1ms` | 仿真超时 |
| `-l sim.log` | 仿真日志 |
| `-ucli -do run.tcl` | 用 UCLI 脚本控制 run、dump |
| `-gui` | 打开图形界面，回归不要用 |
| seed 或 `+ntb_random_seed` | 随机种子，失败用例要能复现同一颗种子 |

环境变量 `VCS_HOME`、`PATH`、license 在跑 vlogan、vcs、simv 的同一台 shell 里都要有效。只 source 了编译环境、仿真另开一个裸终端，会出现找不到共享库。

![](VCS_VERDI_AI_assets/image-0204.png)

![](VCS_VERDI_AI_assets/image-0205.png)

图5 同一份 simv 换 `+UVM_TESTNAME` 即可连跑。编的是环境，跑的是用例。

## 19.7 什么时候用哪一种

小的 SV 环境、一个人在改 TB、只想尽快看到 simv，用单步法。命令短，filelist 出问题也容易看。

下面这些情况用三步法。

- VHDL，或 VHDL 和 Verilog 混在同一个顶层。
- VIP、UVM 库、RTL、测试包要分库存，改测试时不想重编 VIP。
- 同一份分析库给多条测试、多个顶层用。
- 厂商 IP 的仿真脚本是 `vcsmx_setup.sh` 这一类，明确走 MX。Intel 或同类 FPGA IP 的说明若写了只能用 VCS MX，不要把所有 `.v` 塞进一条 vcs。结果可能不是编不过，而是仿真结果不对。
- 准备上 partition compile：先按块 vlogan，精化时再 `-partcomp`。partition compile、PIP、shared object 都建立在三步法上，不是单步法能直接打开的开关。环境还在单步法时，先改成 vlogan 加 vcs，再考虑这些加速手段。

团队流程常见分法：UVM 和 VIP 分析一次，放进独立目录；每人自己的 run 目录只 vlogan 测试包和 TB，再 vcs 精化。测试名只出现在 simv 的命令行上。

最小对照。单步法，分析和精化在一条命令里：

```
vcs -full64 -sverilog -ntb_opts uvm-1.2 -f filelist.f -top tb -o simv
./simv +UVM_TESTNAME=apb_smoke_test
```

三步法，分析、精化、仿真分开：

```
vlogan -full64 -sverilog -ntb_opts uvm-1.2
vlogan -full64 -sverilog -ntb_opts uvm-1.2 -f filelist.fvcs    -full64 -ntb_opts uvm-1.2 tb./simv +UVM_TESTNAME=apb_smoke_test
```

![](VCS_VERDI_AI_assets/image-0206.png)

![](VCS_VERDI_AI_assets/image-0207.png)

图6 常见现象先对照发生在哪一步，再去翻对应的那份日志。

## 19.8 总结

今天介绍了VCS仿真的两种方法的原理和区别，希望帮助大家对SoC验证环境能多一些理解，了解一次仿真跑完的过程，如果有机会也可以自己搭一下vcs仿真的环境，祝大家天天开心，推荐一首歌吧今天，薛之谦的《聊表心意》，非常的好听呀，一个人也要好好生活。

---

# 20. Verdi Protocol Debug mode 协议调试模式，从开关到链路一次用透

> 来源：https://mp.weixin.qq.com/s/ZiWfW9RJvEb5fyBq6ZNlqg
> 作者：芯中的视界
> update 2026/12/26 09 : 39

![](VCS_VERDI_AI_assets/image-0208.jpg)

[Verdi 多波形比对，从肉眼 diff 到一键扫全场 -- Dock to详细方法](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483745&idx=1&sn=99021c1b0ce900c5c11b842833a011d8&scene=21#wechat_redirect)

[用 Verdi 调试宏定义，真的不要太好用](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483784&idx=1&sn=0c2c3307eae8ed78a00245ffc5104b42&scene=21#wechat_redirect)

[谁动了我的信号：波形上看不出的 force，Verdi 一眼看穿](https://mp.weixin.qq.com/s?__biz=MzY4NzQ4MTY3NQ==&mid=2247483710&idx=1&sn=893744fe961f70395c8b5df444c54f51&scene=21#wechat_redirect)

> 一笔 AXI 写事务，五根通道、十几拍握手。在信号级波形里，你得把 AWVALID、WVALID、BVALID 的沿一个个数出来，再人肉对齐 ID——这笔是第几笔？响应回来了没有？数到第三笔眼睛就花了。Verdi 的协议调试模式（Protocol Debug Mode）干的事就一件：把这堆波形还原成"一笔一笔的事务"，让你直接看 transaction，而不是看信号。

## 20.1 写在最前

这篇就把这条路从头到尾走一遍：开关怎么打、模式怎么进、事务视图怎么读、表格怎么过滤统计、最后怎么从一笔异常事务一路下钻到 RTL。

## 20.2 为什么需要 Protocol Debug Mode

先看信号级 debug 的日常。以 AXI 为例：一笔 burst 16 的写事务，AW 通道一拍、W 通道十六拍、B 通道一拍，中间还插着别的 ID 的乱序事务。想确认"这笔写完了没有、响应是不是 SLVERR"，你得在波形上把五根通道的沿全对齐一遍。Synopsys 官博的原话是：传统 debug 靠"波形 + log + 文档"松散拼凑，串行协议里人肉解码 packet 几乎不可行 [1]。

Protocol Debug Mode 换了个抽象层：FSDB 里存的不只是信号跳变，还有一笔笔带属性的事务（transaction）。地址、burst 类型、ID、响应，全是事务的字段；transfer、transaction、packet 分层组织，点父事务，子事务全部高亮 [1]。

![](VCS_VERDI_AI_assets/image-0209.jpg)

## 20.3 开工前先把开关打对

这是最容易翻车的一步：事务不会自己爬进 FSDB。协议调试模式依赖 Synopsys VC VIP（SVT 系列）在仿真时把事务录下来，开关少一个，打开模式就是一片空白。官方文档在 $VERDI\_HOME/doc 下的 VCApps\_Protocol\_Analyzer.pdf 和 UVMDebugUserGuide.pdf。

以 PCIe 环境为例，整套开关分两层：

```
# 编译选项
+define+SVT_PCIE_INCLUDE_AC_PA   # 包含 PCIe 的 PA（Protocol Analyzer）内容+define+SVT_FSDB_ENABLE          # VIP 内部信号与事务 dump FSDB-lca -kdb -debug_access          # -kdb 生成 KDB，别漏# 仿真选项+svt_enable_pa=FSDB              # 使能 Protocol Analyzer，事务写进 FSDB
```

两个开关各管一段：SVT\_FSDB\_ENABLE 管"录"，svt\_enable\_pa 管"整理成协议事务"。使能之后仿真结束会多出 \*xml 文件，VIP 的 transaction 也自动进了 FSDB。AMBA 系（AXI/AHB/ACE/CHI）同理由对应 VIP 提供事务流——Synopsys 的 AMBA 全家桶（CHI、ACE、AXI、AHB、APB）都原生集成了 Protocol Analyzer [2]。

想先跑通再集成？用 dw\_vip\_setup 拉一个 VIP 自带 example（比如 amba\_svt/tb\_axi\_svt\_uvm\_basic\_sys），十分钟验证环境没问题再接 DUT——注意 example 自带的编译脚本默认没带 -kdb，要自己补。

![](VCS_VERDI_AI_assets/image-0210.jpg)

## 20.4 打开协议调试模式

## 20.5 在环境配置文件中找到开启VIP输出：master和slave的配置都要设enable\_xml\_gen=1。

```
verdi -dbdir simv.daidir -ssf sim.fsdb &
# 进 Verdi 后：Window → Protocol Debug Mode
```

![](VCS_VERDI_AI_assets/image-0211.png)

窗口左边是协议层级树。以 AXI 为例，树里能看到例化的AXI VIP数量、Transactions 等节点，把想看的节点右键拖到右边的时间轨上，这一层的活动就按时间铺开了。

![](VCS_VERDI_AI_assets/image-0212.png)

窗口里还有个 Protocols Tab，直接挂协议文档，查字段含义不用切出去翻 spec（默认在 Verdi 内打开，也可以配成外部浏览器）。

![](VCS_VERDI_AI_assets/image-0213.png)

![](VCS_VERDI_AI_assets/image-0214.jpg)

## 20.6 事务视图怎么读

时间轨上的事务不是平铺的一锅粥，是分层的。Synopsys 官博讲得很清楚：transfer、transaction、packet 三层父子关系，点中父事务，它旗下所有关联的子事务、packet 一起高亮——交织在一起的流量瞬间被"按家谱"拆开 [1]。

读视图时盯三个东西：

1. 属性列：每笔事务挂着协议感知的属性——地址、数据、ID、burst、响应，点开事务详情全在 [2]。

   ![](VCS_VERDI_AI_assets/image-0215.png)
2. 错误标注：errors 和 warnings 直接标在对应事务上，SLVERR、协议违规一眼定位，不用自己比对时序 [1]。
3. 时间联动：事务视图和 nWave 共用一条时间轴，点事务，波形光标跟过去；选波形上的事务块，视图里对应行高亮 [1]。

重叠事务（overlapping transactions）也能在视图里直接看到并发关系——多 master 打同一片地址时，谁先谁后、谁挤了谁，视图上一目了然 [2]。

## 20.7 联动 debug：从异常事务到 RTL

最后把整条链路串起来，这才是协议调试模式的完全体：

1. 在事务视图里过滤出响应异常的事务（比如 SLVERR、ERROR 标注的）；
2. 点中它——开了 Sync Signal Selection（两个窗口上那个同步图标，两边都要点亮）之后，nWave 自动跳到对应时间区间并选中相关事务块；反向在波形里选事务，表格里对应行也会高亮；
3. 在波形上确认信号级细节，再顺着信号 Driver / Load 一路下钻到 RTL。

![](VCS_VERDI_AI_assets/image-0216.png)

Sync Signal Selection

事务级定位"哪一笔"，信号级确认"哪个沿"，RTL 级回答"为什么"。三层各管一段，切换成本几乎为零。

![](VCS_VERDI_AI_assets/image-0217.jpg)

## 20.8 翻车现场速查表

| 翻车现象 | 大概率原因 | 怎么救 |
| --- | --- | --- |
| Protocol Debug Mode 打开一片空白 | 仿真没加 +svt\_enable\_pa=FSDB，FSDB 里根本没有协议事务 | 补开关重跑仿真，确认生成了 \*xml |
| 有信号没事务，VIP 内部啥也没录 | 漏了 +define+SVT\_FSDB\_ENABLE | 加宏重新编译——改宏必须重编，第 20 篇的老话 |
| Verdi 起不来，或设计视图关联不上 | 编译没带 -kdb，VIP example 默认就没带 | 编译选项补 -kdb -lca -debug\_access |
| 事务缺胳膊少腿，拼不出完整一笔 | dump 范围没盖住 VIP 所在层次，部分通道没录上 | 检查 fsdbDumpvars 的范围参数，把 VIP 实例整层包进去 |
| 属性对不上、解析报协议错 | VIP 配置的协议版本和 DUT 实际不一致（AXI3/AXI4 混用之类） | 核对 VIP configuration 与对应版本 user guide |
| 表格里点了半天，波形纹丝不动 | Sync Signal Selection 只点了一边，或两边都没点 [1] | Transaction Analyzer 和 nWave 两边的同步图标都点亮 |

## 20.9 写在最后

Protocol Debug Mode 的核心就一句话：让 VIP 在仿真时把账记好，debug 时你翻账而不是数拍。开关（SVT\_FSDB\_ENABLE + svt\_enable\_pa=FSDB + -kdb）是门票，Window → Protocol Debug Mode 是大门，分层事务视图、Transaction Analyzer 过滤统计、Sync 联动下钻是里面的三进院子。门都不难进，难的是第一次知道门在哪。

参考：

[1] Boost Debug Productivity of Serial Protocols https://www.synopsys.com/blogs/chip-design/boost-debug-productivity-serial-protocols.html

[2] Reusable and Scalable Verification Solutions for Designing AI/ML SoCs
