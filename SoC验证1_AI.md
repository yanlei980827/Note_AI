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
[6. 门级后仿真满屏X，到底是真时序问题还是仿真误报？](#6-门级后仿真满屏x到底是真时序问题还是仿真误报)  
　　[6.1 问题](#61-问题)  
[7. 数字芯片前后端交互过程中，前端的潜在十大盲区](#7-数字芯片前后端交互过程中前端的潜在十大盲区)  
　　　　[7.0.1 功能仿真过了，时序就能收敛？](#701-功能仿真过了时序就能收敛)  
　　　　[7.0.2 组合逻辑里的 latch 和组合环，仿真里「看着挺正常」](#702-组合逻辑里的-latch-和组合环仿真里看着挺正常)  
　　　　[7.0.3 时钟能在 RTL 里「造」](#703-时钟能在-rtl-里造)  
　　　　[7.0.4 跨时钟域，就是「打两拍」三个字](#704-跨时钟域就是打两拍三个字)  
　　　　[7.0.5 复位随便接，后端拿它没办法](#705-复位随便接后端拿它没办法)  
　　　　[7.0.6 SDC 是后端的事，跟我没关系？](#706-sdc-是后端的事跟我没关系)  
　　　　[7.0.7 DONT\_TOUCH 和 KEEP\_HIERARCHY，保护的是边界还是枷锁](#707-dont_touch-和-keep_hierarchy保护的是边界还是枷锁)  
　　　　[7.0.8 面积和功耗，不是综合工具一个人的事](#708-面积和功耗不是综合工具一个人的事)  
　　　　[7.0.9 DFT 轮不到前端操心？可测性是写出来的](#709-dft-轮不到前端操心可测性是写出来的)  
　　　　[7.0.10 STA 过了就能 tapeout？签核是一场围攻](#7010-sta-过了就能-tapeout签核是一场围攻)  
[8. \[VT & Corner对收timing的影响\]](#8-vt-corner对收timing的影响)  
[9. 把时间还给场景：验证自动化的下一站](#9-把时间还给场景验证自动化的下一站)  
　　[9.1 地基已经打牢](#91-地基已经打牢)  
　　[9.2 Case不再是写代码，而是配场景](#92-case不再是写代码而是配场景)  
　　[9.3 Scoreboard从数据比对变成业务规则检查](#93-scoreboard从数据比对变成业务规则检查)  
　　[9.4 验证工程师的新角色：场景专家](#94-验证工程师的新角色场景专家)  
　　[9.5 下一步：流程自动化运转](#95-下一步流程自动化运转)  
[10. 响应 — AHB 读写与 Bidirectional Driver](#10-响应-ahb-读写与-bidirectional-driver)  
　　[10.1 目录](#101-目录)  
　　[10.2 Bidirectional Non-Pipelined 模式](#102-bidirectional-non-pipelined-模式)  
　　　　[10.2.1 Cookbook 的分类](#1021-cookbook-的分类)  
　　　　[10.2.2 为什么需要 response](#1022-为什么需要-response)  
　　[10.3 Response 回传机制](#103-response-回传机制)  
　　　　[10.3.1 两种回传方式](#1031-两种回传方式)  
　　　　[10.3.2 REQ/RSP 类型参数化](#1032-reqrsp-类型参数化)  
　　[10.4 AHB 协议速览](#104-ahb-协议速览)  
　　　　[10.4.1 信号列表](#1041-信号列表)  
　　　　[10.4.2 HTRANS 编码](#1042-htrans-编码)  
　　　　[10.4.3 HBURST 类型](#1043-hburst-类型)  
　　　　[10.4.4 HRESP 编码](#1044-hresp-编码)  
　　　　[10.4.5 单笔写时序](#1045-单笔写时序)  
　　　　[10.4.6 单笔读时序](#1046-单笔读时序)  
　　　　[10.4.7 Wait State](#1047-wait-state)  
　　[10.5 实战：AHB Master VIP](#105-实战ahb-master-vip)  
　　　　[10.5.1 ahb\_transaction 定义](#1051-ahb_transaction-定义)  
　　　　[10.5.2 ahb\_driver 实现](#1052-ahb_driver-实现)  
　　　　[10.5.3 ahb\_monitor 实现](#1053-ahb_monitor-实现)  
　　　　[10.5.4 ahb\_master\_agent](#1054-ahb_master_agent)  
　　　　[10.5.5 ahb\_write\_seq / ahb\_read\_seq](#1055-ahb_write_seq-ahb_read_seq)  
　　　　[10.5.6 ahb\_config 定义](#1056-ahb_config-定义)  
　　　　[10.5.7 在 env 中实例化](#1057-在-env-中实例化)  
　　　　[10.5.8 验证要点](#1058-验证要点)  
　　[10.6 小结](#106-小结)  
[11. 如何更灵活地控制UVM的消息输出](#11-如何更灵活地控制uvm的消息输出)  
　　[11.1 怎么使用UVM的消息输出功能](#111-怎么使用uvm的消息输出功能)  
　　[11.2 uvm\_info](#112-uvm_info)  
　　[11.3 uvm\_warning](#113-uvm_warning)  
　　[11.4 uvm\_error](#114-uvm_error)  
　　[11.5 uvm\_fatal](#115-uvm_fatal)  
　　[11.6 UVM report输出消息的原理](#116-uvm-report输出消息的原理)  
　　[11.7 severity重载判断](#117-severity重载判断)  
　　[11.8 verbosity判断](#118-verbosity判断)  
　　[11.9 callback机制](#119-callback机制)  
　　[11.10 uvm\_warning、uvm\_error、uvm\_fatal如何降为uvm\_info](#1110-uvm_warninguvm_erroruvm_fatal如何降为uvm_info)  
　　[11.11 命令行参数重载](#1111-命令行参数重载)  
　　[11.12 set\_report\_severity\_id\_override重载](#1112-set_report_severity_id_override重载)  
　　[11.13 callback机制](#1113-callback机制)  
　　[11.14 uvm\_info冗余度修改](#1114-uvm_info冗余度修改)  
　　[11.15 命令行参数](#1115-命令行参数)  
　　[11.16 组件函数](#1116-组件函数)  
　　[11.17 callback机制](#1117-callback机制)  
[12. 握手 — 让 APB Master VIP 动起来](#12-握手-让-apb-master-vip-动起来)  
　　[12.1 目录](#121-目录)  
　　[12.2 Seq-Sqr-Drv 握手机制](#122-seq-sqr-drv-握手机制)  
　　　　[12.2.1 两种通信方式](#1221-两种通信方式)  
　　　　[12.2.2 三者分工](#1222-三者分工)  
　　　　[12.2.3 代码层面发生了什么](#1223-代码层面发生了什么)  
　　　　[12.2.4 宏展开](#1224-宏展开)  
　　　　[12.2.5 Hook 回调](#1225-hook-回调)  
　　[12.3 Sequencer 仲裁机制](#123-sequencer-仲裁机制)  
　　　　[12.3.1 仲裁队列](#1231-仲裁队列)  
　　　　[12.3.2 Lock 与 Grab](#1232-lock-与-grab)  
　　[12.4 Unidirectional Non-Pipelined 模式](#124-unidirectional-non-pipelined-模式)  
　　　　[12.4.1 Cookbook 的分类](#1241-cookbook-的分类)  
　　　　[12.4.2 为什么 APB 适合这个模式](#1242-为什么-apb-适合这个模式)  
　　[12.5 实战：APB Master VIP 扩展](#125-实战apb-master-vip-扩展)  
　　　　[12.5.1 apb\_driver 实现](#1251-apb_driver-实现)  
　　　　[12.5.2 apb\_master\_sequencer](#1252-apb_master_sequencer)  
　　　　[12.5.3 apb\_write\_sequence](#1253-apb_write_sequence)  
　　　　[12.5.4 连续多笔写](#1254-连续多笔写)  
　　　　[12.5.5 Agent 改为 active 模式](#1255-agent-改为-active-模式)  
　　　　[12.5.6 在 test 中启动 sequence](#1256-在-test-中启动-sequence)  
　　　　[12.5.7 验证要点](#1257-验证要点)  
　　[12.6 小结](#126-小结)  
[13. SOC性能核心真相：Outstanding、总线仲裁、QoS抢占机制全解析](#13-soc性能核心真相outstanding总线仲裁qos抢占机制全解析)  
　　[13.1 别再乱改Outstanding！芯片流水线性能的核心秘密](#131-别再乱改outstanding芯片流水线性能的核心秘密)  
　　[13.2 什么是 Outstanding？](#132-什么是-outstanding)  
　　[13.3 深度1 vs 深度N，直观差距](#133-深度1-vs-深度n直观差距)  
　　[13.4 重点：Outstanding 不是越大越好](#134-重点outstanding-不是越大越好)  
　　[13.5 所有IP都能配置Outstanding吗？](#135-所有ip都能配置outstanding吗)  
　　[13.6 多IP抢DDR：谁来仲裁？是协议还是专用硬件？](#136-多ip抢ddr谁来仲裁是协议还是专用硬件)  
　　[13.7 AXI协议本身，不负责仲裁](#137-axi协议本身不负责仲裁)  
　　[13.8 SOC真正的仲裁主体：两级硬件调度](#138-soc真正的仲裁主体两级硬件调度)  
　　[13.9 硬核关键：仲裁策略是固定的？还是软件可配的？](#139-硬核关键仲裁策略是固定的还是软件可配的)  
　　[13.10 算法参数：全程软件可配置](#1310-算法参数全程软件可配置)  
　　[13.11 终极问题：QoS优先级越高，一定能抢占成功吗？](#1311-终极问题qos优先级越高一定能抢占成功吗)  
　　[13.12 硬件防饥饿机制（最常见）](#1312-硬件防饥饿机制最常见)  
　　[13.13 总线/DDR队列被低优先级IP占满](#1313-总线ddr队列被低优先级ip占满)  
　　[13.14 全局读写调度策略覆盖QoS](#1314-全局读写调度策略覆盖qos)  
　　[13.15 端口带宽配额限制](#1315-端口带宽配额限制)  
　　[13.16 同优先级下，QoS失效](#1316-同优先级下qos失效)  
　　[13.17 多级总线域隔离阻塞](#1317-多级总线域隔离阻塞)  
　　[13.18 核心参数优先级排序：彻底理清调优顺序](#1318-核心参数优先级排序彻底理清调优顺序)  
　　[13.19 全文核心总结（干货浓缩）](#1319-全文核心总结干货浓缩)  
[14. 骨架 — 从 APB Monitor 看懂 UVC 架构](#14-骨架-从-apb-monitor-看懂-uvc-架构)  
　　[14.1 为什么需要 UVC？](#141-为什么需要-uvc)  
　　　　[14.1.1 UVC 开发的基本原则](#1411-uvc-开发的基本原则)  
　　　　[14.1.2 从简单到复杂：UVC 开发的 7 个层次](#1412-从简单到复杂uvc-开发的-7-个层次)  
　　[14.2 UVM Testbench 标准层次](#142-uvm-testbench-标准层次)  
　　[14.3 Agent 架构详解](#143-agent-架构详解)  
　　　　[14.3.1 Active vs Passive](#1431-active-vs-passive)  
　　[14.4 Config Object 模式](#144-config-object-模式)  
　　[14.5 Cookbook 的 VIP 开发关键原则](#145-cookbook-的-vip-开发关键原则)  
　　　　[14.5.1 Package 组织](#1451-package-组织)  
　　　　[14.5.2 Factory 注册](#1452-factory-注册)  
　　　　[14.5.3 Config Object 模式](#1453-config-object-模式)  
　　　　[14.5.4 TLM 松耦合](#1454-tlm-松耦合)  
　　[14.6 Cookbook 推荐的分层复用策略](#146-cookbook-推荐的分层复用策略)  
　　[14.7 实战：APB Monitor VIP](#147-实战apb-monitor-vip)  
　　　　[14.7.1 APB 协议速览](#1471-apb-协议速览)  
　　　　[14.7.2 apb\_transaction 定义](#1472-apb_transaction-定义)  
　　　　[14.7.3 apb\_monitor 实现](#1473-apb_monitor-实现)  
　　　　[14.7.4 apb\_agent 实现](#1474-apb_agent-实现)  
　　　　[14.7.5 apb\_config 定义](#1475-apb_config-定义)  
　　　　[14.7.6 在 env 中实例化](#1476-在-env-中实例化)  
　　[14.8 下篇预告：Seq-Sqr-Drv 握手机制](#148-下篇预告seq-sqr-drv-握手机制)  
[15. Day5：OpenCode调用WMware虚拟机里的EDA工具](#15-day5opencode调用wmware虚拟机里的eda工具)  
[16. 高速接口对接仿真验证？这事比你想的要麻烦得多](#16-高速接口对接仿真验证这事比你想的要麻烦得多)  
　　[16.1 问题从哪里来](#161-问题从哪里来)  
　　[16.2 DUT对接仿真是什么意思](#162-dut对接仿真是什么意思)  
　　[16.3 搭这个环境，坑在哪](#163-搭这个环境坑在哪)  
　　[16.4 这样做能解决什么](#164-这样做能解决什么)  
　　[16.5 最后说一点](#165-最后说一点)  
[17. 芯片架构分析框架（4）— 总线与互连协议验证](#17-芯片架构分析框架4-总线与互连协议验证)  
　　[17.1 VIP checker 全绿之后，还有哪些问题必须自己证明？](#171-vip-checker-全绿之后还有哪些问题必须自己证明)  
　　[17.2 常规验证能覆盖的 L1 Bug](#172-常规验证能覆盖的-l1-bug)  
　　[17.3 那些酿成事故的大坑](#173-那些酿成事故的大坑)  
　　　　[17.3.1 Bug 1：Write data 先于 write address 到达——死锁](#1731-bug-1write-data-先于-write-address-到达死锁)  
　　　　[17.3.2 Bug 2：Outstanding 打满之后的吞吐量断崖](#1732-bug-2outstanding-打满之后的吞吐量断崖)  
　　　　[17.3.3 Bug 3：Write interleaving 的数据粘合](#1733-bug-3write-interleaving-的数据粘合)  
　　　　[17.3.4 Bug 4：PCIe 虚拟通道的流控饿死](#1734-bug-4pcie-虚拟通道的流控饿死)  
　　　　[17.3.5 Bug 5：链路断开恢复时重传缓存未清空](#1735-bug-5链路断开恢复时重传缓存未清空)  
　　[17.4 AXI → PCIe → 任何协议](#174-axi-pcie-任何协议)  
　　[17.5 总结](#175-总结)  
[18. 认识soc中的link.ld和start.s](#18-认识soc中的linkld和starts)  
　　[18.1 整体关系](#181-整体关系)  
　　[18.2 start.s 作用 + 语法规范](#182-starts-作用-语法规范)  
　　[18.3 声明全局入口](#183-声明全局入口)  
　　[18.4 link.ld 链接脚本 作用 + 语法规范](#184-linkld-链接脚本-作用-语法规范)  
　　[18.5 两者联动核心流程](#185-两者联动核心流程)  
　　[18.6 一句话总结](#186-一句话总结)  
　　[18.7 link.ld 链接脚本（完整可直接用）](#187-linkld-链接脚本完整可直接用)  
　　[18.8 start.s 启动汇编（RISC-V 标准裸机启动](#188-starts-启动汇编risc-v-标准裸机启动)  
　　[18.9 关键语法 & 作用极简说明](#189-关键语法-作用极简说明)  
　　[18.10 配套 Makefile 编译命令（可直接用）](#1810-配套-makefile-编译命令可直接用)  
　　[18.11 使用修改指引](#1811-使用修改指引)  
　　[18.12 link.ld 官方规范（GNU LD 链接脚本）](#1812-linkld-官方规范gnu-ld-链接脚本)  
　　[18.13 start.s 官方规范（GAS 汇编 + RISC-V/ARM 架构）](#1813-starts-官方规范gas-汇编-risc-varm-架构)  
[19. \[芯片前仿真中的两个重要参数\]](#19-芯片前仿真中的两个重要参数)  
　　[19.1 -notimingcheck:](#191-notimingcheck)  
　　[19.2 区别与联系：](#192-区别与联系)  
[20. run_test 跑起来了，仿真却一直不结束？【SoCV3.0实战教程 第21讲】](#20-run_test-跑起来了仿真却一直不结束socv30实战教程-第21讲)  
[21. 芯片验证这件事，做到位了才叫干活，做不到位只是在交差](#21-芯片验证这件事做到位了才叫干活做不到位只是在交差)  
　　[21.1 验证工程师最容易踩的坑](#211-验证工程师最容易踩的坑)  
　　[21.2 验证用例，应该怎么组织？](#212-验证用例应该怎么组织)  
　　[21.3 一个让团队很难受的真相](#213-一个让团队很难受的真相)  
　　[21.4 最后说一句](#214-最后说一句)  
[22. \[SoC验证\]UVM环境和C环境的融合](#22-soc验证uvm环境和c环境的融合)  
　　[22.1 UVM验证环境](#221-uvm验证环境)  
　　[22.2 C语言验证环境](#222-c语言验证环境)  
　　[22.3 UVM环境和C环境的融合](#223-uvm环境和c环境的融合)  
[23. 芯片验证为什么需要UVM与C语言协同](#23-芯片验证为什么需要uvm与c语言协同)  
[24. SoC（10）：SoC 是怎么“醒来”的？](#24-soc10soc-是怎么醒来的)  
　　[24.1 SoC 启动到底要解决什么问题？](#241-soc-启动到底要解决什么问题)  
　　[24.2 第一步：上电复位，让 SoC 回到确定状态](#242-第一步上电复位让-soc-回到确定状态)  
　　[24.3 第二步：处理器从复位向量取第一条指令](#243-第二步处理器从复位向量取第一条指令)  
　　[24.4 第三步：通过存储映射找到启动代码](#244-第三步通过存储映射找到启动代码)  
　　[24.5 第四步：Boot ROM 执行最小启动逻辑](#245-第四步boot-rom-执行最小启动逻辑)  
　　[24.6 第五步：完成存储空间重映射](#246-第五步完成存储空间重映射)  
　　[24.7 第六步：初始化栈、异常向量和中断系统](#247-第六步初始化栈异常向量和中断系统)  
　　[24.8 第七步：初始化缓存，但不能乱开](#248-第七步初始化缓存但不能乱开)  
　　[24.9 第八步：Bootloader 接管，初始化更完整的系统](#249-第八步bootloader-接管初始化更完整的系统)  
　　[24.10 第九步：操作系统内核启动](#2410-第九步操作系统内核启动)  
　　[24.11 完整 SoC 启动流程总结](#2411-完整-soc-启动流程总结)  
　　[24.12 结语：SoC 启动的本质](#2412-结语soc-启动的本质)  
[25. 验证测试用例的通用框架：12种值得构造的测试用例类型（7735字）](#25-验证测试用例的通用框架12种值得构造的测试用例类型7735字)  
　　[25.1 通用框架：12种测试用例类型，怎么用在芯片验证里](#251-通用框架12种测试用例类型怎么用在芯片验证里)  
　　　　[25.1.1 从"功能对不对"开始，但不能止步于此](#2511-从功能对不对开始但不能止步于此)  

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

---

# 6. 门级后仿真满屏X，到底是真时序问题还是仿真误报？

> 来源：https://mp.weixin.qq.com/s/2UG1j_jWmUlswCuMBjRzow
> 作者：景老师
> update 2026/12/26 09 : 44
> **已截图**

景芯答疑 · 验证篇


## 6.1 问题

很多同学第一次跑SDF反标的门级后仿真，都会经历一次心理冲击：波形窗口从某个时刻开始一片通红，X像病毒一样往外扩，几级逻辑之后整个SoC都"死"了。这个X的制造者，是单元库specify块里的$setuphold/$recrem检查时序——一旦建立或保持时间被违反，检查语句末端的notifier寄存器翻转，触发器输出被强制置X。这是仿真器在模拟亚稳态：数据在时钟窗口内变化，Q到底采到0还是1物理上不确定，干脆给你X。问题是仿真不像真芯片那样50%概率蒙对一个值，X会沿组合逻辑无条件传播，与门或门都救不回来。但注意，满屏违例不等于芯片真有时序问题：同步器的第一级寄存器，D端本来就是异步输入，违例是它的工作常态；异步复位同步释放的路径，recovery/removal违例也常常在预期之内；还有PT里早已set\_false\_path的路径。这些"该违"的违例，却同样会触发notifier把X泼出去。

![](SoC验证1_AI_assets/image-0027.png)

景芯验证课上，学员对着Verdi里一条红到底的X链追到源头，发现起点只是同步器输入上一拍0.01ns的setup违例。那么问题就来了：**面对满屏的timing violation和X，怎么快速分清哪些必须修、哪些可以放，X又该怎么"止血"？**

📌 详细解答与工程实现细节，参见【全栈芯片工程师】知识星球

![](SoC验证1_AI_assets/image-0028.jpg)

![](SoC验证1_AI_assets/image-0029.jpg)

---

# 7. 数字芯片前后端交互过程中，前端的潜在十大盲区

> 来源：https://mp.weixin.qq.com/s/hq_qggP1rDlNjeVh5ahXqw
> 作者：JackXu
> update 2026/12/26 09 : 46

一家之言，仅供参考。

01. 代码与结构的盲区

02. 时钟与复位的盲区

03. 约束、DFT 与签核

01. BLIND SPOT 01

### 7.0.1 功能仿真过了，时序就能收敛？

这是最常见、也最根深蒂固的一个。前端的成就感来自「波形对了」，觉得功能正确就等于设计完成。但综合器不是翻译器，它是带约束的优化器——你写的每一行 RTL，都对应着一条物理路径，路径有多长，直接决定这颗芯片能跑多快。

一个 32 位地址比较器，前端写成 if (addr == 32'hFFFF\_FFFF)，觉得就是个判断。后端一看，32 位全等比较综合出来是一棵 32 输入的与树，五级逻辑，正好压在关键路径上，频率直接掉了一截。前端改写成「先比高位、再逐级细化」的优先级结构，同样功能，级数砍掉一半。

几个前端眼里的「普通写法」，后端眼里全是雷：

· 长的 if-else if 链，综合出来是优先级 mux 链，级数跟着分支数走；互斥条件用 case 才是并行 mux，级数是 log2。

· 变量移位（桶形移位器）很贵，能用常量移位就别用变量。

· 加减法不留进位位，N 位加 N 位结果还是 N 位，溢出静默丢位——功能仿真可能碰不到，硅上必现。

判断标准其实就一句：写代码的时候，心里要有「这条路径有几级逻辑」这根弦。

综合完看最差负裕量（WNS），如果一串违例路径都落在同一个算术模块上，那不是后端没调好，是 RTL 该切流水了。

![](SoC验证1_AI_assets/image-0030.png)

02. BLIND SPOT 02

### 7.0.2 组合逻辑里的 latch 和组合环，仿真里「看着挺正常」

第二个和第一个是一对孪生兄弟。前端写完 always @(\*)，仿真波形漂亮，一到综合就蹦出一堆 latch 警告，或者 STA 直接报组合环。

latch 怎么来的？组合块里没写全——case 少了 default、if 少了 else，或者写了 a = a 这种自持赋值，综合器就给你补一个锁存器。很多前端觉得「latch 嘛，能有啥事」。后端会觉得头疼：latch 是电平敏感，时序分析窗口是透明的，setup/hold 都不好算，扫描测试也麻烦。

![](SoC验证1_AI_assets/image-0031.png)

更隐蔽的是组合环。前端写 assign valid = has\_data && ready，而 ready 又是根据 valid 组合算出来的。仿真里因为事件驱动加 delta 周期，这个环被掩盖了，波形看着「挺正常」。到了硅上，这就是一个可能振荡的竞争冒险，STA 直接报 loop，后端没法收敛。

![](SoC验证1_AI_assets/image-0032.jpg)

防这两样其实有很机械的习惯：

· 组合块第一句给所有输出赋默认值，case 必写 default，if 必写 else。

· Lint 打开 latch-inference、case-missing-default 规则，别等综合才报。

· 握手记住一条铁律：ready 可以组合依赖 valid，但 valid 绝不能组合依赖 ready。画一张图，看有没有 A.valid → B.ready → B.valid → A.ready 的圈。

仿真里的「没问题」，很多时候只是「没在那个时刻打扰到它」。硬件不看仿真，硬件看电压和时间。

03. BLIND SPOT 03

### 7.0.3 时钟能在 RTL 里「造」

这条是后端最怕的礼物。前端为了省事，随手就写：

assign gated\_clk = clk & enable;always @(posedge clk1 or posedge clk2) ...

第一句是手写门控时钟。enable 不是跟时钟对齐的，它可能在时钟高电平期间突然翻转，与门输出就冒出一个很窄的毛刺。后面的触发器要是逮到这个毛刺，时序当场乱掉。更麻烦的是，这棵时钟树上多了组合逻辑，skew 不可控、hold 违例救不回来——后端对着这样的网表，是真的束手无策。

第二句双沿/双时钟 always，压根不可综合。

正确的做法只有一条：时钟只从时钟源来，RTL 里不造时钟。分频、门控、时钟切换，一律例化标准单元——ICG、clock mux、clock divider。而且好消息是，你根本不用手写：综合工具看到 if (enable) q <= d; 这种友好写法，会自动推断成带锁存器的无毛刺门控时钟单元。你要做的就是把使能写在数据赋值上，而不是去碰时钟线。

数据路径上你可以大胆写，时钟路径上你要像拆炸弹一样小心。后端不怕你逻辑多，怕你动时钟。

![](SoC验证1_AI_assets/image-0033.png)

04. BLIND SPOT 04

### 7.0.4 跨时钟域，就是「打两拍」三个字

前端一说 CDC，十有八九就是「打两拍」。但打两拍只适用于单 bit 电平信号，而且它降低的只是亚稳态概率，不保证任何别的东西。把它当成万能药，就出事了。一个 8 位命令总线从慢域到快域，前端给每一位都打了两拍。结果接收端采到的是个「嵌合体」——有的位来自旧命令，有的位来自新命令，因为每个同步器的延迟是概率性的，根本不在同一拍。功能仿真跑一百遍都不一定复现，上板偶发错，查了半个月。

多 bit 信号跨时钟域，各有各的规矩：

· 单 bit 电平：两级同步器，够用。

· 单 bit 脉冲：先展宽，同步后边沿还原；或者用 toggle 加握手。直接同步脉冲会漏采。

· 多 bit 计数器：Gray 码 + 两级同步，二进制直接同步必然出嵌合体。

· 多 bit 数据 / 命令：数据保持稳定 + 单 bit 握手，或者异步 FIFO（Gray 指针 + 同步器）。

· 重汇聚（reconvergence）：多路各自同步后再组合，可能组合出错误结果——这个静态 CDC 工具才能查出来。

还有个和后端直接相关的点：同步链上的寄存器如果带 ASYNC\_REG 属性，工具不会复制它——这是对的。有的前端看同步器后面扇出高，想让后端「帮忙复制一下同步器」，这是红线，复制会破坏 CDC 语义。真要降扇出，是在同步链之后再加一级寄存器，让新寄存器去带负载，而不是动同步器本身。

![](SoC验证1_AI_assets/image-0034.png)

05. BLIND SPOT 05

### 7.0.5 复位随便接，后端拿它没办法

复位是前端最随手、后端最头疼的信号。几个常见盲区叠在一起：

一是异步置位、同步释放没做对。异步复位用 always @(posedge clk or negedge rst\_n)，置位即时生效没问题，但释放如果也异步，不同触发器的释放时刻有先后，可能让状态机跑飞。标准做法是异步置位、同步释放——加一个复位同步器，两级触发器把释放沿同步到时钟域。

二是复位进了数据通路。很多人习惯给所有寄存器都复位，包括纯数据通路上的流水级。这其实挡住了综合优化，面积和时序双重损失。经验是：只复位控制位和外部可见状态，数据通路的 flop 尽量不复位。

三是一个 reset 带一万个 flop。这就是高扇出。一个复位寄存器驱动全芯片上万触发器，transition 差、delay 长，后端得插一整棵复位树、加几百个 buffer 才能收住。前端按功能域把 reset 拆成几组、各自复制寄存器驱动，问题当场消失一半——这件事在 RTL 阶段是顺手的事，到了后端就是一轮 ECO。

还有个容易忘的：SRAM 不能复位。SRAM 内容上电是随机的，你写 if (rst) mem[i] <= 0 综合器要么报错，要么生成一棵巨大的 mux。正确做法是靠 valid bit 或软件初始化。

![](SoC验证1_AI_assets/image-0035.png)

06. BLIND SPOT 06

### 7.0.6 SDC 是后端的事，跟我没关系？

约束不是后端的作业，是前端设计意图的翻译。哪些时钟异步、哪些路径是假路径、哪些路径允许跨多个周期——这些只有写设计的人最清楚，后端只能靠猜。猜错了，要么白干，要么漏风险。

综合器很勤奋，你把周期写成一半，它会用面积和功耗去换那一半；你把假路径标错，它会把真该检查的路径放过，风险一路带到硅上。

· set\_false\_path / set\_clock\_groups -asynchronous：标的是「这条路径不按同步采样审判」。漏标则假违例满天飞，错标则漏掉真风险。同步器内部的两级之间，不能标 false path——这是经常被标错的地方。

· set\_multicycle\_path：数据允许 N 个周期到达，但使能必须真的每 N 拍才开。使能没对齐，标了就是功能错。

· set\_ideal\_network 的坑：把整棵时钟树当理想网络，综合阶段当然轻松，CTS 之后延迟全回来，前后端数字对不上。ideal 只适合在建模阶段用，不能当最终结果。

前端不需要写全套 SDC，但你得把「这份设计里哪些是异步域、哪些路径天然不走同步、接口时序什么要求」讲清楚。讲不清楚，给后端交付的约束就是一份猜出来的考卷。

07. BLIND SPOT 07

### 7.0.7 DONT\_TOUCH 和 KEEP\_HIERARCHY，保护的是边界还是枷锁

前端为了模块边界清晰、为了保住某个信号，很喜欢加属性。但加错了，就是在给后端上枷锁。

先说 DONT\_TOUCH。它把单元彻底冻住——综合的物理优化、fanout 复制、retiming 全都动不了。很多人为了保住复制出来的寄存器，顺手就加它。问题是后端基于布局想再优化一次、挪一挪，都动不了。正确姿势是用 KEEP：它保住「这个单元存在」，但不阻止后续优化。一个保住存在，一个保住一个字都不能改，差别很大。

再说 KEEP\_HIERARCHY。层级锁住之后，驱动和负载被圈在同一个模块里，工具想按层级把高扇出负载拆开复制，就复制不了。前端为了代码可读性加的层级约束，到了综合阶段正好挡住优化——这就是为什么有些事必须前后端一起看。

每一个 DONT\_TOUCH 都是一张欠条，后端拿着它在物理阶段连本带利地还。

加之前先问一句：我是真的要它一个字都不能动，还是只想让它别被优化掉？

08. BLIND SPOT 08

### 7.0.8 面积和功耗，不是综合工具一个人的事

前端常觉得面积功耗是综合和后端的事，自己只管功能。但上限在 RTL 阶段就基本定了，后端能靠多阈值、门控、布局优化抠出百分之几，结构性的浪费补不回来。

09. BLIND SPOT 09

### 7.0.9 DFT 轮不到前端操心？可测性是写出来的

扫描链、ATPG、MBIST，这些活看着是 DFT 和后端的，但可测性是前端代码结构决定的。DFT 工具插链时最怕几种结构：不可复位的触发器、组合反馈环、内部三态门、被锁死的时钟。这些恰恰都是前端写出来的。

前端不需要会插扫描链，但得知道：

· 触发器尽量用统一时钟沿、能复位，别写只有置位没有复位的诡异结构。

· 别在芯片内部用三态门，那会给扫描测试添大麻烦。

· 组合反馈环、不可复位的 flop，写代码时就用 Lint 抓出来。

· 门控时钟要在测试模式下能旁路——这靠标准单元的 scan 使能脚，前端用友好写法让工具自动插 ICG，就是在帮 DFT。

可测性是写出来的，不是插出来的。你现在图省事留下的结构，会在 tapeout 前一周准时来找你。

10. BLIND SPOT 10

### 7.0.10 STA 过了就能 tapeout？签核是一场围攻

最后一个盲区，是把「功能仿真过 + STA 过」当成终点。离 tapeout 还远。

签核是一整套多角多维的围攻，少一维都可能翻车：

· MCMM 多角多模式：不是跑一个典型角就完事。慢角建立、快角保持、不同电压温度组合都要过。综合阶段单角收敛，布局后另一个角的保持违例就炸出来。

· 物理验证：DRC、LVS、antenna（天线效应）。天线效应前端几乎不碰，但一条长线连到栅极就会收集电荷，得靠跳线或插二极管修。

· LEC 形式验证：证明 RTL 和网表功能等价。重定时、时钟门控、扫描替换都会改结构，等价检查的约束要同步声明这些改动是预期的。省掉这步，等于允许工具「优化」出另一种芯片。

· IR-drop / EM：电源网格压降、电迁移。前端看不到的供电问题，在后端是实打实的加 PG mesh、加 decap。

· 寄生参数后的真实时序：CTS 时用 ideal wire 模型跑出来的漂亮 skew，进 detail route 加了真实 RC 之后可能翻倍。

仿真过的是功能，STA 过的是时序，签核过的是硅。三者之间，隔着整个物理世界。

![](SoC验证1_AI_assets/image-0036.png)

---

# 8. [VT & Corner对收timing的影响]

> 来源：https://mp.weixin.qq.com/s/8a2IX3RolkYFr96VcEE5tw
> update 2026/12/26 09 : 47

在设计芯片中，，**LVT、ULVT、SVT** 属于 **阈值电压（****Vt****）** 的分类，而 **FF****、****SS****、****TT** 属于 **工艺角（Process Corner）** 的分类。两者都是描述晶体管电气特性的重要维度，但关注点不同。

**一、阈值电压类别：LVT / ULVT / SVT**

    阈值电压（Threshold Voltage, Vt）是晶体管开启所需的最小栅极电压。晶体管的速度和漏电流（功耗）受此直接决定。

|  |  |  |  |
| --- | --- | --- | --- |
| 缩写 | 全称 | 含义 | 特点 |
| SVT | Standard Vt | 标准阈值电压 | 速度适中，漏电（leakage）适中，一般是平衡的默认选项 芯片大部分的常规选择，良好的性能与功耗平衡； |
| LVT | Low Vt | 低阈值电压 | 速度更快（驱动电流大），漏电较大，功耗较大 用于时序较紧，但是兼顾功耗的核心逻辑区域 |
| ULVT | Ultra Low Vt | 超低阈值电压 | 速度最快，但漏电最大，通常只在最关键路径使用 用于CPU/GPU中要求速度更好的时序关键路径 |
| HVT | High VT | 高阈值电压 | 速度最慢，但漏电流最小，静态功耗最低。 用于不需要高频工作的、低功耗休眠的、以及缓解IR-drop的电路模块 |

**二、工艺角（Corner）：****FF****/****SS****/****TT**

    工艺角描述的是**芯片制造过程中的工艺波动**对晶体管速度的影响。由于光刻、掺杂、温度等不可能完全一致，同一批晶圆上不同位置的晶体管性能会有偏差。工艺角定义了这些偏差的极端情况----业界用两个字母组合来表示 NMOS 和 PMOS 的综合性能状态。第一个字母代表 NMOS，第二个字母代表 PMOS。

**字母含义**：

- **S (Slow - 慢速)**：掺杂浓度等导致沟道电流小，开关速度慢。
- **T (Typical - 典型)**：正常的平均工艺状态。
- **F (Fast - 快速)**：开关速度快，但漏电流通常偏大。

**核心组合**：

- **TT (Typical-Typical)**：“典型-典型”。芯片制造的理想中心状态。通常用于评估芯片在典型环境下的平均性能。
- **FF (Fast-Fast)**：“快-快”。工艺偏差导致两类管子都处于最快状态。通常用于评估芯片的**最大功耗**和**动态应力边界**。
- **SS (Slow-Slow)**：“慢-慢”。两类管子都处于最慢状态。通常用于评估芯片在最差情况下的**时序性能**（能否跑到标称频率）。

**三：指导应用**

**后端收timing设计中的使用原则**：

- **SS****corner** 用于检查建立时间（setup time）是否满足——最慢情况下信号能否按时到达。
- **FF****corner** 用于检查保持时间（hold time）是否满足——最快情况下信号会不会太快导致竞争。
- **TT****corner** 用于典型功耗和性能估算。

**结合两者：**

**最坏情况分析 (Worst-Case)**：通常使用 **SS****Corner** 加上高温度、低电压来确保芯片在极端环境下不会因速度慢而出错。

**最好情况分析 (Best-Case)**：通常使用 **FF****Corner** 加上低温度、高电压，来确保芯片不会因为速度过快导致保持时间（Hold Time）违例

但通常较少考虑温度，低压的情况来收timing，只进行上述FF和SS来收。

一句话：LVT/ULVT/SVT/HVT是芯片设计者主动选择的；FF/SS/TT是由于工艺制造被动导致的。

![reCAPTCHA demo: Simple page](SoC验证1_AI_assets/image-0037.jpg)

---

# 9. 把时间还给场景：验证自动化的下一站

> 来源：https://mp.weixin.qq.com/s/_3se1K5ZQ58DD1IGrID1mw
> 作者：萌新来啦
> update 2026/12/26 09 : 50

最近这段时间蛮兴奋的，兴奋的点在于之前想做的事情一点点做成了。

之前我说要把验证分成四部分：验证环境本身、case、scoreboard、连接。现在验证环境加上连接这部分，我一个小时完成了48个AXI slave VIP的例化与连接，已经证实了价值。这一个小时大部分花在了yaml编写上——这块仍有加速的空间，可以套个生成脚本。我们又进一步把连接单独拆出来，将其变为通用连接方式，可以实现所有VIP到RTL、RTL到RTL的连接。

再多实践下没有问题，就该把时间放到流程自动化运转上了。

## 9.1 地基已经打牢

回顾整个路径，我们做了几件关键的事：

UVC module化：把每个协议验证组件封装成独立的module，通过bind按需注入。不同项目之间改改bind列表就行，IP级到SoC级的复用不再是痛点。

环境分层：物理层、协议层、业务层各玩各的，最后通过标准接口组合。谁也不用等谁，开发效率翻倍。

自动连线脚本：我们自己写了一套脚本，只要按规则写好yaml配置（信号名映射、接口类型、时钟域关系），脚本自动搞定环境与RTL的连线。以前几天的工作量，现在一小时搞定48个slave，而且没有人工接线的低级错误。

## 9.2 Case不再是写代码，而是配场景

环境稳定之后，写case的方式彻底变了。我们不从零写sequence了，而是：

通过配置定义行为—— DOM系统让所有UVC参数都能在build阶段通过配置文件加载。一个case就是一组配置参数的组合。

组合有限流程—— 预定义几个标准流程模板（正常读写、中断响应、超时重试），case只需要选流程、传配置。比如测“总线抢占+超时”，配好两个master的优先级和超时阈值就行。

只有特殊业务才手写—— 那些配置搞不定的协议时序违规、跨时钟域异常、复位期间的事务，才需要手写sequence。这类case很少，但都是硬骨头。

效果很明显：通过配置自动生成的通用case占了约七成，两成是在已有配置基础上微调，只有一成需要手写sequence。验证工程师终于能把精力从“造轮子”转移到“想场景”上了。

## 9.3 Scoreboard从数据比对变成业务规则检查

Scoreboard的基础结构我们也标准化了：统一输入输出、reference model接口、错误统计逻辑。剩下的就是填业务规则：

协议级检查：AXI的burst对齐、握手时序、数据完整性。

业务级检查：DMA传输的源地址对不对、加解密结果跟软件仿真是否一致。

覆盖率收集：边比边收功能覆盖点，确保空队列、满队列、异常中断这些边界都跑到了。

工作量取决于芯片业务复杂度，但这正是验证的价值所在——挖出藏在业务逻辑深处的Bug。

## 9.4 验证工程师的新角色：场景专家

当自动化把环境搭建、连线、基础结构都包了之后，验证工程师的角色自然升级了。日常工作变成了：需求分析 → 场景设计 → 配置定义 → 流程固化 → 自动化回归

需求分析：啃spec，摸清每个模块的功能边界、性能指标、异常处理。

场景设计：什么组合最容易炸？哪些边界必须踩？哪个业务流最可能出竞态？

配置定义：把场景翻译成DOM配置，偶尔补点自定义sequence。

流程固化：验证过的场景沉淀成配置模板或脚本，放进团队知识库。

自动化回归：一键跑所有case，失败了自动定位到配置项或断言违反点。

好处很直接：验证工程师不再被环境问题拖累，100%的精力都砸在芯片业务上。团队积累的场景库越来越厚，新人来了看看配置文件和业务规则就能上手。

## 9.5 下一步：流程自动化运转

现在连接这块已经打通了，48个slave一小时搞定，而且连接方式通用化了。接下来就是把整个流程串起来，让它自动运转。比如：

自动生成场景配置：给个spec关键词，工具推荐覆盖点和配置组合。

智能故障定位：case挂了，自动分析波形日志，猜根因和修复方向。

覆盖率闭环：实时盯着覆盖率空洞，动态生成缺失场景的case配置。

这些事还需要打磨，但方向很清楚：让机器干机器擅长的重复活，让人干人擅长的创造性活。

---

验证自动化的终点不是取代验证工程师，而是把他们从重复劳动里捞出来，扔到真正有挑战的业务问题面前。每天琢磨的不再是“怎么连这根线”，而是“这个场景会不会漏掉”。

---

# 10. 响应 — AHB 读写与 Bidirectional Driver

> 来源：https://mp.weixin.qq.com/s/WntLXtJv4LsqtV5ZFz2GJw
> 作者：福尔摩芯
> update 2026/12/26 09 : 56

> “
>
> APB 的 Driver 是"发完就走"——驱动完信号，调 `item_done()`，完事。但 AHB 不一样，Slave 会返回数据（读操作）和状态（HRESP），Driver 需要把这些信息带回给 Sequence。这种模式叫 **Bidirectional Driver**。

---

## 10.1 目录

1. Bidirectional Non-Pipelined 模式
2. Response 回传机制
3. AHB 协议速览
4. 实战：AHB Master VIP

---

## 10.2 Bidirectional Non-Pipelined 模式

### 10.2.1 Cookbook 的分类

上篇说过，UVM Cookbook 把总线驱动模式分了几类。APB 是 Unidirectional Non-Pipelined，AHB 在非流水线模式下是 **Bidirectional Non-Pipelined**。

两个关键词：

- **Bidirectional**：双向通信。Driver 发请求，Slave 返回响应。Driver 需要把响应带回给 Sequence。
- **Non-Pipelined**：一次一笔。上一笔传输完成（拿到 response）后，下一笔才开始。

对比 APB：

| 特性 | APB | AHB（非流水线） |
| --- | --- | --- |
| 方向 | 单向 | 双向 |
| Response | 可选（driver 可采 PRDATA 带回，也可让 monitor 采） | 必须（driver 采 HRDATA/HRESP 带回） |
| 握手 | get\_next\_item / item\_done | get\_next\_item / item\_done(rsp) |

### 10.2.2 为什么需要 response

APB 的读操作，Driver 可以采样 PRDATA 带回给 Sequence，也可以不采——让 Monitor 去采，Sequence 只管发交易。两种做法都行，看需求。

但 AHB 不一样。Sequence 发一笔读交易，通常需要知道 Slave 返回了什么数据。比如：

- 读寄存器值，根据值决定下一步操作
- 读 DMA 状态，判断传输是否完成
- 读 FIFO 数据，验证内容正确性

所以 AHB 的 Driver 必须把 response 带回来。

---

## 10.3 Response 回传机制

### 10.3.1 两种回传方式

UVM 提供两种方式把 response 从 Driver 传回 Sequence：

**方式一：item\_done(rsp)**

```
// Driver 端
seq_item_port.get_next_item(req);
drive_transfer(req);
seq_item_port.item_done(rsp);  // 把 response 放入 response queue

// Sequence 端
start_item(req);
finish_item(req);              // 阻塞，等 item_done
get_response(rsp);             // 可选：需要读取 response 时才调
```

**方式二：put(rsp)**

```
// Driver 端
seq_item_port.get_next_item(req);
drive_transfer(req);
seq_item_port.put(rsp);  // 主动 put response

// Sequence 端
start_item(req);
finish_item(req);
get_response(rsp);
```

两种方式的区别：

| 方式 | 时机 | 特点 |
| --- | --- | --- |
| item\_done(rsp) | 驱动完成后 | 标准流程，一个 item\_done 同时通知完成和传递 response |
| put(rsp) | 驱动过程中 | 可以在驱动过程中多次 put，适合需要中间结果的场景 |

AHB 用第一种就够了——驱动完地址 phase 和 data phase，拿到 HRDATA 和 HRESP，打包成 response，通过 `item_done(rsp)` 带回。如果 sequence 需要读取数据，再调 `get_response`。

### 10.3.2 REQ/RSP 类型参数化

UVM 的 sequence 和 driver 支持两个类型参数：

```
class ahb_sequence extends uvm_sequence #(ahb_transaction, ahb_response);
class ahb_driver extends uvm_driver #(ahb_transaction, ahb_response);
class ahb_sequencer extends uvm_sequencer #(ahb_transaction, ahb_response);
```

第一个是 REQ（请求），第二个是 RSP（响应）。

**单参数 vs 双参数：**

- **单参数**`uvm_sequence #(ahb_transaction)`：req 和 rsp 是同一个类型，甚至同一个对象。`item_done(req)` 把 req 放入 response queue，`get_response(req)` 取出的还是那个 req。
- **双参数**`uvm_sequence #(ahb_transaction, ahb_response)`：req 和 rsp 是不同类型。`item_done(rsp)` 放入 rsp 对象，`get_response(rsp)` 取出 rsp 对象。

单参数够用就用单参数，简单。需要 response 有额外字段（比如 error 标志）时，用双参数。

---

## 10.4 AHB 协议速览

### 10.4.1 信号列表

| 信号 | 方向 | 说明 |
| --- | --- | --- |
| HADDR | Master → Slave | 地址 |
| HTRANS | Master → Slave | 传输类型（IDLE/NONSEQ/SEQ/BUSY） |
| HWRITE | Master → Slave | 1=写，0=读 |
| HSIZE | Master → Slave | 传输大小（byte/halfword/word） |
| HBURST | Master → Slave | 突发类型（SINGLE/INCR/WRAP） |
| HWDATA | Master → Slave | 写数据 |
| HRDATA | Slave → Master | 读数据 |
| HREADY | Slave → Master | 传输完成（1=完成，0=等待） |
| HRESP | Slave → Master | 响应状态（OKAY/ERROR） |

### 10.4.2 HTRANS 编码

| 值 | 名称 | 含义 |
| --- | --- | --- |
| 2'b00 | IDLE | 空闲，不传输 |
| 2'b01 | BUSY | 忙，突发传输中暂停 |
| 2'b10 | NONSEQ | 非连续，突发传输第一拍或单笔传输 |
| 2'b11 | SEQ | 连续，突发传输后续拍 |

单笔传输只用 NONSEQ。

### 10.4.3 HBURST 类型

| 值 | 名称 | 含义 |
| --- | --- | --- |
| 3'b000 | SINGLE | 单笔传输 |
| 3'b001 | INCR | 未定义长度递增突发 |
| 3'b010 | WRAP4 | 4 拍回环突发 |
| 3'b011 | INCR4 | 4 拍递增突发 |
| 3'b100 | WRAP8 | 8 拍回环突发 |
| 3'b101 | INCR8 | 8 拍递增突发 |
| 3'b110 | WRAP16 | 16 拍回环突发 |
| 3'b111 | INCR16 | 16 拍递增突发 |

单笔传输用 SINGLE。

### 10.4.4 HRESP 编码

| 值 | 含义 |
| --- | --- |
| 1'b0 | OKAY：传输成功 |
| 1'b1 | ERROR：传输错误 |

时序图说明：`x` 表示信号未驱动或值无关，`2` 表示数据有效。

### 10.4.5 单笔写时序

![](SoC验证1_AI_assets/image-0038.png)

- 第 1 拍（Address phase）：HTRANS=NONSEQ，HADDR=目标地址，HWRITE=1
- 第 2 拍（Data phase）：HWDATA=写数据，HREADY=1 表示完成

### 10.4.6 单笔读时序

![](SoC验证1_AI_assets/image-0039.png)

- 第 1 拍（Address phase）：HTRANS=NONSEQ，HADDR=目标地址，HWRITE=0
- 第 2 拍（Data phase）：HRDATA=读数据，HREADY=1 表示完成

### 10.4.7 Wait State

如果 Slave 需要更多时间，可以在 Data phase 拉低 HREADY，插入等待周期：

![](SoC验证1_AI_assets/image-0040.png)

HREADY=0 期间，Master 等待。HREADY=1 时数据有效，传输完成。

---

## 10.5 实战：AHB Master VIP

### 10.5.1 ahb\_transaction 定义

```
class ahb_transaction extends uvm_sequence_item;
randbit [31:0] addr;
randbit [31:0] data;
randbit        write;
randbit [2:0]  burst;
randbit [2:0]  size;
randbit [1:0]  trans;

`uvm_object_utils_begin(ahb_transaction)
    `uvm_field_int(addr,  UVM_ALL_ON)
    `uvm_field_int(data,  UVM_ALL_ON)
    `uvm_field_int(write, UVM_ALL_ON)
    `uvm_field_int(burst, UVM_ALL_ON)
    `uvm_field_int(size,  UVM_ALL_ON)
    `uvm_field_int(trans, UVM_ALL_ON)
`uvm_object_utils_end

functionnew(string name = "ahb_transaction");
    super.new(name);
endfunction

constraint c_single {
    burst == 3'b000;  // SINGLE
    trans == 2'b10;   // NONSEQ
  }
endclass
```

- `addr`：地址
- `data`：写数据或读数据
- `write`：1=写，0=读
- `burst`：突发类型，单笔传输用 SINGLE
- `size`：传输大小
- `trans`：传输类型，单笔传输用 NONSEQ

### 10.5.2 ahb\_driver 实现

```
class ahb_driver extends uvm_driver #(ahb_transaction);
`uvm_component_utils(ahb_driver)

virtual ahb_if vif;

functionnew(string name, uvm_component parent);
    super.new(name, parent);
endfunction

virtualfunctionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    if (!uvm_config_db#(virtual ahb_if)::get(this, "", "vif", vif))
      `uvm_fatal("DRV", "Failed to get vif")
endfunction

task run_phase(uvm_phase phase);
    foreverbegin
      seq_item_port.get_next_item(req);
      drive_transfer(req);
      seq_item_port.item_done(req);  // 用 req 作为 response（单参数）
    end
endtask

task drive_transfer(ahb_transaction txn);
    // Address phase
    @(posedge vif.HCLK);
    vif.HADDR  <= txn.addr;
    vif.HTRANS <= txn.trans;
    vif.HWRITE <= txn.write;
    vif.HSIZE  <= txn.size;
    vif.HBURST <= txn.burst;
    if (txn.write)
      vif.HWDATA <= txn.data;

    // 等待 HREADY（地址 phase 可能被 slave 延迟）
    while (!vif.HREADY) @(posedge vif.HCLK);

    // Data phase
    @(posedge vif.HCLK);
    while (!vif.HREADY) @(posedge vif.HCLK);

    // 采样 response
    if (!txn.write)
      txn.data = vif.HRDATA;
endtask
endclass
```

**关键点：**

1. **Address phase**：驱动地址、控制信号和写数据。HTRANS=NONSEQ 表示有效传输。
2. **等 HREADY**：地址 phase 期间，Slave 可能拉低 HREADY 插入等待。
3. **Data phase**：读操作采样 HRDATA。
4. **再次等 HREADY**：数据 phase 期间，Slave 可能再次插入等待。
5. **采样 response**：读操作时，把 HRDATA 写回 txn.data，通过 `item_done(req)` 带回给 Sequence。

### 10.5.3 ahb\_monitor 实现

```
class ahb_monitor extends uvm_monitor;
`uvm_component_utils(ahb_monitor)

virtual ahb_if vif;
  uvm_analysis_port #(ahb_transaction) ap;

functionnew(string name, uvm_component parent);
    super.new(name, parent);
endfunction

virtualfunctionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    ap = new("ap", this);
    if (!uvm_config_db#(virtual ahb_if)::get(this, "", "vif", vif))
      `uvm_fatal("MON", "Failed to get vif")
endfunction

task run_phase(uvm_phase phase);
    foreverbegin
      @(posedge vif.HCLK);
      if (!vif.HRESETn) continue;

      // 检测有效传输（NONSEQ 或 SEQ）
      if (vif.HTRANS == 2'b10 || vif.HTRANS == 2'b11) begin
        ahb_transaction txn = ahb_transaction::type_id::create("txn");
        txn.addr  = vif.HADDR;
        txn.write = vif.HWRITE;
        txn.size  = vif.HSIZE;
        txn.burst = vif.HBURST;
        txn.trans = vif.HTRANS;

        // 等待地址 phase 完成
        while (!vif.HREADY) @(posedge vif.HCLK);

        // 等待数据 phase
        @(posedge vif.HCLK);
        while (!vif.HREADY) @(posedge vif.HCLK);

        // 采样数据
        if (txn.write)
          txn.data = vif.HWDATA;
        else
          txn.data = vif.HRDATA;

        ap.write(txn);
      end
    end
endtask
endclass
```

**关键点：**

1. **检测有效传输**：HTRANS=NONSEQ（单笔）或 SEQ（突发后续拍）时，开始采样。
2. **等 HREADY**：地址 phase 和数据 phase 都可能被 Slave 延迟。
3. **采样数据**：写操作采样 HWDATA，读操作采样 HRDATA。
4. **广播 transaction**：通过 analysis\_port 广播，供 scoreboard 或其他组件使用。

### 10.5.4 ahb\_master\_agent

```
class ahb_master_agent extends uvm_agent;
`uvm_component_utils(ahb_master_agent)

  ahb_monitor          mon;
  ahb_driver           drv;
  ahb_master_sequencer sqr;

functionnew(string name, uvm_component parent);
    super.new(name, parent);
endfunction

virtualfunctionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    mon = ahb_monitor::type_id::create("mon", this);
    if (is_active == UVM_ACTIVE) begin
      drv = ahb_driver::type_id::create("drv", this);
      sqr = ahb_master_sequencer::type_id::create("sqr", this);
    end
endfunction

virtualfunctionvoid connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    if (is_active == UVM_ACTIVE)
      drv.seq_item_port.connect(sqr.seq_item_export);
endfunction
endclass
```

和 APB agent 结构一样，条件创建 driver 和 sequencer。

### 10.5.5 ahb\_write\_seq / ahb\_read\_seq

```
class ahb_write_seq extends uvm_sequence #(ahb_transaction);
`uvm_object_utils(ahb_write_seq)

randbit [31:0] addr;
randbit [31:0] data;

functionnew(string name = "ahb_write_seq");
    super.new(name);
endfunction

task body();
    req = ahb_transaction::type_id::create("req");
    start_item(req);
    assert(req.randomize() with {
      req.addr  == local::addr;
      req.write == 1;
      req.data  == local::data;
    });
    finish_item(req);
endtask
endclass

class ahb_read_seq extends uvm_sequence #(ahb_transaction);
`uvm_object_utils(ahb_read_seq)

randbit [31:0] addr;
bit [31:0] rdata;

functionnew(string name = "ahb_read_seq");
    super.new(name);
endfunction

task body();
    req = ahb_transaction::type_id::create("req");
    start_item(req);
    assert(req.randomize() with {
      req.addr  == local::addr;
      req.write == 0;
    });
    finish_item(req);              // 阻塞，等 item_done
    get_response(req);             // 从 response queue 取出（单参数下 req=rsp，driver 修改的 data 在此可见）
    rdata = req.data;              // Slave 返回的读数据
endtask
endclass
```

**关键区别：**

- **Write seq**：发完交易就结束，不需要读取 response。
- **Read seq**：调 `get_response` 读取 Slave 返回的数据。

### 10.5.6 ahb\_config 定义

```
class ahb_config extends uvm_object;
  `uvm_object_utils(ahb_config)

  virtual ahb_if vif;
  uvm_active_passive_enum is_active = UVM_ACTIVE;

  function new(string name = "ahb_config");
    super.new(name);
  endfunction
endclass
```

和 APB config 一样，存 virtual interface 和 active/passive 配置。

### 10.5.7 在 env 中实例化

```
class ahb_env extends uvm_env;
`uvm_component_utils(ahb_env)

  ahb_master_agent agt;
  ahb_config       cfg;

functionnew(string name, uvm_component parent);
    super.new(name, parent);
endfunction

virtualfunctionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);

    // 创建 config
    cfg = ahb_config::type_id::create("cfg");
    if (!uvm_config_db#(virtual ahb_if)::get(this, "", "vif", cfg.vif))
      `uvm_fatal("ENV", "Failed to get vif")

    // 设置 config
    uvm_config_db#(ahb_config)::set(this, "agt*", "cfg", cfg);

    // 创建 agent
    agt = ahb_master_agent::type_id::create("agt", this);
endfunction
endclass
```

### 10.5.8 验证要点

跑完 test 后，检查：

1. **Write 操作**：Driver 驱动的 HADDR/HWDATA/HWRITE 是否正确，Monitor 采样的 transaction 是否一致。
2. **Read 操作**：Driver 采样的 HRDATA 是否正确带回给 Sequence，`get_response` 是否拿到正确值。
3. **Wait state**：如果 Slave 插入等待，Driver 和 Monitor 是否正确处理 HREADY=0 的情况。

---

## 10.6 小结

本篇的核心：**让 AHB Master VIP 能读写双向通信**。

- Bidirectional Driver 通过 `item_done(rsp)` 把 Slave 的响应带回给 Sequence
- AHB 的 address phase 和 data phase 都可能被 HREADY 延迟，Driver 需要等待
- Read 操作的 Sequence 需要调 `get_response` 获取返回数据

后面的 pipeline 模式会进一步复杂化——多笔传输重叠执行，address phase 和 data phase 分离到不同线程。

> “
>
> **下一篇预告：** 非流水线模式下，一笔传输走完才开始下一笔。但 AHB 支持 pipeline——上一笔的 data phase 和下一笔的 address phase 可以重叠。第 4 篇改造 Driver，实现 pipeline 深度可配置的连续传输。

UVM VIP 开发系列：

[骨架 — 从 APB Monitor 看懂 UVC 架构](https://mp.weixin.qq.com/s?__biz=Mzk3NTg3ODUyNg==&mid=2247483846&idx=1&sn=aac68824b303db40dcf4882494d8faff&scene=21#wechat_redirect)

---

# 11. 如何更灵活地控制UVM的消息输出

> 来源：https://mp.weixin.qq.com/s/3VrcOBAPht7ZCjlUoUFbtA
> 作者：欢乐君
> update 2026/12/26 09 : 56

在现在的芯片验证中，UVM几乎成了必备技能，我们在使用UVM的过程中，输出一些消息来显示环境的运行状态协助我们定位问题，是必不可少的手段。但是，在实际验证过程中，有两个问题不可避免：

第一，如果环境输出的消息量过大，尤其是使用第三方黑盒式组件时，大量的输出消息会造成仿真日志文件信息量过大，既影响仿真速度又占内存，大量的无效消息还会严重影响有效信息的提取，影响分析效率。

第二，某些错误消息在某些场景下是允许的，不能因为这些错误消息导致仿真终止或者失败。

因此，合理灵活地修改特定消息的属性，屏蔽不重要的消息，输出重要的消息，改变特定消息的严重程度，对于验证来说有着重要的意义。

本文从UVM消息处理的底层原理出发，介绍消息严重程度和冗余度修改方法，重点讲解如何通过callback机制提升消息严重程度和冗余度的修改灵活性。

## 11.1 怎么使用UVM的消息输出功能

学习过UVM的人应该都知道，使用UVM输出消息可以分为以下几种：

## 11.2 uvm\_info

一般用于输出我们需要的调试信息，判断代码的运行状态，协助我们定位问题，它是一种等级控制制度，分为6个输出等级，按照优先级由高到低分别为：UVM\_NONE、UVM\_LOW、UVM\_MEDIUM、UVM\_HIGH、UVM\_FULL、UVM\_DEBUG，默认为UVM\_MEDIUM。我们使用的时候可以根据需要设置不同的等级，具体怎么做后面会做介绍，本文的重点也是介绍如何控制消息的输出。

## 11.3 uvm\_warning

一般用于输出一些警告信息，提示我们这个地方可能有问题，uvm\_warning是没有等级控制的，UVM已经定死了其打印等级为UVM\_NONE（优先级最高），所以当代码中写了uvm\_warning时，一旦达到触发条件就必然会有输出，无法通过任何手段拦截。但是有手段将uvm\_warning降为uvm\_info。

## 11.4 uvm\_error

uvm\_error代表严重程度比uvm\_warning更高，也是一旦条件满足就必然输出，但也类似于uvm\_warning，有手段降为uvm\_warning或者uvm\_info。

## 11.5 uvm\_fatal

uvm\_fatal表示触发了违规的操作，不应该再继续下去了，所以一旦条件满足，仿真会直接被杀死，同样的，特殊情况下如果我们确实想要仿真继续，那么也是有手段可以降为uvm\_error、uvm\_warning或者uvm\_info的。

## 11.6 UVM report输出消息的原理

无论是改变输出严重程度还是输出冗余度，我们都需要弄清楚UVM report到底是怎么将我们需要的信息输出来的。下图就是UVM 从输出函数调用到打印信息的逻辑流程图：

![](SoC验证1_AI_assets/image-0041.jpg)

从上图可以看出，uvm\_info、uvm\_warning、uvm\_error、uvm\_fatal最终的流程都是一致的，最主要的流程就是在uvm\_report\_server中的report函数中按照图中的步骤一步步实现消息的输出。需要关注图中标红的部分，这是我们修改消息输出严重程度和冗余度的关键：

## 11.7 severity重载判断

这个动作相当靠前，几乎可以理解在用户调用输出函数后就会做这个判断。这里的判断有两个方面：先判断是否通过命令行重载，再判断是否通过内部函数重载，前者优先级更高，如果前者满足则跳过后者。

## 11.8 verbosity判断

verbosity的判断紧挨着severity的重载判断，原理是获取当前组件的verbosity，并与用户调用输出函数时传递的verbosity比较。

## 11.9 callback机制

UVM提供了一个callback类：uvm\_report\_catcher，包含了多个可以调用的函数，其中跟severity和verbosity相关的有4个：get\_severity、set\_severity、get\_verbosity、set\_verbosity。这个地方留给了用户最后修改severity和verbosity的机会。

## 11.10 uvm\_warning、uvm\_error、uvm\_fatal如何降为uvm\_info

将uvm\_warning、uvm\_error、uvm\_fatal降级为uvm\_info，本质就是修改UVM的severity，前文已经提到了想要修改severity有两个地方，一是重载二是callback。下面简单介绍下具体的实现方式：

## 11.11 命令行参数重载

+uvm\_set\_severity=<component\_path>,<id>,<current\_severity>,<new\_severity>

## 11.12 set\_report\_severity\_id\_override重载

set\_report\_severity\_id\_override(current\_severity, id, new\_severity)

## 11.13 callback机制

前面两种方法都是重载的方式修改severity，会在源头修改掉severity。这两种方法都比较直接，使用也比较简单，直接将上面两条命令补充完整即可，这里不做过多介绍。这里需要说明的这两种使用起来不太友好，第一种方法当需要修改的信息过多时，会让仿真命令变得很臃肿，维护不方便；而且这两种方法有一个不合理的地方，即需要提供明确的ID，而很多人在写代码时通常会通过get\_full\_name()、get\_name()等方式来显示ID，导致同一个组件中所有打印信息的ID是一样，无法精准修改某条信息的severity。

callback的方式没有太多的限制，因为callback函数需要用户自己编写，所以用户完全可以按照自己的需求来定义callback函数的功能，其中最方便的一点就是可以根据消息的内容来改变severity，即使ID相同也无所谓。这里以uvm\_error变uvm\_info为例介绍实现方式：

第一步，创建一个打印关键信息采集class，从uvm\_report\_catcher继承。

![](SoC验证1_AI_assets/image-0042.jpg)

第二步，创建一个function，例化第一步创建的class。

![](SoC验证1_AI_assets/image-0043.png)

第三步，在自己的env中调用第二步创建的function，并传递需要修改打印等级的关键信息。

![](SoC验证1_AI_assets/image-0044.png)

完成以上步骤后，在仿真只要检测到带有“print message”信息的uvm\_error输出时，会自动将uvm\_error变成uvm\_info。

## 11.14 uvm\_info冗余度修改

对于修改UVM的输出冗余度，我相信只要使用过UVM的人都多少会一些，至少通过命令行参数UVM\_VERBOSITY改变冗余度几乎所有使用UVM的人都用过吧。但是其他方式呢，UVM还有哪些方式可以起到修改冗余度的效果呢，这些方式都有什么特点呢？下面就这些问题对UVM冗余度的修改做个详细的介绍。

## 11.15 命令行参数

通过命令行参数修改冗余度有两种写法：

1）使用+UVM\_VERBOSITY=冗余度，这个相信大家都会，就不做过多介绍了。

2）使用+uvm\_set\_verbosity=<comp>,<id>,<verbosity>,<phase>,<time>，从命令格式就能看出来，用法跟uvm\_set\_severity差不多，都需要选定组件路径、消息ID，区别在于uvm\_set\_verbosity需要指定phase，比如run、main，还可以控制时间。

## 11.16 组件函数

UVM在component组件中定义一些函数，可以用于修改冗余度，它们是：

set\_report\_verbosity\_level(verbosity)：设置整个组件的冗余度

set\_report\_id\_verbosity(id，verbosity)：设置组件内特定ID的冗余度

set\_report\_verbosity\_level\_hier(verbosity)：设置当前组件以及下级组件的冗余度

set\_report\_id\_verbosity\_hier(id，verbosity)：设置当前组件以及下级组件特定ID的冗余度

需要注意的是，这4个函数调用时都需要在前面加上组件路径。

## 11.17 callback机制

介绍了前面两种修改UVM冗余度的方式，大家是不是觉得很方便，已经够用了？别急着下结论，我现在要说的是，前面两种方式存在着很大的弊端：

首先，使用命令行UVM\_VERBOSITY参数是全局改变UVM的冗余度，整个环境都受影响，当我们需要针对特定消息改变冗余度时，这种方法行不通。

其次，使用命令行参数uvm\_set\_verbosity和4个组件函数要么只能改变整个组件（或者包含下级组件）的冗余度，要么需要指定ID，但是前文提到过，我们写代码很多时候同一个组件很少去区分ID的，这种方式无法精确修改某条特定消息的冗余度，同时当需要修改的消息数量过多时，会造成命令行臃肿。

最后，也是最容易让人忽略的一点，用命令行参数uvm\_set\_verbosity和4个组件函数并不是真的将某些消息的冗余度改变了。是不是不太明白，举个例子，比如我现在整个环境的冗余度是UVM\_LOW，如果我们的某条消息的冗余度是UVM\_HIGH，那么正常仿真时，这条消息是不会打印出来的，这个大家应该能理解；但是，如果这条消息的冗余度是UVM\_LOW，那么正常仿真时这条消息就会打印出来，此时，如果我希望这条消息不打印，应该怎么做呢？正常的理解是不是将这条消息的冗余度改成比UVM\_LOW大就可以了（比如UVM\_HIGH）。但是当使用命令行参数uvm\_set\_verbosity或者4个组件函数将冗余度改变成UVM\_HIGH时，你会发现打印还在。这就是第一句话的意思，这种方式改变的不是特定消息的冗余度。那么它改变的是什么呢，其实它改变的是这条消息所在组件的冗余度阈值（UVM\_VERBOSITY设置的就是冗余度阈值），每条消息打印时会将该消息的冗余度与这个阈值进行比较判断。回到前面的例子，可以理解成，环境的初始冗余度阈值为UVM\_LOW，某条消息的冗余度也为UVM\_LOW，正常仿真时正常打印，当使用命令行参数uvm\_set\_verbosity或者4个组件函数将冗余度改变成UVM\_HIGH时，本质是冗余度阈值变成了UVM\_HIGH，大于消息冗余度UVM\_LOW，仿真时依然会正常打印。想要真正拦截掉这条消息，我们需要使用命令行参数uvm\_set\_verbosity或者4个组件函数将冗余度阈值设置为比UVM\_LOW小的值（UVM\_NONE）才行。那如果这条消息的冗余度本来就是UVM\_NONE呢，抱歉，这种时候使用上述所有方法都无法屏蔽这条消息。

所以，上述这些方法有时候虽然好用，但真正到了需要精确控制的时候，还是无法满足我们需求的。这个时候，callback机制就派上用场了。

callback机制怎么用呢，可能有小伙伴还记得前面提到过uvm\_report\_catcher中有两个函数：get\_verbosity和set\_verbosity，是不是可以用这两个函数实现冗余度的修改呢。然而，现实告诉我们，行不通，为什么呢，UVM既然提供了这种方式，连函数都给我们定义好了，为什么不行呢？这就需要从本文第二部分提到的report打印原理说起了，大家再仔细看看那个原理流程图，有没有发现，UVM report在打印消息时判断verbosity是在调用callback函数之前，没错，在我们使用get\_verbosity加set\_verbosity修改verbosity之前，UVM已经完成了verbosity的判断，这个时候改变verbosity已经没有任何意义了。所以get\_verbosity和set\_verbosity其实就是一个幌子，没有任何作用的。只能期望UVM以后的版本能够修复这个问题了。

那么，我们还能用callback的方式来改变消息的输出冗余度吗，或者说屏蔽某些特定的消息吗？答案当然是可以的，方式类似于使用callback机制修改severity，只是不能使用get\_verbosity和set\_verbosity。

UVM在调用callback函数catch时，会返回一个值，如果返回值是THROW，继续消息打印，如果返回值是CAUGHT，丢掉这条消息，我们可以在重写catch函数时控制这个返回值，遇到需要屏蔽的消息时返回CAUGHT。具体做法如下：

第一步，创建一个打印关键信息采集class，从uvm\_report\_catcher继承。

![](SoC验证1_AI_assets/image-0045.jpg)

第二步，创建一个function，例化第一步创建的class。

![](SoC验证1_AI_assets/image-0046.png)

第三步，在自己的env中调用第二步创建的function，并传递需要修改打印等级的关键信息。

![](SoC验证1_AI_assets/image-0047.png)

完成以上步骤后，在仿真只要检测到带有“print message”信息的uvm\_info输出时，如果环境冗余度小于UVM\_HIGH，会自动将该消息屏蔽掉。

（说明：以上描述基于UVM-1.1d版本，如果大家发现描述有误或者其他版本和描述不一样的，可以后台留言，我们一起探讨）

---

# 12. 握手 — 让 APB Master VIP 动起来

> 来源：https://mp.weixin.qq.com/s/RpABSbuC-ysRU_tYugGIZw
> 作者：福尔摩芯
> update 2026/12/26 09 : 56

> “
>
> 上篇我们搭好了 passive agent 的骨架，monitor 能采信号了。但验证环境光"看"不够，还得能"动"——主动往总线上发交易。这就需要 Driver、Sequencer 和 Sequence 三者配合，也就是 UVM 的 **Seq-Sqr-Drv 握手机制**。

---

## 12.1 目录

1. Seq-Sqr-Drv 握手机制
2. Sequencer 仲裁机制
3. Unidirectional Non-Pipelined 模式
4. 实战：APB Master VIP 扩展

---

## 12.2 Seq-Sqr-Drv 握手机制

### 12.2.1 两种通信方式

UVM 的 driver 和 sequence 之间有两种通信方式：

1. **get\_next\_item / item\_done**：Driver 主动取交易，驱动完再通知。本文重点讲这种。
2. **put / get**：Sequence 主动推交易给 Driver。第 3 篇 AHB 部分展开。

APB 用的是第一种——Driver 按自己的节奏取交易、驱动信号、通知完成。

### 12.2.2 三者分工

先理清三个角色：

- **Sequence**：交易的"剧本"。定义要发什么交易、发几笔、什么顺序。
- **Sequencer**：交易的"调度员"。从多个 Sequence 里挑一笔，递给 Driver。
- **Driver**：交易的"执行者"。拿到 transaction，把它翻译成真实的信号波形。

它们的协作流程：

![](SoC验证1_AI_assets/image-0048.png)

seq-sqr-drv-handshake

用文字描述就是：

1. Sequence 调 `start_item(req)`，告诉 Sequencer："我有一笔交易，准备好了。"
2. Sequencer 仲裁后调 `wait_for_grant()`，通知 Sequence："你被批准了。"
3. Sequence 对 `req` 做 randomize（如果需要），然后调 `finish_item(req)`，把交易正式提交。
4. Driver 这边一直在调 `get_next_item(req)`，阻塞等待。拿到 item 后开始驱动信号。
5. Driver 驱动完毕，调 `item_done(req)`，告诉 Sequencer："这笔搞定了。"

### 12.2.3 代码层面发生了什么

把上面的流程翻译成代码：

**Sequence 端：**

```
task body();
  req = apb_transaction::type_id::create("req");
  start_item(req);
  assert(req.randomize() with { addr == 32'h1000_0000; write == 1; });
  finish_item(req);
endtask
```

**Driver 端：**

```
task run_phase(uvm_phase phase);
  forever begin
    seq_item_port.get_next_item(req);   // 阻塞等待
    drive_transfer(req);                 // 驱动信号
    seq_item_port.item_done();           // 完成
  end
endtask
```

`get_next_item` 和 `item_done` 是跨组件的 **阻塞调用**——Sequence 和 Driver 各自跑在自己的线程里，靠 Sequencer 协调。

### 12.2.4 宏展开

实际写 sequence 时，很少手写 `start_item / finish_item`，通常用宏：

| 宏 | 展开 |
| --- | --- |
| `` `uvm_do(req) `` | create → start\_item → randomize → finish\_item |
| `` `uvm_do_with(req, { constraint }) `` | 同上，加内联约束 |
| `` `uvm_create(req) `` | 只做 create，不自动 start\_item |
| `` `uvm_send(req) `` | 手动 finish\_item（配合 `uvm\_create 使用） |

`` `uvm_do `` 一步到位，适合简单场景。需要精细控制时（比如 randomize 要分步做），用 `uvm_create` + `uvm_send` 拆开。

### 12.2.5 Hook 回调

握手机制还留了三个 hook，方便在 sequence 或 driver 侧插入自定义逻辑：

- **pre\_do**：在 `finish_item` 内部、transaction 发给 Driver 之前调用。可以做最后的修改。
- **mid\_do**：在 `finish_item` 内部、transaction 发给 Driver 之后调用。用得少。
- **post\_do**：在 `item_done` 之后、Sequence 拿到 response 时调用。

一般用不上，知道有这么回事就行。真正需要时再查 UVM 源码。

---

## 12.3 Sequencer 仲裁机制

### 12.3.1 仲裁队列

Sequencer 内部维护一个 **请求队列**。多个 Sequence 可以同时挂载到同一个 Sequencer 上，每个 Sequence 调 `start_item` 时就把请求入队。Sequencer 按仲裁策略逐个批准。

默认策略是 `SEQ_ARB_FIFO`——先进先出。UVM 还提供其他几种：

| 策略 | 含义 |
| --- | --- |
| `SEQ_ARB_FIFO` | FIFO，先请求先批准 |
| `SEQ_ARB_WEIGHTED` | 加权随机 |
| `SEQ_ARB_RANDOM` | 纯随机 |
| `SEQ_ARB_STRICT_FIFO` | 高优先级先，同优先级 FIFO |
| `SEQ_ARB_STRICT_RANDOM` | 高优先级先，同优先级随机 |

用 `set_arbitration()` 设置：

```
sequencer.set_arbitration(SEQ_ARB_STRICT_FIFO);
```

优先级通过 `start_item(req, priority)` 的第二个参数控制，数字越大越优先。

### 12.3.2 Lock 与 Grab

有时一个 Sequence 需要独占 Sequencer，连续发多笔交易而不被打断。有两种方式：

- **lock**：申请独占，但要排队等前面的交易发完。
- **grab**：强制插队独占，不等别人。

```
// lock：礼貌地排队独占
sequencer.lock(this);
// ... 发多笔交易 ...
sequencer.unlock(this);

// grab：不排队，直接抢
sequencer.grab(this);
// ... 发多笔交易 ...
sequencer.ungrab(this);
```

实际用得不多。大多数场景下用一个专门的 sequence 发连续交易就够了，不需要显式 lock。

---

## 12.4 Unidirectional Non-Pipelined 模式

### 12.4.1 Cookbook 的分类

UVM Cookbook 把总线驱动模式分了几类。APB 属于最简单的一种：**Unidirectional Non-Pipelined**。

- **Unidirectional**：单向驱动，没有 response 回传。Driver 发完交易就结束，不关心 Slave 的应答数据（monitor 会去采）。
- **Non-Pipelined**：一次一笔。上一笔 `item_done` 之后，下一笔才开始。

对比 AHB 的 pipelined 模式（第 4 篇），地址 phase 和 data phase 可以重叠。APB 没有这种重叠，一笔交易的 SETUP + ACCESS 全走完，才算结束。

### 12.4.2 为什么 APB 适合这个模式

APB 协议本身适合 unidirectional non-pipelined：

1. **单向驱动**：Master 驱动地址和控制信号，Slave 在 PREADY=1 时返回数据。Driver 不需要等 Slave 的 response 才算完成——它只要按 FSM 走完 SETUP → ACCESS 就行。
2. **无流水线**：APB 没有 overlapping 的概念。一笔传输必须从 SETUP 到 ACCESS 完整走完，才能开始下一笔。

所以 APB Driver 的实现很直接：一个 `forever` 循环，`get_next_item` → 驱动 FSM → `item_done`，没有多线程，没有 pipeline 深度管理。

---

## 12.5 实战：APB Master VIP 扩展

现在把上篇的 passive agent 扩展成 active agent，加上 Driver 和 Sequencer。

### 12.5.1 apb\_driver 实现

Driver 的职责：拿到 transaction，按 APB 协议驱动信号。

```
class apb_driver extends uvm_driver #(apb_transaction);
`uvm_component_utils(apb_driver)

virtual apb_if vif;

functionnew(string name, uvm_component parent);
    super.new(name, parent);
endfunction

virtualfunctionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    if (!uvm_config_db#(virtual apb_if)::get(this, "", "vif", vif))
      `uvm_fatal("DRV", "Failed to get vif")
endfunction

task run_phase(uvm_phase phase);
    foreverbegin
      seq_item_port.get_next_item(req);
      drive_transfer(req);
      seq_item_port.item_done();
    end
endtask

task drive_transfer(apb_transaction txn);
    // SETUP phase
    @(posedge vif.PCLK);
    vif.PSEL    <= 1'b1;
    vif.PENABLE <= 1'b0;
    vif.PADDR   <= txn.addr;
    vif.PWRITE  <= txn.write;
    if (txn.write)
      vif.PWDATA <= txn.data;

    // ACCESS phase
    @(posedge vif.PCLK);
    vif.PENABLE <= 1'b1;

    // 等待 PREADY=1
    do @(posedge vif.PCLK);
    while (!vif.PREADY);

    // 撤销（下一拍）
    @(posedge vif.PCLK);
    vif.PSEL    <= 1'b0;
    vif.PENABLE <= 1'b0;
endtask
endclass
```

**关键点：**

1. **SETUP 阶段**：PSEL=1，PENABLE=0，同时把地址和控制信号放上去。
2. **ACCESS 阶段**：下一时钟周期，PENABLE=1。
3. **等 PREADY**：Slave 可能插入 wait state，用 `do...while` 循环等待。
4. **撤销**：PREADY=1 后，下一拍把 PSEL 和 PENABLE 拉低，结束这笔交易。

### 12.5.2 apb\_master\_sequencer

Sequencer 只需要参数化，不需要额外逻辑：

```
class apb_master_sequencer extends uvm_sequencer #(apb_transaction);
  `uvm_component_utils(apb_master_sequencer)

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction
endclass
```

就这么多。Sequencer 的仲裁、队列管理全是 `uvm_sequencer` 基类干的，子类不需要操心。

### 12.5.3 apb\_write\_sequence

写一笔交易的 sequence：

```
class apb_write_sequence extends uvm_sequence #(apb_transaction);
`uvm_object_utils(apb_write_sequence)

randbit [31:0] addr;
randbit [31:0] data;

functionnew(string name = "apb_write_sequence");
    super.new(name);
endfunction

task body();
    req = apb_transaction::type_id::create("req");
    start_item(req);
    assert(req.randomize() with {
      req.addr  == local::addr;
      req.write == 1;
      req.data  == local::data;
    });
    finish_item(req);
endtask
endclass
```

`addr` 和 `data` 是 sequence 的成员变量，可以在 test 中 `randomize` 后再调 `start`。也可以用 `` `uvm_do_with `` 简化：

```
task body();
  req = apb_transaction::type_id::create("req");
  `uvm_do_with(req, { req.addr == local::addr; req.write == 1; req.data == local::data; })
endtask
```

### 12.5.4 连续多笔写

扩展一下，发 N 笔连续写：

```
class apb_write_burst_sequence extends uvm_sequence #(apb_transaction);
`uvm_object_utils(apb_write_burst_sequence)

randintunsigned num_txns;
constraint c_num { num_txns inside {[1:16]}; }

functionnew(string name = "apb_write_burst_sequence");
    super.new(name);
endfunction

task body();
    repeat (num_txns) begin
      req = apb_transaction::type_id::create("req");
      start_item(req);
      assert(req.randomize() with { req.write == 1; });
      finish_item(req);
    end
endtask
endclass
```

`repeat` 循环，每次 `create` 一个新的 transaction。**注意必须每次 create**，不能复用同一个 handle——否则 randomize 会覆盖上一笔的数据，monitor 采到的全是最后一笔的值。

### 12.5.5 Agent 改为 active 模式

上篇的 agent 是 passive，只有 monitor。现在加上 driver 和 sequencer：

```
class apb_agent extends uvm_agent;
`uvm_component_utils(apb_agent)

  apb_monitor          mon;
  apb_driver           drv;
  apb_master_sequencer sqr;

functionnew(string name, uvm_component parent);
    super.new(name, parent);
endfunction

virtualfunctionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    mon = apb_monitor::type_id::create("mon", this);
    if (is_active == UVM_ACTIVE) begin
      drv = apb_driver::type_id::create("drv", this);
      sqr = apb_master_sequencer::type_id::create("sqr", this);
    end
endfunction

virtualfunctionvoid connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    if (is_active == UVM_ACTIVE)
      drv.seq_item_port.connect(sqr.seq_item_export);
endfunction
endclass
```

**关键点：**

1. **条件创建**：`is_active == UVM_ACTIVE` 时才创建 driver 和 sequencer。被动模式下只有 monitor。
2. **connect\_phase**：把 driver 的 `seq_item_port` 连到 sequencer 的 `seq_item_export`。这是 UVM 的标准 TLM 连接，建立 get\_next\_item/item\_done 的通信通道。

### 12.5.6 在 test 中启动 sequence

最后，在 test 里启动 sequence：

```
class apb_write_test extends uvm_test;
`uvm_component_utils(apb_write_test)

  apb_env env;

functionnew(string name, uvm_component parent);
    super.new(name, parent);
endfunction

virtualfunctionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    env = apb_env::type_id::create("env", this);
endfunction

task run_phase(uvm_phase phase);
    apb_write_burst_sequence seq;

    phase.raise_objection(this);
    seq = apb_write_burst_sequence::type_id::create("seq");
    assert(seq.randomize());
    seq.start(env.agt.sqr);
    #100ns;
    phase.drop_objection(this);
endtask
endclass
```

`seq.start(env.agt.sqr)` 把 sequence 挂到 agent 的 sequencer 上启动。Sequence 会自动发交易，Driver 自动取走驱动，Monitor 自动采样广播。

### 12.5.7 验证要点

跑完 test 后，检查：

1. **Driver 驱动的波形**：PSEL/PENABLE/PADDR/PWDATA 是否符合 APB FSM。
2. **Monitor 采样的 transaction**：和 Driver 发的是否一致（addr、data、write）。
3. **Transaction 数量**：sequence 发了多少笔，monitor 就应该采到多少笔。

如果有 wait state，Driver 的 `do...while` 循环会多等几个周期，波形上能看到 PENABLE=1 但 PREADY=0 的持续状态。

---

## 12.6 小结

本篇的核心就一件事：**让 APB Master VIP 能主动发交易**。

- Sequence 定义交易内容
- Sequencer 负责调度
- Driver 把交易翻译成信号
- 三者通过 `get_next_item / item_done` 握手

APB 是最简单的总线，所以握手机制也最直接——一个 `forever` 循环搞定。后面的 AHB 会引入 response 回传和 pipeline 重叠，复杂度逐步升级。

> 下一篇预告： APB 的 Driver 是单向的，发完就不管了。但 AHB 不一样——Slave 的响应（HRDATA/HRESP）需要回传给 Sequence。这就是 Bidirectional Driver，第 3 篇见。

UVM VIP开发系列：

[骨架 — 从 APB Monitor 看懂 UVC 架构](https://mp.weixin.qq.com/s?__biz=Mzk3NTg3ODUyNg==&mid=2247483846&idx=1&sn=aac68824b303db40dcf4882494d8faff&scene=21#wechat_redirect)

---

# 13. SOC性能核心真相：Outstanding、总线仲裁、QoS抢占机制全解析

> 来源：https://mp.weixin.qq.com/s/jbjFc-UFzUiVlR3-VA-G4g
> 作者：PrinceBo
> update 2026/12/26 09 : 57

做过SOC底层、DDR调试、多媒体调优的工程师，一定都遇到过这些经典问题：

为什么同样是访问DDR，显示、摄像头业务永远比CPU、DMA优先？

为什么一味调大Outstanding深度，芯片性能不仅不涨，还会增加时序风险？

多个IP同时抢占DDR带宽时，到底是谁决定优先级？是软件配置，还是硬件硬化逻辑？

大部分入门工程师只懂调参数，却不懂底层总线仲裁逻辑，这也是很多项目出现画面卡顿、带宽抢占、业务抖动

---

## 13.1 别再乱改Outstanding！芯片流水线性能的核心秘密

## 13.2 什么是 Outstanding？

在AXI总线、DDR传输场景中，Outstanding 直译并非“优秀、上方”，行业标准定义是：已发送、未完成、在途的总线事务。

简单理解：IP发出了读写DDR的命令，但还没有收到响应，这笔事务就属于 Outstanding 事务。

而Outstanding Depth（在途深度），代表一个IP最多能同时挂多少笔未完成的总线请求。

## 13.3 深度1 vs 深度N，直观差距

Depth=1（无并发）：发1笔请求 → 必须等响应返回 → 才能发下一笔，总线流水线完全串行，带宽利用率极低。

Depth=4/8/16（高并发）：可以连续发送多笔请求，无需等待响应，全程填满总线和DDR流水线，极大掩盖传输延迟，提升吞吐。

## 13.4 重点：Outstanding 不是越大越好

时序示意图直观对比

🔹 无Outstanding（Depth=1 串行模式）

> 命令流：R1 —— 等待 —— R2 —— 等待 —— R3

> 响应流：—————— R1 —————— R2 —————— R3

核心问题：必须等上一笔事务完成，才能发送下一笔，总线大量空闲，带宽严重浪费

🔹 支持Outstanding（Depth=4 并发模式）

> 命令流：R1  R2  R3  R4（一次性连续发满）

> 响应流：—————— R1 R2 —— R3 —— R4

核心优势：提前发送多笔在途事务，填满总线流水线，掩盖DDR传输延迟，全程无空闲

很多人误以为深度越大性能越强，实则是按需匹配，利弊非常明确：

✅优势：填满总线流水线、掩盖DDR长延迟、提升整体吞吐带宽。

❌弊端：消耗更多硬件寄存器、FIFO资源，增加芯片面积和功耗；加深逻辑层级，导致时序收敛困难；乱序事务增多，BUG风险大幅提升。

## 13.5 所有IP都能配置Outstanding吗？

并不是！SOC内IP分为三类，差异极大：

高性能带宽IP（ISP、Display、VPU、DMA、NPU）：自带可配置读写Outstanding深度，是性能调优核心参数。

CPU内核（A55/A76/RISC-V）：深度为架构硬编码固定值，软件无法修改，只能通过Cache、总线配置间接优化。

低速外设（UART、SPI、I2C）：无配置选项，默认Depth=1，无需并发能力。

---

## 13.6 多IP抢DDR：谁来仲裁？是协议还是专用硬件？

当Display、摄像头、CPU、GPU同时访问DDR，必然出现带宽抢占。很多人搞不清：仲裁逻辑到底在哪里？

## 13.7 AXI协议本身，不负责仲裁

AXI协议只定义了单主单从的传输握手规则，完全没有定义多设备竞争的抢占规则。协议本身无优先级、无仲裁、无调度。

## 13.8 SOC真正的仲裁主体：两级硬件调度

SOC采用二级仲裁架构，全程由专用硬件IP实现，并非软件凭空控制，核心架构如下：

第一级：AXI Interconnect 总线矩阵

SOC多IP访问DDR完整链路示意图

【各类主IP】ISP / Display / CPU / GPU / DMA

⬇️（多设备并发请求）

第一级仲裁：AXI Interconnect 总线矩阵（端口仲裁、优先级初筛、通道分配）

⬇️（汇总统一数据流）

第二级仲裁：DDR控制器（DDRC）（读写调度、队列排序、最终带宽分配）

⬇️

【片外DDR内存】

代表IP：ARM NIC400/NIC450、各类自研总线矩阵、Xilinx SmartConnect。

总线矩阵内部每个从端口都自带硬件仲裁器，负责接收所有Master IP的请求，完成第一次优先级筛选和通道分配。

第二级：DDR控制器（DDRC）

所有总线请求最终汇聚到DDR控制器，DDRC内部带有读写调度器、队列仲裁、QoS处理逻辑，做最终的DDR带宽分配。

---

## 13.9 硬核关键：仲裁策略是固定的？还是软件可配的？

1. 算法类型：流片后永久硬化，不可修改

芯片设计阶段就会选定仲裁算法，一旦流片，软件无法更换：

固定优先级调度

加权轮询（WRR）

公平队列、饥饿避免机制

比如芯片设计时选了「加权轮询」，软件就永远不能改成「纯固定优先级」。

## 13.10 算法参数：全程软件可配置

虽然算法类型固定，但核心运行参数可以通过寄存器灵活配置：

各IP的QoS优先级等级

带宽权重、带宽最大配额

读写优先策略、饥饿超时阈值

一句话总结：用什么算法是硬件定死的，谁优先级高、谁分得多带宽，是软件可调的。

---

## 13.11 终极问题：QoS优先级越高，一定能抢占成功吗？

先给核心结论：正常空闲场景，高QoS优先插队；但满载复杂场景下，高QoS不一定稳赢！

QoS是抢占的第一优先级依据，但不是唯一依据，存在6种核心限制场景：

QoS抢占逻辑简易模型

高QoS(Display/ISP) 👉 优先插队、优先占用通道（默认最高权限）

中QoS(CPU/VPU) 👉 次级响应，按需分配带宽

低QoS(普通DMA/外设) 👉 最后响应，空闲时占用带宽

看似高优通吃，但存在多重硬件约束，QoS并非绝对万能。

QoS是抢占的第一优先级依据，但不是唯一依据，存在6种核心限制场景：

## 13.12 硬件防饥饿机制（最常见）

为了避免低优先级IP永久“饿死”，SOC硬件自带避让逻辑：低优先级请求等待超时后，会临时提升优先级，强制礼让一轮，高QoS业务必须退让。

## 13.13 总线/DDR队列被低优先级IP占满

如果低优先级IP已经发满最大Outstanding请求，总线FIFO、DDR事务队列被完全占满。此时哪怕高QoS请求到来，没有硬件槽位可以接入，只能排队阻塞，无法抢占。

## 13.14 全局读写调度策略覆盖QoS

绝大多数DDR控制器硬化了「读优先/写优先」全局策略：

若硬件配置为读请求全局优先，哪怕写请求QoS拉满，也会被普通读请求插队，优先级直接失效。

## 13.15 端口带宽配额限制

SOC可给每个IP端口设置最大带宽上限，高QoS业务跑满配额后，会被硬件限流，无法继续抢占额外带宽。

## 13.16 同优先级下，QoS失效

多个IP QoS等级一致时，系统不再对比优先级，转而看：仲裁轮询顺序、带宽权重、Outstanding深度、请求到达先后。此时QoS完全不生效。

## 13.17 多级总线域隔离阻塞

大型SOC有多级总线矩阵，高QoS IP的请求跨域传输时，会被近端总线的低优先级请求抢先占用通道，出现“高优先级抢不过低优先级”的表象。

---

## 13.18 核心参数优先级排序：彻底理清调优顺序

很多人调性能本末倒置，乱改Outstanding，正确的SOC DDR性能调优权重从高到低为：

QoS优先级 > 仲裁算法策略 > 带宽权重/配额 > 读写调度规则 > Outstanding深度

✅ 想要实时插队、防卡顿：优先拉高QoS（Display/ISP/VPU必备）

性能调优权重层级示意图（从高到低）

🔴 顶层核心（抢占权）：QoS优先级、硬件仲裁算法

🟡 中层分配（带宽权）：带宽权重、最大配额、读写优先策略

🟢 底层优化（吞吐权）：Outstanding在途深度、突发长度

✅ 想要实时插队、防卡顿：优先拉高QoS（Display/ISP/VPU必备）

✅ 想要长期稳定带宽：配置权重、带宽上限、防饥饿参数

✅ 最后微调：按需配置Outstanding深度，不盲目拉满

---

## 13.19 全文核心总结（干货浓缩）

1. Outstanding：单IP在途事务深度，决定单IP吞吐能力，不具备抢占能力，并非越大越好。
2. 仲裁主体：AXI互联矩阵+DDR控制器二级硬件仲裁，AXI协议本身无仲裁逻辑。
3. 策略属性：仲裁算法类型硬件硬化，优先级、权重、阈值等参数软件可配。
4. QoS规则：默认高优抢占，但受防饥饿、队列阻塞、读写策略、带宽配额多重限制，并非绝对无敌。
5. 性能调优核心：先保优先级、再调带宽分配、最后优化流水线深度，是SOC DDR性能调优的黄金顺序。

---

# 14. 骨架 — 从 APB Monitor 看懂 UVC 架构

> 来源：https://mp.weixin.qq.com/s/h9jzqyk9Hht6eoWCUG7qiQ
> 作者：福尔摩芯
> update 2026/12/26 09 : 58

> “
>
> 这是 UVM VIP 开发系列的第 1 篇。我们将从零搭建一个 UVM 验证组件的骨架，理解 Cookbook 推荐的标准架构和复用策略，并用一个 APB Monitor VIP 把理论落地。

---

## 14.1 为什么需要 UVC？

做芯片验证的同学大概都有过这种经历：一个 SoC 项目里，APB、AHB、SPI、I2C 各种总线接口一堆，每个子模块的 testbench 都要写 driver、写 monitor、写 sequence。写完这个项目，下个项目换个协议，又得从头来一遍。

这就是 UVC 要解决的问题。

UVC（UVM Verification Component）是 UVM 标准里的叫法，业界更习惯叫 VIP（Verification IP），两个称呼混用，含义相同。核心思想就一个：**把协议验证相关的所有东西——agent、config、sequence——封装成一个独立可交付的单元，写一次，到处用。**

一个 SoC 项目里，APB 的 UVC 写好了，block-level 验证用它，SoC-level 集成也用它。不同项目之间也能复用。

### 14.1.1 UVC 开发的基本原则

UVM Cookbook 总结了几条 UVC 开发的核心原则，后面每篇都会用到：

- **Config Object 模式**：用独立的配置对象管理 agent 配置，不要散落一堆 config\_db
- **Factory 注册**：所有组件注册到 factory，支持运行时替换
- **TLM 松耦合**：组件间通过 TLM port 连接，不直接引用句柄
- **分层复用**：同一个 agent 在不同层级通过配置切换 active/passive

后面实战中会展开，这里先有个印象就行。

### 14.1.2 从简单到复杂：UVC 开发的 7 个层次

UVC 开发从简单到复杂，大致分这么几步：

1. **Monitor（只看不动）**：先搭一个 passive agent，能观测总线就行
2. **Driver（单向驱动）**：加上 driver 和 sequencer，让 VIP 能驱动 DUT
3. **Bidirectional（有来有回）**：处理 DUT 的响应，实现请求-应答
4. **Pipelined（流水线）**：多笔传输重叠执行，提升总线利用率
5. **Slave（换位思考）**：从 master 切换到 slave 角色，被动响应 DUT 请求
6. **Sequence 分层（代码组织）**：把 sequence 按低中高分层，提升复用性
7. **Virtual Sequence（全局协调）**：多个 agent 协作，编排复杂场景

这个系列按这个路径走，每篇一个层次，APB/AHB 实战贯穿。

下面先从 testbench 的整体结构说起。

---

## 14.2 UVM Testbench 标准层次

UVM testbench 的标准结构是一棵组件树：

![](SoC验证1_AI_assets/image-0056.png)

各层职责：

- **uvm\_test**：顶层，负责配置 env（通过 config\_db 传递 virtual interface 和配置对象）并启动 sequence
- **uvm\_env**：容器，组合 agent、scoreboard 等组件，建立 TLM 连接
- **uvm\_agent**：聚焦于特定 pin-level 接口的组件组合，是 UVC 的核心载体

关键原则：test 不关心 agent 内部怎么实现，只通过 config object 控制行为；env 只管组装和连接，不关心协议细节。

---

## 14.3 Agent 架构详解

Agent 是 UVC 的心脏。它围绕一个特定的 pin-level 接口，聚合三个核心组件：

![](SoC验证1_AI_assets/image-0057.png)

三个组件的职责

| 组件 | 职责 | 类比 |
| --- | --- | --- |
| **Driver** | 从 sequencer 获取 sequence\_item，转换为 pin-level 信号驱动 DUT | "翻译官"：把交易语言翻译成信号语言 |
| **Monitor** | 观测 DUT 信号，重建为 transaction，通过 analysis\_port 广播 | "记录员"：把信号语言翻译回交易语言 |
| **Sequencer** | 在 sequence 和 driver 之间路由和仲裁 sequence\_item | "调度员"：决定哪个 sequence 的交易先发 |

### 14.3.1 Active vs Passive

Agent 有两种工作模式，通过 `uvm_active_passive_enum` 控制：

- **UVM\_ACTIVE**：实例化 driver + sequencer + monitor。用于需要驱动 DUT 的场景（如 block-level 验证）
- **UVM\_PASSIVE**：仅实例化 monitor。用于只观测不驱动的场景（如 SoC-level 验证）

在 `build_phase` 中根据配置条件实例化：

```
class my_agent extends uvm_agent;
`uvm_component_utils(my_agent)

  my_agent_config  cfg;
  my_driver        drv;
  my_sequencer     sqr;
  my_monitor       mon;

functionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);

    // 获取 config
    if (!uvm_config_db#(my_agent_config)::get(this, "", "cfg", cfg))
      `uvm_fatal("NOCONFIG", "my_agent_config not set")

    // Monitor 始终创建
    mon = my_monitor::type_id::create("mon", this);

    // Driver 和 Sequencer 仅在 active 模式下创建
    if (cfg.active == UVM_ACTIVE) begin
      drv = my_driver::type_id::create("drv", this);
      sqr = my_sequencer::type_id::create("sqr", this);
    end
endfunction

functionvoid connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    if (cfg.active == UVM_ACTIVE) begin
      drv.seq_item_port.connect(sqr.seq_item_export);
    end
endfunction
endclass
```

注意：**monitor 永远存在**，不受 active/passive 影响。这是 Cookbook 的核心设计——观测和驱动解耦。

---

## 14.4 Config Object 模式

Cookbook 推荐用独立的 **Config Object** 管理 agent 配置，而不是通过 `uvm_config_db` 散落各种裸类型。

```
class my_agent_config extends uvm_object;
  `uvm_object_utils(my_agent_config)

  uvm_active_passive_enum  active = UVM_ACTIVE;
  bit                      has_functional_coverage = 1;
  bit                      has_scoreboard = 1;
  virtual my_interface     vif; //vif也放在cfg中，满足部分vseq监控intf的需求
endclass
```

为什么用 Config Object？

1. **内聚性**：一个 agent 的所有配置集中在一个对象里，不会漏配
2. **可追溯**：Config Object 可以用 `print()` 一次性打印所有配置
3. **可扩展**：新增配置项只需改 config class，不改 agent 接口
4. **嵌套友好**：Config Object 可以包含子 agent 的 Config Object，形成 "Russian Doll" 结构

```
env_config
  ├── agent_apb_config
  ├── agent_ahb_config
  └── scoreboard_config
```

在 test 中构建 config 对象，通过 `uvm_config_db` 传入 env：

```
class my_test extends uvm_test;
  my_env_config  env_cfg;

  function void build_phase(uvm_phase phase);
    env_cfg = my_env_config::type_id::create("env_cfg");
    env_cfg.agent_apb_cfg.active = UVM_ACTIVE;
    env_cfg.agent_ahb_cfg.active = UVM_PASSIVE;
    uvm_config_db#(my_env_config)::set(this, "env", "env_cfg", env_cfg);
  endfunction
endclass
```

---

## 14.5 Cookbook 的 VIP 开发关键原则

UVM Cookbook 总结了几条 VIP 开发的关键原则，贯穿整个系列：

### 14.5.1 Package 组织

Agent 类放在 verilog package 中，实现编译隔离和复用：

```
package apb_agent_pkg;
`include "uvm_macros.svh"
import uvm_pkg::*;

`include "apb_transaction.sv"
`include "apb_config.sv"
`include "apb_driver.sv"
`include "apb_monitor.sv"
`include "apb_sequencer.sv"
`include "apb_agent.sv"
`include "apb_sequences.sv"
endpackage
```

好处：不同协议的 package 互不依赖，编译顺序无关，可独立交付。

### 14.5.2 Factory 注册

所有组件必须用 `uvm_component_utils` 注册到 factory，这样 test 才能在运行时通过 factory override 替换组件类型：

```
class my_driver extends uvm_driver #(my_transaction);
  `uvm_component_utils(my_driver)
endclass
```

注册后，test 可以通过 factory override 在不修改 agent 代码的情况下替换 driver：

```
// 在 test 中：把所有 my_driver 替换为 my_error_inject_driver
my_driver::type_id::set_type_override(my_error_inject_driver::get_type());
```

### 14.5.3 Config Object 模式

第 4 章已详述。核心：用独立 Config Object 封装配置，不要用散落的 `uvm_config_db` 直接传裸类型。

### 14.5.4 TLM 松耦合

组件间通过 TLM port/export 连接，不直接引用对方的句柄：

- Driver 通过 `seq_item_port` 从 sequencer 获取 transaction
- Monitor 通过 `analysis_port` 向外广播 transaction
- 所有连接在 `connect_phase` 完成，编译时检查类型兼容性

---

## 14.6 Cookbook 推荐的分层复用策略

**"Russian Doll" 嵌套复用**是 Cookbook 推荐的分层策略。

![](SoC验证1_AI_assets/image-0058.png)

核心思想：

1. **Block-level**：Agent 设为 ACTIVE，驱动和监控 DUT 接口
2. **SoC-level**：将 block-level env 整体嵌入 SoC env，内部 agent 通过 config\_db 改为 PASSIVE
3. **Vertical reuse**：同一个 agent 类，在不同集成层级通过配置切换角色

```
// SoC-level test 中覆盖配置
uvm_config_db#(uvm_active_passive_enum)::set(this, "env.blk_env.agent", "is_active", UVM_PASSIVE);
```

你的 agent 代码只需要写一次，通过配置就能在 block-level（主动驱动）和 SoC-level（被动观测）之间切换。

---

## 14.7 实战：APB Monitor VIP

理论讲完，动手搭建第一个 UVC——一个 passive 的 APB Monitor VIP。

### 14.7.1 APB 协议速览

APB（Advanced Peripheral Bus）是 AMBA 协议族中最简单的总线，专为低带宽外设设计。它没有 burst、没有 pipeline、没有 out-of-order——每次传输都是独立的。

核心信号：

| 信号 | 方向 | 宽度 | 说明 |
| --- | --- | --- | --- |
| PCLK | Input | 1 | 时钟 |
| PRESETn | Input | 1 | 低有效复位 |
| PADDR | Master→Slave | 32 | 地址 |
| PSELx | Master→Slave | 1 | Slave 选择 |
| PENABLE | Master→Slave | 1 | 传输使能 |
| PWRITE | Master→Slave | 1 | 1=写, 0=读 |
| PWDATA | Master→Slave | 32 | 写数据 |
| PRDATA | Slave→Master | 32 | 读数据 |
| PREADY | Slave→Master | 1 | 传输完成（0=等待） |
| PSLVERR | Slave→Master | 1 | 传输错误 |
| PSTRB | Master→Slave | 4 | 字节选通（APB4 新增） |

APB 三状态 FSM：

![](SoC验证1_AI_assets/image-0059.png)

APB 写传输时序：

![](SoC验证1_AI_assets/image-0060.png)

APB 读传输时序：

![](SoC验证1_AI_assets/image-0061.png)

关键点：

- SETUP 阶段（第 2 拍）：PSEL=1, PENABLE=0，Master 驱动地址和控制信号
- ACCESS 阶段（第 3 拍起）：PENABLE=1，等待 PREADY=1
- PREADY=0 时所有信号保持不变，slave 插入等待状态
- PSLVERR 仅在 PREADY=1 且 PSEL=1 且 PENABLE=1 时有效

### 14.7.2 apb\_transaction 定义

```
class apb_transaction extends uvm_sequence_item;
`uvm_object_utils(apb_transaction)

randbit [31:0] addr;
randbit [31:0] data;
randbit        write;      // 1=write, 0=read
randbit [3:0]  strb;       // APB4 byte strobe

functionnew(string name = "apb_transaction");
    super.new(name);
endfunction

functionstring convert2string();
    return$sformatf("APB %s addr=0x%08h data=0x%08h strb=0x%1h",
                     write ? "WR" : "RD", addr, data, strb);
endfunction
endclass
```

### 14.7.3 apb\_monitor 实现

Monitor 是 passive agent 中唯一的活跃组件。它的职责：在 ACCESS phase 的 PREADY=1 时采样信号，封装为 transaction，通过 `analysis_port` 广播（代码中简写为 `ap`）。

```
class apb_monitor extends uvm_monitor;
`uvm_component_utils(apb_monitor)

virtual apb_interface  vif;
  uvm_analysis_port #(apb_transaction)  ap;

functionnew(string name, uvm_component parent);
    super.new(name, parent);
endfunction

functionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    ap = new("ap", this);
endfunction

task run_phase(uvm_phase phase);
    foreverbegin
      @(posedge vif.PCLK);

      // 复位期间不采样
      if (!vif.PRESETn) continue;

      // 等待 SETUP phase：PSEL=1, PENABLE=0
      if (vif.PSEL && !vif.PENABLE) begin
        apb_transaction txn = apb_transaction::type_id::create("txn");
        txn.addr  = vif.PADDR;
        txn.write = vif.PWRITE;
        txn.strb  = vif.PSTRB;

        // 等待 ACCESS phase 完成：PENABLE=1, PREADY=1
        @(posedge vif.PCLK);
        while (vif.PSEL && vif.PENABLE && !vif.PREADY) begin
          @(posedge vif.PCLK);
        end

        // 采样数据
        if (txn.write)
          txn.data = vif.PWDATA;
        else
          txn.data = vif.PRDATA;

        ap.write(txn);
      end
    end
endtask
endclass
```

关键设计：

- Monitor 只在 PREADY=1 时采样——这是 APB 协议规定的数据有效时刻
- `analysis_port.write()` 是非阻塞的，broadcast 给所有连接的 subscriber
- Monitor 不知道也不关心谁在监听，这是 TLM 松耦合的体现

### 14.7.4 apb\_agent 实现

Agent 把 Config Object、monitor 组装在一起：

```
class apb_agent extends uvm_agent;
`uvm_component_utils(apb_agent)

  apb_agent_config  cfg;
  apb_monitor       mon;

functionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    // 获取 config
    if (!uvm_config_db#(apb_agent_config)::get(this, "", "cfg", cfg))
      `uvm_fatal("NOCONFIG", "apb_agent_config not set")
    // Monitor 始终创建
    mon = apb_monitor::type_id::create("mon", this);
    // 本篇只用 passive 模式，不创建 driver 和 sequencer
    // 扩展为 active 时，参考 §3 的条件实例化方式：
    //   if (cfg.active == UVM_ACTIVE) begin
    //     drv = apb_driver::type_id::create("drv", this);
    //     sqr = apb_sequencer::type_id::create("sqr", this);
    //   end
endfunction

functionvoid connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    // 传递 virtual interface 给 monitor
    mon.vif = cfg.vif;
endfunction
endclass
```

### 14.7.5 apb\_config 定义

```
class apb_agent_config extends uvm_object;
  `uvm_object_utils(apb_agent_config)

  uvm_active_passive_enum  active = UVM_PASSIVE;  // 本篇只用 passive
  virtual apb_interface    vif;

  function new(string name = "apb_agent_config");
    super.new(name);
  endfunction
endclass
```

### 14.7.6 在 env 中实例化

```
class my_env extends uvm_env;
`uvm_component_utils(my_env)

  apb_agent        apb_agt;
  apb_agent_config apb_cfg;

functionvoid build_phase(uvm_phase phase);
    super.build_phase(phase);
    apb_cfg = apb_agent_config::type_id::create("apb_cfg");
    // vif 由 test 通过 config_db 传入
    if (!uvm_config_db#(virtual apb_interface)::get(this, "", "apb_vif", apb_cfg.vif))
      `uvm_fatal("NOVIF", "apb_interface not set")
    uvm_config_db#(apb_agent_config)::set(this, "apb_agt", "cfg", apb_cfg);
    apb_agt = apb_agent::type_id::create("apb_agt", this);
endfunction
endclass
```

至此，一个完整的 APB Monitor VIP 骨架就搭好了。

---

## 14.8 下篇预告：Seq-Sqr-Drv 握手机制

现在你有了一个能观测总线的 monitor，但它还不能驱动 DUT。要让 VIP "动起来"，需要理解 UVM 最核心的机制——**Sequence、Sequencer、Driver 三者握手**。

一句话总结：**Sequence 产生交易 → Sequencer 仲裁转发 → Driver 驱动信号**。

核心握手流程：

![](SoC验证1_AI_assets/image-0062.png)

Seq-Sqr-Drv 握手流程

两种 Driver 模式：**get\_next\_item / item\_done**（阻塞式，driver 处理完才允许 sequence 发下一笔）和 **get / put**（另一种握手方式），第 2 篇详解。

第 2 篇将详解每个步骤的内部机制，并用 APB Master VIP 实战演示。

-- 点个关注，追更此系列 --

---

# 15. Day5：OpenCode调用WMware虚拟机里的EDA工具

> 来源：https://mp.weixin.qq.com/s/IPO1NWE9GvA-r0-0RovL3g
> 作者：AI驱动IC
> update 2026/12/26 10 : 41

前面几篇文章介绍了Window11 WSL Ubuntu22.04下Digital-chip-design-agents和opencode的环境搭建以及采用Agent完成UART的架构和RTL设计。

[Day1:Windows11安装WSL2和Docker](https://mp.weixin.qq.com/s?__biz=MzcwNjI4Njg2MQ==&mid=2247483655&idx=1&sn=7d6930eaaf76ea8b8053328c5555dd3c&scene=21#wechat_redirect)

[Day2: Digital-chip-design-agents 介绍以及开发环境搭建](https://mp.weixin.qq.com/s?__biz=MzcwNjI4Njg2MQ==&mid=2247483689&idx=1&sn=212799c1c929b3e13b955e667bfea880&scene=21#wechat_redirect)

[Day3：IC Agent设计第一个项目UART\_架构篇](https://mp.weixin.qq.com/s?__biz=MzcwNjI4Njg2MQ==&mid=2247483692&idx=1&sn=9bdc28a42822c2cfc5527b461d5b9898&scene=21#wechat_redirect)

[Day4：IC Agent设计第一个项目UART之RTL篇](https://mp.weixin.qq.com/s?__biz=MzcwNjI4Njg2MQ==&mid=2247483747&idx=1&sn=f17f1285528a5d304d2f8511594d6129&scene=21#wechat_redirect)

---

这篇文章介绍OpenCode调用WMware虚拟机里的EDA工具，如vcs、verdi、spyglass、dc等。

方案蓝图

1. OpenCode+digital-chip-design-agents 跑在WSL Ubuntu22.04

2. EDA工具保留在WMvare虚拟机（CentOS7宿主机）

3. WSL 直接调用 CentOS EDA，全程无缝、不破坏环境

整体架构

```
【Windows 11】
   ↓ 运行【WSL Ubuntu 22.04】   → OpenCode（完美运行，无GLIBC报错）   → digital-chip-design-agents（完整芯片AI流程）   → 写 RTL / 生成脚本 / AI 辅助设计【CentOS 7 物理机】   → 所有 EDA 工具（VCS/Vivado/DC/Modelsim）   → 不改动任何系统、不升级GLIBC、100%稳定
```

实施步骤

1. WSL ↔ CentOS7 网络互通

在 CentOS7 查看 IP

```
ip a
```

例如你的 CentOS IP 是：

```
192.168.1.100
```

在 WSL 里测试连通

```
ping 192.168.1.100
```

2. WSL 直接远程调用 CentOS EDA

在 WSL 终端里直接执行：

```
ssh 你的CentOS用户名@192.168.1.100 "cd /你的工程目录 && vcs -full64 *.v"
```

例子：

```
ssh autumn@192.168.1.100 "cd /home/autumn/uart_demo && make sim"
```

效果：

命令在WSL输入 → EDA 在CentOS运行 → 结果返回WSL  

OpenCode可以全自动生成这种命令，帮你一键跑仿真！

3. OpenCode里直接调用EDA工具

现在你可以直接在 WSL 的 OpenCode 里，使用下面的指令，它会自动生成调用 CentOS EDA 的命令：

```
我现在在WSL Ubuntu22.04运行你，
我的EDA工具在CentOS7，IP是192.168.1.6，用户名autumn请调用VCS工具完成当前目录下的uart代码编译，跑通冒烟测试
```

![](SoC验证1_AI_assets/image-0063.png)

先检查远程服务器的VCS工具是否可用

![](SoC验证1_AI_assets/image-0064.png)

检查UART项目的文件

![](SoC验证1_AI_assets/image-0065.png)

创建VCS编译和仿真脚本

![](SoC验证1_AI_assets/image-0066.png)

同步代码到远程服务器，发现网络连接出现问题，检查发现是虚拟机没打开

![](SoC验证1_AI_assets/image-0067.png)

远程虚拟机开机后，Agent继续干活~

![](SoC验证1_AI_assets/image-0068.png)

远程虚拟机使用VCS完成代码编译，和冒烟测试

![](SoC验证1_AI_assets/image-0069.png)

使用远程服务器的verdi查看波形

![](SoC验证1_AI_assets/image-0070.png)

修改FDSB波形相关代码，以支持verdi

![](SoC验证1_AI_assets/image-0071.png)

使用verdi查看波形有多种方式

![](SoC验证1_AI_assets/image-0072.png)

选择方案1：在远程服务器直接打开波形

![](SoC验证1_AI_assets/image-0073.png)

到此OpenCode里直接调用EDA工具成功，后续继续完成整个IC流程开发。

---

# 16. 高速接口对接仿真验证？这事比你想的要麻烦得多

> 来源：https://mp.weixin.qq.com/s/Y68k1QB3eiv6RR8oi9gyIA
> 作者：cat_ic
> update 2026/12/26 10 : 45

---

做以太网PHY芯片验证这行，有一个问题早晚会碰到：

**你的芯片仿真跑得好好的，一上板子对接就挂了。**

---

## 16.1 问题从哪里来

单芯片仿真的时候，验证环境通常是这样的：一个VIP（Verification IP）扮演对端，给你发包、收包、模拟链路行为。

听起来没问题，但VIP是理想模型。它的时序干净、电平标准、握手规范，跟教科书一样。

真实世界里，对端芯片不是这样工作的。它有自己的时钟抖动，有自己的状态机，有时候还会在你没准备好的时候发一个奇怪的码字过来。

**这个gap，就是问题所在。**

---

## 16.2 DUT对接仿真是什么意思

简单说，就是把两个芯片的RTL同时拉进同一个仿真环境里，让它们真正地"打起来"——信号直连，时钟各自独立，状态机各自跑，互相影响。

这里有个关键点容易被忽略：

> 两个DUT的时钟域通常不同源，这不是bug，这是现实。

以太网场景里，TX侧发数据用的是恢复时钟或者本地参考时钟，RX侧要做CDR，两端根本不在同一个时钟域里。如果仿真环境里把两端时钟绑死，那验证的不是真实系统，是一个假系统。

---

## 16.3 搭这个环境，坑在哪

第一个坑：**接口信号的驱动冲突。**

两个DUT都有输出驱动，直连的时候需要明确谁驱动哪根线，不然仿真器会给你一堆X。

正确做法是按照信号方向明确连接，TX连RX，不能含糊。

---

第二个坑：**复位时序不对齐引发的假失败。**

两个DUT上电复位，状态机从头开始跑。如果两边复位不同步，一边已经在发Idle码，另一边还在初始化，链路协商就会失败。

这种失败在板级是正常现象，系统会重试。但在仿真里如果没有处理好，会误判为功能bug，浪费排查时间。

**复位策略****要在环境搭建阶段就想清楚，不是debug阶段再想。**

---

第三个坑：仿真速度。

两个完整的PHY RTL跑在一起，门级仿真基本不用想，RTL级也会很慢。一个完整的链路建立过程，可能就要跑几十微秒仿真时间，换算成仿真时间，够去喝两杯咖啡了。

这个问题没有银弹，只能在用例设计上做取舍——**不是所有场景都需要全流程跑，关键路径重点覆盖。**

---

## 16.4 这样做能解决什么

对接仿真的核心价值，是把两个独立设计的状态机放在一起，看它们能不能正确地"磨合"。

链路协商、速率切换、错误恢复这类场景，VIP根本模拟不出来真实对端的行为细节。**只有两个真实RTL对打，才能暴露那些藏在状态机交互里的时序问题。**

有一类bug特别典型：DUT A在发完AN（Auto-Negotiation）报文之后，等待对端ACK的窗口只有N个时钟周期，而DUT B因为内部处理延迟，回ACK的时间正好卡在窗口边缘。单独看两个DUT都没问题，合在一起就挂了。

这种问题，不做对接仿真，只能等上板子之后靠示波器找。

---

## 16.5 最后说一点

很多团队不做DUT对接仿真，原因通常是"环境搭建复杂"、"仿真太慢"。

这两个理由都成立，但这不是不做的理由，而是**需要在项目早期就规划进去的成本**。

等到流片回来上板对接失败，再回头补仿真，那个成本才是真的高。

---

*以太网PHY | 高速接口 | 芯片验证*

---

# 17. 芯片架构分析框架（4）— 总线与互连协议验证

> 来源：https://mp.weixin.qq.com/s/RERTrt6JAjKZVGciRObGow
> 作者：福尔摩芯
> update 2026/12/26 10 : 46

## 17.1 VIP checker 全绿之后，还有哪些问题必须自己证明？

验证意识进阶计划 · 第6期

上一期讲完控制类IP的坑，这期我们继续到**协议类 IP**，这类IP最普遍的问题是 **"协议合规但不合理"**。

AXI VIP 的 assertion 全挂上，跑三天仿真，一条 failure 没有。波形干净、burst 没跨 4K、outstanding 计数也对。然后芯片回来——吞吐量比预期低了 40%。

**为什么 checker 全绿还会挂？** 核心在于协议类 IP 跟其他 IP 的**正确性模型不同**。

控制类 IP的正确性是"内部的"——你画完状态机，每一跳都跟 spec 对过，死锁不存在。数据类 IP 的正确性是"统计的"——算对 100 次不代表第 101 次不会算错。

**协议类 IP 夹在中间。它的正确性是"外部的"——你的设计和别人的设计之间隔着一本不完整的 spec。** spec 写满了"can""should""may"：跟你说"must support outstanding"，但没告诉你支持几个才够；跟你说"can support out-of-order"，但没告诉你乱序窗口多大才不会拖死吞吐量。

所以协议验证真正的困难不在第一层——你干没干 spec 禁止的事，VIP checker 帮你看了。难在第二层：**spec 没禁止的那些行为，在边界条件下会不会退化。**

---

## 17.2 常规验证能覆盖的 L1 Bug

下面这些 AXI bug，VIP assertion 全开就能抓。注意别把 assertion severity 设成 warning 就行。

**4K 边界穿越** — burst 跨 4KB 地址线，VIP assertion 全覆盖。

**同 ID 乱序返回** — 同一 ARID/AWID 的 response 必须按序返回，乱一个 instant fail。

**Exclusive Access 协议错误** — Exclusive read/write 通道返回码不匹配。前提是你的 sequence 真发了 Exclusive 访问。

**Byte Strobe 不对齐** — WSTRB、WDATA 位宽、地址对齐三者约束。窄位宽传输最容易踩。

**Handshake 超时** — VALID 拉高 READY 永远不来，timeout checker 能抓。

**自查 checklist：**

▸ 1. VIP assertion 全开，severity 设 error。

▸ 2. 覆盖率跑满 spec 定义的 transaction 类型（含 Exclusive、FIXED burst、narrow transfer）。

▸ 3. Scoreboard 比对数据值和 ID 归属。

---

## 17.3 那些酿成事故的大坑

### 17.3.1 Bug 1：Write data 先于 write address 到达——死锁

Intel Agilex 官方 errata 就出过一个这样的 bug（PCN adv2221）。

先收到数据，再收到地址。诶，AXI spec 里是允许的！但当 W channel 先于 AW channel 激活，slave 永远在等地址到来，W channel 永远被占住——双向死锁。

**什么模块会产生这种激励？** 异步桥（跨时钟域的 AXI bridge）、独立通道缓冲的 interconnect、DMA 引擎的预取逻辑——不同 channel 走不同物理路径，相对时序天然不确定。常规随机仿真撞不上，不是因为激励不够随机，是约束方向错了——VIP agent 默认就是 AW 先发或同 cycle 发。

**怎么抓到**：别靠随机，定向造。写一个 sequence，显式 override 时序约束：强制 WVALID 在 AWVALID 之前 asserted。打 100 次，死了就是有。

### 17.3.2 Bug 2：Outstanding 打满之后的吞吐量断崖

你的设计支持 16 个 outstanding read。随机仿真发一堆 read，VIP 没报违例。但你画一条吞吐量曲线——横轴 outstanding 数量，纵轴吞吐量——当 counter 接近 16 时，曲线是往下掉的。

可能的原因：outstanding 队列的仲裁在"满队列插入"时退化成线性扫描；或者 response reorder 的 CAM 在近满时匹配延迟暴涨。这不违反协议，VIP 看不出来。

**怎么抓到**：做压力测试。构建一个 sequence 持续以最大 outstanding depth 发包，同时对端拉低 RREADY / BREADY 注入随机反压。按 1000-cycle 窗口统计完成吞吐量，连跑 100 万 cycle。曲线单调下降——你就有资源泄漏。压力测试的目的不在"发现 bug"——在"确认没有退化"。加三个计数器（吞吐量、平均延迟、outstanding depth 平均值），不超过 50 行 SystemVerilog，放 monitor 里就行。

### 17.3.3 Bug 3：Write interleaving 的数据粘合

不同 ID 的 write data 可以在总线上交错着发——诶，spec 是允许的。但如果你不同 ID 的 write data 共用了一套 buffer，比如一个 FIFO 按到达顺序不分 ID 地存。

ID=0 的 burst 发到一半，ID=1 插进来发了一个 beat，然后 ID=0 继续发——FIFO 里的数据就粘了：ID=0 的 data、ID=1 的 data、ID=0 的 data。接收端按 ID 分拣的时候，数据跟 ID 对不上。

随机仿真可能永远撞不上——不同 ID 在同一 cycle 交错发送的概率太低。

**怎么抓到**：定向构造。开两个不同 ID 的 write sequence，难度分三级递增：

▸ **交替**：ID=0 发完一个 burst，ID=1 发一个 burst

▸ **交叠**：ID=0 发一个 beat，让 ID=1 插进来发一个 beat，切回去

▸ **背靠背**：ID=0 发一个 beat，ID=1 发一个 beat，同一个 cycle 无缝切换

三级都跑过，看 scoreboard。**关键不在比数据值——数据值比对大家都做了——关键在比"这笔数据属于哪个 ID"。** 多存一个 transaction ID 字段，很多环境漏了这一项。

### 17.3.4 Bug 4：PCIe 虚拟通道的流控饿死

> 这就是 **AXI 的 outstanding 断崖换了一身 PCIe 的衣服**——流控资源被一条路径独占，其他路径饿死。

PCIe 的 flow control 是 credit-based：接收端定时发 FC Update DLLP 告诉发送端自己还有多少 buffer。VC0（默认虚拟通道）大家都测过，没问题。非默认虚拟通道（VC1~VC7）就不一样了——很多 IP 只在 VCx 有活跃 TLP 时才发 FC Update。

这就形成了一个死循环：VCx 没活动 → 不发 FC Update → 发送端以为接收端满了 → 不往 VCx 发 TLP → VCx 永远没活动。一个 VC 被永久饿死，常规仿真看不出来——VC0 都跑得通。

**怎么抓到**：先定向激活 VCx（发几个 TLP 把通道弄醒），然后跑系统级长时压力测试，监控各 VC 的吞吐量是否归零。在环境里加个心跳机制——定期在 VCx 上发一个最小 TLP，强推 FC Update 刷新，验证流控在所有 VC 上都是活的。

### 17.3.5 Bug 5：链路断开恢复时重传缓存未清空

> 这就是**状态机跳转的窄窗口里残留下了上一次的寄存器值**——跟 AXI 里 reset 后 FIFO 指针没归零同一种逻辑 bug，只是藏在一个更难命中的时序窗口后面。

PCIe Data Link 层进入 DL\_Inactive 后，spec 要求把 NEXT\_TRANSMIT\_SEQ 复位到 0、ACKD\_SEQ 复位到全 1、REPLAY\_NUM 复位、retry buffer 清空。但有些实现里这个复位没发生——寄存器保留了旧值，retry buffer 残存着旧 TLP。

链路恢复后，第一个发出去的 TLP 的 sequence number 不是 0，是上次残留的值。接收端按自己已复位到 0 的 NEXT\_RCV\_SEQ 收包——序列号对不上，整条链路重建失败。仿真极难命中：reset → DL\_Inactive → recovery 的时序窗口非常窄，随机打不到。

**怎么抓到**：定向控制 DL\_Inactive 的触发和恢复时机，用 SVA 锁恢复后第一个 TLP 的 sequence number 必须是 0。也可以上 formal——在 replay buffer 状态机上穷举所有状态跳转路径。注意：完整的 AXI bridge 带大容量异步 FIFO，formal 推不动。但 replay buffer 这种窄而深的点，正好是 formal 的舒适区。

---

## 17.4 AXI → PCIe → 任何协议

换一个协议，核心坑的形态不变，只是术语换了：

| AXI | PCIe | 同一种坑 |
| --- | --- | --- |
| outstanding depth 管理 | credit-based flow control | 流控资源耗尽→吞吐量退化 |
| out-of-order response 乱序窗口 | sequence number + replay | 乱序/重传与状态机交互 |
| write interleaving（不同ID） | TLP interleaving across VCs | stream 交叉→数据归属错乱 |
| AXI assertion | PCIe compliance test suite | checker 全绿≠没问题 |

下次做 PCIe 流控验证，第一件事就是画各 VC 的 credit 消耗曲线。下次做多 stream 交叉协议，先把 ID 归属比对挂上。

**协议可以换，核心验证意识不换。**

---

## 17.5 总结

VIP + assertion 只解决第一道防线——"你没违反协议"。常规验证能抓到所有 L1 合规 bug，但也只到 L1。

剩下的活是你的：

▸ spec 写了"can"的地方你还得定义"should"；

▸ checker 全绿之后你还得问"有没有退化"；

▸ 吞吐量曲线往下走你还得找谁在漏；

▸ 数据值对了你还得问"归属对不对"；

▸ formal 不能替你签收，但能在你最窄的那个窗口替你穷举。

协议验证的核心能力不是会用 VIP——是知道 VIP checker 绿了之后，还有什么问题必须自己证明。

---

— END —

---

# 18. 认识soc中的link.ld和start.s

> 来源：https://mp.weixin.qq.com/s/4amFlX--z0lg5SLeXaeAIw
> update 2026/12/26 10 : 47

SoC 中  start.s  与  link.ld  作用+语法规范（极简吃透版）

## 18.1 整体关系

- start.s：汇编启动入口文件，裸机/RTOS 最先执行的第一行代码，做硬件初始化、栈初始化、BSS 清零、跳转到C入口。

- link.ld：链接脚本(Linker Script)，给 GCC/ld 用，规划整个SoC的内存布局、代码/数据段存放地址、栈/堆位置、外设地址映射。

- 编译流程： start.s  汇编成.o → 和其他.c/.o 一起 → 用  link.ld  链接 → 生成带绝对地址的固件.bin/elf。

## 18.2 start.s 作用 + 语法规范

1. 核心作用

1. 复位入口：CPU 上电/复位后 PC 跳转到这个文件的入口地址。

2. 关中断、关MMU/缓存（ARM/RISC-V 必备）。

3. 初始化栈指针 SP（C语言依赖栈，必须先设SP）。

4. 清零 BSS 段（全局未初始化变量，必须手动清0）。

5. 初始化全局数据段 DATA（把Flash拷贝到RAM）。

6. 跳转到 C 语言入口  main  或  \_start 。

2. 语法规范（RISC-V/ARM 通用汇编规则）

基础语法

- 伪指令、寄存器、指令大小写不敏感，习惯小写。

- 标号 label:  代表地址，冒号不能省。

- 注释： #  单行注释。

- 伪指令常用：

-  .global \_start  ：声明全局入口，让链接脚本能识别

-  .section .text  代码段

-  .section .data  数据段

-  .section .bss  未初始化变量段

-  .align 4  4字节对齐

标准固定结构模板（RISC-V示例）

## 18.3 声明全局入口
.global \_start
\_start:
    # 1. 设置栈指针
    li sp, 0x80001000

    # 2. 清零BSS段
    la a0, \_\_bss\_start
    la a1, \_\_bss\_end
bss\_loop:
    bge a0, a1, bss\_end
    sw zero, 0(a0)
    addi a0, a0, 4
    j bss\_loop
bss\_end:

    # 3. 跳转到C主函数
    jal main

关键： \_\_bss\_start  /  \_\_bss\_end  是在 link.ld 中定义的符号，汇编直接引用。

3. start.s 硬性规范

1. 必须用  .global \_start  导出入口，否则链接找不到入口。

2. 必须先设栈，否则C函数调用直接崩。

3. 必须手动清BSS，否则全局未初始化变量是随机值。

4. 不能依赖C库，只能用汇编基础指令。

## 18.4 link.ld 链接脚本 作用 + 语法规范

1. 核心作用

1. 定义内存区域：划分 Flash、RAM、外设寄存器地址空间。

2. 指定各段存放地址：

-  .text  代码段 → 存Flash

-  .data  初始化全局变量 → Flash存放加载镜像，运行拷贝到RAM

-  .bss  未初始化全局变量 → 占用RAM，不占Flash

-  .rodata  常量字符串/只读数据

3. 自定义符号： \_\_bss\_start 、 \_\_bss\_end 、 \_stack\_top  供 start.s 使用。

4. 定义栈、堆起始地址和大小。

5. 约束代码对齐、段排布顺序。

2. 核心语法规范

1）MEMORY 语法：定义内存块

MEMORY

{

  FLASH (rx)  : ORIGIN = 0x00000000, LENGTH = 512K

  RAM   (rwx) : ORIGIN = 0x80000000, LENGTH = 256K

}

-  ORIGIN ：起始地址

-  LENGTH ：内存大小

- 属性： r 读  w 写  x 可执行

2）SECTIONS 语法：排布各个段

SECTIONS
{
  . = ORIGIN(FLASH);   /\* 当前地址指针从Flash起始开始 \*/

  .text : {            /\* 代码段 \*/
    . = ALIGN(4);
    \*(.text)
    \*(.text.\*)
  } > FLASH            /\* 放到FLASH内存 \*/

  .rodata : {          /\* 只读常量 \*/
    . = ALIGN(4);
    \*(.rodata)
    \*(.rodata.\*)
  } > FLASH

  .data : {            /\* 初始化数据段 \*/
    . = ALIGN(4);
    \_\_data\_load = LOADADDR(.data);
    \*(.data)
  } > RAM AT> FLASH   /\* 运行在RAM，加载镜像存Flash \*/

  .bss : {             /\* 未初始化BSS段 \*/
    . = ALIGN(4);
    \_\_bss\_start = .;
    \*(.bss)
    . = ALIGN(4);
    \_\_bss\_end = .;
  } > RAM

  /\* 自定义栈符号 \*/
  \_stack\_top = ORIGIN(RAM) + LENGTH(RAM);
}

3）关键语法关键字

-  .  ：当前地址计数器，极其核心

-  ALIGN(n)  ：按n字节对齐

-  > FLASH / > RAM  ：指定段归属哪个内存

-  AT> FLASH  ：运行地址在RAM，加载地址在Flash

-  \*(.text)  ：所有文件的 .text 段都聚合进来

-  \_\_xxx = .  ：把当前地址赋值给自定义符号，汇编可  .extern  引用

3. link.ld 设计规范

1. 段顺序固定：text → rodata → data → bss

2. BSS 一定要标记起止符号  \_\_bss\_start  /  \_\_bss\_end  给 start.s 清0用。

3. 栈顶一般定义在RAM最高地址，向下生长。

4. 外设寄存器地址一般用  PROVIDE()  定义全局地址符号。

5. 所有地址必须和 SoC 芯片手册总线地址映射严格一致。

## 18.5 两者联动核心流程

1. SoC 上电 → PC = 复位地址 → 执行  start.s

2.  start.s  引用  link.ld  定义的  \_\_bss\_start  /  \_\_bss\_end  清BSS

3. 链接脚本把 .text/.data/.bss 固定到SoC指定Flash/RAM地址

4. 链接输出ELF/BIN，烧录到SoC Flash运行

## 18.6 一句话总结

- start.s：汇编启动脚手架，做底层初始化、栈、BSS清零、跳转C入口，是SoC上电第一行代码。

- link.ld：内存布局施工图，规定代码、数据、栈、Flash/RAM地址划分，给链接器定地址规则。

- 语法上：start.s 是标准汇编语法；link.ld 是 GNU ld 专属链接脚本语法，核心是  MEMORY  +  SECTIONS  + 地址计数器  . 。

可直接商用的 SoC 裸机模板

配套：RISC-V start.s + link.ld

适配 GCC 工具链，可直接用于自研SoC、FPGA 裸机，拿来就能编译。

## 18.7 link.ld 链接脚本（完整可直接用）

/\* GNU Linker Script for RISC-V SoC \*/

MEMORY

{

    /\* 根据你的SoC地址映射修改这两行 \*/

    FLASH (rx)  : ORIGIN = 0x00000000, LENGTH = 512K

    RAM   (rwx) : ORIGIN = 0x80000000, LENGTH = 256K

}

SECTIONS

{

    /\* 地址计数器从Flash起始开始 \*/

    . = ORIGIN(FLASH);

    /\* 代码段 \*/

    .text : ALIGN(4)

    {

        . = ALIGN(4);

        \*(.text.entry)

        \*(.text)

        \*(.text.\*)

    } > FLASH

    /\* 只读数据：常量、字符串 \*/

    .rodata : ALIGN(4)

    {

        . = ALIGN(4);

        \*(.rodata)

        \*(.rodata.\*)

    } > FLASH

    /\* 已初始化全局数据

     \* 运行地址在RAM，加载镜像存Flash

     \*/

    .data : ALIGN(4)

    {

        . = ALIGN(4);

        \_\_DATA\_LOAD = LOADADDR(.data);

        \_\_DATA\_START = .;

        \*(.data)

        \*(.data.\*)

        \_\_DATA\_END = .;

    } > RAM AT> FLASH

    /\* BSS段：未初始化全局变量 \*/

    .bss : ALIGN(4)

    {

        . = ALIGN(4);

        \_\_BSS\_START = .;

        \*(.bss)

        \*(.bss.\*)

        \*(COMMON)

        . = ALIGN(4);

        \_\_BSS\_END = .;

    } > RAM

    /\* 栈顶：RAM 最高地址，栈向下生长 \*/

    \_STACK\_TOP = ORIGIN(RAM) + LENGTH(RAM);

}

## 18.8 start.s 启动汇编（RISC-V 标准裸机启动

/\* SoC 复位启动文件 start.s \*/

.global \_start

.global \_STACK\_TOP

.extern main

/\* 复位入口放在 .text.entry 段 \*/

.section .text.entry

\_start:

    /\* 1. 初始化栈指针 \*/

    la sp, \_STACK\_TOP

    /\* 2. 把 .data 从 Flash 拷贝到 RAM \*/

    la a0, \_\_DATA\_LOAD

    la a1, \_\_DATA\_START

    la a2, \_\_DATA\_END

data\_copy\_loop:

    bgeu a1, a2, data\_copy\_done

    lw t0, 0(a0)

    sw t0, 0(a1)

    addi a0, a0, 4

    addi a1, a1, 4

    j data\_copy\_loop

data\_copy\_done:

    /\* 3. 清零 BSS 段 \*/

    la a0, \_\_BSS\_START

    la a1, \_\_BSS\_END

bss\_clear\_loop:

    bgeu a0, a1, bss\_clear\_done

    sw zero, 0(a0)

    addi a0, a0, 4

    j bss\_clear\_loop

bss\_clear\_done:

    /\* 4. 跳转到C语言主函数 \*/

    jal ra, main

    /\* 若main返回，死循环 \*/

dead\_loop:

    j dead\_loop

## 18.9 关键语法 & 作用极简说明

1. link.ld 核心要点

1.  MEMORY ：划分Flash/RAM 起始地址+大小，和SoC 总线地址严格对应。

2.  .  地址计数器，当前编排到哪个地址。

3.  ALIGN(4)  4字节对齐，RISC-V/ARM 必须对齐。

4.  > FLASH  运行在Flash； > RAM AT> FLASH  运行在RAM、镜像存Flash。

5. 导出符号： \_\_BSS\_START 、 \_\_BSS\_END 、 \_STACK\_TOP  给汇编直接引用。

2. start.s 标准流程

上电固定四步：

1. 设置栈指针  sp （不设栈无法跑C函数）

2. 拷贝.data：把Flash里初始化全局变量搬运到RAM

3. 清零.bss：全局未初始化变量清0，避免随机乱值

4. 跳转  main  进入C业务逻辑

## 18.10 配套 Makefile 编译命令（可直接用）

CROSS\_COMPILE = riscv64-unknown-elf-

AS = $(CROSS\_COMPILE)as

CC = $(CROSS\_COMPILE)gcc

LD = $(CROSS\_COMPILE)ld

OBJCOPY = $(CROSS\_COMPILE)objcopy

OBJS = start.o main.o

all: firmware.bin

%.o: %.s

 $(AS) -o $@ $<

%.o: %.c

 $(CC) -c -march=rv32imac -mabi=ilp32 -o $@ $<

firmware.elf: $(OBJS) link.ld

 $(LD) -T link.ld $(OBJS) -o firmware.elf

firmware.bin: firmware.elf

 $(OBJCOPY) -O binary firmware.elf firmware.bin

clean:

 rm -f \*.o \*.elf \*.bin

## 18.11 使用修改指引

1. 在  link.ld  里改 FLASH/RAM 起始地址、大小 为你SoC实际地址。

2. 如果是32位RISC-V，Makefile 保持  rv32imac ；64位改成  rv64imac 。

3. 不用改 start.s，直接新增  .c  文件写业务代码即可。

## 18.12 link.ld 官方规范（GNU LD 链接脚本）

1. 官方手册（必读）

- 完整PDF手册（最新版）：https://sourceware.org/binutils/docs-2.45/ld.pdf

- 在线HTML版：https://sourceware.org/binutils/docs/ld/

- 核心章节：3. Linker Scripts（语法全在这里）

## 18.13 start.s 官方规范（GAS 汇编 + RISC-V/ARM 架构）

1. 汇编器官方手册（GAS）

- GNU Assembler (as) 手册：https://sourceware.org/binutils/docs/as/

- RISC-V 汇编官方手册：https://github.com/riscv/riscv-asm-manual/blob/master/riscv-asm.md

- ARM 汇编官方手册：https://developer.arm.com/documentation/dui0489/latest/

---

# 19. [芯片前仿真中的两个重要参数]

> 来源：https://mp.weixin.qq.com/s/zCmi12gO7LBIjNQ_07JDvA
> 作者：colonel
> update 2026/12/26 10 : 49

在芯片前仿真中，`-nospecify`和`-notimingcheck`是用于控制仿真行为的选项，主要涉及时序约束和路径延迟的忽略。

-nospecify:

Suppresses module path delays and timing checks in specify blocks.

功能：该选项用于忽略模块或设计中所有 `specify` 块定义的时序路径延迟和时序检查。

效果：启用 `-nospecify` 后，仿真器会跳过 `specify` 块中的延迟时间，仅验证逻辑功能是否正确。

- **加速仿真速度：避免计算时序路径延迟，减少仿真时间。**
- **适用场景：纯功能验证阶段，或时序信息未完善时。**

**作用对象**：Verilog 代码中的 `specify`块。在标准单元库（如 `.v`文件）中，每个门单元（如与门、触发器）都会用 `specify`块来定义引脚之间的传输延时（timing arcs）和内部时序检查逻辑。

**specify 块语句主要有以下功能：**

- 指定路径延迟；（定义 specparam 常量）
- 在电路中设置时序检查。

```
module my_flop (q, d, clk);
  output q;
  input d, clk;
  reg q;
  always @(posedge clk) begin
    q <= d;
  end
  // 指定specify块
  specify
    specparam t_setup = 2, t_hold = 1, t_delay = 5;
    // 路径延时：从时钟到输出q的延时
    (posedge clk => (q : d)) = t_delay;
    // 时序检查：建立与保持时间检查
    $setup (d, posedge clk, t_setup);
    $hold  (posedge clk, d, t_hold);
  endspecify
endmodule
```

**功能**：开启此选项后，仿真器会**完全屏蔽**这些 `specify`块里定义的所有**延时信息和时序检查逻辑**。

**目的**：在进行**门级前仿**（综合后，布局布线前）时，由于此时还没有真实的物理延时数据（SDF 文件），如果不加此选项，仿真器会使用库中默认的理想延时，这可能会导致仿真行为**不符合预期或出现大量无意义的时序违例**。加上它，是为了进行“零延时”的功能验证，**确保综合过程没有引入功能错误。**

## 19.1 -notimingcheck:

Suppresses timing checks。

**作用对象：**主要针对设计代码中显式编写的系统任务（System Tasks），例如 `$setup`（建立时间检查）、`$hold`（保持时间检查）、`$recovery`、`$removal`等。这些任务有时也会放在 `specify`块中，但也可能直接写在 `always`块里。

**功能**：开启此选项后，仿真器会**全局关闭**所有的时序检查任务（如建立时间、保持时间、时钟周期等）。仿真器不再检测信号是否违反了建立时间或保持时间，也不会报告相关的警告或错误。

**目的**：同样是为了在**门级前仿**中消除时序违例带来的干扰。在前仿阶段，网表的延时是不准确的（通常是理想或单位延时），此时做严格的时序检查没有意义，反而会掩盖真正的逻辑功能问题。

![](SoC验证1_AI_assets/image-0074.png)

```
module example (input clk, input data, output reg q);
    always @(posedge clk) q <= data;    // 假设定义了时序检查（实际需通过系统任务实现）    // specify    //     $setuphold(posedge clk, data, 2, 1);    // endspecifyendmodule
```

## 19.2 区别与联系：

**范围不同**：`+nospecify`屏蔽的一般是标准单元库文件（`.lib`转成的 `.v`）中 `specify`块自带的延时和检查；而 `+notimingcheck`屏蔽的是设计代码（RTL 或网表）中显式写出的 `$setup`等系统任务。

**配合使用**：**在实际的门级前仿脚本中，这两个选项通常会成对使用（即同时加上****`+nospecify +notimingcheck`****），以确保彻底关闭所有不准确的时序信息，让仿真专注于验证网表的逻辑功能是否正确。**

---

# 20. run_test 跑起来了，仿真却一直不结束？【SoCV3.0实战教程 第21讲】

> 来源：https://mp.weixin.qq.com/s/WJ6zkHfjLuFoYzvnoFbhjg
> 作者：处芯积律
> update 2026/12/26 10 : 49

仿真挂死不结束，常见是 **run\_phase** 里忘了 `drop_objection`；UVM 要靠 objection 告诉仿真何时停。环境是一棵 component 树：`run_test()` 起根，**test** 建 **env**，env 挂 **agent**、scoreboard 等，agent 里再建 sequencer、driver、monitor，用 TLM 把激励和数据串起来。

**build\_phase** 自顶向下 `type_id::create` 搭子件；**connect\_phase** 自底向上接 port/export。transaction、sequence 是 **uvm\_object**，不进树；driver、env 等是 **component**，走 phase。agent 分 active（有 driver+sequencer）和 passive（只 monitor）；组件用工厂 `create`，便于运行时替换类型。

文里对照 **ISP/sim**、**QSPI/sim** 里 test、agent、scoreboard 的搭法，看层次怎么长。本文基于处芯积律 RISC-V SoC3.0 项目（以下简称 SoC3.0 项目），结合文内 `ISP/sim`、`QSPI/sim` 等路径，把 UVM 树、phase 顺序和 objection 习惯落回工程目录，帮你少踩树搭反、connect 漏连、仿真不收口的坑。

《基于RISC‑V SoC 3.0 实践项目——系统化实战教程》

第二十一讲 模块五 · UVM实战 21 — UVM 架构概览

![](SoC验证1_AI_assets/image-0075.png)

![](SoC验证1_AI_assets/image-0076.png)

![](SoC验证1_AI_assets/image-0077.png)

![](SoC验证1_AI_assets/image-0078.png)

![](SoC验证1_AI_assets/image-0079.png)

![](SoC验证1_AI_assets/image-0080.png)

![](SoC验证1_AI_assets/image-0081.png)

![](SoC验证1_AI_assets/image-0082.png)

---

# 21. 芯片验证这件事，做到位了才叫干活，做不到位只是在交差

> 来源：https://mp.weixin.qq.com/s/jOQ2UOOsqyaZ6lS5TjEO3Q
> 作者：make ic
> update 2026/12/26 10 : 49

芯片在规格文档（spec）里写了一个功能，验证要回答的问题就一个：

> **这个功能，芯片真的实现了吗？**

听起来简单，实际上这个问题很难回答。

很多工程师写用例的习惯是”照着spec翻译”——spec说寄存器写1触发中断，那就写一个用例，配置寄存器，等中断，检查标志位。过了，打勾，下一条。

这种方式表面上覆盖了功能，实际上验证的深度远远不够。

举个场景：某个模块的FIFO溢出中断，用例跑过了，但上线后RTL有一个边界条件的bug——当FIFO恰好在同一拍写满又读出时，中断信号会被吞掉。这种情况，”照着spec翻译”的用例完全不会触发。

**`关键点`**：验证的核心，是验证”功能在所有合理条件下都正确”，而不是验证”在最简单的条件下能过一次”。

---

## 21.1 验证工程师最容易踩的坑

有一个坑几乎所有人都踩过：**把”跑通了”当成”验过了”**。

用例仿真没有报错，波形看起来正常，Regression全绿。然后信心满满地说这个feature已经verified。

但有没有想过：

- Checker够不够严格？
- 有没有覆盖reset之后的重新配置？
- 多个功能同时激活时，交互行为有没有验证？

```
1. // 一个常见的不严谨checker写法
2. if(dut.int_flag ==1)
3. $display("PASS");
4. // 问题：只检查了flag，没有检查中断触发时序、持续周期、清除逻辑
```

这段代码不是在否定你，很多老工程师也这么写。问题在于，`$display("PASS")` 给了团队一种”功能通过了”的错误信号。

验证的本质是**发现问题**，而不是证明没问题。这两件事方向完全相反，思维方式也不同。

---

## 21.2 验证用例，应该怎么组织？

验证用例的设计，有几个维度不能少：

**① 功能的基本路径** — 最直接的使能路径，这是入门，不是终点。

**② 边界条件** — 最大值、最小值、临界值。这里藏bug概率最高。

**③ 功能关闭路径** — 功能使能后，关闭是否干净？有没有残留状态？

**④ 错误注入** — 给非法配置，芯片能否正确响应，而不是”随机行为”？

这四个维度加在一起，才勉强算覆盖了一个feature。**漏掉任何一个，都是在给流片埋地雷。**

---

## 21.3 一个让团队很难受的真相

做验证这行，有一种压力来自于进度。

项目到了后期，leader问：”这个feature验完了吗？” 大部分工程师的第一反应是看用例跑没跑过，而不是认真想”我真的验全了吗”。

这种文化很危险。**进度压力不应该成为降低验证质量的理由**，但现实就是会这样。

有经验的工程师会在早期就建立严格的feature checklist，把验证的维度提前定义清楚，这样到了后期不会因为”觉得差不多了”就草草收尾。

验证这件事，**做到位和做了，是两件完全不同的事**。

---

## 21.4 最后说一句

feature验证是验证体系里最基础的一层，但也是最容易被轻视的一层。

很多团队花大量时间做随机验证、覆盖率收集，却在最基础的”这个功能到底有没有实现”上留了漏洞。

**`技术准确性的底线`**：每一条feature验证用例，都应该能清楚回答”我在验什么，预期行为是什么，Checker检查了什么”。说不清楚的，大概率没验好。

---

# 22. [SoC验证]UVM环境和C环境的融合

> 来源：https://mp.weixin.qq.com/s/ZXbBH5QZCpB6bqJ_P-E03g
> 作者：欢乐君
> update 2026/12/26 10 : 50

一 背景

随着验证技术的发展，验证语言和验证方法学也发生明显的变化，到了现在，基本形成了以UVM为主、C语言为辅的SoC验证方法学。UVM层次化的平台结构、组件化的管理方式，使得其成为验证的首选，无论是UT、IT还是ST，UVM都成为了最优的验证方案，之所以还会用到C语言，也只是因为在SoC中有CPU的存在，且考虑到芯片真实运行逻辑，需要C语言配合真实CPU仿真一些特点的场景，在SoC中，C环境也就成了必不可少的一环。因此，在SoC验证中，最优的验证方案就是UVM+C共同组成完整的验证平台。

但是，UVM是基于systemverilog语言编写的一套组件化的验证环境，不管是编译流程还是执行方式，都与C语言不一样。所以很多时候，大家都是当成两套验证平台在使用，并没有完全的融合成一体，这样造成同一颗芯片，但是却有两套验证环境，不管是运行还是维护都很不友好，很多需要两套环境配合的操作很难实现。因此，如何实现UVM环境和C环境的融合，让两套环境变成一套环境，既可以独立运行，又可以相互配合，成为验证工作中的一个重要任务，也是推动验证技术发展至关重要的环节。

## 22.1 UVM验证环境

![](SoC验证1_AI_assets/image-0083.png)

在UT和IT的验证中，UVM是绝对的首选验证方案，可以完全发挥出UVM的所有优势。我们只需要根据UT和IT的特性，在接口上挂在多个agent，每个agent独立完成自己的任务，实现激励的触发和结果的采样和比对。在UT和IT的验证中，在使用UVM时重点在于一下几点：

※ 激励的产生和发射

激励的产生由sequence实现，不同的sequence产生不同的激励，这也是我们区分不同用例的根本，可以说一个sequence对应一个用例。激励的发射由driver完成，driver需要解析从sequence下来的激励，并按照接口协议发射到DUT，driver的功能和灵活性决定了这个agent的性能。

※ 数据的采样

数据的采样由monitor完成，包括master端的monitor和slave端的monitor，master端的monitor采集激励并传递给reference model进行运算，slave端的monitor采集DUT的输出结果，传递到scoreboard，作为最终结果比对的实际数据。

※ 结果比对

结果比对实际上可以分为两个部分：期望数据的运算和结果数据对比。期望数据的运算在reference model中完成，可以是自己使用systemverilog编写的参考模型，也可以是现成的算法model（比如软件部门提供的C model），reference model将master端的monitor传递过来的激励传递给参考模型，参考模型算出期望结果数据，并传递到scoreboard。结果数据的比对由scoreboard完成，将reference model传递过来的期望数据和slave端monitor传递过来的实际数据进行比对并输出比对结果。

上述方案是最基于UVM结构的一个通用的模式，但是这只是一个大框架，在实际实现过程中，还是会有很多细节需要处理，比如激励如何解析，参考模型如何编写，数据结构如何组装和分解等等，都需要根据具体的验证对象来决定。

 

![](SoC验证1_AI_assets/image-0084.png)

相比UT和IT验证，在SoC验证中，UVM的应用就有很大的不同了，不会再完全依赖UVM的固定结构，因为SoC的验证中很多feature不像UT和IT那样可以通过接口去灌激励和采集仿真结果。SoC不会再去深入的考虑每个IT的功能细节，更关注IT之间的交互以及一些贯穿整个系统的功能，也没有固定的算法需要去写reference model，比对方式很多时候也不在局限于数据。这就注定了在SoC验证中，需要对UVM有更深入的理解，选择性使用和组合UVM的某些功能，而不再照搬UVM的架构。

在SoC验证中，对于UVM最常见的方式就是以agent的形式来使用，使用第三方VIP或者自研UVC，以agent的形式挂载到每个master和slave和接口上，通过控制agent的active和passive模式来控制agent对接口的影响程度。其中以CPU端口挂载的master agent最为重要，CPU端口挂载的slave agent和其他IP端口挂载的agent在特殊场景可以设置为active模式替代该IP，在大多数场景下都是以passive模式存在，起到收集信息的作用，但是CPU master端口例外，在UVM环境中，CPU master端口挂载的agent会一直以active模式存在。原因在于CPU是整颗芯片运行的发起者，芯片的任何行为都是由CPU发起的，包括寄存器的配置、memory数据的写入等，其他IP的行为都是由CPU直接或者间接去控制，而CPU控制系统行为的操作就是通过CPU master端口向外发送指令实现的。

下面以一个简单的实例来描述UVM在SoC验证中的使用方式。

这是一个简单的SoC架构，包含一个CPU、一个DMA和多个AXI/AHB/APB的master和slave IP：

![](SoC验证1_AI_assets/image-0085.png)

搭建验证环境时，在各个IP的端口挂载agent并添加上其他组件后，整个验证环境就变成如下形式：

![](SoC验证1_AI_assets/image-0086.png)

当我们将全部master和slave的VIP（agent）都设置成active模式时，我们就可以对整个总线仲裁系统进行验证。如果我们需要单独验证某个IP时，就可以把该IP对应的VIP（agent）设置成passive模式。一般情况下，除了单独验证总线仲裁系统外，我们都会把除了CPU master之外的所有VIP（agent）都设置成passive模式。

## 22.2 C语言验证环境

![](SoC验证1_AI_assets/image-0087.png)

你有没有想过一个问题，在systemverilog和UVM没有推广之前，芯片是怎么验证的？

你有没有使用过或者自己搭建过纯verilog的验证平台，就是使用verilog编写一堆module来验证我们的芯片？

我想，对于最近几年进入这个行业的人来说，对这两个问题的感受不会很深，甚至压根儿就没有想过。但对于有10年以上验证经历的资深验证工作者来说，多多少少都遇到过这两个问题。

在没有systemverilog和UVM的时候，很多UT和IT甚至SoC的验证基本都是使用verilog语言，通过编写各种module实现芯片的各种验证工作。但在SoC上，其实还有一种比较流行的方法，就是搭建C语言验证平台。所谓C语言验证平台，其实就是参考软件通过FPGA验证芯片的思路，使用C语言编写用例，编译成指令码存放到CPU运行取指的内存中，芯片上电后CPU启动，从指定内存中读取指令执行，我们需要让CPU做什么事就编写什么样的C代码。也可以使用软件部门编译好的bin/hex文件，将其存放到指定内存中，芯片上电后CPU直接来取指。

相比verilog、systemverilog和UVM验证平台，C语言验证平台没有什么太严格的架构要求，思路也比较简单，也更贴近芯片真实的运行机制。但是，我们也该发现，C语言相对于UVM来说，少了基本的灵活性、随机性，很多简单的操作使用C语言可能需要很复杂的代码逻辑才能实现，数据比对上也只能依赖CPU的读写，很多中间过程中需要检查的关键项无法检查或者很难检查，对于芯片验证完备性来说是一个很大的问题。对于一些信号连接性验证、随机性验证、注错验证、特殊场景验证、边界场景验证等很多功能的验证来说，C语言验证平台简直就是一个灾难。

![](SoC验证1_AI_assets/image-0088.png)

上文提到，C语言验证环境对于很多功能的验证简直就是一个灾难，那么为什么到了现在，我们依然还要使用C语言验证环境呢？原因有如下几点：

★SoC上都有至少一个CPU，要想CPU能最真实的运行，必须使用C语言编写指令供CPU使用，同时验证CPU本身的一些功能。

★我们使用UVM验证SoC时，一般都会在CPU的端口上挂在VIP（agent），这相当于隔断了CPU与系统的通道，那么这个通道的功能怎么保证呢，唯一的方法就是使用C语言编写用例让真实CPU去访问系统。

★有些特殊功能需要使用真实CPU运行起来才能完成验证闭环，比如中断响应、复位重启、lowpower控制等。

★很多芯片对于性能要求极高，需要仿真CPU访问系统或者CPU本身算力的性能，这种情况下也必须使用C语言验证环境。

★CPU的功耗评估必须让真实CPU运行起来。

★Boot rom的验证，我们在芯片验证后期会对软件部门开发的boot rom进行验证，将软件部门提供的bin/hex文件拿到我们的环境中来仿真，这其实就是我们C语言验证平台的一个分支。

★协助软件调试问题，很多时候软件部门使用FPGA验证时，遇到问题很难定位到原因，需要我们验证构造相同场景的用例仿真来协助定位，或者使用软件提供的程序来仿真协助定位，这就需要用到我们的C语言验证环境。

![](SoC验证1_AI_assets/image-0089.png)

在前面的描述中，其实已经把C语言验证平台的原理和思路都大概介绍了一些，假设我们的SoC芯片中有一个CPU，CPU的取指内存为ROM，CPU和ROM有一个总线仲裁结构或者一个简单接口协议转换模块，那么我们搭建C语言验证环境的结构大致如下图所示：

![](SoC验证1_AI_assets/image-0090.png)

 

在C ENV中，我们需要一个编写C Code的目录、一个编译链接C Code的工具脚本、一个将bin/hex后门写入ROM的模块。使用C Code编写好用例后，运行编译链接脚本将用例编译链接生成bin/hex文件，最后将bin/hex文件后门写入ROM中，芯片上电CPU会自动从ROM中读取指令来运行。为了方便仿真软件提供的bin/hex，我们额外建立一个存放软件bin/hex的目录FW bin。

为了提高C ENV的灵活性，我们可以使用python或者其他脚本编写一个自动化的脚本，脚本根据用例名字自动选择需要编译的C code或者FW bin，这样在仿真的时候只需要运行该脚本就可以实现用例的自动化仿真。

在搭建C语言验证环境时，有几个重要的点：

★ C ENV的架构设计，我们需要设计一个清晰灵活的架构，方便我们规划不同场景的用例。

★ Makefile编译链接脚本的编写，C语言的编译和链接一般使用makefile脚本来管理，在makefile脚本中调用对应CPU的编译和链接工具实现C Code的编译和链接。

★ Link文件设计，C语言的编辑和链接需要用到一个link，作用是分配每段代码链接到什么位置，需要根据我们系统的架构进行合理的分配。

★ Start文件设计，这是一个汇编文件，是CPU的启动文件，包括CPU初始化、中断/异常处理函数定义、堆栈管理、CPU启动管理。

★ printf函数重定向，一般来说，我们在搭建C语言环境时，需要将printf重定向，让我们在调用printf时打印信息通过uart输出来。可以通过通过两种方式实现：

1）修改C库函数fputc函数，将fputc修改为将输入字符写入uart地址；

2）重新写一个函数（如fprintf）替代原函数printf，这个函数实现将需要打印的字符写到uart地址。

修改或者重定义好打印函数后，我们在验证环境中加入一段逻辑，监测uart接口信号，检测到有打印信息传递时就将对应的字符打印出来。

★ 自动化运行脚本设计，这个脚本主要用于自动化管理我们的case，根据不同的case选择不同的不同的文件进行编译和运行。

## 22.3 UVM环境和C环境的融合

![](SoC验证1_AI_assets/image-0091.png)

根据前文的描述，我们可以看出来，在SoC验证中，UVM环境和C环境都是必不可少的，各自承担着不同的任务。但是，各自都有一定的缺陷，无法独立完成SoC的验证闭环，而且看起来两个环境相对比较独立，互不干扰，那么为什么我们一定要把两个环境融合在一起呢？

首先，一个验证对象维护两套环境，不利于环境的维护和管理，融合成一套能减少不少的维护成本。

其次，C环境创建用例局限性很大，很多场景无法独立覆盖，与UVM环境融合在一起，可以实现两套环境之间进行交互，相互配合，实现更复杂的场景验证。举个例子吧，我们创建C用例验证CPU的中断响应问题（比如中断仲裁、中断抢占、优先级管理等），需要触发多个IP的中断，有时候还需构造特殊的中断触发时序，这些操作如果使用C语言的话是很难控制的，CPU的验证owner也不可能熟悉整个芯片的每一个IP的工作流程，只需要关注CPU本身的行为，这个时候如果有UVM环境的参与，通过后门的方式就可以很方便的验证这些功能，UVM环境触发中断，C用例去控制CPU的行为，共同完成该功能的验证。

第三，C环境与UVM环境融合后，我们可以通过UVM的运行机制来控制整个仿真的执行和结束，比C环境自己控制来方便很多。

最后，我们的C环境需要能实现对FW bin进行仿真，协助FW定位软硬件问题，但是很多时候仿真FW bin可能需要对DUT做很多特殊的后门处理，有UVM环境协助会更方便。

![](SoC验证1_AI_assets/image-0092.png)

既然需要将UVM环境和C环境融合在一起，那么我们需要达到什么的目标呢，怎样才能算是实现了UVM环境和C环境的融合呢？

第一，整个SoC只有一个验证环境结构，C ENV变成整个环境中ENV目录的一个部分，不在额外开发新的验证结构。

第二，融合后，整个仿真依赖UVM的机制，C Code只是充当给CPU生产激励的角色，不再控制整个环境的运行机制。

第三，融合后，C Code与UVM环境要能实现相互通信，C Code可以随时通知UVM环境干活，UVM环境也可以随时告知C Code自身运行的状态，通知C Code可以继续往下执行。

第四，C Code中的打印信息要能通过UVM环境显示出来并输出到log文件中。

第五，C Code编译和仿真出错要能通知UVM环境及时结束仿真，或者UVM环境要能及时感知C Code的编译和仿真状态，这个功能可以是UVM环境实现也可以通过仿真脚本处理。

第六，仿真只需要一个命令，C Code的编译链接和运行都要融入到UVM环境的仿真命令中来，一个命令实现C环境和UVM环境的编译和仿真，不能分成多个步骤，那样不利于仿真和回归，影响环境的灵活性和继承性。

![](SoC验证1_AI_assets/image-0093.png)

1）两个ENV的整合

在UVM环境中，一般都会有一个目录，用于存放UVM的环境组件，一般我们命名为env目录，在该目录下创建一个子目录c\_env，将C环境所有的东西全部放在c\_env下面，包括C Code、编译链接脚本、仿真脚本等。

 

2）两个环境的交互

※ UVM环境和C环境通信

这是UVM环境和C环境融合最重要的一点，我们融合两套环境最主要的目的就是要实现两套环境的交互，进而实现复杂场景的验证。

两个环境交互需要设计几个交互函数：

C ENV侧：

       c\_send\_event\_to\_uvm()：C Code调用这个函数通知UVM，你该干点事情了。

       c\_wait\_event\_from\_uvm()：C Code调用这个函数等待UVM干完事情，然后继续往下执行。

UVM侧：

        uvm\_send\_event\_to\_c()：UVM环境调用这个函数通知C环境，我干完了，你可以继续了。

        uvm\_wait\_event\_from\_c()：UVM环境调用这个函数等待C环境通知它干活。

 

在具体使用时，一般是配对使用，c\_send\_event\_to\_uvm()和uvm\_wait\_event\_from\_c()一对，c\_send\_event\_to\_uvm()会往一个特殊地址写入一个特殊值，uvm\_wait\_event\_from\_c()监测该地址是否被写入该特殊值；uvm\_send\_event\_to\_c()和c\_wait\_event\_from\_uvm()一对，uvm\_send\_event\_to\_c()将DUT中一个特殊寄存器赋予一个特殊值，c\_wait\_event\_from\_uvm()监测该寄存器是否变成了该特殊值。

 

以上是实现UVM和C通信的最基本的函数，我们也可以根据项目的需求开发更多的通信功能，丰富验证环境的灵活性。

※ C Code通过UVM环境打印信息

EDA仿真不同于FPGA验证，FPGA验证是会带着UART的上位机，C Code的打印会直接通过上位机显示出来，但是EDA环境没有UART上位机，及时挂载UART的仿真model，基本上也不会带打印信息的功能。所以C Code在调用打印函数时，我们EDA仿真是看不到打印信息的，需要我们在UVM环境做特殊处理。一般有两种方式：一种是在UVM环境中挂载UART的model，并在model中添加打印功能；另一种是在UVM环境中直接监测DUT中UART端口的状态，检测到有信息传递时就直接打印出来。两种各种优劣，第一种方式比较耗时间，第二种方式要监测UART端口，在后仿真时可能不太方便。大家可以根据实际情况选择合适的方式。

3）环境干扰项管理

因为是两个独立的环境，都有自己的运行和控制机制，所以在融合时，需要考虑相互之间是否有影响，如果有影响的需要消除。比如，我们UVM环境中在CPU端口上挂载了VIP（agent），会隔断CPU与系统的通道，CPU的指令是无法正常发射到系统的，所以我们融合两个环境后，需要跑C用例时，需要把这些VIP（agent）去掉或者设置成passive模式。

4）仿真命令的融合

这一步相对来说要简单一些，在我们搭建C语言验证环境时，就已经编写了一个仿真脚本，实现了C语言环境的一命令仿真方式。搭建UVM环境的时候，也编写了一个脚本，实现了一命令仿真。所以要实现UVM环境和C环境的一命令仿真，只需要将这两个环境的仿真命令融合到一起就可以了，可以是新建一个脚本，同时容纳两个环境的两条仿真命令，也可以直接将C环境的仿真命令融合到UVM环境的仿真脚本中，看大家喜欢那种方式。这里需要强调的是，脚本是管理我们仿真环境最常用和最直接的方式，我们需要根据我们的需要合理的编写适用的脚本，提升我们环境的灵活性和继承性。

#SoC验证#UVM#C语言验证##芯片验证

---

# 23. 芯片验证为什么需要UVM与C语言协同

> 来源：https://mp.weixin.qq.com/s/8mP4ly4-lxGKEJ_42fp7ug
> 作者：芯想事珹
> update 2026/12/26 10 : 50

![](SoC验证1_AI_assets/image-0094.gif)

芯片验证为什么需要UVM与C语言协同

**一、背景**

当前SoC验证普遍采用“双轨制”：UVM负责模块和子系统级验证，C语言环境负责真实CPU和系统级验证。两者本质不同——UVM在仿真器里用事件驱动模型，擅长构建可自动检查的虚拟组件；C代码则编译成CPU能执行的机器码，模拟芯片跑真实软件时的行为。

这种分裂格局带来了显著的工程瓶颈：

1. 维护成本倍增： 需要并行维护两套环境、脚本和用例，工程师反复切换，协作成本高。

2. 验证场景受限： 软硬件需要精密时序配合的场景，在分裂架构下几乎无法构造。

3. 验证闭环缺失： UVM看不到CPU内部真实行为，C环境缺乏总线层面的注入和观测能力，调试定位困难。

4. 软件验证质量受损： 两套覆盖率数据独立，无法形成统一验证视图，漏洞容易藏在软硬件边界。

因此，将UVM与C环境整合成统一平台，让UVM做调度框架、C代码充当可交互的激励源，实现双向协作。融合的目标是达到“1+1>2”的效果，让硬件控制层与软件行为层在统一时间轴上协同驱动待测设计，消除验证盲区。

**二、UVM在SoC验证中的定位**

在SoC级验证中，UVM的应用哲学经历了从“严格执行标准架构”到“选择性使用模块化工具箱”的根本转变。其灵活性不是对方法学的妥协，而是对复杂系统验证需求的理性回应。

1. 在模块与集成验证中的标准角色

在IP级和子系统级验证层面，UVM的经典组件栈（Sequence → Sequencer → Driver → DUT → Monitor → Reference Model → Scoreboard）得到充分应用。Sequence负责产生测试激励对象，Driver将其转换为总线级时序信号，Monitor无侵入地捕获DUT响应，Reference Model并行预测期望值，Scoreboard执行自动比对。这一体系专注于验证IP内部功能正确性和接口协议合规性，其核心价值在于高度自动化、组件可重用以及覆盖率驱动的验证完备性管理。

2. 在系统级验证中的灵活应用

核心载体：VIP与Agent

SoC验证环境通常在所有关键的主/从接口上（AXI、AHB、APB、I2C、SPI、PCIe等）实例化相应的验证IP（VIP）。这些VIP以uvm\_agent的形式进行封装和集成，对外提供统一的配置接口，并通过TLM连接向外传递采集的事务。

动态行为控制：Active与Passive模式

这是UVM在SoC验证中体现灵活性的关键机制。通过is\_active配置项，Agent可以在两种运行模式间动态切换：

ACTIVE模式：Agent的Driver和Sequencer会主动生成并驱动总线事务，精确模拟一个主设备或从设备的协议行为，用于激励生成、带宽压力模拟、协议合规性强制测试等。

PASSIVE模式：Agent仅保留Monitor组件，无侵入地监听总线上的实际事务，执行协议语法与语义检查、功能覆盖率收集和事务数据采集，对DUT的信号状态无任何干扰。此模式用于系统级行为的透明观测。

关键配置策略

在C代码驱动的真实CPU参与的验证场景中，连接到CPU主端口（如CPU AXI Master Interface）的VIP必须切换至PASSIVE模式，将总线控制权完整交还给真实CPU模型，同时保留对总线活动的无损监测。其余外设接口的VIP同样保持PASSIVE，形成对整个系统互联网络的全面覆盖式监测能力。仅在进行纯粹的总线协议合规性测试或特定IP孤立验证时，才将对应VIP切回ACTIVE模式，由UVM独立驱动激励。

**三、C语言验证环境**

C语言验证环境的存在，是由SoC包含可编程处理器这一硬件本质属性所决定的，而非工程惯例的延续。其核心价值在于提供UVM环境从原理上就无法复现的真实处理器行为与软件执行视角。

1. 验证“硅前”的真实数据通路

从真实的CPU核心出发——而非UVM VIP对CPU行为的简化模拟——经过片上互联网络（NoC/Fabric）、存储器控制器、物理内存模型，到达外设寄存器空间的完整数据路径，其功能正确性（读写一致性）、性能（访问延迟、峰值带宽）和多主一致性行为，只有通过C代码驱动真实CPU模型才能得到有效验证。这是确保芯片在流片后能够正确执行目标软件的根本保障。

2. 触发和验证CPU微架构与系统级硬件特性

众多底层硬件机制具有强烈的“指令序列依赖性”，必须由CPU执行特定的汇编或C指令序列才能被合法地触发和验证，这类场景包括但不限于：

- 中断与异常的完整处理流程：向量表跳转、嵌套中断、异常抢占、优先级仲裁、返回序列；
- 缓存维护操作：

  Cache Clean/Invalidate/Flush的正确语义，以及跨核心的缓存一致性协议（MESI/MOESI）行为；
- 内存管理单元的地址翻译路径：页表遍历、TLB缺失处理、访问权限检查与页错误异常；
- 电源管理状态机：从Active到Sleep、Standby、PowerOff状态的进入序列、退出唤醒流程、硬件上下文的保存与恢复；
- 协处理器与定制指令：通过专用指令调用AI加速器、密码运算单元等协处理器的数据交换接口。

3. 性能分析与功耗评估的基准

唯有运行具有代表性的真实软件工作负载，才能获得具备统计意义的性能指标（IPC、CPI、L1/L2缓存命中率、分支预测准确率、TLB缺失率）和可信赖的动态功耗仿真数据。这些数据是架构决策优化（如缓存容量调整、流水线级数权衡）和热设计的关键输入，脱离了真实软件激励，任何性能与功耗仿真结论都缺乏说服力。

4. 软硬件协同开发与验证的桥梁

- 在RTL冻结阶段即可运行真实的固件、外设驱动乃至操作系统内核（如Linux或RTOS），支持软件团队在硬件流片前数月开始早期移植与调试；
- 对软件团队交付的最终二进制映像（产品固件）进行“硅前”全链路验证，覆盖Boot ROM启动序列、外设初始化流程、安全启动链等关键路径；
- 在可控的仿真环境中精确复现软件在FPGA原型板或芯片样片上出现的罕见、难以稳定复现的缺陷，通过完整的信号可见性进行根因定位。

**四、UVM与C的融合**

实现UVM与C环境的深度融合，需要在物理目录组织、编译构建流程、运行时控制机制和跨域数据通信等多个技术层面进行系统性集成设计。

1. 环境结构与流程整合

在UVM验证环境的顶层目录下创建c\_env或sw\_test子目录，作为软件验证组件的独立域。该目录下包含：所有C测试源码（test\_\*.c）、平台级启动汇编（startup.s，负责初始化堆栈、清零BSS段、跳转至main）、链接脚本（link.ld，精确控制代码段、数据段在SoC地址空间中的布局）、交叉编译工具链配置（如ARM GNU GCC工具链路径与编译选项）、以及管理完整编译链路的Makefile。

修改顶层UVM仿真驱动脚本，使其在启动仿真前自动调用c\_env下的Makefile，依次完成C代码编译、目标文件链接、二进制映像生成（.elf用于符号调试，.bin用于加载），并通过仿真器提供的后门内存加载机制（如VCS的$readmemh/$readmemb，或Xcelium的-loadvpi机制），将二进制映像预加载至片上Boot ROM模型的目标地址。最终，工程师只需一条命令即可完成从软件编译到硬件仿真的全自动化流水线。

2. 双向通信机制（核心中的核心）

双向通信是软硬件协同的关键机制，核心做法是在SoC中预留一组共享寄存器，作为两套环境交换数据和事件的通道。

C代码通知UVM环境（软件→硬件信令）

C侧动作：在C测试代码的关键执行检查点，调用封装函数notify\_uvm\_event(uint32\_t event\_id, uint32\_t data)。该函数内部通过一次或多次寄存器写操作，将事件标识符和附带数据写入预定的“邮箱地址”；

UVM侧响应：UVM中的专用监控组件通过多种技术手段监测该地址的变化：通过寄存器模型的peek()后门操作周期性轮询；通过DPI-C接口直接读取仿真内存模型；或通过配置为PASSIVE模式的总线Monitor捕获对该地址的写事务。一旦识别到预定的事件ID，该组件立即触发响应动作——向总线注入错误事务、向外设寄存器写入特定值、切换电源域状态、或唤醒某个挂起的Sequence继续执行。

UVM环境控制C代码流程（硬件→软件信令）

UVM侧动作：UVM的Sequence或Test通过前门操作（经由总线VIP驱动AXI写事务）或后门直接赋值，向另一组“命令寄存器”写入控制命令字或数据载荷；

C侧响应：C代码中通过轮询函数

```
wait_for_uvm_command(uint32_t *cmd, uint32_t *data)
```

持续检测该命令寄存器的值变化；或在初始化阶段将该地址配置为能触发CPU中断的源，当UVM写入时CPU立即响应，在中断服务程序中读取并分发命令——通过中断驱动机制，C代码可以零延迟地响应UVM的控制指令，支持UVM动态指挥C测试的执行分支，例如“开始第二阶段压力测试”、“检查当前寄存器状态”或“立即进入低功耗休眠模式”。

3. C语言标准输出重定向

仿真环境中不存在真实的物理串口，C代码的printf调用无法天然地输出到控制台。工程实践中的标准解决方案如下：

- 在UVM测试平台顶层实例化一个虚拟UART（SystemVerilog行为级模型），将其接收引脚（rxd）连接到DUT的UART发送引脚（txd），以接收DUT发出的串行数据流；
- 在C代码的底层I/O库中，将fputc等标准输出函数进行目标重定向（Retarget）：函数体不调用系统库，而是将待打印字符直接写入SoC片上UART外设的发送数据寄存器地址（如\*(volatile uint8\_t\*)UART\_TX\_DATA = ch）；
- 虚拟UART模型实时监测rxd引脚上的波形，按照预设波特率完成串行解码，将接收到的字节还原为ASCII字符，并通过uvm\_info()宏将其打印至仿真日志。

这一机制使得C代码的软件调试日志与UVM硬件仿真日志完整融合在同一时间轴的输出流中，极大地提升了软硬件协同场景的可调试性。

4. 环境运行模式协调

这是确保两种环境不产生驱动冲突的关键“路由开关”逻辑，也是融合架构正确运行的前提条件。

- 当测试场景以真实CPU执行C代码为主体时，仿真启动前必须显式地将所有连接至CPU主端口的VIP设置为PASSIVE模式。该配置通过UVM配置对象uvm\_config\_db在build\_phase中传递生效，确保VIP的Driver组件不会向总线施加任何激励信号，将总线控制权完整地移交给RTL中的真实CPU模型；
- 当验证场景不依赖真实CPU（如孤立IP的协议合规性测试、总线互联的带宽压力测试）时，对应VIP切回ACTIVE模式，由UVM的Sequence完全掌控激励生成，发挥UVM的约束随机能力；
- 部分高级场景支持动态模式切换：在仿真运行期间，由UVM的Test层通过运行时配置接口动态调整某个Agent的active状态，实现同一仿真运行中“CPU接管→UVM辅助→CPU接管”的交替控制流。

**五、融合带来的验证能力范式升级**

通过上述技术体系的深度融合，验证平台实现了从“分立协作”到“有机一体”的质变，能够支持以往不可能构造的复杂协同验证场景：

场景示例1：带错误注入的中断压力测试

UVM环境按照约束随机策略，以高频率、随机间隔向多个外设同时注入错误并拉起中断信号。运行于CPU上的C代码包含完整的多优先级中断服务程序，需要正确识别中断源、完成优先级仲裁、清除中断标志并执行错误恢复操作。UVM的Monitor同步测量中断信号上升沿到CPU响应跳转的响应延迟，Scoreboard检测是否有中断丢失或错误嵌套。C代码侧的通知机制则在每次中断处理完成后向UVM报告处理状态，形成完整的闭环验证链。

场景示例2：动态功耗状态转换下的数据一致性

C代码执行至特定内存访问检查点时，通过邮箱机制通知UVM发出信号。UVM随即通过前门操作写入电源管理控制器，指令某个内存子域进入低功耗保持状态（Retention）。数据延迟之后，C代码继续尝试访问该域内存储器，UVM配合监控数据返回路径的正确性。整个场景协同验证了：电源状态机的转换时序、低功耗下数据的保持完整性、唤醒序列的功能正确性，以及CPU视角下的访问语义透明性——这是纯UVM或纯C环境都无法单独构建的验证场景。

场景示例3：软硬件协同根因分析

当软件团队在FPGA原型验证或早期芯片样片测试中遇到难以稳定复现的罕见错误时，将对应的C测试场景迁移至融合验证环境中运行。UVM环境提供全面的RTL信号波形记录（VCD/FSDB）、实时协议断言检查（SVA）、精细的功能覆盖率收集，以及向任意总线地址注入特定错误激励的能力，帮助工程师精确区分和定位：软件逻辑缺陷、RTL硬件设计错误，还是软硬件接口协议的理解偏差——三类问题的根因分析在统一环境中一次完成。

**结语**

UVM与C语言验证环境的深度融合，本质上是在承认两种方法学各自不可替代价值的基础上，构建一个能够让它们协同共鸣的统一运行框架。它既保留了UVM在硬件激励生成、自动化检查、协议合规性验证和覆盖率驱动方面的体系化优势，又引入了C环境所提供的真实处理器行为、软件堆栈可见性与软硬件协同的验证深度。

融合后的平台能够在单一的仿真运行中，对SoC进行从微观信号时序到宏观系统行为、从纯硬件逻辑到软硬件联合运行的全维度验证，以更高的验证置信度应对日益增长的SoC复杂性，是现代SoC验证工程体系不可或缺的核心技术支柱。

✦

✧

**END**

✦

![](SoC验证1_AI_assets/image-0095.jpg)

---

# 24. SoC（10）：SoC 是怎么“醒来”的？

> 来源：https://mp.weixin.qq.com/s/YVV1bP9BMWZEBwl7EBZvkQ
> 作者：alltowine
> update 2026/12/26 10 : 52
> **已截图**

一颗 SoC 上电后，并不会天然知道自己要做什么。它只是一堆晶体管、寄存器、总线、存储器和外设。

所谓 SoC 启动流程，本质上就是：让处理器从一个确定的位置取到第一条指令，然后一步步把硬件环境初始化好，最后把控制权交给真正的软件系统。

## 24.1 SoC 启动到底要解决什么问题？

处理器的本质工作很简单：

取指令 → 译码 → 执行 → 访问数据 → 写回结果。

但刚上电时，处理器面临几个最基本的问题：

1. 我从哪里取第一条指令？

2.  这需要“复位向量”。 我看到的地址对应哪块硬件？

3.  这需要“存储空间映射”。 我能不能直接访问 Flash、SRAM、DRAM？

4.  有些能直接访问，有些必须先初始化控制器。 异常、中断、缓存、总线是否已经可用？

默认往往不可用，必须逐步配置。 所以，SoC 启动不是“CPU 一上电就运行系统”，而是一个从最小硬件环境开始，逐步扩大可用资源的过程。

## 24.2 第一步：上电复位，让 SoC 回到确定状态

上电后，电源、时钟、复位电路先工作。

复位的意义是：把 SoC 里的关键寄存器、状态机、处理器状态拉回一个确定的初始状态。

否则，每个触发器里可能是 0，也可能是 1，系统行为不可预测。

复位完成后，处理器会进入一个预定义状态：

●  程序计数器 PC 被设置到固定位置； 

●  处理器进入特定模式； 

●  中断通常先关闭； 

●  缓存、MMU 等复杂机制通常还没开启； 

●  处理器准备从复位地址取第一条指令。 

这个固定位置，就是常说的Reset Vector，复位向量。

## 24.3 第二步：处理器从复位向量取第一条指令

处理器不会“思考”自己该去哪儿运行代码。它只会按照体系结构规定，从复位向量对应的地址开始取指令。

例如，一个典型 SoC 可能规定：

```
复位后 PC = 0x0000_0000
```

于是 CPU 第一件事就是访问地址 0x0000\_0000，取出那里的指令。

但这里马上出现一个关键问题：

0x0000\_0000 到底是谁？

可能是片上 ROM，也可能是 Flash，也可能是被重映射后的 SRAM。

系统存储空间映射与重映射。

## 24.4 第三步：通过存储映射找到启动代码

SoC 里有很多硬件模块：

●  ROM 

●  SRAM 

●  Flash 

●  DDR 

●  UART 

●  SPI 

●  I2C 

●  GPIO 

●  中断控制器 

●  调试模块 

处理器访问它们的方式，本质上都是访问地址。

比如：

```
0x0000_0000 - 0x0000_FFFF  启动 ROM
0x2000_0000 - 0x2001_FFFF  SRAM
0x4000_0000 - 0x4000_0FFF  UART
0x5000_0000 - 0x5000_0FFF  GPIO
```

这就是 存储空间映射。

从处理器视角看，它并不关心后面是真正的存储器，还是一个外设寄存器。它只知道：访问某个地址，就会得到某种响应。

启动时，SoC 通常会把一小段可靠的启动代码放在 Boot ROM 中。因为 ROM 是片上固化的，不依赖外部存储器初始化，最适合承担第一阶段启动任务。

## 24.5 第四步：Boot ROM 执行最小启动逻辑

Boot ROM 是 SoC 启动的第一段软件。

它的任务不是运行完整系统，而是完成“最低限度的硬件准备”。

典型工作包括：

●  判断启动模式； 

●  初始化必要时钟； 

●  配置基础 SRAM； 

●  设置栈指针； 

●  初始化外部存储控制器； 

●  从 Flash、eMMC、SD 卡、SPI NOR 或 UART 加载下一阶段程序； 

●  跳转到下一阶段启动代码。 

举个例子：

一颗 SoC 支持从 SPI Flash 启动。上电后，CPU 先执行片上 Boot ROM。Boot ROM 读取启动引脚，发现当前配置是 SPI 启动，于是初始化 SPI 控制器，从 SPI Flash 里读取 Bootloader，把它搬到 SRAM 或 DDR 中，然后跳过去执行。

流程大概是：

```
上电复位
  ↓
CPU 从 Boot ROM 取指
  ↓
Boot ROM 判断启动源
  ↓
初始化最小硬件
  ↓
从 SPI Flash 读取 Bootloader
  ↓
跳转到 Bootloader
```

这一步的核心思想是：先用最可靠的片上资源，把更复杂的软件加载进来。

## 24.6 第五步：完成存储空间重映射

很多 SoC 启动初期，会把 Boot ROM 映射到低地址，比如 0x0000\_0000。

但系统真正运行起来后，低地址可能需要给 RAM、异常向量表或操作系统使用。于是会发生 重映射。

所谓重映射，就是：

同一个处理器地址，在启动前后可以指向不同硬件。

例如启动初期：

```
0x0000_0000 → Boot ROM
```

启动完成后：

```
0x0000_0000 → SRAM 或 DDR
```

为什么要这么做？

因为处理器复位时必须从固定地址启动，但系统运行时又希望这个地址区域更加灵活。重映射机制就像门牌号不变，但门后面的房间换了。

这也是 SoC 启动比普通软件启动复杂的原因之一：软件看到的是地址，硬件决定地址背后是谁。

## 24.7 第六步：初始化栈、异常向量和中断系统

程序要正常运行，不能只会顺序执行指令，还要能处理异常和中断。

异常包括：

●  未定义指令； 

●  访问非法地址； 

●  总线错误； 

●  软中断； 

●  外部中断； 

●  复位异常。 

中断则来自外设，比如定时器、UART、网卡、GPIO 等。

所以启动代码必须设置：

```
异常向量表
中断控制器
中断优先级
中断入口函数
处理器运行模式
```

以 ARM 系统为例，异常向量表里存放的是不同异常入口地址。发生异常后，处理器不是乱跳，而是根据异常类型跳到指定入口。

这一步的本质是：

让系统从“只能按顺序跑”变成“能应对突发事件”。

不过在早期启动阶段，中断通常不会马上打开。因为外设和内存环境还不稳定，过早响应中断可能导致系统跑飞。

## 24.8 第七步：初始化缓存，但不能乱开

缓存的作用是缩短处理器访问存储器的时间。

处理器速度很快，外部存储器相对较慢。如果每条指令、每个数据都直接访问外部 DDR，性能会很差。

缓存就是放在处理器和存储器之间的高速缓冲区。

但启动时，缓存不能随便开启。

原因是：

●  地址映射可能还没稳定； 

●  MMU 可能还没配置； 

●  DDR 可能还没完成初始化； 

●  DMA 和 CPU 可能同时访问同一片内存； 

●  多核系统中还涉及缓存一致性。 

所以常见做法是：

```
早期启动：关闭缓存，保证行为简单可靠
中期初始化：配置内存属性和页表
系统稳定后：开启 I-Cache、D-Cache
多核系统：处理缓存一致性
```

I-Cache 缓存指令，D-Cache 缓存数据。

开缓存的目的很明确：提高性能。

但开缓存的前提也很明确：系统必须知道哪些地址能缓存，哪些不能缓存。例如外设寄存器就不能像普通内存一样缓存。否则 CPU 写了 UART 寄存器，但数据只停在缓存里，没有真正写到 UART，外设就不会工作。

## 24.9 第八步：Bootloader 接管，初始化更完整的系统

Boot ROM 通常很小，只负责“把下一棒交出去”。

真正复杂的初始化一般由 Bootloader 完成。

Bootloader 会做更多事情：

●  初始化 DDR； 

●  配置时钟树； 

●  配置 PLL； 

●  初始化串口，打印启动日志； 

●  建立内存布局； 

●  设置异常向量； 

●  配置 MMU 和 Cache； 

●  加载操作系统内核； 

●  加载设备树； 

●  跳转到内核入口。 

在嵌入式 Linux 系统里，Bootloader 常见代表是 U-Boot。

典型流程是：

```
Boot ROM
  ↓
一级 Bootloader
  ↓
二级 Bootloader / U-Boot
  ↓
Linux Kernel
  ↓
Root Filesystem
  ↓
用户应用
```

如果是一个简单 MCU SoC，流程可能更短：

```
复位
  ↓
读取向量表
  ↓
设置栈指针
  ↓
执行 Reset_Handler
  ↓
初始化 .data / .bss
  ↓
进入 main()
```

这两种系统规模不同，但第一性原理一样：

先建立最小运行环境，再加载更复杂的软件。

## 24.10 第九步：操作系统内核启动

当 Bootloader 把控制权交给操作系统内核后，启动进入新的阶段。

以内核为例，它会继续完成：

●  建立页表； 

●  开启 MMU； 

●  初始化调度器； 

●  初始化中断系统； 

●  初始化驱动； 

●  挂载根文件系统； 

●  启动第一个用户态进程。 

到这里，SoC 才真正从“硬件刚醒”进入“系统可用”。

可以把整个过程理解为一场接力：

```
复位电路：把系统拉到确定状态
CPU：从复位向量取第一条指令
Boot ROM：找到启动源
Bootloader：初始化大系统
操作系统：管理全部软硬件资源
应用程序：提供最终功能
```

## 24.11 完整 SoC 启动流程总结

可以把 SoC 启动压缩成下面这条主线：

```
1. 上电
   ↓
2. 电源稳定，时钟产生，复位释放
   ↓
3. CPU 进入复位状态
   ↓
4. PC 指向复位向量
   ↓
5. 根据存储映射访问 Boot ROM
   ↓
6. Boot ROM 执行启动代码
   ↓
7. 判断启动模式和启动介质
   ↓
8. 初始化最小硬件环境
   ↓
9. 加载 Bootloader
   ↓
10. 必要时进行地址重映射
   ↓
11. 设置栈、异常向量、中断控制器
   ↓
12. 初始化 DDR、时钟、外设
   ↓
13. 配置 MMU、Cache 和缓存一致性
   ↓
14. 加载操作系统或应用程序
   ↓
15. 跳转到系统入口
   ↓
16. SoC 正式运行
```

## 24.12 结语：SoC 启动的本质

SoC 启动看起来复杂，但抓住一条线就很清楚：

处理器必须从确定地址取到第一条指令；

 启动代码必须建立最小运行环境；

 系统必须逐步初始化存储、异常、中断、缓存和外设；

 最后把控制权交给更高级的软件。

所以，SoC 启动不是“软件跑起来”这么简单，而是硬件体系结构、存储映射、异常机制、缓存系统和启动软件共同配合的结果。

---

# 25. 验证测试用例的通用框架：12种值得构造的测试用例类型（7735字）

> 来源：https://mp.weixin.qq.com/s/AKhxDjwit5z6PnLw-gdIBg
> 作者：learn vlsi
> update 2026/12/26 10 : 53

仿真跑了几百个case，覆盖率也看着不错，结果流片回来还是踩了坑。复盘的时候，才发现当时的测试用例集中在一类场景，其他维度根本没想到去测。

这是绝大多数验证工程师在入行前几年都会遇到的问题。

根源在哪？**测试用例的构造视角太单一**。大部分人写用例，脑子里只有一个维度：功能对不对。但芯片要验证的东西，远不止功能是否正确，还有性能、容量、安全、可靠性、可恢复性……这些维度每一个都能单独找出一堆问题。

这篇文章要做的事情，是把构造测试用例的完整视角梳理清楚——从哪些方向想，每个方向怎么落地，新手在哪里容易踩坑。

文章分两部分。第一部分是通用框架，不管验证什么模块，这套思路都适用。第二部分是领域特定的，按模块类型展开，给出更具体的测试要点。

---

## 25.1 通用框架：12种测试用例类型，怎么用在芯片验证里

---

### 25.1.1 从"功能对不对"开始，但不能止步于此

**1.能力测试（Capability Testing）** 是所有测试用例里最基本的一类，目标就是确认芯片的目标功能是否实现。

很多新手的测试用例集，其实大部分都属于这一类：给一个合法输入，期望一个正确输出，验证功能是否符合spec描述。

这一类用例是基础，但有几个细节新手容易做得不够扎实。

**第一个问题**，用例覆盖的功能点是否完整。实操建议是：拿出模块spec，把所有"shall"、"must"、"应该"这类表述提取出来，每一条对应构造至少一个测试用例。这个过程机械但有效，很多遗漏的功能点就是在这里被找回来的。

**第二个问题**，功能的边界是否测到。等价类划分和边界值分析是软件测试里的经典方法，在芯片验证里同样适用，而且往往比功能本身更重要。

举个例子，某个加密引擎支持128/192/256-bit三种密钥长度，很多人写用例只测128-bit，认为其他长度"应该也没问题"。但这三种密钥长度在内部调度逻辑上的round数量是不同的，192-bit和256-bit的实现路径和128-bit完全不一样，不单独测就是漏测。

> **新手必记：每一个配置选项、每一种工作模式，都要有对应的测试用例，不能靠"应该没问题"来代替**。

**2.文档测试（Documentation Testing）**
