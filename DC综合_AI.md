<!-- toc-start -->

# 目录

[1. RTL到Netlist，DC综合的标准流程](#1-rtl到netlistdc综合的标准流程)  
　　[1.1 在 compile前，先设置 library 环境](#11-在-compile前先设置-library-环境)  
　　[1.2 约束写不好，综合再多也是白搭](#12-约束写不好综合再多也是白搭)  
　　[1.3 compile\_ultra 不是万能药](#13-compile_ultra-不是万能药)  
　　[1.4 出图之前：网表、SDC 和报告的闭环](#14-出图之前网表sdc-和报告的闭环)  

<!-- toc-end -->

---

# 1. RTL到Netlist，DC综合的标准流程

> 来源：https://mp.weixin.qq.com/s/ouExIJiEY4IQ5qqwDI5JsQ
> 作者：最初的梦想
> update 2026/10/25 12 : 49

## 1.1 在 compile前，先设置 library 环境

很多新手拿到 RTL 后的第一反应是直接跑 `compile_ultra`，结果不是找不到单元，就是报出一堆莫名其妙的 `LNK-003` 或者 `UID-95`。问题通常不在 RTL，而在于 library 没配干净。

![](DC综合_AI_assets/image-0001.png)

DC 的环境依赖四本“账”：

- **target\_library**：综合最终映射用的标准单元库，一般是 foundry 提供的 `.db` 文件。

- **link\_library**：解析实例和宏时所有需要 link 的库，通常等于 `[concat ![target_library](DC综合_AI_assets/image-0002.png)synthetic_library]`。

- **synthetic\_library**：DesignWare 等 synthetic 模块对应的库，没它你的乘法器、除法器会被当成黑盒。

- **symbol\_library**：GUI 显示用的符号库，对脚本流不是必须，但 debug 时看着舒服。

我一般会把工艺角（process corner）切清楚：典型数字逻辑至少准备 **tt\_25c / ff\_m40c / ss\_125c** 三个 corner，再针对低功耗场景补上 **ssg\_0p72v\_125c** 之类。综合阶段通常只跑一个 corner，但要把 `set_operating_conditions` 写死，别让工具自己猜。

读入设计有两种常见方式。纯 RTL 推荐先 `analyze -format sverilog` 再 `elaborate`，方便处理参数化模块；如果是已经整理好的顶层，直接用 `read_verilog` 然后 `link` 也可以。读完后务必 `check_design`，把 unresolved references、multi-driven nets、constant registers 先清掉，否则后面时序全是坑。

到了 28nm 以下，**wire load model** 基本只能当笑话看，老老实实走 **DC Topographical**（DCG）。DCG 需要读入 floorplan 或 DEF，DC 会根据虚拟 placement 估计线延迟，比纯 WLM 靠谱得多。代价是 runtime 明显增加，一个中大型 SoC 可能从几小时变成半天。

## 1.2 约束写不好，综合再多也是白搭

![](DC综合_AI_assets/image-0003.jpg)

综合的输入是 RTL 和 **SDC**，输出质量几乎完全由 SDC 决定。你让 DC 优化什么，它才会往那个方向卷。

最基础的约束套路是：

- `create_clock -name clk -period 2.0 [get_ports clk]`

- `set_clock_uncertainty -setup 0.05 [get_clocks clk]`

- `set_clock_transition 0.05 [get_clocks clk]`

这里 `set_clock_uncertainty` 要提前吃掉 PLL jitter、clock skew 和 margin，通常 setup 给 50ps 左右，hold 给 30ps 左右，具体看项目经验值。**不要把 uncertainty 当万金油**，设太大面积会炸，设太小后端签核时大概率挂。

IO 约束是翻车重灾区。输入端口要设 `set_input_delay`，输出端口要设 `set_output_delay`，并且最好指定外部驱动单元：

```tcl

set\_input\_delay -clock clk -max 0.5 [get\_ports data\_in]

set\_driving\_cell -lib\_cell BUFX2 [get\_ports data\_in]

set\_output\_delay -clock clk -max 0.5 [get\_ports data\_out]

set\_load 0.05 [get\_ports data\_out]

```

没有 `set_driving_cell`，DC 默认用 infinite drive，输入 transition 会小得离谱，导致路径乐观；没有 `set_load`，输出 capacitance 会被低估，后级 buffer 可能扛不住。

还要加一些**设计规则约束**：

- `set_max_transition`：控制信号翻转速度，常见值 0.1~0.3ns。

- `set_max_capacitance`：限制 fanout 负载。

- `set_max_fanout`：控制扇出，后端不好摆时会再收紧。

时序例外同样关键。`set_false_path` 和 `set_multicycle_path` 必须基于真实的路径分析来设，不能为了跑绿就乱 false。建议用 `report_exceptions` 定期检查，防止例外越积越多。

## 1.3 compile\_ultra 不是万能药

![](DC综合_AI_assets/image-0004.png)

很多人把 `compile_ultra` 当成黑盒，实际上它后面有一堆可选开关，每个都会影响 PPA。

最常用的一行是：

```tcl

compile\_ultra -gate\_clock -retime -scan

```

- **-gate\_clock**：自动插入 clock gating，降低动态功耗。

- **-retime**：做 sequential retiming，平衡时序，但可能增加验证复杂度。

- **-scan**：综合阶段就考虑 scan chain，DFT 友好。

如果跑 DCT，可以换成：

```tcl

compile\_ultra -spg -retime

```

`-spg` 会启用基于 physical 的优化，线延迟估计更准确，但 memory 和 runtime 都会上去。资源紧张时也可以先跑一遍 `compile_ultra` 做初始映射，再做 `compile_ultra -incremental` 精修时序。

优化目标上，DC 默认以 timing 优先。如果要在意功耗，需要显式声明：

```tcl

set\_max\_leakage\_power 0

set\_max\_dynamic\_power 0

```

不过这两者在综合阶段只是指导性的，真正决定功耗的还是 clock gating 效率、单元选择和电压域划分。如果项目有 UPF，综合前就要把 power intent 读进去。

面积控制靠 `set_max_area`。我的经验是第一次综合时把它设成目标面积的 80% 左右，给后续优化留点余量。综合完后重点看 `report_qor` 里的 **WNS、TNS、cell area、leaf cell count**，而不是单纯看有没有 violation。

## 1.4 出图之前：网表、SDC 和报告的闭环

综合跑完，最忌讳直接丢一个 Verilog 网表给后端。一个完整的交付包至少包括：

- 网表：`write -hierarchy -format ddc` 和 `write -format verilog -hierarchy`

- 约束：`write_sdc`，注意把综合阶段加的过渡性约束（比如 ideal network）去掉

- 报告：`report_qor`、`report_timing -max_paths 50`、`report_area`、`report_power`、`report_constraint -all_violators`

检查时要特别关注几类 violation：

1. **Max transition / max capacitance**：综合阶段就要修掉，丢给后端只会更难。

2. **Hold**：综合阶段一般不做 hold fix，但要确认没有离谱的 hold 路径。

3. **Clock gating**：检查 `report_clock_gating` 的插入率，低于 70% 通常说明 RTL 的 enable 写得不理想。

4. **Area hotspot**：用 `report_area -hierarchy` 定位面积爆炸的模块。

如果用了 DCT，还要确认 floorplan 没有明显拥堵，否则后端 place 阶段会回来找你。最后把网表、SDC、UPF（如果有）、库文件列表一起打包，再写一份 README 说明工艺角、时钟定义、约束来源，这才是成熟的交付态度。

本文图片由AI辅助生成
