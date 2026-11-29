<!-- toc-start -->

# 目录

[1. 芯片上电之后发生了什么？一文读懂 Boot Simulation](#1-芯片上电之后发生了什么一文读懂-boot-simulation)  
　　[1.1 Boot Simulation 到底是什么](#11-boot-simulation-到底是什么)  
　　　　[1.1.1 真实固件](#111-真实固件)  
　　　　[1.1.2 真实 RTL](#112-真实-rtl)  
　　　　[1.1.3 从真实 Reset Vector 开始](#113-从真实-reset-vector-开始)  
　　　　[1.1.4 固件驱动，testbench 观测](#114-固件驱动testbench-观测)  
　　[1.2 Boot Simulation 填补了哪一块验证空白](#12-boot-simulation-填补了哪一块验证空白)  
　　[1.3 为什么模块都通过，芯片仍可能启动失败](#13-为什么模块都通过芯片仍可能启动失败)  
　　　　[1.3.1 第一层：验证启动正确性](#131-第一层验证启动正确性)  
　　　　[1.3.2 第二层：验证系统集成正确性](#132-第二层验证系统集成正确性)  
　　　　[1.3.3 第三层：风险前移与签核](#133-第三层风险前移与签核)  
　　[1.4 一套 Boot Simulation 怎么跑起来](#14-一套-boot-simulation-怎么跑起来)  
　　　　[1.4.1 第一步：构建可信输入](#141-第一步构建可信输入)  
　　　　[1.4.2 第二步：建立真实启动环境](#142-第二步建立真实启动环境)  
　　　　[1.4.3 第三步：让启动链路真实执行](#143-第三步让启动链路真实执行)  
　　　　[1.4.4 第四步：形成证据链](#144-第四步形成证据链)  
　　[1.5 怎么判断 Boot Simulation 真的通过了](#15-怎么判断-boot-simulation-真的通过了)  
　　　　[1.5.1 核心启动证据矩阵](#151-核心启动证据矩阵)  
　　　　[1.5.2 扩展检查清单](#152-扩展检查清单)  
　　[1.6 结语](#16-结语)  
[2. 基于 ICG + 三级同步电路的无毛刺时钟切换方案](#2-基于-icg-三级同步电路的无毛刺时钟切换方案)  
　　[2.1 电路结构](#21-电路结构)  
　　[2.2 标准三段式切换操作流程](#22-标准三段式切换操作流程)  
　　[2.3 对应 WaveDrom 时序波形](#23-对应-wavedrom-时序波形)  
[3. 后向寄存器切片（backword register slice）](#3-后向寄存器切片backword-register-slice)  
[4. 什么是寄存器？为什么芯片里到处都是寄存器？](#4-什么是寄存器为什么芯片里到处都是寄存器)  
　　[4.1 芯片为什么需要“记住”东西](#41-芯片为什么需要记住东西)  
　　[4.2 寄存器到底是什么](#42-寄存器到底是什么)  
　　[4.3 为什么芯片里到处都是寄存器](#43-为什么芯片里到处都是寄存器)  
　　[4.4 不只是存数据，也在控制系统](#44-不只是存数据也在控制系统)  
　　[4.5 寄存器出错，系统可能怎么表现](#45-寄存器出错系统可能怎么表现)  
　　[4.6 验证，不能只看能不能读写](#46-验证不能只看能不能读写)  
[5. CDC是什么？为什么跨时钟数据容易出错？](#5-cdc是什么为什么跨时钟数据容易出错)  
　　[5.1 CDC到底是什么](#51-cdc到底是什么)  
　　[5.2 为什么跨时钟数据容易出错](#52-为什么跨时钟数据容易出错)  
　　[5.3 单bit信号通常需要同步](#53-单bit信号通常需要同步)  
　　[5.4 多bit数据为什么更危险](#54-多bit数据为什么更危险)  
　　[5.5 CDC不只是两级同步器](#55-cdc不只是两级同步器)  
　　[5.6 为什么仿真不一定能发现CDC问题](#56-为什么仿真不一定能发现cdc问题)  
　　[5.7 CDC验证到底要看什么](#57-cdc验证到底要看什么)  
　　[5.8 CDC问题为什么硅后很难调](#58-cdc问题为什么硅后很难调)  
　　[5.9 总结](#59-总结)  
[6. AXI 为什么要支持 Burst？连续传输如何提升总线访问效率](#6-axi-为什么要支持-burst连续传输如何提升总线访问效率)  
　　[6.1 单次访问的事务开销](#61-单次访问的事务开销)  
　　[6.2 Burst 的事务结构](#62-burst-的事务结构)  
　　[6.3 地址组织与边界](#63-地址组织与边界)  
　　[6.4 Burst 与互连开销](#64-burst-与互连开销)  
　　[6.5 多 Master 下的 Burst](#65-多-master-下的-burst)  
　　[6.6 AXI Burst 与 DDR](#66-axi-burst-与-ddr)  
　　[6.7 Burst 长度与并发访问](#67-burst-长度与并发访问)  
　　[6.8 工程设计与性能分析](#68-工程设计与性能分析)  
　　[6.9 参考资料](#69-参考资料)  
　　　　[6.9.1 引用链接](#691-引用链接)  
[7. 【芯片设计】梳理一下带宽计算公式和影响因素](#7-芯片设计梳理一下带宽计算公式和影响因素)  
[8. 时序例外：false_path / multicycle_path / max_delay](#8-时序例外false_path-multicycle_path-max_delay)  
　　[8.1 从一个问题开始](#81-从一个问题开始)  
　　[8.2 时序例外的全景](#82-时序例外的全景)  
　　[8.3 false\_path：不存在的路径](#83-false_path不存在的路径)  
　　　　[8.3.1 什么时候用](#831-什么时候用)  
　　　　[8.3.2 异步时钟域的 false\_path 写法](#832-异步时钟域的-false_path-写法)  
　　　　[8.3.3 常见错误](#833-常见错误)  
　　[8.4 multicycle\_path：多周期路径](#84-multicycle_path多周期路径)  
　　　　[8.4.1 核心概念](#841-核心概念)  
　　　　[8.4.2 基础语法](#842-基础语法)  
　　　　[8.4.3 hold 的"减一"规则](#843-hold-的减一规则)  
　　　　[8.4.4 典型应用场景](#844-典型应用场景)  
　　[8.5 set\_max\_delay / set\_min\_delay：自定义延迟约束](#85-set_max_delay-set_min_delay自定义延迟约束)  
　　　　[8.5.1 什么时候用](#851-什么时候用)  
　　　　[8.5.2 典型场景](#852-典型场景)  
　　　　[8.5.3 优先级规则](#853-优先级规则)  
　　[8.6 虚拟项目实战：充电管理芯片的 SDC 例外](#86-虚拟项目实战充电管理芯片的-sdc-例外)  
　　　　[8.6.1 项目背景](#861-项目背景)  
　　　　[8.6.2 需要处理的例外](#862-需要处理的例外)  
　　　　[8.6.3 完整 SDC 片段](#863-完整-sdc-片段)  
　　　　[8.6.4 验证方法](#864-验证方法)  
　　[8.7 记忆曲线回访](#87-记忆曲线回访)  
　　　　[8.7.1 回访 SDC 时钟约束第一课（2026-05-20）](#871-回访-sdc-时钟约束第一课2026-05-20)  
　　　　[8.7.2 与 OCV / POCV 的关系](#872-与-ocv-pocv-的关系)  
　　[8.8 总结](#88-总结)  
[9. 芯片为什么需要Clock Tree？](#9-芯片为什么需要clock-tree)  
　　[9.1 Clock Tree把时钟送到很多接收点](#91-clock-tree把时钟送到很多接收点)  
　　[9.2 为什么不能用一根线直接连接](#92-为什么不能用一根线直接连接)  
　　[9.3 CTS怎样把时钟树搭起来](#93-cts怎样把时钟树搭起来)  
　　[9.4 到达时间不同，为什么会影响时序](#94-到达时间不同为什么会影响时序)  
[10. 芯片里的ECC，怎么知道哪个bit出错了？](#10-芯片里的ecc怎么知道哪个bit出错了)  
　　[10.1 奇偶检查，能告诉我们什么？](#101-奇偶检查能告诉我们什么)  
　　[10.2 让每个位置参与不同的检查](#102-让每个位置参与不同的检查)  
　　[10.3 第5位翻转后，为什么能找到它？](#103-第5位翻转后为什么能找到它)  
　　[10.4 如果同时错了两个bit呢？](#104-如果同时错了两个bit呢)  
　　[10.5 读出的数据正确了，存储内容也修好了吗？](#105-读出的数据正确了存储内容也修好了吗)  
[11. 芯片设计里，Clock Gating为什么不能只用一个AND门？](#11-芯片设计里clock-gating为什么不能只用一个and门)  
　　[11.1 enable变了，时钟脉冲也跟着变了](#111-enable变了时钟脉冲也跟着变了)  
　　[11.2 enable打一拍，就能直接门控吗？](#112-enable打一拍就能直接门控吗)  
　　[11.3 先保存使能，再让时钟通过](#113-先保存使能再让时钟通过)  
　　[11.4 用了门控单元，还要满足什么条件？](#114-用了门控单元还要满足什么条件)  
　　[11.5 验证时，不能只看时钟有没有停](#115-验证时不能只看时钟有没有停)  
[12. 芯片设计里，短脉冲跨时钟域，为什么打两拍还会丢？](#12-芯片设计里短脉冲跨时钟域为什么打两拍还会丢)  
　　[12.1 脉冲来过，不代表触发器采到过](#121-脉冲来过不代表触发器采到过)  
　　[12.2 增加同步级数，为什么补不回漏采？](#122-增加同步级数为什么补不回漏采)  
　　[12.3 把脉冲拉宽，需要宽到什么程度？](#123-把脉冲拉宽需要宽到什么程度)  
　　[12.4 不传短脉冲，改成保留事件记录](#124-不传短脉冲改成保留事件记录)  
　　[12.5 验证时，要检查事件有没有少，有没有多](#125-验证时要检查事件有没有少有没有多)  
[13. \[DW coreConsultant工具使用\]](#13-dw-coreconsultant工具使用)  
　　[13.1 Overview](#131-overview)  
　　[13.2 典型标准工作流(GUI)](#132-典型标准工作流gui)  
　　[13.3 配置参数](#133-配置参数)  
　　[13.4 生成目录](#134-生成目录)  
[14. SoC 总线死锁，为什么复位也救不回来？](#14-soc-总线死锁为什么复位也救不回来)  
　　[14.1 卡死的时候，谁在等谁](#141-卡死的时候谁在等谁)  
　　[14.2 把等待画成环](#142-把等待画成环)  
　　[14.3 共用缓冲池](#143-共用缓冲池)  
　　[14.4 credit 绑定响应](#144-credit-绑定响应)  
　　[14.5 顺序依赖](#145-顺序依赖)  
　　[14.6 复位范围与状态持有者](#146-复位范围与状态持有者)  
　　[14.7 复位之后还有四类残留](#147-复位之后还有四类残留)  
　　[14.8 架构上能提前留的四个出口](#148-架构上能提前留的四个出口)  
　　[14.9 三条判据](#149-三条判据)  
　　[14.10 参考资料](#1410-参考资料)  
　　　　[14.10.1 引用链接](#14101-引用链接)  
[15. Pinmux：一根芯片引脚如何切换功能？](#15-pinmux一根芯片引脚如何切换功能)  
　　[15.1 从模块输出到封装引脚](#151-从模块输出到封装引脚)  
　　[15.2 引脚最终输出哪一路信号？](#152-引脚最终输出哪一路信号)  
　　[15.3 Pinmux和引脚电气配置为什么要分开看](#153-pinmux和引脚电气配置为什么要分开看)  
[16. DMAC模块验证的三个典型问题](#16-dmac模块验证的三个典型问题)  
[17. WFI与WFE：CPU在等什么，谁能唤醒它？](#17-wfi与wfecpu在等什么谁能唤醒它)  
　　[17.1 WFI等中断，为什么可能马上继续运行？](#171-wfi等中断为什么可能马上继续运行)  
　　[17.2 WFE等事件，事件可以先到吗？](#172-wfe等事件事件可以先到吗)  
　　[17.3 CPU暂停后，硬件在做什么？](#173-cpu暂停后硬件在做什么)  
　　[17.4 睡不下去与醒不过来，分别查什么？](#174-睡不下去与醒不过来分别查什么)  
[18. 五分钟了解BootROM：芯片启动的“硬件保证”](#18-五分钟了解bootrom芯片启动的硬件保证)  
　　[18.1 BootROM 是什么？](#181-bootrom-是什么)  
　　[18.2 它是怎么固化的？](#182-它是怎么固化的)  
　　[18.3 BootROM 的作用](#183-bootrom-的作用)  
　　[18.4 总结](#184-总结)  
　　[18.5 预告](#185-预告)  
[19. 芯片-Bandwidth/Latency 等性能指标如何计算？怎么理解？数字IC面试常见问题-一文讲透-2](#19-芯片-bandwidthlatency-等性能指标如何计算怎么理解数字ic面试常见问题-一文讲透-2)  
　　[19.1 为什么增加 Outstanding 可以提高 Bandwidth？](#191-为什么增加-outstanding-可以提高-bandwidth)  
　　[19.2 如果 Outstanding = 8 呢？](#192-如果-outstanding-8-呢)  
　　[19.3 AXI Burst 为什么能提高性能？](#193-axi-burst-为什么能提高性能)  
　　[19.4 短 Burst 和长 Burst 有什么区别？](#194-短-burst-和长-burst-有什么区别)  
　　[19.5 AXI Throughput 是什么？](#195-axi-throughput-是什么)  
　　[19.6 AXI VALID/READY 是性能分析的重点](#196-axi-validready-是性能分析的重点)  
　　[19.7 用 AXI 信号直接计算 Utilization](#197-用-axi-信号直接计算-utilization)  
　　[19.8 Backpressure 对性能有什么影响？](#198-backpressure-对性能有什么影响)  
[20. 同一套设计，芯片为什么还要分速度档？](#20-同一套设计芯片为什么还要分速度档)  
　　[20.1 设计没变，延迟为什么会变？](#201-设计没变延迟为什么会变)  
　　[20.2 速度档究竟分的是什么？](#202-速度档究竟分的是什么)  
　　[20.3 低速档就是“没做好的芯片”吗？](#203-低速档就是没做好的芯片吗)  
　　[20.4 设计时该怎么用这张“档位标签”？](#204-设计时该怎么用这张档位标签)  
[21. 芯片看门狗为什么能防止系统假死](#21-芯片看门狗为什么能防止系统假死)  
[22. MBIST与BISR：芯片里的SRAM如何自测与修复？](#22-mbist与bisr芯片里的sram如何自测与修复)  
　　[22.1 MBIST怎样测出异常？](#221-mbist怎样测出异常)  
　　[22.2 BISR修的不是坏掉的单元](#222-bisr修的不是坏掉的单元)  
　　[22.3 测试通过与修复成功，各说明什么？](#223-测试通过与修复成功各说明什么)  
[23. 有了 Cache，AI SoC 为什么还要专门留一块 SRAM？](#23-有了-cacheai-soc-为什么还要专门留一块-sram)  
　　[23.1 区别不在 SRAM，而在谁拥有控制权](#231-区别不在-sram而在谁拥有控制权)  
　　[23.2 AI workload 为什么值得这么麻烦？](#232-ai-workload-为什么值得这么麻烦)  
　　[23.3 片上 SRAM 真正买到的，不只是低延迟](#233-片上-sram-真正买到的不只是低延迟)  
　　[23.4 真正厉害的是：一边搬，一边算](#234-真正厉害的是一边搬一边算)  
　　[23.5 一块 SRAM，为什么会反过来影响 Compiler？](#235-一块-sram为什么会反过来影响-compiler)  
　　　　[23.5.1 真到架构评估时，要怎么判断它值不值？](#2351-真到架构评估时要怎么判断它值不值)  
　　[23.6 既然 Scratchpad 这么好，为什么不全做成它？](#236-既然-scratchpad-这么好为什么不全做成它)  
　　[23.7 回到最开始的问题](#237-回到最开始的问题)  
　　[23.8 参考资料](#238-参考资料)  
　　　　[23.8.1 引用链接](#2381-引用链接)  
[24. 一颗SoC里的复位架构：来源、分发与恢复](#24-一颗soc里的复位架构来源分发与恢复)  
　　[24.1 从复位请求到本地复位](#241-从复位请求到本地复位)  
　　[24.2 复位范围决定系统保留什么](#242-复位范围决定系统保留什么)  
　　[24.3 复位树要适配电源域和时钟域](#243-复位树要适配电源域和时钟域)  
　　[24.4 解除复位是一段恢复流程](#244-解除复位是一段恢复流程)  
　　[24.5 Reset Cause让复位之后仍有证据](#245-reset-cause让复位之后仍有证据)  
　　[24.6 验证要覆盖复位组合，而不只是复位值](#246-验证要覆盖复位组合而不只是复位值)  
[25. 中断已经触发，CPU为什么还可能进不了ISR？](#25-中断已经触发cpu为什么还可能进不了isr)  
　　[25.1 确定中断请求到达的层级](#251-确定中断请求到达的层级)  
　　[25.2 外设状态成立，不代表请求已经输出](#252-外设状态成立不代表请求已经输出)  
　　[25.3 Pending状态不等于满足转发条件](#253-pending状态不等于满足转发条件)  
　　[25.4 CPU异常入口与目标ISR是两个阶段](#254-cpu异常入口与目标isr是两个阶段)  
　　[25.5 解除屏蔽后的行为取决于事件是否保留](#255-解除屏蔽后的行为取决于事件是否保留)  
　　[25.6 沿中断链路逐层定位](#256-沿中断链路逐层定位)  
[26. \[SoC验证全视角\]一文讲清楚 SoC 芯片里的常见通讯协议](#26-soc验证全视角一文讲清楚-soc-芯片里的常见通讯协议)  
[27. 芯片接口中，Valid为什么不能等Ready？](#27-芯片接口中valid为什么不能等ready)  
　　[27.1 Ready和Valid怎样完成一次传输？](#271-ready和valid怎样完成一次传输)  
　　[27.2 如果Valid也等Ready，会发生什么？](#272-如果valid也等ready会发生什么)  
　　[27.3 Ready还没来，Valid和Data该怎么办？](#273-ready还没来valid和data该怎么办)  
　　[27.4 设计和验证时看哪几个条件？](#274-设计和验证时看哪几个条件)  
[28. 密钥与信任根在芯片中的存放位置](#28-密钥与信任根在芯片中的存放位置)  
　　　　[28.0.1 什么是信任根](#2801-什么是信任根)  
　　　　[28.0.2 Boot ROM：芯片出厂固化的第一段代码](#2802-boot-rom芯片出厂固化的第一段代码)  
　　　　[28.0.3 OTP 与 eFuse：一次性的秘密存储器](#2803-otp-与-efuse一次性的秘密存储器)  
　　　　[28.0.4 HSM：独立的安全计算单元](#2804-hsm独立的安全计算单元)  
　　　　[28.0.5 三类载体的对比](#2805-三类载体的对比)  
　　　　[28.0.6 芯片内的密钥层次](#2806-芯片内的密钥层次)  
　　　　[28.0.7 没有硬件信任根的芯片怎么办](#2807-没有硬件信任根的芯片怎么办)  
　　　　[28.0.8 本文小结](#2808-本文小结)  
[29. 什么是eFuse？为什么芯片里需要“一次性烧写”的配置？](#29-什么是efuse为什么芯片里需要一次性烧写的配置)  
　　[29.1 eFuse是什么](#291-efuse是什么)  
　　[29.2 哪些配置需要被“固化”下来](#292-哪些配置需要被固化下来)  
　　[29.3 eFuse和寄存器有什么不同](#293-efuse和寄存器有什么不同)  
　　[29.4 为什么eFuse烧错会很麻烦](#294-为什么efuse烧错会很麻烦)  
　　[29.5 从验证和Bring-up看eFuse](#295-从验证和bring-up看efuse)  
　　[29.6 总结](#296-总结)  
[30. 一文搞懂SoC内部总线为什么要分层](#30-一文搞懂soc内部总线为什么要分层)  
[31. 什么是JTAG？为什么芯片调试离不开它？](#31-什么是jtag为什么芯片调试离不开它)  
　　[31.1 刚回片时，最难的是“看不见”](#311-刚回片时最难的是看不见)  
　　[31.2 JTAG提供的是一条调试通道](#312-jtag提供的是一条调试通道)  
　　[31.3 能连上，不代表一定能调进去](#313-能连上不代表一定能调进去)  
　　[31.4 JTAG也不是一定随时可用](#314-jtag也不是一定随时可用)  
　　[31.5 为什么debug path要提前设计和验证](#315-为什么debug-path要提前设计和验证)  
　　[31.6 总结](#316-总结)  
[32. 从硬件角度理解for和generate的区别](#32-从硬件角度理解for和generate的区别)  
[33. 芯片从点亮到量产，还要过哪些关？](#33-芯片从点亮到量产还要过哪些关)  
　　[33.1 样片点亮能证明什么](#331-样片点亮能证明什么)  
　　[33.2 从单个工作点到产品规格](#332-从单个工作点到产品规格)  
　　[33.3 生产测试怎样筛选芯片](#333-生产测试怎样筛选芯片)  
　　[33.4 长期可靠性如何评估](#334-长期可靠性如何评估)  
　　[33.5 放行前核对规格、测试与鉴定](#335-放行前核对规格测试与鉴定)  
[34. 深入理解 XIP：从原理到工程实战，CPU 为什么能直接从 NOR Flash 取指执行？](#34-深入理解-xip从原理到工程实战cpu-为什么能直接从-nor-flash-取指执行)  
　　[34.1 先拆掉三个常见误解](#341-先拆掉三个常见误解)  
　　　　[34.1.1 CPU 直接访问 Flash 芯片内部地址](#3411-cpu-直接访问-flash-芯片内部地址)  
　　　　[34.1.2 XIP 等于整个程序都不进 RAM](#3412-xip-等于整个程序都不进-ram)  
　　　　[34.1.3 链接地址就是 CPU 运行时发出的地址](#3413-链接地址就是-cpu-运行时发出的地址)  
　　[34.2 一条取指请求要过几道手](#342-一条取指请求要过几道手)  
　　　　[34.2.1 Flash 得先被映射进 SoC 地址空间](#3421-flash-得先被映射进-soc-地址空间)  
　　　　[34.2.2 CPU 发出的是 VA 还是 PA](#3422-cpu-发出的是-va-还是-pa)  
　　　　[34.2.3 控制器把 PA 换算成 Flash 内部偏移](#3423-控制器把-pa-换算成-flash-内部偏移)  
　　　　[34.2.4 NOR 内部有个状态机](#3424-nor-内部有个状态机)  
　　　　[34.2.5 QSPI 的 XIP 模式省了什么](#3425-qspi-的-xip-模式省了什么)  
　　　　[34.2.6 把地址串起来](#3426-把地址串起来)  
　　[34.3 链接脚本是 XIP 的施工图](#343-链接脚本是-xip-的施工图)  
　　　　[34.3.1 VMA 和 LMA](#3431-vma-和-lma)  
　　　　[34.3.2 一个能跑的链接脚本骨架](#3432-一个能跑的链接脚本骨架)  
　　　　[34.3.3 AT> 到底改了什么](#3433-at-到底改了什么)  
　　　　[34.3.4 ALIGN\_WITH\_INPUT](#3434-align_with_input)  
　　　　[34.3.5 地址对照](#3435-地址对照)  
　　[34.4 启动阶段](#344-启动阶段)  
　　　　[34.4.1 BL1 为什么从 ROM 或 Flash 直接跑](#3441-bl1-为什么从-rom-或-flash-直接跑)  
　　　　[34.4.2 BL1 的 RO 段和 RW 段](#3442-bl1-的-ro-段和-rw-段)  
　　　　[34.4.3 FSBL 跳 XIP 应用](#3443-fsbl-跳-xip-应用)  
　　[34.5 为什么是 NOR](#345-为什么是-nor)  
　　[34.6 性能](#346-性能)  
　　　　[34.6.1 量级](#3461-量级)  
　　　　[34.6.2 Cache 和 MPU](#3462-cache-和-mpu)  
　　　　[34.6.3 预取、合并读、Dummy Cycle](#3463-预取合并读dummy-cycle)  
　　　　[34.6.4 加密 XIP](#3464-加密-xip)  
　　[34.7 安全启动](#347-安全启动)  
　　　　[34.7.1 LPC54S0xx 的例子](#3471-lpc54s0xx-的例子)  
　　　　[34.7.2 安全与 XIP 怎么共存](#3472-安全与-xip-怎么共存)  
　　[34.8 操作系统层](#348-操作系统层)  
　　　　[34.8.1 Linux 的 CONFIG\_XIP\_KERNEL](#3481-linux-的-config_xip_kernel)  
　　　　[34.8.2 Zephyr 和 nRF5340](#3482-zephyr-和-nrf5340)  
　　　　[34.8.3 RT-Thread 和 HPM6000](#3483-rt-thread-和-hpm6000)  
　　[34.9 排错](#349-排错)  
　　　　[34.9.1 跳转就 HardFault](#3491-跳转就-hardfault)  
　　　　[34.9.2 变量值不对、随机崩溃](#3492-变量值不对随机崩溃)  
　　　　[34.9.3 频率提了，性能不变](#3493-频率提了性能不变)  
　　　　[34.9.4 故障速查](#3494-故障速查)  
　　[34.10 什么时候别用 XIP](#3410-什么时候别用-xip)  
　　　　[34.10.1 硬前提和隐藏代价](#34101-硬前提和隐藏代价)  
　　　　[34.10.2 横向对比](#34102-横向对比)  
　　　　[34.10.3 选型顺序](#34103-选型顺序)  
　　[34.11 一页速查表](#3411-一页速查表)  

<!-- toc-end -->

---

# 1. 芯片上电之后发生了什么？一文读懂 Boot Simulation

> 来源：https://mp.weixin.qq.com/s/aBrgD1Q6nQDnIgz41jZ5WA
> 作者：SJ66
> update 2026/08/17 23 : 17

技术博客


如果 BootROM、Clock、Reset、NoC 和存储控制器分别都通过了自己的模块级验证，是否就能证明整颗芯片一定可以启动？

答案是否定的。

一颗芯片从上电到真正“活起来”，需要走过一条很长的启动链路：

1. Power / Clock

   电源与参考时钟稳定

2. Reset Release

   复位按顺序释放

3. Strap / Fuse Latch

   启动配置锁存

4. CPU Reset Vector

   CPU 从固定地址取指

5. BootROM Execute

   BootROM 开始执行

6. Boot Media Init

   初始化启动介质

7. Image Read

   读取下一阶段镜像

8. Authentication

   镜像认证与完整性检查

9. Load to Memory

   镜像加载到目标内存

10. Jump to Next Stage

    控制权交给下一阶段软件

    这条链路中，任何一个环节出现问题，都可能导致芯片无法启动。

    CPU 可能根本取不到第一条指令，也可能停在 BootROM 的某个轮询循环中，还可能在访问启动介质、认证镜像或跳转到下一阶段软件时突然卡死。

    更棘手的是，BootROM 属于芯片最早执行的软件之一。一旦相关逻辑在流片后固化，修改代价通常非常高。

    于是，一个关键问题摆在验证团队面前：

> 在芯片还没有流片之前，如何证明真实启动固件能够在真实的 SoC 硬件路径上，把芯片从复位状态带到下一阶段软件？

这正是 Boot Simulation 要回答的问题。

## 1.1 Boot Simulation 到底是什么

严格来说，Boot Simulation 是指：

> 让一份真实或具有代表性的候选启动固件，从芯片真实的复位入口开始，在 SoC RTL 上由 CPU 完成真实的取指、译码和执行，驱动相关硬件完成从复位到约定启动终点的完整过程。

这个定义中有四个关键词。

### 1.1.1 真实固件

Boot Simulation 使用的应尽量是发布候选版本或具有代表性的启动固件，而不是专门为了让仿真快速通过而大幅简化的替代代码。

如果固件为了仿真而绕过了某些硬件初始化、缩短了关键等待流程，甚至由 testbench 直接代替它配置寄存器，那么最终“跑通”的链路就不再等同于真实启动链路。

### 1.1.2 真实 RTL

固件不是运行在抽象的软件平台模型上，而是在当前版本的 SoC RTL 上运行。

CPU 的取指、NoC 事务、寄存器访问、存储控制器响应和安全模块行为，都来自实际的 RTL 实现。

### 1.1.3 从真实 Reset Vector 开始

CPU 应当从架构规定的 Reset Vector 获取第一条指令，而不是由测试平台直接将 CPU 放到某个已经完成初始化的中间状态。

只有从真实复位入口开始，才能覆盖：

- Clock 和 Reset 的释放顺序
- Strap 和 Fuse 的锁存
- BootROM 地址映射
- CPU 首次取指
- 启动早期的 NoC 和外设访问

### 1.1.4 固件驱动，testbench 观测

Boot Simulation 与许多模块级 UVM 测试最本质的区别，在于激励的主要来源发生了变化。

在模块级验证中，sequence 通常直接配置寄存器、发起总线事务并检查 DUT 响应。

而在 Boot Simulation 中：

- 固件负责配置寄存器
- 固件负责初始化外设
- 固件负责读取启动介质
- 固件负责解析、认证和加载镜像
- 固件负责执行最终跳转

测试平台负责提供时钟、复位、启动介质模型和外围环境，并根据需要注入异常、采集日志、记录波形和判断结果。

可以用一句话概括：

> 在 Boot Simulation 中，固件是主角，测试平台是配角。

## 1.2 Boot Simulation 填补了哪一块验证空白

Boot Simulation 不是唯一的启动验证方法。

UVM 仿真、ISS/QEMU、RTL 仿真、Emulation 和 FPGA 原型验证，都能从不同角度发现问题。

它们之间的主要区别如下。

UVM/IP 仿真

单个模块或子系统 RTL

速度 · 较慢可观测性 · 高

主要回答：模块功能和接口协议是否正确

ISS/QEMU

指令集或平台行为模型

速度 · 快可观测性 · 中

主要回答：软件栈能否在抽象平台上运行

RTL Boot Simulation

SoC RTL 与真实固件

速度 · 慢可观测性 · 高

主要回答：固件能否驱动真实 RTL 完成启动

Emulation

映射到硬件加速平台的设计

速度 · 较快可观测性 · 中

主要回答：更长的启动流程和软件负载能否运行

FPGA Prototype

映射到 FPGA 的设计

速度 · 快可观测性 · 较低

主要回答：系统能否以接近真实速度运行较长软件

Boot Simulation 的独特价值，并不是速度最快，也不是能够运行最长的软件负载，而是同时具备两个特点：

1. 1.

   固件看到的是当前版本的真实 RTL 行为。
2. 2.

   验证工程师仍然能够观察 PC、寄存器、总线事务、状态机和波形。

因此，它特别适合发现由以下因素引起的启动问题：

- 固件假设与 RTL 实现不一致
- 地址映射配置错误
- Clock 与 Reset 顺序错误
- 启动早期 NoC 访问异常
- 外设控制器就绪时序不匹配
- Fuse 或 strap 配置组合错误
- 镜像认证与加载路径异常

但 Boot Simulation 也有明确边界。

它能够证明的是：在当前 RTL、当前固件和给定配置组合下，存在一条具有可验证证据的启动路径。

它不能替代模块级验证去覆盖每一个接口协议细节，不能替代形式化验证穷尽所有状态空间，也不能替代硅后验证发现真实工艺和电气环境中的问题。

## 1.3 为什么模块都通过，芯片仍可能启动失败

Boot Simulation 的价值可以归纳为三个层次。

1. 启动正确性

   芯片是否能够完成基本启动

2. 系统集成正确性

   软硬件与跨模块契约是否成立

3. 风险前移与签核

   在流片前发现问题并形成证据

### 1.3.1 第一层：验证启动正确性

启动是一切后续功能的基础。

Boot Simulation 首先需要证明：

- CPU 能够从正确的 Reset Vector 取指
- BootROM 能够正常执行
- 启动介质能够完成初始化和读取
- 镜像能够被定位、认证和加载
- CPU 能够跳转到下一阶段软件

如果最基础的启动链路不可信，后续所有性能、功耗和系统功能验证都建立在不稳定的基础上。

### 1.3.2 第二层：验证系统集成正确性

模块级验证通过，并不代表系统集成后一定能够正常启动。

因为模块级环境通常独立验证单个模块的功能，而真实 Boot 流程会在特定时序下，把多个模块串成一条因果链：

1. CPU 执行 BootROM

2. BootROM 配置 Clock 和外设

3. CPU 通过 NoC 访问存储控制器

4. 存储控制器访问启动介质

5. 数据经过互连写入目标内存

6. CPU 跳转到加载后的镜像

   这条链路中的问题，往往不属于某一个单独模块，而是来自模块之间的隐含假设。

#### 1.3.2.1 一个典型问题

假设 NoC 和存储控制器分别通过了模块级验证。

在 SoC 集成后，BootROM 检测到存储控制器的初始化完成标志，于是立即发起第一次介质读取。

但此时控制器虽然已经报告“初始化完成”，内部数据通路或介质状态机却尚未真正进入可服务状态。

现象

- CPU 长时间停留在某段轮询代码中
- 启动日志停止在介质初始化之后
- 仿真无法进入镜像加载阶段

根因

BootROM 将“初始化完成标志”理解为“控制器已经可以响应读取”，但 RTL 对该标志的定义可能只是“初始化流程已经退出”。

软件和硬件对同一个状态的理解不一致。

可观察证据

- PC 在一个固定地址区间反复执行
- CPU 已经发出读取请求
- NoC 请求已经到达控制器
- 控制器没有在预期窗口内返回完成响应
- 可见寄存器状态与内部状态机不同步

这个问题可能无法在单独的 NoC 测试或存储控制器测试中暴露，却会在真实固件形成完整访问序列时出现。

### 1.3.3 第三层：风险前移与签核

Boot Simulation 还能将原本可能在硅后 Bring-up 阶段才暴露的问题，提前到流片之前发现。

除了正常启动路径，还应覆盖：

- 镜像认证失败
- 启动介质读取超时
- 非法镜像或镜像损坏
- 异常向量触发
- 恢复模式或下载模式
- Warm Reset 后的状态清理

通过这些场景，可以为 BootROM 固化和流片签核提供可追溯的验证证据。

## 1.4 一套 Boot Simulation 怎么跑起来

一套完整的 Boot Simulation，可以抽象为四个步骤。

1. 构建可信输入

2. 建立真实启动环境

3. 从 Reset Vector 执行

4. 收集并判断启动证据

### 1.4.1 第一步：构建可信输入

仿真结论是否可信，首先取决于输入是否可信。

通常需要准备：

- 当前待验证的 SoC RTL
- 真实或发布候选级 BootROM
- Fuse 和 strap 配置
- 启动介质内容
- 下一阶段启动镜像
- Clock 和 Reset 配置
- 必要的内存与外围设备模型

关键原则是尽量减少仅为仿真而进行的特殊修改。

固件越接近最终发布版本，配置越接近真实芯片场景，仿真结论对流片决策的参考价值就越高。

### 1.4.2 第二步：建立真实启动环境

一个典型的 Boot Simulation 环境可以抽象为：

![](SoC相关知识_AI_assets/image-0017.png)

Boot Simulation 环境框图：SoC RTL 内部模块与 Testbench Environment 组件的连接关系

在这个环境中，testbench 可以提供启动介质模型，但介质初始化、读取命令、镜像解析、认证和加载动作，应尽量由固件真实触发。

### 1.4.3 第三步：让启动链路真实执行

仿真启动后，应让 CPU 从真实 Reset Vector 开始执行。

不要由 testbench 直接完成以下动作：

- 跳过 BootROM 初始化
- 直接写入目标寄存器状态
- 直接将镜像放入最终执行地址
- 直接修改 PC 到下一阶段入口
- 绕过真实的认证或加载过程

测试平台可以做的是：

- 提供外部环境
- 设置 Fuse 与 strap
- 模拟启动介质
- 注入认证失败或读取超时
- 采集日志、波形和总线事务
- 根据证据判断测试结果

### 1.4.4 第四步：形成证据链

一个可信的 Boot Simulation 结果，应该能够回答：

- CPU 是否从正确地址取到了第一条指令？
- 固件是否读取到了正确的启动配置？
- NoC 事务是否到达了预期目标？
- 启动介质是否完成了初始化？
- 镜像数据是否被正确读取和写入内存？
- 认证成功和失败路径是否符合预期？
- 最终跳转地址是否正确？
- 跳转后是否取到了下一阶段的第一条指令？

只有这些问题都有明确证据，才能说明启动链路确实完成，而不是仿真仅仅“没有报错”。

## 1.5 怎么判断 Boot Simulation 真的通过了

Boot Simulation 最容易出现的误区，是把“仿真跑完”当成“验证通过”。

事实上，以下现象都不能单独构成充分的通过条件：

- 仿真器没有报 fatal
- CPU 仍然在执行指令
- 日志中出现了某个成功字符串
- 波形运行到了预定时间
- testbench 没有触发 timeout

真正有说服力的通过标准，是关键启动节点都有可追溯、可复现的证据。

### 1.5.1 核心启动证据矩阵

Clock / Reset— 时钟不稳定或复位释放顺序错误

通过证据：时钟稳定标志、复位释放时序波形

Strap / Fuse— 启动配置错误，固件进入错误分支

通过证据：锁存后的配置值、固件读取日志

Reset Vector— CPU 从错误地址取指，或无法取得有效指令

通过证据：首次 PC 轨迹、首次取指总线事务

NoC / Boot Media— 总线访问超时、控制器未就绪、读取内容错误

通过证据：总线事务日志、控制器状态、数据比对

Secure Boot— 合法镜像被拒绝，或非法镜像被接受

通过证据：认证结果、校验日志、失败后的安全状态

Image Load / Jump— 镜像不完整或跳转地址错误

通过证据：内存数据比对、跳转 PC、下一阶段首次取指

### 1.5.2 扩展检查清单

根据具体 SoC 的启动方案，还可以继续检查：

- BootROM 地址映射与内容完整性
- GPT、镜像头或其他标准格式解析
- 多种启动介质选择
- 启动介质读取超时
- 异常向量处理
- 恢复模式或下载模式
- Watchdog 触发
- Warm Reset
- 复位前后的状态清理
- 多组 Fuse 与 strap 配置组合

并不是每一颗 SoC 都需要覆盖完全相同的对象。

真正重要的是，每个测试场景都应该明确三个问题：

1

要验证什么？

Verification Objective

2

可能怎样失败？

Failure Mode

3

什么证据证明正确？

Observable Evidence

这三个问题共同构成 Boot Simulation 的最小验证闭环。

## 1.6 结语

Boot Simulation 验证的，不只是某一段 BootROM 代码是否能够执行。

它验证的是从复位释放到控制权交接之间，启动固件与 SoC RTL 的完整契约是否成立：

- CPU 是否从正确入口开始执行
- Clock、Reset 和配置是否符合固件假设
- NoC、存储控制器与启动介质是否能够协同工作
- 镜像是否被正确读取、认证和加载
- 正常与异常路径是否进入预期状态
- 控制权是否被正确交给下一阶段软件

因此，真正可信的启动签核标准，不应只是：

> 仿真跑完了，并且没有报错。

而应该是：

> 从 Reset Vector 到下一阶段镜像的每一个关键节点，都留下了可复现、可追溯并能够支撑判断的工程证据。

---

# 2. 基于 ICG + 三级同步电路的无毛刺时钟切换方案

> 来源：https://mp.weixin.qq.com/s/yf0upSm3MbGr066ABVf75w
> 作者：IC小鸽
> update 2026/08/22 11 : 34

## 2.1 电路结构

![](SoC相关知识_AI_assets/image-0018.png)

模块clk\_mux\_gate\_16由16 选 1 组合 MUX、三级同步寄存器 bit\_sync、ICG 集成时钟门组成，由 CSR 寄存器下发两路控制信号：时钟选择cfg\_clk\_mux\_sel、全局时钟使能cfg\_clk\_en\_i。

1. 组合 MUX：负责切换多路输入时钟，但选择信号异步变化会在输出glitch\_clk产生毛刺，不可直接输出；
2. bit\_sync 三级同步链：以glitch\_clk为采样时钟，同步异步使能信号，消除亚稳态，将使能跳变约束在时钟上升沿；
3. ICG 时钟门：内部锁存结构仅在时钟低电平阶段响应使能变化，从硬件根源杜绝开关时钟产生毛刺，最终输出纯净clk\_o。

## 2.2 标准三段式切换操作流程

为隔绝 MUX 切换毛刺，软件严格依照下述顺序配置寄存器：

1. 步骤 1：拉低cfg\_clk\_en\_i，关断输出时钟 配置 CSR 将时钟使能置 0，经过三级同步后 ICG 使能变为低电平，ICG 截断时钟通路，clk\_o恒定为低电平，后端电路无时钟输入，进入安全状态。
2. 步骤 2：改写cfg\_clk\_mux\_sel，切换时钟源 在时钟输出关闭状态下修改多路选择值，MUX 切换时钟源时产生的毛刺被闭锁的 ICG 完全隔离，不会传递到模块输出端口。
3. 步骤 3：拉高cfg\_clk\_en\_i，释放稳定时钟 等待 MUX 输出时钟波形恢复规整、同步链路状态刷新完成后，拉高时钟使能。同步后的使能只会在时钟上升沿翻转，此时 ICG 内部锁存处于锁定状态；待时钟电平拉低后，ICG 才放行时钟，输出无毛刺的目标时钟波形。

## 2.3 对应 WaveDrom 时序波形

![](SoC相关知识_AI_assets/image-0019.png)

第一步：cfg\_clk\_en\_i配置成0，使能逐级同步拉低，输出时钟clk\_o 关闭；

第二步：配置cfg\_clk\_mux\_sel，修改多路选择，glitch\_clk出现毛刺，输出clk\_o 依旧保持低电平；

第三步：cfg\_clk\_en\_i配置成1，使能逐级同步拉高，ICG模块在时钟低电平窗口平稳输出全新时钟，全程无毛刺脉冲

---

# 3. 后向寄存器切片（backword register slice）

> 来源：https://mp.weixin.qq.com/s/9pkKgKvuGcqBscO4ZTVgPA
> 作者：Timingwalker666
> update 2026/08/22 11 : 35

后向寄存器切片（backword register slice）用来隔离下游发往上游的ready信号。

由于上游（source）看到的反压信号rdy\_src比原始信号rdy\_dst慢了一拍，就会产生一个场景：

- rdy\_src = 1，而rdy\_dst = 0。

  如果此时上游刚好有数据要传输（vld\_src=1），则register slice需要具备吸收这一个数据的能力，这个数据由register slice内部深度为1的buffer暂存。

其余情况下，前向路径（vld\_src/data\_src）都是从上游直通到下游，buffer被跳过，因此这个电路也被称为skip buffer。

![Pasted image 20260730163443](SoC相关知识_AI_assets/image-0020.jpg)

---

**1. data\_buf**

上游数据被存入buffer的条件为：

- 上游正在发送数据：vld\_src & rdy\_src

  同时：
- 下游不具备接收能力，即反压：~rdy\_dst

```
if ( src_hs & ~rdy_dst)
    data_buf <= data_src;
```

**2. buf\_vld**

需要有一个信号指示buffer中是否有数据，显然，data\_src被存入data\_buf的同时，就应该将buf\_vld置1：

```
if ( src_hs & ~rdy_dst)
    buf_vld <= '1;
```

在不满足上述条件的情况下，下游取走buffer数据就将标志位清零：

```
else if ( buf_hs )
    buf_vld <= '0;
```

---

**前向路径**

当register slice中的buffer有数据时，上游送往下游的vld\_dst/data\_dst应该来自buffer，否则直接使用上游信号。

指示buffer是否有数据的信号为buf\_vld，因此：

```
assign data_dst = buf_vld ? data_buf : data_src;
assign vld_dst  = buf_vld ? buf_vld  : vld_src;
```

vld\_dst也可以写成：

```
assign vld_dst = vld_src | buf_vld;
```

即：上游有数据或者buffer有数据都可以通知下游来取。

---

**3. rdy\_src**

这个电路的主要目的就是打断反向的ready信号，因此rdy\_src不能直接来自rdy\_dst。

而是需要看buffer的状态：

- buf\_vld = 0 ： buffer空了。上游可以发送数据，数据或者从旁路路径直接被取走（rdy\_dst=1时），或者被暂存入buffer（rdy\_dst=0时）。
- buf\_vld = 1：buffer缓存了上游发送的前一个数据，等它被取走后才能发送新数据，所以需要反压上游。

因此，rdy\_src就是buf\_vld的取反：

```
assign rdy_src = ~buf_vld;
```

---

**前向、后向寄存器切片对比：**

它们内部的存储单元是相同的，都包含了：

- 一组用于存储data的buffer寄存器。
- 一个用于指示buffer是否有值的寄存器。

  但是起到的作用并不一样。

前向寄存器切片要打断上游发往下游的valid路径，因此所有数据都是要先经过buffer，再送往下游。

后向寄存器切片要打断的是下游返回上游的ready路径，只有在下游不具备接收能力时buffer才暂存数据，其余情况下数据都是直通的。

最终达到的效果：

- valid的时序路径在前向切片被打断，而ready增加一级门电路延时。
- ready的时序路径在后向切片被打断，而valid增加一级门电路延时。

---

# 4. 什么是寄存器？为什么芯片里到处都是寄存器？

> 来源：https://mp.weixin.qq.com/s/7bgTBQ_BP6xtZOZ2DtXfrA
> 作者：芯片验证
> update 2026/08/29 13 : 00

芯片不是一团一直变化的组合逻辑。它需要记住当前状态，等待下一个时钟周期，响应软件配置，保存中间结果，也需要把复杂操作拆成一步一步可以控制的过程。能“记住”这些信息的地方，很多就是寄存器。一个状态机当前走到哪一步，一个模块是否busy，一个DMA要从哪里搬数据、搬多长，一个中断是否已经发生，很多时候都和寄存器有关。

## 4.1 芯片为什么需要“记住”东西

如果一个电路只有组合逻辑，它的输出只取决于当前输入。输入一变，输出也跟着变。这样的电路可以做加法、比较、选择，但它很难表达“上一步发生了什么”“当前处于哪个阶段”“这个操作是否已经完成”。

真实芯片需要状态。比如一个控制器要记住自己正在idle、busy还是done；一个计数器要记住已经数到多少；一个接口要记住上一拍valid是否已经被接收；一个处理器要保存当前指令执行到哪里。没有这些状态，芯片就很难把复杂任务拆成多个cycle完成。

寄存器的作用，就是在时钟边沿把某些信息保存下来，让电路在下一个时钟周期继续基于这些信息工作。DMXAI芯片验证

## 4.2 寄存器到底是什么

从电路角度看，寄存器可以理解为数字电路中在时钟边沿保存一小段信息的基本结构。它通常由触发器组成，可以保存1bit，也可以由多个bit组成一个多bit寄存器。

触发器，也就是Flip-Flop，是更底层的1bit存储单元；硬件寄存器通常由多个触发器组成，用来保存状态或控制信息；软件可访问寄存器，也就是Memory-Mapped Register，则是软件通过地址访问的一组控制和状态字段。

软件可访问寄存器背后可能连接触发器、状态逻辑或硬件控制逻辑，而不一定只是一个简单的触发器数组。

一个寄存器保存的内容，可能是一段数据，也可能是一个状态、一个控制位、一个计数值，或者一个软件可读写的配置项。它的关键不在于“存了多少”，而在于它把芯片行为和时钟节奏绑定起来。

同一个时钟域里，寄存器在一个时钟边沿采样输入，在下一个时钟周期把保存下来的值提供给后级逻辑。数字芯片之所以可以按节奏运行，很大程度上就是靠寄存器把连续的逻辑变化切成一个个确定的时钟周期。

## 4.3 为什么芯片里到处都是寄存器

寄存器首先用来保存状态。状态机状态、计数器、flag、valid、busy、done，都是芯片内部常见的状态信息。它们让硬件知道自己现在处于什么阶段，下一步应该做什么。

寄存器也用来切分时序。复杂组合逻辑如果全部塞在一个cycle里，延迟可能太长，频率跑不上去。工程上常常会用流水线寄存器把一段长逻辑拆成几段，让每一段在一个时钟周期内完成。这样做会增加latency，但有机会提升频率和吞吐。

在模块之间，由寄存器或存储单元构成的buffer、FIFO，也能起到缓冲作用，避免上游和下游必须在同一个时刻完成所有动作。接口里的valid、ready、data、last等信号背后，往往都有寄存器参与状态保存和节奏控制。这里也要注意边界：FIFO不一定完全由寄存器实现，较大的FIFO也可能使用SRAM等存储结构。

到了SoC层面，寄存器还承担软件和硬件之间的连接。软件写一个enable bit，硬件开始工作；读一个status bit，软件知道模块是否完成；写地址和长度寄存器，DMA开始搬数据；清一个中断状态位，系统继续处理后面的事件。

这也是为什么一颗芯片里会有大量寄存器。它们不是重复堆出来的“小存储”，而是在保存状态、组织时序、缓冲模块、支撑软件控制。

DMXAI芯片验证在SoC里，软件看到的很多“寄存器”通常是Memory-Mapped Register。软件像访问内存一样读写这些地址，但背后连接的是硬件控制逻辑、状态逻辑和中断逻辑。

## 4.4 不只是存数据，也在控制系统

很多人刚接触寄存器时，会把它理解成“存一个数”。这个理解没有错，但不够完整。芯片里的很多寄存器并不是为了保存普通数据，而是为了控制系统行为。

比如控制寄存器里的enable bit，可能决定一个模块是否启动；mode字段可能决定模块工作在普通模式、测试模式还是低功耗模式；status寄存器里的busy、done、error，可能决定软件下一步是等待、继续还是进入异常处理。

还有一些寄存器带有side effect。软件写入某个bit，不只是改变寄存器值，还可能触发硬件动作；软件读取某个地址，可能会清除一个状态；写1清除的W1C位，则要求软件写1表示清除，写0保持不变。这些行为如果定义不清或实现不对，很容易造成软硬件协同问题。

所以寄存器不是静态表格里的地址和字段。它是软件和硬件之间的一组约定：软件写什么，硬件应该怎么响应；硬件发生什么，软件应该从哪里看到。

## 4.5 寄存器出错，系统可能怎么表现

寄存器问题有时很小，但表现出来可能很大。如果reset默认值错了，芯片上电后可能进入错误模式；如果enable寄存器写入后没有真正生效，软件会以为硬件已经启动，但模块其实没有动；如果busy或done状态更新不对，软件可能一直等待，或者过早认为任务完成。

中断相关寄存器也很容易出问题。中断状态位如果清除逻辑不对，系统可能反复进入中断；如果状态位过早清掉，软件可能漏掉事件；如果mask、pending、clear之间关系定义不清，驱动调试会变得很困难。

寄存器还可能牵涉CDC问题。软件可见寄存器通常在总线时钟域，但真实硬件模块可能运行在另一个时钟域。配置值怎么跨域生效，状态位怎么返回总线域，中断信号怎么同步，如果没有处理好，就可能出现偶发错误。

这些问题在仿真里可能只是一个case失败；到了Bring-up阶段，可能表现为启动卡住、驱动超时、模块偶发不响应、状态读数不一致。表面看像软件问题，根因却可能是寄存器行为没有按spec实现。

## 4.6 验证，不能只看能不能读写

寄存器验证不是简单地写进去一个值，再读出来一样就结束了。对一个真实的SoC来说，寄存器验证至少要看几个层面。

首先是reset值是否符合spec。芯片刚上电或模块复位后，关键寄存器必须进入预期状态。很多启动问题，最早就出在默认配置不对。

其次是访问属性是否正确。RW、RO、WO、W1C、reserved bit、只读状态位、写保护字段，不同类型寄存器的行为不同。软件能不能写，写了是否生效，读出来是否符合定义，都要验证。

第三是side effect是否正确。写一个start bit是否真正触发硬件动作，清中断是否只清目标事件，读状态是否会影响后续行为，这些都不能只靠普通读写测试覆盖。

第四是寄存器和真实硬件状态是否一致。status寄存器显示done，硬件是否真的完成；error bit拉起时，是否有对应错误条件；配置寄存器更新后，数据路径是否真的按新配置运行。寄存器如果和硬件内部状态脱节，软件看到的信息就不可信。

在验证环境里，寄存器模型、寄存器文档和RTL实现之间也要保持一致，否则测试本身可能基于错误假设。寄存器表看起来像文档，实际却是软件、验证和硬件共同依赖的接口契约。

对验证团队来说，寄存器是很基础的验证对象，但基础不代表简单。它连接了spec、RTL、总线协议、软件驱动、CDC、reset和Bring-up，是很多系统问题的入口。

交流微信，请备注单位和职务

![微信二维码](SoC相关知识_AI_assets/image-0021.png)

---

# 5. CDC是什么？为什么跨时钟数据容易出错？

> 来源：https://mp.weixin.qq.com/s/GvSkKJUyvxtF7uaZHqG6AA
> 作者：芯片验证
> update 2026/08/29 13 : 05

芯片里有些bug，并不是逻辑功能本身写错，而是信号从一个时钟域进入另一个时钟域时，没有被正确接收。在一个简单数字电路里，所有寄存器都跟着同一个时钟工作，数据在固定的时钟边沿被采样，时序分析也有明确的参考关系。

真实SoC很少只有一个时钟。CPU、DDR控制器、PCIe、NoC、外设、AI加速器、低功耗管理模块，可能运行在不同频率、不同相位、不同开关策略的时钟下。DMXAI芯片验证

CDC不是少数特殊设计才会遇到的问题。只要不同时钟域之间存在信号交互，跨时钟数据传递就需要被认真处理。

## 5.1 CDC到底是什么

CDC是Clock Domain Crossing，指信号从一个时钟域传到另一个时钟域的过程。所谓时钟域，可以简单理解为一组由同一个clock控制的寄存器和逻辑。在同一个时钟域内，发送端和接收端共享明确的时钟关系，STA可以基于这个关系检查setup和hold是否满足。

一旦信号跨到另一个异步时钟域，情况就变了。发送端什么时候改变，接收端什么时候采样，两者之间没有固定相位关系。接收端可能刚好在信号变化附近采样，也可能在一个很不稳定的时间点采到这个信号。所以CDC的本质不是“把一根线从A模块连到B模块”，而是让一个时钟域产生的信息，被另一个时钟域以可控、可解释的方式接收。

## 5.2 为什么跨时钟数据容易出错

同一时钟域内，数据从一个寄存器传到另一个寄存器，中间组合逻辑的延迟可以通过STA检查。只要setup和hold满足，接收端就应该能在时钟边沿采到稳定数据。跨异步时钟域时，这个前提不再成立。两个clock之间没有固定相位关系，接收端采样边沿可能落在发送端信号变化的附近。如果信号变化撞上接收触发器的setup或hold窗口，触发器就可能进入亚稳态。

亚稳态并不是简单的“采到0”或“采到1”。它表示触发器输出在一小段时间内无法快速稳定到确定电平。如果这个不稳定状态继续传播到后级逻辑，就可能引发错误判断、状态机跳错、数据丢失，甚至系统死锁。这也是CDC问题麻烦的地方：它不一定每次都发生，也不一定能稳定复现。某个跨时钟路径在仿真里看起来正常，不代表它在真实硅片的所有电压、温度、频率和负载条件下都安全。

## 5.3 单bit信号通常需要同步

最常见的CDC处理，是给单bit控制信号加同步器。比如一个慢变化的enable、status或flag信号，从源时钟域进入目标时钟域时，通常会在目标时钟域用两级或多级寄存器重新采样。两级同步器的作用，不是把亚稳态“消灭”，而是给第一级触发器的亚稳态更多时间恢复，降低不稳定状态继续传到后级逻辑的概率。在工程上，它把风险降低到一个可以接受的范围。

但这个方法有明确边界。同步器降低的是亚稳态继续传播的概率，并不自动保证跨域信号的功能语义正确。即使用同步器，源端信号也需要保持足够长的时间，确保目标时钟域有机会采到。两级同步器主要适用于单bit电平信号或慢变化状态信号，并不能保证短pulse一定被捕获，也不能直接解决多bit数据一致性问题。

DMXAI芯片验证同步器不是把异步信号变成“绝对安全”，而是在目标时钟域内重新采样，并降低亚稳态继续传播的概率。CDC设计关注的是风险降低和结构正确，而不是数学意义上的零风险。

## 5.4 多bit数据为什么更危险

多bit数据跨时钟域，比单bit控制信号更容易出问题。如果一个多bit总线的每一位都各自通过同步器进入目标时钟域，接收端看到的各个位，可能来自不同时间点。结果就是，目标时钟域可能采到一个发送端从未真正产生过的组合值。

比如一个4bit计数器从`0111`跳到`1000`，理论上这是一次正常变化。但如果跨时钟采样时各bit到达目标域的时间不一致，接收端可能看到`0100`、`1101`或其他中间状态。这些值在源时钟域里可能从未真实存在过，但目标逻辑却会把它当成有效数据。所以多bit数据不能简单按bit各自同步。常见做法包括异步FIFO、握手协议，或者在协议明确保证数据稳定窗口的前提下采样；在特定场景中，也可以使用Gray Code减少多bit同时变化。Gray Code常用于异步FIFO指针等场景，因为相邻编码通常只变化1bit，但仍需要配合正确的同步结构和时序约束，并不是所有多bit跨域都适用。

## 5.5 CDC不只是两级同步器

很多人一提CDC，就想到两级同步器。但真实芯片里的CDC远不止这一种结构。

单bit电平信号可以用同步器处理；短pulse跨时钟时，可能需要pulse stretching、toggle同步或握手机制，否则目标时钟域可能根本采不到这个pulse。多bit配置寄存器跨域，通常需要保证数据稳定，并用握手信号确认接收时机。数据流跨域时，异步FIFO往往是更合适的结构。

Reset跨域通常作为RDC问题单独讨论。它和CDC类似，也需要关注异步assert、同步deassert以及不同复位域之间的交互。clock gating、低功耗域切换、配置更新、状态机跨域交互，也都可能带来CDC相关问题。

所以CDC不是一个“加两个寄存器”的局部技巧，而是一套围绕跨时钟信息传递建立起来的设计和验证方法。

## 5.6 为什么仿真不一定能发现CDC问题

普通RTL仿真通常不会真实建模触发器亚稳态。仿真里信号是0、1、X或Z，但真实触发器在setup/hold窗口被撞上时，可能经历一个模拟电路层面的不稳定过程。这意味着，testcase跑过、波形看起来正常，并不代表CDC结构就是安全的。仿真能覆盖某些功能场景，但它很难穷尽异步时钟之间所有可能的相位关系。

CDC bug经常表现为偶发问题。它可能和异步相位、频率、电压、温度、工艺和负载条件相关；更麻烦的是，加入log、改变软件节奏或插入调试逻辑后，现象还可能变化。这就是为什么CDC不能只靠普通功能仿真兜底。

## 5.7 CDC验证到底要看什么

CDC验证首先要确认芯片里有哪些clock domain，以及这些时钟之间是什么关系。同步时钟、异步时钟、派生时钟、可关断时钟，如果定义不清，后面的检查就很难可信。

接下来要识别所有跨时钟路径，并判断每条路径是否有合理的CDC结构。单bit控制信号有没有同步器，多bit数据有没有握手或FIFO，pulse会不会丢失，reset释放是否安全，组合逻辑是否可能产生glitch，这些都需要被检查。

还要特别注意reconvergence风险。多个相关信号如果分别同步到目标时钟域，再在目标域重新汇合，可能因为同步延迟不同而造成不一致判断。这类问题表面上看每条路径都有同步结构，但系统语义仍然可能出错。

CDC工具可以帮助团队发现可疑路径和结构问题，但工具结果不是最终答案。真正的CDC Signoff，还要结合设计意图、协议约束、CDC waiver和验证证据来判断。

没有问题的路径，要说清楚为什么安全；被waive的路径，要说清楚为什么可以接受。CDC waiver不是忽略问题，而是在明确设计意图、影响范围和剩余风险后，做出的工程判断。复杂跨域协议，则要能解释发送端、接收端和中间控制信号之间的时序关系。

## 5.8 CDC问题为什么硅后很难调

CDC问题如果漏到硅后，通常不会表现得很友好。它可能表现为偶发死锁、偶发丢包、状态机跑飞、启动卡住、配置偶尔不生效，或者某个高负载场景下系统突然停住。问题表面可能在软件、驱动、总线、外设或内存系统里，真正根因却可能是一个很小的跨时钟控制信号没有处理好。

Bring-up阶段如果遇到这类问题，团队往往需要在有限可观测性下反复缩小范围。它不是不能定位，但成本通常很高。所以CDC检查要尽量前移到Pre-Silicon阶段。越早把跨时钟路径识别清楚，把结构问题、协议问题和waiver风险讲清楚，硅后调试时的不确定性就越少。

## 5.9 总结

CDC是芯片中信号跨越不同时钟域时必须面对的设计和验证问题。它的风险不只是数据传不过去，而是接收端可能在不确定的时刻采样，带来亚稳态、数据不一致、pulse丢失、reset释放异常和偶发系统错误。好的CDC设计不是简单加两个寄存器，而是根据单bit控制、多bit数据、pulse、握手、FIFO、reset等不同场景选择合适的跨域结构。对验证团队来说，CDC检查也不是普通仿真能完全覆盖的内容，而是Tapeout前必须单独识别、分类、检查和解释的Signoff工作。

交流微信，请备注单位和职务

![](SoC相关知识_AI_assets/image-0022.png)

---

# 6. AXI 为什么要支持 Burst？连续传输如何提升总线访问效率

> 来源：https://mp.weixin.qq.com/s/RROuuvkPbN6-y-u-ELr6Ow
> 作者：烓围玮未
> update 2026/08/29 13 : 13


在 AXI 里，Burst 是一个很基础的机制。可真到做 DMA、NoC 或内存带宽分析时，问题往往不是 `AxLEN` 怎么编码，而是：

同样搬 256 Byte 数据，为什么通常更希望把它组织成一笔 Burst，而不是很多笔 Single-beat Transaction？

假设 Master 的 Data Bus 是 128 bit，并且每个 Beat 都使用满宽 16 Byte。搬 256 Byte 一共需要 16 个 Data Beat。

如果全部拆成 Single-beat，需要 16 笔独立 Transaction；如果组织成 16-beat Burst，只需要一笔地址事务，后面跟 16 个 Data Beat。

数据量没有变化，变化的是为了搬这些数据，系统需要处理多少次事务级控制信息。

这个差别在 AXI 接口上看起来只是少了几笔地址请求，放到共享互连和内存路径里，固定开销会继续沿着数据路径体现出来。Burst 真正有意思的地方，也正是在这里：一个很小的协议机制，最后会影响 NoC Packet、Multi-Master 调度、Memory Controller 和 DDR 效率。

![Single-beat 与 Burst：同样 Payload，不同 Address Transaction 数量](SoC相关知识_AI_assets/image-0023.png "Single-beat 与 Burst：同样 Payload，不同 Address Transaction 数量")

## 6.1 单次访问的事务开销

先看 AXI Read。

一笔 Read Transaction 在 AR Channel 上给出 Address 和 Control，数据通过 R Channel 返回。假设连续读取 16 个 Beat：

```
16 × Single-beat
→ 16 笔 AR Transaction
→ 16 个 R Data Beat

1 × 16-beat Burst
→ 1 笔 AR Transaction
→ 16 个 R Data Beat
```

Burst 并不会让 16 个 Data Beat 变成 1 个 Beat，也不会取消 R Channel 上每个 Beat 的 VALID/READY。真正减少的是 Address Transaction 的数量。

Write 侧也是一样的思路。一笔 Write Burst 包含 AW Address、多个 W Data Beat，以及整笔 Write Transaction 对应的 B Response。如果相同 Payload 被拆成很多 Single-beat Write，就会产生更多独立 AW Transaction 和对应的事务级 Write Response。

但这里不能把 Burst 简化成“少了地址周期，所以 Data Channel 就一定更连续”。

AXI 的几个 Channel 本来就是独立的，而且协议支持 Multiple Outstanding Transaction。只要 Master、Slave 和中间 Fabric 具备足够的并发能力，多笔 Single-beat Transaction 也可以流水起来。一个做得很激进的 Master，完全可能在前面几笔 Read Data 还没回来时继续往 AR Channel 塞新请求。

因此，Burst 并不是用来替代 Outstanding，也不是靠强制“地址拍和数据拍串起来”获得吞吐。

它更直接地解决的是另一件事：同样一段连续 Payload，不要每搬一个 Beat 都重新建立一笔独立的事务级描述。

从 Master 自己的实现看，这会影响 Address Request 的产生频率、Transaction Tracking 数量以及内部 Request Queue 的压力。进入 Fabric 以后，又会继续影响 Packet Header、路由信息和其他固定开销被多少 Payload 分摊。

所以 Burst 的价值可以先收成一句话：

> 用更少的事务级 Address / Control 描述承载连续 Payload，让每 Byte 数据分摊的固定控制开销更低。

## 6.2 Burst 的事务结构

AXI 是 Burst-based Protocol，一笔 Burst 由首地址、Burst Control 和多个 Data Transfer 共同描述。

常用的三个字段分别回答三个问题：

```
AxLEN
→ 一笔 Burst 有多少个 Transfer

AxSIZE
→ 每个 Transfer 有多少 Byte

AxBURST
→ 后续 Transfer 的地址怎么变化
```

AXI4 中：

```
Burst_Length = AxLEN + 1
```

所以 `AxLEN=15` 表示这笔 Transaction 包含 16 个 Transfer。

INCR Burst 最长可以达到 256 个 Transfer；FIXED 和 WRAP 最长为 16 个，其中 WRAP 只允许 2、4、8 或 16 个 Transfer。[1]

`AxSIZE` 定义的是每个 Transfer 的大小，而不是简单等于 Data Bus Width。

比如一条 128-bit AXI Data Bus：

```
Data Bus Width = 16 Byte
```

Master 完全可以发一个 4 Byte 的 Narrow Transfer。对于 Write，真正哪些 Byte Lane 有效还要结合 `WSTRB` 看。

所以性能分析里直接用：

```
Burst Length × Data Bus Width
```

计算所有 Transaction 的真实有效 Payload，并不总是成立。如果系统里存在 Narrow Transfer、非对齐访问或者大量 Partial Write，真正值得统计的是有效 Byte，而不是总线理论宽度。

![AXI Read / Write Burst 的 Channel 关系](SoC相关知识_AI_assets/image-0024.png "AXI Read / Write Burst 的 Channel 关系")

Read 和 Write 的 Channel 关系也值得单独区分。

Read Address 被接受以后，Slave 才能返回对应的 Read Data。

Write 的 AW Channel 和 W Channel 则彼此独立。Master 不应该等 `AWREADY` 以后才决定是否拉高 `WVALID`，W Data 可以早于、晚于或与 AW 同期被接受。B Response 则需要等 Write Address 已经被接受，并且最后一个 W Beat 完成握手后才能返回。[1]

画 AXI Write 流程图时，如果直接画成：

```
AW → W0 → W1 → W2 → B
```

很容易把三个独立 Channel 看成严格串行协议。

工程上更适合把它理解成：

```
AW Channel ─┐
            ├─ 完成必要条件 → B Response
W Channel ──┘
```

这个区别不只是画图习惯。做性能分析时，如果把 AW 和 W 当成必须前后串行，就很容易高估 Address Phase 带来的空拍，也会误判 Register Slice、Buffer 或 Channel Decoupling 的价值。

## 6.3 地址组织与边界

AXI 定义三种 Burst Type：

```
FIXED
INCR
WRAP
```

FIXED 的每个 Transfer 使用相同地址，适合 FIFO 这类重复访问同一地址端口的场景。

INCR 的地址按照 Transfer Size 递增，是 DMA Buffer、Frame Buffer、连续内存块最常见的方式。

假设：

```
Start Address = 0x1000
AxSIZE = 4
```

每个 Transfer 是 16 Byte，那么对齐的 INCR Burst 地址依次是：

```
0x1000
0x1010
0x1020
0x1030
...
```

WRAP 与 INCR 类似，但到达 Wrap Boundary 后会回绕，典型用途是 Cache Line Access。

![Burst Type 与 4KB Boundary](SoC相关知识_AI_assets/image-0025.png "Burst Type 与 4KB Boundary")

所有 Burst 还必须满足 4KB Boundary 规则。

比如：

```
Start Address = 0x0FF0
AxSIZE = 4
```

第一个 16 Byte Transfer 正好覆盖：

```
0x0FF0 ~ 0x0FFF
```

下一个 INCR Transfer 将从 `0x1000` 开始，因此这两个 Transfer 不能留在同一笔 Burst 中，必须在 4KB Boundary 前拆开。AXI 规范明确要求 Burst 不能跨 4KB Boundary，用来避免一笔 Burst 跨越两个 Slave 的地址区域，同时限制 Slave 需要支持的地址递增范围。[1]

这也是为什么 DMA 里一个“搬 1MB”的任务，到了 AXI 接口上往往会被切成很多笔 Burst。

真正决定下一笔 Burst Length 的通常不是一个 `MAX_BURST_LEN`：

```
Next Burst
=
min(
    Remaining Data,
    Protocol Limit,
    4KB Boundary,
    Descriptor / Line Boundary,
    Local Buffer Capability,
    Downstream Limit
)
```

对图像类 DMA 来说，还会再多一层 Line Length 和 Stride。整帧数据在业务上是一个连续任务，但每一行之间如果存在 Padding 或地址跳变，AXI 看到的就不一定是一条可以无限延长的 INCR Burst。

Burst Generator 做得好不好，很多时候就藏在这些边界里。功能仿真只要数据没搬错，未必能暴露问题；真正跑 Bandwidth 时，平均 Burst Length 被各种边界切得很碎，性能才会明显掉下来。

## 6.4 Burst 与互连开销

从 AXI Master 往下走，一笔 Transaction 通常还要经过 Interconnect 或 NoC。

很多高性能 NoC 并不是直接拿 AXI Channel 在芯片里一路传到底，而是把 AXI Transaction 转换成内部 Packet。Packet 里除了 Payload，还需要 Header、Route、Response Tracking 等信息。

这时候 Burst Length 会直接影响固定开销被多少数据分摊。

AMD Versal NoC 的公开文档给了一个很直观的例子。它的 NoC Data Path 以 16 Byte 为一个 Flit。在 256 Byte Chop Size 下：

```
16 Byte Write
→ 1 Header Flit + 1 Data Flit

256 Byte Write
→ 1 Header Flit + 16 Data Flit
```

前者相当于每 16 Byte Payload 就配一个 Header；后者 256 Byte Payload 只对应一个 Header。文档给出的示例开销分别约为 100% 和 6%。[2]

![Burst Length 与 NoC 固定 Header 开销](SoC相关知识_AI_assets/image-0026.png "Burst Length 与 NoC 固定 Header 开销")

这个数字只能用于 AMD Versal NoC 的对应配置，不能直接套到其他 SoC。

但背后的关系是通用的：

```
固定事务开销
÷
每笔 Transaction 的有效 Payload
```

Payload 太小，Header、Route、Queue Entry、Tracking 等固定成本就会显得很重。

Read 和 Write 还不能完全按同一种方式算。Packetized NoC 里，Read Request、Read Data、Write Request、Write Response 可能走不同方向，Header 和 Response 的占比也不一样。某条物理链路如果同时承载 Read/Write 混合流量，最终瓶颈甚至可能出现在和直觉不同的方向。[2]

这也是为什么高带宽 Master 通常不会只看“AXI Data Bus 有多宽”，还会关心平均每笔 Transaction 到底带了多少有效数据。

一条 256-bit、500 MHz 的 Data Bus，Raw Bandwidth 是：

```
256 / 8 × 500 MHz = 16 GB/s
```

但 16 GB/s 只说明 Data Channel 每个有效周期最多能搬多少数据。

最终能不能接近这个数字，还取决于：

```
Burst Length
Outstanding
Backpressure
Packetization
Arbitration
Buffer
Memory Latency
```

只看位宽和频率，离系统真实带宽还差好几层。

## 6.5 多 Master 下的 Burst

真实 SoC 里，Memory Path 很少只服务一个 Master。

同一个 Interconnect / NoC 后面可能同时挂着：

```
CPU
GPU / NPU
ISP
DMA
Display
Video Codec
```

这些 Master 对总线的需求并不一样。

CPU 的 Memory Traffic 往往更看重 Latency。一次 Cache Miss 如果被堵很久，影响的是当前执行路径。哪怕数据量不大，尾部延迟过高也会直接反映到软件性能上。

ISP、Display、Video Codec 更像持续流量，关注的是一定时间窗口内能不能稳定拿到 Bandwidth。它们未必要求单笔访问延迟最低，但一旦长时间被饿住，FIFO 就可能开始积压甚至溢出。

DMA 做大块 Memory Copy 时，也希望请求足够连续，减少每 Byte 的事务级开销。

GPU / NPU 则经常同时需要较大的有效 Transaction 和较高的并发度，用大量在途请求覆盖 Memory Latency。如果 Burst 不够大，固定开销偏高；如果 Outstanding 不够，Memory Latency 又盖不住。

![多 Master 下的 Burst、QoS 与 Latency](SoC相关知识_AI_assets/image-0027.png "多 Master 下的 Burst、QoS 与 Latency")

这时候 Burst Length 就不能只从单个 Master 的吞吐看。

假设一个 DMA 正在持续写大块 Buffer，同时 CPU 发来一笔延迟敏感的访问。长 Burst 对 DMA 本身很友好，但如果某一级共享资源只能在较粗的粒度上切换服务对象，CPU 的等待时间就可能被拉长。

这里不能下结论说“一个 Burst 一定霸占总线直到结束”。

AXI 并没有规定整个 SoC 必须以原始 Burst 为最小仲裁单位。Interconnect / NoC 可以有自己的 Packetization、Arbitration 和 QoS 机制。AXI4 甚至允许长度大于 16 的 INCR Transaction 被转换成多个较短 Burst，规范明确提到这样做可能用于降低长 Burst 对 QoS Guarantee 的影响。[1]

所以 Multi-Master 场景真正要看的不是某一个 Master 的 `AxLEN`，而是：

```
Transaction Size
Arbitration Granularity
QoS Policy
Buffer Occupancy
Backpressure
Latency Target
```

这些东西组合起来以后，才决定某个 Burst Length 对整个系统是好还是坏。

## 6.6 AXI Burst 与 DDR

一笔 AXI Burst 从 Master 发出去，并不会原样变成一笔 DRAM Burst。

中间通常还有：

```
AXI Master
   ↓
Interconnect / NoC
   ↓
Bridge / Width Conversion
   ↓
Memory Controller
   ↓
DRAM
```

Fabric 可以拆分、转换或 Packetize Transaction；到了 Memory Controller，还要继续处理 Address Mapping、Queue、Bank/Row 状态、ACT/PRE、READ/WRITE、Refresh 和各种 Timing Constraint。

![AXI Burst 到 DRAM：不是一一映射](SoC相关知识_AI_assets/image-0028.png "AXI Burst 到 DRAM：不是一一映射")

所以：

```
AXI Burst
≠
DRAM Burst
```

也不能从 `AWLEN=15` 直接推导“DRAM 一定连续执行 16 个对应操作”。

连续 AXI Address 仍然很有价值，因为连续、成块的 Memory Traffic 通常能给 Memory Controller 更大的调度空间。但它是否命中同一 Row、是否落在不同 Bank、是否做 Channel Interleave，都取决于具体地址映射和 Controller 策略。

有些系统会有意把连续系统地址交错到多个 Bank 或 Channel，以增加并行度；有些访问模式则可能连续地打在一个已经打开的 Row 上。两种情况都可能高效，但背后的原因完全不同。

所以“DDR 喜欢长 Burst”这种说法如果不加边界，很容易把两层协议混在一起。

更准确的说法是：

> 连续、成块的 Memory Traffic 通常更容易被 Memory Controller 组织成高效率访问，而 AXI Burst 是形成这种 Traffic 的重要手段之一。

Burst Length 也不是越大越好。

AMD 在 Zynq-7000 DDR Controller 的一组公开测试中，4 个 HP/AFI Master 做 Sequential Read/Write 时，AXI Burst Length 为 4、8、16 得到的 DDR Efficiency 都是 87%。文档同时指出，中等长度 Burst 对 Latency-sensitive 环境可能更合适，因为更长 Burst 会增加高优先级 Master 的 Latency。[3]

这组数据没有证明“4 Beat 永远够用”，也没有证明“16 Beat 没意义”。它真正说明的是：AXI Burst Length 与 DDR Efficiency 之间不存在一个脱离系统条件的单调关系。

把 `AxLEN` 拉长，只是改变了 AXI 侧 Transaction 的组织方式。

最终系统是否更快，还要看 Memory Controller 和整个共享数据路径有没有真正从中获益。

## 6.7 Burst 长度与并发访问

Burst Length 解决的是：

```
一笔 Transaction 带多少个 Data Beat
```

Outstanding 解决的是：

```
同时允许多少笔 Transaction 在路上
```

这是两个不同维度。

![Burst Length 与 Outstanding](SoC相关知识_AI_assets/image-0029.png "Burst Length 与 Outstanding")

只有长 Burst，没有足够 Outstanding，长 Memory Latency 仍然可能让 Request Pipeline 断掉。

举个简单的方向性例子。假设一个 Master 每次只允许 2 笔 Read Outstanding，而从 Request 发出到第一批 Response 回来需要很长时间，那么即使每笔 Burst 本身很大，前两笔 Request 发完之后仍然可能因为 Outstanding 用尽而停下来。

反过来，Outstanding 很深，但每笔 Transaction 都很小，又可能让 Fabric 固定开销和 Transaction Tracking 压力变大。

AMD Versal NoC 的性能文档也直接给出了 Latency、Throughput 和 Outstanding Transaction 之间的关系：如果 Slave Latency 超过 Master 能维持的 Outstanding 数量，Master 会碰到 Outstanding 上限，无法继续持续发 Request，Pipeline 出现 Gap，最终 Bandwidth 下降。[4]

长 Burst 还有另一个协议约束：AXI 不支持 Burst Early Termination。

一笔 Burst 一旦建立，就必须把规定数量的 Transfer 完整走完。Write 即使后面的 Byte 不想真正写入，也只能通过 `WSTRB` 关闭有效 Byte，剩余 Transfer 仍然要完成；Read 可以丢弃不需要的数据，但 Transaction 不能提前结束。[1]

这对 Master 的 Buffer 设计也有影响。

如果 Write Master 已经发出一个很长的 AW Burst，但内部 FIFO 后续供数跟不上，W Channel 就会不断出现 Bubble。`AxLEN` 看起来很大，数据却并不连续。Read 侧也是一样，如果接收 FIFO 太浅，`RREADY` 经常拉低，长 Burst 反而会把 Backpressure 更长时间地留在链路上。

所以高带宽 Master 真正需要的是一组匹配的参数：

```
Burst Length
+
Outstanding Depth
+
Internal Buffer
+
Backpressure Capability
+
Fabric / NoC
+
Memory Controller
```

单独把任何一个参数拉满，都不能保证性能变好。

## 6.8 工程设计与性能分析

真正做 DMA、ISP、GPU、NPU 这类 Master 时，我更习惯把 Burst 问题分三层看。

第一层先确认协议正确。

```
AxLEN / AxSIZE / AxBURST
4KB Boundary
RLAST / WLAST
WSTRB
VALID / READY
Write Response
```

这些条件有问题，后面不用谈性能。

第二层看 Master 实际生成了什么 Traffic。

比如一个 Frame DMA 从软件上看是在“连续写一帧图像”，但 AXI 侧真正发出的 Transaction 还会受到：

```
Line Stride
Address Alignment
4KB Boundary
Descriptor Boundary
FIFO Depth
MAX_BURST_LEN
```

影响。

所以我更愿意看真实 Traffic，而不是只看寄存器配置：

```
Burst Length Distribution
Average Bytes / Transaction
R/W Data Channel Utilization
AR/AW Stall Cycles
R/W Stall Cycles
Outstanding Occupancy
```

这些指标最好一起看。

例如 Burst Length Distribution 很短，但 AR Channel 基本不 Stall，说明问题更可能在 Master 自己没有把连续 Request 聚合起来；如果 Burst 已经足够长，但 W Channel 频繁断流，就去查 FIFO 和上游供数；如果 Master 侧很顺，NoC 入口却长时间 Backpressure，再去看共享带宽、QoS 和下游拥塞。

如果配置的是 16-beat Burst，但真实流量大部分只有 2～4 Beat，优先应该回头看 Request Aggregation、Boundary Split 和 Buffer，而不是直接把问题甩给 DDR。

第三层再看整条系统路径。

```
Master
→ Interconnect / NoC
→ Bridge
→ Memory Controller
→ DRAM
```

Master 侧 Burst 很规整，但 NoC 入口频繁 Backpressure，就继续看 Fabric 的带宽分配、QoS、Buffer 和拥塞。

AXI 侧很顺，但 DDR Efficiency 仍然低，就继续查 Address Mapping、读写切换、Bank/Row 状态和 Memory Controller Scheduling。

如果 SoC 有 Performance Counter，最好把 Master、NoC、Memory Controller 三层数据分开看。这样才能回答三个不同的问题：Master 有没有产生合适的 Traffic，NoC 有没有把这些 Traffic 高效送过去，Memory Controller 有没有把最终请求调度好。

`AWLEN=15` 能确认的是，这笔 AXI Write Transaction 包含 16 个 W Transfer。

它确认不了整条 Memory Path 已经高效。

这也是 Burst 真正值得研究的地方。单看 `AxLEN` 只是一个很小的协议字段，顺着它往系统里走，却会一路碰到 Transaction Overhead、NoC Packetization、Multi-Master QoS、Outstanding、Memory Controller 和 DDR。

很多 SoC 性能问题，最后都不是某一个参数填错了，而是上下游对“什么样的 Traffic 才高效”没有真正对上。

**技术很重要，技术背后的思想更重要！**

芯片设计中的很多问题，单看一个模块并不复杂，但放进完整系统后才会真正体现难度。

如果这篇文章对你的工作或学习有帮助，欢迎点赞、在看，也欢迎关注 x\_chip，后续一起讨论更多 SoC 架构与芯片设计实践。

---

## 6.9 参考资料

[1] Arm, *AMBA AXI and ACE Protocol Specification*, ARM IHI 0022H，A1.2、A3.2、A3.4。
https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/IHI0022H\_amba\_axi\_protocol\_spec.pdf[1]

[2] AMD, *Versal Adaptive SoC Programmable Network on Chip and Integrated Memory Controller Product Guide (PG313)*，Packetization Overhead / Read and Write Bandwidth。
https://docs.amd.com/r/en-US/pg313-network-on-chip/Packetization-Overhead[2]
https://docs.amd.com/r/en-US/pg313-network-on-chip/Read-and-Write-Bandwidth[3]

[3] AMD, *Zynq-7000 SoC Technical Reference Manual (UG585)*，DDR Efficiency。
https://docs.amd.com/r/en-US/ug585-zynq-7000-SoC-TRM/DDR-Efficiency[4]

[4] AMD, *Versal Adaptive SoC Programmable Network on Chip and Integrated Memory Controller Product Guide (PG313)*，Throughput, Latency, and Outstanding Transactions。
https://docs.amd.com/r/en-US/pg313-network-on-chip/Throughput-Latency-and-Outstanding-Transactions[5]

---

**转载授权：欢迎全文转载，无需授权；请保留作者「烓围玮未」及来源「微信公众号：芯片设计进阶之路（x\_chip）」，不得冒充原创或歪曲原意。**

### 6.9.1 引用链接

[1]https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/IHI0022H\_amba\_axi\_protocol\_spec.pdf: *https://developer.arm.com/-/media/Arm%2520Developer%2520Community/PDF/IHI0022H\_amba\_axi\_protocol\_spec.pdf*

[2]*https://docs.amd.com/r/en-US/pg313-network-on-chip/Packetization-Overhead*

[3]*https://docs.amd.com/r/en-US/pg313-network-on-chip/Read-and-Write-Bandwidth*

[4]*https://docs.amd.com/r/en-US/ug585-zynq-7000-SoC-TRM/DDR-Efficiency*

[5]*https://docs.amd.com/r/en-US/pg313-network-on-chip/Throughput-Latency-and-Outstanding-Transactions*

---

# 7. 【芯片设计】梳理一下带宽计算公式和影响因素

> 来源：https://mp.weixin.qq.com/s/yJogayiFJkTB2jT-iVK7iA
> 作者：尼德兰的喵
> update 2026/08/29 13 : 48

我将用最简单最直白最不绕弯子的方式来梳理一下如何计算系统的带宽哈哈哈，这块早就想总结一下了正好最近频繁的在解释好几次，不如落在文字上，先来梳理下计算带宽的几个关键信息。

说来的确是和系统性能斗争了很多年了哈，刚一工作时每天就得面对带宽、突发、抖动、拥塞等等等等，脑袋一天比一天大。以前的文章里还提到过，那时候面对的第一个困难就是，我转不过来频率和周期的对应关系，就比如别人轻轻松松记住的GHz对应ns这类的我就是记不住。对此我也想了很多办法，最开始是在桌面白板上直接写对应关系，这样子的：

```
1TGHz = 1T/s = 1Tps，10^12对应1ps
1GHz = 1G/s = 1Gps，10^9对应1ns1MHz = 1M/s = 1Mps，10^6对应1μs
```

但这样还是得计算加转换，弱项大集合，所以后面进步了一下搞个脚本哎展示：

![](SoC相关知识_AI_assets/image-0030.jpg)

![](SoC相关知识_AI_assets/image-0031.jpg)

但是没有用因为写了之后压根就想不起来脚本名字，那没办法继续进步一下，所以就有了第一次封的GUI：

![](SoC相关知识_AI_assets/image-0032.jpg)

那不得不承认我的审美还是比较堪忧的，于是多年之后又封装了第二次：

![](SoC相关知识_AI_assets/image-0033.jpg)

真的这次看着就好多了，至少看起来挺唬人的。以上这些在前文其实都聊过，属于复述了一下（好吧在公众号还没发过，回头发，请见阅读原文）。

复述的目的除了水一水字数外，还是主要强调下如果想快速的估算性能带宽什么的，那么时钟频率和周期的单位对应关系最好还是记得熟一些。而我在折腾了这么多次之后，可以说已经是肌肉记忆了，背的滚瓜烂熟。

| 频率单位 | 换算为赫兹 (Hz) | 周期单位 | 周期时间 (秒) |
| --- | --- | --- | --- |
| 1 PHz (拍赫兹) | 10^15 Hz | 1 fs (飞秒) | 10^-15 s |
| 1 THz (太赫兹) | 10^12 Hz | 1 ps (皮秒) | 10^-12 s |
| 1 GHz (吉赫兹) | 10^9 Hz | 1 ns (纳秒) | 10^-9 s |
| 1 MHz (兆赫兹) | 10^6 Hz | 1 μs (微秒) | 10^-6 s |
| 1 kHz (千赫兹) | 10^3 Hz | 1 ms (毫秒) | 10^-3 s |
| 1 Hz (赫兹) | 1Hz | 1 s (秒) | 1 s |

在熟练对应频率和周期后，下一个可以让计算起各种带宽如鱼得水的关键就是，对于Hz这个单位的理解。之前我就一直理解的不到位，觉得Hz就是Hz嘛越大时钟越快，但Hz实际上是1/秒（这里仿佛说了一句废话，大家都知道）。关键点是，Hz = 1/s = PS，GHz = G/s = GPS，理解到这一点后我突然就豁然开朗了：那32Gbps是什么，不就是32bit\*1GHz嘛；32GBps不就是32Byte\*1GHz嘛，诸如此类。

- Gbps（千兆比特每秒），是衡量交换机总数据交换能力的单位，也称为交换带宽，代表每秒传输10亿比特数据的速率。基于IEEE 802.3以太网标准扩展，该单位主要应用于千兆位以太网，其传输速度为1Gbps，核心功能是衡量交换机背板带宽，数值越高表明数据处理能力越强

只要想通了Hz就是ps or PS，那很多东西就一通百通了，比如各种带PS的性能衡量指标：

- TOPS (Tera Operations Per Second)，即每秒万亿次运算。这个指标在 AI 芯片（如 NPU、TPU）和自动驾驶计算平台中非常流行，它通常默认指代整数运算（如 INT8）
- FLOPS (Floating Point Operations Per Second)，每秒执行的浮点运算次数。这是衡量超级计算机或AI芯片计算能力的黄金标准
- IPS (Instructions Per Second)，每秒执行的指令数量。这是一个更底层的指标，与具体的CPU架构强相关。常用MIPS (Million IPS)，即每秒百万条指令
- DMIPS (Dhrystone Million Instructions Per Second)：基于 Dhrystone 基准测试程序得出的每秒百万条指令数。Dhrystone 是一个专门用于测试处理器整数运算和字符串处理能力的合成基准程序，其结果比单纯的 MIPS 更具可比性

这些指标里的PS其实都可以粗略的映射到时钟频率Hz上来，所以知道了一款芯片的主频那以上这些指标的数量级大概也就估出来了。这个地方想通后，只需要补充对应待计算性能的具体信息就行了，比如算带宽那得知道总线位宽是多少，通过Byte和Hz组成GB/s的带宽单位；如果计算浮点运算能力，那就得知道每拍能处理多少浮点数，得到FLOPS。我们今天只计算带宽，所以下一个关键信息自然就是总线位宽DW了，这个就不多说。

有频率f和位宽dw的话，就能计算一个系统的理论极限性能，毕竟你内部计算的再快数据供应不上也不行，所以我们得到这个公式（假设频率为2GHz，读写总线位宽分别为32Byte）：

```
系统极限带宽max_perf = DW * f = 32B * 2GHz = 64GB/s
```

这也就是之前那个gui计算的另外一个值：

![](SoC相关知识_AI_assets/image-0034.jpg)

这511.9999999过于经典，机器专用防人码。当然这里算的是系统的理论极限带宽，如何达到这个带宽呢？条件自然就是拍拍有数据返回（或者写出）。那么我们一个子系统，面对的是外面noc+ddr组成的soc总线，系统是否可以拍拍给我们提供数据呢？

![](SoC相关知识_AI_assets/image-0035.jpg)

要判断这一点，就需要知道另外两个关键的指标：通路延迟soc\_latency和子系统突发能力。通路延迟好理解，指从一个子系统发起一个数据请求，到它开始接收到响应数据之间的时间间隔。这个指标通常由物理传输延迟、协议与逻辑延迟和目标设备响应延迟（主要是DDR读写延迟）组成，对于子系统设计而言，这是一个外部常量，我们能做的就是“求求了，延迟能不能再降一降！”而子系统突发能力呢指的是一次数据传输事务中，能够连续传输的数据量，或者理解为能够连续发出的未完成请求对应的数据量/拍数。它决定了通道的利用率，是弥补高延迟、提升实际带宽的关键，主要由两个参数确定：

- 突发长度 Burst Length(bl)
- 最大未完成事务数Oustanding(ostd)

关于这一点，之前的文章也详细的聊过了，不详细的说了：

[如何计算系统的outstanding 和 burst length？](https://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247484775&idx=1&sn=5e40362bf14bba8a101ddf663a867db4&scene=21#wechat_redirect)

那么有了ostd和bl，我们就能计算子系统最大突发的能力以及能抗住多大的外部延迟：

```
突发能力max_burst = ostd * bl
覆盖外部延迟cover_latency = max_burst/f = ostd * bl / f
```

覆盖延迟能力单位肯定时ns、ps什么的，所以显然需要把频率作为除数放上去，这样好记。有了外部延迟以及覆盖外部延迟的数值之后，就能判断总线接口是否能够拍拍打满了。

```
if(cover_latency > soc_latency) 可以打满
else 不行
```

可以打满的情况放一边，关注更普遍的不能打满的情况，当接口不能拍拍打满时就必须考虑占空比的事了，即有多少时间接口上是有数据的。

```
duty_time = cover_latency / soc_latency
```

很显然，接口上真正能支持的最大带宽就是理论极限带宽\*数据有效占空比：

```
limit_max_perf
= duty_time * max_perf= (cover_latency / soc_latency) * dw * f= ostd * bl * period * dw * f / soc_latency= ostd * bl * dw / soc_latency
```

ostd \* bl \* dw是子系统突发的总数据量，单位是Byte；soc\_latency是外部的数据延迟，单位是s，所以整体的单位就是B/s，非常的合理了。而且通过观察计算结果可以看出，如果性能本身打不满时，提频是没有意义的，只有在外部数据供应能跟上时，子系统提频才对性能有意义。

那我们实际算一个：

```
dw = 32Byte, f0 = f1 = 2GHz, ostd = 32, bl = 8 , soc_latency = 500ns
max_perf = dw * f0 = 32GB/slimit_max_perf = ostd * bl * dw / soc_latency = 32 * 8 * 32 / 500 = 16.384GB/s因为limit_max_perf更小，所以真实总线带宽为16.384GB/s
```

换一个更复杂的场景，xpu 128B位宽@4GHz ostd=64 burst\_len=16，SOC 512B位宽@2GHz delay = 400ns，xpu和soc之间有中间有异步fifo和位宽转换（环路可按6cyc\_s+6cyc\_t延迟计算），请估算真实带宽。

![](SoC相关知识_AI_assets/image-0036.jpg)

对于这类比较复杂的场景我一向是避免从全局去计算的，很容易把自己绕进去，因此会拆分出几个节点，比如这个场景下就分节点1（system-afifo）和节点2（afifo-SoC）来看。先计算节点1的三个指标：最大带宽，覆盖延迟和外部延迟。

```
p1_max_perf = dw * f1 = 512B * 2GHz = 1024GB/s
p1_cover_latency = ostd * bl / f1 = 64 * 16 / 2 = 256nsp1_soc_latency = soc_latency + trans_latency = 400 + 6/4GHz + 6/2GHz = 404.5ns
```

因为外部延迟大于覆盖延迟，所以p1的能提供实际最大性能为：

```
p1_limit_perf = p1_max_perf * p1_cover_latency / p1_soc_latency = 512 * 256 / 404.5 = 324.035GB/s
```

计算得到节点1的实际最大带宽后，再计算一下节点2。节点2这里的三个指标分别是：

```
p2_max_perf = dw * f2 = 512B * 2GHz = 1024GB/s
p2_cover_latency = ostd * bl / f2 = 64 * 4 / 2 = 128ns //128转512, bl折算为4p2_soc_latency = soc_latency = 400ns
```

因为外部延迟大于覆盖延迟，所以p2的能提供实际最大性能为：

```
p2_limit_perf = p2_max_perf * p2_cover_latency / p2_soc_latency = 1024 * 128 / 400 = 327.68GB/s
```

那么显然这个子系统的最大总线带宽是324.035GB/s。上面这样算还是太绕了，可以进一步简化：

第一步，判断瓶颈位置：首先比较两个节点的理论峰值带宽。

- XPU端理论带宽：128B \* 4GHz = 512 GB/s
- SOC端理论带宽：512B \* 2GHz = 1024 GB/s

结论：SOC端的理论带宽大于XPU端。因此，整个系统的理论瓶颈在XPU端。这意味着，如果XPU端能跑满512 GB/s，SOC端是能跟上的。那么，XPU端能跑满吗？

第二步，计算瓶颈点的实际带宽（节点1）。

- XPU发起请求的覆盖延迟能力：(64 \* 16) / 4GHz = 256ns
- XPU面临的总外部延迟：400ns (SoC) + 1.5ns (XPU->FIFO) + 3ns (FIFO->SoC) = 404.5ns

由于 256ns < 404.5ns，XPU端无法完全掩盖延迟，其实际带宽会被打折扣。

XPU端实际能提供的最大带宽：(256ns / 404.5ns) \* 512 GB/s ≈ 324 GB/s

第三步，分析最终系统性能。

既然XPU端是瓶颈，且其实际最大输出为 324 GB/s，而SOC端的理论带宽（1024 GB/s）远大于此，可以轻松跟上。因此，整个系统的实际最大带宽就是 324 GB/s。

好了，大概写这么多，最后让千问总结一下主干吧。

![](SoC相关知识_AI_assets/image-0037.jpg)

![](SoC相关知识_AI_assets/image-0038.png)

**系列文章入口**

|  |
| --- |
| [【芯片设计】SoC 101（一）：绪论](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247487169&idx=1&sn=ee364b18f2e474bca64202a4a8b0cd0f&chksm=9740062ca0378f3ab8fe99e8eb245386cc74b62679742baf8ce951b84d793b576003dcf738e6&scene=21#wechat_redirect) |
| [【芯片设计】FIFO漫谈（零）从无处不在的FIFO开始说起](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247486852&idx=1&sn=a53c95188e74ba2ec6bb2dd39b510e12&chksm=97400569a0378c7fb56d572e479bc1d87bb368082c232bc100fe721a3d5ec33d2ff950e3c736&scene=21#wechat_redirect) |
| [【芯片设计】计算机体系结构（一）虚拟内存](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247486555&idx=1&sn=aac850d8953a8ebe11186fb1a9133c9e&chksm=974004b6a0378da0ceceeb2dab19522a8dbe66a2af041353502a22879034b505ce8b4db51168&scene=21#wechat_redirect) |
| [【芯片设计】深入理解AMBA总线（零）绪论](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247485988&idx=1&sn=968a8ecc218e1fca016b358fdd2813c0&chksm=974002c9a0378bdf693e6add1881fee0ed47ba4c16354d325fd3f164a32306cafdacc12041df&scene=21#wechat_redirect) |
| [【芯片设计】握手协议的介绍与时序说明](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247485353&idx=1&sn=602ccf45b2fa3c2bc9a1254dc9d10842&chksm=97400f44a03786520bf3371214511d277168f0ec0863b90308b6ce2c8ece2e2321ebb8599f9b&scene=21#wechat_redirect) |
| [【芯片设计】复位那些小事 —— 复位消抖](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247485023&idx=1&sn=8ac6641396fda2e257258127bd299ce7&chksm=97400eb2a03787a44f1994c4b262cbf506432086e915aec38a3f81611a3a384d1b7e6323137b&scene=21#wechat_redirect) |
| [【芯片设计】快速入门数字芯片设计（一）Introduction](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247488312&idx=1&sn=fd8df508a270483d02e69856213934c7&chksm=97401bd5a03792c369757c1f23c746025aa1d8e7b55e063a7320afcf0eb8d9ce51cb9e54de98&scene=21#wechat_redirect) |
| [【芯片验证】UVM源码计划（零）下定决心读源码前的自测环节](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247488834&idx=1&sn=c1d11c01cbe55297f12518a203ccdb2b&chksm=97401dafa03794b9a494042723b428084a5f06432dad28c02482061d862256ef664d22976319&scene=21#wechat_redirect) |
| [【芯片设计】异步电路碎碎念（一） 到底什么是异步电路](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247488891&idx=1&sn=d089bd3c8a90c72ddd4e3a28bbf16594&chksm=97401d96a0379480eb5d363beb8cd1f1f7fe0f8c2c9286660936a058b4e97da9200d8f252585&scene=21#wechat_redirect) |
| [【芯片设计】从RTL到GDS（一）：Introduction](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247488894&idx=1&sn=478e51eb151fd398ff2bd8c2d6002d3e&chksm=97401d93a037948580602637236714bff48299a3422bede152a38b7f1f10fc1204bec84a0e98&scene=21#wechat_redirect) |
| [【芯片设计】系统中的可维可测状态记录寄存器设计](https://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247491368&idx=1&sn=7ac7ac21c1855c421fee407184164ae0&scene=21#wechat_redirect) |
| [【芯片设计】偶遇编码建议（一）为什么RTL中避免使用task](https://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247491687&idx=1&sn=ce82a22865b66dcab75ab538a3eaa755&scene=21#wechat_redirect)[‍](https://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247491687&idx=1&sn=ce82a22865b66dcab75ab538a3eaa755&scene=21#wechat_redirect) |
| [【systemC的学习日常】安装systemC库并运行第一个demo](https://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247491898&idx=1&sn=f5fdd39f566e504eadd9b4bf3c7a85c4&scene=21#wechat_redirect) |

**其他文章链接**

|  |
| --- |
| [【芯片验证】sva\_assertion: 15道助力飞升的断言练习](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247485304&idx=1&sn=bb68e3aa3897f12029a0376f558faf83&chksm=97400f95a0378683a7c9fa01f87ee8b4f97dfaa097b1176ac50f946459671bacf7baf985c0fc&scene=21#wechat_redirect) |
| [【芯片验证】可能是RTL定向验证的巅峰之作](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247484940&idx=1&sn=55ae277e60dccb60b20f67fd00b60a6c&chksm=97400ee1a03787f7955cac9e9268d7c5cd750fa74a0b634643811b6cbbe39f207b3c99101c34&scene=21#wechat_redirect) |
| [【芯片验证】RTL仿真中X态行为的传播 —— 从xprop说起](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247484876&idx=1&sn=10d5f9a44768a70f00367e5b4fcb6cdb&chksm=97400d21a0378437a5a48db6829b433ee0fadf5c5788dc5b949701d3628d55b8dc3b3c2b781a&scene=21#wechat_redirect) |
| [【芯片验证】年轻人的第一个systemVerilog验证环境全工程与解析](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247487134&idx=1&sn=402f2f24e2f1897f59abe099f215807e&chksm=97400673a0378f653b8573d189cec2112b4390981cbe1178de92e80ac1427c73aee13d82e4d7&scene=21#wechat_redirect) |

|  |
| --- |
| [【芯片设计】verilog中有符号数和无符号数的本质探究](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247485007&idx=1&sn=4019dd90b9665d4237ca4a4218139a70&chksm=97400ea2a03787b4bfccf885b31dfa014df2059b0010b8c2bfc71c886ef901f8bd36247d3e0e&scene=21#wechat_redirect) |
| [【芯片设计】论RTL中always语法的消失术](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247484900&idx=1&sn=0786012d5eaad91ee097787bb847261b&chksm=97400d09a037841f6f80ce341f0a9cab3047b0936f4f0c9ad900a46c0412acd056d702aa2819&scene=21#wechat_redirect) |
| [【芯片设计】代码即注释，注释即代码](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247484906&idx=1&sn=cab1a7294096b5842ea5d2b27acf13fa&chksm=97400d07a03784113124a3dff39e22ff267dc32e96c43ff4b076b07c99153c2ceb0542c2d1ce&scene=21#wechat_redirect) |
| [【芯片设计】700行代码的risc处理器你确实不能要求太多了](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247485185&idx=1&sn=6b9b44c455d27b24b5c12aba5798a381&chksm=97400feca03786fa08783059d4709b67cba02f733a5f42d993861536226a57459d9aa16c15d4&scene=21#wechat_redirect) |

|  |
| --- |
| [入职芯片开发部门后，每天摸鱼之外的时间我们要做些什么呢](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247484555&idx=1&sn=02dd18383113f3144f86b1a7603fadce&chksm=97400c66a037857067972999b4e13b88e5c4d6b3fb599f3bf05a24ed47758bfdf0dde10914c2&scene=21#wechat_redirect) |
| [如何计算系统的outstanding 和 burst length？](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247484775&idx=1&sn=5e40362bf14bba8a101ddf663a867db4&chksm=97400d8aa037849c5b81412607578fcb2024e7e0136b20c55fa7716d9ca9eeb3daa2f1e83be1&scene=21#wechat_redirect) |
| [芯片搬砖日常·逼死强迫症的关键词不对齐事件](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247486838&idx=1&sn=bab3ea9407974acd2568446c028844c2&chksm=9740059ba0378c8d56abe4fa0be0cb050df804455ea287ae6d4688b44dcaa0023ef003aec442&scene=21#wechat_redirect) |
| [熟人社会里，一群没有社会价值的局外人](http://mp.weixin.qq.com/s?__biz=MzIxMjc1NDgxOA==&mid=2247486809&idx=1&sn=8cae86ad8adf265b33e6c93e17fe5485&chksm=974005b4a0378ca22d32ee2a3ba9551dcb0624e0253f0395d961327254f0333c11f5a0525203&scene=21#wechat_redirect) |

---

# 8. 时序例外：false_path / multicycle_path / max_delay

> 来源：https://mp.weixin.qq.com/s/U6Q7z-y2TQ9BTxD9_fjYEw
> 作者：lookoutwl
> update 2026/08/29 13 : 48

## 8.1 从一个问题开始

上两篇我们写了基本时钟约束、IO 约束——给了工具足够的路径信息。但有一个问题没解决：**不是所有路径都需要做 setup/hold 检查。**

有些路径天生就不该被检查——比如异步时钟域之间的路径、芯片刚上电时的复位信号。有些路径确实需要检查，但不是每个周期——比如 SPI 的数据路径，数据可能在 2~3 个时钟周期后才稳定。

这就是"时序例外（Timing Exception）"要解决的问题。**学懂了时序例外，你的 SDC 才真正属于这个设计，而不是一个模板复制品。**

---

## 8.2 时序例外的全景

三种时序例外，对应三类场景：

![](SoC相关知识_AI_assets/image-0039.png)

```
╔══════════════════╦══════════════════╦══════════════════════╗
║   false_path     ║  multicycle_path ║   set_max/min_delay ║╠══════════════════╬══════════════════╬══════════════════════╣║ 不检查时序        ║ 放宽检查周期      ║ 自定义绝对延迟上限    ║║  → 异步跨域路径   ║  → 慢速逻辑路径   ║  → 异步组合信号      ║║  → 测试模式路径   ║  → 同步使能路径   ║  → IO 接口组合路径   ║║  → 复位路径      ║  → 特定计算路径   ║  → 跨时钟握手信号    ║╚══════════════════╩══════════════════╩══════════════════════╝
```

---

## 8.3 false\_path：不存在的路径

### 8.3.1 什么时候用

**打个比方：** 一条路从 A 到 B，但中间有扇永远锁着的门——你永远不会走这条路。那就别浪费时间在这条路上设交警查超速了。

**具体场景：**

| 场景 | 说明 | 典型命令 |
| --- | --- | --- |
| **异步时钟域** | 两个无关联时钟之间的所有路径 | `set_false_path -from [get_clocks CLK_A] -to [get_clocks CLK_B]` |
| **复位路径** | 所有寄存器异步置位/清零端（不限制源端，适用于多级复位树） | `set_false_path -to [all_registers -async]` |
| **测试模式** | scan\_enable / test\_mode 在功能模式下的路径 | `set_false_path -through [get_pins .../test_mode]` |
| **DFT 隔离** | scan 链在 func 模式下不活动的路径 | `set_false_path -from [all_registers -scan]` |
| **DC 耦合路径** | 仿真用但综合不需要的逻辑 | `set_false_path -through [get_nets dc_bias_sim]` |

### 8.3.2 异步时钟域的 false\_path 写法

最常见的场景——两个异步时钟域之间的所有寄存器到寄存器的路径：

```
# ⚠️ 错误写法：只考虑了一个方向
set_false_path -from [get_clocks clk_spi] -to [get_clocks clk_sys]# ✅ 正确写法：两个方向都要设（或者用 clock groups）set_clock_groups -asynchronous \  -group [get_clocks clk_spi] \  -group [get_clocks clk_sys]# 等效于：set_false_path -from [get_clocks clk_spi] -to [get_clocks clk_sys]set_false_path -from [get_clocks clk_sys] -to [get_clocks clk_spi]
```

**注意：**`set_clock_groups -asynchronous` 是双向的，而 `set_false_path` 是单向的。用 clock groups 更简洁不易遗漏。

### 8.3.3 常见错误

![](SoC相关知识_AI_assets/image-0040.png)

```
# ✗ 错误：对复位端口设 from → 只覆盖了从该端口出发的路径,
#   如果复位树有多级内部节点（如 por_b → sftRst → regRst），#   中间节点的复位路径不会被覆盖set_false_path -from [get_ports rst_n] -to [all_registers -async]# → 这只覆盖了 rst_n 直连的路径，漏掉了复位树内部的异步路径# ✅ 正确：不限制源端，对所有寄存器的异步端设 false_pathset_false_path -to [all_registers -async]# → 无论复位源来自顶层端口还是内部复位树节点，全部覆盖
```

---

## 8.4 multicycle\_path：多周期路径

### 8.4.1 核心概念

**打个比方：** 一辆快递车每天发一班，但有的包裹需要 3 天才能到——你查快递状态时在第 3 天查才是合理的，第 2 天查肯定显示"未到达"引发误报。multicycle\_path 就是告诉工具："这条路径的包裹要 3 个时钟周期才能到，别在 1 个周期后催。"

**默认情况：** 没写 multicycle\_path 时，工具假设**每个启动沿（launch）都在下一个捕获沿（capture）完成检查**。如果数据实际需要 2 个或更多周期，工具会报假违例。

### 8.4.2 基础语法

```
# 3-cycle setup mulicyle path
set_multicycle_path 3 -setup -from [get_pins reg_a/CK] -to [get_pins reg_b/D]# 配套的 hold multicycle（重要！容易忘）set_multicycle_path 2 -hold -from [get_pins reg_a/CK] -to [get_pins reg_b/D]
```

![](SoC相关知识_AI_assets/image-0041.png)

### 8.4.3 hold 的"减一"规则

**这是 multicycle 最让人困惑的细节。** 看公式：

```
setup check 的周期偏移 = M - 1
hold check 的周期偏移  = N - 1其中 M = setup multicycle 值    N = hold multicycle 值
```

规则：**hold multicycle 一般比 setup 少 1**。原因：

```
默认（M=1, N=1）:
  setup check: launch 沿的下一个沿（偏移=0=1-1）  hold check:  launch 沿的同一个沿（偏移=0=1-1）3-cycle setup（M=3）:  setup check: launch 沿之后的第 2 个沿（偏移=2=3-1）  hold check: 默认情况下会在同一个沿检查 → 太严格，实际上数据要在第 3 个沿才被捕获为什么 hold 要减 1:  如果 setup 在第 3 个沿检查，hold 最早应该在 launch 沿之后的第 1 个沿检查  （因为数据必须保持到第 3 个沿，但第 0 个沿之后数据就变了）  所以 hold multicycle = setup - 1 = 2
```

**一句话记住：****写 M-cycle setup，一定要配套写 (M-1)-cycle hold。** 忘了 hold 是 multicycle 最常见的 bug。

**打个比方：** 你约了朋友 3 天后见面（3-cycle setup），那"保持通信畅通"的时间应该是到第 1 天？还是到第 3 天？答案是到第 1 天之后就解除保持要求了——因为真正的检查在第 3 天，你需要在第 2 天之后才能改变计划。hold 的 (M-1) 就是这个道理。

### 8.4.4 典型应用场景

```
# 1. 使能控制的寄存器路径（数据每 N 个周期才更新一次）
# 数据路径经过一个 en 控制的寄存器，只在 en=1 时更新set_multicycle_path 2 -setup -through [get_pins u_en_reg/Q]set_multicycle_path 1 -hold  -through [get_pins u_en_reg/Q]# 2. SPI 数据路径（在慢时钟域中组合逻辑较长）# SPI 时钟 2.5MHz，寄存器到寄存器的组合逻辑超过 400ns# 允许 2 个 SPI 时钟周期set_multicycle_path 2 -setup -from [get_clocks clk_spi] -to [get_clocks clk_spi]set_multicycle_path 1 -hold  -from [get_clocks clk_spi] -to [get_clocks clk_spi]# 3. 分频器输出路径（计数器分频后的信号）# 输出每 4 个时钟周期才翻转一次set_multicycle_path 4 -setup -through [get_pins u_div_cnt/Q]set_multicycle_path 3 -hold  -through [get_pins u_div_cnt/Q]
```

---

## 8.5 set\_max\_delay / set\_min\_delay：自定义延迟约束

### 8.5.1 什么时候用

**打个比方：** 你有一条没有红绿灯的辅路（没有时钟同步），交通规则说"所有车必须在 10 秒内通过"。你不能用 setup/hold 来约束（因为没有时钟），只能用直接的"10 秒上限"。

### 8.5.2 典型场景

```
# 1. 异步握手信号
# data_valid 从 CLK_A 域到 CLK_B 域，组合路径没有时钟set_max_delay 10 -from [get_pins u_sync/data_valid_reg/Q] \                  -to [get_pins u_sync_b/data_valid_sync/D]set_min_delay 2  -from [get_pins u_sync/data_valid_reg/Q] \                  -to [get_pins u_sync_b/data_valid_sync/D]# 2. IO 组合路径（输入直接到输出，不经过寄存器）set_max_delay 50 -from [get_ports data_in] -to [get_ports data_out]set_min_delay 5  -from [get_ports data_in] -to [get_ports data_out]# 3. 跨时钟域的 fast→slow 路径上的组合逻辑set_max_delay 15 -from [get_clocks clk_fast] -to [get_clocks clk_slow]
```

### 8.5.3 优先级规则

当多个例外作用于同一条路径时，**最严格的一个生效**：

```
同一路径上同时存在：
  set_max_delay 10  set_false_path→ false_path 优先级最高，覆盖 max_delay
```

优先级（从高到低）：

```
1. set_false_path          → 完全跳过检查
2. set_max/min_delay        → 自定义延迟上限/下限3. set_multicycle_path      → 放宽检查周期4. 默认 setup/hold 检查     → 最宽松
```

---

## 8.6 虚拟项目实战：充电管理芯片的 SDC 例外

### 8.6.1 项目背景

```
工艺：180nm 9TV50
时钟：  clk_sys   = 2.5MHz (400ns) — 系统主时钟  clk_spi   = 2.5MHz (400ns) — SPI 从模式时钟（与 clk_sys 异步）  clk_pwm   = 100kHz (10us)  — PWM 调制时钟（由 clk_sys 分频）
```

### 8.6.2 需要处理的例外

| 路径 | 类型 | 原因 | SDC 命令 |
| --- | --- | --- | --- |
| clk\_sys ↔ clk\_spi | false\_path | 异步时钟域 | `set_clock_groups -asynchronous` |
| rst\_n → 所有寄存器的异步端 | false\_path | 复位路径 | `set_false_path -to [all_registers -async]` |
| SPI data → SPI register (en=1才更新) | multicycle 2 | 使能控制 | `set_multicycle_path 2/1` |
| ADC 结果寄存器到 PWM 比较器 | multicycle 4/3 | 每 4 个周期才更新 | `set_multicycle_path 4/3` |
| test\_mode → 所有 MUX 选择端 | false\_path | 功能模式 | `set_false_path -through [get_pins .../test_mode]` |
| 输入 GPIO 到输出 GPIO（不带寄存器） | max\_delay | 纯组合 IO 路径 | `set_max_delay 300 -from [IO_IN] -to [IO_OUT]` |
| 异步中断信号 comb 路径 | max\_delay | 无时钟同步 | `set_max_delay 100` |

### 8.6.3 完整 SDC 片段

```
# ========== 时钟例外 ==========
# 异步时钟域set_clock_groups -asynchronous \  -group [get_clocks clk_sys] \  -group [get_clocks clk_spi]# ========== false_path ==========# 复位路径（不限制源端，覆盖多级复位树的全部异步端）set_false_path -to [all_registers -async]# 测试模式路径set_false_path -through [get_pins */test_mode]# ========== multicycle_path ==========# SPI 数据路径（使能控制）set_multicycle_path 2 -setup -through [get_pins u_spi_reg/Q]set_multicycle_path 1 -hold  -through [get_pins u_spi_reg/Q]# ADC → PWM 路径（慢速更新，4 个周期）set_multicycle_path 4 -setup -from [get_clocks clk_sys] \                       -to [get_clocks clk_pwm]set_multicycle_path 3 -hold  -from [get_clocks clk_sys] \                       -to [get_clocks clk_pwm]# ========== max/min_delay ==========# GPIO 纯组合路径set_max_delay 300 -from [all_inputs] -to [all_outputs]set_min_delay 5   -from [all_inputs] -to [all_outputs]# 异步中断握手set_max_delay 100 -from [get_pins u_int_gen/irq_reg/Q] \                   -to [get_pins u_int_sync/irq_sync/D]
```

### 8.6.4 验证方法

写完例外后，一定要检查：

```
# 列出所有被 false_path 覆盖的路径
report_timing -exceptions all -significant_fp 10# 列出所有 multicycle 路径的 setup/hold 周期report_multicycle_path -all# 检查没有被任何例外覆盖的路径（遗漏检查）check_timing -override_defaults -verbose
```

---

## 8.7 记忆曲线回访

### 8.7.1 回访 SDC 时钟约束第一课（2026-05-20）

当时我们写了 basic clock constraints，但留下了"例外"这个缺口。现在补上了：

```
完整的 SDC 应该包含：
┌─────────────────────────────────────┐│ 1. 时钟定义（create_clock）          │ ← 已学│ 2. 时钟特性（uncertainty/latency）   │ ← 已学│ 3. IO 约束（input/output delay）     │ ← 已学│ 4. 时序例外（false/multi/max/min）   │ ← 现在│ 5. 时钟组（clock groups）            │ ← 现在│ 6. 设计规则约束（transition/cap/fanout）│ ← 未学└─────────────────────────────────────┘
```

### 8.7.2 与 OCV / POCV 的关系

例外和 OCV 是两个正交的概念：

```
例外影响"检查什么路径"
OCV 影响"检查时用什么 margin"两者不冲突：  先设例外（确定哪些路径需检查）  再设 OCV（确定检查的严格程度）
```

---

## 8.8 总结

```
┌────────────────────────────────────────────────────────────┐
│                                                           ││  时序例外的选择法则：                                       ││                                                           ││  Q: 这条路径需要检查 setup/hold 吗？                        ││  ├─ NO  → set_false_path                                   ││  │                                                         ││  └─ YES → Q: 每 1 个时钟周期都检查？                       ││            ├─ YES → 不需要例外（默认）                      ││            │                                                ││            └─ NO  → Q: 路径有同步时钟吗？                  ││                     ├─ YES → set_multicycle_path           ││                     └─ NO  → set_max/min_delay             ││                                                           │└────────────────────────────────────────────────────────────┘
```

**三个容易忘的点：**

```
1. set_multicycle_path 的 hold 必须比 setup 少 1
2. set_clock_groups -asynchronous 比两个 false_path 更安全3. false_path 优先级最高，会覆盖 max_delay
```

---

# 9. 芯片为什么需要Clock Tree？

> 来源：https://mp.weixin.qq.com/s/yEMkVwaPNKQLI_-3kZ2Bdg
> 作者：芯片验证
> update 2026/09/27 18 : 23

RTL里，一个`clk`信号可以连接许多寄存器，它们看起来都在同一个时钟边沿更新。到了真实版图上，这些寄存器分布在芯片的不同位置，时钟必须经过实际的金属连线才能到达。连线存在延迟，寄存器与连线也会形成负载，因此时钟不可能像RTL中那样理想地同时到达所有位置。

为了解决这个问题，物理设计需要建立一套专门的时钟分发网络，也就是Clock Tree。它不负责产生时钟，而是把已有时钟送到大量接收点，并控制传输过程中的延迟、边沿质量和到达时间差。DMXAI芯片验证

## 9.1 Clock Tree把时钟送到很多接收点

在物理实现中，时钟分发会有一个起点，这个位置称为Clock Root。它可能是芯片的时钟入口，也可能是PLL、分频器或其他时钟控制逻辑的输出。时钟从Clock Root出发，经过多级Clock Buffer和分支，送到寄存器、存储器等时序单元的时钟引脚，这些接收位置称为Clock Sink。连接Clock Root与各个Clock Sink的Buffer、连线和分支，共同构成了这里讨论的Clock Tree，途中还可能包含时钟门控单元。

这里的Tree描述的是从起点向多个接收点逐级分发的关系，并不意味着实际网络一定是规则、对称的几何树形。无论具体拓扑如何，从逻辑功能看，接收点使用的是同一个时钟；从物理实现看，每个接收点都有自己的时钟路径。路径经过哪些Buffer、走了多远、驱动多少负载，都可能不同。

相比于很多普通控制信号，时钟往往要驱动数量更多、分布更广的时序单元。它不仅要“连得上”，还要让每条相关路径上的时钟波形和到达时间满足要求。

## 9.2 为什么不能用一根线直接连接

如果让一个时钟驱动单元直接连接所有寄存器，首先遇到的是高扇出。每个寄存器的时钟引脚都会形成负载，长连线本身也带有寄生电阻和电容。负载不断增加以后，驱动单元需要推动的总电容越来越大，时钟边沿可能变慢，传播延迟也会增加。

位置差异也不能忽略。离Clock Root较近和较远的寄存器，连接长度、周围拥塞和可用布线资源可能不同。即使逻辑上属于同一个`clk`，时钟边沿到达各个寄存器的时间也不会天然一致。

多级Clock Buffer可以把高扇出的时钟网络分段驱动：上一级驱动少量下一级Buffer，再由这些Buffer分别驱动更局部的接收点。这样既能逐级提供驱动能力，也能让工具根据寄存器的物理位置组织分支，而不是让一个源头直接拖动整片时钟网络。

不过，只有Buffer和分支还不够。它们如何放置、分组和布线，都会影响时钟到达的结果，这正是CTS需要解决的问题。

## 9.3 CTS怎样把时钟树搭起来

CTS是Clock Tree Synthesis，也就是时钟树综合。在常见ASIC物理实现流程中，标准单元的位置大致确定以后，工具已经知道Clock Sink分布在哪里，再据此组织时钟分支、插入或调整Clock Buffer，并对时钟网络进行优化。实际流程通常还会继续迭代，而不是完成CTS后就再也不调整。

CTS需要同时控制几类结果：

- Clock Latency表示时钟从选定参考点传播到某个Clock Sink所需的时间；
- Clock Skew表示相关接收点之间的时钟到达时间差；
- Slew描述时钟边沿从低到高或从高到低变化得有多快。

除此之外，工具还要处理负载、扇出、布线和阻塞区域等物理条件。这些目标并不总能同时向同一个方向优化。增加Buffer可能改善驱动和边沿，却会增加单元、连线与功耗；为了平衡到达时间而绕开障碍，也可能使用更多布线资源。CTS需要在这些约束和实现代价之间取舍，最终让时钟网络在真实版图上满足时序要求。

## 9.4 到达时间不同，为什么会影响时序

前面提到的Clock Skew不只是时钟网络自身的指标，它还会改变寄存器之间的数据传输窗口。对于一条从Launch FF到Capture FF的数据路径，时序判断一边要看数据什么时候出发，一边要看Capture FF什么时候采样。假设时钟从同一个参考点出发，到达两者的时间分别为`tL`和`tC`，并定义`Δt=tC−tL`。这个`Δt`只表示这对Launch/Capture寄存器之间的局部Skew。

在这个简化关系中，`Δt>0`表示Capture端时钟更晚到达，通常会增加Setup可用时间、收紧Hold；`Δt<0`时则相反。换一条数据路径，参与比较的Clock Sink也会改变，具体影响仍要结合完整时序检查判断。

实际分析还要把时钟路径和数据路径放在一起，并考虑时钟不确定度、工艺、电压、温度及片上变化。让某一个接收点更早或更晚，不代表整个设计的时序一定变好。

因此，CTS不必简单追求“零Skew”。真实芯片很难让所有接收点绝对同时收到时钟，继续平衡还会增加面积、功耗和布线代价；真正需要保证的是，相关时钟路径和数据路径在要求的工作条件下共同满足时序。

RTL里的一个`clk`，到了版图上已经变成由大量Buffer、分支和金属连线组成的物理网络。CTS要解决的，就是让这张网络在真实负载和版图条件下，把时钟以可控制的方式送到相关Clock Sink，并满足时序要求。

芯片设计、验证、Debug话题，欢迎扫描右侧二维码交流。

![](SoC相关知识_AI_assets/image-0042.png)

---

# 10. 芯片里的ECC，怎么知道哪个bit出错了？

> 来源：https://mp.weixin.qq.com/s/U2j2DN6PBrIz9jBklWaW1Q
> 作者：芯片验证
> update 2026/09/27 18 : 36

假设我们把`1001`写进存储器，存放期间其中一个0翻成了1，数据变成了`1101`。如果直接使用读出的内容，得到的就是错误数据。而支持并启用了单bit纠错功能的存储器，可以在读出时把这类错误修正，让访问方仍然得到`1001`。

芯片没有另外保存一份完整的`1001`，怎么知道读出的`1101`里，哪一位需要改回来？

ECC（Error-Correcting Code，纠错码）的做法：是在写入数据时一并保存额外的校验位，读出时检查它们与数据是否仍符合约定。DMXAI芯片验证

## 10.1 奇偶检查，能告诉我们什么？

原始数据`1001`里有两个1。我们先给这4位数据加一个校验位，让数据和校验位中1的总数保持为偶数，这叫偶校验。因此，这里额外保存的校验位取0。

如果数据从`1001`变成`1101`，而校验位仍为0，读出时就会发现1的总数变成了奇数，说明发生了异常。但这一项检查无法区分是哪个数据位变了，还是校验位自己出了错。

要定位错误，可以安排几组覆盖范围不同的检查。如果数据和校验位中只有一位翻转，包含它的检查会失败，不包含它的检查仍然通过。让每个位置参与不同的检查组合，就能用这些结果区分错误的位置。

## 10.2 让每个位置参与不同的检查

仍然保存`1001`，这次不再只加一个校验位，而是增加三个，分别负责不同范围的检查。下面采用海明码Hamming(7,4)：4位数据加3位校验位，共7位。这是一种具体的ECC，不代表所有芯片都采用相同编码。

把这7个位置从左到右编号为1到7。校验位放在位置1、2、4，原始数据`1001`依次放在位置3、5、6、7。这里的编号只是示例中的位置，不是存储器地址。

三组检查都采用偶校验，但覆盖的位置不同：

| 校验组 | 检查哪些位置 |
| --- | --- |
| A组 | 1、3、5、7 |
| B组 | 2、3、6、7 |
| C组 | 4、5、6、7 |

位置1、2、4的校验位分别负责让A、B、C组满足偶校验。A组和B组各自包含的数据位已经有两个1，因此对应校验位取0；C组的数据位只有一个1，需要把位置4的校验位设为1，才能凑成偶数。写入前，编码逻辑就按这些规则计算校验位，得到完整的7位编码：

```
位置： 1 2 3 4 5 6 7
编码： 0 0 1 1 0 0 1
```

可以按表核对一下：A、B、C三组各有两个1，都满足偶校验。存储器保存的是这7位，读出时也按同样的分组重新检查。

## 10.3 第5位翻转后，为什么能找到它？

现在让位置5从0变成1，其他位置不变：

```
位置： 1 2 3 4 5 6 7
写入： 0 0 1 1 0 0 1
读出： 0 0 1 1 1 0 1
```

读出检查会得到三个结果：

- A组检查1、3、5、7，读到`0、1、1、1`，有三个1，检查失败。
- B组检查2、3、6、7，读到`0、1、0、1`，有两个1，检查通过。
- C组检查4、5、6、7，读到`1、1、0、1`，有三个1，检查失败。

在只有一位翻转的前提下，出错位置应当同时在A组和C组里，却不在B组里。A和C共同覆盖位置5、7；但位置7也在B组中，如果它翻转，B组也应该失败。B组既然通过，就只剩位置5。

找到位置后，把读出编码的第5位从1翻回0，再取出位置3、5、6、7的数据，得到的就是原来的`1001`。这次定位和纠正都不需要拿另一份原始数据来比较。

![](SoC相关知识_AI_assets/image-0043.png)

前面是用分组关系推理，硬件则可以把同样的检查结果编码出来：通过记为0，失败记为1。

把位置编号写成三位二进制，就能看出这套分组的规律：最低位为1的位置进入A组，中间位为1的进入B组，最高位为1的进入C组。因此，把检查结果按C、B、A排列，就得到二进制`101`，对应位置5。这组结果称为综合征（syndrome）。实际纠错电路可以通过异或校验和译码逻辑完成这些操作，不需要像人工推理那样逐个排查。

这个例子能定位错误，是因为每个位置参与校验的组合都不同。只有一位翻转时，哪些组失败、哪些组通过，就能指向唯一的位置；校验位本身也在这些检查范围内。DMXAI芯片验证

## 10.4 如果同时错了两个bit呢？

前面的“只有一位翻转”不能省略。仍用这组编码，如果位置1和位置4同时翻转，A组和C组也会失败，B组仍然通过。检查结果同样是`101`，但这次位置5根本没有错。如果按这个结果翻转第5位，反而会再改错一位。

为了区分这两种情况，可以在原来的7位之外再加一个总校验位，让这8位整体也满足偶校验，这就构成了扩展海明码。只翻转一位时，整体偶校验会失败；翻转两位时，整体偶校验仍通过。结合前面的分组检查，就能在至多两位出错的范围内区分单错和双错，实现SECDED，也就是单bit纠正、双bit检测。

对于刚才的位置1、4双翻转，分组检查失败，但整体偶校验通过，因此不会再把它当成位置5的单bit错误去纠正。如果只有新增的总校验位翻转，则是A、B、C三组检查都通过，只有整体偶校验失败，这同样属于单bit错误。

这里的单bit、双bit，指同一个编码单元内的错误数量，包括数据位和校验位。SECDED不能保证任意更多位的错误都被正确识别，更不能把所有错误都修好。具体能检测和纠正多少，取决于采用的编码。

## 10.5 读出的数据正确了，存储内容也修好了吗？

前面把第5位翻回0，说的是纠正读出结果，让访问方拿到正确的`1001`。这个动作是否也会修改存储器里保存的内容，在读出路径上修正数据，并不等于已经把修正结果写回存储阵列。

回到开头的例子，单看读出的`1101`，我们无法知道哪一位变了。把数据和写入时保存的校验位一起检查，才有了定位依据。在本例只有一位翻转的条件下，“A失败、B通过、C失败”唯一指向完整编码的位置5，把它翻回去，就恢复了原始数据`1001`。ECC能找到错误位置，靠的就是预先设计好的校验关系，以及各个位置出错时不同的检查结果。

关于芯片设计、验证、Debug交流，欢迎扫描右侧二维码。

![](SoC相关知识_AI_assets/image-0044.png)

---

# 11. 芯片设计里，Clock Gating为什么不能只用一个AND门？

> 来源：https://mp.weixin.qq.com/s/n36pj2tXS2x2JyeNUmpWNg
> 作者：芯片验证
> update 2026/09/27 18 : 52

模块暂时没有任务时，我们可能会想：既然不需要寄存器继续更新，把时钟关掉不就行了？最直接的写法，是让clk和enable经过一个AND门：

```
assign gclk = clk & enable;
```

enable为1，时钟通过；enable为0，输出保持为0。如果只看这两个稳定状态，逻辑似乎没有问题。但enable不会永远保持不变。如果它在clk已经为高的时候变化，输出时钟会发生什么？

门控时钟不仅要决定哪些脉冲通过，还要保证开关过程不会制造非预期的边沿或截断脉冲。把未经适当时序处理的enable直接与clk相与，不能保证这一点。DMXAI芯片验证

## 11.1 enable变了，时钟脉冲也跟着变了

我们先看上升沿触发、停钟时输出为低的情况。假设clk周期为10ns，在0ns上升、5ns下降，下一次上升沿在10ns。暂不考虑门延迟，只看AND逻辑会产生什么波形。

如果enable原来为0，在2ns变成1，此时clk仍为高，gclk就会在2ns从0变成1，并持续到5ns。这个上升沿由enable的变化产生，并不对应输入时钟的新上升沿。

反过来，如果enable原来为1，在2ns变成0，gclk也会在2ns从高电平变为低电平。原本5ns宽的脉冲，被截成了2ns。

前一种情况改变了上升沿出现的位置，后一种情况缩短了高电平脉宽。对下游寄存器来说，这些变化可能意味着在非预期时刻采样，或者无法满足最小脉宽要求。真实电路是否响应、如何响应，还取决于器件和时序，不能简单推断成“一定多执行一次”或“这个短脉冲一定会被忽略”。

![](SoC相关知识_AI_assets/image-0045.png)

AND门在这些时刻仍然正确执行了逻辑运算，但输出已经不再只是原始时钟中被允许通过的完整脉冲。要避免这种变化，就得约束enable在什么时候更新。

## 11.2 enable打一拍，就能直接门控吗？

我们可能会继续想：不用组合逻辑直接产生enable，先用寄存器打一拍，是不是就可以了？

假设这个寄存器也由clk的上升沿触发。clk上升后，寄存器经过输出延迟才改变enable。如果此时AND门输入端的clk已经为高，新值就可能在高电平期间影响gclk。

例如，enable原来为1，上升沿之后寄存器把它更新为0，时钟可能已经通过AND门开始了一个脉冲，随后又被新的enable截断。仅仅确认“enable和clk来自同一个时钟域”，还不能证明这种直接门控是安全的。

因此，要检查的是enable到达门控位置时，与时钟的相对时序。寄存器能保存控制值，却不会自动把更新安排到合适的门控时刻。

## 11.3 先保存使能，再让时钟通过

对于前面这种AND门控，clk为低时，无论enable如何变化，输出都保持为低；clk为高时，enable的变化却会直接改变输出。我们可以利用这个区别，在低电平期间更新门控使能，高电平期间把它保持住。

一种常见结构，是在AND门前增加低电平透明的锁存器，简单demo：

```
logic enable_latched;

always_latch begin
    if (!clk)
        enable_latched <= enable;
end

assign gclk = clk & enable_latched;
```

clk为低时，enable\_latched可以跟随enable变化；clk为高时，它保持之前的值。AND门接收的是enable\_latched，因此外部enable在高电平期间变化，不会直接改变gclk。锁存器在整个低电平期间都允许更新，并非只在下降沿采样。这段代码只说明功能关系，不是可直接替代库中ICG的完整实现。下面的推演假设clk已经经历低电平，内部使能已取得确定值。

这样，若enable在高电平中途由0变1，并保持到后续低电平期间，它不会立刻让gclk产生上升沿，而是等clk回到低电平后，由锁存器更新内部使能，再放行下一次允许的时钟脉冲。若enable由1变0，当前高电平也不会因为这个变化被立即截断。上述行为的前提是满足单元时序要求。

ASIC中的集成时钟门控单元ICG（Integrated Clock Gating）可以提供这类功能。例如SkyWater公开的一个门控单元，其功能模型就是低电平透明锁存器与AND门的组合。可见，AND门本身没有被排除，增加的环节负责保存使能，控制它何时影响时钟。

锁存器并非唯一的实现方式。对于这里的AND门控，送到AND门的使能需要在clk高电平期间保持稳定，并满足边沿附近的门控时序要求；满足这些条件时，AND门控也可以成立。实际标准单元ASIC设计中，通常按项目流程使用库中的ICG，可以通过实例化或综合工具插入、映射实现，并在后续时钟树构建和时序分析中检查门控路径。

## 11.4 用了门控单元，还要满足什么条件？

锁存器从允许更新转为保持，也有时序要求。对于上述结构，enable在锁存器关闭附近需要满足建立和保持时间约束。只看逻辑图里有锁存器，还不足以证明真实电路的门控切换可靠。

如果enable来自异步时钟域，也不能指望普通ICG顺带解决跨域问题。需要根据控制信号的来源和含义安排同步或握手，让送到门控单元的使能满足要求。否则，亚稳态或不满足门控时序的变化仍可能影响输出。

FPGA上则应按器件要求使用专用时钟资源，不能直接照搬ASIC的锁存器加AND门结构。以AMD Versal的BUFGCE为例，文档区分了用于无毛刺切换的SYNC模式和立即响应使能的ASYNC模式。选择了专用资源，仍要核对模式、使能时序与使用条件。

## 11.5 验证时，不能只看时钟有没有停

如果用例只在clk为低时改变enable，直接AND门控也可能一直表现正常。检查时要覆盖设计允许的开启、关闭和连续切换条件，尤其要看控制请求发生在高电平期间时，门控单元是否按约定推迟生效，让当前脉冲保持完整。

除了确认关闭后不再输出脉冲，还要检查开关过程中有没有非预期边沿、输出高低电平宽度是否满足要求，以及恢复后下游寄存器是否从预期的那一拍开始更新。门控控制在上升沿附近变化时，也要区分合法边界行为与已经违反输入时序要求的情况。

前面直接AND产生异常波形的例子，普通RTL仿真就能展示。但功能仿真不能证明实际单元和布线满足门控时序或最小脉宽要求。这些仍需要结合库模型、时钟约束和实现结果检查，不能用“随机切换很多次都没报错”代替。

再检查一段门控逻辑时，我们除了确认enable为0能不能停钟，还要看它变化的那一刻：当前脉冲会不会被截断，下一次上升沿会在什么时候出现。

我们持续分享芯片研发相关技术及内推职位机会，欢迎关注公众号。芯片设计、验证、Debug中有想讨论的话题，欢迎扫描右侧二维码交流。大家关心比较多的话题，我们会优先安排后续选题。

![](SoC相关知识_AI_assets/image-0046.png)

---

# 12. 芯片设计里，短脉冲跨时钟域，为什么打两拍还会丢？

> 来源：https://mp.weixin.qq.com/s/qF5ufZMmvlpiPMLoLvyU0A
> 作者：芯片验证
> update 2026/09/27 18 : 54

假设一个模块完成任务后，在源时钟域用寄存器输出一个持续一拍的done脉冲。我们在目标时钟域接了两级同步寄存器，源端波形里也能看到这个脉冲，但目标端偶尔没有反应。

遇到这种情况，我们可能先怀疑亚稳态，或者考虑再加一级同步寄存器。不过，在看同步级数之前，还要先确认一件事：脉冲有效的那段时间里，第一级触发器有没有采样到它？

两级同步器降低的是亚稳态向后级传播的风险，并不保证任意短脉冲都能被采到。第一级没有采到的事件，后面再加寄存器也补不回来。DMXAI芯片验证

## 12.1 脉冲来过，不代表触发器采到过

我们用一组假设时序来看。源时钟周期是4ns，目标时钟周期是10ns。目标端在0ns、10ns、20ns这些上升沿采样，而一拍宽的done脉冲到达第一级触发器输入端时，只在2ns到6ns之间为高。

0ns采样时，脉冲还没来；10ns再次采样时，脉冲已经结束。假设同步寄存器初始为0、复位已经释放，而且脉冲跳变远离采样沿附近的建立和保持时间窗口，第一级两次都能正常采到0，第二级自然也不会输出1。

整个过程不需要发生亚稳态，就已经把事件漏掉了。把相对相位换一下，让目标采样沿落进脉冲的有效区间，又可能采到它。这也解释了为什么同样的脉冲宽度，有时能采到，有时采不到。

## 12.2 增加同步级数，为什么补不回漏采？

通常说的“打两拍”，是把两个由目标时钟驱动的触发器串起来。第一级采样跨域信号，第二级采样第一级的输出。它们并没有轮流去采原始脉冲，也没有把目标时钟的采样间隔缩短一半。

如果输入跳变靠近目标采样沿，第一级可能进入亚稳态。同步链为其恢复稳定留出时间，降低不确定状态向后传播的概率；实际效果仍取决于器件特性和同步链时序。

但前面的例子里，第一级连1都没有采到。改成三级或四级同步链，并不会让它重新看见2ns到6ns之间已经结束的脉冲。

成熟的同步模块也有输入使用条件。例如AMD的XPM\_CDC\_SINGLE文档要求，输入数据应能被目标时钟采样两次或更多次。这是该模块的使用要求，不能和“串了两级寄存器”混为一谈。

## 12.3 把脉冲拉宽，需要宽到什么程度？

一种直接的办法，是在源端先把脉冲拉宽，再送入同步器。如果到了目标端才做展宽，第一级漏采的问题仍然存在。

宽度要按目标端的采样条件判断，不能只数源端有几拍。前面的源时钟周期是4ns，即使拉到两拍，也只有8ns，仍可能完整落在两个相隔10ns的目标采样沿之间。

实际设计还要考虑目标时钟最慢会降到多少、相对相位、建立和保持时间裕量，以及所用同步模块的输入要求。如果目标时钟可能停下来，固定宽度的脉冲也可能在时钟恢复前就结束。

脉冲拉宽后，还要检查相邻事件会不会合并。两次事件之间如果没有留出足够的低电平间隔，目标端可能只看到一次持续的高电平。若接收逻辑需要每个事件只触发一次，应在同步链的稳定输出之后检测上升沿，而不能把高电平持续的每一拍都算成新事件。

## 12.4 不传短脉冲，改成保留事件记录

如果不方便靠固定脉宽覆盖采样窗口，我们可以改变事件的表示方式。比如每来一次事件，就把源端的一个bit翻转一次，并保持到下一次事件到来，这就是常见的toggle做法。

目标端同步这个bit，再比较同步后的当前值和上一拍值。无论是0变1还是1变0，只要检测到一次变化，就产生一次事件。原来很快结束的脉冲，被转换成了能够保持一段时间的状态变化。

不过，没有反馈的toggle仍然要求事件之间有足够的间隔。如果目标第一级还没采到中间状态，源端就连续翻转两次，bit从0变1又回到0，这两次事件仍可能一起消失。一个bit不能保存任意数量的未处理事件。

要明确知道目标端是否已经收到，可以使用握手：源端保持请求，目标端识别后返回确认，确认再同步回源端。完成握手并恢复到可接收下一次事件的状态后，才能接受下一笔请求。请求和确认本身仍需要正确的跨域同步。

握手不会自动增加事件存储容量。忙时的新事件如何等待、暂存或报告溢出，需要明确约定。使用现成模块时，也要核对最小事件间隔、ready条件和复位要求。

## 12.5 验证时，要检查事件有没有少，有没有多

前面2ns到6ns的漏采过程，用普通RTL功能仿真就能复现，因为它不依赖模拟亚稳态。只跑一种时钟比例和固定相位，却可能刚好让每个脉冲都被采到，看不出问题。

我们需要改变相对相位、时钟比例、最小脉宽和事件间隔；设计支持变频或时钟暂停时，也要覆盖相应条件。对于toggle或握手，还要检查复位和初始化是否产生假事件，以及复位时尚未完成的事件如何处理。

检查不能只停在“目标端出现过脉冲”。对于要求逐个传递的事件，源端按协议接受了几次，目标端就应在允许的延迟内输出相应次数，既不能少，也不能重复。忙时的新事件是否按约定等待、暂存或报告溢出，也要单独检查，不能让它们被无声丢弃。复位或取消时允许丢弃哪些事件，应按设计约定处理。

这些功能检查不能代替CDC结构检查、时序约束和亚稳态可靠性评估。反过来，同步结构被工具识别出来，也不能证明输入脉冲满足了采样条件。

再遇到“打两拍还丢事件”，我们可以先沿着波形确认：源端把事件保留了多久，第一级有没有采到，下一次事件会不会覆盖前一次。这几步查清楚，才能判断该调整脉宽、增加反馈，还是为连续事件提供存储。

我们持续关注芯片研发技术和内推职位分享，关注行业技术发展与职业发展信息，欢迎关注我们。如有技术经验、人才需求或内推职位分享，请私信或者通过联系与反馈菜单联系我们。

![微信二维码](SoC相关知识_AI_assets/image-0047.png)

---

# 13. [DW coreConsultant工具使用]

> 来源：https://mp.weixin.qq.com/s/8b92PU3RyUNE53CXWX8-Ww
> 作者：colonel
> update 2026/09/27 18 : 55

## 13.1 Overview

Synopsys DesignWare coreConsultant 工具：是类似ARM AMBA Designer的工具，用来生成IP，一般是通信协议的IP--是一个图形化界面方便用户来浏览、配置、验证和生成 DesignWare IP核。

![](SoC相关知识_AI_assets/image-0048.png)

## 13.2 典型标准工作流(GUI)

## 13.3 配置参数

  coreConsultant &   #用来启动GUI

  浏览 IP 目录 → 选择目标 IP → 配置参数 → 生成视图 → 导出到设计环境。

  下图很方便的图形化配置，根据自己的需求。记住大端和小端的含义及定义--高位字节的存放顺序。

![](SoC相关知识_AI_assets/image-0049.png)

  ARM来说，一版都是小端。配置完Specify Configuration，即可点击生成RTL。

![](SoC相关知识_AI_assets/image-0050.png)

## 13.4 生成目录

  生成的目录如下所示：

![](SoC相关知识_AI_assets/image-0051.png)

对于RTL来说，是只关心src里面的.v文件。

---

# 14. SoC 总线死锁，为什么复位也救不回来？

> 来源：https://mp.weixin.qq.com/s/f_eoAe7WFK2SqHS0CEqeiA
> 作者：烓围玮未
> update 2026/10/25 11 : 12

> 从真实 workload 出发，讲清楚现代 SoC 为什么这样设计。 芯片设计进阶之路（x\_chip）｜系统架构 · 数据路径 · 性能瓶颈 · 软硬件协同 本文要回答：几个各自正常的请求，怎么把彼此堵死；为什么复位有时有效、有时越复越糟？

在 SoC 里会碰到一种现象：链路在，寄存器能读，error 状态位全是零，但某一路业务就是不动了。

抓一次现场，某个 master 的未完成事务挂在那里，CPU 在等一个完成标志。软件超时后复位了对应模块，系统恢复；第二天同一路业务又卡在同一个地方。

这里有两个问题需要分开看：第一，几个各自正常的请求，怎么就互相堵死了；第二，为什么复位有时候有效、有时候越复越糟。

这两个问题的答案不在某个模块内部。它们在同一条链上。

## 14.1 卡死的时候，谁在等谁

遇到 hang，第一反应通常是找"哪个模块不响应"。这个方向对单点故障有效，对死锁无效。

判断标准可以拆成两种：

- **错误**：某个模块彻底不干活了。它不再回响应，也不再看请求。整条链停摆，但停摆点是唯一的。
- **死锁**：每个模块都在干活，只是每个都在等别人先动。停摆点不是某一个，而是围成一圈的几个。

工程上的区别很直接：错误可以用"复位那个坏模块"解决，死锁不行——因为环上没有"坏模块"，复位任何一个都只是把环挪了个位置。

再看那次现场。M1 有四个写事务没完成，都停在同一块地址区间；M2 有一个读事务没完成，卡在同一条 DDR 通道上；CPU 在轮询 M1 的完成计数。三个位置都在等，没有一个在动。

这不是三个故障，是一个环。

## 14.2 把等待画成环

操作系统里判断死锁用等待图：进程是节点，资源是节点，谁等谁连一条边，图上有环就是死锁。这套方法可以搬到硬件，但要把词换掉。

节点有两类。

一类是**未完成事务**：一笔还没收到响应的读，或一个还没被确认接收的写。它在硬件里通常表现为 outstanding 表里的一行。

另一类是**资源**：能同时容纳多少个未完成事务的额度。常见三种：

- **outstanding entry**：受 master 或 bridge 的未完成表深度限制；耗尽后新请求发不出去，卡在发射端。
- **credit**：受接收端可用缓冲额度限制；耗尽后发送端拿不到额度，请求停在链路入口。
- **FIFO 槽位**：受中间节点缓冲深度限制；耗尽后上游反压，逐级堵回源头。

边只有一种含义：这个事务要等那个资源被释放，而那个资源现在被另一个事务持有。

把三个 master、一条共享通道、一个从机画出来，会看到一个闭合的环：M1 的写等 S1 的响应，S1 的响应等槽位，槽位被 M1 的写占着。每一笔都在合理等待，没有一笔是错的。

单模块测试全过、系统级却卡死，原因也在这里：单元测试里没有第二个 master 来占那块资源。

这里有个容易忽略的前提：**环上的资源必须是有限的。**

如果 outstanding 可以无限扩，如果 credit 可以随时追加，环就闭合不了——总有地方能腾出来。反过来说，成环本身就说明某处容量被占满且无法回收。这也解释了为什么"把队列加深"只能降低概率，不能消除环：加深只是把闭合点往后推，资源照样会被占满。

在真实系统里，持有者是可以被观测到的。三个地方通常够用：

- outstanding 计数器：看某个 master 或 bridge 当前有多少笔未完成事务，卡在最大值附近就是它把表占满了。
- credit 计数器：看接收端还剩多少额度，归零就是饥饿点。
- FIFO 水位：看中间节点的缓冲占了多少，长期贴着满水位说明下游没在消费。

三个数同时看，环的形状基本就出来了：谁满、谁空、谁在等。只盯一个模块的寄存器，看到的永远是"它没响应"，看不到"它在等谁"。

![等待关系图：环在图上长什么样](SoC相关知识_AI_assets/image-0052.png "等待关系图：环在图上长什么样")

*图1｜三类资源、四种持有者。环上没有坏模块，每个节点都在正常等待。*

抽象的环没法定位。真实系统里，闭合点通常落在三处之一。

## 14.3 共用缓冲池

先看一个四槽模型。

某个从机前面有四个接收槽位，读写共用。M1 连续发四个部分写，占满四个槽。部分写需要先读回原值再合并，所以每个写事务在槽里等一个读响应。

读响应要发回 M1，需要从同一个池里拿一个发送槽位——池满了。M1 的写要等读响应回来才能释放槽位。

于是：写等读响应，读响应等槽位，槽位被写占着。三笔事务，一个环。

这个环的根因不是"槽位太少"，而是**请求和响应用了同一个池**。如果响应有独立的发送缓冲，哪怕只有两个槽，环也不成立。

模型里"部分写要读回原值"是一个前提。如果实现支持字节使能直接写、不需要合并，这条依赖就不存在，环要另找地方。看代码或看波形时先确认这一点，再套用这个模型。

## 14.4 credit 绑定响应

credit 流控的规则很朴素：发送方只能用接收方给的额度，额度在接收方腾出缓冲后返还。

关键在返还时机。

如果 credit 在"请求被接收"时就返还，链路只在入口受限，环不容易形成。如果 credit 在"响应返回"后才返还——不少实现是这么做的，因为要保证响应有地方落——那么任何让响应发不出去的因素，都会反向变成发送端的额度饥饿。

构造一个自洽的最小例子。M1 既是发起方，也是响应接收方：它向 S1 发请求，S1 的响应回到 M1 的输入队列。这个队列深度是 4，其中 3 个位置被 M1 更早发起、还在等另一路从机的慢响应占着，只剩 1 个空位。

S1 这一批有 4 个响应要回，最多进 1 个，剩下 3 个排不进去。排不进去，S1 就不会把这批请求的 credit 还给 M1；M1 拿不到 credit，发不出新请求；而那 3 个慢响应要等的那一路从机，恰恰需要 M1 先把当前这批请求转出去。

环闭合。根因不是"credit 太少"，而是**发起方同时充当响应接收端，两个方向共用一个有限队列**。

加大额度有用吗？短期有用，长期是把闭合点往后推。真正的解法是让响应方向有独立的队列或保留额度，而不是继续加总数。

一个可代入的量级：单方向 credit 为 16，往返延迟 200ns，单笔事务 64B。没有竞争时，16 个额度刚好覆盖 200ns 的飞行时间；一旦某个方向被占满，额度就从"流水深度"退化成"排队长度"，延迟开始随负载线性上升。

## 14.5 顺序依赖

第三类更隐蔽：环不是由容量直接造成，而是由顺序规则造成。

同一地址的读后写、写后读，需要保序；同一 ID 的事务也要保序。保序意味着后一笔必须等前一笔完成，哪怕它们走的是不同通道。

构造如下：M1 发一笔读 R 到地址 A，紧接着发一笔写 W 到同一地址。按保序，W 要等 R 完成。R 的响应需要经过一条通道，而这条通道被 M2 的一笔大块写占满，M2 的写又在等 M1 释放某个共享表项（比如地址转换表项）。

R 等通道，W 等 R，M2 等表项，表项等 M1 的 W 完成。四笔事务，一个跨模块的环。

这类环的特点是：**单独看每一对依赖都合理**。读后写要保序，写要占表项，表项要等写完成——每一条都是设计意图。环是这些意图叠出来的，不是谁写错了。

这是构造出来的最小环，真实系统里的环通常更长，可能跨三到四个模块。但闭合方式跑不出这三类：共用缓冲、额度饥饿、顺序互锁。定位时先判断属于哪一类，再去找对应的计数器。

![共用缓冲池如何把请求与响应绑成一个环](SoC相关知识_AI_assets/image-0053.png "共用缓冲池如何把请求与响应绑成一个环")

*图2｜共用池把两个方向绑在一起；独立通道或预留分区可以切断这条边。*

## 14.6 复位范围与状态持有者

第二个问题的答案要更难一些，因为它牵扯的东西更多。

复位的本质是**清状态**：把指定域内的寄存器、表项、状态机、FIFO 清零。它不改变模块之间的连接关系，也不改变"谁在等谁"。

所以复位能不能解环，只取决于一件事：**复位范围是否覆盖环上所有持有者**。

把前面那个四槽模型摊开，环上有四个状态持有者：M1 的 outstanding 表、从机前的四个槽、读响应的发送队列、M1 的软件等待标志。它们的分布决定复位效果：

- **只复位从机**：清掉了从机的表项与槽位，但 M1 的 outstanding 和软件等待都还在。从机不再返回响应，M1 永久等待。
- **只复位 M1**：清掉了 M1 的 outstanding 与等待标志，但从机仍占着槽位与 credit。资源泄漏，后续请求进不来。
- **复位 M1 与从机**：两端表项都清了，但缓存的脏行、在途 DMA 还在。数据可能不一致，重试仍会卡。
- **整芯片复位**：全部状态清掉，能解环，但代价是全部重建。

第二种情况值得单独说。只复位下游，是现场最常见的操作，也是"越复越糟"的来源：从机被清零后，它已经不记得那四笔写，自然不会返回响应；而上游还在等。系统从"死锁"变成了"永久等待"，现象几乎一样，但性质更糟——现在连环都没有了，只剩一个永远不会有结果的等待。

第三种情况更隐蔽。两端都复位了，看起来干净，但缓存里可能还留着这块地址的脏行，DMA 可能还有一笔写在路上。重试写下去，读到的是旧值，或者写被后到的 DMA 覆盖。这类问题表现为"偶发数据错"，比 hang 更难查。

所以"复位有效"这件事要拆开看：它可能只是碰巧覆盖了环上的持有者，而不是问题被解决了。

如果确实要复位，顺序比范围更容易被忽略。工程上可用的四步是：

1. **停止发新请求**：先把上游的门关上，否则复位过程中新请求会继续填进来，等于边清边灌。
2. **排空在途事务**：等已发出的请求要么完成、要么超时，确认没有"已经在路上但还没回来"的。这一步最费时间，也最容易被跳过。
3. **复位**：按覆盖全部持有者的范围执行，宁可比预期大一点，也不要留下半清状态。
4. **重建 ID 与 credit**：让计数器进入一个不与旧事务冲突的状态，再开门放新请求。

这四步里，第三步是硬件动作，另外三步都是软件和流程的责任。现场常见的失败是只做了第三步。

![复位范围与状态持有者的覆盖关系](SoC相关知识_AI_assets/image-0054.png "复位范围与状态持有者的覆盖关系")

*图3｜判断看覆盖，不看复位了哪一块。域外的软件状态不会被硬件清掉。*

## 14.7 复位之后还有四类残留

复位成功一次，不代表可以重试。复位之后至少有四类东西要收尾。

**第一类，未完成事务的归宿。** 被复位模块手里的未完成事务，是丢弃、补一个错误响应，还是等上游重发？三种选择对应三种上游行为：

- 丢弃：上游必须能接受"永远等不到"，也就是必须有超时。
- 补错误响应：上游要能区分"业务失败"与"链路失败"，不能把错误响应当成数据。
- 重放：需要幂等保证，写操作尤其危险。

**第二类，缓存里的脏行。** 复位清的是模块状态，不清 cache。如果这块地址在复位前被改过且没回写，重试会读到旧值。带 DMA 的路径还要看方向：设备写内存的脏行在 cache 里，CPU 读到的是旧数据。

**第三类，在途 DMA。** 复位时已经在链路上的写，不会因为发起方复位而消失。它可能晚于复位到达，覆盖掉重新初始化的内容。判断依据是复位前是否已经"确认发出"，而不是软件是否调用过发送函数。

**第四类，软件侧的等待标志。** 驱动里的完成计数、定时器、状态机，硬件复位不会帮你清。这一条最容易被忽略，因为它是软件自己造的环——软件在等一个硬件已经忘掉的完成。

判断"在途 DMA 是否已经落地"，不能靠固定延时。可靠的依据是设备侧的状态：要么读完成计数，要么读描述符的 owner 位，要么等一个显式的完成中断。固定延时只是把不确定性从"偶发"变成"概率更低的偶发"。

还有一件更麻烦的事：**ID 复用**。

事务 ID 是用来匹配请求与响应的。复位时如果把 ID 计数器归零，而旧事务的响应还在路上，新请求就可能收到旧响应。表现不是 hang，而是数据错位：长度对、地址对、内容不对。

避免的方法不复杂，但要提前设计：复位时递增 ID 空间而不是归零，或者在复位窗口内丢弃所有入向响应，等一个安静的窗口再放新请求进来。

![复位之后，还有四类残留](SoC相关知识_AI_assets/image-0055.png "复位之后，还有四类残留")

*图4｜未完成事务、脏行、在途 DMA、软件等待标志。四类都要有明确的收尾动作。*

## 14.8 架构上能提前留的四个出口

前面讲的都是事后补救。真正便宜的做法是在架构阶段就把出口留好，四类，各有代价。

**出口一，给资源留余量。** outstanding 深度、credit 额度、FIFO 槽位，都可以比"理论够用"再多一档。代价是面积和峰值利用率——预留的额度在正常情况下是浪费的。判断标准是这条路径的最坏并发，而不是平均负载。

**出口二，请求与响应分通道。** 这是切断共用池那类环最直接的手段。代价是布线资源与端口数。很多互连已经支持读写通道独立，但"通道独立"不等于"缓冲独立"——要确认的是缓冲池是否也分了，不能只看端口。

**出口三，按业务划隔离。** 关键路径（比如显示、摄像头）与批量路径（比如模型加载）不要共享同一个 credit 池。共享的后果是：批量把池占满时，关键路径一起等。代价是隔离粒度越细，池的利用率越低。

**出口四，给等待一个超时出口。** 让"永远等不到"变成"明确失败"。代价是错误处理路径要真的有人接——很多系统的超时只打了一条日志，没有触发任何恢复动作，等于没有出口。

取舍可以算。假设某条路径的 credit 总数是 16，单笔事务 64B，往返 200ns，理论峰值是 16 × 64B ÷ 200ns ≈ 5.1GB/s。如果给关键路径预留 25%，批量路径只剩 12 个额度，它的峰值降到约 3.8GB/s。

这是实打实付出的吞吐，换的是"关键路径不会被批量占满"。值不值，取决于这条路径丢一帧的代价。显示和摄像头丢帧是用户可见的，模型加载慢几百毫秒不是。同一个 25%，放在不同路径上结论相反。

还有一件不属于"出口"但同样重要的事：**复位域划分**。

如果环上几个模块注定会互相等待，把它们划进同一个复位域，至少能保证"要么都清、要么都不清"，不会出现半清状态。代价是复位粒度变粗，单模块故障要牵连整个域重启。

![架构上能提前留的四个出口](SoC相关知识_AI_assets/image-0056.png "架构上能提前留的四个出口")

*图5｜余量、分通道、隔离、超时。四类出口都要在架构预算里提前占位。*

## 14.9 三条判据

回到开头那次现场。下次遇到类似的 hang，可以用三条判据收口。

**第一条，画得出环。** 把每个未完成事务和它等的资源列出来，连成图，图上要有闭环。画不出来，说明可能只是错误或性能不足，不要急着按死锁处理。

**第二条，指得出持有者。** 环上每一个资源，都要能说出"现在被谁占着、它为什么还没释放"。说不出来，说明观察点不够，需要补计数器或抓波形。

**第三条，说得出复位范围与重建顺序。** 复位要覆盖全部持有者，复位后要按"停止发新请求、排空在途、复位、重建 ID 与 credit、恢复请求"的顺序走。只说"复位哪块能恢复"，不算定位完成。

三条缺一条，都只是猜。

---

**技术很重要，技术背后的思想更重要！**

死锁这类问题，单看一个模块都不复杂，放进完整系统、放进真实的并发里才显出难度。

如果这篇文章对你的工作或学习有帮助，欢迎点赞、在看，也欢迎关注 x\_chip，后续一起讨论更多 SoC 架构与芯片设计实践。

## 14.10 参考资料

Arm：AMBA AXI Protocol Specification（IHI 0022）[1]

Arm：AMBA CHI Architecture Specification（IHI 0050）[2]

PCI-SIG：PCI Express Base Specification[3]

Linux Kernel：Dynamic DMA Mapping Guide[4]

转载授权：欢迎全文转载，无需授权；请保留作者「烓围玮未」及来源「微信公众号：芯片设计进阶之路（x\_chip）」，不得冒充原创或歪曲原意。

### 14.10.1 引用链接

[1]Arm：AMBA AXI Protocol Specification（IHI 0022）: *https://developer.arm.com/documentation/ihi0022/latest/*

[2]Arm：AMBA CHI Architecture Specification（IHI 0050）: *https://developer.arm.com/documentation/ihi0050/latest/*

[3]PCI-SIG：PCI Express Base Specification: *https://pcisig.com/specifications*

[4]Linux Kernel：Dynamic DMA Mapping Guide: *https://docs.kernel.org/core-api/dma-api.html*

---

# 15. Pinmux：一根芯片引脚如何切换功能？

> 来源：https://mp.weixin.qq.com/s/WND3DQO89uM600nRGGV85A
> 作者：芯片验证
> update 2026/10/25 11 : 15

芯片里的UART、SPI、GPIO等模块都可能需要对外连接，但封装引脚是有限的。因此，一些引脚被设计成可选择多种功能：同一根引脚在一种配置下由GPIO控制，在另一种配置下承载UART的发送信号。以这条输出路径为例，它们不是同时往外驱动，而是由Pinmux选出当前接入的功能。

Pinmux是Pin Multiplexer，即管脚功能复用。理解它，不能只看“UART有没有发数据”或“GPIO寄存器写了什么”，还要看内部信号如何走到物理引脚。我们先只看一根可在GPIO和UART\_TX之间选择的输出引脚。

## 15.1 从模块输出到封装引脚

在这个简化结构中，GPIO模块和UART模块各自产生输出信号，功能选择器决定哪一路接向后级；选中的信号经过I/O电路中的输出缓冲器，到达裸片上的Pad，再通过封装连接到外部引脚。Pad是裸片上的物理连接点，输出驱动和输入接收由相关I/O电路承担。

GPIO输出 / UART\_TX → 功能选择 → I/O输出缓冲器 → Pad → 封装引脚

在可编程的Pinmux中，启动固件或驱动设置功能选择字段，选择器才会接通相应的内部信号。它只决定哪一路信号进入后续的输出路径，并不替外设产生数据。某根引脚支持哪些功能、某项功能可以放在哪组引脚上，仍由芯片的引脚复用表决定；不能把UART\_TX随意接到每一根GPIO引脚。

## 15.2 引脚最终输出哪一路信号？

设某一时刻GPIO已配置为输出且值为1，UART\_TX正在发送数据，输出为0，该引脚的输出缓冲器也已使能。在没有外部争用的前提下，如果功能选择指向GPIO，外部看到的是GPIO这一路的高电平；切到UART\_TX，外部应跟随UART这一路的低电平。即使GPIO寄存器仍显示1，它此时也不是这根引脚的输出来源。

外设产生了信号，不代表Pinmux已选中它；选中了这路信号，也不代表输出缓冲器正在驱动Pad。DMXAI芯片验证

再保持功能选择不变，把输出缓冲器关掉。此时即使选中的内部信号仍在变化，输出缓冲器也不再驱动Pad，输出端进入高阻状态。如果引脚有上下拉，板上测到的仍可能是稳定电平，但这个电平不能证明UART或GPIO正在驱动它。这三个对照状态，让我们能分别判断“信号由谁产生”“哪一路被选中”“引脚有没有被主动驱动”。

## 15.3 Pinmux和引脚电气配置为什么要分开看

功能选择之外，引脚还可能需要配置输出使能、上下拉、驱动能力或I/O电气类型。这些设置决定的是选中功能以后，引脚怎样与外部电路交互。对本文的UART\_TX输出路径，选中功能只是把信号接过来；输出缓冲器还要允许驱动，电气配置也要符合外部连接。UART\_RX则属于输入路径，不能把上面的输出示意直接反过来当作它的完整结构。

具体控制分散在哪里，取决于芯片实现：GPIO方向可能由GPIO控制器管理，三态或电气属性可能由Pin Control寄存器管理，部分功能的输出使能也可能由外设控制。文档中同样写着“GPIO模式”，有时指功能选择，有时涉及引脚电气状态；看寄存器名称之前，最好先弄清它控制的是哪一段路径。

这也是为什么内部UART已经发送，示波器上却不一定有波形。若外设输出在变，我们可以继续确认这根引脚是否允许并选中了该UART功能，输出是否被三态控制挡住，再把视线移到封装引脚与板级连线。反过来，若复用和引脚电气配置都正确，问题仍可能在UART自身的时钟、复位或发送条件，不能只反复改Pinmux。

一根引脚能承担多种用途，靠的是内部功能的选择和I/O电路的配合。把“谁产生信号、谁被选中、谁负责驱动”分开，才知道一次引脚配置改变了什么，也才能在Bring-up时把内部功能问题与引脚路径问题区分开。

---

# 16. DMAC模块验证的三个典型问题

> 来源：https://mp.weixin.qq.com/s/DBBUtTnboSRQQNhjRd624w
> 作者：芯想事珹
> update 2026/10/25 11 : 24

![](SoC相关知识_AI_assets/image-0057.gif)

一

前言

这篇文章复盘的是我在验证 DMAC 模块时遇到的三个典型问题。它们都不是单纯的 C 语法问题，也不是简单把寄存器按手册配置一遍就能解决的问题，而是 CPU、SRAM、DMAC、Cache 以及外设握手共同作用后暴露出来的系统级问题。通过这几个问题，我对 DMAC 验证的理解从“看配置是否写对”，逐渐转变为“确认数据是否真的经过了预期路径”。

二

地址选择错误导致程序无法完整执行

第一个问题发生在 DMAC 做 M2M 数据搬运时。最开始我选择 SRAM0 作为源端地址，SRAM1 作为目标端地址。表面上看，这两个区域都是存储器，CPU 可以访问，DMAC 也可以访问，因此我把它们当成普通数据区使用。但是仿真时发现 C 代码没有完整执行。最开始我认为是 case 代码太长，导致存放指令的空间不够，程序后半段没有跑完。

后来排查才发现，真正原因是 SRAM0 和 SRAM1 本身就是 CPU 的取指区域，里面存放的是 C 代码编译后生成的机器码。而我在 case 中执行源地址和目标地址初始化时，会向 SRAM0 和 SRAM1 连续写入数据，例如向 SRAM0 写入 0x12001200 加 index，向 SRAM1 写入 0。这个操作等于把 CPU 正在使用的指令区域重新写了一遍。CPU 后续再取指时，取到的已经不是原来的机器码，所以程序无法继续正确执行。

这个问题的现象很容易误导人，因为从 log 上看，程序确实启动过，前面的打印也可能已经出现，所以一开始会怀疑代码空间、链接脚本或者某条配置语句。但根因其实更直接：DMAC 验证使用的数据区域和 CPU 正在执行的指令区域冲突。最后我改用空闲的 SRAM2 作为 DMAC 验证区域，避开 CPU 取指空间，M2M case 才能稳定执行。这个问题给我的经验是，选择搬运地址时不能只看地址是否可访问，还要确认它当前是否承担取指、栈、数据段或其他关键功能。

三

DCache导 CPU没有读取真实SRAM

第二个问题出现在 M2M 搬运完成后的 check 阶段。按照代码逻辑，DMAC 完成搬运后，CPU 会从 SRAM2 的目标区域读取数据并逐项比较。如果 rdata 不等于 0x12001200 加 index，就打印 DATA ERROR。刚开始看到 check 错误时，我以为 DMAC 搬运失败了。

但进一步查看波形后发现，CPU 对 DMAC 的配置是正确的，源地址和目标地址初始化也完成了，DMAC 能够从源地址读取数据，并把数据写到目标地址。也就是说，DMAC 的读源写目的动作已经发生。真正异常的是最后 CPU check 时，波形上没有看到 CPU 从 SRAM2 目标地址发起真实读操作，这与代码中的 read\_u32(SRAM2 + 0x1000 + i \* 4) 不一致。

为了确认这个问题，我做了两个对比实验。第一个实验是 CPU 往 SRAM2 的 0xE00000 连续写 5 个数据，然后立刻读出来打印。打印结果是正确的，但 R52 M 口和 SRAM2 波形上只有写操作，没有真实读操作。第二个实验是用 DMA 往 SRAM2 的 0xE01000 搬数据，然后 CPU 再读这个地址。由于这个地址之前没有被 CPU 操作过，所以波形上能看到 R52 M 口和 SRAM2 上出现了读操作。

由此可以判断，如果 CPU 事先操作过同一段地址，后续再访问这段地址时，可能会在 CPU 内部完成，而不会实际访问 SRAM。后面确认这是 DCache 使能导致的。CPU 初始化目标区域时，数据进入内部缓存；DMA 后续虽然把真实 SRAM 覆盖成新数据，但 CPU check 时命中缓存，读到的仍可能是之前 CPU 写入的旧值。

这个场景下，目标 SRAM 的最终数据应该由 DMAC 决定，而不是由 CPU 初始化决定。因此需要禁用相关 DCache 或 share 文件中的对应逻辑。禁用后，波形上可以看到 DMA 搬运完成后 CPU 会重新访问真实 SRAM，check 结果也恢复正确。这个问题让我认识到，数据一致性验证不能只看 C 层打印，还要确认 CPU 最终读到的数据到底来自真实 SRAM，还是来自内部缓存。

四

外设搬运中握手号配置错误

第三个问题出现在存储器到外设以及外设到存储器的数据搬运中。之前我做的大多是 M2M，源端和目的端都是存储器，不需要考虑外设握手。第一次做 M2UART 和 UART2M 时，我沿用了 M2M 的思路，只重点配置地址、长度和传输方向，结果 DMAC 和 UART 之间的握手一直没有拉起。

后面查看 RTL，找到 dma\_req 的拼接关系，其中包含 spi\_dma\_tx\_req、spi\_dma\_rx\_req、uart\_dma\_tx\_req、uart\_dma\_rx\_req、i2c\_dma\_tx\_req 和 i2c\_dma\_rx\_req。根据这个顺序，我确认 M2UART 时目的端应该选择 UART TX 对应的握手号 3，UART2M 时源端应该选择 UART RX 对应的握手号 2。明确握手号后我重新配置，但波形中握手仍然没有拉起，说明还有配置位置错误。

继续查手册后发现，我把握手号配置到了错误的寄存器里。最开始我使用的是 DW\_axi\_dmac Channel x Configuration Register，但这个寄存器的存在条件要求 DMAX\_NUM\_CHANNELS 在 1 到 8 之间，并且 DMAX\_NUM\_HS\_IF 小于等于 16。当前硬件配置与该条件不匹配，所以这个寄存器并不是本工程中真正生效的握手号配置位置。实际应该使用 DW\_axi\_dmac Channel x Configuration Register 2 来配置源端和目的端握手号。

修改后，DMAC 和 UART 之间的握手信号能够正常拉起，M2UART 和 UART2M 仿真也能通过。这个问题说明，从 M2M 切换到 M2P 或 P2M 时，不能只关注地址和传输长度，还要确认外设请求信号、握手编号、寄存器存在条件以及当前硬件参数是否一致。外设搬运 case 的排查顺序应先看 dma\_req 是否进入 DMAC，再看握手号是否识别正确，最后再看 AXI 侧是否发生真实读写。

五

总结

这次 DMAC 验证中遇到的三个问题，本质上都和实际数据路径有关。第一个问题是数据搬运区域和 CPU 取指区域冲突，导致程序自身被覆盖；第二个问题是 DCache 让 CPU 读到了内部旧数据，而不是 DMAC 写入 SRAM 的新数据；第三个问题是外设搬运时握手号配置到了错误寄存器，导致 DMAC 和 UART 之间无法建立请求。

后续再写 DMAC case，我会先确认三件事：第一，源地址和目的地址是否安全，不会破坏 CPU 正在使用的空间；第二，CPU、DMAC 和 SRAM 的真实读写波形是否与 C 代码一致；第三，涉及外设时，握手号和寄存器配置是否符合当前硬件实现。只有这三点都确认后，软件打印出的 pass 或 fail 才真正有参考价值。

![](SoC相关知识_AI_assets/image-0058.png)

**END**

![](SoC相关知识_AI_assets/image-0059.jpg)

---

# 17. WFI与WFE：CPU在等什么，谁能唤醒它？

> 来源：https://mp.weixin.qq.com/s/za8vOHrO9hMrzkEwDfy7DQ
> 作者：芯片验证
> update 2026/10/25 11 : 32

假设固件在空闲循环里执行WFI，CPU却很快继续运行。它是根本没停下来，还是刚进入等待就被唤醒？仅凭程序走到了下一条指令，分不清这两种情况。

WFI（Wait For Interrupt）和WFE（Wait For Event）都是等待指令：前者主要等中断等唤醒事件，后者等事件。DMXAI芯片验证

执行了等待指令，不等于CPU真的进入低功耗状态；CPU恢复执行，也不等于一定进入了中断处理函数。要分别看等待条件、实际停留的状态和唤醒后的执行路径。本文以Arm A-profile处理器为例；其他架构的唤醒条件和低功耗实现不能直接照搬。

## 17.1 WFI等中断，为什么可能马上继续运行？

如果执行到WFI时，已有符合唤醒条件的请求待处理，处理器可能直接继续执行，未形成可观测的等待时间；复位、调试请求等也可能使等待结束。即使没有这些请求，WFI也不保证CPU会进入某一种固定的低功耗状态。

因此，在空闲循环中反复看到WFI被执行，不能据此判断CPU一直睡着。比如定时器频繁发出中断，CPU可能刚进入等待就被唤醒，再处理任务、回到循环。要判断省电效果，还得看实际驻留时间和系统的时钟、电源状态，而不是只数WFI执行了多少次。

WFI返回和进入中断处理函数是两件事。中断能否被CPU作为异常接管，还涉及屏蔽、优先级和路由等配置。看到程序越过WFI，要继续核对唤醒原因，不能直接认定某个中断服务程序已经运行。

## 17.2 WFE等事件，事件可以先到吗？

WFE还要看一个容易忽略的状态：Arm为每个处理器提供一个事件寄存器，用一位状态表示是否已有事件到达。另一个核执行SEV（Send Event）可以发送事件；符合条件的中断、定时器事件流等，也可能让WFE结束等待。

事件先到时，WFE会清除已置位的事件状态，直接继续执行；寄存器未置位时，处理器才可能暂停等待。这个寄存器不记录事件的来源和次数，软件也不能直接读取。

例如，一个核等待共享状态变化，另一个核更新状态后发出SEV。等待的核从WFE返回后，仍要重新检查共享状态。SEV让它有机会继续检查，不替它判断共享状态，也不会自行触发中断处理函数；共享数据的可见性还要满足相应的同步规则。

## 17.3 CPU暂停后，硬件在做什么？

WFI和WFE等的条件不同，但只有CPU确实停在等待状态，才能利用这段空闲时间减少核心活动。一些处理器会在处理完必要的在途操作后门控核心内部的大部分时钟，同时保留识别唤醒请求所需的逻辑和状态。

这能减少动态功耗，但供电可能仍然保持；是否进一步关闭电源域，由平台电源管理设计决定。核心等待期间，定时器、外设、中断控制器或其他处理单元也可能继续运行。唤醒路径必须在相应低功耗状态下保持可用，CPU才能按预期恢复执行。

## 17.4 睡不下去与醒不过来，分别查什么？

如果CPU总是很快越过WFI，先看是否持续存在唤醒请求，再查定时器和外设请求是否过于频繁；如果是WFE，先考虑事件寄存器是否已经置位。平台若提供核心待机状态或驻留计数，可以用它们核对是否进入等待、停留了多久；系统功耗变化只能作为辅助线索，不能单独证明某个核心进入了目标状态。单步调试时的现象，也不宜直接当作正常运行时的驻留时间。

如果CPU进入等待后迟迟不继续执行，就沿唤醒路径查：事件或中断源是否产生，请求有没有到达目标核，相关时钟和供电是否在等待期间保留。对WFI，还应把“等待是否解除”与“中断是否进入处理函数”分开；对WFE，先确认事件能否送到目标核，返回后再检查共享条件。把进入等待与离开等待分别核对，才能定位问题是在等待条件、低功耗控制、唤醒请求，还是后续处理。

---

# 18. 五分钟了解BootROM：芯片启动的“硬件保证”

> 来源：https://mp.weixin.qq.com/s/OXtd0fq0KlRsPlyMVqDI9g
> 作者：小白羊
> update 2026/10/25 11 : 34

在嵌入式世界里，BootROM是一个常被提及却容易被误解的概念。很多人以为它和 Flash中代码 一样，是“写进去的数据”。其实不然，BootROM 是在芯片制造阶段就被固化的电路，是 CPU 上电后能执行的第一段代码(整个系统启动流程请看[三分钟讲清 SoC 的系统启动流程](https://mp.weixin.qq.com/s?__biz=MzY5NjQyMTE0OQ==&mid=2247483754&idx=1&sn=7a8b74d76f737cdf4a334156e119cbc3&scene=21#wechat_redirect))。

---

## 18.1 BootROM 是什么？

BootROM，全称 Boot Read-Only Memory。顾名思义，它是一段只读存储器，里面放着芯片启动所需的最小程序。它具有硬件和软件双重属性。

1、从软件视角看，它是代码:

- 有入口地址
- CPU 会取指执行
- 有逻辑流程（初始化、加载下一阶段、验证签名等）

2、从硬件视角看，它是电路:

- 存储单元的 0/1 是通过金属布线或熔丝决定
- 不能擦写、不能更新
- 属于芯片的一部分，与 Flash、SRAM 等不同

因此 BootROM 是一个“代码以硬件形式存在”的东西。

正因为它是硬件电路的形式存在，所以它有如下特点：

- 不可更改：不像 Flash 可以擦写，BootROM 在出厂时就固定了。
- 安全可信：作为启动链的第一环，它必须保证不被篡改。
- 功能有限：只负责最小初始化和加载下一阶段的 Bootloader。

---

## 18.2 它是怎么固化的？

BootROM 的固化方式主要有两种：

- Mask ROM：在芯片光刻时，直接通过金属布线决定每个存储单元的 0/1。换句话说，程序的二进制数据就是电路的布线图。
- OTP ROM：通过熔丝烧断或导通来固定某个bit的0/1，一次性写入后不可更改。

这意味着 BootROM 的每一位都是在硅片物理结构里“硬连线”的，不存在后期写入的过程。

> 看到这里你能想象BootROM代码的存在形式了吧? 就是在一块集成电路中，存储单元电路的连通/断开决定了该存储单元Bit的0/1，大量的存储单元按照BootROM 的二进制内容排布，就完成软件代码到硬件电路的映射（固化）。

BootROM的固化和Flash程序的烧录([芯片工厂的烧录：五分钟理解程序如何进入硅片](https://mp.weixin.qq.com/s?__biz=MzY5NjQyMTE0OQ==&mid=2247483748&idx=1&sn=50dbb61c6f6fe8959de6f9ab67aab749&scene=21#wechat_redirect))是不一样的，可以区分了解。

---

## 18.3 BootROM 的作用

1、固定入口地址：芯片复位后，CPU 的程序计数器PC在不同架构下可能通过复位向量或固定地址跳转到 BootROM 的起始地址，准备读取第一条指令。

2、最小初始化：设置时钟、堆栈指针，准备好基本运行环境。

3、加载 Bootloader：决定从 Flash、SD 卡、UART 等介质加载更大的启动程序。

4、安全验证：在安全启动场景中，BootROM 内置公钥，用来校验后续代码签名。

---

## 18.4 总结

BootROM 并不是“写进去的数据”，而是芯片制造时通过光刻或熔丝固化的电路。它是 CPU 上电后能执行的第一段程序，是整个系统启动的硬件保证。理解这一点，你就能看清嵌入式世界的底层逻辑：软件最终都要落到硬件的高低电平，而 BootROM 是最原始、最不可动摇的那一层。

## 18.5 预告

篇幅所限，CPU读取/执行第一条指令放下一篇文章

---

# 19. 芯片-Bandwidth/Latency 等性能指标如何计算？怎么理解？数字IC面试常见问题-一文讲透-2

> 来源：https://mp.weixin.qq.com/s/OtpzNohaPLVInUjT-HdUqg
> 作者：芯片offer收割机
> update 2026/10/25 11 : 37
> **已截图**

## 19.1 为什么增加 Outstanding 可以提高 Bandwidth？

假设：

AXI Width = 256 bit = 32 Byte

Burst Length = 16

Memory Latency = 100 cycles

一个 Burst 可以传输：

32 Byte × 16

= 512 Byte

如果 Master 只能：

Outstanding = 1

那么行为可能类似：

Request   ←──── 100 cycles ────→   16 beats data

Request   ←──── 100 cycles ────→   16 beats data

大量时间都在等待。

粗略来看：

100 cycle 等待

+

16 cycle 数据传输

只有：

16 / 116

≈ 13.8%

时间真正用于 Data Transfer。

所以 Bandwidth Utilization 很低。

## 19.2 如果 Outstanding = 8 呢？

Master 可以连续发：

REQ0

REQ1

REQ2

REQ3

REQ4

REQ5

REQ6

REQ7

这些请求一起在 DDR / NoC 系统里面处理。

于是：

             R0

             ↓

             R1

             ↓

             R2

             ↓

             R3

             ↓

Data Channel  一直在传输着，没有空闲下来，多个 transaction 可以把等待时间隐藏起来。

所以：

Outstanding 的一个重要作用就是隐藏 Latency。

这也是SOC性能设计中的一个核心思想：

Latency 难以继续降低时，就通过增加并行请求来隐藏 Latency。

## 19.3 AXI Burst 为什么能提高性能？

AXI 支持 Burst。

比如：

ARLEN = 15

表示：

16 beats

如果：

Data Width = 256 bit

那么一个 Burst 搬的数据：

16 × 32 Byte

= 512 Byte

只需要发一次 Address Transaction：

ARADDR

后面连续返回：

R0

R1

R2

...

R15

所以：

Address overhead ↓

Continuous data transfer ↑

Bus utilization ↑

Bandwidth ↑

## 19.4 短 Burst 和长 Burst 有什么区别？

假设要传输：

1024 Byte

如果每次只传：

1 beat = 32 Byte

需要：

1024 / 32

= 32 transactions

也就是大量：

AR

R

AR

R

AR

R

...

Address Channel 会非常忙。

如果：

Burst Length = 16

每个 transaction：

16 × 32 Byte

= 512 Byte

那么 1024 Byte：

1024 / 512

= 2 transactions

就可以完成。

因此对于连续大块数据：

适当增加 Burst Length 通常有利于提高有效带宽。

但不是 Burst 越长永远越好。

因为还要考虑：

QoS

Arbitration

Buffer Size

4KB boundary

其他 Master 的等待时间

DDR access pattern

## 19.5 AXI Throughput 是什么？

Throughput 可以理解成：

单位时间完成多少 Transaction，或者完成多少 Beat。

因此 AXI Throughput 必须说明统计对象。

例如：

1 transaction / 20 cycles，是一种 Throughput。

也可以统计：

0.8 beat / cycle

如果：

Data Width = 32 Byte

Frequency = 1 GHz

那么：

0.8 beat/cycle×32 Byte/beat×1 GHz= 25.6 GB/s

这时候它又可以转化成：

Effective Bandwidth。

所以 Throughput 和 Bandwidth 有关系，但是关注角度不同：

Throughput  关注：每秒完成多少个任务

Bandwidth   关注： 每秒搬多少 Byte

## 19.6 AXI VALID/READY 是性能分析的重点

AXI 最核心的机制之一就是：VALID / READY handshake

只有：VALID && READY

才发生 transfer。

因此看到性能低的时候，可以直接统计：

VALID READY

假设：

VALID = 0

READY = 1

意味着：

发送方没有数据。

可能是：

Master 数据生成不够快，上游计算慢，FIFO empty，DDR 没有数据返回

如果：

VALID = 1

READY = 0

意味着：

接收方接不下。

这就是：

Backpressure（反压）。

可能因为：

FIFO full，Slave busy

NoC 调度不过来，

DDR controller busy

下游处理不过来

如果：

VALID = 1

READY = 1

说明：

有效传输

所以 AXI 性能分析非常适合统计：

Transfer Cycle = VALID && READY

Stall Cycle = VALID && !READY

NOC 的性能统计公式也是基于这个 VALID READY 来进行区分。

## 19.7 用 AXI 信号直接计算 Utilization

假设观察：

1000 cycles

其中：

RVALID && RREADY = 700 cycles

那么 Read Data Channel Utilization：

700 / 1000

= 70%

如果：

AXI Width = 256 bit

Clock = 1 GHz

Peak Bandwidth：

32 GB/s

那么粗略的 Effective Bandwidth：

32 GB/s × 70%

= 22.4 GB/s

这就是实际项目中非常有用的性能分析方法。

## 19.8 Backpressure 对性能有什么影响？

例如：

Cycle         1 2 3 4 5 6 7 8

RVALID     1 1 1 1 1 1 1 1

RREADY    1 1 0 0 0 1 1 1

Transfer  ✓ ✓ × × × ✓ ✓ ✓

这里 Slave 明明一直在给数据：RVALID = 1

但是 Master：RREADY = 0

导致三个 cycle 没有 transfer。

这三个 cycle 就是：Backpressure Stall

如果这种情况很多：

Effective Bandwidth ↓

所以性能优化方向应该去找：

为什么 RREADY 拉低？

可能进一步定位到：

RREADY ↓

   ↓

RX FIFO Full

   ↓

下游消费数据太慢

   ↓

Compute Unit Stall

这样就从一个 AXI 性能现象一路找到了真正的瓶颈。总而言之，从发生反压的地方往前推。

#数字ic#芯片设计#芯片验证#ic设计#ic验证#秋招#华为#海思#数字芯片#求职辅导

---

# 20. 同一套设计，芯片为什么还要分速度档？

> 来源：https://mp.weixin.qq.com/s/LCV0GmzRnq4fKH1-Oc_EKQ
> 作者：芯片验证
> update 2026/10/25 11 : 37

同一版图制造出来的芯片，电路连接并没有因为速度档不同而改变。可看器件资料时，我们仍会遇到不同档位：有的能满足更高的时钟要求，有的只能按较低的规格使用。为什么设计一样，性能却不能只定一个数？

原因是制造出来的每颗芯片，电气特性并不完全相同。工艺波动会影响晶体管和互连的延迟；制造商再依据产品表征、测试筛选和规格策略，把符合不同要求的芯片归入相应档位。这不意味着逐颗测出所有内部路径的极限频率。

速度档不是给同一颗芯片切换的“加速开关”，而是制造商在规定工作条件下，对这一档器件时序性能作出的规格承诺。DMXAI芯片验证

## 20.1 设计没变，延迟为什么会变？

我们可以盯住一条寄存器到寄存器的路径。时钟沿到来后，数据经过组合逻辑和连线，必须及时到达下一级寄存器，留出所需的建立时间。若路径延迟太长，就得放宽时钟周期，否则这条路径无法满足时序。

同一套版图能规定晶体管和连线怎么布置，却不能让每颗裸片的制造结果分毫不差。器件特性的微小差异叠加到路径上，会让不同裸片的实际延迟出现差别。于是面对同一个目标周期，A芯片可能有余量，B芯片可能没有；把周期放宽，B也可能满足要求。

这只是说明分档原理的例子。真正的速度规格不能靠室温下跑通一条路径来确定，芯片还有大量的不同路径，供电电压和工作温度变化也会改变时序表现。器件必须在其规格规定的条件范围内满足相应要求。

## 20.2 速度档究竟分的是什么？

速度档对应的是器件可保证的时序性能，不直接等于任意设计能运行的时钟频率：具体能跑多快，还取决于设计中的路径和约束。

以FPGA为例，假设同一份已实现的设计保持时钟约束不变，只切换时序分析使用的速度档模型。一条路径在较快档位下的建立时间余量为+0.2ns，换成较慢档位的模型后变为-0.1ns，报告便会出现建立时间违例（Setup Violation）。数字只是示意；负余量表示该路径在所选模型和约束下未通过时序检查，不代表逻辑功能改变，也不是对实物故障的直接观测。

还要留意档位旁边的条件：工作电压、温度范围，以及某些产品单独规定的功耗筛选。它们可能共同出现在器件规格中，却不能都简单理解成“频率越高，档位越好”。具体档位能保证什么，要看该系列的数据手册，而不能只凭型号后缀猜测。

## 20.3 低速档就是“没做好的芯片”吗？

答案是否定的。只要器件满足对应档位的功能和性能规格，它就是该档位的合格产品。较低速度档也不等于有功能缺陷，更不意味着拿到手的每颗芯片在室温下都一定跑不到更高频率。

反过来，个别样片在某个电压、温度下超出标称档位运行，也不能把这个结果当作整批器件在全工作范围内的保证。档位标签并不标明单颗芯片的真实极限。

## 20.4 设计时该怎么用这张“档位标签”？

选型时先看目标频率、接口时序和工作条件，再确认目标档位的规格能否覆盖它们。上面的模型切换只用于说明档位差异；真正更换目标FPGA后，还要按目标器件重新实现和检查时序。原型板上用较快档位跑通，不能代替对最终档位的检查。

对什么话题感兴趣，留言告诉我们。优先安排您感兴趣的话题。

---

# 21. 芯片看门狗为什么能防止系统假死

> 来源：https://mp.weixin.qq.com/s/sotHAsFMOtfmXbiTfyN2mg
> 作者：芯想事珹
> update 2026/10/25 11 : 38

![](SoC相关知识_AI_assets/image-0060.gif)

![](SoC相关知识_AI_assets/image-0061.png)

![](SoC相关知识_AI_assets/image-0062.png)

![](SoC相关知识_AI_assets/image-0063.png)

**01**

**从硬件倒计时到系统级故障恢复**

设备仍然通电，指示灯也亮着，界面却不再更新；按键没有反应，通信报文停止，控制任务也不再执行。这类现象通常被称为系统假死。处理器可能仍在运行，只是程序已经陷入死循环、死锁、异常中断或无法结束的等待流程。对于无人值守设备，等待工作人员手动断电并不是可靠的恢复方案。

看门狗定时器是嵌入式系统常用的故障监督模块。它通过独立硬件持续计时，要求软件在规定时间内完成健康检查并执行喂狗操作。如果系统没有按时提交这份健康证明，看门狗就会产生中断、不可屏蔽中断或复位请求。严格地说，看门狗无法阻止软件缺陷，也不能保证系统永远不出错；它的价值在于缩短失控状态持续的时间，并把设备重新带回一个可以管理的状态。

**02**

**系统为什么会进入假死状态**

嵌入式程序通常需要长期运行。主循环、实时操作系统任务、中断服务程序和外设驱动共同维持设备功能，其中任何一个关键环节失去进展，都可能让系统表面在线、实际失效。假死的危险之处在于，电源和时钟可能仍然存在，普通的在线检测未必立即发现问题。

**程序进入无法退出的执行路径**

最直接的情况是程序进入死循环。例如，代码一直等待某个状态位置位，而硬件由于连线、配置或外部条件异常永远不会给出响应。如果这段轮询没有超时退出条件，CPU会不断读取同一个寄存器，其他业务无法继续。类似问题也可能由错误的循环条件、损坏的变量或异常跳转造成。

**任务阻塞与资源死锁**

在实时操作系统中，多个任务可能共享互斥锁、队列、存储器和通信资源。如果任务甲占有资源一并等待资源二，而任务乙占有资源二又等待资源一，两个任务就会互相阻塞。此时调度器可能仍在运行，低优先级任务甚至还能输出少量日志，但关键控制链路已经停止。单纯观察CPU是否仍在执行指令，无法判断系统是否健康。

**中断风暴与内存破坏**

如果电平型中断源没有被正确清除，处理器可能刚退出中断服务程序就再次进入同一个中断，主任务长期得不到调度。数组越界、野指针和栈溢出则可能破坏任务控制块、返回地址或外设配置。某些错误会立即触发处理器异常，另一些错误会让程序继续运行一段时间，最终表现为通信停止或控制输出不再更新。

**03**

**看门狗如何判断系统失去进展**

看门狗通常包含计数器、时钟源、控制寄存器、喂狗接口和超时响应逻辑。软件配置超时时间并使能看门狗后，计数器开始运行。正常程序必须在计数器到达边界之前写入规定的键值或执行特定写入序列，使计数器重新装载。工程上把这个动作称为喂狗。

看门狗不需要理解业务代码，也不知道系统正在采集温度还是控制电机。它只观察一个可验证的时间约束：软件是否在限定时间内走完预期流程，并到达被授权的喂狗点。如果程序卡在前面的任何关键步骤，喂狗动作就不会发生，计数器最终超时。

![](SoC相关知识_AI_assets/image-0064.png)

硬件独立性是这套机制能够发挥作用的基础。如果监督逻辑只是另一个普通软件任务，那么调度器停止、全局中断关闭或CPU跑飞时，监督任务也可能一起失效。硬件看门狗在自己的时钟域内计数，即使主程序无法继续执行，它仍有机会到达超时点并发出复位请求。实际芯片是否使用完全独立的时钟和电源域，需要结合具体设计确认。

**04**

**门狗超时后系统如何恢复**

不同芯片对超时事件的处理方式不同。简单设备可能在计数器归零后直接复位处理器；功能更完整的看门狗往往支持分阶段响应。第一阶段先产生中断或不可屏蔽中断，让软件保存必要现场；如果系统在第二个时间窗口内仍未恢复或清除事件，硬件再发出复位请求。

**中断用于留下故障证据**

如果处理器仍有能力执行异常处理程序，超时中断可以保存当前程序位置、任务状态、错误寄存器、通信状态和最近的事件记录。这些数据对复现偶发故障很重要。不过，中断处理必须短小，不能依赖已经可能损坏的复杂服务，也不能在其中长时间打印日志。中断只是一次有限的取证机会，不应取代最终的硬件恢复路径。

**复位用于返回已知状态**

当栈、调度器或关键外设已经失控时，继续依赖原有软件状态进行恢复并不可靠。复位可以重新初始化处理器、总线和外设，使系统从定义明确的入口重新启动。芯片可能提供外设局部复位、处理器复位和全系统复位。复位范围越大，恢复越彻底，但运行现场和业务连续性受到的影响也越大。工程设计需要在故障隔离、恢复时间和数据保留之间权衡。

**启动代码必须识别看门狗复位**

重新启动并不等于问题已经解决。启动程序应尽早读取复位原因寄存器，判断本次启动是否由看门狗触发，并读取上一次保存的故障现场。如果设备连续多次因同一原因复位，应增加失败计数并进入降级模式，而不是无限重复启动流程。否则设备会陷入启动、卡死、复位、再次卡死的循环，表面上一直重启，实际功能仍不可用。

**05**

**普通看门狗与窗口看门狗**

普通看门狗主要限制最长喂狗间隔。只要软件在超时之前完成喂狗，硬件通常不会关心喂狗发生得太早还是太频繁。这种方式适合结构简单、任务周期变化较大的系统，但它无法识别一类特殊错误：程序跑飞后恰好落入喂狗代码，并以异常频率持续写入看门狗。

窗口看门狗增加了最早允许喂狗的时间。一个计时周期被划分为禁止窗口、允许窗口和超时边界。软件过早喂狗，说明程序可能跳过了正常业务流程；软件过晚喂狗，则说明任务可能阻塞或执行时间严重超标。只有在允许窗口内完成喂狗，才被视为一次有效的健康证明。

![](SoC相关知识_AI_assets/image-0065.png)

![](SoC相关知识_AI_assets/image-0066.png)

**06**

**喂狗必须代表系统真的健康**

看门狗能否发现问题，很大程度上取决于喂狗条件。如果软件在一个独立定时中断中无条件喂狗，即使通信任务已经停止、传感器数据不再更新、控制算法也没有输出，看门狗仍会认为系统正常。这样的设计只证明喂狗代码还能运行，无法证明设备功能完整。

**不要让每个任务都直接操作看门狗**

多个任务都拥有喂狗权限时，任何一个仍在运行的非关键任务都可能掩盖其他任务的故障。更稳妥的方式是由健康管理模块统一控制看门狗。各关键任务在完成本周期工作后提交健康标志，健康管理模块检查所有标志、错误状态和时间戳，只有条件全部满足时才执行喂狗。下一周期开始前还应清除旧标志，防止上一次的成功状态被重复使用。

![](SoC相关知识_AI_assets/image-0067.png)

**健康条件应当可以验证**

健康标志不能只是任务主动写入一个固定值。它应与可观察的业务进展绑定。例如，通信任务可以检查接收队列是否持续处理、链路是否在允许的离线时间内；采集任务可以检查数据时间戳是否更新、数值是否通过基本合理性检查；控制任务可以确认本周期输入、计算和输出已经依次完成。健康条件越具体，看门狗越不容易被形式化喂狗绕过。

**喂狗周期要覆盖最坏执行情况**

健康管理模块不能只按平均执行时间设计。Flash擦写、总线竞争、高优先级中断、通信重试和极端温度都可能拉长任务周期。设计人员需要测量或估算最坏执行时间，并为合法抖动保留余量。余量过小会造成误复位，余量过大则会延迟故障暴露。窗口看门狗还需要同时确定最早和最晚喂狗边界。

**07**

**软件内部超时与看门狗如何配合**

看门狗是系统级兜底机制，不应成为每个软件错误的第一处理手段。驱动等待硬件状态时应设置局部超时，通信协议应有重试次数，任务等待队列或信号量时也应有退出策略。局部超时能够提供更精确的错误位置，并允许软件在不复位整个系统的情况下恢复。

合理的恢复顺序通常是先处理局部故障，再升级到模块复位，最后才由看门狗触发系统复位。例如，串口接收超时后，驱动可以清理FIFO并重新初始化串口；如果串口恢复失败，健康管理模块停止认可通信任务；如果关键通信长期没有恢复，系统最终停止喂狗并进入看门狗复位流程。这样既避免轻微错误导致频繁重启，也能保证严重故障不会无限持续。

**08**

**如何设置可靠的超时时间和喂狗窗口**

看门狗时间参数必须来自任务时序，而不是凭感觉填写一个较大的数。设计时需要列出关键任务的正常周期、最坏执行时间、调度延迟、允许的通信等待时间以及可能发生的高优先级中断占用。对于有实时操作系统的设备，还应考虑任务优先级反转和临界区长度。

假设关键控制任务每20毫秒运行一次，最坏执行需要8毫秒，调度和中断最多额外延迟12毫秒，健康管理任务每10毫秒检查一次。看门狗的最晚喂狗边界必须大于这些延迟可能形成的合法上限，同时还要满足系统对故障恢复时间的要求。具体数值应通过时序测量、压力测试和边界条件验证，而不能直接照搬其他项目。

系统启动阶段也需要单独考虑。启动代码可能需要校验存储器、加载配置或等待外设稳定，耗时远大于正常任务周期。常见做法是在完成必要初始化后再开启看门狗，或者在启动阶段使用专门的较长超时时间，进入正常运行后再切换到更严格的窗口。前提是芯片允许相应配置，并且切换过程不会留下失控空档。

**09**

**复位原因与故障现场如何保存**

看门狗让设备重新运行，但如果每次复位都丢失现场，工程师只能看到设备偶尔重启，无法解释原因。启动程序应读取芯片提供的复位状态寄存器，并区分上电复位、外部复位、软件复位、电源异常和看门狗复位。读取后如何清除状态必须遵循芯片规格，避免错误操作抹掉证据。

故障记录应尽量精简且可在异常条件下完成。常见信息包括复位原因、连续复位次数、当前任务编号、程序计数位置、关键错误寄存器、通信状态和最近一次成功喂狗时间。记录区域可以选择备份寄存器、保留内存或具备掉电保存能力的存储介质。若使用Flash，还要考虑写入时间、寿命和断电中断写入造成的数据完整性问题。

连续复位计数能够帮助系统识别恢复失败。如果设备在短时间内多次发生看门狗复位，可以进入安全模式，关闭非必要功能、恢复默认配置、停止危险输出，并等待远程诊断或人工维护。对于控制类设备，安全模式下的输出状态应在系统安全分析阶段明确，而不能由应用程序临时决定。

**10**

**看门狗验证不能停留在寄存器读写**

确认看门狗寄存器能够读写，只能证明软件可以访问模块，不能证明超时链路、复位链路和恢复流程有效。完整验证需要主动构造故障，观察硬件是否在预期时间产生状态变化，并确认软件重新启动后能够识别复位原因。对于窗口看门狗，还要分别覆盖过早喂狗、窗口内喂狗和超时未喂狗。

**验证正常运行路径**

首先应确认看门狗启动后计数方向和周期符合配置，软件在允许时间内喂狗后计数器重新装载，正常业务不会误触发中断或复位。测试需要覆盖系统负载较高、通信重试和耗时操作等合法慢路径，验证时间余量是否足够。

**验证异常路径**

测试可以故意停止某个关键任务的健康上报，或者让驱动等待一个不会到来的事件，从而确认健康管理模块是否停止喂狗。随后检查超时状态、中断信号、复位请求和复位后的状态。若芯片支持两阶段超时，还应确认第一次中断与最终复位之间的时间关系，并检查故障记录是否在第二阶段之前完成。

**结合日志和波形确认时序**

软件日志可以说明程序观察到了哪些状态，却难以证明复位脉冲宽度、跨时钟域同步和超时边界是否准确。芯片验证阶段通常需要结合波形检查看门狗时钟、计数器、喂狗写入、原始中断、屏蔽后中断、复位请求和系统复位信号。只有软件自检、仿真错误检查和关键波形相互一致，才能确认完整链路按设计工作。

![](SoC相关知识_AI_assets/image-0068.png)

**11**

**工程中常见的错误做法**

第一种错误是把喂狗放进固定定时中断，并且不检查任何业务状态。这会让看门狗只能监督定时中断本身。第二种错误是允许多个任务直接喂狗，只要其中一个任务还在运行，其他关键功能的故障就可能被掩盖。第三种错误是把超时时间设置得极长，只为了避免调试阶段频繁复位，最终导致正式运行时故障暴露过慢。

另一个常见问题是只关注复位是否发生，却忽略复位后的状态恢复。某些外设不一定与处理器同时复位，缓冲区、通信链路或外部设备也不会自动恢复。启动代码必须清理可能遗留的状态，并判断当前是冷启动还是故障恢复启动。否则看门狗复位可能只把系统带回同一个错误条件。

调试环境同样需要明确策略。处理器停在断点时，看门狗可能继续计时并复位系统。开发人员可以使用芯片提供的调试暂停功能，或在受控调试版本中采用专门策略，但不能让量产软件长期关闭看门狗。调试配置与正式配置应有清晰边界，并纳入发布检查。

**12**

**看门狗真正解决的问题**

看门狗无法消除死循环、内存越界和死锁，也无法替代驱动超时、任务监控和错误处理。它解决的是另一个问题：当软件已经无法可靠地判断和修复自身状态时，系统仍然保留一条由硬件控制的恢复路径。

一套有效的看门狗机制需要明确监督对象，集中管理喂狗权限，把健康条件绑定到真实业务进展，依据最坏执行时间设置窗口，并在复位前后保存足够的故障信息。验证时还要故意制造异常，确认从计数超时到中断、复位、重启和安全模式的完整路径。做到这些，看门狗才能成为系统可靠性设计的一部分，而不是一个只在寄存器里被打开的计时器。

**END**

![](SoC相关知识_AI_assets/image-0069.jpg)

---

# 22. MBIST与BISR：芯片里的SRAM如何自测与修复？

> 来源：https://mp.weixin.qq.com/s/H40Hgm_c9rAxMplW_-h2qw
> 作者：芯片验证
> update 2026/10/25 11 : 39
> **已截图**

假设量产测试发现，一颗芯片的片上SRAM在某个地址读回了错误数据。整颗芯片是否因此不能用？要回答这个问题，先分清两件事：测试怎样发现故障，以及设计中有没有留下绕开故障的办法。

MBIST负责按测试算法读写SRAM，找出测试覆盖范围内的故障；BISR则在具备冗余资源和修复通路时，用备用资源绕开可修复的缺陷。测出了问题，并不等于一定能修好。DMXAI芯片验证

## 22.1 MBIST怎样测出异常？

MBIST是Memory Built-In Self-Test，即存储器内建自测试。芯片中加入测试控制逻辑后，可以让它通过测试访问通路控制SRAM的地址和读写操作，而不必依赖CPU逐个地址运行测试程序。测试可以由外部测试设备发起，也可以按芯片设计在启动等阶段发起；“自测试”说的是测试逻辑建在芯片内，不代表它会在任何时候自动运行。

以常见的March类测试为例，控制逻辑按规定顺序遍历地址，写入测试数据，再读出并与期望值比较；后续还会改变数据和访问顺序。比如某处预期读回1却读到0，控制逻辑便记录失败。反复切换数据和访问顺序，是为了让单次写入、读回难以暴露的故障显现出来。不同算法针对的故障模型不同，除了存储单元无法正确保持或翻转，地址译码及单元间相互影响也可能在测试中暴露。一次读回错误只是故障线索，不能仅凭它断定某一个物理存储单元已经损坏。

这里的测试会改写SRAM内容。若在运行中的系统执行这类测试，就要先处理正在使用的数据和访问；也有专门设计的非破坏性测试方案。具体何时测试、测试哪块SRAM，由芯片的测试架构决定。

## 22.2 BISR修的不是坏掉的单元

发现故障后，若想通过BISR继续使用这块SRAM，就需要可用的修复资源。常见做法是在SRAM宏中预留备用行或备用列，并设计相应的选择电路。BISR是Built-In Self-Repair，即内建自修复；它根据故障分析得出的配置改变后续访问的映射，而不是把损坏的存储单元恢复原状。

假设某块SRAM预留了一条备用行，测试发现某条普通行存在故障。片上冗余分析（BIRA，Built-In Redundancy Analysis）判断备用行能否覆盖故障，并确定替换关系；随后，访问故障行的请求被切换到备用行。这个例子里，故障行仍然存在，只是不再承担正常存储。如果故障分布需要两条备用行，而设计只留了一条，BISR也无法凭空增加修复能力。

修复配置不一定要永久保存在芯片内。硬修复（Hard Repair）可把量产时确定的替换关系写入eFuse等非易失存储，上电时再加载；软修复（Soft Repair）可在上电后重新测试和分析，把本次的替换关系写入易失修复寄存器。无论采用哪种方式，都要在相关SRAM投入正常使用前完成映射配置。修复后还需复测，确认映射后的SRAM满足要求。

## 22.3 测试通过与修复成功，各说明什么？

MBIST通过，表示这块SRAM在所用算法和测试条件下没有检出目标故障，不是对所有故障、所有运行条件的无限保证。BISR修复成功，表示已有缺陷被当前冗余方案覆盖，也不代表后续出现的新故障一定还有资源可用。

这与我们之前讨论的ECC也不是同一件事：ECC侧重在读写数据时检测或纠正特定错误；MBIST主动施加测试序列寻找故障；BISR则在硬件预留允许时绕开缺陷。看一块SRAM能否“测完继续用”，要依次看测试发现了什么、故障能否被冗余覆盖，以及修复后的复测结果。

我们持续分享芯片设计、验证、FPGA原型验证和Bring-up中的具体问题，也会根据读者关心的主题安排后续内容。

---

# 23. 有了 Cache，AI SoC 为什么还要专门留一块 SRAM？

> 来源：https://mp.weixin.qq.com/s/YTWaxBnQSo6JQL9Ud2_vAQ
> 作者：烓围玮未
> update 2026/10/25 11 : 40

> 从真实 workload 出发，讲清楚现代 SoC 为什么这样设计。 芯片设计进阶之路（x\_chip）｜系统架构 · 数据路径 · 性能瓶颈 · 软硬件协同 本文要回答：有了 Cache，AI SoC 为什么还要专门留一块 SRAM？

如果把一颗 AI SoC 的框图摊开，经常会看到一个有点奇怪的现象。

CPU 有 Cache。

NPU 周围可能也有 Cache。

但到了 NPU 旁边，架构师往往还是会专门留出一块甚至多块 SRAM。

这不是一块不起眼的小 Buffer。

在很多 AI 芯片里，它可能直接影响一次计算能装下多大的 Tensor、数据能复用多少次，甚至决定 NPU 最后能跑出多少有效性能。

问题是：

**Cache 不就是干这件事的吗？**

把最近要用的数据留在片上，需要的时候直接访问，少跑一次 DDR。

既然 Cache 已经可以自动帮我们管理数据，为什么还要再花宝贵的芯片面积，放一块需要 Compiler、Runtime 甚至 DMA 一起操心的 SRAM？

更奇怪的是，这块 SRAM 有时候看起来还没有 Cache“聪明”。

Cache 会自动判断数据是否命中、什么时候装入、什么时候替换。

而这类 Local SRAM 或 Scratchpad，很多数据什么时候进来、放在哪里、什么时候能覆盖，反而要提前安排。

看起来像是技术倒退了：

> **硬件已经能自动管数据，为什么 AI SoC 又把一部分控制权交回给软件？**

答案就在 Cache 和 Scratchpad 最本质的区别里。

---

## 23.1 区别不在 SRAM，而在谁拥有控制权

这里首先要澄清一个很容易产生的误解。

Cache 和 Scratchpad 并不是“SRAM 和另一种存储器”的区别。

很多 Cache 的 Data Array，本身就是用 SRAM 实现的。

真正重要的不是存储单元是什么，而是：

> **谁决定哪些数据待在这里。**

对于 Cache，主要由硬件在运行时做决定。

程序给出一个地址，Cache 去判断数据在不在。

命中了，直接使用。

没有命中，就从更远一级的存储层级取回来；空间不够时，再决定哪些 Cache Line 被替换出去。

如果说得直观一点：

> **Cache 根据已经发生的访问，动态判断哪些数据接下来还值得留下。**

它最大的价值不只是“快”，而是：

**软件不用提前知道未来。**

程序只管访问地址。

至于这一刻数据命中哪一级 Cache、还是需要继续访问更远的存储，大多数时候不需要应用本身安排。

当然，这并不代表软件对 Cache 完全没有影响。Prefetch、访问布局、缓存策略配置都能改变命中效果。这里说的“硬件管理”，是指常规命中、填充和替换主要在运行时由缓存硬件执行。

所以 Cache 做了一笔很重要的交换：

> **用硬件复杂度，换软件的通用和简单。**

而 Scratchpad 走的是另一条路。

在本文讨论的这类显式管理 Scratchpad 中，什么数据进来、什么时候进来、放在哪一段空间、什么时候可以被下一批数据覆盖，都可以由 Compiler、Runtime、Firmware 以及 DMA 调度机制显式安排。

这里的“软件”也不一定是程序员手写代码。

它更像是一整套软件栈共同决定：

**Tiling、Placement、Lifetime、DMA Schedule。**

于是两种思路的区别就清楚了。

**Cache：硬件动态管理数据。**

**Scratchpad：软件栈显式规划数据。**

![图 1｜管理权对比](SoC相关知识_AI_assets/image-0070.png "图 1｜管理权对比")

*图 1｜Cache 和 Scratchpad 的核心差别，不是底层是否使用 SRAM，而是数据驻留主要由谁决定。*

---

## 23.2 AI workload 为什么值得这么麻烦？

如果软件自己管理数据这么复杂，为什么 AI 芯片还愿意这样做？

关键在于：

**很多 AI 计算暴露出了比通用程序更多的可预测信息。**

想象 CPU 正在运行一个复杂应用。

下一条分支往哪里走，某个指针最终指向哪个对象，哪个线程下一刻被调度，都可能只有运行到那一刻才知道。

这种访问行为很难提前规划。

Cache 非常擅长处理这种场景。

软件不知道未来会访问什么，硬件就根据实际发生的访问动态处理。

但很多 AI Operator 不完全一样。

例如一个矩阵乘：

**C = A × B**

真正开始计算之前，Compiler 往往已经知道矩阵尺寸、Loop 结构和数据布局。

如果整个矩阵太大，放不进片上 SRAM，它还可以进一步切成很多小块，也就是 Tile。

于是对于某个 Tile，系统经常可以提前知道：

- 这批数据有多大；
- 下一步需要哪一块数据；
- 一块 Weight 会被重复使用多少次；
- 当前计算结束后哪些空间可以释放。

AI 并没有消灭运行时的不确定性。

动态 Shape、条件执行、Runtime Batching 等，都可能重新引入变化。

但和大量通用 CPU workload 相比，**部分 AI 数据流确实足够规则，以至于软件值得主动接管这一部分数据管理。**

这件事很重要。

因为一旦软件已经知道下一步需要什么，再完全依赖 Cache 去动态判断，就不一定是唯一的选择。

---

## 23.3 片上 SRAM 真正买到的，不只是低延迟

假设 NPU 接下来需要一块 **256 KB** 的 Weight Tile。

这块数据从 DDR 搬到片上以后，会被计算阵列重复使用 **32 次**。

先做一个理想化的假设。

如果每次使用都需要重新从片外取一次，那么这一块 Weight 对应的数据访问量是：

**256 KB × 32 = 8 MB**

如果只搬一次，再在片上重复使用：

**256 KB**

**需要注意：这个对比只是在说明“片上驻留”的价值，并不意味着 Scratchpad 比 Cache 节省 32 倍 DDR 流量。** 如果对应权重恰好长期命中 Cache，Cache 同样可以避免重复的片外读取。Scratchpad 提供的额外选择，是让编译器或 Runtime 有机会按计划显式控制这块数据的驻留和替换。

真实系统当然不会因此简单获得 32 倍性能。

还有 Input、Output、中间结果、边界 Tile，以及其他并发流量。

这个例子只是为了说明一件事情：

> **片上 SRAM 的价值，不只是一次访问比 DDR 快多少。**

更大的价值是：

> **同一份昂贵搬进来的数据，可以在片上被反复使用。**

于是一个看似“存储容量”的问题，开始变成计算效率问题。

从片外存储的角度，可以用一个很有用的概念理解它：

**Arithmetic Intensity = Operations / Bytes transferred**

这里的 Bytes transferred 必须明确统计口径。本文讨论片外内存层级：从 DDR 搬进同样的数据，能支撑多少次片上计算；不能把对片上 SRAM 的读写次数混进分母。

也就是说：

从片外搬进一个 Byte，最终能支撑多少次计算？

如果数据只用一次就丢掉，那么即使 NPU 有大量 MAC，最终也可能一直在等内存。

如果同一批数据可以在片上重复使用几十次，DDR 的一次传输就被摊到了更多计算上。

所以架构师真正关心的，并不只是：

> SRAM 有多少 MB？

而是：

> **这几 MB SRAM 能让哪些数据留下来，又能产生多少次复用？**

这也是为什么“SRAM 越大越好”并不成立。

如果多出的 1 MB 能让一个关键 Tile 完整驻留，并显著减少 DDR Traffic，那它很值。

如果多出的 1 MB 并没有改变 Tiling，也没有减少多少片外访问，那它的价值就很有限。

因此，片上 SRAM 的容量本身不是目标。

真正的目标是：

> **用有限的片上容量，换取尽可能有效的数据复用。**

---

## 23.4 真正厉害的是：一边搬，一边算

数据放进 Scratchpad 以后，还有另一个很重要的机会：

**把数据搬运和计算重叠起来。**

假设现在把片上 SRAM 划成两个可以轮换使用的 Buffer 区域。

先把 Tile 1 搬进 Buffer A。

NPU 开始计算 Tile 1。

与此同时，DMA 可以把 Tile 2 搬进 Buffer B。

Tile 1 算完以后，计算阵列马上切到 Buffer B。

已经空出来的 Buffer A，则继续接收 Tile 3。

于是原来的：

**先搬运再计算，每一批都要等待数据准备好。**

变成：

**计算当前 Tile，同时搬下一 Tile。**

这就是常见的 Double Buffering，或者更一般的流水化思路。前提是 DMA 路径和计算资源能够并行，并在读取新 Tile 前确认搬运已完成。

当然，这种重叠有前提：数据搬运路径和计算资源需要能够并行工作，DMA、NoC 和存储端也不能成为新的串行瓶颈。

![图 2｜双缓冲流水](SoC相关知识_AI_assets/image-0071.png "图 2｜双缓冲流水")

*图 2｜Double Buffer 的目标不是增加内存带宽，而是让下一批数据的搬运尽可能与当前计算重叠。*

在一个忽略额外同步、仲裁和争用的简化模型里，可以先做一个很重要的性能判断。

在忽略同步、争用和首尾流水延迟的理想稳态模型里，如果：

**T\_load ≤ T\_compute**

那么加载下一块 Tile 的时间，有机会藏在当前 Tile 的计算时间里。

但如果：

**T\_load ≫ T\_compute**

计算很快就结束，下一批数据却还没有到。

NPU 依然得等。

所以 Double Buffer 并不会凭空增加 DDR 带宽。

它真正做的是：

> **尽量把数据搬运的时间隐藏在计算时间后面。**

这也解释了为什么设计 NPU 时不能只看 TOPS。

Compute、Local SRAM、DMA、NoC 和 DDR 必须一起配平。

只把 MAC Array 做得越来越大，数据如果跟不上，利用率仍可能不足。

---

## 23.5 一块 SRAM，为什么会反过来影响 Compiler？

现在再看前面的过程：

Tensor 被切成 Tile。

Compiler 或 Runtime 决定 Tile 多大。

Tile 大小决定需要多少 Local SRAM。

SRAM 容量又决定哪些 Tiling 方案可行。

不同 Tiling 方案会改变数据复用次数。

复用次数最终改变 DDR Traffic。

这就出现了一个很典型的反馈环。

硬件团队决定：

- SRAM 有多少容量；
- 分多少 Bank；
- 每个周期能提供多少数据；
- DMA 能产生多少并发请求。

Compiler 团队拿到这些约束以后，再决定：

- Operator 怎么切；
- 数据怎么排布；
- 哪些 Tensor 留在片上；
- 什么时候发起下一批搬运。

如果 Compiler / Runtime 的映射结果发现：

> 再多 1 MB SRAM，就能让一个关键 Tile 完整驻留，并显著减少 DDR Traffic，

这会反过来影响下一代硬件的容量规划。

反过来也一样。

如果面积和功耗压力要求砍掉一部分 SRAM，Compiler 就必须采用更碎的 Tiling。

结果可能是更多 DMA、更多外部访问，以及更高的数据搬运成本。

这就是 AI SoC 里非常典型的 HW/SW Co-design：

> **硬件决定软件能怎样调度数据，软件的调度结果又反过来证明硬件资源是否值得。**

所以一块看似普通的 SRAM，最后可以一路影响到 Compiler。

---

### 23.5.1 真到架构评估时，要怎么判断它值不值？

假设设计团队正在讨论：下一代 NPU 是保留 2 MB 的可管理 SRAM，还是增加到 4 MB？

第一步不该直接比较两档容量，而应该先固定相同的模型、精度和输入条件，让 Compiler / Runtime 在两种容量约束下分别生成数据搬运计划。看 Tile 怎么变化、同一块权重需要装入几次，以及中间结果是否必须反复写回 DDR。

第二步看实际片外数据量，而不是只盯着计算阵列的利用率。DDR Read / Write Traffic 是否明显减少？搬运次数虽然下降，单次搬运是否更长？如果数据留在 SRAM 里却没有增加有效复用，只是“存得更多”，那部分面积未必换来了系统收益。

第三步才检查并发场景。一个大 Tile 可以减少外部访问，也可能占住更多本地 Bank，影响另一条 DMA 流或者其他计算任务。更大的本地空间，还可能改变可并行执行的 Tile 数量。

最后把编译计划与硬件计数器放在一起看：算力空闲时究竟在等 DDR、在等 DMA 完成、在等本地 SRAM 端口，还是在等同步？只有把等待的来源分开，才能判断应该加 SRAM、改布局、增加带宽，还是换一种 Tiling。

**所以一块 SRAM 值不值，不由容量规格单独决定，而要看它在特定 workload 上改变了哪条真实的数据路径。**

## 23.6 既然 Scratchpad 这么好，为什么不全做成它？

讲到这里，很容易走到另一个极端：

既然软件提前规划数据这么有效，那干脆不要 Cache，全部做 Scratchpad 不就好了？

现实并不是这样。

原因首先来自访问模式本身。

完整的 AI SoC 不只运行 GEMM。

里面还有 CPU、操作系统、Driver、Runtime、控制代码以及各种外设。

大量访问依然是不规则的。

即使只看 AI workload，也可能有 Dynamic Shape、条件执行、Runtime Batching，以及多个任务并发。

更值得注意的是，SRAM 并非装得下数据就能自动发挥效率。实际访问还要经过 Bank、端口和互联；不同 Tile 的布局可能产生访问冲突。即使软件准确安排了搬运，也不意味着所有访问都能以固定周期完成。

这些场景里，软件不一定能在编译阶段准确知道所有未来访问。

这正是 Cache 擅长的地方。

它能够吸收运行时的不确定性。

Scratchpad 则擅长另一件事：

**利用已经暴露出来的确定性。**

所以两者的关系并不是谁取代谁。

更接近于：

> **Cache 负责那些很难提前规划的访问。**
>
> **Scratchpad 负责那些值得精确安排的数据流。**

而且，把控制权交给软件，本身也有代价。

显式规划也不能消除 Bank conflict、端口争用和同步开销；它只是让其中一部分控制权更明确。

Scratchpad 没有让复杂度消失。

只是把复杂度换了位置。

显式管理 SRAM 后，系统必须处理：

空间怎么分配，

Tensor 生命周期怎么管理，

Tile 怎么切，

DMA 什么时候启动，

什么时候同步，

多个任务怎么共享，

一块空间什么时候可以安全覆盖。

这些问题最终都要落到 Compiler、Runtime、Firmware 和硬件调度机制上。

所以可以把两种方式理解成两笔不同的交易：

> **Cache：用硬件复杂度换软件通用性。**
>
> **Scratchpad：用软件规划复杂度换数据行为的可控性。**

现实中的 AI SoC，往往不是二选一。

而是在不同类型的数据流之间，分配不同程度的数据管理权。

![图 3｜控制权光谱](SoC相关知识_AI_assets/image-0072.png "图 3｜控制权光谱")

*图 3｜现实的 AI SoC 很少在 Cache 和 Scratchpad 之间二选一，而是在不同数据流之间分配不同程度的软硬件控制权。*

---

## 23.7 回到最开始的问题

如果以后再看到一颗 AI 芯片写着：

32 MB SRAM，

64 MB Local Memory，

或者一块很大的 Scratchpad，

先不要急着判断它“片上存储很多，所以一定更快”。

真正值得继续问的是：

**这块 SRAM 谁在管理？**

哪些数据会被放进去？

能够复用多少次？

Compiler 知不知道它的生命周期？

DMA 能不能提前准备下一批数据？

增加这一 MB SRAM，究竟减少了多少 DDR Traffic？

这些问题的答案，比单独看“多少 MB”重要得多。

因为 AI SoC 的 Memory Architecture，最后并不是一道简单的容量题。

它更像是在分配一种权力：

> **哪些不确定性留给硬件动态处理，哪些已经足够确定的数据流，交给软件主动规划。**

Cache 和 Scratchpad，就是这个选择的两个典型答案。

所以，有了 Cache，为什么还要专门留一块 SRAM？

不是因为 Cache 不够先进。

而是因为：

> **当 workload 已经暴露出足够多的可预测信息，把一部分数据管理权交给软件，可能比完全依赖硬件动态管理更划算。**

如果把这句话说得更直观一点：

> **当 workload 已经把未来的一部分信息告诉了我们，继续让硬件猜，不一定是最划算的选择。**

---

如果你觉得这种从 workload 反推 SoC 架构的方式有帮助，可以收藏，或者转给同样在做 AI / SoC 系统的朋友。

下一篇我们继续沿着这条线往下拆：

**模型编译器为什么会反过来影响 AI SoC 架构？**

**技术很重要，技术背后的思想更重要！**

芯片设计中的很多问题，单看一个模块并不复杂，但放进完整系统后才会真正体现难度。

如果这篇文章对你的工作或学习有帮助，欢迎点赞、在看，也欢迎关注 x\_chip，后续一起讨论更多 SoC 架构与芯片系统设计实践。

## 23.8 参考资料

1. NVIDIA CUDA Programming Guide — Shared Memory[1]
2. NVIDIA CUDA Best Practices Guide — Shared Memory[2]
3. NVIDIA CUDA Programming Guide — Asynchronous Data Copies[3]
4. NVIDIA Matrix Multiplication Background User Guide[4]

*文中 256 KB 权重示例为理想化算例，不对应某款芯片的实测数据。*

---

转载授权：欢迎全文转载，无需授权；请保留作者「烓围玮未」及来源「微信公众号：芯片设计进阶之路（x\_chip）」，不得冒充原创或歪曲原意。

### 23.8.1 引用链接

[1]NVIDIA CUDA Programming Guide — Shared Memory: *https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html*

[2]NVIDIA CUDA Best Practices Guide — Shared Memory: *https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html*

[3]NVIDIA CUDA Programming Guide — Asynchronous Data Copies: *https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html*

[4]NVIDIA Matrix Multiplication Background User Guide: *https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/*

---

# 24. 一颗SoC里的复位架构：来源、分发与恢复

> 来源：https://mp.weixin.qq.com/s/Z56Q7NYruX6BuZB86dQHyg
> 作者：芯片验证
> update 2026/10/25 12 : 42
> **已截图**

一颗SoC里可能同时存在上电复位、外部复位、Watchdog复位、软件复位、调试复位和故障触发的复位。它们都叫Reset，但作用范围不同，复位后芯片所处的状态可能也不同。

复位架构要解决的，不只是“把寄存器清零”，而是把复位请求送到正确的范围，并让受影响的模块按照可恢复的顺序重新运行。

## 24.1 从复位请求到本地复位

复杂SoC通常不会把所有复位源直接连到所有模块。更常见的组织方式，是先由Reset Controller或系统管理模块收集请求，再根据请求类型、芯片状态和安全策略，选择需要触发的复位树。

一条复位路径可以拆成几个阶段：

| 阶段 | 主要作用 |
| --- | --- |
| 复位源 | 产生POR、Watchdog、软件、调试或故障复位请求 |
| 复位控制 | 判断请求优先级、目标范围和允许条件 |
| 复位树与域 | 把复位分发到对应电源域、时钟域或子系统 |
| 本地复位 | 在目标时钟和电源条件下作用到具体模块 |
| 恢复控制 | 协调时钟、互连、存储和处理器重新开始工作 |

不同芯片的模块名称和实现方式会变化，但定位复位问题时，这条链路很有用：先确认谁提出请求，再看控制器选择了哪棵复位树，最后检查目标域中的本地复位是否真正生效和释放。

## 24.2 复位范围决定系统保留什么

POR通常覆盖逻辑范围最广，但它不会抹除eFuse等非易失配置。系统复位、Warm Reset和局部复位还可能保留Boot Mode锁存值、Always-on逻辑、错误记录或保留存储，具体边界由芯片定义。

局部复位的价值，是在不影响其他子系统的情况下恢复故障模块。例如只复位一个CPU核、处理器子系统、外设或电源域，可以缩短恢复时间，也能保留其他模块正在进行的工作。

代价是复位边界变得复杂。如果一个AXI Master被复位，而它发出的事务仍在互连或Slave中等待完成，另一端可能一直保留无法匹配的状态。复位一个模块之前是否要停止新请求、等待在途事务完成、隔离接口或让超时机制接管，需要在架构阶段定义，不能只控制模块的Reset引脚。

复位范围不是越小越好。它要同时回答两个问题：哪些状态必须清除，哪些未被复位的模块还能与重启后的部分继续协同。DMXAI芯片验证

## 24.3 复位树要适配电源域和时钟域

同一类系统复位进入不同电源域后，可能需要生成多个本地版本。某个电源域关闭时，该域内逻辑通常要保持复位；Always-on域则可能继续运行，用来管理唤醒和恢复。

复位进入不同异步时钟域时，也不能简单使用同一个未经处理的释放信号。常见设计会让复位异步生效，再针对各目标时钟域同步释放。这样可以降低释放时刻靠近时钟沿所带来的风险，但每个域仍要检查自己的时钟、同步结构和recovery/removal约束。

这也会形成一个容易忽略的依赖：同步释放需要目标时钟已经运行。如果Clock Controller等待模块退出复位后才开时钟，而本地Reset Synchronizer又等待时钟才能释放，两边就会互相等待。复位架构必须明确恢复过程中哪部分时钟始终可用，以及谁负责打破这种依赖。

## 24.4 解除复位是一段恢复流程

所有本地复位都解除，并不等于系统就能正常重启。模块恢复运行通常还依赖电源稳定、PLL或时钟有效、存储器初始化、互连可访问和安全配置完成。

一种系统可能先保证Always-on控制逻辑工作，再建立必要的时钟和互连路径，最后释放CPU；另一种系统可能为了满足安全或存储要求采用不同顺序。这里没有适用于所有SoC的固定模板，重要的是每个先后关系都有明确原因，而且不会形成环形等待。

局部恢复还要考虑接口两侧是否同时准备好。被复位的Slave恢复默认状态后，上游Master可能仍保留旧配置；CPU重新启动后，也可能需要重新初始化未被同一复位覆盖的外设。软件所说的“重启”，必须与硬件实际清除和保留的状态相匹配。

## 24.5 Reset Cause让复位之后仍有证据

复位会清除状态，也可能把触发复位的现场一起清掉。为了让BootROM、固件或Bring-up人员知道芯片为什么重新启动，SoC通常会保留Reset Cause或Reset Info。

这类状态可能记录外部POR、Watchdog、软件请求、调试请求或安全故障等来源。它所在的逻辑必须在目标复位发生后仍能提供有效信息，并规定何时清除；否则系统虽然恢复了，却失去了判断故障来源的证据。

Reset Cause也不能单独解释全部过程。它能说明某类请求被记录，不一定证明每个目标模块都按预期复位并成功恢复。定位时还要结合本地复位状态、启动进度码和关键模块状态继续判断。

## 24.6 验证要覆盖复位组合，而不只是复位值

复位验证首先要检查每种请求实际影响哪些目标，哪些状态按设计保留。随后还要覆盖复位发生时系统所处的状态：CPU正在运行、总线上存在在途事务、某个电源域已经关闭、时钟被门控，或者另一个复位请求同时到来。

验证解除复位时，应观察本地时钟是否可用、各域何时释放、第一笔状态更新是否合法，以及模块能否重新接受访问。普通RTL仿真可以检查数字逻辑和恢复顺序，但不能代替recovery/removal时序检查、Reset Domain Crossing（RDC）分析和实现后的复位树检查。

当芯片出现“复位已经发出，系统却没有回来”时，可以沿着复位架构逐层定位：请求有没有到达Reset Controller，目标范围是否选择正确，复位树是否进入目标域，本地复位是否在有效时钟下释放，以及未被复位的模块是否还保留着与新状态冲突的信息。

一颗SoC里的复位系统，本质上是一套故障处理和重新启动机制。复位源决定为什么重启，控制器决定重启哪里，复位树把决定送到各个域，恢复流程则决定系统能否重新进入一致、可运行的状态。

欢迎告诉我们您感兴趣的话题。大家关心比较多的话题，我们会优先安排后续选题。

---

# 25. 中断已经触发，CPU为什么还可能进不了ISR？

> 来源：https://mp.weixin.qq.com/s/nalPR1BJMCuxTj8eSCi_Ww
> 作者：芯片验证
> update 2026/10/25 12 : 43

调试外设时，我们经常会遇到一种看似矛盾的现象：状态寄存器已经显示中断条件成立，甚至中断控制器里也能看到pending，目标ISR却始终没有执行。

外设产生中断请求，只是链路的起点。CPU要进入目标ISR，请求还要通过外设本地使能、中断控制器的使能与优先级判断，并满足目标CPU的异常屏蔽和路由条件，最后由入口软件分发到正确的处理函数。任何一层的条件未满足，都可能出现“中断已经触发，ISR却没有执行”。DMXAI芯片验证

今天以普通外设中断、Arm GICv3和AArch64为主要场景。其他架构的寄存器和入口形式可能不同，但都需要先确定请求到达了哪一层。本文不展开MSI和虚拟中断等其他路径。

## 25.1 确定中断请求到达的层级

定位时，应先把“已经触发”转换为可以核对的硬件状态。不同状态对应的定位范围并不相同：

| 观察结果 | 已确认的状态 | 尚未确认的状态 |
| --- | --- | --- |
| 外设原始状态为1 | 相应事件或条件已被外设记录 | 请求是否通过本地使能和屏蔽 |
| 外设中断输出有效 | 请求已从外设输出 | 控制器是否记录并具备转发条件 |
| 控制器显示pending | 控制器已记录待处理中断 | 请求是否已送达目标CPU并被接受 |
| CPU进入通用中断入口 | CPU已响应一次中断异常 | 是否已分发到目标外设ISR |

## 25.2 外设状态成立，不代表请求已经输出

外设通常不只有一个中断原因。接收完成、发送完成、FIFO水位、超时和错误状态，可能各自形成状态，再经过独立的使能或屏蔽控制，最终汇总成一条中断输出。

因此，**状态成立**和**请求输出**是两个不同阶段。很多外设会分别提供原始状态和经过屏蔽后的状态；也有些事件只有满足额外条件才会被锁存。寄存器名称相似，并不代表所有IP都采用同一种行为，仍要结合当前外设的手册确认。

外设本地使能、中断控制器使能和CPU异常屏蔽属于不同层。软件打开CPU或中断控制器一侧的使能，不会自动打开外设本地的中断输出。

如果能够观察外设的中断输出，或者读取经过屏蔽后的状态，应先确认请求是否已经离开外设，再检查中断控制器。

## 25.3 Pending状态不等于满足转发条件

在GICv3中，中断源被记录为pending，表示它已经提出请求，但还没有被某个处理器核确认。GIC接下来还要判断这一路中断当前是否具备转发资格。

以常见的共享外设中断（Shared Peripheral Interrupt，SPI）为例，至少要检查以下几类条件：

- **分组是否启用：中断所属Group在GIC全局侧和目标CPU接口侧都要允许转发。**
- **单路中断是否启用：对应的中断编号（INTID）即使处于pending，单路使能关闭时也不会送给CPU。**
- **路由目标是否正确：请求可能被配置给另一个CPU核，而我们一直在观察当前核。**
- **优先级是否通过门限：中断优先级要满足目标CPU接口设置的优先级门限。**
- **能否抢占当前中断：如果CPU正在处理另一路中断，新请求还要结合当前运行优先级判断能否抢占。**

分组关闭或单路中断禁用时，中断仍然可以pending，但不会被发送给处理器核；只有使能、路由和优先级等检查全部通过，GIC才把它作为IRQ或FIQ送往合适的CPU。

因此，pending持续为1本身不能说明控制器发生故障。它说明控制器已经记录请求，但可能仍在等待某个转发条件成立。

## 25.4 CPU异常入口与目标ISR是两个阶段

即使中断控制器已经把请求送到目标CPU，CPU仍要根据当前异常屏蔽状态决定何时响应。IRQ可以被暂时屏蔽，在屏蔽解除前，请求可以继续等待，而不是立刻打断当前指令流。

在AArch64系统里，异常还存在路由问题。根据系统配置和CPU当前所处的异常级，IRQ或FIQ可能由EL1、EL2或EL3的软件处理。操作系统EL1中的目标ISR没有执行，不代表CPU完全没有进入异常；请求可能先到了更高异常级的软件，也可能被路由到了与预期不同的执行环境。

CPU真正接受中断后，首先进入的是异常向量中的通用入口，而不是直接跳到某个设备驱动的ISR。入口软件要保存必要现场，从中断控制器读取INTID，再经过中断框架或分发表找到对应处理函数。

因此，还存在另一类情况：CPU已经进入通用中断入口，但目标ISR没有执行。可能的原因包括INTID与设备描述不一致、处理函数没有正确注册，或者入口分发表配置错误。

## 25.5 解除屏蔽后的行为取决于事件是否保留

解除屏蔽后是否会进入ISR，取决于中断事件是否在某一层被保留下来，以及解除屏蔽时请求条件是否仍然存在。

如果GIC已经保留pending状态，重新启用该中断或解除相关屏蔽后，只要其他转发条件也满足，这一路中断就可以随后送到CPU。对于保持有效电平的电平型请求，只要外设条件仍然成立，请求也可能继续存在。

如果一个短边沿只在被屏蔽期间出现，外设或中断控制器又没有将其锁存，解除屏蔽后该事件可能已经丢失。部分软件中断框架则会保存pending信息，并在重新使能时通过硬件或软件机制重新发送请求。

因此，不能把“屏蔽不等于清除”继续推导成“解除屏蔽后一定补一次中断”。要结合触发类型、外设状态是否保持、控制器是否保留pending，以及软件框架的处理方式判断。

## 25.6 沿中断链路逐层定位

遇到“中断已触发但进不了ISR”，可以沿着请求实际经过的方向依次检查：

1. **外设事件：确认触发条件是否成立，区分原始状态和经过屏蔽后的状态。**
2. **外设输出：确认本地中断源是否使能、汇总输出是否有效，以及请求是否已经离开外设。**
3. **控制器状态：检查对应INTID是否pending，单路和Group是否启用，路由目标、优先级门限和运行优先级是否允许转发。**
4. **CPU入口：检查目标CPU是否屏蔽IRQ、异常被路由到哪个异常级，以及通用异常入口是否执行。**
5. **软件分发：核对入口读取的INTID、中断号映射和处理函数注册是否与设备一致。**

每一步都应使用对应层级的证据。外设状态不能代替控制器pending，控制器pending也不能代替CPU异常入口记录。如果问题发生在ISR之前，只在目标ISR中增加打印不会提供新的定位依据；而且在某些环境中，打印本身还可能改变时序或受到缓冲影响。

验证修复时，也不能只触发一次看到日志就结束。还应检查屏蔽期间发生事件、请求路由到不同CPU，以及ISR执行期间再次来事件等情况，确认中断不会丢失、不会无故重复，也不会一直停在pending。

“中断已经触发”不是一个足够精确的定位结论。应进一步说明外设状态是否成立、请求线是否有效、控制器是否pending，以及CPU是否进入通用异常入口。确定请求所在层级后，再检查下一层的使能、路由或分发条件，才能定位CPU没有进入目标ISR的原因。

欢迎扫描右侧二维码交流。大家关心比较多的话题，我们会优先安排后续选题。

![微信二维码](SoC相关知识_AI_assets/image-0073.png)

---

# 26. [SoC验证全视角]一文讲清楚 SoC 芯片里的常见通讯协议

> 来源：https://mp.weixin.qq.com/s/MQQpLEp6f7ZXhqpapaNTjA
> 作者：款款就是飞哥
> update 2026/10/25 12 : 43

【SoC验证全视角】· 一文讲清楚系列

**摘要**：SoC 芯片集成了大量外设控制器，而每一个外设背后，都对应着一种或几种通讯协议。UART、LIN、I2C、SPI、CAN、SENT、Ethernet、USB、PCIe……这些名词对验证工程师来说既熟悉又容易混淆：它们各自长什么样？主从怎么分？跑多快？用在哪儿？验证时又要重点盯什么？本文以验证工程师的视角，把 SoC 里最常见的九种通讯协议——从接口信号、时序图、主从模式、常见速率到典型场景与验证要点——逐一讲清楚，最后给出一张选型对比表，帮你把这张协议地图一次打通。

**引言**

做 SoC 验证，绕不开两个字：**接口**。一颗 SoC 上少则几个、多则几十个外设控制器，UART、I2C、SPI、CAN、Ethernet……每一个外设都通过一种通讯协议跟外部世界打交道。验证这些外设的时候，如果你连协议本身都没搞懂——什么时候发数据、什么时候收数据、主从怎么握手、时钟怎么对齐——那写出来的激励就是瞎蒙，看到的波形也看不懂。

所以今天这一篇，咱们不聊具体某个 IP 的验证细节，而是先把 SoC里最常见的九种通讯协议**扫一遍地图**。每种协议我会统一按六个维度讲：定位、接口信号、时序、主从模式、常见速率、典型场景，最后落到验证要点。看完这一篇，你再拿到一个陌生的外设，心里就有谱了：先对照协议图看清楚它是哪种、有哪些信号、时序怎么走，验证的切入点自然就出来了。

**一、先看一张全景图：九种协议怎么归类**

在逐个拆解之前，先给这九种协议排个队。归类有三大维度，认清楚这三个维度，后面每种协议都能在脑子里对号入座。

**按速率分**：低速档是UART、LIN、SENT（Kbps 到低 Mbps 量级）；中速档是I2C、CAN、SPI、USB 2.0（几百 Kbps 到几百 Mbps）；高速档是Ethernet、USB 3.x/4、PCIe（Gbps 起步，PCIe 单 Lane 已经到几十 GT/s）。

**按拓扑分**：点对点一对一的有UART、SENT、SPI（一主对多从靠片选）、Ethernet（MAC 对 PHY）、PCIe（Root Complex 对 Endpoint）；真正意义上的多节点总线是I2C（多主多从）、CAN（多主无主从）、LIN（单主多从）、USB（Host 对多个 Device 的树形结构）。

**按时钟分**：UART是异步的，双方各自靠波特率对齐，没有时钟线；其余几乎都是同步的（I2C有 SCL、SPI有 SCLK、CAN/LIN/SENT用位时序自同步、Ethernet/USB/PCIe靠高速串行时钟恢复）。

*图**1**常见通讯协议速率阶梯*

![](SoC相关知识_AI_assets/image-0074.gif)

上面的速率阶梯图把九种协议按带宽排了个队，一眼就能看出谁快谁慢。下面这张总表把最关键的信息先汇总，后续每个协议我们再展开讲时序。

| **协议** | **主从****/****拓扑** | **常见速率** | **典型场景** |
| --- | --- | --- | --- |
| UART | 点对点全双工，无主从 | 9600 ~ 921.6k   bps | 调试串口、GPS/蓝牙/4G 模块 |
| LIN | 单主多从（≤15 从节点） | 1 ~ 20 kbps | 车窗/座椅/门锁等车身电子 |
| I2C | 多主多从，2 线开漏 | 100k ~ 3.4M bps | EEPROM/RTC/传感器/PMIC |
| SPI | 单主多从，CS 片选 | 10M ~ 100M+ bps | Flash/SD 卡/ADC/DAC |
| CAN | 多主无主从，ID 仲裁 | 125k ~ 1M（FD 8M） | 动力/底盘/工业控制 |
| SENT | 点对点单向 | tick 3 ~ 90us | 节气门/压力等传感器 |
| Ethernet | MAC↔PHY 点对点 | 10M ~ 10G bps | 车载以太网/联网/交换 |
| USB | Host/Device/OTG 树形 | 1.5M ~ 40G bps | 键鼠/U 盘/摄像头 |
| PCIe | RC↔EP 点对点，Lane 扩展 | 2.5 ~ 64 GT/s | 显卡/NVMe SSD/网卡 |

**二、****UART****：最经典的异步串口**

**定位**：UART（Universal Asynchronous Receiver/Transmitter）是最古老、也最简单的一种串口，特点是**异步**——两根线之间没有时钟，收发双方事先约定好同一个波特率，靠帧里的起始位对齐。它简单到不能再简单，所以几乎每颗 SoC 都会留一两个 UART 做调试串口。

**接口信号**：核心只有两根——TXD（发送）和RXD（接收），收发各占一根，全双工。可选加RTS/CTS做硬件流控。空闲时总线保持高电平。

*图**2  UART**帧格式时序（**8N1**）*

![](SoC相关知识_AI_assets/image-0075.gif)

**时序**：一帧的构成是起始位（1 位低电平）+ 数据位（5~8 位，LSB 先发）+ 可选校验位 + 停止位（1/1.5/2 位高电平）。接收方在起始位的下降沿被唤醒，然后按波特率在每位的中间点采样。所谓 8N1，就是 8 位数据、无校验（N）、1 位停止位。

**主从模式**：点对点、对等全双工，**没有主从之分**——谁发谁就占 TXD，谁收谁就听 RXD。

**常见速率**：波特率是双方约定值，常见 9600、19200、38400、57600、115200，高一点的 921600 甚至几 Mbps。注意波特率和 bit/s 在带校验位时并不严格相等，但无校验时基本一致。

**典型场景**：调试 console、GPS/蓝牙/WiFi/4G 模组的 AT 指令口、板级日志输出。

**验证要点**：

- 波特率容差——波特率由时钟分频产生，分频不是整数时会产生误差，一般要求控制在 ±2% 以内，否则采样点会漂出数据位窗口；
- 帧格式一致——收发双方的数据位/停止位/校验位配置必须一致，配置不一致是最经典的乱码 bug；
- 起始位检测——验证时要确认接收端能靠 16 倍过采样正确捕捉起始位下降沿；
- 收发全双工——TXD/RXD 相互独立，可同时收发不互相阻塞。

**三、****LIN****：汽车车身的低速单线总线**

**定位**：LIN（Local Interconnect Network）是 CAN 的低成本补充，用在车身那些对实时性要求不高、但要求便宜的地方。它最大的特点是**单线**（一根 LIN 线 + 电源 + 地），从节点用一颗很小的 LIN 收发器就能挂上总线。

**接口信号**：单线LIN，12V 电平，显性=0（拉低）、隐性=1（悬空被上拉）。

*图**3  LIN**帧结构时序*

![](SoC相关知识_AI_assets/image-0076.gif)

**时序**：一帧由同步间隔 Break（≥13 位显性电平）+ 同步场 Sync（固定 0x55，用于让从节点校准波特率）+ PID 场（6 位 ID + 2 位校验）+ 数据场（1~8 字节）+ 校验和组成。帧头发给谁、谁来应答，由主节点里的调度表决定。

**主从模式**：**单主多从**——一个主节点、最多 15 个从节点。主节点按时发帧头，对应的从节点填数据或收数据，从节点不会主动抢总线。

**常见速率**：最高 20 kbps，常用 9600、19200。

**典型场景**：车窗、座椅、后视镜、雨刮、门锁、方向盘按键、空调、天窗这些车身小负载。

**验证要点**：

- Break 检测——从节点要能识别出 ≥13 位的显性电平并判定帧开始，边界值要专门测；
- Sync同步——从节点靠 0x55 的跳变沿测量并补偿自己的时钟偏差；
- 调度表时序——主节点的帧间隔、从节点应答超时都要符合规范；
- 睡眠/唤醒——总线空闲超时进低功耗，收到唤醒事件要能醒来；
- 校验和算法——LIN 有 classic 和 enhanced 两种 checksum，别用错。

**四、****I2C****：两线制的多主多从**

**定位**：I2C（Inter-Integrated Circuit）用两根线挂一堆器件，是板级传感器、EEPROM 的首选。特点是**开漏****+****上拉**，所以总线天然支持线与，多个主机能共存仲裁。

**接口信号**：SCL（时钟）和SDA（数据），都是开漏结构，需要外接上拉电阻。

*图**4  I2C**时序（**START/**地址**/ACK/**数据**/STOP**）*

![](SoC相关知识_AI_assets/image-0077.gif)

**时序**：传输以START（SCL 高时 SDA 由高变低）开始，接着发 7 位（或 10 位）地址 + 1 位读写位，从机收到地址后回ACK（第 9 个时钟把 SDA 拉低），然后逐字节传数据、每字节回一个 ACK，最后以STOP（SCL 高时 SDA 由低变高）结束。关键约束：**SDA****只能在 SCL****低电平期间变化**。

**主从模式**：**多主多从**。多个主机靠线与仲裁（谁先把 SDA 拉低谁赢）；从机可以把 SCL 拉低做时钟拉伸，让自己有足够时间处理数据。

**常见速率**：标准 100 kbps、快速 400 kbps、快速+ 1 Mbps、高速 3.4 Mbps、超快 5 Mbps。

**典型场景**：EEPROM、RTC、温度/湿度传感器、PMIC 寄存器配置、摄像头初始化、触摸屏。

**验证要点**：

- START/STOP 检测——SDA 跳变时机相对 SCL 的位置必须卡准；ACK/NACK——从机不应答（NACK）时的行为要覆盖；
- 时钟拉伸——验证从机拉低 SCL 时主机能否正确等待；
- 总线仲裁——两个主机同时起总线时，退出的那方要能正确重发；SDA 建立/保持时间——setup/hold 违规是最常见的 I2C 波形毛刺来源；
- 地址冲突——总线上地址唯一性。

**五、****SPI****：四线制的高速同步**

**定位**：SPI（Serial Peripheral Interface）没有标准委员会，是事实上的工业标准。它**全双工、无寻址、纯同步**，靠片选选中从机，简单粗暴、速度飞快。

**接口信号**：SCLK（时钟）、MOSI（主出从入）、MISO（主入从出）、CS/SS（片选，每个从机一根）。

*图**5  SPI**时序（**Mode 0**：**CPOL=0/CPHA=0**）*

![](SoC相关知识_AI_assets/image-0078.gif)

**时序**：主设备拉低CS选中从机，然后在SCLK的驱动下，MOSI/MISO同时移位收发。SPI 有 4 种工作模式，由CPOL（空闲时时钟极性）和CPHA（采样沿相位）组合而成；Mode 0 是上升沿采样、下降沿移位。数据按 MSB 或 LSB 先发也因器件而异。

**主从模式**：**单主多从**，靠CS片选扩展从机；多从机时要么各配一根 CS，要么菊花链。

**常见速率**：SPI 没有速率上限标准，常见 10~50 MHz，高速应用能到 100 MHz 以上。

**典型场景**：NOR/NAND Flash、SD 卡、ADC/DAC、显示屏、传感器、外部 SRAM。

**验证要点**：

- 四种模式匹配——CPOL/CPHA 配错是最常见的 SPI 读回全零/全一的原因，四种组合要逐一验证；
- CS 建立/保持——CS 拉低到第一个时钟沿、最后一个时钟沿到 CS 拉高的时间要满足从机要求；
- MSB/LSB——先发方向别搞反；
- 移位对齐——主机时钟与从机数据线的对齐关系；
- 从机就绪——有些 Flash 有 busy 状态，主机要等从机 ready 再发下一笔。

**六、****CAN****：靠仲裁说话的汽车骨干**

**定位**：CAN（Controller Area Network）是汽车和工业控制的事实标准总线，特点是**多主、无主从、靠报文****ID****仲裁**，配合 CRC、ACK、错误处理，可靠性极高。

**接口信号**：差分双线CANH/CANL，显性=0（两线压差拉开）、隐性=1（压差为零）。

*图**6  CAN**标准帧结构*

![](SoC相关知识_AI_assets/image-0079.gif)

**时序/****帧**：标准帧由SOF+ 仲裁域（11 位 ID + RTR + IDE）+ 控制域（4 位 DLC）+ 数据域（0~8 字节）+ CRC（15 位）+ ACK + EOF组成。发送时逐位仲裁：谁先发出显性位谁就占住总线，所以**ID****越小优先级越高**。数据流里连续 5 个相同位就要插入一个相反的填充位，接收端再去掉。

**主从模式**：**多主无主从**——任何节点都能主动发报文，靠 ID 仲裁决出优先级，事后靠重传。

**常见速率**：标准 CAN 125 kbps ~ 1 Mbps；CAN FD在数据阶段提速，最高可到 5~8 Mbps。

**典型场景**：发动机、变速箱、ABS、车身控制、工业自动化、医疗设备。

**验证要点**：

- 仲裁逻辑——两个节点同时发、ID 不同优先级时的总线结果；
- 位填充/去填充——连续 5 个同位的边界要专门构造；
- CRC/ACK——校验错误、ACK 槽无应答时节点的反应；
- 错误帧与错误计数——TEC/REC 计数、Bus-off 状态机；
- CAN FD 速率切换——仲裁阶段与数据阶段速率不同的切换点；
- 采样点配置——采样点位置要满足网络一致性。

**七、****SENT****：传感器专用的单线编码**

**定位**：SENT（Single Edge Nibble Transmission）专为汽车传感器设计，用一根线把传感器的数字量传给 ECU，用来**替代传统的模拟电压和****PWM****输出**，抗干扰更好、还能带校验。

**接口信号**：单线SENT，单向（传感器发、ECU 收），点对点。

*图**7  SENT**帧结构*

![](SoC相关知识_AI_assets/image-0080.gif)

**时序**：SENT 用脉冲的**下降沿间隔**来编码 4 bit 的 nibble：间隔 = 12 + value 个 tick（value 0~15）。一帧开头是一个 56 tick 的同步/校准脉冲，然后是状态 nibble、6 个数据 nibble、CRC nibble，帧尾可加暂停脉冲。tick 时间由同步脉冲校准得到。

**主从模式**：**点对点单向**，没有主从握手，传感器按自己的节奏持续发帧。

**常见速率**：tick 时间 3~90 us（典型 3 us），等效数据率几十 kbps。

**典型场景**：节气门位置、踏板位置、压力、温度等传感器，尤其是需要数字输出的场合。

**验证要点**：

- tick 测量——先测出同步脉冲校准出 tick 长度，再解 nibble；
- nibble 解码——各 nibble 的时间窗要落在合法范围；
- CRC 校验——校验错的帧要能丢弃并上报；
- 校准同步——多帧的 tick 抖动不能太大；
- 连续帧 vs 暂停——有的传感器帧间插暂停脉冲，接收端要都能兼容。

**八、****Ethernet****：从****MAC****到****PHY****的****RGMII**

**定位**：SoC 里通常集成MAC（媒体访问控制），外接一颗PHY（物理层）实现以太网。验证的重点往往不在那根网线，而在**MAC****与 PHY****之间的接口**。

**接口信号**：以 RGMII 为例——TXC/RXC（125 MHz 时钟）、TXD[3:0]/RXD[3:0]（4 位数据，**双沿****DDR**）、TX\_CTL/RX\_CTL（数据有效指示）、MDC/MDIO（PHY 管理接口）。

*图**8  RGMII**时序（**DDR**双沿）*

![](SoC相关知识_AI_assets/image-0081.gif)

**时序**：RGMII 用 125 MHz 时钟做 DDR，上升沿锁存低 4 位、下降沿锁存高 4 位，每个时钟周期传 8 bit，正好凑出 1 Gbps。低速时对应 MII（4 位、25 MHz）、GMII（8 位、125 MHz），高速则换 SGMII/XGMII 串行接口。以太网帧 = 前导码 + SFD + 目的/源 MAC + 类型 + 数据 + FCS（CRC32）。

**主从模式**：MAC↔PHY 是**点对点**链路；上层拓扑是星型（交换机）或车载点对点。PHY之间的自协商（速率/双工）也在验证范围。

**常见速率**：10M / 100M / 1G（MII/GMII/RGMII），2.5G / 5G / 10G（SGMII/XGMII）。

**典型场景**：车载以太网（100BASE-T1 / 1000BASE-T1）、工业以太网、交换机/路由器、SoC 联网。

**验证要点**：

- RGMII 双沿时序——上升/下降沿的 setup/hold 是难点，收发方向都要卡；
- MDIO 读写——PHY 寄存器配置、读回、超时重试；
- 帧格式/CRC32——FCS 校验、错帧丢弃；
- FIFO 溢出/下溢——收发 FIFO 在满/空边界的处理；
- 流控——802.3x 暂停帧；
- 时钟恢复/自协商——PHY 链路建立与速率协商。

**九、****USB****：主从分明的树形外设总线**

**定位**：USB（Universal Serial Bus）是主机外设总线的霸主，**主从分明**——Host 掌控一切，Device 被动响应。拓扑是树形，Host 下接 Hub、Hub 再接设备，最多 127 个设备。

**接口信号**：USB 2.0 用D+/D-差分对（半双工）；USB 3.x 再增加SSTX/SSRX两对差分（全双工）。

*图**9  USB**包结构（**FS**差分**D+/D-**）*

![](SoC相关知识_AI_assets/image-0082.gif)

**时序/****包**：总线上的基本单元是包：SOP + SYNC + PID + 数据 + CRC16 + EOP；一次事务由令牌包、数据包、握手包三步组成。底层用NRZI编码 + 位填充，接收端从数据流里恢复时钟。

**主从模式**：Host（主）+ Device（从），OTG让设备也能临时当主机；Hub 负责扩展树形结构。

**常见速率**：低速 1.5 Mbps、全速 12 Mbps、高速 480 Mbps、超速 5 Gbps、超速+ 10 Gbps、USB4 20~40 Gbps。

**典型场景**：键盘鼠标、U 盘、摄像头、JTAG 调试（转串口）、充电。

**验证要点**：

- 枚举流程——设备插入后的复位、地址分配、描述符读取、配置整套流程；
- 包/事务格式——PID 类型、CRC、握手；
- NRZI 编解码 + 位填充——编码边界；
- 帧/微帧调度——Host 周期性调度 SOF 与传输；
- 速度协商——HS/FS/LS 的握手；
- 令牌-数据-握手状态机——超时、NAK、STALL 等异常路径。

**十、****PCIe****：可扩展****Lane****的高速串行**

**定位**：PCIe（PCI Express）是芯片间和板级互连的主力，用**点对点串行差分**替代了老 PCI 的并行总线。带宽按 Lane数量线性扩展，从 x1 到 x16 随便配。

**接口信号**：每个 Lane 由一对发送 + 一对接收差分组成（共 4 根线）；x1/x2/x4/x8/x16就是把这些 Lane 聚合起来。

*图**10  PCIe**拓扑与**Lane**扩展*

![](SoC相关知识_AI_assets/image-0083.gif)

**拓扑/****时序**：拓扑是Root Complex（RC）通过Switch连到Endpoint（EP）。链路建立靠LTSSM状态机（检测→轮询→配置→L0→恢复……）逐级训练；数据打包成TLP（事务层包）和DLLP（链路层包）传输。编码 Gen1/2 用 8b/10b，Gen3 起用 128b/130b。

**主从模式**：点对点，**无总线仲裁**——每条链路独立全双工；角色上分 RC（发起方）和 EP（响应方），Switch 只做转发。

**常见速率**：每 Lane 的 Gen1 2.5 / Gen2 5 / Gen3 8 / Gen4 16 / Gen5 32 / Gen6 64 GT/s，x16 聚合后 Gen5 就是 64 GB/s。

**典型场景**：显卡、NVMe SSD、万兆网卡、AI 加速卡之间的互连。

**验证要点**：

- LTSSM 链路训练——各状态迁移、降速重训；
- TLP/DLLP 包——事务层组包/解包、流量控制 credit；
- 错误处理——AER、CRC 错误、重传；
- Lane反转/极性——布线导致的 Lane 顺序和差分极性反转要能自动纠正；
- 均衡 equalization——Gen3+ 的链路均衡训练。

**十一、总结与选型建议**

把这九种协议串起来看，其实就一句话：**越低速越简单、越贴近单板，越高速越复杂、越贴近系统**。UART/LIN/SENT 是几根线、几十 Kbps 到几 Mbps，拼的是时序对齐；I2C/SPI/CAN 是板级和车载的中间力量，拼的是主从握手和仲裁；Ethernet/USB/PCIe是 Gbps 起步的高速串行，拼的是链路训练和包协议。

选型上可以这么记：**调试串口用****UART**，**车身低速用****LIN**，**板级传感器用****I2C**，**要快的存储****/****采样用 SPI**，**汽车动力和工业用****CAN**，**传感器数字输出用****SENT**，**联网用****Ethernet**，**接主机外设用****USB**，**芯片间高速互连用****PCIe**。

站在验证的角度，无论哪种协议，验证的套路都逃不出三步：**第一，吃透时序**——把信号波形和帧结构画明白；**第二，建模对齐**——激励和参考模型都按协议状态机走，主从、仲裁、握手一个不落；**第三，专攻****corner**——每种协议都有几个必测的边界点（UART 的波特率容差、I2C 的时钟拉伸、CAN 的位填充、RGMII 的双沿、PCIe 的链路训练……），这些 corner 才是验证价值的所在。

协议是外设验证的地基。地基打牢了，后面不管遇到多复杂的 SoC，你都能快速判断这个外设该怎么验、重点在哪里。后续我们还会挑其中几个协议，结合具体 IP 的验证环境和波形，专门展开细讲。

---

# 27. 芯片接口中，Valid为什么不能等Ready？

> 来源：https://mp.weixin.qq.com/s/rPqG3nofwje_Qz8DwTZqLw
> 作者：芯片验证
> update 2026/10/25 12 : 44

发送端已经有一笔数据要传，但接收端的Ready还是0。这时，发送端应该先拉高Valid，还是等Ready变成1以后再拉？

等接收端准备好再发送，听起来很稳妥。但在Ready/Valid握手里，这样写可能让接口一直停住。接收端可以等Valid出现后再拉高Ready；如果发送端也在等Ready，两个信号就会一直为0，传输就不会发生（下面以同一时钟域的AXI风格Ready/Valid接口为例。其他协议可能有不同规定，跨时钟域也不能直接照搬这套同步握手关系）。

## 27.1 Ready和Valid怎样完成一次传输？

在Ready/Valid接口中，发送端用Valid表示当前有有效数据，接收端用Ready表示当前能够接收。只有在某个有效时钟沿，Valid和Ready同时为1，这笔数据才在接口上完成传输。

假设接收端一直有空间，可以提前保持Ready为1。发送端一旦拉高Valid，下一个有效时钟沿就能完成传输。反过来，如果接收端暂时忙碌，发送端也可以先给出Valid和数据，等待Ready随后到来。

Ready可以先出现，Valid可以先出现，也可以同拍出现；发送端产生Valid不能依赖Ready。DMXAI芯片验证

## 27.2 如果Valid也等Ready，会发生什么？

在AXI风格的握手中，接收端可以先保持Ready为0，等看到Valid后再拉高。这样可能让传输多等一拍，但协议允许这种顺序。

真正的问题出在发送端也选择等待：

- 发送端：看到Ready为1，才拉高Valid；
- 接收端：看到Valid为1，才拉高Ready。

假设此时Ready和Valid都是0，发送端看不到Ready，因此不会拉高Valid；接收端看不到Valid，也不会拉高Ready。下一拍仍然如此，握手始终无法开始。

![](SoC相关知识_AI_assets/image-0084.png)

“Valid不能等Ready”并不是说Valid必须一直为1。发送端没有数据时，Valid当然可以为0；但一旦已经有一笔满足发送条件的数据，拉高Valid就不能再以Ready为前提。

这里还要区分时序等待和组合依赖。接收端可以在时钟沿采样到Valid后，再更新Ready；但这不等于可以直接用组合逻辑让Ready依赖Valid。对于AXI接口，输入与输出之间不能存在组合路径。

只看到Ready和Valid同时为0，也不能直接判定死锁。只有发送端等待Ready、接收端又等待Valid时，两个低电平才会一直维持下去。

## 27.3 Ready还没来，Valid和Data该怎么办？

发送端先拉高Valid，不代表数据已经被接收。当Valid=1、Ready=0时，传输还没有完成。发送端必须保持Valid为1，同时保持对应的数据和控制信息不变，直到Valid与Ready在有效时钟沿同时为1。

例如，发送端在第1拍给出Data A并拉高Valid，接收端到第3拍才拉高Ready。那么前两拍都只是等待，Data A不能中途换成Data B，Valid也不能只闪一拍就撤回。第3拍的有效时钟沿才完成Data A的传输；握手完成以后，发送端才能按照协议撤下Valid或提供下一笔数据。

## 27.4 设计和验证时看哪几个条件？

检查发送端RTL时，要看Valid是否由“已有可发送的数据”驱动，而不是把Ready直接当成产生Valid的必要条件。检查接收端时，要确认Ready的策略符合接口约定。对于AXI接口，还要检查是否存在从接口输入到输出的组合路径，例如直接用Valid组合地产生Ready。

验证时可以主动把Ready保持为0，同时让发送端具备一笔可发送的数据，观察Valid是否仍会出现。Valid出现以后继续制造backpressure，再检查Valid和对应的数据、控制信息在等待期间是否保持。统计传输数量时，只能把Valid与Ready同时为1的有效时钟沿算作一次握手，不能只看到Valid就认为数据已经送达。

如果接口长时间没有前进，不要只盯着Ready和Valid的电平，还要检查两个信号分别由哪些条件产生，确认是否形成了互相等待。

对文章有什么想法，对我们的内容有什么建议，请告诉我们。你的反馈会帮助我们把内容做得更准确、更有价值，也会成为后续选题和内容优化的重要参考。

---

# 28. 密钥与信任根在芯片中的存放位置

> 来源：https://mp.weixin.qq.com/s/gmKK16029EYZ5g8XpBpqSw
> 作者：OneChan
> update 2026/10/25 12 : 44

安全启动的核心问题不是“用哪个算法”，而是“信任从哪里开始”。算法再强，如果信任根可以被篡改，整个安全体系就是空中楼阁。理解密钥与信任根在芯片中的物理存放方式，是安全启动设计的第一步。

### 28.0.1 什么是信任根

信任根是安全系统中**不需要被其他组件验证、默认可信的起点**。它必须满足三个条件：

1. **不可篡改**：攻击者无法修改信任根的内容。
2. **不可绕过**：系统启动路径上无法跳过信任根的验证。
3. **具备验证能力**：信任根自身无需被验证，并且能够验证下一级代码的合法性。

在嵌入式芯片中，信任根的物理载体通常可分为三类：**Boot ROM、OTP/eFuse、HSM**。其中 OTP 与 eFuse 属于同一大类，只是实现工艺和习惯称呼不同。

### 28.0.2 Boot ROM：芯片出厂固化的第一段代码

#### 28.0.2.1 物理实现

Boot ROM 是芯片制造时通过**光罩层直接固化**在硅片上的只读存储器。它的内容在芯片流片时就已确定，出厂后物理上不可修改。

#### 28.0.2.2 安全特性

**不可篡改性极强。** 光罩层 ROM 的修改需要重新流片，攻击者不可能通过软件或常规硬件手段改变其内容。这是所有信任根载体中物理安全性最高的。

**不可绕过性取决于芯片设计。** 在支持安全启动的芯片中，通常会将 Boot ROM 映射到复位向量区域，保证 CPU 复位后执行的第一段代码是 Boot ROM，而不是用户 Flash。芯片硬件逻辑通过启动配置强制这一映射，从而使 Boot ROM 成为不可绕过的启动入口。

#### 28.0.2.3 在安全启动中的角色

Boot ROM 的职责是**启动信任链**：

```
Boot ROM → 验证用户 Bootloader → 验证 App → 执行 App
```

Boot ROM 中通常包含：

- 最小系统初始化代码（时钟、电源、必要引脚）
- 启动模式判断逻辑（根据 BOOT 引脚和 OTP 配置决定从哪启动）
- 下一级代码的哈希计算与验签逻辑
- 从 OTP 中读取公钥哈希并进行比对的逻辑
- ISP 下载模式的通信协议（串口、USB 等）

#### 28.0.2.4 Boot ROM 的局限

**代码量极小。** Boot ROM 通常只有几 KB 到几十 KB。它不可能实现完整的验证逻辑，只能做最基本的事情：验证下一级。

**算法固定。** Boot ROM 中固化的哈希和验签算法是芯片设计时确定的。如果十年后发现该算法有弱点，你无法更新 Boot ROM。

**无法存储设备唯一的秘密。** Boot ROM 的内容对所有同型号芯片都相同。它不能存放每颗芯片唯一的密钥。

### 28.0.3 OTP 与 eFuse：一次性的秘密存储器

#### 28.0.3.1 物理实现

OTP（One-Time Programmable）是芯片内的一类**一次性可编程存储单元**，eFuse 是其中一种常见实现。

**OTP 的物理原理**：通常基于熔丝或反熔丝技术。熔丝型 OTP 在编程时通过大电流烧断金属连线，从导通变为断开（1→0）。反熔丝型则相反，编程时击穿绝缘层，从断开变为导通（0→1）。无论哪种方式，编程后的状态是物理性的、不可逆的。

**eFuse 是 OTP 的一种实现**。术语上 eFuse 更多用于强调“电编程熔丝”，而 OTP 是更通用的称呼。实际工程中两者经常混用，本文统一用 OTP 指代这一类载体。

#### 28.0.3.2 安全特性

**只能从 1 写成 0（或相反），不可逆向。** 这个特性决定了 OTP 的用途：它适合存放那些“一旦写入就永不需要修改”的数据，比如公钥哈希、安全配置位、防回滚计数器。

**不可被软件擦除。** Flash 可以通过软件指令擦写，OTP 不能。即使攻击者完全控制了 CPU，也无法把 OTP 中烧断的熔丝恢复。

**物理攻击的难度中等偏上。** 通过芯片去层、聚焦离子束（FIB）等手段可以读取或修改 OTP 内容，但成本较高，通常需要专业实验室。

#### 28.0.3.3 OTP 中存放什么

| 内容类型 | 说明 | 典型大小 |
| --- | --- | --- |
| 公钥哈希 | 厂商公钥的 SHA-256 摘要 | 32 字节 |
| 安全配置位 | 是否启用安全启动、是否禁止调试口、读保护等级 | 几个字节 |
| 防回滚计数器 | 记录当前固件版本号，只能递增不能递减；用于防止攻击者将固件降级到存在已知漏洞的旧版本 | 几个字节 |
| 芯片唯一 ID | 每颗芯片不同的序列号（某些芯片固化在 OTP 中，也有很多芯片使用独立的只读区域） | 16-32 字节 |
| 设备唯一密钥 | 对称密钥，用于派生其他密钥（仅在 OTP 具备读保护时存放） | 16-32 字节 |
| 启动模式配置 | 强制从某处启动、禁止从 SRAM 启动 | 几个字节 |

#### 28.0.3.4 为什么存放公钥哈希而不是公钥本身

这个选择背后的逻辑需要分四步理解：

**第一步：公钥不能放在 Flash 中。** 如果公钥存放在可修改的 Flash 中，攻击者可以同时替换 Flash 中的公钥、代码和签名。攻击者用自己的私钥对恶意固件签名，把自己的公钥写入 Flash，Boot ROM 从 Flash 读取公钥后用它验签，自然通过。验证形同虚设。

**第二步：公钥的完整性必须锚定在不可篡改的载体上。** OTP 是唯一合适的选择。但 OTP 空间非常有限，常见器件通常只有几十到几百字节，少数可达几 KB。一个完整的 ECC-P256 公钥需要 64 字节，RSA-2048 公钥仅模数 n 就约 256 字节（DER 编码则更大）。在空间紧张的情况下，直接存公钥可能不可行。

**第三步：公钥可能较大或需要轮换。** 即使空间足够，如果未来需要更换密钥对（比如应对算法迁移、私钥轮换或密钥泄露），直接存公钥意味着 OTP 中的内容需要修改，但 OTP 不可逆写。

**第四步：折中方案——OTP 中只存公钥哈希。** 将公钥的 SHA-256 摘要（32 字节）存入 OTP，公钥本身放在 Flash 镜像头中。验证时先计算 Flash 中公钥的哈希，与 OTP 中的哈希比对，匹配后才使用该公钥验签。在哈希算法安全的条件下，攻击者在计算上无法构造出另一个公钥，使其哈希与 OTP 中存储的哈希相同。这样既节省了 OTP 空间，又保证了公钥的完整性，还保留了未来轮换公钥的灵活性。

当然，如果 OTP 空间充足且不需要轮换公钥，直接存储公钥本身同样安全，只是灵活性和空间利用率不如存哈希。

**OTP 读保护问题。** 部分芯片的 OTP 内容可被主 CPU 软件读取。如果 OTP 中存放明文对称密钥，攻击者读取后就失去了保密性。因此：

- OTP 中若需存放设备唯一密钥，必须配合芯片的读保护机制，限制软件访问。
- 没有读保护能力的 OTP，只适合存放**非秘密数据**（公钥哈希、配置位、防回滚计数器），秘密密钥应放入 HSM 等不可读区域。

### 28.0.4 HSM：独立的安全计算单元

#### 28.0.4.1 物理实现

HSM（Hardware Security Module）在芯片内部是一个**物理上隔离的安全子系统**。它通常拥有：

- 独立的 CPU 或状态机
- 独立的 ROM/RAM，或与主系统隔离的专用存储区域
- 专用的密码学硬件引擎（AES/SHA/ECC/RSA）
- 独立的密钥存储区
- 与主 CPU 之间的受控通信接口

HSM 在物理上与主 CPU 是隔离的。主 CPU 无法直接访问 HSM 的内部存储器和密钥，只能通过一组受限的命令接口与 HSM 交互。

#### 28.0.4.2 安全特性

**密钥不出 HSM。** HSM 内部的密钥永远不会暴露给主 CPU。主 CPU 只能发起请求（比如“用密钥 K 对这段数据做 AES 加密”），HSM 内部完成操作后返回结果。攻击者即使完全控制了主 CPU，也无法提取 HSM 内部的密钥。

**独立的安全边界。** 主 CPU 被攻破不等于 HSM 被攻破。HSM 有自己的代码执行环境，其内部逻辑不依赖主 CPU 的完整性。

**可执行复杂的验证逻辑。** 与 Boot ROM 不同，HSM 有足够的计算资源执行完整的哈希、验签、密钥派生等操作。

#### 28.0.4.3 HSM 在安全启动中的角色

在带有 HSM 的芯片中，安全启动的验证逻辑通常在 HSM 内部完成。最常见的架构是：

```
主 CPU 复位 → Boot ROM 启动 → 请求 HSM 验证用户 Bootloader → HSM 返回通过/失败
```

主 CPU 永远拿不到 HSM 内部的密钥，只能拿到验证结果。这大大降低了密钥泄露的风险。

少数芯片采用 HSM 先于主 CPU 启动的架构，但这需要独立的复位和电源管理，不是所有带 HSM 的芯片都采用。

#### 28.0.4.4 HSM 与 Boot ROM 的配合

HSM 不是 Boot ROM 的替代品，而是它的增强：

| 载体 | 关键优势 | 关键局限 |
| --- | --- | --- |
| Boot ROM | 不可篡改，启动天然经过 | 代码固定，无法存设备唯一秘密 |
| HSM | 密钥不出内部，可执行复杂逻辑 | 不是启动入口，需要 Boot ROM 调用 |

最典型的设计是：Boot ROM 作为启动入口，HSM 作为密钥守卫。Boot ROM 请求 HSM 做验签，HSM 返回结果，Boot ROM 根据结果决定是否加载用户代码。

### 28.0.5 三类载体的对比

| 维度 | Boot ROM | OTP/eFuse | HSM |
| --- | --- | --- | --- |
| 物理不可篡改性 | 极高（光罩层） | 高（物理熔断） | 高（物理隔离） |
| 可修改性 | 不可修改 | 可编程但不可逆 | 内部可更新（需通过安全固件更新机制） |
| 可存放密钥 | 只能存通用代码，不能存唯一密钥 | 可存密钥（需读保护）或哈希 | 可存唯一密钥，且不可读出 |
| 计算能力 | 有（CPU 执行 ROM 代码） | 无（纯存储） | 有（独立子系统） |
| 主 CPU 可见性 | 可见（代码可被读取） | 视芯片读保护而定 | 不可见（只暴露命令接口） |
| 成本代价 | 单芯片成本极低；但内容固定，修改需重新流片 | 面积很小 | 面积较大，成本高 |
| 典型内容 | 启动代码、验证逻辑 | 公钥哈希、配置位、密钥（需保护） | 根密钥、验签逻辑、密钥派生 |
| 安全边界 | 无独立安全边界，依赖主 CPU 与芯片整体 | 单个存储单元 | 独立安全域 |

### 28.0.6 芯片内的密钥层次

有了这三种载体，芯片内的密钥可以组织成清晰的层次结构：

```
根密钥（HSM 内部，不可读出）
  └── 派生密钥（HSM 内部，由根密钥派生）
        ├── 固件加密密钥
        ├── 通信密钥
        └── 设备认证密钥

信任根（OTP 中的公钥哈希）
  └── 验证公钥（Flash 镜像头中，由 OTP 哈希保护）
        └── 验证固件签名（Flash 中，由公钥验签）
```

**根密钥负责保密**，存在 HSM 内部，永不出 HSM。
**信任根负责认证**，存在 OTP 中，保护公钥的完整性。

两者分离的设计逻辑：根密钥保护数据的机密性，信任根保护代码的完整性。它们的生命周期和威胁模型不同，分开存放使得攻击者无法通过单一攻击点同时破坏两者。

### 28.0.7 没有硬件信任根的芯片怎么办

现实中有大量 Cortex-M3 芯片没有 Boot ROM 安全启动能力，也没有 HSM，OTP 也仅用于序列号。这类芯片的安全启动只能依赖**软件自校验**：

```
Flash 中的 Bootloader → 从 Flash 读取公钥 → 用公钥验签 App → 通过后跳转
```

**致命弱点**：攻击者可以同时替换 Flash 中的 Bootloader、公钥和 App 签名。软件自校验的信任根在 Flash 中，而 Flash 本身可被修改。这不是安全启动，只是增加了攻击的复杂度。

**可接受的替代方案**：使用外部安全芯片（如 ATECC608 等）作为信任根的物理锚点。外部安全芯片提供可靠的密钥存储和验签能力，通过 I2C/SPI 与主芯片通信，主芯片只拿到验证结果。

但该方案仍要求主芯片至少有一段不可篡改的引导代码或硬件机制，确保启动时必须通过外部安全芯片验证，否则攻击者可以替换 Flash 中的引导代码，跳过对外部安全芯片的调用，或伪造验证流程。外部安全芯片只有在主芯片有“不可绕过的启动入口”时才真正有效。

### 28.0.8 本文小结

信任根不是抽象的密码学概念，而是具体的物理存储单元：

- **Boot ROM** 提供不可篡改的启动代码，是信任链的起点。
- **OTP/eFuse** 提供一次性的秘密存储，是公钥哈希和安全配置的物理载体。
- **HSM** 提供密钥的安全计算环境，是根密钥的守护者。

三者的分工：

```
Boot ROM：启动路径的天然入口
OTP：    存储验证公钥完整性的哈希
HSM：    存储密钥与验签逻辑
```

理解这些载体的物理特性和安全边界，是设计安全启动方案的基础。后面的文章会逐步展开这些载体如何具体参与启动流程：公钥哈希如何从 OTP 中读取，验签逻辑如何调用，安全启动的每一步在哪个物理位置完成。

---

# 29. 什么是eFuse？为什么芯片里需要“一次性烧写”的配置？

> 来源：https://mp.weixin.qq.com/s/i-miufKNK-7gGuXWwtHQ0g
> 作者：芯片验证
> update 2026/10/25 12 : 51

芯片刚回片、进入Bring-up，或者准备进入量产时，很多问题都会落到“配置”上：芯片从哪里启动？Debug口要不要开放？Secure Boot是否启用？芯片ID、生命周期状态和校准参数从哪里获得？

这些信息如果每次上电都靠软件临时写入，就不够可靠；如果可以被随意修改，又可能带来安全风险和量产风险。尤其是在BootROM刚开始执行、操作系统还没有启动的时候，芯片需要有一组更底层、更持久的配置来源。

eFuse就是为这类问题服务的。它看起来只是芯片里很小的一类配置单元，但它影响的往往是启动、安全、调试、校准和量产身份这些关键行为。

eFuse的价值，不只是保存配置，而是在芯片启动、安全、调试、校准和量产之间，提供一组不可随意更改的硬件级配置依据。DMXAI芯片验证

## 29.1 eFuse是什么

eFuse可以理解成一种一次性可编程的非易失配置单元。所谓非易失，是指芯片掉电后信息仍然保留；所谓一次性可编程，是指某些bit一旦被写入，通常就不能恢复到原来的状态。具体实现中，有的bit可能只能从0变成1，有的也可能相反，取决于工艺和eFuse控制逻辑，但共同特点是不能像普通寄存器那样反复擦写。

在SoC中，eFuse常常会在上电或启动早期被读取。读取结果可能进入shadow register或mirror register，再被BootROM、硬件状态机、安全模块、调试模块或软件驱动使用。也就是说，eFuse本身通常不直接完成复杂功能，它提供的是一组底层配置依据。

它也不是普通Flash。Flash可以保存固件、参数或文件系统，并且在一定条件下可以擦写更新；eFuse更偏向保存那些不希望频繁变化、甚至不希望被修改的芯片级配置。不同芯片中，eFuse的实现、编程方式、读出路径和权限控制都可能不同，本文主要从复杂SoC工程使用角度来理解。

DMXAI芯片验证工程上常见的OTP、eFuse、anti-fuse、Flash-based OTP等概念并不完全相同。它们都可能被用来保存一次性或受限改写的配置，但具体物理实现和使用约束取决于工艺和芯片架构。

## 29.2 哪些配置需要被“固化”下来

芯片需要eFuse，核心原因是有些配置必须足够早、足够稳定，并且不能随便被改掉。最典型的是**启动配置**。BootROM可能需要根据strap pin、OTP或eFuse状态判断boot mode、boot source和启动策略，决定从SPI Flash、eMMC、SD、USB、UART或其他介质加载下一阶段软件。

**安全配置**也经常依赖eFuse。例如Secure Boot是否启用、密钥摘要保存在哪里、安全版本号如何控制、某些调试能力是否被锁定、芯片处于研发、测试、量产、RMA还是报废阶段。这些信息如果可以被普通软件随意改写，安全链路就很难成立。

**调试权限**也是一个典型场景。芯片在研发阶段往往希望JTAG、Debug Port或某些内部访问通道尽量开放，便于Bring-up和问题定位；但到了量产阶段，这些入口可能需要关闭、限制或增加认证。eFuse可以参与定义这些权限边界，让芯片在不同生命周期阶段呈现不同的调试能力。

还有一些信息和**身份与校准参数**有关，比如chip ID、序列号、工艺修调参数、模拟模块trim值、PHY校准参数、时钟或电压相关配置。它们不一定都由eFuse保存，但eFuse经常承担这类不可随意更改的底层配置角色。

## 29.3 eFuse和寄存器有什么不同

寄存器更像芯片运行时的控制和状态入口。软件可以通过寄存器配置外设、读取状态、清除中断、启动DMA或修改某个模块的工作模式。很多寄存器在复位后会回到默认值，之后由软件在运行过程中反复读写。

eFuse更像芯片长期身份和策略的硬件依据。它不是为了高频率交互，也不是为了普通运行时控制，而是保存那些需要跨越掉电、复位、软件更新甚至生命周期阶段仍然有效的信息。

所以二者的风险完全不同。寄存器配错了，很多时候可以重新写，或者重启后回到默认状态；eFuse一旦烧写到错误状态，通常不能靠简单重启恢复。如果这个配置又影响BootROM、安全启动、调试入口或校准参数，后续排查和补救成本就会非常高。

## 29.4 为什么eFuse烧错会很麻烦

eFuse最让工程团队谨慎的地方，不是它容量有多大，而是它太底层、太早、太不可逆。boot source烧错，芯片可能找不到正确启动介质；Debug权限提前关闭，Bring-up阶段可能失去关键调试入口；Secure Boot配置错误，合法镜像也可能无法启动；校准参数错误，可能影响PHY、时钟、电压或模拟模块的工作状态。

量产阶段的风险更明显。如果某个eFuse配置烧写流程、版本判断、锁定位或回读校验有问题，影响的可能不是一颗芯片，而是一批芯片。有些设计会提供冗余bit、锁定位、分阶段烧写、回读校验或安全保护机制，用来降低误烧和误用风险，但这些机制也需要被设计、验证和流程化管理。

这也是为什么eFuse不能只被看作“生产时写一下的参数”。它连接的是芯片启动策略、安全策略、调试策略和量产流程，一旦配置进入不可逆状态，很多问题就不再是软件重新下载一次能够解决的。

## 29.5 从验证和Bring-up看eFuse

从验证角度看，eFuse相关问题不能只等到硅片回来以后再处理。首先要确认默认值和读取路径：eFuse复位后什么时候被读取，读出的值如何进入shadow register或mirror register，软件看到的寄存器值是否和底层eFuse状态一致。

更重要的是组合状态。不同boot mode、Secure Boot配置、Debug权限、lifecycle state、镜像版本和失败回退路径之间，往往存在大量交互。单独看每一项配置都可能是对的，但组合起来可能导致芯片启动不了、调试进不去、合法镜像被拒绝，或者安全策略没有按预期生效。

对SoC Bring-up和FPGA原型验证来说，Boot Flow、Debug权限、寄存器访问和eFuse配置之间的关系，不应该等回片后才临时排查。RTL仿真、Emulation和FPGA Prototype可以通过建模或配置文件提前模拟不同eFuse状态，验证BootROM路径、软件读取路径和权限组合是否合理。

但这里也有边界。FPGA Prototype和Emulation可以提前验证系统行为和软件路径，却不能等价替代真实eFuse的物理烧写、电气特性、ATE量产流程和硅后可靠性确认。真正进入量产前，eFuse烧写流程还需要覆盖权限控制、烧写顺序、回读校验、异常处理和防误操作机制。

对复杂SoC和AI芯片来说，eFuse往往不是孤立的小模块。它可能影响BootROM、JTAG、寄存器默认值、安全固件、DDR/HBM初始化、PHY校准、芯片生命周期和量产测试。验证团队需要确认的不只是“某个bit能不能读出来”，而是这些bit在系统里到底改变了哪些行为。

## 29.6 总结

eFuse不是后期才处理的量产参数，而是Boot Flow、安全策略、Debug路径、校准参数和验证闭环中的底层配置源。是芯片如何把一些不能随意更改的工程决策固化下来。

关注SoC验证、FPGA原型验证、Bring-up前系统验证和AI芯片验证等方向。欢迎扫描右方二维码关注我们，也可以通过私信与我们交流。

![](SoC相关知识_AI_assets/image-0085.jpg)

---

# 30. 一文搞懂SoC内部总线为什么要分层

> 来源：https://mp.weixin.qq.com/s/aEWqye2Jz34807zgPm_-_A
> 作者：芯想事珹
> update 2026/10/25 12 : 52

![](SoC相关知识_AI_assets/image-0086.gif)

![](SoC相关知识_AI_assets/image-0087.png)

**从AXI、APB到寄存器配置，SoC内部总线为什么要分层？**

**壹**

**前言**

做 SoC 或 FPGA 子系统时，经常会看到这样的结构：CPU 或 DMA 通过 AXI 访问高带宽模块，低速控制寄存器则挂在 APB 上，中间再放一个 AXI-to-APB bridge。刚接触时，这种分层看起来像是协议堆叠，似乎把事情复杂化了。但在真实工程里，它解决的是性能、面积、时序和复用之间的矛盾。

一个系统里不可能所有访问都有同样的需求。数据搬运关注吞吐率，寄存器配置关注简单可靠；高速模块希望总线可以并发，低速外设只需要一次读写一个地址。把这些需求放进同一套接口里，协议会越来越重，模块也会越来越难收敛。总线分层的价值，就在于让不同类型的访问走适合自己的路。

AXI 更像系统里的高速公路，适合搬大量数据；APB 更像园区内部道路，适合访问配置寄存器和低速外设。

**贰**

**一条访问路径里有两种完全不同的流量**

在 FPGA 图像处理、FFT、Filter、网络收发这类设计里，常见的数据通路是连续的、宽位宽的、带 backpressure 的流式传输。比如 DMA 把一段 DDR 数据送到计算模块，或者计算模块把结果写回内存。这类访问希望总线支持 burst、并发、乱序或多 outstanding，以便把带宽利用起来。

另一类访问则完全不同。软件写一个控制寄存器启动模块，读状态寄存器判断是否完成，配置中断使能，清除错误状态。这些操作频率低、数据量小，却要求语义清楚、实现简单、可调试。寄存器接口如果也强行使用复杂高速协议，模块内部要多处理一堆和业务无关的握手、响应和 outstanding 管理。

![](SoC相关知识_AI_assets/image-0088.png)

**叁**

**AXI 适合解决高性能访问问题**

AXI 的复杂度来自它要解决的问题。读地址、读数据、写地址、写数据、写响应分成独立通道，每个通道都有 valid/ready 握手。这样的设计允许地址和数据解耦，也允许主设备在前一个事务还没完全返回时继续发起新的事务。对 DMA、CPU cache、DDR controller 这类模块来说，这些能力很关键。

AXI 的 burst 能减少地址开销，提高连续访问效率；outstanding 能隐藏访问延迟；独立读写通道能提升并发度。代价也很明显：接口信号多，状态管理复杂，验证难度高。如果只是读写一个 32 bit 控制寄存器，完整 AXI 反而显得过重。

**肆**

**APB 适合把控制面做轻**

APB 的传输模型很直接：setup phase 给出地址和控制信号，access phase 拉高 PENABLE，等待 PREADY 后完成传输。它没有 burst，没有复杂的乱序返回，也没有多 outstanding。正因为功能克制，APB 很适合挂低速外设和寄存器文件。

对一个寄存器模块来说，APB 接口通常可以很容易映射成“地址译码、写使能、读数据返回”这几个动作。软件读写的顺序也更直观，调试时看到 PSEL、PENABLE、PWRITE、PADDR、PWDATA、PRDATA，基本就能判断一次访问有没有发生、写到了哪里、读回了什么。

![](SoC相关知识_AI_assets/image-0089.png)

**伍**

**寄存器配置为什么不直接挂 AXI？**

从协议能力上讲，当然可以做 AXI-Lite 寄存器接口，很多 IP 也这么做。但在不少 SoC 内部，仍然会把大部分低速控制外设收敛到 APB 上。原因不是 AXI-Lite 不能用，而是系统规模一大，轻量控制总线更容易管理。

APB bridge 可以把 AXI 侧的访问转换成简单的 APB 读写。CPU 看到的是统一地址空间，外设看到的是简单控制接口。这样高速互连不需要直接连接每一个低速模块，低速模块也不需要理解复杂主总线。桥接逻辑成为两个世界之间的边界。

![](SoC相关知识_AI_assets/image-0090.png)

**陆**

**分层带来的真正收益**

总线分层首先降低了模块复杂度。高速数据模块专注吞吐，低速控制模块专注寄存器语义，桥接模块负责协议转换。每一层的职责越清楚，代码越容易复用，验证边界也越清楚。

其次是时序更好收敛。AXI 互连信号多、扇出大、路径长，如果所有小外设都直接挂到高速总线上，互连规模会快速膨胀。APB 侧通常频率较低、结构简单，把低速外设集中到 APB 域，有利于物理实现。

还有一个容易被忽略的收益是软件视角更稳定。无论底层模块内部怎么迭代，只要寄存器地址、字段和访问语义稳定，驱动和调试脚本就不需要频繁改变。硬件设计里的寄存器表，本质上就是硬件和软件之间的契约。

**柒**

**设计寄存器接口时要注意什么**

- 控制寄存器要明确写 1 生效、写 0 保持、自动清零还是软件清零，避免软件和硬件对语义理解不一致。
- 状态寄存器要区分实时状态和 sticky 状态。错误、中断这类事件通常需要 sticky pending，否则软件轮询可能漏掉短脉冲。
- 中断寄存器最好拆成 enable、mask/status、clear 等清晰字段，避免一个寄存器同时承担太多语义。
- 跨时钟域的控制位不能直接从 APB 时钟域送到业务时钟域，启动脉冲、配置更新、完成状态都要做同步或握手。

**捌**

**结语**

AXI、APB 和寄存器配置并不是几块孤立知识。AXI 解决高性能访问，APB 承接低速控制，寄存器定义则把硬件能力暴露给软件。SoC 内部总线分层，看起来是协议结构，落到工程上其实是复杂度管理。

一个设计是否好维护，往往不只看数据通路有多快，也要看控制路径是否清楚、寄存器语义是否稳定、调试时能不能快速定位问题。理解这一点，再看 AXI、APB 和 register map，就不会只停留在信号名和握手时序上。

✦

✧

**END**

✦

![](SoC相关知识_AI_assets/image-0091.jpg)

---

# 31. 什么是JTAG？为什么芯片调试离不开它？

> 来源：https://mp.weixin.qq.com/s/oq4xb1AUOu0ugszl7D2BAQ
> 作者：芯片验证
> update 2026/10/25 12 : 52

芯片刚回片时，最怕的问题往往不是“性能不够”，而是“看不见”。电源已经上了，时钟也可能有了，但UART没有log，BootROM不知道有没有跑到预期位置，DDR还没初始化，操作系统更谈不上启动。此时软件链路还不完整，很多常规调试手段都用不上。

芯片刚回片、软件系统还没有完整跑起来时，经常面临这样问题：CPU有没有取指？停在哪里？关键寄存器是什么状态？总线访问有没有响应？JTAG在很多Bring-up和底层调试中，就是进入芯片内部的重要入口。DMXAI芯片验证

## 31.1 刚回片时，最难的是“看不见”

在系统已经稳定运行以后，我们可以用log、驱动、操作系统工具、性能计数器和应用程序来观察问题。但在Bring-up早期，这些工具往往还没有条件工作。

如果没有底层调试入口，可能只能从电流、时钟、复位、少量引脚状态和有限的外部现象推断问题。JTAG的价值就在这里：它提供了一条从芯片外部进入芯片内部的访问通道，让我们有机会在软件系统还没完整跑起来之前，就能观察和控制一部分关键状态。

## 31.2 JTAG提供的是一条调试通道

严格说，JTAG最初是一套用于边界扫描测试的标准接口。工程中常说“用JTAG调芯片”，通常不是指JTAG接口本身能完成所有调试，而是通过JTAG连接芯片内部的TAP、CPU调试模块、Debug Module或SoC内部相关debug logic，再进一步访问CPU、寄存器、存储器或SoC内部调试路径。

也就是说，JTAG更像入口，不是完整调试系统本身。外部调试器通过JTAG进入芯片后，真正能做什么，取决于芯片内部接了哪些debug模块，开放了哪些访问权限，以及这些debug path是否真的连到了工程师需要观察的位置。

在Bring-up阶段，常见需求包括halt或resume CPU、单步执行、读取CPU寄存器、访问memory-mapped register、向片上SRAM下载小程序、查看某些status寄存器，或者通过边界扫描检查板级连通性。这些能力对定位早期问题非常关键，但它们并不是“有JTAG引脚就天然具备”的能力。

不同芯片也可能使用SWD、UART下载口、trace接口或厂商私有debug通道，但JTAG仍然是很多芯片底层调试中非常常见的入口。

## 31.3 能连上，不代表一定能调进去

很多人第一次接触JTAG时，会把注意力放在TCK、TMS、TDI、TDO这些信号上。这些信号当然重要，但对芯片调试来说，更关键的问题是：JTAG进去以后，后面有没有路。

JTAG不是魔法线，它只是进入芯片内部的调试入口。入口后面有没有路、能通到哪里、有没有权限访问，取决于芯片里的debug path是否设计清楚、连接正确、验证到位。

如果芯片内部只有JTAG TAP，但没有连接到CPU调试模块，就很难控制处理器执行。如果Debug Module能工作，但system bus access没有接通，就可能无法访问关键外设寄存器。如果安全权限没有打开，调试器能连上JTAG，也未必能halt CPU或读写内部地址。如果debug fabric被reset、clock gating或低功耗状态影响，外部看起来链路正常，内部访问也可能没有响应。

DMXAI芯片验证JTAG调试能力不是单点能力，而是一条链路：外部调试器、JTAG引脚、TAP、Debug Module、SoC debug fabric、总线访问路径、权限控制、目标CPU或目标寄存器，任何一段出问题，调试能力都会受限。

对Bring-up工程师来说，最理想的情况不是“JTAG能连上”，而是能通过JTAG稳定地进入需要看的地方：CPU停在哪里，reset状态是否正确，BootROM是否执行，关键寄存器是否可读，片上SRAM是否可写，最小软件是否能下载并运行。

## 31.4 JTAG也不是一定随时可用

JTAG很重要，但它也依赖基础条件。芯片电源要正常，相关IO电压要匹配，reset释放要符合预期，JTAG clock和TAP要能工作，Debug Module不能一直被reset住，相关时钟也不能被错误关断。

除此之外，现代SoC还经常加入安全控制。secure boot、eFuse、生命周期状态、debug authentication、量产模式配置，都可能决定JTAG是否开放、开放到什么程度。很多芯片在研发阶段允许较多debug访问，但到量产状态会关闭或限制部分能力，避免敏感信息被读取或系统被非法控制。

这也是为什么“插上JTAG没反应”不一定只是调试器问题。它可能是电源、复位、时钟、pinmux、strap、安全权限、JTAG链路、边界扫描路径、低功耗状态或debug模块本身的问题。JTAG是调试入口，但入口本身也需要被正确设计、正确连接、正确配置。

## 31.5 为什么debug path要提前设计和验证

debug path不是Bring-up时才突然需要的东西，而是在芯片架构和验证阶段就应该被认真考虑。

Pre-Silicon阶段就要确认：JTAG TAP是否可访问，Debug Module是否能halt和resume CPU，system bus access是否能读写关键寄存器，片上SRAM是否能作为早期调试载体，reset早期阶段是否保留必要debug能力，低功耗、clock gating和安全状态下的debug行为是否符合定义。

同时也要验证反向边界：debug权限关闭时是否真的关闭，安全状态切换后是否仍有不该开放的访问路径，量产配置下debug功能是否被正确限制。对复杂SoC来说，debug path既是Bring-up工具，也是安全边界的一部分。

如果这些问题没有提前想清楚，回片后系统跑不起来时，工程师可能会遇到更被动的情况：软件没有log，JTAG也进不去；CPU可能已经卡住，但无法halt；寄存器可能有问题，但无法读；BootROM可能没跑起来，却没有路径确认它停在哪里。

所以JTAG调试能力不能只在实验室里临时依赖，它应该成为芯片可调试性设计的一部分。能不能看到问题、控制执行、缩小范围，很多时候决定了Bring-up是有方向地推进，还是只能依赖外部现象反复推断。

可调试性不是Bring-up阶段的补救手段，而应该是芯片设计阶段就规划好的系统能力。

## 31.6 总结

JTAG之所以在芯片调试中重要，是因为在芯片刚回片、BootROM和操作系统还没有稳定跑起来、log和驱动工具还用不上时，它常常是工程师进入芯片内部、观察状态、控制执行和定位问题的重要入口。但JTAG能不能用、能调到哪里，并不只取决于外部调试器，而取决于电源、时钟、复位、TAP、CPU调试模块、权限控制和SoC内部debug path是否共同工作。对复杂SoC来说，debug path应该在设计和验证阶段就被认真考虑，而不是等Bring-up遇到问题时才发现没有路可走。

我们持续关注芯片研发、SoC验证、FPGA原型验证、Bring-up、AI芯片与半导体人才等方向，分享技术内容与职位信息，欢迎关注我们的公众号。

![](SoC相关知识_AI_assets/image-0092.jpg)

---

# 32. 从硬件角度理解for和generate的区别

> 来源：https://mp.weixin.qq.com/s/FriZXsg6dPg01OHXiakEUg
> 作者：芯想事珹
> update 2026/10/25 12 : 56

![](SoC相关知识_AI_assets/image-0093.gif)

从硬件角度理解for和generate的区别

写Verilog的时候，你是不是也纠结过：什么时候用for，什么时候用generate？这俩关键词看起来都在做“重复”的事，但在硬件世界里，它们的差别比你想象的要大得多。

先看一段代码:

```
// 用 for 循环
always @(posedge clk) begin    for(i = 0; i < 8; i = i + 1) begin        data_out[i] <= data_in[i] & mask[i];    endend
// 用 generategenvar j;generate    for(j = 0; j < 8; j = j + 1) begin : gen_block        assign data_out[j] = data_in[j] & mask[j];    endendgenerate
```

表面上看，两者都在做8次同样的操作。但综合器看到的是完全不同的东西。

本质区别：时间 vs 空间

for是“时间维度”的展开。 它描述的是在同一个时钟周期内依次完成多次运算吗？不对，这恰恰是新手最容易搞混的地方。

实际上，for循环在综合时会被完全展开成并行的硬件电路。一个8次的for循环，综合出来就是8份独立的硬件逻辑，它们同时工作。

那generate呢？generate是“空间维度”的实例化。 它告诉综合器：给我生成8份一模一样的硬件模块，每份处理不同的信号。

听起来最终结果差不多？对，很多情况下确实如此。但关键在于——什么时候用谁，决定了你的代码是在描述硬件还是在描述软件思维。

典型用法：

generate最常见的场景是参数化设计。

```
verilog
module my_module #(parameter WIDTH = 8) (    input [WIDTH-1:0] a, b,    output [WIDTH-1:0] y);    generate        if(WIDTH > 4) begin : wide            assign y = a & b;        end else begin : narrow            assign y = a | b;        end    endgenerateendmodule
```

generate可以在编译阶段根据参数决定生成什么样的电路。这是for循环完全做不到的——for里面的条件判断是在运行时（对于硬件来说就是“上电后”），综合器必须把所有可能性都实现出来。

实战建议：

用for的时候：

同一个always块里做重复的寄存器操作

组合逻辑的多位宽并行处理

记得用integer或int做循环变量

用generate的时候：

根据参数条件生成不同电路（if/case）

重复实例化多个子模块

需要在模块层级创建命名块（用于引用内部信号）

还有个坑：generate里的循环变量必须是genvar类型，别跟integer搞混了。前者是编译期变量，后者是运行期变量，综合器对它们的处理方式完全不同。

最后总结：

for是“展开”，generate是“生成”。 展开的是同一段逻辑的多次复用，生成的是根据条件决定要不要某段逻辑。

![](SoC相关知识_AI_assets/image-0094.jpg)

---

# 33. 芯片从点亮到量产，还要过哪些关？

> 来源：https://mp.weixin.qq.com/s/QvZMdEoW-m5EC64SbN-Xgw
> 作者：DMXAI
> update 2026/11/29 11 : 48

设想一颗SoC样片在板上跑起了最小固件，片上存储能读写，串口持续输出日志。测试有了进展，但结论只对应这颗样片、这块板以及当时的供电和温度条件。

走向量产，还有三件重要事：芯片能否在承诺的工作范围内运行，产线能否按规定项目筛选批量器件，以及可靠性鉴定依据是否覆盖这版产品和封装。点亮是这些判断的起点，但不能代替其中任何一项。

## 33.1 样片点亮能证明什么

读到芯片ID，说明调试访问路径上的一部分硬件已工作；最小固件能运行，说明处理器、片上存储和相关时钟复位条件至少支撑了这次执行。如果DDR也完成一次读写，团队便多确认了一条数据通路。这些结果都带着测试当时的条件。

Bring-up记录应写清样片版本、板卡版本、供电和时钟设置、温度、固件版本和实际执行的测试，并记录错误寄存器状态。这样，后面换一颗样片或换一个温度点时，团队才有依据比较结果、寻找变化来源。

这时，硅后功能验证也会逐步展开：在真实芯片上运行更完整的外设、软件和数据路径，检查设计是否按预期工作。它可以发现系统级问题，也为表征和量产测试提供需要重点关注的场景。不过，跑通一套软件负载，仍只是对那套负载和测试条件的观察。

## 33.2 从单个工作点到产品规格

产品规格需要明确可使用的电压、温度和性能范围。硅后表征要为这些范围找到依据：选取有代表性的样片，在规划好的条件下测量功能、时序、功耗及关键接口表现，并观察离失效边界还有多少余量。

PVT指工艺（Process）、电压（Voltage）和温度（Temperature），是讨论芯片工作边界时常用的三个维度。DMXAI芯片验证

电压、温度可以在测试中调整；工艺维度无法在同一颗样片上直接调节。硅后要结合不同晶圆、批次的实测分布，与设计阶段的工艺角分析对照。有限样片本身不能证明覆盖了全部工艺边界，产品系列的频率规格仍需由不同条件和批次的数据支撑。

以处理器时钟为例：一颗样片在标称电压下跑通目标频率，但表征发现，部分样片在拟定的最低工作电压下余量不足。此时先核对芯片实际供电、温度、时钟设置和测试重复性；如果确认是器件性能边界，就不能仅凭标称条件下的成功结果承诺全范围性能。

接下来要决定的是产品规格，而不只是怎样让这几颗样片通过测试：可以调整允许的工作条件、降低相应性能规格，或在具备筛选依据时设置速度档；若这些选择不符合产品目标，则可能需要修改设计并重新表征。速度档承诺的是该档器件在规定条件下的性能，不能只按单颗样片的最高频率命名。

表征最终要明确哪些条件被覆盖、哪些参数有保证，并把边界结果交给生产测试设计筛选方法。若观察到的是软件初始化问题，也应先修正并复测，不能把软件造成的失败直接计入器件性能分布。

## 33.3 生产测试怎样筛选芯片

表征重点研究边界和分布；生产测试则要在制造流程中筛选器件。晶圆阶段可通过探针接触裸片做测试，封装后还会进行相应的终测。自动测试设备（ATE）按预先设计的程序施加激励、测量响应，再把结果与判定门限比较。具体测哪些项目，取决于芯片结构、产品规格和测试策略。

这也是芯片设计时预留测试通路的原因。扫描链把部分内部寄存器串成测试路径，让测试设备写入测试状态、读出响应，帮助检查目标逻辑制造缺陷；存储器内建自测试（MBIST）则按测试算法检查SRAM。有冗余资源的SRAM还可能在故障分析后进行修复，再通过复测确认修复结果。它们让产线在有限测试时间内获得更有针对性的证据；系统软件的长时间运行和复杂场景仍由硅后验证承担。

回到低电压下余量不足的例子：若最终设置了速度档，产线需要逐颗判断器件符合哪个档位。ATE分配给每颗器件的时间有限，不一定逐颗复现表征时使用的完整软件负载和全部条件。因此测试工程师要选取可重复执行的项目，并用表征样片及后续批次数据，校核筛选结果与规格边界的对应关系。若缺少这种关联，短测试通过也不足以支撑相应档位的性能承诺。

数据手册写的是对用户承诺的规格，ATE程序使用的是产线判定门限。两者未必是同一个数字：测量条件和方法可能不同，ATE读数也有偏移与重复性误差。限值过松可能放过不合格器件，过紧则可能误筛合格器件。可以让同一组对照样片分别接受实验室测试和ATE测试，比较结果并核对接触状态、测试条件和测量方法，再确定门限及所需余量。门限不能靠直接照抄数据手册设定。

产线还要按晶圆批次、裸片位置和测试站观察失败分布、测试良率及速度档位占比。若异常集中在某个测试站，先检查接触和测量链路；若某批器件集中在同一测试项失效，则结合复测和失效分析，判断是器件、制造过程还是测试程序发生变化。量产测试报告上的“通过”，始终对应特定程序版本、测试条件和门限；这些依据需要随生产持续管理。

## 33.4 长期可靠性如何评估

出厂时通过测试，还需要评估长期使用中的失效风险。硅片、封装以及两者的连接可能受到温度循环、湿度、电压应力等影响。可靠性试验会对有代表性的器件施加规定应力，比较试验前后的性能，并进一步分析失效样本，帮助判断产品、工艺及封装的风险。

不同应力针对不同风险。温度循环让器件反复经历冷热变化；高温工作寿命测试在通电状态下施加高温和电压应力；温湿度偏压测试则关注潮湿环境与电压共同作用时的失效。测试条件、时长和判定项目要按适用标准与产品用途确定。这里得到的是代表性样本在规定应力下的结果，结论还需结合设计、制造和使用条件解释。

生产测试给每颗待出货器件一个规定项目下的判定；可靠性鉴定通常围绕样本、产品家族或既有合格设计的相似性展开。采用哪些应力、多少样本、能否沿用既有鉴定结果，要按产品应用、工艺和适用标准制定。例如电路设计没有变化，封装材料或制造流程却变了，原来的鉴定范围就需要重新评估，再决定补充哪些试验。

量产期间，生产批次记录、失效分析和持续可靠性监控能帮助团队观察工艺或封装变化是否带来新的风险。

## 33.5 放行前核对规格、测试与鉴定

放行前，团队应能从最终规格追溯到相应的表征结果、产线测试程序与门限，以及这版芯片和封装的鉴定依据。如果调整了工作条件、器件版本或封装方案，也要重新评估原有鉴定是否仍适用。

量产导入阶段，还要观察试生产或早期生产批次的测试重复性、良率和失效分布。若这些结果持续异常，即使规格和鉴定依据已经齐备，也不足以说明产线具备稳定放行能力。

这几项依据必须指向同一款实际出货的产品。若规格已经调整，产线仍按旧门限放行，或鉴定覆盖的是旧版封装，“量产测试通过”便不足以支持当前的放行决定。

---

# 34. 深入理解 XIP：从原理到工程实战，CPU 为什么能直接从 NOR Flash 取指执行？

> 来源：https://mp.weixin.qq.com/s/9H7PH1IKF2Vr4DYvHUi6Tw
> update 2026/11/29 11 : 48
> **已截图**

前阵子帮人看一块板子。产品要提启动速度，工程师把 QSPI 时钟从 100 MHz 提到 166 MHz，示波器上时钟确实快了，代码也确实从外部 Flash 取指，结果启动时间只好了 1 ms 左右。他问我是不是 Flash 不行，我说先别急着换片子，把地址链和 Cache 配置打出来看看。

还有一个项目，Bootloader 把镜像烧进去，跳转地址也打印了，CPU 一跳应用入口就 HardFault。单步进去，取出来的“指令”根本不像指令。镜像本身是好的，问题在地址。

那次查下来，链接脚本把应用链接到一个地址，烧录工具按另一个偏移写进去。跳转地址是链接地址，Flash 里的内容却在别处。CPU 取到的是空片或者旧数据，一进去就挂。这个错误不复杂，但现场很容易被“镜像明明是好的”这句话带偏。

这两件事看着不挨着，根子是同一类：地址链上有一环没对上。

XIP 这句话，很多人一句话就带过去了：“CPU 直接从 Flash 取指执行，不先复制到 RAM。”方向没错，但中间省略的东西太多。省略的恰好是工程上最容易踩坑的地方。

我这些年调启动、调 Flash、调链接脚本，踩过的坑大多不是“Flash 太慢”，而是“我以为它在该在的地方，其实不在”。

我后来养成一个习惯：看 XIP 问题，先让人把链接脚本、map 文件、启动代码里的复制符号打印出来。三样东西对不上，先别谈 Cache 和频率。

这篇我按一条取指请求走一遍，从链接脚本到 Flash 内部偏移，再把启动、性能、安全启动、操作系统和现场排错串起来。你如果是刚接触 XIP，可以顺着看；如果你已经在项目里被 HardFault 折腾过，可以直接跳到第九节。

文中有些地址是示例，具体到你那颗芯片，窗口基址、SRAM 大小、Flash 型号都不一样。示例看的是关系，不是让你照抄数字。

> 我先把话放在这里：XIP 的坑，十有八九不在 Flash 本身，在地址。

![图 1　一条 XIP 取指请求经过的六层地址](SoC相关知识_AI_assets/image-0095.png)

图 1：从链接脚本的 VMA 到 Flash 内部地址，六个环节各有一位“负责人”。后文所有问题，都可以放回这张图里定位。点击图片可放大查看。

## 34.1 先拆掉三个常见误解

先说三个我经常听到的说法。它们不算全错，但很容易把人带偏。

### 34.1.1 CPU 直接访问 Flash 芯片内部地址

我刚入行时也这么理解：代码在 Flash 里，CPU 去 Flash 里取指令，不就是直接访问 Flash 吗？后来看控制器手册才发现，中间还隔着一层。

CPU 发出的地址，是 SoC 地址空间里的地址，不是 NOR Flash 芯片内部的偏移。Flash 被映射到 SoC 地址空间的一段窗口里，CPU 访问窗口内的地址，控制器先把它翻译成 Flash 内部偏移，再向 Flash 发读事务。

举个具体数字。窗口基址 `0x0800_0000`，CPU 发 `0x0800_1000`，Flash 收到的是 `0x1000`。对 CPU 来说它访问的是系统地址，对 Flash 来说它收到的是设备偏移。两个数字不一样，语义更不一样。

哪怕窗口基址配成 `0x0000_0000`，两个数字在数值上相等，它们仍然是两个坐标系。这个区别在调试时很要命：你在 CPU 侧打印 `0x0800_1000`，在烧录器里看到 `0x1000`，两个工具都没错，混着看就会怀疑人生。

我跟新人解释时，常说，内存映射窗口像一扇门。CPU 只认门牌号，门后面是 Flash、DDR 还是外设，由控制器决定。门牌号配错，CPU 不会报“你走错门了”，它只会安静地读回一段看起来合法、其实没意义的数据。

我见过有人把 CPU 地址直接当 Flash 偏移去算烧录地址，结果烧录器和调试器各说各话。两边都没错，只是坐标系不同。把窗口基址写在纸上，换算一次，很多争论就没了。

我现在看别人的板子，先问三个地址：链接脚本里的 VMA、CPU 实际发出的地址、控制器窗口基址。三个值一摆，很多问题不用猜。

### 34.1.2 XIP 等于整个程序都不进 RAM

这个说法一半对。XIP 确实省 RAM，但省的不是全部。

只有只读的代码和数据能留在 Flash 里执行，典型的是 `.text` 和 `.rodata`。`.data`、`.bss`、栈、堆还得在 RAM。原因不复杂：NOR Flash 的写操作会打断就地读，编程和擦除的粒度也不是给变量准备的。你让栈帧住在 Flash 里，既慢又不现实。

启动代码要把 `.data` 的初始值从 Flash 搬到 RAM，把 `.bss` 清零，再给栈和堆划出空间。所以 XIP 省下的是代码占用的 RAM，不是“零 RAM”。

我见过有人做 RAM 预算，把代码全扣掉，觉得剩下空间很宽裕，结果 `.data`、栈一放，又不够了。算账的时候别只算 `.text`。我常让人把 `.data`、`.bss`、栈、堆分开算，别用一个“代码加数据”的总数拍脑袋。

XIP 省 RAM 这件事，在代码量大的项目上很划算，在代码量小的项目上未必。省下来的 RAM 可能还不够你多放一个缓冲区。

### 34.1.3 链接地址就是 CPU 运行时发出的地址

这个说法最容易被带偏。

链接地址，也就是 VMA，本质上是链接器给段分配的一种“运行时地址约定”。它告诉链接器：生成绝对地址、重定位项、函数指针时，统一按这个地址算。它不是 CPU 的硬件概念，CPU 不知道你的链接脚本里写了什么。

对非位置无关的固定链接程序，CPU 取指发出的虚拟地址（MMU 开）或物理地址（MMU 关），通常等于链接 VMA。注意是“通常等于”，不是“定义上相等”。

PIC/PIE 就是反例。它们可以加载到不同地址运行，运行时地址完全可能不等于链接时的 VMA。这时候再说“链接地址就是 CPU 发出的地址”，就错了。

我评审链接脚本时，会先问一句：这个程序是固定链接还是位置无关？答案不同，后面看地址的方法就不同。

我通常这么解释：VMA 是程序“认为自己在哪里”，CPU 发出的是硬件地址。两者在非 PIC 场景下通常一致，但你不能反过来说“链接地址就是 CPU 硬件地址”。这句话我在评审里纠正过很多次。

有些编译选项会开 PIE，链接出来的地址和实际运行地址可能不一样。这个时候拿 map 文件里的 VMA 去对 CPU 的 PC，对不上很正常。先确认编译和链接选项，再讨论地址。

新项目我会建议在启动日志里打一行：链接 VMA、实际 PC、窗口基址。三行数字，后面省很多口舌。

这三个值不用猜，链接脚本、map 文件、控制器手册里都能找到。找不到，说明你还没把这条链摸清。

你可能会问，那 VMA 还有没有用？当然有。链接器要靠它生成绝对地址，启动代码要靠它知道数据该搬到哪。只是别把它和 CPU 的硬件地址混成一回事。

## 34.2 一条取指请求要过几道手

一条取指请求，从 CPU 到 Flash，中间要过好几道手。哪一道没对齐，表现都可能是 HardFault。

### 34.2.1 Flash 得先被映射进 SoC 地址空间

XIP 成立的第一步，是 Flash 出现在 CPU 能发出的地址空间里。

这意味着控制器得支持内存映射模式。SPI NOR 本身是串行设备，读操作有命令、地址、Dummy Cycle、数据输出一整套时序，CPU 的取指单元不懂这些。控制器要做的是把串行总线上的读事务翻译成 CPU 能理解的并行访问。

NXP 的 FlexSPI 就是干这个的。它把 SPI NOR 的物理地址映射成 AXI 可访问的逻辑地址，CPU 像访问内存一样访问 Flash。

我调 FlexSPI 的时候，第一件事是看窗口基址和大小，不是先看时钟。窗口没配对，后面调性能都是白调。

没有内存映射，Flash 就只是个挂在 SPI 上的外设，CPU 只能通过数据寄存器间接读，不可能直接取指。这个前提不成立，XIP 免谈。

曾经有个项目，Flash 挂在一个普通 SPI 控制器上，软件想靠读数据寄存器来“取指”。这个思路从一开始就不成立。取指是 CPU 行为，不是软件循环能替代的。

内存映射模式也不是所有控制器都支持。选型时如果 XIP 是硬需求，先把控制器手册翻到那一页，确认有 memory-mapped 模式，再看窗口数量和大小。

### 34.2.2 CPU 发出的是 VA 还是 PA

CPU 取指发出的地址，取决于 MMU 开没开。

MMU 关着，或者开了但用恒等映射，CPU 发出的就是物理地址 PA。MMU 开着，CPU 发的是虚拟地址 VA，MMU 查页表转成 PA，再上总线。

BL1、FSBL 这类启动代码，一般还没开 MMU，或者用恒等映射，所以这个阶段 VA = PA。到了 Linux 内核 XIP，或者开了完整 MMU 的系统，VA 和 PA 就分开了。

这时候，“链接 VMA”“CPU 发出的 VA”“总线上的 PA”是三个概念。混着说，排错时就会互相甩锅。

启动代码里，我通常让人打印一次 VA 和 PA。MMU 没开的时候两个值一样，开了以后就可能差得很远。别靠猜。

MMU 页表配错，表现可能不是 HardFault，而是访问到一段合法但不相干的内存。这种问题比直接挂掉难查，因为程序还能跑。

### 34.2.3 控制器把 PA 换算成 Flash 内部偏移

PA 进到总线上，被 Flash 控制器接住。控制器里有一个预配置的映射窗口，包含基址和大小。

它先判断 PA 在不在 `[base, base + size)` 里。在，说明目标是 Flash；不在，请求继续去 DDR 或其他外设。

命中之后算偏移：

```
Flash 内部地址 = PA − Flash 窗口基址
```

窗口基址 `0x0800_0000`，PA `0x0800_1000`，偏移就是 `0x1000`。控制器向 Flash 发读命令，目标内部地址 `0x1000`。

这个偏移是相对于 Flash 芯片自身起点的，通常从 `0x0000_0000` 开始。你在 CPU 侧看到的是系统地址，在编程器里看到的是设备偏移，别拿两个工具的数字直接对比。

窗口大小也要看一眼。基址对了、大小配小了，访问到后半段就会跑到窗口外面。表现可能是读回全 FF，也可能是总线错误，取决于 SoC。

窗口基址一般按 Flash 容量对齐。基址没对齐，控制器可能直接不认，或者把一段地址映射到错误的位置。具体对齐要求看 TRM。

### 34.2.4 NOR 内部有个状态机

NOR Flash 不是一块被动的 SRAM，它内部有状态机。读操作能不能直接返回数据，取决于当前状态。

上电或复位后，NOR 默认进 Read Array 模式。这个状态下，给地址就返回对应内容，XIP 依赖的就是这个状态。但写操作，包括发命令、擦除、编程，会让状态机离开 Read Array，进 Erase、Program 或读状态寄存器。那些状态下，读操作返回的可能是状态寄存器，不是用户数据。

所以 XIP 和 Flash 写操作不能无条件同时进行。你要在跑 XIP 代码的同时写同一片 Flash，得先把它从 Read Array 拉出来，写完再恢复。多 Bank 的 Flash 好一些，正在写的 Bank 受影响，其他 Bank 还能继续 XIP。

有一次，一个项目一边在 XIP 里跑代码，一边往同一片 Flash 写日志，日志写着写着程序就跑飞了。后来把日志区挪到另一个 Bank，问题消失。这个坑不难查，但第一次遇到很容易怀疑到编译器头上。

XIP 文件系统写入时要先拆映射、写完再建，也是同一个道理。不是软件想多做一步，是硬件状态机不允许。

还有一点，擦除或编程期间去读同一片 Flash，读回的可能是状态寄存器。所以做 OTA 或参数存储时，我一般把写操作安排在代码不执行的区域，或者先跳到 RAM 里跑一段。别在 XIP 正在取指的时候去动同一片阵列。

多 Bank 的芯片也不是随便写。代码在 A Bank、日志在 B Bank，前提是控制器和 Flash 都支持同时读写。有的芯片标称多 Bank，实际共享同一套电荷泵，写的时候还是会影响读。

### 34.2.5 QSPI 的 XIP 模式省了什么

普通 SPI 读要先发命令字节，再发地址，等 Dummy Cycle，再把数据打出来。XIP 模式下，控制器可以跳过命令字节，Flash 只收地址就开始输出。这个 Command Skip 对随机访问速度有帮助。

但省掉命令不等于没有开销。Dummy Cycle 还在，时钟频率、单线/四线/八线模式、控制器预取策略，都会影响实际取指速度。

频率提上去，Dummy Cycle 往往要跟着加。只提频率不改它，轻则性能没提升，重则读出来的数据不对。这个参数不跟着频率改，性能肯定上不去。

控制器还可以在一次命令里多读几个字，只要地址连续。这和 Cache 很搭：Cache Miss 时多拿一点相邻数据，后面命中就不用再访问 Flash。代码有空间局部性，多拿的数据迟早用得上；代码到处跳，多拿的就是无效流量。

所以预取和合并读对顺序执行的代码效果明显，对频繁跳转的状态机效果有限。这个判断在做性能优化时很有用，别把希望全押在预取上。

如果代码本身跳转很多，先考虑把热点函数放到 RAM 或 ILM，再谈预取参数。顺序反了，调半天也没效果。

### 34.2.6 把地址串起来

用一组数字走一遍。窗口基址 `0x0800_0000`，`.text` 的 VMA `0x0800_1000`，MMU 没开，VA = PA。

CPU 发 `0x0800_1000`，控制器命中，偏移 `0x1000`，向 Flash 发读事务，Flash 在 Read Array 状态返回 `0x1000` 处的指令。CPU 拿到指令，译码执行。

![图 2　MMU 关闭时的完整取指链路](SoC相关知识_AI_assets/image-0096.png)

图 2：MMU 关闭或恒等映射时，链接 VMA、CPU 发出的 PA、窗口基址三者关系一目了然。点击图片可放大查看。

如果 MMU 开了，假设 VA `0x0800_1000` 映射到 PA `0x6000_1000`，窗口基址 `0x6000_0000`，偏移还是 `0x1000`。这时候 CPU 取指 VA 等于链接 VMA，但 PA 和 Flash 内部地址都不等于 VMA。

三个地址，各干各的活。哪个对不上，XIP 都会出问题。

我排地址问题时，一般让人把这三个值都打印出来：链接 VMA、CPU 发出的地址、控制器窗口基址。打印一次，比在脑子里推半天强。

有条件的话，把这几个值放到启动日志里，每次上电打一遍。换板子、换 Flash、换链接脚本，日志一对，问题跑不掉。

## 34.3 链接脚本是 XIP 的施工图

链接脚本这东西，平时没人看，出问题就要命。我排查过的 XIP 问题里，至少一半落到链接脚本。

### 34.3.1 VMA 和 LMA

| 概念 | 含义 | 谁使用 |
| --- | --- | --- |
| **VMA** （Virtual Memory Address，虚拟内存地址） | 段在**运行时**期望被访问或取指的地址约定 | 链接器生成绝对地址；运行时程序使用 |
| **LMA** （Load Memory Address，加载内存地址） | 段在**加载时**实际存放的地址 | 烧录工具、Bootloader 的复制代码 |

VMA 是运行时地址约定，LMA 是加载时实际存放的地址。烧录工具看 LMA，CPU 和链接器看 VMA。

`.text`、`.rodata` 的 VMA = LMA，代码放哪就在哪跑，不用复制。`.data` 的 VMA 在 RAM，LMA 在 Flash，启动代码负责搬。

这两个地址不是可选项，是链接脚本必须回答的两个问题：运行时在哪，烧录时在哪。答错了，程序要么取指到空区域，要么复制错数据。

map 文件里 `.data` 一般会同时给出 VMA 和 LMA。很多人只看 VMA，觉得地址在 RAM 就对了，其实还要看 LMA 是不是落在 Flash。两个都对，复制代码才不会搬错。

VMA 和 LMA 的差值，在启动复制代码里通常是一个常量。这个常量一旦变了，复制代码就要跟着改。很多人只改链接脚本，不改启动代码，问题就出来了。

### 34.3.2 一个能跑的链接脚本骨架

下面这段可以直接拿来改。中断向量、栈顶这些，还得按你的芯片补。

ld

```
ENTRY(Reset_Handler)

MEMORY
{
  FLASH (rx) : ORIGIN = 0x08000000,
               LENGTH = 16M
  RAM (rwx)  : ORIGIN = 0x20000000,
               LENGTH = 128K
}

SECTIONS
{
  .isr_vector : {
    KEEP(*(.isr_vector))
  } > FLASH

  .text : {
    *(.text*)
    KEEP(*(.init))
    KEEP(*(.fini))
  } > FLASH

  .rodata : {
    *(.rodata*)
  } > FLASH

  _sidata = LOADADDR(.data);

  .data : {
    _sdata = .;
    *(.data*)
    _edata = .;
  } > RAM AT> FLASH

  .bss : {
    _sbss = .;
    *(.bss*)
    *(COMMON)
    _ebss = .;
  } > RAM
}
```

`.isr_vector`、`.text`、`.rodata` 用 `> FLASH`，VMA 和 LMA 都在 Flash，这就是 XIP 的部分。

`.data` 用 `> RAM AT> FLASH`。`> RAM` 管 VMA，`AT> FLASH` 管 LMA。它告诉链接器：运行时地址在 RAM，初始字节放 Flash，启动时搬过去。

`_sidata = LOADADDR(.data);` 取的是 `.data` 的 LMA，启动代码拿它当复制源。

`.bss` 用 `> RAM`，运行时在 RAM，启动时清零，不占 Flash。

`.isr_vector` 放在最前面是有原因的。复位后 CPU 从向量表取初始栈指针和 Reset\_Handler 地址，位置不对，第一条指令就跑偏。XIP 应用还要注意 `SCB->VTOR`，后面排错会讲到。

启动代码里的复制循环一般长这样：

c

```
/* .data 的 LMA：Flash 源地址 */
extern uint32_t _sidata;
/* .data 的 VMA：RAM 目标地址 */
extern uint32_t _sdata;
/* .data 在 RAM 中的结束地址 */
extern uint32_t _edata;

uint32_t *src = &_sidata;
uint32_t *dst = &_sdata;

while (dst < &_edata) {
    *dst++ = *src++;
}
```

这个循环不复杂，但它依赖链接器给的符号完全正确。`_sidata`、`_sdata`、`_edata` 错一个，复制就从错误的 Flash 地址读，或者写到错误的 RAM 地址。程序可能还能跑，只是变量值莫名其妙。

这段代码还有个隐含前提：`.data` 的长度是 4 字节的整数倍。链接脚本里如果没对齐，按 word 复制可能多搬或少搬。加个对齐，省得后面出怪问题。

链接时我有个习惯，把 map 文件打开，搜索 `.data`，看 VMA 和 LMA 两列。跟链接脚本、启动代码里的符号对一遍，比出问题后查两天划算。

### 34.3.3 AT> 到底改了什么

`AT>` 只影响一件事：这个输出段的 LMA 放哪。

`> RAM` 让 VMA 在 RAM，`AT> FLASH` 让 LMA 在 Flash。两个合起来，才是“运行时在 RAM，烧录时在 Flash”。

不写 `AT>`，链接器默认让 LMA 跟着 VMA 走。`.data` 就变成运行时在 RAM、烧录时也在 RAM。烧录工具把初值写进 RAM 地址，掉电就没了，启动后自然不对。

看到 `.data : { ... } > RAM` 没有 `AT> FLASH`，我基本可以判定这个链接脚本有问题。这不是风格问题，是数据没落盘。

有个项目，`.data` 的初值在 map 文件里看着在 Flash，实际烧录时被工具裁掉了。上电后全局变量全是 0，程序还能跑，只是逻辑不对。查了两天才发现是烧录配置的问题。

烧录工具的行为也要确认。有的工具按 ELF 段加载，有的按 bin 文件偏移写。链接脚本对了，烧录配置错了，结果一样。

我现在看烧录配置，会先确认它是按 ELF 还是 bin，起始地址填的是链接地址还是烧录偏移。这两个问题问清楚，能省很多来回。

### 34.3.4 ALIGN\_WITH\_INPUT

多个输出段都用 `> RAM AT> FLASH` 时，GNU LD 默认可能在 Flash 里插对齐填充，导致不同段的 VMA 和 LMA 差值不一致。

ld

```
.data.rel.ro : { *(.data.rel.ro) } > RAM AT> FLASH
.data        : { *(.data) }        > RAM AT> FLASH
```

没有 `ALIGN_WITH_INPUT`，链接器可能给 `.data` 插一段填充，`.data` 的 VMA − LMA 就跟 `.data.rel.ro` 不一样。启动复制代码通常假设整个可写区域能用一次 memcpy 从连续 Flash 搬到连续 RAM。差值一旦不一致，它按统一偏移去读，源地址就错了。

之前有个项目，Debug 构建正常，Release 构建某个全局变量初值不对。查了两天，回头一看是链接脚本少了个 `ALIGN_WITH_INPUT`。这类问题不一定立刻挂，可能只是某个变量偶尔不对，在特定编译选项下才露头。

用一组数字说明。假设链接器本来安排：

```
.data.rel.ro   VMA = 0x2000_0000   LMA = 0x0801_0000   差值 = 0x1800_0000
.data          VMA = 0x2000_0400   LMA = 0x0801_0400   差值 = 0x1800_0000
```

两段差值一致，启动代码可以按 `LMA = VMA − 0x1800_0000` 统一算源地址。

如果链接器在 `.data` 前插了一段对齐填充，让 `.data` 的 LMA 变成 `0x0801_0410`，VMA 仍是 `0x2000_0400`，差值就变成 `0x17FF_FFF0`。启动代码还按 `0x1800_0000` 算，读到的源地址就比真实地址低 16 字节，变量初值整体错位。

这类错误最迷惑人的地方是偏移量往往不大，复制出来的数据“看起来像那么回事”，程序不会立刻崩溃，而是在某个依赖初值的逻辑里偶发异常。

`ALIGN_WITH_INPUT` 的作用，就是强制链接器保持多个输出段之间 VMA 与 LMA 的差值一致。Zephyr 的链接器基础设施用了这个属性，让 `z_data_copy()` 能用一条 `memcpy` 完成复制：

c

```
/* VMA 是 RAM 目标，LMA 是 Flash 源 */
z_early_memcpy(
    &__data_region_start,
    &__data_region_load_start,
    __data_region_end
      - __data_region_start);
```

LLD 不支持这个属性时，用 `--omagic` 模拟，保持每个段的 LMA − VMA 差值恒定。

修正后的写法：

ld

```
.data.rel.ro : ALIGN_WITH_INPUT {
  *(.data.rel.ro)
} > RAM AT> FLASH

.data : ALIGN_WITH_INPUT {
  *(.data)
} > RAM AT> FLASH
```

这段我建议新项目直接照抄，别等出事再补。链接脚本阶段锁死，成本最低。

这个属性不是万能药。它要求链接脚本里的段顺序和启动复制代码的假设一致。你要是自己写了一段复杂的复制逻辑，还是得对着 map 文件确认一遍。

我会在启动代码里加一句断言，确认 `_edata - _sdata` 和 `_sdata - _sidata` 的关系符合预期。跑一次就知道链接脚本有没有按你想的排。

### 34.3.5 地址对照

**VMA**

**谁决定：**链接脚本

**XIP 代码段：**Flash 窗口地址

**数据段：**RAM 地址

**LMA**

**谁决定：**链接脚本（`AT>`）

**XIP 代码段：**等于 VMA

**数据段：**Flash 中的存放地址

**CPU 取指/访存地址**

**谁决定：**运行时硬件

**XIP 代码段：**非 PIC 时通常等于 VMA；MMU 开时为 VA

**数据段：**等于 VMA（RAM 地址）

**PA**

**谁决定：**MMU 或恒等映射

**XIP 代码段：**落在 Flash 窗口

**数据段：**落在 RAM 窗口

**Flash 内部地址**

**谁决定：**控制器

**XIP 代码段：**PA − Flash 窗口基址

**数据段：**不适用（数据已搬走）

![图 3　VMA、LMA 与 Flash/RAM 的关系](SoC相关知识_AI_assets/image-0097.png)

图 3：只读段 VMA = LMA，留在 Flash；`.data` 的 LMA 在 Flash、VMA 在 RAM，启动时复制。

这张表可以对照 map 文件看：`.text` 的 VMA 在不在 Flash 窗口，`.data` 的 VMA 和 LMA 是不是一个 RAM 一个 Flash，启动代码的符号是不是指向这两个地址。三步对上，基本盘就稳了。

链接脚本决定“程序认为自己在哪里”，MMU 决定“CPU 发出的地址怎么到控制器”，控制器决定“PA 怎么变成 Flash 内部偏移”。三者协同，XIP 才成立。

## 34.4 启动阶段

上电的时候，DDR 还没起来，你让代码去哪？只能从 BootROM 和 SRAM 里先跑。XIP 在这个阶段不是性能选择，是没得选。

### 34.4.1 BL1 为什么从 ROM 或 Flash 直接跑

DDR 没初始化，系统里能用的只有芯片内部 BootROM 和很小的 SRAM。第一阶段引导程序，TF-A 里的 BL1，或者 Xilinx 平台上的 FSBL，必须在 DDR 可用之前开始执行。

它没条件先把自己复制到 DDR 再跑，因为 DDR 控制器还没配，颗粒也没初始化。只能从上电后就能寻址的存储器里直接取指。

这就是 XIP 在启动阶段的位置：不是优化，是约束下的必然。

BL1 要在很小的 SRAM 里把 DDR 拉起来，代码体积和栈空间都得抠着用。这个时候谁也不会想着把整个 BL1 搬到 DDR，因为 DDR 还没准备好。

BootROM 里的代码还会做时钟、电源、启动介质的选择。BL1 接手的时候，这些基础配置已经有了，但 DDR 通常还没有。

### 34.4.2 BL1 的 RO 段和 RW 段

TF-A 文档写得很清楚：BL1 完全就地执行，但它需要可写内存放可变数据。`.data` 段必须在执行任何 C 代码之前从 ROM 重定位到 RAM。

同一个 BL1 镜像，两副面孔。RO 段留在 ROM 或 Flash，VMA = LMA，完全 XIP。RW 段启动时从 ROM 复制到 SRAM，之后按 RAM 地址访问。

![图 4　BL1 的 RO 段与 RW 段](SoC相关知识_AI_assets/image-0098.png)

图 4：RO 段就地取指，RW 段复制到 SRAM。两条路径最终汇合到 BL1 的基础初始化。

TF-A 为此定义了 `__DATA_ROM_START__`、`__DATA_RAM_START__`、`__DATA_SIZE__`。链接脚本把 RO 和 RW 分到不同区域，启动代码加复制逻辑。不是可选优化，是让 C 代码能正常读写全局变量的前提。

FVP 上 BL1 最初在 Trusted ROM 的 `0x0`，Juno 上在 Flash 的 `0x0BEC0000`。可写数据运行时重定位到 Trusted SRAM 顶部。平台地址不同，模式一样：RO 就地执行，RW 搬到 SRAM。

BL1 的 C 代码能跑起来，前提就是 RW 段已经搬好、`.bss` 已经清零。这个顺序错了，全局变量和栈都不可靠。

BL1 的链接脚本通常还会把栈放在 SRAM 顶部，栈向下长。栈和 RW 段撞上，表现可能是随机的，查起来很烦。map 文件里看一眼栈顶和 RW 段结束地址，能提前发现。

### 34.4.3 FSBL 跳 XIP 应用

Xilinx 平台的启动流程更完整。FSBL 把 XIP 应用的执行地址和数据地址通过共享内存传给 SSBL，SSBL 做跳转准备。

关键几步：把低 OCM 重映射到高地址，匹配应用链接在高 OCM 的数据段；从 QSPI 把数据段复制到高 OCM；跳转前关 Cache 和 MMU，让应用从已知地址状态开始。

为什么关 Cache 和 MMU？Bootloader 阶段的 Cache 里可能还留着旧地址的指令和数据，MMU 页表也可能按 Bootloader 的布局映射。应用启动代码要重新建这些配置。跳转前不清理，应用刚跑几条指令就可能读到旧内容，或者走进一张不再适用的页表。

这条链任何一环对不上，跳转瞬间就是 HardFault。碰到过链接脚本把数据段放高 OCM，FSBL 没做重映射，CPU 还按低 OCM 访问，读出来全是错的。

还有一次，应用链接地址和烧录偏移差了一截，FSBL 跳过去取到的第一个字不是有效指令。打印跳转地址和烧录地址一对，问题很明显。地址这个东西，别靠猜。

FSBL 跳转前还要确认中断是关的。中断开着跳过去，应用向量表还没设好，一个中断就能把你带进 HardFault。

## 34.5 为什么是 NOR

为什么 NAND 不行？不是速度慢，是读法不一样。

| 特性 | NOR Flash | NAND Flash / eMMC |
| --- | --- | --- |
| 读取方式 | **随机访问** ，可按字节/字读 | 按页读取，随机访问能力弱 |
| 能否直接取指 | **可以** | **通常不可以** |
| 内部状态机 | 有 Read Array 状态，地址直接返回数据 | 需要页缓冲和命令序列 |
| 典型用途 | XIP、Boot ROM、小代码存储 | 大容量数据存储 |

NAND 读操作以页为单位，先发命令、发地址、等就绪、从页缓冲读数据。这个流程适合大块搬运，但 CPU 取指要的是“给地址，马上给指令”，粒度对不上。eMMC 也一样。

从结构上看，NOR 单元并联，给定地址能直接定位；NAND 单元串联，读必须按页整体操作。这个差异决定了 NOR 适合随机读小数据，NAND 适合顺序读大块数据。CPU 取指恰好是前者，而且地址随时可能跳。

也有人想把 NAND 映射成 XIP 省 RAM，回头还是放弃了。不是软件不努力，是介质语义不匹配。

NAND 有页缓冲，eMMC 有命令协议，它们适合大块数据搬运。CPU 取指要的是随机、细粒度、可重复的读，这个语义只有 NOR 给得比较直接。

NOR 的容量一般不大，几 MB 到几十 MB 常见。代码量上去以后，要么换更大容量的 NOR，要么把一部分代码搬到 RAM。这个取舍在选型时就要想清楚。

XIP 的介质前提就两条：NOR Flash，控制器支持内存映射。缺一不可。只有 NOR 没有映射，CPU 还是只能通过寄存器间接读；只有映射没有 NOR，读出来的也不是可直接执行的指令流。

还有一点，NOR 的读命令模式要和控制器匹配。单线、四线、八线，命令字节和 Dummy Cycle 都不一样。模式配错，读出来的数据可能是错的。

## 34.6 性能

XIP 慢不慢，得看你怎么用。Cache 开没开、MPU 怎么配、Dummy Cycle 跟没跟着频率走，差别很大。

### 34.6.1 量级

我看到过一组测试数据：访问 SRAM 里的数据，顺序访问大约比 QSPI 快 4.3 倍，随机访问大约快 7.8 倍。这组数字说明，XIP 的瓶颈更多在数据访问，不在代码取指。代码有 Cache 和空间局部性，随机数据访问没有。

QSPI 带宽本身也有限。四线模式、64 MHz 时钟，理论带宽大约 30 MB/s；实际 EDMA 传输往往不到 20 MB/s，效率六成多。取指还要叠上命令、地址、Dummy Cycle 和总线仲裁。

评估 XIP 性能，不能只算“时钟乘线宽”。协议开销和总线竞争都得算进去。

测性能时，我会让人分别测三个时间：同一段代码从 SRAM 跑、从内部 Flash 跑、从外部 QSPI XIP 跑。三个数字放一起，瓶颈在哪基本就清楚了。只测总启动时间，容易被时钟初始化和外设配置淹没。

如果 SRAM 和 Flash 的取指时间差不多，先别怀疑 Flash，看看是不是代码已经在 Cache 里，或者测量点没打对。

### 34.6.2 Cache 和 MPU

Cache 是第一杠杆。代码第一次从 QSPI 取指后进 Cache，后面直接从 Cache 返回，不再访问 QSPI。

但 MPU 把外部 Flash 区域配成 bypass Cache，CPU 就每条指令都直接从 Flash 取。Cache 基本等于白配。

Infineon 社区里有个案例，很多示例代码默认关 Cache。有人直接拿来跑 XIP，以为自己在跑 Cache，其实每条指令都走 QSPI。这种配置下提频率，效果当然有限。

对取指和读操作，QSPI 区域在 MPU 里应该配成 Normal memory，才能吃到 Cache。配成 Device 或者 bypass，性能是另一回事。

![图 5　Cache 命中与未命中的路径](SoC相关知识_AI_assets/image-0099.png)

图 5：命中时直接返回；未命中才走 QSPI。MPU 配成 bypass，相当于把“命中”这条路封死。

先确认运行时实际生效的 MPU 配置，不要只看代码里写了什么。很多工程有 Bootloader 一套、应用一套、低功耗又一套，最终生效的未必是你以为的那套。

有个简单的验证方法：把同一段只读代码分别从 Flash 和 RAM 跑，比较耗时。差距接近“每次都走 QSPI”，Cache 多半没生效；差距明显缩小，说明 Cache 至少在干活。

MPU 配置表最好只留一份，Bootloader 和应用共用，或者应用启动时显式重配。多份配置表最容易出现“代码里改了，运行时没生效”。

之前一个工程，三份 MPU 表分别放在 Bootloader、应用和低功耗唤醒里。平时跑应用没问题，一进低功耗再唤醒，Flash 区域就变成 bypass，性能直接掉下来。

### 34.6.3 预取、合并读、Dummy Cycle

预取是控制器在 Cache Miss 时多拉相邻数据，靠代码的空间局部性摊薄固定开销。合并读是连续地址的请求跳过重复命令头，只靠持续时钟出数据。

Dummy Cycle 要跟着频率调。100 MHz 加到 166 MHz，如果 Dummy Cycle 还按原来的值，时序可能不满足，或者性能提升被抵消。这个参数不跟着频率改，性能肯定上不去。

还有个容易忽略的点：程序里有轮询循环时，预取器可能因为取指目标频繁跳转而失效。轮询代码量不大，但跳得勤，预取刚拉进来，CPU 已经跳回循环开头。把轮询程序放到 Flash 之外，或者使能指令缓冲，会好一些。

轮询代码放 SRAM 或 ILM 里，取指不占 QSPI 带宽，响应也会稳一些。这个改动不大，效果往往比单纯提频率明显。

Dummy Cycle 的值不是越小越好。太小，时序不满足；太大，每次读都多等几个周期。按 Flash 手册和控制器时序算，别拍脑袋。

### 34.6.4 加密 XIP

Flash 内容加密、实时解密 XIP，解密本身有开销。Silicon Labs 的文档给过 25% 到 43% 的执行速度下降。具体到你的芯片，得看解密通道和 Cache 配置，不能直接套。

如果系统对控制环周期很敏感，我会先做加密前的性能基线，再开加密对比。别等量产前才发现周期不够。

对实时性敏感的系统，这笔开销要提前算进预算。别等上线了才发现控制环周期变长。

## 34.7 安全启动

安全启动一开，XIP 的玩法就变了。

### 34.7.1 LPC54S0xx 的例子

NXP 的 LPC54S0xx 很有代表性。它没有用于代码和数据存储的内部 Flash，镜像必须放外部，或者由 CPU 从外部存储器 XIP 执行。

但安全启动启用后，Boot ROM 会先把用户镜像加载到片上 RAM，验证通过才转移控制权。安全可启动镜像的大小，code + RO + RW，必须小于一个 RAM 块。LPC54S0xx 的上限是 192 KB。

应用代码超过 192 KB，又开了安全启动，把镜像拆成安全可启动部分和 XIP 部分是必要步骤。

192 KB 这个上限不是让你把代码砍到 192 KB，而是提醒你：安全启动的镜像大小受 RAM 块限制。应用一大，拆分就是迟早的事。

![图 6　安全启动下的镜像拆分](SoC相关知识_AI_assets/image-0100.png)

图 6：核心安全代码先加载到 RAM 验证，大块非敏感代码走外部 Flash XIP。

### 34.7.2 安全与 XIP 怎么共存

安全启动和 XIP 不是简单的开/关关系。可以通过分区共存：核心安全代码加载到 RAM，验证、解密、执行；大块非敏感代码走 XIP，在外部 Flash 就地执行。

为什么一定要先搬到 RAM？因为验证必须在执行前完成。外部 Flash 里的内容在验证前只能当不可信数据。直接取指，CPU 可能在验证完成前就执行了被篡改的指令。先搬、再验、再交控制权，才能保证执行的代码已经被信任。

这不是 XIP 不安全，是“未验证的 XIP”不安全。

安全启动的验证和普通启动不一样，它多了签名、解密、回滚这些步骤。每一步都可能改变镜像在 RAM 里的布局，链接脚本要跟着变。

拆分以后，两部分镜像的签名和加载地址要分别配。安全部分验证通过，跳到 XIP 部分，XIP 部分的入口地址和向量表也要对。任何一处对不上，表现都是跳过去就挂。

拆分还会影响升级。安全部分和 XIP 部分的版本、签名、回滚策略要一起设计，不能只考虑第一次启动。

代价是链接脚本要拆、启动流程要拆、签名要拆。哪一环没对齐，都会出现安全部分能启动、XIP 部分跳过去挂掉。

## 34.8 操作系统层

到了操作系统层，XIP 就不只是链接脚本的事了。

### 34.8.1 Linux 的 CONFIG\_XIP\_KERNEL

Linux 支持 XIP。`CONFIG_XIP_KERNEL` 让内核从 CPU 可直接寻址的非易失性存储器运行，目的是省 RAM。`.text` 不加载到 RAM，`.data`、栈这些可写段还是复制到 RAM。

XIP 内核不压缩，所以占 Flash 更大。普通内核压缩后启动时解压到 RAM，XIP 省了解压，但 Flash 里放的是未压缩代码。`XIP_PHYS_ADDR` 指定内核在 Flash 里的物理位置，默认 `0x00080000`，要按实际 Flash 布局改。

它在 ARM 上依赖 `!ZBOOT_ROM`，开了自解压 ROM 启动，XIP 路径就不可用。构建目标也从 `zImage` 变成 `xipImage`。

我没在量产 Linux 上用过 XIP，只看过文档和几块开发板。具体到你的内核版本和板子，还是得翻 Kconfig 和 TRM。

XIP 内核的启动参数、设备树、Flash 布局都要一起看。只改一个配置项，大概率起不来。

XIP 内核的调试也比普通内核麻烦。代码不在 RAM，断点、单步、反汇编都要考虑 Flash 映射。用仿真器的时候，先确认它能看到外部 Flash 窗口。

### 34.8.2 Zephyr 和 nRF5340

Zephyr 里常见的不是整个应用都在外部 Flash，而是内部 Flash 加外部 QSPI XIP 的混合布局。

以 nRF5340 为例，外部 Flash 映射到 XIP 区域。要做这种拆分，得同时配 `CONFIG_XIP_SPLIT_IMAGE`，适配 MCUboot 的镜像签名；写自定义链接脚本，描述 `EXTFLASH` 内存块，把 `.text`、`.data` 链到外部地址；静态分区管理器把外部 QSPI XIP 代码分区纳入整体布局。

这套配置的价值是把核心实时代码留在内部 Flash 或 SRAM，大块非关键代码放外部 Flash，成本和容量之间取平衡。代价是链接脚本、分区管理器、构建系统、签名要一起改，任何一处不一致都可能编译通过、烧录成功、启动挂掉。

有人只改了链接脚本，忘了分区管理器和签名，编译能过，烧录也能过，启动就是不过。这种问题查起来很费时间，因为每个环节看起来都对。

nRF5340 的双核结构还会让这件事更复杂。应用核和网络核的镜像布局、分区表要一起看，别只盯一个核的链接脚本。

### 34.8.3 RT-Thread 和 HPM6000

RT-Thread 生态里，先楫半导体 HPM6000 通过 XPI 总线外挂 Flash，支持原地执行和拷贝到 RAM 两种方案。

原地执行靠 Cache 平衡成本和速度，适合大尺寸应用。拷贝到 RAM 靠连续内存空间，规避 Flash 不支持 RWW 的限制，执行性能更好。

HPM6000 的 ILM 值得说一下。RISC-V CPU 从 ILM 取指可以做到零等待，ILM 访问时钟和 CPU 主频一致，一级 I-Cache 对 ILM 无效。这说明 XIP 性能不能只看主频，还要看代码实际落在哪块存储。

如果关键代码被迫从外部 Flash 取指，而它本来可以放 ILM，实际体验差距会很明显。反过来，把所有代码都塞进 ILM，容量又不够。工程上的做法通常是分层：最热的放 ILM 或 SRAM，次热的放内部 Flash，大块非关键代码放外部 Flash。

这套分层思路不限于 HPM6000。你换一颗芯片，只要问自己三个问题：哪些代码最热、哪些数据必须可写、哪些代码可以慢一点。答案出来，布局大概就定了。

ILM 不是越大越好。它占的是片上 SRAM，挤占数据空间。代码放多少、数据放多少，得按实际热点分配。

具体放多少，我一般先跑一版带 profiling 的固件，看热点函数排布，再决定搬哪些。拍脑袋搬，容量很容易不够。

## 34.9 排错

排 XIP 的故障，我一般先问三个问题：跳转地址对不对，向量表在哪，链接脚本怎么写的。大部分问题能在这三件事里找到线索。

### 34.9.1 跳转就 HardFault

先打印 FSBL 里跳转的目标地址，和 `app.bin` 实际烧录地址对一遍。链接脚本里的 `FLASH_ORIGIN` 和烧录偏移不一致，跳转就落到无效区域。碰到过链接脚本认为应用从 `0x0800_0000` 开始，实际烧到 `0x0802_0000`，跳过去取到的是旧数据。

再看目标前两个 word。第一个应该是初始栈指针，第二个是 Reset\_Handler 地址。读出 `0xFFFFFFFF` 或者明显异常的值，说明 Flash 里没有有效镜像。这时候别怀疑应用代码，先查烧录偏移、镜像头和烧录工具配置。

然后看 `SCB->VTOR`。向量表没重定位，主循环可能能跑，中断一来就 HardFault。Bootloader 的向量表里没有应用的中断处理函数，异常一来就挂。这个坑我见过不止一次，症状很像“应用跑飞了”，其实是中断还在往老向量表跑。

重设 VTOR 的时候，向量表地址要按你的链接脚本对齐。有的 Cortex-M 对向量表对齐有要求，具体看芯片。地址没对齐，VTOR 写进去也可能不生效。

如果应用和 Bootloader 共用一份向量表，改动起来要更小心。两边都以为自己管中断，结果谁也没管对。

这种问题在带 Bootloader 的项目里很常见，尤其是应用和 Bootloader 由不同人维护的时候。向量表、链接地址、启动参数，最好在一张表里写清楚。

还要看 Flash 时序和等待周期。Bootloader 和 App 可能跑在不同系统时钟下，等待周期设置不一样。App 启动后没重新配，高频运行时可能取指错误。在最终工作频率下初始化 Flash 和等待周期，别沿用 Bootloader 阶段的低频配置。

我见过一个板子，Bootloader 在低频下跑得好好的，应用把主频提上去，Flash 等待周期没改，取指偶尔错一条，表现就是随机 HardFault。把等待周期按最终频率重配，问题消失。

### 34.9.2 变量值不对、随机崩溃

这类问题比 HardFault 难查，因为它不给你明确的异常现场。

优先怀疑 VMA/LMA 错位。XIP 场景下 `.data` 的 VMA 在 RAM，LMA 在 Flash。链接脚本没用 `AT>`，或者多个可写段的 VMA/LMA 差值不一致，启动复制就会从错误的 Flash 偏移搬数据。

表现可能是全局变量初值不对，改成局部变量就正常；Debug 构建正常，Release 构建异常；改链接顺序后问题消失或者转移；运行一段时间随机崩溃，栈或堆内容异常。

我一般先看 map 文件里 `.data` 的 VMA/LMA 差值，再看启动代码的复制符号是不是和链接脚本同名，再看复制长度有没有覆盖整个可写区域。三步都对齐，再回去怀疑 Cache、MPU 或中断。顺序反过来，容易在业务代码里绕很久，回头一看只是链接脚本少了一行 `AT>`。

这类问题最怕一开始就怀疑编译器。编译器有问题的时候有，但概率比链接脚本低得多。先把 map 文件和复制符号对一遍，能省很多时间。

如果 Debug 正常、Release 异常，先对比两套链接脚本和优化选项。优化会改变段的大小和顺序，原本紧挨着的段可能被拉开，VMA/LMA 差值就变了。

### 34.9.3 频率提了，性能不变

Infineon 社区有个案例，QSPI 从 100 MHz 提到 166 MHz，性能只改善约 1 ms。遇到这种情况，我一般按下面几条排。

先看 MPU 和 Cache。外部 Flash 被配成 bypass，每条指令都走 QSPI，频率提升被访问延迟吃掉。这种配置下，你怎么调 Flash 参数都没用。

再看 Dummy Cycle。频率提了，Dummy Cycle 没跟着改，时序不满足，或者性能提升被抵消。这个参数不跟着频率走，性能肯定上不去。

再看系统总线和仲裁。Flash 接口快了，SoC 内部总线可能成了新瓶颈。分别测每个存储器的取指时间，能看出瓶颈在哪。

再看访问粒度。每次只读几个字节，命令、地址、Dummy Cycle 的固定开销占大头，时钟提上去收益也有限。增大连续访问量，才能看出真实吞吐。

如果四个方向都排完还是没改善，我会怀疑测量方法本身。比如总启动时间里混着外设初始化，Flash 的几毫秒被淹没了。把测量点拆细，再下结论。

测量的时候尽量用 GPIO 翻转或者周期计数器，别用打印。打印本身会改变时序，测出来的数字不准。

### 34.9.4 故障速查

跳转瞬间 HardFault

**第一怀疑：**跳转地址 / 向量表 / 镜像未烧录

**验证手段：**打印跳转地址；读目标前两个 word；检查 `SCB->VTOR`

跳转后中断一来就 HardFault

**第一怀疑：**向量表未重定位

**验证手段：**在 App 启动代码中重设 `SCB->VTOR`

跳转后运行异常，频率相关

**第一怀疑：**Flash 时序/等待周期失配

**验证手段：**在最终频率下初始化 Flash 和等待周期

变量值错误、随机崩溃

**第一怀疑：**VMA/LMA 错位

**验证手段：**检查 `AT>` 与 `ALIGN_WITH_INPUT`

频率提升但性能几乎不变

**第一怀疑：**Cache/MPU、总线瓶颈、Dummy Cycle

**验证手段：**确认 Flash 区域为 Normal memory；检查 MPU bypass；重算 Dummy Cycle；增大访问粒度

![图 7　XIP 故障排查决策树](SoC相关知识_AI_assets/image-0101.png)

图 7：先按现象分流，再按地址、向量表、链接脚本、性能四个方向逐项排除。

## 34.10 什么时候别用 XIP

什么时候别用 XIP？我的判断很简单：代码大、性能优先、功耗敏感，就别硬上。

### 34.10.1 硬前提和隐藏代价

硬前提两条：NOR Flash，控制器支持内存映射。NAND 和 eMMC 不支持 XIP，代码必须在启动时 shadow 到 RAM。这里的 shadow 就是把代码从存储介质复制到 RAM，再从 RAM 执行。

隐藏代价也不少。代码不能压缩，Linux XIP 内核也明确不压缩，Flash 占用更大。功耗不友好，QSPI 持续活动，电池设备要算这笔账。XIP 不等于零 RAM，`.data`、`.bss`、栈、堆还在 RAM。安全启动可能要求镜像先进入 RAM 验证，超过 RAM 块大小就得拆。

这些代价在选型阶段容易被忽略。等硬件定型、代码写完，再发现 RAM 不够或安全启动放不下，改动成本就高了。

我见过一个项目，选型时觉得 XIP 省 RAM，代码越加越多，后面 RAM 不够，只能把一部分代码搬回 RAM，链接脚本和启动流程又改了一遍。早点算这笔账，能少返工。

功耗这笔账也要算。QSPI 持续活动，对电池设备不友好。有的项目为了省几 MB RAM，换来的是待机电流上去，划不划算要看产品。

我一般把选型压成四个问题：介质是不是 NOR，控制器支不支持内存映射；去掉只读代码后 RAM 够不够放 `.data`、`.bss`、栈、堆；有没有安全启动，镜像是不是小于一个 RAM 块；系统对功耗、实时性、随机数据访问是不是特别敏感。四个问题里有一个不理想，就要重新评估，别默认“能就地执行就一定更省”。

### 34.10.2 横向对比

**NOR / QSPI NOR****支持**

**启动方式：**可直接取指

**典型场景：**启动代码、小容量代码、实时性不极端

**NAND****不支持**

**启动方式：**先拷贝到 RAM

**典型场景：**大容量存储

**eMMC / SD****不支持**

**启动方式：**先拷贝到 RAM

**典型场景：**大容量系统

这张表是介质层面的判断。具体到芯片，还要看控制器的窗口数量、是否支持 XIP、有没有加密通道。别只看介质。

### 34.10.3 选型顺序

![图 8　代码存储与 XIP 选型决策](SoC相关知识_AI_assets/image-0102.png)

图 8：先看介质，再看代码量与 RAM，再看安全启动是否要求镜像先进入 RAM。点击图片可放大查看。

我的顺序是这样：介质不是 NOR，直接放弃 XIP，走拷贝到 RAM。是 NOR，但代码量大、性能优先，还是优先拷贝到 RAM 全速执行。只有代码小、RAM 紧张，才考虑 XIP。开了安全启动，再单独看镜像是不是超过 RAM 块，超过就拆。

这个顺序不是死的。具体到你的芯片，得看 TRM、链接脚本和启动流程。我上面说的这些，是帮你少走弯路，不是替你做决定。

如果你不确定，我建议先做一个小实验：把同一段代码分别放在 Flash 和 RAM 里跑，测一下实际差异。数据比争论有用。

如果实验下来 XIP 和 RAM 的差距没有想象中大，说明你的代码局部性不错，XIP 可以继续用；差得远，就别硬省那点 RAM。

选型不是一次定终身，后面代码量变了，布局也要跟着调。

## 34.11 一页速查表

下面这张表是我排错时常用的顺序，贴在这里，省得翻前文。

这张表不替代手册，只是把最容易忘的几条放在一起。具体地址和参数，还是以你的芯片和链接脚本为准。

排错时先查地址，再查链接脚本，再看 Cache 和时序。顺序别反，反了容易在无关的地方绕。

```
XIP 的“就地”在哪：
  CPU 从 SoC 的 Flash 映射窗口取指，
  不是直接访问 Flash 芯片内部地址。

控制器做什么：
  串行 Flash 总线到并行总线的转换；
  窗口命中判断；
  PA 减窗口基址得到 Flash 内部偏移。

地址链路：
  链接 VMA（非 PIC 时通常等于 CPU 取指 VA）
  → MMU → PA → 减窗口基址 → Flash 内部偏移。

VMA 的本质：
  链接器给段的“运行时地址约定”，
  不是 CPU 硬件概念；
  非 PIC 时 CPU 取指地址通常等于 VMA，
  PIC/PIE 可以不同。

VMA/LMA：
  .text/.rodata 的 VMA = LMA，留在 Flash；
  .data 的 VMA 在 RAM、LMA 在 Flash，
  启动时复制。

链接脚本防坑：
  多个 VMA≠LMA 的段必须用
  ALIGN_WITH_INPUT，否则 memcpy 复制会读错源地址。

Flash 状态机：
  Read Array 状态才能 XIP；
  写操作会暂时破坏 XIP，写完需重新进入 Read Array。

启动阶段：
  BL1 完全就地执行（RO 段），但 .data 必须从 ROM 搬到 RAM；
  TF-A 用 __DATA_ROM_START__ / __DATA_RAM_START__ 标记。

性能：
  Cache 是第一杠杆；
  MPU 必须把 Flash 区域配置为 Normal memory；
  Dummy Cycle 随频率调整；
  轮询代码要移出 Flash 或使能指令缓冲。

安全启动：
  镜像可能先进入 RAM 验证；
  超过 RAM 块大小时拆分为
  安全可启动部分 + XIP 部分。

OS 层：
  Linux XIP 依赖 !ZBOOT_ROM，不压缩；
  Zephyr 用 CONFIG_XIP_SPLIT_IMAGE +
  链接脚本 + 分区管理器实现混合 XIP。

什么时候别用：
  代码量大、高性能计算、功耗敏感；
  NAND/eMMC 必须拷贝到 RAM。
```

---

聊到这里，我想留一个问题：在你的项目里，代码实际落在哪个存储区域？内部 Flash、外部 QSPI XIP、SRAM，还是 ILM？这个问题答不上来，性能优化大概率还没真正开始。
