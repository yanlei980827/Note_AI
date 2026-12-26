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
[2. SDC 约束全景串联：从碎片到体系](#2-sdc-约束全景串联从碎片到体系)  
　　[2.1 SDC 全景图谱](#21-sdc-全景图谱)  
　　　　[2.1.1 约束的依赖链](#211-约束的依赖链)  
　　[2.2 约束之间的交互](#22-约束之间的交互)  
　　　　[2.2.1 约束的"离你最近"原则](#221-约束的离你最近原则)  
　　　　[2.2.2 常见交互案例](#222-常见交互案例)  
　　　　[2.2.3 set\_clock\_sense + set\_disable\_timing](#223-set_clock_sense-set_disable_timing)  
　　[2.3 约束写作的通用流程](#23-约束写作的通用流程)  
　　　　[2.3.1 第一步：先看设计](#231-第一步先看设计)  
　　　　[2.3.2 第二步：按依赖链逐级写](#232-第二步按依赖链逐级写)  
　　　　[2.3.3 第三步：Check + 迭代](#233-第三步check-迭代)  
　　[2.4 场景驱动的约束写法](#24-场景驱动的约束写法)  
　　　　[2.4.1 场景 1：SPI/I2C 外部接口](#241-场景-1spii2c-外部接口)  
　　　　[2.4.2 场景 2：异步时钟域（CDC）](#242-场景-2异步时钟域cdc)  
　　　　[2.4.3 场景 3：复位树](#243-场景-3复位树)  
　　　　[2.4.4 场景 4：多周期路径（慢速模块→快速模块）](#244-场景-4多周期路径慢速模块快速模块)  
　　　　[2.4.5 场景 5：Scan 模式（MMMC）](#245-场景-5scan-模式mmmc)  
　　　　[2.4.6 场景 6：低功耗（配合 UPF）](#246-场景-6低功耗配合-upf)  
　　[2.5 完整 SDC 示例：top\_digital\_core](#25-完整-sdc-示例top_digital_core)  
　　[2.6 SDC 健康检查清单](#26-sdc-健康检查清单)  
　　　　[2.6.1 时钟（必须项）](#261-时钟必须项)  
　　　　[2.6.2 IO（输入输出）](#262-io输入输出)  
　　　　[2.6.3 例外](#263-例外)  
　　　　[2.6.4 分析](#264-分析)  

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

---

# 2. SDC 约束全景串联：从碎片到体系

> 来源：https://mp.weixin.qq.com/s/itfPz1JPuG3UNpaW4OPItg
> 作者：lookoutwl
> update 2026/12/26 10 : 42

> **前情提要**：前面 8 篇文章覆盖了 SDC 的全部常用命令，但每篇讲一个"点"——时钟、IO、例外、多模式、generated\_clock、UPF。本篇是"面"，把点连成网，回答三个终极问题：**约束之间如何配合？遇到场景该写哪些约束？一个完整的 SDC 长什么样？**

---

## 2.1 SDC 全景图谱

所有 SDC 命令按功能分为五大类，每类的职责清晰分离：

| 类别 | 核心命令 | 解决的问题 |
| --- | --- | --- |
| **① 时钟约束** | create\_clock, create\_generated\_clock, set\_clock\_groups, set\_clock\_uncertainty, set\_clock\_sense | \*\*时序分析的"时间轴"\*\*——没有时钟定义，STA 工具不知道什么时候采样数据 |
| **② IO 约束** | set\_input\_delay, set\_output\_delay, set\_driving\_cell, set\_load | **芯片边界建模** ——告诉工具 IO pin 外面接了什么东西 |
| **③ 时序例外** | set\_false\_path, set\_multicycle\_path, set\_max\_delay, set\_disable\_timing | **修改默认 check** ——不是所有路径都需要 1 周期检查 |
| **④ 分析控制** | set\_timing\_derate, group\_path, set\_data\_check, write\_sdc | **精度与调试** ——OCV 补偿、路径分组、导出 |
| **⑤ 设计与技术库** | set\_voltage, set\_wire\_load\_model, set\_operating\_conditions | **PVT corner 关联** ——与 UPF 和库配合 |

![](SDC_AI_assets/image-0004.png)

### 2.1.1 约束的依赖链

SDC 不是独立的命令集合，它有**严格的先后依赖**：

```
时钟定义（第①类）
    │
    ▼
IO 约束（第②类） ← 依赖时钟存在
    │
    ▼
时序例外（第③类） ← 依赖时钟路径存在
    │
    ▼
分析控制（第④类） ← 依赖路径存在才有意义
    │
    ▼
导出（write_sdc/write_sdf）
```

**违反依赖链的后果：**

| 错误 | 后果 |
| --- | --- |
| 先写 `set_input_delay` 再定义 clock | 工具警告：clock 不存在，delay 被忽略 |
| 先写 `set_false_path` 再定义 clock path | 工具不知道 false\_path 在哪个时钟域 |
| 先写 `group_path` 再设置 derate | 分组正确，但 derate 没应用到分组上 |
| 只写 `set_timing_derate` 不写 clock | 工具不知道对哪个路径 derate |

---

## 2.2 约束之间的交互

### 2.2.1 约束的"离你最近"原则

当多个约束冲突时，STA 工具按**约束的精确度**决定优先级：

| 优先级 | 约束类型 | 例子 |
| --- | --- | --- |
| **最高** | pin 级例外 | `set_false_path -from [FF_a/D]` |
| **高** | 端口级例外 | `set_false_path -from [get_ports data_in]` |
| **中** | 模块级约束 | `set_max_delay 5 -through [mod_a]` |
| **低** | 全局约束 | `set_clock_uncertainty 0.5` |

**精确定位优先于泛约束**——一个精确到 pin 的 false\_path 会覆盖全局的 uncertainty 设置。

### 2.2.2 常见交互案例

**案例 1：`set_false_path` vs `set_clock_groups`**

两者都用于 CDC，但分工不同：

```
# 效果等价？不全等！
set_clock_groups -asynchronous -group {CLK_A} -group {CLK_B}
# 和以下不完全等价：
set_false_path -from [CLK_A] -to [CLK_B]
set_false_path -from [CLK_B] -to [CLK_A]
```

**区别**：`set_clock_groups` 同时切断了**双向**路径，而且影响所有相关路径的一般性分析；`set_false_path` 只切断指定的方向。

**实战原则**：对 CDC 用 `set_clock_groups`，对单一 clear-cut 路径用 `set_false_path`。**不要同时用两者对同一条路径。**

**案例 2：`set_multicycle_path` + `set_max_delay`**

```
# 设置 MCP 为 2 周期
set_multicycle_path 2 -setup -from [FF_A] -to [FF_B]
# 又设置 max_delay
set_max_delay 100 -from [FF_A] -to [FF_B]
```

**交互规则**：MCP 改变了参考周期，`set_max_delay` 是一个绝对值。两者同时存在时，**更严格的生效**。如果 MCP 设置的 slack 比 max\_delay 更紧，max\_delay 被 MCP 覆盖；反之亦然。

**案例 3：`set_clock_uncertainty` + `set_clock_groups`**

```
set_clock_uncertainty 0.2 -setup -from [CLK_A] -to [CLK_B]
set_clock_groups -asynchronous -group {CLK_A} -group {CLK_B}
```

`set_clock_groups` 会把 cross-domain 路径完全**切断**，即使之前设了 uncertainty。建议对 async 路径只在 `set_clock_groups` 前保留 uncertainty 作为"万一切断不干净的保险"，切断后 uncertainty 不会生效。

### 2.2.3 set\_clock\_sense + set\_disable\_timing

这两个命令常用于 clock path 中的逻辑门：

```
# set_clock_sense：告诉工具 clock 通过 MUX 后是正沿还是负沿
set_clock_sense -positive -pulse [get_pins mux/Z]
# set_disable_timing：禁用 pin-to-pin 路径（完全断开时序）
set_disable_timing -from A -to Z [get_cells mux]
```

**区别**：`set_clock_sense` 保留 path 但修正 propagation sense；`set_disable_timing` 完全断开。对于 scan MUX 的 clock path 用 `set_clock_sense -stop_propagation` 更合适。

---

## 2.3 约束写作的通用流程

无论面对什么场景，遵循"三步法"：

### 2.3.1 第一步：先看设计

```
□ 有哪些时钟？频率多少？来自 PLL 还是外部 pin？
□ 是单时钟域还是多时钟域？时钟之间的关系是同步/异步/逻辑互斥？
□ 外部接口的类型（SPI/I2C/GPIO）？接口速率？
□ 有没有多模式（功能/扫描/低功耗）？
□ 虚拟项目：2.5MHz（400ns）主时钟 / SPI 从模式 1MHz / scan 模式 10MHz
```

### 2.3.2 第二步：按依赖链逐级写

```
1. 时钟定义（create_clock → create_generated_clock → set_clock_uncertainty）
2. 时钟关系（set_clock_groups → set_clock_sense）
3. IO 约束（set_input_delay → set_driving_cell → set_output_delay → set_load）
4. 时序例外（set_false_path → set_multicycle_path → set_max_delay）
5. 分析控制（set_timing_derate → group_path → set_data_check）
6. 导出验证（check_timing → write_sdc → report_timing）
```

### 2.3.3 第三步：Check + 迭代

```
check_timing                   # 检查缺失的约束
report_clock                   # 确认时钟正确
report_analysis_coverage       # 确认路径覆盖率 100%
write_sdc ./output.sdc         # 导出
```

---

## 2.4 场景驱动的约束写法

![](SDC_AI_assets/image-0005.png)

### 2.4.1 场景 1：SPI/I2C 外部接口

**核心约束清单**：

```
# 时钟定义 — SPI 是外部时钟
create_clock -name spi_clk -period 1000 [get_ports spi_sclk]
set_clock_uncertainty -setup 0.5 [get_clocks spi_clk]
# IO 约束
set_input_delay -clock spi_clk -max 200 [get_ports {spi_mosi spi_csn}]
set_input_delay -clock spi_clk -min 100 [get_ports {spi_mosi spi_csn}]
set_output_delay -clock spi_clk -max 300 [get_ports spi_miso]
set_output_delay -clock spi_clk -min 150 [get_ports spi_miso]
set_driving_cell -lib_cell INV_X2 -library ***_rvt -pin Z [get_ports {spi_mosi spi_csn}]
set_load 5.0 [get_ports spi_miso]
```

**要点**：SPI slave 模式下，clock 是**外部输入**（不是 PLL 生成），所以用 `create_clock` 而不是 `create_generated_clock`。

### 2.4.2 场景 2：异步时钟域（CDC）

```
# 第一步：定义两个时钟
create_clock -name clk_2M5 -period 400 [get_ports clk_in]
create_generated_clock -name clk_1M -source [get_ports clk_in] \
  -divide_by 2 -master clk_2M5 [get_pins div/Q]
# 第二步：切断 async 路径
set_clock_groups -asynchronous \
  -group {clk_2M5} \
  -group {clk_1M}
# 第三步（可选）：为 CDC 路径设松约束
# 注意：set_clock_groups 已经切断了，一般不再需要额外的 false_path
```

### 2.4.3 场景 3：复位树

```
# 所有 async 复位/置位 pin 做 false_path
set_false_path -to [all_registers -async]
# 不需要加 -from，覆盖全树的 async pin
# 也不需要区分 scan_reset 和 functional_reset——scan 模式有独立 SDC
```

### 2.4.4 场景 4：多周期路径（慢速模块→快速模块）

```
# 假设：slow_mod 输出到 fast_mod，slow_mod 2 拍更新一次
set_multicycle_path 2 -setup -from [get_clocks clk_1M] -to [get_clocks clk_2M5]
set_multicycle_path 1 -hold  -from [get_clocks clk_1M] -to [get_clocks clk_2M5]
```

**务必同时设 hold check 的 MCP（N-1）**。不设的话，hold check 仍按 1 周期计算，会过度悲观。

### 2.4.5 场景 5：Scan 模式（MMMC）

MMMC 下功能模式和测试模式有独立的 SDC：

```
# ===== 功能模式 (func_mode.sdc) ======
current_design top_digital_core
create_clock -name clk_2M5 -period 400 [get_ports clk_in]
set_clock_uncertainty -setup 0.5 [get_clocks clk_2M5]
set_false_path -to [all_registers -async]
# ===== 扫描模式 (scan_mode.sdc) ======
current_design top_digital_core
create_clock -name scan_clk -period 100 [get_ports test_clk]
set_clock_sense -stop_propagation [get_pins scan_mux/*/Z]
set_clock_uncertainty -setup 0.3 [get_clocks scan_clk]
# 扫描路径不需要 IO delay——scan_in/out 只是纯数字路径
```

### 2.4.6 场景 6：低功耗（配合 UPF）

UPF 定义的 power domain 会通过 `set_voltage` 传递给 STA：

```
# 这个通常在 UPF 中处理，但 SDC 层面要注意：
# 1. 跨隔离单元的路径需要 false_path
# 2. level shifter 的延迟应该考虑在 IO delay 中
set_false_path -through [get_cells iso_cell/*]
# 如果 isolation 只在 off 状态启用，可以在 UPF 中指定
# 而不是在 SDC 中硬编码 false_path
```

---

## 2.5 完整 SDC 示例：top\_digital\_core

> 以下是虚拟项目**top\_digital\_core**的完整 SDC 文件。2.5MHz 主时钟，SPI 从模式接口，MMMC 双模式（功能+扫描），带复位树 false\_path。

```
#======================================================================
# SDC: top_digital_core
# 工艺: 9TV50 (HS50 RVT)
# 模式: functional
# 更新: 2026-05-27
#======================================================================
#----------------------------------------------------------------------
# 1. 设计标识
#----------------------------------------------------------------------
current_design top_digital_core
set_units -time ns -capacitance pF -resistance kOhm
#----------------------------------------------------------------------
# 2. 时钟定义
#----------------------------------------------------------------------
# 2a. 主时钟 — 2.5MHz 从外部 pin 进入
create_clock -name clk_2M5 \
  -period 400.0 \
  -waveform {0 200} \
  [get_ports clk_in]
# 2b. SPI 接口时钟 — 外部 master 提供，最长 1MHz
create_clock -name spi_clk \
  -period 1000.0 \
  -waveform {0 500} \
  [get_ports spi_sclk]
# 2c. 内部 generated clock — 从 clk_2M5 分频
create_generated_clock -name clk_1M25 \
  -source [get_ports clk_in] \
  -divide_by 2 \
  -master_clock clk_2M5 \
  [get_pins clk_divider/Q]
# 2d. 时钟不确定性
set_clock_uncertainty -setup 0.5 [get_clocks clk_2M5]
set_clock_uncertainty -hold 0.2 [get_clocks clk_2M5]
set_clock_uncertainty -setup 1.5 [get_clocks spi_clk]
set_clock_uncertainty -hold 0.5 [get_clocks spi_clk]
set_clock_uncertainty -setup 0.8 -from [get_clocks clk_2M5] -to [get_clocks clk_1M25]
set_clock_uncertainty -hold 0.3  -from [get_clocks clk_2M5] -to [get_clocks clk_1M25]
#----------------------------------------------------------------------
# 3. 时钟关系
#----------------------------------------------------------------------
# 3a. 异步时钟域 — clk_2M5 域和 spi_clk 域之间是异步的
set_clock_groups -asynchronous \
  -group {clk_2M5 clk_1M25} \
  -group {spi_clk}
# 3b. clk_2M5 和 clk_1M25 是同步的（同一个 source 分频）
#     不需要 set_clock_groups，工具会自动分析它们的时序关系
# 3c. 时钟 sense — scan MUX 传播控制（功能模式不需要）
#----------------------------------------------------------------------
# 4. IO 约束
#----------------------------------------------------------------------
# 4a. SPI 输入端口（从模式：外部 master 提供时钟和数据）
set_input_delay -clock spi_clk -max 300 \
  [get_ports {spi_mosi spi_csn}]
set_input_delay -clock spi_clk -min 100 \
  [get_ports {spi_mosi spi_csn}]
# 4b. SPI 输入驱动 — 假设用最弱 driver 模拟最差情形
set_driving_cell -lib_cell INV_X1 \
  -library ***_rvt \
  -pin Z \
  -input_pin_activity 0.2 \
  [get_ports {spi_mosi spi_csn}]
# 4c. SPI 输出端口
set_output_delay -clock spi_clk -max 500 \
  [get_ports spi_miso]
set_output_delay -clock spi_clk -min 200 \
  [get_ports spi_miso]
set_load 10.0 [get_ports spi_miso]
# 4d. 其他 IO（GPIO / 中断输出）
set_output_delay -clock clk_2M5 -max 200 \
  [get_ports {int_out}]
set_output_delay -clock clk_2M5 -min 50 \
  [get_ports {int_out}]
set_load 5.0 [get_ports {int_out}]
#----------------------------------------------------------------------
# 5. 时序例外
#----------------------------------------------------------------------
# 5a. 复位树（所有 async 复位/置位 pin）
set_false_path -to [all_registers -async]
# 5b. 多周期路径 — clk_1M25 → clk_2M5 跨域，数据更 2 拍稳定
set_multicycle_path 2 -setup \
  -from [get_clocks clk_1M25] -to [get_clocks clk_2M5]
set_multicycle_path 1 -hold \
  -from [get_clocks clk_1M25] -to [get_clocks clk_2M5]
# 5c. 测试 IO 在功能模式下不关心
set_false_path -from [get_ports test_*]
set_false_path -to   [get_ports test_*]
# 5d. Bypass 路径（寄存器直通模式，debug 用—正常模式下不分析）
set_false_path -through [get_pins bypass_ctrl/*/Z]
#----------------------------------------------------------------------
# 6. 分析控制
#----------------------------------------------------------------------
# 6a. OCV derating（AOCV table，180nm）
set_timing_derate -early 0.95
set_timing_derate -late  1.10
# 6b. 路径分组（方便报告查看）
#     SPI 接口路径单独分组
group_path -name SPI_input  -from [get_ports {spi_mosi spi_csn}]
group_path -name SPI_output -to   [get_ports spi_miso]
#     clk_2M5 域内部路径
group_path -name core_paths -from [get_clocks clk_2M5] -to [get_clocks clk_2M5]
#     cross-domain 路径
group_path -name cross_domain -from [get_clocks clk_1M25] -to [get_clocks clk_2M5]
# 6c. 关键范围（只报告 10% 以内的 slack）
group_path -name critical -critical_range 10
#----------------------------------------------------------------------
# 7. 验证与导出
#----------------------------------------------------------------------
# 7a. 完整性检查
check_timing
# 7b. 报告
report_clock -skew
report_clock_groups
report_timing -group SPI_input -max_paths 5
report_timing -group SPI_output -max_paths 5
report_timing -group core_paths -max_paths 20
report_timing -group cross_domain -max_paths 5
# 7c. 导出（可选）
# write_sdc -output ./output/top_digital_core.sdc
# write_sdf -output ./output/top_digital_core.sdf -input_port -output_port
```

---

## 2.6 SDC 健康检查清单

写完 SDC 后，逐项确认：

### 2.6.1 时钟（必须项）

| ✅ | 检查项 | 验证命令 |
| --- | --- | --- |
| □ | 所有时钟已定义 | `report_clock` |
| □ | generated\_clock 有 master source | `report_clocks -generated` |
| □ | clock groups 已设置 | `report_clock_groups` |
| □ | uncertainty 有值（非 0） | `report_clock -attributes` |
| □ | clock transition 已设（或不用设） | `report_clock_transition` |

### 2.6.2 IO（输入输出）

| ✅ | 检查项 | 验证命令 |
| --- | --- | --- |
| □ | 所有 input 端口有 input\_delay | `report_port -verbose` |
| □ | 所有 output 端口有 output\_delay | `report_port -verbose` |
| □ | input\_delay 引用正确的 clock | `report_analysis_coverage` |
| □ | driving\_cell / load 已设 | `report_port` |

### 2.6.3 例外

| ✅ | 检查项 | 验证命令 |
| --- | --- | --- |
| □ | reset 路径已 false\_path | `report_false_path` |
| □ | test port 已 false\_path（功能模式） | `report_false_path` |
| □ | MCP hold check 已设（N-1） | `report_multicycle_path` |
| □ | 不存在冲突的例外 | `check_timing -verbose` |
| □ | CDC 路径通过 clock\_groups 或 false\_path 处理 | `report_clock_groups` |

### 2.6.4 分析

| ✅ | 检查项 | 验证命令 |
| --- | --- | --- |
| □ | derate 已设置 | `report_timing_derate` |
| □ | path groups 已分组 | `report_path_group` |
| □ | 路径覆盖率 > 95% | `report_analysis_coverage` |
| □ | check\_timing 无 ERROR | `check_timing` |
| □ | 无 unconstrained 路径 | `report_timing -unconstrained` |
