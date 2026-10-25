<!-- toc-start -->

# 目录

[1. \[SDC实战编写参考\]](#1-sdc实战编写参考)  
　　[1.1 主时钟](#11-主时钟)  
　　[1.2 生成时钟/内部时钟](#12-生成时钟内部时钟)  
　　[1.3 时钟关系](#13-时钟关系)  
　　[1.4 I/O延迟](#14-io延迟)  
　　[1.5 输入延迟](#15-输入延迟)  
　　[1.6 输出延迟](#16-输出延迟)  
　　[1.7 时序例外](#17-时序例外)  
　　[1.8 多周期路径(必须成对)](#18-多周期路径必须成对)  
　　[1.9 设置false\_path](#19-设置false_path)  
　　[1.10 相关检查命令](#110-相关检查命令)  

<!-- toc-end -->

---

# 1. [SDC实战编写参考]

> 来源：https://mp.weixin.qq.com/s/-_vRzg5Qwuto8Iq-5XkpOA
> 作者：colonel
> update 2026/10/25 11 : 13

在进行综合时，输入件不仅有RTL filelist还有SDC时钟IO约束文件，专注介绍最小SDC编写实战参考指南；在写SDC约束时，建议按照流程顺序: 主**时钟****-->生成时钟-->时钟关系-->****IO****延迟-->时序例化-->检查；**

```
###########################################
# 1. 主时钟
# 2. 生成时钟（PLL / 分频 / 门控）
# 3. 时钟关系（同步/异步组）
# 4. 输入延迟/输出延迟
# 5. 时序例外（false_path / multicycle）
# 6. 检查命令
###########################################
```

## 1.1 主时钟

    根据顶层Port口上的时钟确定时钟；

```
# 建议写法
set CLK_PIN_XXX  [get_ports xxx]
create_clock -name CLK_NAME_XXX -period 10.0  $CLK_PIN_XXX -add
# 虚拟时钟，用于IO约束所用
create_clk -name ${CLK_NAME_XXX}_vir -period 10.0  -add
# 时钟不确定性
set_clock_uncertainty -setup 0.3 [get_clocks sys_clk]
set_clock_uncertainty -hold  0.1 [get_clocks sys_clk]
```

- -period单位 ns，公式：周期 = 1000 / 频率(MHz)
- 不写 -waveform默认 50% 占空比（0 上升、period/2 下降）

## 1.2 生成时钟/内部时钟

**规则：****PLL****输出、寄存器分频、门控时钟，一律用 generated\_clock，不要在输出口再 create\_clock**。

有时候还会有内部时钟的约束；

```
# pllcreate_generated_clock -name clk_200m \    -source [get_pins pll/CLKIN] \    -multiply_by 2 \    [get_pins pll/CLKOUT]# 分频create_generated_clock -name clk_div2 \    -source [get_pins div_reg/CK] \    -divide_by 2 \    [get_pins div_reg/Q]
```

## 1.3 时钟关系

    声明异步时钟域组；组内同步、组间异步。

```
# 声明时钟之间相互关系
set_clock_groups -asynchronous -group [list ${CLK_NAME_XXX} ${CLK_NAME_XXX_DIV2}]
set_clock_groups -asynchronous -group [list ${CLK_NAME_YYY} ${CLK_NAME_YYY_DIV2}]
#比如
set Tclk1 2.5  ;
#400MHz
set Tclk2 5    ;
#200MHz
 // generated clock
set Tclk3 10   ;
#100MHz
 // generated clock
set Tclk4 1000 ;
#1MHz
set clk1_name "clk_400"
set clk2_name "clk_200"
set clk3_name "clk_100"
set clk4_name "clk_jtag"
set unc_perc 0.05
create_clock -name $clk1_name -period $Tclk1 [get_ports clk]
set_clock_uncertainty -setup [expr $Tclk1 * $unc_perc]  [get_clocks $clk1_name]
create_generated_clock -name $clk2_name -source [get_pins u_clk_rst_gen/u_div_reg0/CP] -divide_by 2 [get_pins u_clk_rst_gen/u_div_reg0/Q] -master_clock $clk1_name
create_generated_clock -name $clk3_name -source [get_pins u_clk_rst_gen/u_div_reg1/CP] -divide_by 2 [get_pins u_clk_rst_gen/u_div_reg1/Q] -master_clock $clk2_name
create_clock -name $clk4_name -period $Tclk4 [get_ports jtag_tck]
set_clock_uncertainty -setup [expr $Tclk4 * $unc_perc]  [get_clocks $clk4_name]
set_clock_transition 0.4 [all_clocks]
set clk_list1 [list $clk1_name $clk2_name $clk3_name]
set clk_list2 [list $clk4_name]
set_clock_groups -asynchronous -group [get_clocks $clk_list1] -group [get_clocks $clk_list2]
```

    在 SDC 约束中，`set_clock_groups -asynchronous`的真正规则是：**组内同步（保留时序分析），组间异步（切断时序分析）**。

**`set_clock_groups -asynchronous`****的含义：**

1. **同一个****`-group`****列表内的时钟**：被视为**同步（相关）**。STA 工具会正常对它们之间进行建立/保持时间（Setup/Hold）检查。
2. **不同****`-group`****之间的时钟**：被视为**异步（无关）**。STA 工具会完全切断（等效于双向 `set_false_path`）这些跨组时钟域之间的时序路径分析。

## 1.4 I/O延迟

## 1.5 输入延迟

**含义**：指芯片的寄存器在时钟沿发出数据后，**数据经过外部走线和芯片输出延时（**$$T\_{co$$**），到达当前芯片输入端**的时间。

- **作用**：

- **最大输入延迟（-max）**：用于检查**建立时间（Setup Time）**。告诉工具数据最晚什么时候到达，确保数据有足够时间被内部寄存器正确采样。
- **最小输入延迟（-min）**：用于检查**保持时间（Hold Time）**。告诉工具数据最早什么时候到达，防止前一个数据过快到达而冲刷掉当前数据。
- ![](SDC_AI_assets/image-0001.png)

```
set_input_delay -clock sys_clk -max 2.0 [get_ports data_in]
set_input_delay -clock sys_clk -min 0.5 [get_ports data_in]
```

含义：外部器件在 sys\_clk 沿后最多 2ns 把数据送到引脚 → 片内可用时间 = 周期 - 2ns。

## 1.6 输出延迟

**含义**：指芯片的寄存器在时钟沿发出数据后，**数据离开经过走线到达下游芯片输入端，并且在下游芯片处需要满足的建立/保持时间**的总时间。

- **作用**：

- **最大输出延迟（-max）**：用于约束当前芯片到下游芯片的**建立时间**路径。
- **最小输出延迟（-min）**：用于约束当前芯片到下游芯片的**保持时间**路径。

```
set_output_delay -clock sys_clk -max 1.0 [get_ports data_out]
set_output_delay -clock sys_clk -min -0.2 [get_ports data_out]
```

![](SDC_AI_assets/image-0002.png)

## 1.7 时序例外

## 1.8 多周期路径(必须成对)

含义：多周期路径（Multicycle Path），即告诉时序分析工具：某条路径的数据传输不需要在一个时钟周期内完成，而是允许跨越 N 个时钟周期，从而放宽建库时间（Setup）或保持时间（Hold）的检查标准。

**作用：**

- **默认单周期规则**：工具默认所有路径都是单周期，即 Launch（发射）边沿与 Capture（采样）边沿相差 1 个周期，Setup 检查目标为下一个沿，Hold 检查目标为同个沿。
- **改变检查窗口**：通过该命令，你可以把 Setup 或 Hold 的检查边沿向后（或向前）移动 N 个时钟周期，避免对慢速组合逻辑或使能信号控制的路径进行错误的 Setup 违例（Violation）报错。

```
# set_multicycle_path <path_multiplier> [-setup | -hold] [-start | -end] [-from <StartPoint>] [-through <ThroughPoint>] [-to <EndPoint>]
# 周期建立
set_multicycle_path 2 -setup -from [get_pins reg_a/Q] -to [get_pins reg_b/D]
# 保持建立
set_multicycle_path 1 -hold  -from [get_pins reg_a/Q] -to [get_pins reg_b/D]
```

**`-setup`****/****`-hold`**：分别针对建库时间或保持时间进行设置

- **`-start`****/****`-end`**：

- `-start`：基于**发射时钟（Launch Clock）**的边沿来计算（Hold 默认行为）。
- `-end`：基于**采样时钟（Capture Clock）**的边沿来计算（Setup 默认行为）。

**`-from`****/****`-through`****/****`-to`**：指定路径的起点、中间节点和终点。

## 1.9 设置false\_path

含义：告诉工具**不要对它进行建立时间（Setup time）和保持时间（Hold time）的检查**。

应用场景：

在实际设计中，以下几种情况通常需要设定`set_false_path`：

- **跨时钟域（CDC - Clock Domain Crossing）：**当信号从一个时钟域传递到另一个**异步（Asynchronous）时钟域**时，由于时钟相位关系不确定，静态时序分析（STA）无法准确计算。这类路径通常会透过同步器（如双触发器同步器）或非同步FIFO 来处理，而在SDC 中则需要对这条跨时钟域的路径设定False Path。
- **静态或准静态信号（Static/Quasi-static Signals）：**某些信号在晶片上电初始化后就固定不变（例如：配置暂存器设定、控制模式选择信号、硬体ID 等）。这些信号在电路正常工作时不会发生跳变，因此不需要进行时序检查。
- **互斥****路径（Mutually Exclusive Paths）：**例如经由多路选择器（MUX）选择的两条路径，在硬体架构上**绝对不可能同时有效**。
- ...

**优先使用****`set_clock_groups`****：**如果是要切断两个异步时钟域之间的所有时序关系，现代SDC 更推荐使用`set_clock_groups -asynchronous`，这比针对个别时钟设定`set_false_path`更安全且不易出错。

```
# set_false_path -from [get_pins reg_a/CP] -to [get_pins reg_b/D]
```

## 1.10 相关检查命令

```
check_timing                      ;# 看有没有未约束的时钟/端口
report_clock                      ;# 确认时钟名、周期、源对不对
report_clock_networks             ;# 看生成时钟有没有挂上
report_analysis_coverage          ;# 路径覆盖率
report_timing -delay_type max     ;# setup
report_timing -delay_type min     ;# hold
以上是编写SDC约束的顺序流。
```

![时序分析基本概念介绍——SDC概述_sdc约束-CSDN博客](SDC_AI_assets/image-0003.png)
