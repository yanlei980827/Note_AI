<!-- toc-start -->

# 目录

[1. RTL到Netlist，DC综合的标准流程](#1-rtl到netlistdc综合的标准流程)  
　　[1.1 在 compile前，先设置 library 环境](#11-在-compile前先设置-library-环境)  
　　[1.2 约束写不好，综合再多也是白搭](#12-约束写不好综合再多也是白搭)  
　　[1.3 compile\_ultra 不是万能药](#13-compile_ultra-不是万能药)  
　　[1.4 出图之前：网表、SDC 和报告的闭环](#14-出图之前网表sdc-和报告的闭环)  
[2. 逻辑综合（Logic Synthesis）·学习笔记](#2-逻辑综合logic-synthesis学习笔记)  
　　[2.1 逻辑综合概述](#21-逻辑综合概述)  
　　　　[2.1.1 综合是什么](#211-综合是什么)  
　　　　[2.1.2 为什么需要综合](#212-为什么需要综合)  
　　　　[2.1.3 DC 综合流程概览](#213-dc-综合流程概览)  
　　　　[2.1.4 综合在 ASIC 流程中的位置](#214-综合在-asic-流程中的位置)  
　　[2.2 综合的内部三步](#22-综合的内部三步)  
　　　　[2.2.1 翻译（Translation）](#221-翻译translation)  
　　　　[2.2.2 优化（Optimization）](#222-优化optimization)  
　　　　[2.2.3 工艺映射（Technology Mapping）](#223-工艺映射technology-mapping)  
　　　　[2.2.4 结果取决于约束](#224-结果取决于约束)  
　　[2.3 DC 环境与库设置](#23-dc-环境与库设置)  
　　　　[2.3.1 synopsys\_dc.setup 与 search\_path](#231-synopsys_dcsetup-与-search_path)  
　　　　[2.3.2 五类库变量](#232-五类库变量)  
　　　　[2.3.3 Design Vision 图形界面](#233-design-vision-图形界面)  
　　[2.4 读入设计：analyze / elaborate / link](#24-读入设计analyze-elaborate-link)  
　　　　[2.4.1 analyze：读入与语法检查](#241-analyze读入与语法检查)  
　　　　[2.4.2 elaborate：构建与推断](#242-elaborate构建与推断)  
　　　　[2.4.3 link：连接库](#243-link连接库)  
　　　　[2.4.4 check\_design：一致性检查](#244-check_design一致性检查)  
　　[2.5 设计环境约束](#25-设计环境约束)  
　　　　[2.5.1 为什么默认环境不真实](#251-为什么默认环境不真实)  
　　　　[2.5.2 PVT 与线负载](#252-pvt-与线负载)  
　　　　[2.5.3 驱动与负载](#253-驱动与负载)  
　　[2.6 时序与优化约束](#26-时序与优化约束)  
　　　　[2.6.1 create\_clock：定义时钟](#261-create_clock定义时钟)  
　　　　[2.6.2 输入/输出延迟](#262-输入输出延迟)  
　　　　[2.6.3 DRC 与 set\_max\_area](#263-drc-与-set_max_area)  
　　[2.7 时钟专项：skew / jitter / 门控](#27-时钟专项skew-jitter-门控)  
　　　　[2.7.1 skew 与 jitter](#271-skew-与-jitter)  
　　　　[2.7.2 latency 与 transition](#272-latency-与-transition)  
　　　　[2.7.3 时钟门控（clock gating）](#273-时钟门控clock-gating)  
　　　　[2.7.4 保护网络：ideal network 与 dont\_touch](#274-保护网络ideal-network-与-dont_touch)  
　　[2.8 编译优化与 DesignWare](#28-编译优化与-designware)  
　　　　[2.8.1 compile 与 compile\_ultra](#281-compile-与-compile_ultra)  
　　　　[2.8.2 DesignWare：inference vs instantiation](#282-designwareinference-vs-instantiation)  
　　　　[2.8.3 面积/时序权衡：pparch vs apparch](#283-面积时序权衡pparch-vs-apparch)  
　　[2.9 报告分析、保存与门级仿真](#29-报告分析保存与门级仿真)  
　　　　[2.9.1 时序报告](#291-时序报告)  
　　　　[2.9.2 面积、功耗与资源报告](#292-面积功耗与资源报告)  
　　　　[2.9.3 保存设计：四件套](#293-保存设计四件套)  
　　　　[2.9.4 门级仿真](#294-门级仿真)  
[3. DC 综合全流程：从RTL到GDS(万字总结)](#3-dc-综合全流程从rtl到gds万字总结)  
　　[3.1 DC 综合全流程：从 RTL 到 GDS](#31-dc-综合全流程从-rtl-到-gds)  
　　[3.2 目录](#32-目录)  
　　[3.3 全流程概览](#33-全流程概览)  
　　[3.4 阶段 0：环境与目录准备](#34-阶段-0环境与目录准备)  
　　　　[3.4.1 目录结构](#341-目录结构)  
　　　　[3.4.2 需要向 Foundry / CAD 索取的文件](#342-需要向-foundry-cad-索取的文件)  
　　　　[3.4.3 工具版本](#343-工具版本)  
　　[3.5 阶段 1：编写 RTL](#35-阶段-1编写-rtl)  
　　　　[3.5.1 可综合性铁律](#351-可综合性铁律)  
　　　　[3.5.2 阻塞 vs 非阻塞赋值](#352-阻塞-vs-非阻塞赋值)  
　　　　[3.5.3 避免意外锁存器](#353-避免意外锁存器)  
　　　　[3.5.4 时钟与复位策略](#354-时钟与复位策略)  
　　　　[3.5.5 参数化与可复用](#355-参数化与可复用)  
　　　　[3.5.6 编码规范（影响综合质量）](#356-编码规范影响综合质量)  
　　[3.6 阶段 2：RTL 检查与 Lint](#36-阶段-2rtl-检查与-lint)  
　　　　[3.6.1 Lint 工具](#361-lint-工具)  
　　　　[3.6.2 必查项](#362-必查项)  
　　　　[3.6.3 用 slang 做快速 Lint](#363-用-slang-做快速-lint)  
　　　　[3.6.4 仿真验证](#364-仿真验证)  
　　[3.7 阶段 3：综合环境搭建](#37-阶段-3综合环境搭建)  
　　　　[3.7.1 库文件组织（scripts/lib\_setup.tcl）](#371-库文件组织scriptslib_setuptcl)  
　　　　[3.7.2 主脚本头部（scripts/main.tcl）](#372-主脚本头部scriptsmaintcl)  
　　　　[3.7.3 关键变量说明](#373-关键变量说明)  
　　[3.8 阶段 4：读入库与 RTL](#38-阶段-4读入库与-rtl)  
　　　　[3.8.1 初始化](#381-初始化)  
　　　　[3.8.2 指定库](#382-指定库)  
　　　　[3.8.3 读入 RTL](#383-读入-rtl)  
　　　　[3.8.4 file\_list 写法](#384-file_list-写法)  
　　　　[3.8.5 Link 与检查](#385-link-与检查)  
　　　　[3.8.6 黑盒处理](#386-黑盒处理)  
　　[3.9 阶段 5：约束（SDC）](#39-阶段-5约束sdc)  
　　　　[3.9.1 时钟定义](#391-时钟定义)  
　　　　[3.9.2 IO 约束](#392-io-约束)  
　　　　[3.9.3 时序例外（Timing Exception）](#393-时序例外timing-exception)  
　　　　[3.9.4 路径分组（Path Group）](#394-路径分组path-group)  
　　　　[3.9.5 设计规则约束（DRC）](#395-设计规则约束drc)  
　　　　[3.9.6 阈值电压与多 Vt](#396-阈值电压与多-vt)  
　　　　[3.9.7 约束自检](#397-约束自检)  
　　[3.10 阶段 6：编译优化](#310-阶段-6编译优化)  
　　　　[3.10.1 编译策略](#3101-编译策略)  
　　　　[3.10.2 迭代优化（多轮 compile）](#3102-迭代优化多轮-compile)  
　　　　[3.10.3 时钟门控样式](#3103-时钟门控样式)  
　　　　[3.10.4 优化选项取舍](#3104-优化选项取舍)  
　　　　[3.10.5 编译后处理](#3105-编译后处理)  
　　[3.11 阶段 7：时序 / 面积 / 功耗分析](#311-阶段-7时序-面积-功耗分析)  
　　　　[3.11.1 标准报告集](#3111-标准报告集)  
　　　　[3.11.2 关键指标解读](#3112-关键指标解读)  
　　　　[3.11.3 关键路径逐门分析](#3113-关键路径逐门分析)  
　　　　[3.11.4 时序违例的排查顺序](#3114-时序违例的排查顺序)  
　　　　[3.11.5 面积与功耗](#3115-面积与功耗)  
　　[3.12 阶段 8：DFT 插入](#312-阶段-8dft-插入)  
　　　　[3.12.1 DFT 约束](#3121-dft-约束)  
　　　　[3.12.2 DFT 检查](#3122-dft-检查)  
　　[3.13 阶段 9：输出交付物](#313-阶段-9输出交付物)  
　　　　[3.13.1 输出脚本](#3131-输出脚本)  
　　　　[3.13.2 交付物清单](#3132-交付物清单)  
　　　　[3.13.3 输出前检查](#3133-输出前检查)  
　　[3.14 阶段 10：形式等价验证](#314-阶段-10形式等价验证)  
　　　　[3.14.1 Formality 脚本](#3141-formality-脚本)  
　　　　[3.14.2 结果判读](#3142-结果判读)  
　　[3.15 阶段 11：静态时序 signoff](#315-阶段-11静态时序-signoff)  
　　　　[3.15.1 PT 脚本](#3151-pt-脚本)  
　　　　[3.15.2 signoff 检查项](#3152-signoff-检查项)  
　　　　[3.15.3 时序收敛的物理手段（PnR 后）](#3153-时序收敛的物理手段pnr-后)  
　　[3.16 阶段 12：PnR 到 GDS](#316-阶段-12pnr-到-gds)  
　　　　[3.16.1 输入准备](#3161-输入准备)  
　　　　[3.16.2 Floorplan](#3162-floorplan)  
　　　　[3.16.3 Placement](#3163-placement)  
　　　　[3.16.4 CTS（时钟树综合）](#3164-cts时钟树综合)  
　　　　[3.16.5 Routing](#3165-routing)  
　　　　[3.16.6 输出 GDS](#3166-输出-gds)  
　　[3.17 阶段 13：物理验证与签核](#317-阶段-13物理验证与签核)  
　　　　[3.17.1 DRC（Design Rule Check）](#3171-drcdesign-rule-check)  
　　　　[3.17.2 LVS（Layout vs Schematic）](#3172-lvslayout-vs-schematic)  
　　　　[3.17.3 天线检查（Antenna）](#3173-天线检查antenna)  
　　　　[3.17.4 ERC（Electrical Rule Check）](#3174-ercelectrical-rule-check)  
　　　　[3.17.5 签核清单](#3175-签核清单)  
　　　　[3.17.6 Tapeout](#3176-tapeout)  
　　[3.18 常见问题排查](#318-常见问题排查)  
　　　　[3.18.1 综合阶段](#3181-综合阶段)  
　　　　[3.18.2 signoff 阶段](#3182-signoff-阶段)  
　　　　[3.18.3 单位陷阱（新手常犯）](#3183-单位陷阱新手常犯)  
　　[3.19 附录 A：完整脚本模板](#319-附录-a完整脚本模板)  
　　　　[3.19.1 A.1 syn/scripts/main.tcl（可直接改用）](#3191-a1-synscriptsmaintcl可直接改用)  
　　　　[3.19.2 A.2 syn/sdc/my\_design.syn.sdc](#3192-a2-synsdcmy_designsynsdc)  
　　[3.20 附录 B：检查清单](#320-附录-b检查清单)  
　　　　[3.20.1 B.1 综合前](#3201-b1-综合前)  
　　　　[3.20.2 B.2 综合后](#3202-b2-综合后)  
　　　　[3.20.3 B.3 交付 PnR 前](#3203-b3-交付-pnr-前)  
　　　　[3.20.4 B.4 PnR 后](#3204-b4-pnr-后)  
　　[3.21 结语](#321-结语)  

<!-- toc-end -->

---

# 专栏汇总

## 后端 | 数字IC中后端
> https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzY5NDM5NzUxMw==&action=getalbum&album_id=4720893067803869184&subscene=159&subscene=&scenenote=https%3A%2F%2Fmp.weixin.qq.com%2Fs%2FUCnK9VvsdmO21EQThxiitA&mid=2247486381&idx=1&nolastread=1#wechat_redirect

## 硅基城市 | stonepillar
> https://mp.weixin.qq.com/mp/appmsgalbum?__biz=Mzk1Nzc4NDQ0Mg==&action=getalbum&album_id=4680607103797428226&subscene=169&scenenote=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3Fchksm%3Dc3d84c28f4afc53e308c7a4a890a0547a922de7103c820b58bac07d4e848e84a5dee83f4643e%26exptype%3Dunsubscribed_card_recommend_article_u2i_mainprocess_coarse_sort_tlfeeds%26ranksessionid%3D1797911508_1%26req_id%3D1797911508793248%26mid%3D2247484477%26sn%3Dd8b97d841ca04801ce111adab42dace5%26idx%3D1%26__biz%3DMzk1Nzc4NDQ0Mg%253D%253D%26scene%3D169%26subscene%3D200%26sessionid%3D1797914334%26flutter_pos%3D22%26clicktime%3D1797914554%26enterid%3D1797914554%26finder_biz_enter_id%3D5%26jumppath%3D20020_1797914514135%252CWebViewStubProxyUI_1797914515006%252C20020_1797914515159%252C50094_1797914550572%26jumppathdepth%3D4%26ascene%3D56%26fasttmpl_type%3D0%26fasttmpl_fullversion%3D8575903-zh_CN-zip%26fasttmpl_flag%3D0%26realreporttime%3D1797914554935%26devicetype%3Dandroid-34%26version%3D28005135%26nettype%3D3gnet%26abtest_cookie%3DAAACAA%253D%253D%26lang%3Dzh_CN%26session_us%3Dgh_cb74e33cb924%26countrycode%3DCN%26exportkey%3Dn_ChQIAhIQyM%252BvKY7oQFEWL6sl%252BzWojRLxAQIE97dBBAEAAAAAAIDEMF2eON4AAAAOpnltbLcz9gKNyK89dVj0K9kNcJeJwzkpGeIH6hQcWhkTxQm5vxmFFCkDUqC07wlnKgZLB8wKM97Usc99fb71RgUiQVUDZ8HsIqn29%252FlxQWN9e7Q%252FtovStFoIhNA8dsQS4sk33nxQWY9pnso3z7%252BXQkRRsGh3m%252Fieq4AjrrQy8dSkAcng%252BNPekiAVpMM0FB2SI0vW5y0DXxwo87Xy%252Bjhi%252FH6xGqpVS1%252F6IEqE5W2%252BvH0CA0ixZatM%252FmniKPDejcmj0uiz82%252FhuMZy%252F9GvR0%252BJExcWuVr5LAz5WwI%253D%26pass_ticket%3DU85AJuvs4qoPGI0otMKbU6M2WLMHfekvjPXJNDg4pq7GO3mgYZnyrPSiAb%252FHFTjgbMgII018Qlj%252FpYauQTBFjw%253D%253D%26wx_header%3D3&nolastread=1#wechat_redirect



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

---

# 2. 逻辑综合（Logic Synthesis）·学习笔记

> 来源：https://mp.weixin.qq.com/s?__biz=MzYzNzk3NjkwNA==&mid=2247484507&idx=1&sn=aee493fb89f62d6b722c341d630646ee&chksm=f0e9ac7cc79e256a2586ccfd085f6a471883634a96bf595d610eec98dc2170f231cc25e2ea9d&scene=178&cur_album_id=4649514985524854785&search_click_id=#rd
> 作者：Hope
> update 2026/12/13 19 : 42
> **已截图**

![](DC综合_AI_assets/image-0005.png)

📖 本篇导读

本文完整整理《逻辑综合（Logic Synthesis）·学习笔记》，覆盖第1章至第9章，共9个章节。先看这份地图，能帮你快速定位想读的内容：

• **第1章**：逻辑综合概述：综合是什么、为什么、DC 六步流程、ASIC 流程位置

• **第2章**：综合内部三步：翻译、优化、工艺映射、约束驱动一切

• **第3章**：DC 环境与库设置：search\_path、五类库变量、Design Vision

• **第4章**：读入设计：analyze/elaborate/link、推断报告抓意外 latch、check\_design

• **第5章**：设计环境：PVT、线负载、驱动与负载的真实建模

• **第6章**：时序与优化约束：create\_clock、输入输出延迟、DRC、set\_max\_area

• **第7章**：时钟专项：skew/jitter、latency/transition、时钟门控、ideal network

• **第8章**：编译与 DesignWare：compile\_ultra、inference vs instantiation、pparch/apparch

• **第9章**：报告与门级仿真：报告验收、SDC/SDF/netlist/ddc、门级仿真

—— 以下进入正文 ——

## 2.1 逻辑综合概述

写完 RTL（寄存器传输级）代码、仿真验证过功能之后，怎么把它变成芯片上能真实流片的电路？靠的就是**逻辑综合（Logic Synthesis）**。这一章先建立整体认识：综合是什么、要哪些输入、产出什么、在整个 ASIC 流程里处在哪一环。

◆ 核心观点：综合是把 **RTL 代码**自动转成**门级网表**的过程，输入三件套是 **RTL + 标准单元库 + 设计约束**，输出是只含标准单元的结构化网表。工具（Synopsys Design Compiler，简称 DC）在约束驱动下做面积/时序/功耗的折中优化。综合处在「功能验证」和「布局布线 + STA 签核」之间，是前端交付的核心一步。

### 2.1.1 综合是什么

![](DC综合_AI_assets/image-0006.png)

图 1-1　逻辑综合：RTL + 库 + 约束 → 门级网表（What is logic synthesis）

一句话：**综合 = 把行为级/寄存器传输级的 HDL 描述，转换成门级（gate-level）网表，并且针对一组设计约束做优化。**

• **输入**：RTL 硬件描述（Verilog/VHDL）＋ 标准单元库（提供每个门的时序/面积/功耗信息）＋ 设计约束（时钟周期、输入输出延迟等）。

• **输出**：**门级网表**（gate-level netlist）——一个完全结构化的描述，叶子节点全部是标准单元（standard cell），只描述了单元之间的连线关系，不再有 `always @(posedge clk)` 这类行为语句。

网表里没有"行为"，只有"结构"：比如 `MUX21X1 U10 (.IN1(a), .IN2(b), .S(sel), .Q(y));`——一个 2 选 1 mux 单元的具体例化。电路怎么工作，完全由单元和连线决定。

### 2.1.2 为什么需要综合

手写门级网表在几十年前也许可行，但面对动辄几十万、几百万门的设计，人根本不可能手工完成：

1. **抽象层次高**：RTL 让人关注"逻辑功能"而不是"每个门怎么连"，开发效率提升一个数量级；

2. **自动优化**：综合工具能自动做面积/时序/功耗的折中，同一个 RTL 换目标库、换约束就能得到不同实现；

3. **可复用**：RTL 与工艺无关，换一家代工厂、换一个工艺节点，重新综合即可，不用重写代码。

代价是：**综合结果的质量取决于你给的约束**。约束给得松，工具给你一个又大又慢但一定能过的电路；约束给得紧，工具会拼尽全力优化，甚至花很长时间或最终失败。所以「约束怎么设」是综合的核心技能（第 5、6 章重点讲）。

### 2.1.3 DC 综合流程概览

![](DC综合_AI_assets/image-0007.png)

图 1-2　Design Compiler 综合流程（Synthesis design flow）

Synopsys Design Compiler 的标准综合流程分六步（这也是绝大多数综合工具共通的骨架）：

```

指定库（Specify Libraries）

→ 读入设计（Read Design）

→ 设置设计环境（Setting Design Environment）

→ 设置设计约束（Setting Design Constraint）

→ 编译优化（Compile Design）

→ 报告时序/面积/功耗（Report Timing/Area/Power）

```

• **指定库**：告诉工具用哪家的标准单元库、DesignWare 算术库；

• **读入设计**：`analyze` + `elaborate` + `link` 把 RTL 装进工具；

• **设置环境**：描述芯片外部世界（输入驱动强度、输出负载、PVT 工艺角）；

• **设置约束**：描述目标（时钟周期、输入输出延迟、面积上限）；

• **编译优化**：`compile_ultra` 真正做映射和优化；

• **报告**：看时序是否满足、面积多大、功耗多少，再决定要不要回头调约束或改 RTL。

这是一个**迭代**的过程：报告不满足 → 调约束/改代码 → 重新编译 → 再看报告，直到满足签核要求。

### 2.1.4 综合在 ASIC 流程中的位置

完整的数字芯片前端→后端流程大致是：

```

RTL 设计 → 功能仿真 → 逻辑综合 → 门级仿真 → 布局布线（P&R）→ STA 签核 → 流片

```

综合是**前后端的分水岭**：综合之前是"代码的世界"（RTL），综合之后是"电路的世界"（网表）。综合输出的网表要交给后端做布局布线，而布局布线后的真实时序再用 STA（静态时序分析）验证——这也是为什么综合和 STA 是紧邻的两环：**综合负责"把 RTL 变成电路"，STA 负责"验证这个电路的时序对不对"**。

◆ 记忆要点：综合 = RTL + 标准单元库 + 设计约束 → 门级网表。流程六步：指定库 → 读设计 → 设环境 → 设约束 → 编译 → 报告。约束驱动一切优化，结果质量取决于约束质量。综合位于功能验证与 P&R/STA 之间，是前端交付的核心动作。

## 2.2 综合的内部三步

工具不会"一步到位"把 RTL 变成网表，内部要经历几个阶段。理解这几个阶段，才能理解为什么有时综合结果"出乎意料"、为什么同一个加法器会综合成不同的电路。

◆ 核心观点：综合内部大致分**三步**——**翻译（Translation）**把 RTL 转成与工艺无关的布尔逻辑（通用门），**优化（Optimization）**在布尔层面化简逻辑，**工艺映射（Technology Mapping）**把优化后的逻辑映射到目标库的具体标准单元。前三步与工艺无关，最后一步才绑定到具体工艺库。

### 2.2.1 翻译（Translation）

![](DC综合_AI_assets/image-0008.png)

图 2-1　逻辑综合示意（Logic synthesis）

翻译阶段把 RTL 的**行为/结构描述**转换成**与工艺无关的布尔逻辑网络**（Synopsys 称之为 GTECH 通用门库）。

• 去掉 `if/else`、`case`、`always`、算术运算符这些高层结构，替换成与门、或门、非门、触发器、mux 等**通用逻辑单元**；

• 这一步**不针对任何具体工艺**，产出的是一张"抽象逻辑图"，代表这个 RTL 到底表达了什么逻辑；

• 顺便做**高层 RTL 优化**：比如识别出共享子表达式、合并等价逻辑、把一些冗余代码去掉。

可以理解成：翻译阶段回答"这段代码在逻辑上等价于什么电路"。

### 2.2.2 优化（Optimization）

优化阶段在**布尔逻辑层面**做化简，目标是在不改变功能的前提下减少逻辑、减少延时。这一步仍然是**工艺无关**的。

典型的优化手段：

• **代数化简**：`A & ~A → 0`、`A | (A & B) → A`、消去冗余项；

• **布尔化简**：两级逻辑最小化、公因式提取（factor）、逻辑重构（restructure）；

• **常量传播**：把已知为 0/1 的信号折叠掉；

• **资源共享**：两处相同的运算共享一套电路。

优化得越好，后面映射出来的电路越省面积、越快。但优化也要**受约束引导**——如果时序紧，优化会往"减少级数、提高速度"方向偏；如果面积紧，会往"精简逻辑"方向偏。

### 2.2.3 工艺映射（Technology Mapping）

最后一步才**绑定到具体工艺库**：把优化后的布尔逻辑，用目标标准单元库里的**真实单元**实现出来。

• 库里有各式各样的单元：不同驱动能力的反相器（INVX0/INVX2）、与非门（NAND2X1）、mux（MUX21X1）、触发器（DFFX1）等；

• 映射要做的是：把抽象的与/或/非逻辑，挑一组库单元**覆盖**它，同时满足约束（面积小、延时短、不违反驱动能力等设计规则）；

• 同一个逻辑可以映射成多种单元组合，工具在其中做**代价搜索**，选出最优实现。

所以"同一个 RTL、不同库/不同约束 → 不同网表"主要就发生在映射阶段。设计者熟悉目标库，才能对"我的 RTL 会被综合成什么门"有直觉。

### 2.2.4 结果取决于约束

三步串起来，核心结论只有一个：**综合是约束驱动的**。

• 约束松 → 工具选慢但小的单元，面积优先；

• 约束紧 → 工具选快但大的单元、甚至换更优的电路结构（比如把行波进位加法器换成并行前缀加法器），时序优先。

这也解释了为什么"同样的 RTL"在 2.5ns 周期和 10ns 周期下综合出的电路差别巨大——工具只是在忠实执行你的约束（第 8 章会用 DesignWare 加法器的例子具体看）。

◆ 记忆要点：综合三步 = 翻译（RTL→工艺无关布尔逻辑）→ 优化（布尔化简、受约束引导）→ 工艺映射（绑定目标库的具体单元）。前两步工艺无关，最后一步才依赖库。约束决定优化方向：松则省面积、紧则拼速度。

## 2.3 DC 环境与库设置

综合工具不是"开箱即用"，得先告诉它**用哪家工艺库、库文件在哪、DesignWare 算术库在哪**。这些通过 `.synopsys_dc.setup` 文件和几个库变量完成。库配错，后面全白搭。

◆ 核心观点：库设置的本质是**告诉 DC 三件事**：去哪找文件（`search_path`）、用哪些库做映射和连接（`target_library` / `link_library`）、算术 IP 和图形符号从哪来（`synthetic_library` / `symbol_library`）。`link_library` 必须包含 `*`（当前设计）和 `target_library`，否则无法解析已有单元。

### 2.3.1 synopsys\_dc.setup 与 search\_path

DC 启动时会自动读 `.synopsys_dc.setup` 文件（在启动目录、home 目录、工具安装目录依次找），把常用设置预先写好，避免每次手敲。

`search_path` 列出所有**相关目录**（RTL 源码目录、库文件目录），工具按它去定位文件：

```tcl

set\_app\_var search\_path "/libs/db /libs/mw ../../../src"

```

凡是后面用到的库文件、Verilog 文件，都从这些路径里找。路径没加对，`analyze`/`link` 就会报"找不到文件"。

### 2.3.2 五类库变量

DC 里最关键的几个库变量，各司其职：

|  |  |
| --- | --- |
| 变量 | 作用 |
| `target_library` | **映射目标库** ：综合时把逻辑映射到这个库的单元（通常 `.db` 格式，含时序/面积/功耗信息） |
| `link_library` | **连接库** ：解析设计中已例化的所有单元/模块，必须包含 `*`（代表当前设计）和 `target_library` |
| `synthetic_library` | **DesignWare 库** ：提供内置算术组件（加法器/比较器等），`.sldb` 格式 |
| `symbol_library` | **符号库** ：给 Design Vision 画原理图用的图形符号 |
| `alib_library_analysis_path` | （可选）寄生/功耗分析用库路径 |

典型配置（伯克利教程）：

```tcl

set\_app\_var target\_library "cells.db"

set\_app\_var synthetic\_library "dw\_foundation.sldb"

set\_app\_var link\_library "\* $target\_library $synthetic\_library"

```

要点：

• `link_library` 里那个 `*` 不能少——它代表"当前正在综合的设计"，少了它，工具解析不了设计里已有的单元例化；

• `target_library` 同时也在 `link_library` 里，因为综合出来的单元也要能被解析；

• DesignWare 的 `.sldb` 放 `synthetic_library`，并一并加进 `link_library`，工具才会在需要时自动调用它。

### 2.3.3 Design Vision 图形界面

![](DC综合_AI_assets/image-0009.png)

图 3-1　Design Vision 图形界面（Design Vision）

DC 除了命令行 `dc_shell`（推荐，脚本化、可复现），还提供图形前端 **Design Vision**（命令 `dv`）：

• 查看设计层次、画**原理图**（schematic view）；

• 用 **Path Slack** 直方图看时序分布；

• 用 **Path Inspector** 逐级看关键路径上的单元。

原则：**用脚本跑综合、用 GUI 看结果**。别用 GUI 手动点着做综合——不可复现，出了错也没法追溯。

◆ 记忆要点：库设置 = `search_path`（文件路径）＋ `target_library`（映射目标）＋ `link_library`（连接解析，必含 `*`）＋ `synthetic_library`（DesignWare）＋ `symbol_library`（图形符号）。配置写进 `.synopsys_dc.setup`。综合用脚本（`dc_shell -f x.tcl`），GUI（Design Vision）只用于看结果。

## 2.4 读入设计：analyze / elaborate / link

库配好之后，把 RTL 装进 DC。读入不是一条命令，而是 `analyze` → `elaborate` → `link` 三步，各自职责不同。`elaborate` 的推断报告尤其重要——它是抓"意外 latch"的第一道防线。

◆ 核心观点：读入设计三步——`analyze` 检查语法并转成中间格式，`elaborate` 构建设计并**推断**寄存器和 mux，`link` 把设计连到库单元。之后用 `check_design` 检查一致性（未连接端口、多驱动、递归层次等）。`elaborate` 报告里列出的寄存器/latch 推断结果，是确认"没有意外 latch"的关键依据。

### 2.4.1 analyze：读入与语法检查

`analyze` 读取 Verilog/VHDL 源文件，做**语法检查**，并把结果存成中间格式（供后续 `elaborate` 使用）：

```tcl

analyze -format verilog "defCommon.vh riscvConst.vh riscvProc.v"

```

• 只做语法/语义检查，**不构建**电路、不产生网表；

• 可以一次读入多个文件，头文件（`*.vh`）也在这里处理；

• 也可以直接 `read_verilog`，一条命令同时完成读入和部分 elaborate 的工作（更简单，但 `analyze`+`elaborate` 分步更可控）。

### 2.4.2 elaborate：构建与推断

![](DC综合_AI_assets/image-0010.png)

图 4-1　综合后网表的原理图视图，mux 被映射为 MUX21X1 单元（Schematic view in Design Vision）

`elaborate` 把 `analyze` 的结果**展开成实际设计**，并推断出高层组件：

```tcl

elaborate "riscvProc"

```

这一步会输出一份**推断报告**，两类信息最值得看：

1. **寄存器推断**：哪些变量被推断成触发器（Flip-flop）、有没有意外推断出**锁存器（latch）**。组合逻辑里写漏了分支（`if` 没有 `else`、`case` 没有 `default`）就会长出 latch，这是 RTL 最常见的坑；

2. **mux 推断**：哪些选择逻辑被识别成 mux，输入/输出位宽、选择位宽各是多少。

看懂这份报告，能提前发现"代码写得不对"的地方——比跑到仿真/STA 才发现问题省太多时间。

### 2.4.3 link：连接库

`link` 把设计里例化的单元/子模块**连接到库**，解析出完整的引用关系：

```tcl

link

```

• 设计里若有黑盒（比如例化了 SRAM、或 DesignWare 组件），`link` 会去 `link_library` 里找它们的定义；

• 连不上会报错，说明库没配全或例化的模块不存在。

### 2.4.4 check\_design：一致性检查

`check_design` 检查设计的**一致性**，常见错误包括：

• 未连接的端口（unconnected port）；

• 值恒定的端口（constant-valued port）；

• 没有输入/输出引脚的单元；

• 单元与它的引用不匹配（cell/reference mismatch）；

• 多驱动网络（multiple driver net，一根线被两个以上输出驱动）；

• 递归层次定义（recursive hierarchy）。

这些错误不消除，**无法继续综合**。很多警告其实无伤大雅，但值得快速扫一眼，确认没有隐藏的真问题。

◆ 记忆要点：`analyze` 读文件查语法 → `elaborate` 构建设计并推断寄存器/mux（抓意外 latch 的关键）→ `link` 连库 → `check_design` 查一致性。读入后先看 `elaborate` 的推断报告，再 `check_design`，都干净了才进约束和编译。

## 2.5 设计环境约束

只给时钟周期还不够。综合工具默认的"外部世界"和真实芯片差很远——它假设输入被理想源驱动、输出零负载、温度电压都是标称值。这些不建模，综合出来的电路在真实环境里根本跑不到你期望的速度。

◆ 核心观点：**设计环境约束**描述芯片边界之外的真实世界——输入由谁驱动（`set_drive` / `set_driving_cell`）、输出接多大负载（`set_load` / `set_fanout_load`）、PVT 什么条件（`set_operating_conditions`）、线延迟怎么估（`set_wire_load_model`）。默认值都不真实：输入驱动不是无限大、负载不是 0、工艺角不是典型。

### 2.5.1 为什么默认环境不真实

![](DC综合_AI_assets/image-0011.png)

图 5-1　设计环境设置（Setting design environment）

DC 的默认假设：

• **输入驱动无穷大**（信号到端口是理想跳变，没有转换时间）——真实芯片里输入由前级单元驱动，有一定驱动电阻，信号有斜率；

• **输出负载为 0**（输出不用驱动任何东西）——真实芯片输出要驱动连线电容和下一级输入；

• **典型 PVT**——真实芯片要在最快/最慢工艺角下都工作。

不建模这些，综合会低估路径延时、给不出合理的驱动能力，最终网表在真实负载下时序会变差。

### 2.5.2 PVT 与线负载

• **`set_operating_conditions`**：指定工艺角（PVT：工艺 Process、电压 Voltage、温度 Temperature），例如 `-max` 慢角、`-min` 快角。综合通常至少跑 max 角（setup）；

• **`set_wire_load_model`**：综合阶段还没有真实布线，用**线负载模型**（wireload）按扇出/面积估算连线 RC 延迟。布局布线后会被 SPEF 的真实寄生取代；

• **`set_min_library`**：指定 min 库，用于 hold 检查（快角下最短路径）。

### 2.5.3 驱动与负载

对输入端建模"谁来驱动"，对输出端建模"要驱动谁"：

```tcl

## 输入端被 BUFX1 单元驱动（最常用，能反算出输入转换时间）

set\_driving\_cell -lib\_cell BUFX1 [get\_ports din]

## 或更粗略：用驱动电阻近似

set\_drive 0.1 [get\_ports din]

## 输出端接电容负载 / 扇出负载

set\_load 0.5 [get\_ports dout]        # 0.5pF 电容

set\_fanout\_load 4 [get\_ports dout]   # 相当于 4 个标准扇出

```

• `set_driving_cell`：告诉工具输入端由某个库单元驱动，工具据此查输入转换时间，最贴近真实；

• `set_drive`：用等效驱动电阻近似，简单但粗糙；

• `set_load` / `set_fanout_load`：给输出端挂电容/扇出，决定输出转换时间和延时。

环境建模越真实，综合结果越可信。很多"综合时时序很好、布局布线后崩掉"的案例，根源就是环境没建对（尤其线负载和输出负载低估）。

◆ 记忆要点：环境约束 = 外部世界的真实建模。`set_operating_conditions`（PVT）、`set_wire_load_model`（线延迟估算）、`set_min_library`（hold 用 min 库）、`set_driving_cell`/`set_drive`（输入驱动）、`set_load`/`set_fanout_load`（输出负载）。默认环境不真实，不建会导致综合低估延时。

## 2.6 时序与优化约束

环境约束描述"外部世界"，**优化约束**则告诉工具"你要达到什么目标"——时钟跑多快、面积多大。这些约束驱动 `compile` 的优化方向，是综合里最直接影响结果质量的部分。

◆ 核心观点：优化约束分两类——**设计规则约束（DRC）**是工艺库强制的硬约束（max\_transition / max\_capacitance / max\_fanout），违例必须修；**优化约束**是你定的目标（`create_clock` 时钟周期、`set_input/output_delay` 边界时序、`set_max_area` 面积）。DRC 是下限、优化约束是追求。

### 2.6.1 create\_clock：定义时钟

![](DC综合_AI_assets/image-0012.png)

图 6-1　时钟约束（Clock constraints）

一切时序约束的锚点是时钟。`create_clock` 定义一个理想时钟：

```tcl

create\_clock -period 10 [get\_ports clk]

## 指定占空比、边沿

create\_clock -name clk -period 2.5 -waveform {0 1.25} [get\_ports clk]

```

默认的**理想时钟（ideal clock）**假设：

• 时钟端口处 **0 延迟**、0 传播延迟、0 转换时间、0 不确定性。

即：时钟树还没建，先按"时钟到所有寄存器都同时到达"的理想情况综合。真实的 skew/jitter/latency 后面单独加（第 7 章）。

**时钟周期怎么定**：伯克利教程给了一个实用经验——综合时用**目标周期的 90%** 作为约束，留 10% 余量给布局布线。因为布局布线会引入真实线延迟，综合时卡得刚刚好，后端一定过不了。

### 2.6.2 输入/输出延迟

![](DC综合_AI_assets/image-0013.png)

图 6-2　输入/输出延迟（Input/Output delay）

芯片边界上的路径，用 `set_input_delay` / `set_output_delay` 把外部世界拼进时序模型（和 STA 里是同一套概念）：

```tcl

## 外部数据相对 clk 有 2ns 延迟才到达 din 端口

set\_input\_delay -clock clk 2.0 [get\_ports din]

## 芯片输出 dout 之后，外部还要 3ns 才被采到

set\_output\_delay -clock clk 3.0 [get\_ports dout]

```

• **input\_delay 越大** → 外部数据来得越晚 → 留给芯片内部的时序越紧；

• **output\_delay 越大** → 芯片输出必须越早送出 → 输出路径越紧。

这两条把"芯片 + 外部电路"拼成一个完整的 reg-to-reg 路径，工具才能算端口的 slack（细节见 STA 笔记第 6 章）。

### 2.6.3 DRC 与 set\_max\_area

**设计规则约束（DRC）**是标准单元库写死的**硬约束**，代表"电路能可靠工作的物理极限"：

|  |  |  |
| --- | --- | --- |
| 约束 | 命令 | 含义 |
| 最大转换时间 | `set_max_transition` | 信号翻转不能太慢（影响延时/功耗/噪声） |
| 最大电容 | `set_max_capacitance` | 一个节点负载电容不能超限（否则驱动不动） |
| 最大扇出 | `set_max_fanout` | 一个输出最多驱动多少个输入 |

DRC 违例**不是可以权衡的预算，而是必须修复的硬伤**（换更强的驱动单元、加 buffer 拆分扇出）。工具在优化时会自动遵守 DRC——哪怕牺牲面积/时序。

**`set_max_area`** 是面积优化目标：

```tcl

set\_max\_area 5000   # 目标面积 5000（库定义的单位，通常是 um²）

```

工具在满足时序和 DRC 的前提下，尽量把面积压到这个值以下。时序松时，面积约束才真正起作用。

◆ 记忆要点：`create_clock` 定义理想时钟（综合建议用目标周期 90% 留后端余量）；`set_input/output_delay` 把边界拼进完整时序路径；DRC（max\_transition/cap/fanout）是库强制的硬约束、违例必修；`set_max_area` 给面积目标。DRC 是下限，优化约束是追求。

## 2.7 时钟专项：skew / jitter / 门控

时钟是时序的核心，但它不是理想信号：到不同寄存器的时刻不同（skew）、周期本身会抖（jitter）、网络有延迟（latency）。综合阶段要把这些"非理想"显式建模出来，还要处理时钟门控和"哪些网络不许动"。

◆ 核心观点：**skew** 是时钟到达不同位置的空间差异，**jitter** 是时钟周期随时间的抖动，两者合起来用 `set_clock_uncertainty` 建模（CTS 前的经验值：小电路 0.1ns、大电路 0.3ns）。`set_clock_latency` 建时钟传播延迟、`set_clock_transition` 建时钟斜率。时钟/复位/高扇出网络用 `set_ideal_network` 和 `set_dont_touch_network` 保护起来（时钟树由后端 APR 建），`set_fix_hold` 让编译顺带修 hold。

### 2.7.1 skew 与 jitter

![](DC综合_AI_assets/image-0014.png)

图 7-1　时钟偏斜 clock skew

![](DC综合_AI_assets/image-0015.png)

图 7-2　时钟抖动 clock jitter

• **Clock skew（时钟偏斜）**：同一个时钟到达**不同位置**的寄存器的时刻不一致，是**空间上**的变化——因为不同路径的驱动和负载不同。skew 过大会侵蚀时序预算（详细推导见 STA 笔记第 4 章）；

• **Clock jitter（时钟抖动）**：**同一点**上时钟周期随**时间**的波动，是**时间上**的变化——来源是晶振等时钟源本身的抖动。

综合阶段还没有真实的时钟树，所以用 `set_clock_uncertainty` 把这两者的影响**合在一起**预留给工具：

```tcl

set\_clock\_uncertainty 0.1 [get\_ports clk]   # 小电路

set\_clock\_uncertainty 0.3 [get\_ports clk]   # 大电路

```

CTS（时钟树综合）之后，真实的 skew 由布局布线后的传播时钟反映出来，综合时先按经验值预留。

### 2.7.2 latency 与 transition

• **`set_clock_latency`**：时钟从源点到寄存器的**传播延迟**（时钟树延迟）。综合阶段是理想值，后端做完时钟树用真实值替换；

• **`set_clock_transition`**：时钟信号的**转换时间**（斜率）。时钟沿不是垂直的，斜率影响寄存器采样时序，也影响其驱动的单元的延时。

```tcl

set\_clock\_latency 0.5 [get\_clocks clk]

set\_clock\_transition 0.1 [get\_clocks clk]

```

### 2.7.3 时钟门控（clock gating）

![](DC综合_AI_assets/image-0016.png)

图 7-3　时钟门控（Clock gating）

**时钟门控**是降低动态功耗的重要手段——寄存器不工作时，把它的时钟停掉，省掉无意义的翻转：

• **自动门控（auto CG）**：DC 在 `compile_ultra -gate_clock` 时自动识别"不需要更新的寄存器"并插入门控单元；

• **手动门控（manual CG）**：设计者显式例化门控单元（如 `CLKGATE` 单元），用 enable 信号控制。

关键细节：**enable 信号必须干净、无毛刺**，否则门控后的时钟会出现假脉冲，导致寄存器误采。通常用寄存器把 enable 打一拍，确保它在时钟沿处稳定。

### 2.7.4 保护网络：ideal network 与 dont\_touch

![](DC综合_AI_assets/image-0017.png)

图 7-4　理想网络（Set ideal network）

有些网络**不该让综合去优化**，要显式保护：

```tcl

set\_ideal\_network [get\_ports clk]        # 时钟网络按理想（0 延迟）处理

set\_dont\_touch\_network [get\_clocks clk]  # 不许工具在时钟网络上插 buffer/改动

set\_fix\_hold [get\_clocks clk]            # 编译时顺带修 hold 违例

```

• **`set_ideal_network`**：时钟、异步复位、高扇出网络按 0 延迟处理，**不在综合阶段建树**——这些树由后端的布局布线（APR/CTS）来建；

• **`set_dont_touch_network`**：禁止工具在时钟网络上做重新缓冲（re-buffer）等改动，避免破坏时钟树结构；

• **`set_fix_hold`**：让 `compile` 顺带修复指定时钟的 hold 违例（修 hold 需要"把数据变慢"，工具只有在被告知时才会考虑最小延迟代价）。

一句话：**时钟树是后端的事，综合阶段把它当理想网络保护起来**。

◆ 记忆要点：skew（空间）+ jitter（时间）→ `set_clock_uncertainty` 预留（CTS 前小 0.1/大 0.3ns）；`set_clock_latency/transition` 建时钟延迟和斜率；时钟门控省动态功耗、enable 要无毛刺；`set_ideal_network` + `set_dont_touch_network` 保护时钟/复位/高扇出网络（树由 APR 建），`set_fix_hold` 让编译修 hold。

## 2.8 编译优化与 DesignWare

库、环境、约束都就绪了，`compile` 才是真正"出网表"的那一步。同时要理解 DesignWare——DC 内置的算术 IP 库，同一个加法器，工具会按约束选不同的硬件实现。

◆ 核心观点：`compile` / `compile_ultra` 是实际的综合动作，内部迭代做**工艺映射 → 延时优化 → 面积缩减**，直到满足约束或确认失败。DesignWare 是内置算术 IP（加法器/比较器等），**inference**（写 `a+b` 自动推断）优于 **instantiation**（直接例化），工具会按约束在**延迟优化（pparch）**和**面积优化（apparch）**实现之间自动选择。

### 2.8.1 compile 与 compile\_ultra

![](DC综合_AI_assets/image-0018.png)

图 8-1　编译优化（Perform optimization）

`compile` 是基础综合命令，`compile_ultra` 是它的增强版，做更激进的优化：

```tcl

compile\_ultra -gate\_clock -no\_autoungroup

```

常用选项：

• **`-gate_clock`**：启用自动时钟门控（第 7 章）；

• **`-no_autoungroup`**：保持设计层次、不做跨模块优化；不加这个选项，`compile_ultra` 默认打平层次做全局优化。

编译过程是**迭代**的，工具反复做"映射 → 优化延时 → 缩减面积"，每轮看代价是否下降。编译日志会打印一张优化表：

```

ELAPSED   AREA    WORST NEG  TOTAL NEG  DESIGN RULE   ENDPOINT

TIME              SLACK      SLACK      COST

--------------------------------------------------------

0:00:25   56092.3    0.68      193.7       0.0        ...

0:00:28   51442.8    0.28        5.4       0.0        ...

0:00:35   54100.7    0.00        0.0       0.0        ...

```

读懂这几列：

• **Worst Negative Slack（最差负 slack）**：关键路径离时钟约束还差多少，负得越多越糟；

• **Total Negative Slack（总负 slack）**：所有端点负 slack 之和——若是个大的负数，说明很多路径都慢；若接近 0，说明只有个别路径慢；

• **Design Rule Cost**：有多少单元违反了 DRC（库的设计规则）。这个必须压到 0。

工具迭代的方向就是：先把时序逼到满足（WNS 归零），再在满足时序的前提下把面积压下去。

### 2.8.2 DesignWare：inference vs instantiation

**DesignWare（DW）**是 Synopsys 内置的高优化算术 IP 库，提供加法器、比较器、乘法器、移位器等常用运算块。DC 能在综合时自动使用它们。

两种使用方式：

1. **推断（inference）**——直接写 `assign y = a + b;`，让 DC 自动识别出加法并映射到 DW 组件（**推荐**）；

2. **例化（instantiation）**——直接例化 `DW01_add` 等模块（**不推荐**，除非有特殊要求）。

为什么推荐推断？直接例化会**在你的 RTL 和 DW 库之间制造硬依赖**，还**限制了工具的选择空间**（工具没法自由换实现）。推断则让工具按约束自动挑最优实现。

### 2.8.3 面积/时序权衡：pparch vs apparch

同一个 DW 加法器，工具能选不同硬件结构，典型两种：

• **pparch（delay-optimized，延迟优化并行前缀加法器）**：快，但面积大；

• **apparch（area-optimized，面积优化并行前缀加法器）**：慢，但面积小。

伯克利教程的实测对比很有说服力：同一个 32 位加法器，

• 时钟约束 **2ns**（紧）→ 工具选 **pparch**（快、大）；

• 时钟约束 **10ns**（松）→ 工具选 **apparch**（慢、小），因为 apparch 已经够快、且省面积。

这就是"约束驱动优化"最直观的体现：**约束紧，工具买速度；约束松，工具省面积**。设计者看懂 `report_resources` 里的实现选择，就能判断自己的约束是否合理。

◆ 记忆要点：`compile_ultra -gate_clock -no_autoungroup` 迭代做映射→延时优化→面积缩减，看日志的 WNS/TNS/DRC cost 三列。DesignWare 用 **inference**（写运算符自动推断）而非 instantiation（直接例化）。工具按约束选实现：约束紧选 pparch（快大）、约束松选 apparch（慢小）。

## 2.9 报告分析、保存与门级仿真

`compile` 跑完不是终点——还得**看报告**确认结果合格，**保存**出网表和约束交给后端，最后做**门级仿真**验证带延时的电路行为。这一章把收尾动作串起来。

◆ 核心观点：综合结果靠**报告**验收——`report_timing` 看关键路径 slack、`report_area` 看面积、`report_power` 看功耗（更准用 PrimeTime）、`report_resources` 看 DesignWare 用了哪些。保存四件套：**SDC（约束）+ SDF（延时）+ 网表（.v）+ ddc（加密二进制）**。门级仿真 = 网表 + SDF 反标 + 测试平台，验证带延时的真实行为。

### 2.9.1 时序报告

![](DC综合_AI_assets/image-0019.png)

图 9-1　Design Vision 时序结果（Timing results in Design Vision）

`report_timing` 默认打印**一条最差（max delay）路径**，即**关键路径（critical path）**——决定设计最高能跑多快的瓶颈。报告的读法和 STA 笔记第 9 章完全一致：

```

Point              Incr       Path

------------------------------------

clk (rise edge)     0.00       0.00

reg\_a/Q (DFF)       0.16       0.16

...组合逻辑逐级累加...

reg\_b/D (DFF)       0.00       0.53

data arrival time              0.53

clock (rise edge)              2.25

library setup time            -0.08

data required time             2.17

------------------------------------

slack (MET)                    1.64

```

关键看最后的 **slack**：正数 `MET` 满足，负数 `VIOLATED` 违例。综合阶段如果关键路径 slack 为负，说明这个时钟周期综合不出来，要么放宽约束、要么改 RTL/流水线。

### 2.9.2 面积、功耗与资源报告

• **`report_area`**：报每个模块的面积（um²），可定位"面积都花在哪"（通常寄存器文件、datapath 占大头）；

• **`report_power`**：报动态功耗 + 静态功耗。综合阶段的功耗是估算，**签核要用 PrimeTime** 更准；

• **`report_resources`**：报 DesignWare 组件用了哪些、选了哪种实现（第 8 章的 pparch/apparch 就从这里看）。

三份报告一起看，才能判断综合结果"合不合理"：时序过了但面积爆炸，说明约束太紧；面积很小但时序紧崩，说明约束太松或 RTL 结构要改。

### 2.9.3 保存设计：四件套

![](DC综合_AI_assets/image-0020.png)

图 9-2　保存设计（Save design）

综合完成后，把结果**写出来**交给后续流程：

|  |  |  |
| --- | --- | --- |
| 文件 | 命令 | 内容 |
| 网表 `.v` | `write -format verilog -output netlist.v -hierarchy` | 门级网表（结构描述） |
| 约束 `.sdc` | `write_sdc` | 设计意图：时序/面积/功耗约束 |
| 延时 `.sdf` | `write_sdf -version 2.1 -context verilog ...` | 每个单元的延时数据（供仿真/STA 反标） |
| 加密 `.ddc` | `write -format ddc ...` | 加密二进制，记录约束 + 综合结果 |

• **SDC** 是"我要它跑多快"的声明，交给后端 P&R 继续用；

• **SDF** 是"每个单元延时多少"的数据，交给门级仿真和 STA；

• **ddc** 是 Synopsys 的存档格式，下次读入可继续优化。

### 2.9.4 门级仿真

综合出来的网表要**用带延时的仿真**再验证一遍行为，确认加了真实门延迟后功能仍正确：

```tcl

## 1. 写出网表和 SDF（见 9.3）

## 2. 测试平台里反标 SDF

initial begin

$sdf\_annotate("design\_syn.sdf", top\_instance);

end

## 3. 用网表 + 单元库模型 + SDF 跑仿真

## ncverilog testbench.v design\_syn.v -v cell\_model.v +access+r

```

门级仿真比 RTL 仿真慢得多，但能暴露综合/时序引入的问题（比如毛刺、亚稳态、延时导致的竞争）。它和 STA 互补：STA 查时序是否满足，门级仿真查带延时的功能是否仍正确。

◆ 记忆要点：`report_timing` 看关键路径 slack（正 MET 负 VIOLATED），`report_area/power/resources` 看面积/功耗/DesignWare 实现。保存四件套：SDC（约束）+ SDF（延时）+ 网表 .v + ddc。门级仿真 = 网表 + `$sdf_annotate` 反标 + 单元模型，验证带延时行为，与 STA 互补。

---

# 3. DC 综合全流程：从RTL到GDS(万字总结)

> 来源：https://mp.weixin.qq.com/s/P6QL1b1wfwEusr8Mvxx5LQ
> 作者：芯日记
> update 2026/12/20 20 : 23

## 3.1 DC 综合全流程：从 RTL 到 GDS

> 本文描述一条完整的数字后端实现链路：RTL 编写 -> RTL 检查 -> DC 逻辑综合 -> 形式验证 -> 静态时序 signoff -> PnR 布局布线 -> 物理验证 -> GDS 交付。
>
> 以 Synopsys Design Compiler（DC）为核心，配套 Formality / PrimeTime / IC Compiler II（或 Cadence Innovus）。文中所有脚本均为可直接改用的模板。

---

## 3.2 目录

1. 全流程概览
2. 阶段 0：环境与目录准备
3. 阶段 1：编写 RTL
4. 阶段 2：RTL 检查与 Lint
5. 阶段 3：综合环境搭建
6. 阶段 4：读入库与 RTL
7. 阶段 5：约束（SDC）
8. 阶段 6：编译优化
9. 阶段 7：时序 / 面积 / 功耗分析
10. 阶段 8：DFT 插入
11. 阶段 9：输出交付物
12. 阶段 10：形式等价验证
13. 阶段 11：静态时序 signoff
14. 阶段 12：PnR 到 GDS
15. 阶段 13：物理验证与签核
16. 常见问题排查
17. 附录 A：完整脚本模板
18. 附录 B：检查清单

---

## 3.3 全流程概览

```
+-------------+
|  1. RTL 编写 |  可综合性、编码规范、时钟/复位策略+------+------+       | .v / .sv+------v------+|  2. RTL 检查 |  Lint（SpyGlass / slang）+ 仿真+------+------+       | 干净 RTL+------v----------+|  3. DC 逻辑综合  |  读库 -> 约束 -> compile -> 输出网表+------+----------+       | .v 网表 + .sdc + .def+------v----------+|  4. 形式验证     |  Formality：RTL == 网表+------+----------+       | 等价通过+------v----------+|  5. PT signoff   |  用真实寄生参数复核时序+------+----------+       |+------v----------+|  6. PnR          |  Floorplan -> Place -> CTS -> Route+------+----------+       | .gds+------v----------+|  7. 物理验证     |  DRC / LVS / ANT / ERC / RV+------+----------+       |+------v----------+|  8. GDS 交付     |  Tapeout+-----------------+
```

关键认知：DC不生成 GDS。DC 的产物是门级网表和约束文件，GDS 由 PnR 工具生成。DC 阶段决定了 60~70% 的时序、面积、功耗结果，后面很难翻盘。

---

## 3.4 阶段 0：环境与目录准备

### 3.4.1 目录结构

推荐的工程目录（与综合、PnR 工具解耦）：

```
project/
+-- rtl/ # RTL 源码|   +-- /|   +-- inc/ # 头文件 .vh/.svh+-- syn/|   +-- file_list # RTL 文件清单|   +-- sdc/|   |   +-- .syn.sdc # 综合用约束|   |   +-- .pt.sdc # signoff 约束|   +-- scripts/|   |   +-- main.tcl # 主脚本|   |   +-- lib_setup.tcl # 库路径|   +-- WORK/ # DC 中间文件|   +-- RESULTS//|       +-- reports/|       +-- outputs/+-- pnr/ # 布局布线+-- dft/ # DFT 相关+-- doc/
```

### 3.4.2 需要向 Foundry / CAD 索取的文件

| 类别 | 内容 | 用途 |
| --- | --- | --- |
| 标准单元库 | `.db` （DC 用）、`.lib`、`.lef`、`.gds` | 综合、PnR、物理 |
| 时序库 | CCS / NLDM，含 min/max corner | 时序分析 |
| LVF | Liberty Variation Format（POCV/SOCV 用） | 先进工艺必需 |
| 存储器 | SRAM/ROM 的 `.db`、`.lib`、`.lef`、`.gds`、`verilog` 行为模型 | 综合黑盒、PnR |
| IO 库 | IO cell 的 `.db`、`.lef`、`.gds` | 顶层 |
| 技术文件 | `.tf` / `tech.lef`、TLU+ / QRC tech file | PnR 与寄生提取 |
| 环境 | DRC rule deck、LVS rule deck、天线规则 | 物理验证 |
| 掩模 | layer map、antenna 规则 | stream out |

### 3.4.3 工具版本

```
# 建议统一版本，避免库格式不兼容
dc_shell          -version # 例：W-2024.09-SP2pt_shell          -versionfm_shell          -versionicc2_shell        -version # 或 innovus
```

> 注意：`.db` 与 `.lib` 的 Liberty 版本必须与工具版本兼容。先进工艺（N7 及以下）通常要求 CCS + LVF，NLDM 会导致时序乐观。

---

## 3.5 阶段 1：编写 RTL

### 3.5.1 可综合性铁律

综合器只能处理可综合子集。以下写法综合会失败或结果与仿真不一致：

| 不可综合 / 危险 | 后果 | 正确做法 |
| --- | --- | --- |
| `initial` 块给寄存器初值 | 部分工具忽略，部分综合成复位 | 用同步/异步复位 |
| `#10` 等延时 | 被忽略 | 删除 |
| `forever` / `while` 无静态边界 | 综合报错或死循环展开 | 用计数器 |
| 动态边界 `for` 循环 | 不可综合 | 循环边界必须是常量/参数 |
| `real` 类型 | 不可综合 | 用定点或整数 |
| 组合逻辑中读取后写同名寄存器（feedback） | 综合成锁存器 | 拆分为组合 + 时序 |
| `always @(*)` 中分支未覆盖所有情况 | 推断出锁存器（latch） | 补 `default` 或先赋默认值 |
| 多个 `always` 块驱动同一信号 | 多驱动，综合报错 | 单一驱动源 |
| 异步信号直接进组合逻辑 | 亚稳态、时序不可约束 | 先用两级同步器 |
| 门控时钟用手写 AND | 时钟树不可控、SI 问题 | 用 ICG（集成时钟门控单元） |

### 3.5.2 阻塞 vs 非阻塞赋值

```
// 时序逻辑 ---- 必须用 <=
always @(posedge clk or negedge rst_n) begin    if (!rst_n) q <= 1'b0;    else        q <= d;end // 组合逻辑 ---- 必须用 =always @(*) begin    y = a & b;end
```

混用会在仿真与综合之间引入不一致（race condition）。

### 3.5.3 避免意外锁存器

错误示例：

```
always @(*) begin
    case (sel)        2'b00: y = a;        2'b01: y = b;        // 缺少 2'b10 / 2'b11 -> 推断出 latch    endcaseend
```

正确示例（两种写法任选）：

```
// 方式一：补 default
always @(*) begin    case (sel)        2'b00: y = a;        2'b01: y = b;        default: y = 1'b0;    endcaseend // 方式二：开头赋默认值always @(*) begin    y = 1'b0;    case (sel)        2'b00: y = a;        2'b01: y = b;    endcaseend
```

> 综合报告中出现 "inferred latch" 必须清零，否则 PnR 后会出现无法分析的时序路径。

### 3.5.4 时钟与复位策略

```
// 单时钟、异步低有效复位 ---- 最常用、最好约束
module foo (    input  wire clk,    input  wire rst_n,    ...);    reg [7:0] cnt;    always @(posedge clk or negedge rst_n) begin        if (!rst_n) cnt <= 8'd0;        else        cnt <= cnt + 8'd1;    endendmodule
```

要点：

- 全设计尽量少用时钟域。每增加一个时钟域，就要多一套 CDC 检查、多一组 SDC、多一次签核。
- 复位策略统一：全异步复位 or 全同步复位，不要混。
- 复位树也要做时序约束，否则 PnR 后复位释放（reset recovery/removal）会违例。
- 时钟门控交给综合器（`set_clock_gating_style`），不要手写。

### 3.5.5 参数化与可复用

```
module adder #(
    parameter W = 32) (    input  wire [W-1:0] a, b,    output wire [W:0]   sum);    assign sum = {1'b0, a} + {1'b0, b};endmodule
```

参数化便于在多配置下综合，也便于做位宽扫描实验。

### 3.5.6 编码规范（影响综合质量）

| 规范 | 原因 |
| --- | --- |
| 一个模块一个文件，文件名 = 模块名 | 便于 `analyze` 与调试 |
| 组合逻辑与时序逻辑分开写 | 便于工具识别、便于形式验证 |
| 避免超长组合路径（> 15 级） | 打拍；否则综合无法收敛 |
| 共享子表达式，避免重复计算 | 面积与功耗 |
| 大位宽运算显式打拍 | 加法器/乘法器延迟随位宽对数增长 |
| 不使用 `casex` / `casez` 于综合路径 | 产生 don't-care，X 态传播 |
| 输出寄存器化（registered output） | 改善输出时序与复用 |

---

## 3.6 阶段 2：RTL 检查与 Lint

### 3.6.1 Lint 工具

| 工具 | 说明 |
| --- | --- |
| SpyGlass | 商用，业界标准，规则集全 |
| slang | 开源 SystemVerilog front-end，速度快，适合 CI |
| Verilator --lint-only | 开源，适合快速检查 |
| DC 自带 `analyze` + `elaborate` | 最基础的语法与可综合性检查 |

### 3.6.2 必查项

- 无 latch 推断
- 无多驱动
- 无组合环（combinational loop）
- 无位宽不匹配导致的隐式截断
- 无未驱动信号（floating）
- 无 `X` 态传播风险（`casex`、未初始化）
- 跨时钟域信号有同步器
- 无 `initial` 依赖
- 端口方向、位宽与例化一致

### 3.6.3 用 slang 做快速 Lint

```
slang --lint-only -Wall \
      -I rtl/inc \      -f syn/file_list \      --top
```

### 3.6.4 仿真验证

综合不能替代仿真。综合只看结构和时序，不看功能。必须先有：

- 模块级 testbench 通过
- 系统级回归通过
- 覆盖率达标（行/条件/FSM/翻转）

---

## 3.7 阶段 3：综合环境搭建

### 3.7.1 库文件组织（scripts/lib\_setup.tcl）

```
#---------------------------------------------------------------
# 标准单元库 ---- 按 corner 分组#---------------------------------------------------------------set LIB_ROOT /path/to/library # 慢 corner（setup 分析用）set LIB_SS [list \    $LIB_ROOT/ss/stdcell_ss_0p675v_m40c.db \    $LIB_ROOT/ss/stdcell_ss_0p675v_m40c_lvt.db \] # 快 corner（hold 分析用，DC 阶段一般只做 max 分析）set LIB_FF [list \    $LIB_ROOT/ff/stdcell_ff_0p825v_125c.db \    $LIB_ROOT/ff/stdcell_ff_0p825v_125c_lvt.db \] # 典型 corner（本文件默认使用，便于快速迭代）set LIB_TT [list \    $LIB_ROOT/tt/stdcell_tt_0p75v_25c.db \    $LIB_ROOT/tt/stdcell_tt_0p75v_25c_lvt.db \] # 存储器set LIB_MEM [list \    $LIB_ROOT/mem/sram_tt.db \] # IOset LIB_IO [list \    $LIB_ROOT/io/io_tt.db \]
```

### 3.7.2 主脚本头部（scripts/main.tcl）

```
#===============================================================
# 用户配置区#===============================================================set TOP_MODULE      my_designset RTL_FILE_LIST   ../file_listset INC_DIR         ../../rtl/incset SDC_FILE        ../sdc/my_design.syn.sdcset CLOCK_PERIOD    1.000          ; # nsset CLOCK_UNCERT    0.050          ; # nsset IO_DLY_RATIO    0.30           ; # 输入/输出延迟占周期比例 #===============================================================# 结果目录（时间戳，便于对比多次运行）#===============================================================set DATE_TIME  [clock format [clock seconds] -format ”%Y%m%d_%H%M%S”]set RESULT_DIR ./RESULTSset REPORT_DIR $RESULT_DIR/$DATE_TIME/reportsset OUTPUT_DIR $RESULT_DIR/$DATE_TIME/outputsfile mkdir $REPORT_DIRfile mkdir $OUTPUT_DIR #===============================================================# 并行核数#===============================================================set_host_options -max_cores 8
```

### 3.7.3 关键变量说明

| 变量 | 含义 | 取值建议 |
| --- | --- | --- |
| `CLOCK_PERIOD` | 目标时钟周期 | 由架构与 PPA 目标决定；综合阶段建议留 5~10% 余量给 PnR |
| `CLOCK_UNCERT` | 时钟不确定性 | 综合阶段代表 jitter + skew 预留；先进工艺常设 3~8% 周期 |
| `IO_DLY_RATIO` | IO 延迟比例 | 顶层 0.30.6；block 级可用 0.10.2 |
| `MAX_CORE` | 并行核数 | 至少 4，大设计 8~16 |

---

## 3.8 阶段 4：读入库与 RTL

### 3.8.1 初始化

```
remove_design -all
define_design_lib WORK -path ./WORKset_app_var hdlin_auto_save_templates trueset_app_var verilogout_no_tri trueset_app_var hdlin_enable_hier_map true
```

### 3.8.2 指定库

```
set target_library   $LIB_TT
set link_library     [concat * $LIB_TT $LIB_MEM $LIB_IO]set synthetic_library {dw_foundation.sldb}set link_library     [concat $link_library $synthetic_library]
```

- `target_library`

  ：映射目标，综合时选哪些单元
- `link_library`

  ：解析参考，`*` 表示先查内存中的设计
- `synthetic_library`

  ：DesignWare 组件（加法器、乘法器等）

### 3.8.3 读入 RTL

方式一：SystemVerilog（推荐）

```
analyze -vcs ”+define+SYNTHESIS+DISABLE_ASSERT -f $RTL_FILE_LIST” -format sverilog
elaborate $TOP_MODULE
```

方式二：Verilog

```
analyze -vcs ”+define+SYNTHESIS -f $RTL_FILE_LIST” -format verilog
elaborate $TOP_MODULE
```

方式三：混合语言 / 自动递归（简单工程）

```
analyze -define ”SYNTHESIS” -autoread -recursive ./rtl -format sverilog
elaborate $TOP_MODULE
```

### 3.8.4 file\_list 写法

```
../rtl/my_design/core.v
../rtl/my_design/alu.v../rtl/my_design/regfile.v../rtl/inc/cells_blackbox.v
```

> 注意路径是相对于 DC 启动目录，不是相对于 `file_list` 所在目录。

### 3.8.5 Link 与检查

```
current_design $TOP_MODULE
link # 检查是否有未解析的参考（黑盒）check_design > $REPORT_DIR/check_design.rptreport_hierarchy > $REPORT_DIR/hierarchy.rpt
```

必须清零的警告：

| 警告 | 含义 | 处理 |
| --- | --- | --- |
| `Unresolved reference` | 模块找不到 | 补 `file_list` 或用 `set_dont_touch` 标记黑盒 |
| `Latch inferred` | 推断出锁存器 | 改 RTL |
| `Multiple driver` | 多驱动 | 改 RTL |
| `Combinational loop` | 组合环 | 改 RTL |
| `Port not connected` | 端口悬空 | 检查例化 |

### 3.8.6 黑盒处理

对于暂不综合的子模块（IP、存储器、另一人负责的 block）：

```
# 读入空壳定义
read_file -format verilog ./rtl/blackbox/sram_wrapper.v # 或直接标记为 dont_touchset_dont_touch [get_designs sram_wrapper] true
```

---

## 3.9 阶段 5：约束（SDC）

SDC 是综合与 PnR 的共同语言。约束写错，后面所有分析都无意义。

### 3.9.1 时钟定义

```
# 主时钟（物理上接到 clk 端口）
create_clock -name clk -period $CLOCK_PERIOD -waveform [list 0 [expr $CLOCK_PERIOD*0.5]] \             [get_ports clk] # 虚拟时钟（用于 IO 约束参考）create_clock -name clk_virt -period $CLOCK_PERIOD -waveform [list 0 [expr $CLOCK_PERIOD*0.5]] # 生成时钟（分频/倍频，必须指定 source）create_generated_clock -name clk_div2 -source [get_ports clk] -divide_by 2 \                       [get_pins u_div/clk_out_reg/Q] # 时钟不确定性set_clock_uncertainty -setup $CLOCK_UNCERT [all_clocks]set_clock_uncertainty -hold  0.0           [all_clocks] # 时钟转换时间（若库未提供，需显式指定）set_clock_transition 0.05 [all_clocks] # 时钟延迟（综合阶段一般设为 0，由 CTS 后回填）set_clock_latency 0 [all_clocks]
```

> 注意：`create_generated_clock` 漏掉 `-source` 会导致该时钟被当成理想独立时钟，跨域路径会被错误地"假通过"。

### 3.9.2 IO 约束

```
# 输入延迟：数据相对时钟到达输入端口的时间
set_input_delay -clock clk_virt -max [expr $CLOCK_PERIOD*$IO_DLY_RATIO] \                [remove_from_collection [all_inputs] [get_ports clk]] # 输出延迟：数据需要相对时钟提前多少时间准备好set_output_delay -clock clk_virt -max [expr $CLOCK_PERIOD*$IO_DLY_RATIO] [all_outputs] # 驱动强度（用真实驱动单元，而不是默认值）set_driving_cell -lib_cell BUFFD4 -pin Z -from_pin I \                 [remove_from_collection [all_inputs] [get_ports clk]] # 输出负载set_load 0.05 [all_outputs]
```

### 3.9.3 时序例外（Timing Exception）

这是最容易出错、最容易造成硅后翻车的地方，务必逐条 review。

```
#---------------------------------------------------------------
# 1. 虚假路径：逻辑上不可能同时发生，不需要时序关系#---------------------------------------------------------------set_false_path -from [get_ports test_mode]set_false_path -from [get_ports scan_en]set_false_path -through [get_pins u_mux/scan_sel] #---------------------------------------------------------------# 2. 多周期路径：逻辑上允许多拍完成#---------------------------------------------------------------# setup 侧放宽到 2 拍set_multicycle_path 2 -setup -from [get_cells u_slow/reg_a*] -to [get_cells u_slow/reg_b*]# hold 侧回到 1 拍（必须配套写，否则 hold 被放松 1 拍会漏 hold 违例）set_multicycle_path 1 -hold  -from [get_cells u_slow/reg_a*] -to [get_cells u_slow/reg_b*] #---------------------------------------------------------------# 3. 时钟域间异步路径#---------------------------------------------------------------set_clock_groups -asynchronous \    -group [get_clocks clk] \    -group [get_clocks clk_axi] \    -group [get_clocks clk_ddr] # 或者等价地逐对写 false_path（更明确，推荐）set_false_path -from [get_clocks clk] -to [get_clocks clk_axi]set_false_path -from [get_clocks clk_axi] -to [get_clocks clk] #---------------------------------------------------------------# 4. 复位路径（复位树也要约束）#---------------------------------------------------------------set_false_path -from [get_ports rst_n]# 但 recovery/removal 检查仍然需要，一般保留
```

> 多周期路径的三条铁律
>
> 1. 只对真正的多周期逻辑使用（如慢速计数器、配置寄存器）
> 2. setup 与 hold 必须成对写，hold 值 = setup 值 - 1
> 3. 加完后必须用 `report_timing_requirements` 复查，防止覆盖了本该检查的路径

### 3.9.4 路径分组（Path Group）

分组让工具对不同类路径分配不同的优化力度：

```
group_path -name REG2REG -from [all_registers -clock_pins] -to [all_registers -data_pins]
group_path -name IN2REG  -from [all_inputs]                 -to [all_registers -data_pins]group_path -name REG2OUT -from [all_registers -clock_pins]  -to [all_outputs]group_path -name IN2OUT  -from [all_inputs]                 -to [all_outputs]group_path -name CLKGATE -to   [get_pins -of_objects [get_cells -hier -filter ”clock_gating_integrated_cell==true”] -filter ”name==E”]
```

### 3.9.5 设计规则约束（DRC）

```
set_max_transition 0.20 [current_design]
set_max_capacitance 0.30 [current_design]set_max_fanout 30 [current_design]set_max_area 0            ; # 0 表示不计代价优化面积 # 先进工艺需要 SI / 噪声约束# set_noise_margin 0.1 [all_inputs]
```

### 3.9.6 阈值电压与多 Vt

多 Vt 混用可以在几乎不牺牲时序的情况下降低漏电：

```
# 给不同 Vt 库打标签
set_attribute [get_libs *lvt*] default_threshold_voltage_group LVT -type stringset_attribute [get_libs *svt*] default_threshold_voltage_group SVT -type string # 限制 LVT 占比上限（代价：时序略紧）set_multi_vth_constraint -lvth_groups {LVT} -lvth_percentage 15.0 -type hard
```

### 3.9.7 约束自检

```
check_timing   > $REPORT_DIR/check_timing.rpt
check_design   > $REPORT_DIR/check_design.rptreport_clock   > $REPORT_DIR/clocks.rptreport_timing_requirements > $REPORT_DIR/timing_req.rpt
```

check\_timing必须清零的项：

| 警告 | 含义 |
| --- | --- |
| `no_clock` | 有寄存器时钟端没被时钟覆盖 |
| `no_input_delay` | 输入端口无延迟约束 |
| `no_output_delay` | 输出端口无延迟约束 |
| `unconstrained_endpoints` | 有寄存器未被约束到 |
| `latch_fanout` | 锁存器扇出问题 |
| `partial_input_delay` | 只给了 max 没给 min（或反之） |

---

## 3.10 阶段 6：编译优化

### 3.10.1 编译策略

```
#---------------------------------------------------------------
# 标准流程（推荐）#---------------------------------------------------------------compile_ultra -no_autoungroup -gate_clock -scan # 参数说明：#   -no_autoungroup   保留层次，便于调试与 ECO#   -gate_clock       自动插入 ICG（集成时钟门控）#   -scan             插入扫描链（需配合 DFT 约束）#   -timing           以时序为优先目标#   -area             以面积为优先目标（一般不单用）#   -incremental      增量优化
```

### 3.10.2 迭代优化（多轮 compile）

单次 compile\_ultra 往往收敛不到最优，需要多轮：

```
set MULTI_ROUND 3
 compile_ultra -no_autoungroup -gate_clock -scan for {set r 2} {$r <= $MULTI_ROUND} {incr r} {  # 动态调整 critical range：聚焦当前最差路径附近    set worst_slack [lindex [lsort -real -increasing \                     [get_attribute [get_timing_paths -max_paths 1] slack]] 0]    set critical_range [expr 0.01 - $worst_slack]    if {$critical_range < 0.0} { set critical_range 0.0 }    set_critical_range $critical_range [current_design]   # 收敛即退出    if {$worst_slack > -0.01} { break }     puts ”=== Round $r : worst slack = $worst_slack ===”    compile_ultra -no_autoungroup -gate_clock -scan -incremental -timing   # ICG 单元在 compile 后才存在，需要重新施加门控检查余量    apply_icg_margin}
```

### 3.10.3 时钟门控样式

```
set_clock_gating_style \
    -sequential latch \    -positive_edge_logic {integrated} \    -control_point before \    -control_signal scan_enable \    -max_fanout 32 \    -minimum_bitwidth 4
```

| 参数 | 含义 |
| --- | --- |
| `-sequential latch` | 用锁存器做门控（避免毛刺） |
| `-positive_edge_logic integrated` | 用集成 ICG 单元（推荐） |
| `-control_point before` | 测试使能信号在 ICG 之前合并 |
| `-minimum_bitwidth 4` | 少于 4 bit 的寄存器不门控（避免开销大于收益） |

ICG 时序余量：DC 插入的 ICG，其 enable 端 setup 需要额外余量，因为库默认值往往很松：

```
proc apply_icg_margin {} {
    set icgs [get_cells -hierarchical -quiet \              -filter {is_hierarchical == false && defined(clock_gating_integrated_cell)}]    if {[sizeof_collection $icgs] == 0} { return }    set en_pins [get_pins -quiet -of_objects $icgs -filter ”name == E”]    set_clock_gating_check -setup 0.100 $en_pins    puts ”INFO: ICG margin applied on [sizeof_collection $en_pins] pins”}
```

### 3.10.4 优化选项取舍

| 选项 | 作用 | 何时用 |
| --- | --- | --- |
| `-no_autoungroup` | 保留层次 | 需要 debug / ECO / 层次化 PnR |
| `-gate_clock` | 插 ICG | 几乎总是 |
| `-scan` | 插扫描 | 需要 DFT |
| `-timing` | 时序优先 | 时序紧张 |
| `-area` | 面积优先 | 面积紧张、时序宽松 |
| `-power` | 功耗优先 | 低功耗设计 |
| `-retime` | 寄存器重定时 | 组合逻辑过深，可打散路径 |
| `-incremental` | 增量 | 多轮迭代 |

### 3.10.5 编译后处理

```
# 唯一化（消除同名不同逻辑的模块）
set uniquify_naming_style ”${TOP_MODULE}_%s_%d”uniquify -force # 命名规则（保证网表可被 PnR / LVS 正确解析）define_name_rules change_bus_naming_style \    -target_bus_naming_style ”%s\[%d\]” -preserve_struct_portschange_names -rules change_bus_naming_style -hierarchy
```

---

## 3.11 阶段 7：时序 / 面积 / 功耗分析

### 3.11.1 标准报告集

```
report_qor                          > $REPORT_DIR/qor.rpt
report_timing -max_paths 100        > $REPORT_DIR/timing.rptreport_timing -loops -max_paths 10  > $REPORT_DIR/timing_loop.rptreport_constraint -all_violators    > $REPORT_DIR/constraints.rptreport_area -hierarchy              > $REPORT_DIR/area.rptreport_area -designware             > $REPORT_DIR/area_dw.rptreport_resources -hierarchy         > $REPORT_DIR/resources.rptreport_clock_gating -style          > $REPORT_DIR/gating_style.rptreport_clock_gating -verbose -ungated >> $REPORT_DIR/gating.rptreport_power                        > $REPORT_DIR/power.rptreport_power -hier -hier_level 2    >> $REPORT_DIR/power.rptreport_threshold_voltage_group      > $REPORT_DIR/vth.rptreport_reference -hierarchy         > $REPORT_DIR/reference.rpt
```

### 3.11.2 关键指标解读

report\_qor输出示例：

```
Timing Path Group 'REG2REG'
  -----------------------------------  Levels of Logic:             22.000  Critical Path Length:         0.951  Critical Path Slack:         -0.032  Critical Path Clk Period:     1.000  Total Negative Slack:        -1.245  No. of Violating Paths:      38.000  -----------------------------------
```

| 指标 | 含义 | 关注点 |
| --- | --- | --- |
| `Critical Path Length` | 数据到达时间（arrival） | 与周期比较 |
| `Critical Path Slack` | 裕量 = required - arrival | 必须 >= 0 |
| `Total Negative Slack (TNS)` | 所有违例路径 slack 之和 | 0 最好；负值越大越难救 |
| `No. of Violating Paths` | 违例路径条数 | 少量可接受，大量说明结构问题 |
| `Levels of Logic` | 关键路径上的单元级数 | 过高说明逻辑太深 |

### 3.11.3 关键路径逐门分析

```
report_timing -from [get_cells u_core/reg_a_reg*] -to [get_cells u_core/reg_b_reg*] \
              -path full_clock_expanded -digits 4 \              > $REPORT_DIR/path_detail.rpt
```

输出示例：

```
Startpoint: u_core/reg_a_reg[3]
  Endpoint:   u_core/reg_b_reg[7]  Path Group: REG2REG  --------------------------------------------------------------------------  Point                                          Incr       Path  --------------------------------------------------------------------------  clock clk (rise edge)                          0.000      0.000  u_core/reg_a_reg[3]/CP (DFFRPQD1)              0.000      0.000 r  u_core/reg_a_reg[3]/Q (DFFRPQD1)               0.032      0.032 f  u_core/U123/ZN (NAND2D1)                       0.015      0.047 r  u_core/U456/Z  (OAI21D4)                       0.012      0.059 f  ...  u_core/reg_b_reg[7]/D (DFFRPQD1)               0.000      0.951 r  data arrival time                                         0.951  data required time                                        0.919  slack (VIOLATED)                                         -0.032
```

> 用 `-digits 4`：默认只报 2 位小数，无法辨认 10~20 ps 的差异。

### 3.11.4 时序违例的排查顺序

```
1. 是不是约束错了？
   +-- report_clock        检查时钟定义   +-- report_timing_requirements  检查 false_path / multicycle   +-- check_timing        检查未约束端点        v2. 是不是结构问题？   +-- Levels of Logic > 20 -> 逻辑太深，考虑打拍 / retime   +-- 路径跨越多级 hierarchy -> 考虑 ungroup 或物理分组   +-- 路径经过大扇出网络 -> 考虑复制驱动 / 缓冲        v3. 是不是库/单元选择问题？   +-- 是否用了低驱动单元（D1）-> 允许更大驱动   +-- 是否 Vt 用错 -> 关键路径允许 LVT   +-- 是否被 dont_use 限制了选择        v4. 是不是物理因素（综合阶段看不到）？   +-- 需要进 PnR 后用真实寄生参数判断
```

### 3.11.5 面积与功耗

```
# 面积构成
report_area -hierarchy > area.rpt#   Combinational Area / Noncombinational Area / Buf-Inv Area / Macro Area # 功耗构成report_power -hier#   Switching Power（翻转）#   Internal Power（短路）#   Leakage Power（漏电） # 用真实翻转率（需要 VCD/SAIF）read_vcd -strip_path tb/dut ./sim.dump.vcdreport_power -analysis_effort high
```

---

## 3.12 阶段 8：DFT 插入

### 3.12.1 DFT 约束

```
# 测试模式端口
set_dft_signal -view existing_dft -type ScanDataIn  -port scan_inset_dft_signal -view existing_dft -type ScanDataOut -port scan_outset_dft_signal -view existing_dft -type ScanEnable  -port scan_en  -active_state 1set_dft_signal -view existing_dft -type ScanClock   -port clk      -timing {45 55}set_dft_signal -view existing_dft -type Reset       -port rst_n    -active_state 0 # 扫描链配置set_scan_configuration -chain_count  8 \                       -style        multiplexed_flip_flop \                       -clock_mixing mix_clocks create_test_protocoldft_drc > $REPORT_DIR/dft_drc.rpt # 插入扫描链insert_dft # 插入后再优化（修复 DFT 引入的时序问题）compile_ultra -incremental -scan
```

### 3.12.2 DFT 检查

```
dft_drc -verbose > $REPORT_DIR/dft_drc_post.rpt
report_scan_path -view existing_dft -chain all > $REPORT_DIR/scan_path.rptreport_scan_configuration > $REPORT_DIR/scan_config.rpt
```

必须清零：dft\_drc 中的 violation；扫描链长度不均衡（会影响测试时间）。

---

## 3.13 阶段 9：输出交付物

### 3.13.1 输出脚本

```
#---------------------------------------------------------------
# 1. 形式验证用 SVF（记录所有优化，Formality 依赖它）#---------------------------------------------------------------set_svf -off                   ; # 先关闭file copy -force $SVF_FILE $OUTPUT_DIR/${TOP_MODULE}.svf #---------------------------------------------------------------# 2. 门级网表#---------------------------------------------------------------write -format verilog -hierarchy -output $OUTPUT_DIR/${TOP_MODULE}.vwrite -format ddc     -hierarchy -output $OUTPUT_DIR/${TOP_MODULE}.ddc #---------------------------------------------------------------# 3. 约束（交给 PnR）#---------------------------------------------------------------write_sdc $OUTPUT_DIR/${TOP_MODULE}.sdcwrite_sdf $OUTPUT_DIR/${TOP_MODULE}.sdf      ; # 门级仿真用 #---------------------------------------------------------------# 4. 寄生/物理信息（部分流程需要）#---------------------------------------------------------------write_parasitics -format spef -output $OUTPUT_DIR/${TOP_MODULE}.spef #---------------------------------------------------------------# 5. 其他#---------------------------------------------------------------write_script -output $OUTPUT_DIR/${TOP_MODULE}.constr.tcl
```

### 3.13.2 交付物清单

| 文件 | 用途 | 交给谁 |
| --- | --- | --- |
| `<top>.v` | 门级网表 | PnR、门级仿真、LVS |
| `<top>.ddc` | DC 数据库 | 后续 DC 增量、Debug |
| `<top>.sdc` | 时序约束 | PnR、PT |
| `<top>.svf` | 优化记录 | Formality |
| `<top>.sdf` | 延时标注 | 门级仿真 |
| `<top>.spef` | 寄生参数（若有） | PT |
| `qor.rpt` / `timing.rpt` | 综合报告 | 评审 |
| `area.rpt` / `power.rpt` | PPA | 评审 |

### 3.13.3 输出前检查

- `change_names`

  已执行（网表信号名规范）
- `uniquify`

  已执行（无重复模块定义）
- 网表中无 `assign` 环、无 `tri`
- `.sdc`

  能被 `pt_shell` 干净读入（无 "unknown command"）
- 黑盒模块在网表中以空壳形式存在（不是直接删除）

---

## 3.14 阶段 10：形式等价验证

综合会重写逻辑，必须证明网表功能 == RTL。

### 3.14.1 Formality 脚本

```
# fm.tcl
set_app_var search_path ”. $LIB_PATH”set_app_var link_library ”* $LIB_TT $LIB_MEM” #---------------------------------------------------------------# 参考设计（RTL）#---------------------------------------------------------------read_verilog -container r -libname WORK -01 { \    ../rtl/my_design/core.v \    ../rtl/my_design/alu.v \    ../rtl/inc/cells_blackbox.v \}set_top r:/WORK/my_design #---------------------------------------------------------------# 实现设计（网表）#---------------------------------------------------------------read_verilog -container i -libname WORK -01 { \    ./outputs/my_design.v \}set_top i:/WORK/my_design #---------------------------------------------------------------# 读入 SVF（关键！记录 retime / 寄存器复制 / 边界优化）#---------------------------------------------------------------set_svf ./outputs/my_design.svf #---------------------------------------------------------------# 匹配与验证#---------------------------------------------------------------matchverify #---------------------------------------------------------------# 报告#---------------------------------------------------------------report_unmatched_points        > fm_unmatched.rptreport_failing_points          > fm_failing.rptreport_aborted_points          > fm_aborted.rptreport_status                  > fm_status.rptexit
```

### 3.14.2 结果判读

| 状态 | 含义 | 处理 |
| --- | --- | --- |
| `Succeeded` | 等价 | [OK] 通过 |
| `Failing` | 不等价 | [X] 必须修（RTL bug 或 SVF 缺失） |
| `Aborted` | 无法判定（通常是复杂度） | 用 `set_analyze_option` 加强，或手工加 cut point |
| `Unmatched` | RTL/网表寄存器对不上 | 检查 `uniquify`、寄存器复制、SVF |

常见失败原因：

1. SVF 没读或读错 ---- 最常见。`retime`、`uniquify`、`register duplication` 都会改变寄存器结构，没有 SVF 无法证明。
2. RTL 中有不可综合 / 仿真-综合不一致的写法 ---- 如 `initial` 初值。
3. 黑盒不匹配 ---- RTL 侧有实现，网表侧是空壳（或反过来）。
4. X 态处理不同 ---- `casex` 导致的 don't-care 被优化。

---

## 3.15 阶段 11：静态时序 signoff

DC 用的是估算线延迟（wireload 或零线负载），PnR 后必须用真实寄生参数重新做时序。

### 3.15.1 PT 脚本

```
# pt.tcl
set_app_var search_path ”. $LIB_PATH”set_app_var link_path    ”* $LIB_SS $LIB_MEM $LIB_IO”set_app_var sh_enable_page_mode false #---------------------------------------------------------------# 读设计#---------------------------------------------------------------read_verilog ./outputs/my_design.vcurrent_design my_designlink_design #---------------------------------------------------------------# 读约束与寄生#---------------------------------------------------------------read_sdc  ./outputs/my_design.sdcread_parasitics -format spef ./outputs/my_design.spef #---------------------------------------------------------------# 时序分析设置#---------------------------------------------------------------set_operating_conditions -max slow -max_library $LIB_SSset_timing_derate -early 0.95 -late 1.05         ; # OCVset_app_var timing_pocv_enable true              ; # 先进工艺用 POCV# set_app_var timing_pocv_global_variation ... #---------------------------------------------------------------# 分析#---------------------------------------------------------------update_timing -fullcheck_timing   > pt_check_timing.rptreport_timing -delay_type max -max_paths 200 -nworst 5 -digits 4 > pt_setup.rptreport_timing -delay_type min -max_paths 200 -nworst 5 -digits 4 > pt_hold.rptreport_constraint -all_violators > pt_violators.rptreport_qor > pt_qor.rptreport_si_bottleneck > pt_si.rpt                ; # 串扰瓶颈report_noise > pt_noise.rpt                     ; # 噪声/串扰
```

### 3.15.2 signoff 检查项

- Setup：所有 corner（SS/TT/FF）均 >= 0
- Hold：所有 corner 均 >= 0
- Recovery / Removal：复位路径
- Min pulse width：时钟脉宽
- Clock gating setup / hold：ICG enable 端
- Max transition / max cap / max fanout：DRC
- 串扰（SI）：delta delay 与 noise
- 功耗：动态 + 静态（漏电）

### 3.15.3 时序收敛的物理手段（PnR 后）

| 手段 | 针对 | 说明 |
| --- | --- | --- |
| 加大驱动单元尺寸 | setup | size up driver |
| 插入缓冲 | setup（长线） | buffer insertion |
| 换 LVT/ULVT | setup | 牺牲漏电换速度 |
| 缩短走线 | setup | 调整 placement / floorplan |
| 插入延迟单元 | hold | delay cell |
| useful skew | setup + hold | 调整时钟树 |
| 局部重布线 | SI | 增大间距或加屏蔽 |

---

## 3.16 阶段 12：PnR 到 GDS

DC 到此结束。以下由 IC Compiler II（ICC2）或 Innovus 完成。以 ICC2 为例。

### 3.16.1 输入准备

```
# 库设置
set target_library  $LIB_SSset link_library    ”* $LIB_SS $LIB_MEM $LIB_IO” # 物理库（LEF）set tech_file       ./tech/tech.tfset lef_files       [list ./lef/tech.lef ./lef/stdcell.lef ./lef/sram.lef ./lef/io.lef]set mw_reference_library ./mw_lib # 工艺文件read_tech_file      $tech_fileread_lef            $lef_files # 读入综合网表与约束read_verilog        ./outputs/my_design.vcurrent_design      my_designlinkread_sdc            ./outputs/my_design.sdc
```

### 3.16.2 Floorplan

```
# 定义 die / core 面积（由面积估算得来）
initialize_floorplan -die_area  {0 0 1000 1000} \                     -core_area {20 20 980 980} \                     -site      unit # 摆放 IOplace_pins -self # 摆放 macro（SRAM 等）place_macro -macro_name sram_inst -location {100 100} # 电源规划create_power_straps -direction vertical -start_at 10 -pitch 50 -width 2 -layer M5create_power_straps -direction horizontal -start_at 10 -pitch 50 -width 2 -layer M6
```

Floorplan 决定成败：macro 位置、电源网格、pin 分配不合理，后面 CTS 和 Route 无法收敛。

### 3.16.3 Placement

```
place_opt
# 检查report_congestion  > congestion.rptreport_timing      > timing_place.rptcheck_legality
```

### 3.16.4 CTS（时钟树综合）

```
set_clock_tree_options -target_skew      0.050 \
                       -max_transition   0.100 \                       -buffer_list      {CLKBUF_X2 CLKBUF_X4 CLKBUF_X8} \                       -layer_list       {M4 M5} clock_optreport_clock_tree -summary > cts.rptreport_timing              > timing_cts.rpt
```

CTS 后必须重新 report\_timing，因为时钟延迟被真实化了（不再 ideal）。

### 3.16.5 Routing

```
route_auto
route_opt          ; # 布线后优化（修复 SI、时序） report_timing      > timing_route.rptreport_congestion  > congestion_route.rptcheck_routes       > routes_check.rpt
```

### 3.16.6 输出 GDS

```
# 提取寄生参数
extract_rcwrite_parasitics -format spef -output my_design.spef # 时序签核report_timing -delay_type max > final_setup.rptreport_timing -delay_type min > final_hold.rptreport_constraint -all_violators > final_violators.rpt # 输出网表（带真实布局信息）write_verilog -pg my_design.pg.vwrite_sdc     my_design.sdcwrite_def     my_design.def #---------------------------------------------------------------# 输出 GDS#---------------------------------------------------------------write_gds -layer_map ./tech/layer.map \          -output    ./output/my_design.gds
```

GDS 生成的关键：

1. `layer.map`

   （layer map file）必须与 foundry 提供的层号一致，否则 stream out 出来的版图层号错乱。
2. 所有 cell（标准单元、SRAM、IO）的 GDS 必须齐全，缺一个就无法 stream out。
3. FILL / DECAP / 边框（seal ring）在 stream out 前补齐。

---

## 3.17 阶段 13：物理验证与签核

### 3.17.1 DRC（Design Rule Check）

```
# Calibre 为例
calibre -drc -hier -64 drc.runset
```

检查项：最小宽度、最小间距、最小面积、密度（density）、天线规则等。必须 0 violation。

### 3.17.2 LVS（Layout vs Schematic）

```
calibre -lvs -hier -64 lvs.runset
```

比对 GDS 提取的网表与综合/PnR 网表是否一致。必须 clean。

常见 LVS 失败原因：

- 电源/地未正确连接（`VDD` / `VSS` 未全局化）
- 缺少衬底/阱接触（tap cell）
- 单元缺失或重复
- 文本标签（label）缺失导致端口无法识别

### 3.17.3 天线检查（Antenna）

```
calibre -drc -hier -64 antenna.runset
```

金属刻蚀时积累的电荷会击穿栅氧。解决：插入 antenna diode、或用跳层（layer hopping）打断长金属。

### 3.17.4 ERC（Electrical Rule Check）

检查电源网络完整性：IR drop、EM（电迁移）、浮空栅、阱连接。

### 3.17.5 签核清单

| 项目 | 工具 | 通过标准 |
| --- | --- | --- |
| DRC | Calibre / PVS | 0 violation |
| LVS | Calibre / PVS | clean |
| ANT | Calibre | 0 violation |
| ERC | Calibre | 0 violation |
| Setup timing | PrimeTime | WNS >= 0，TNS = 0 |
| Hold timing | PrimeTime | WNS >= 0 |
| IR drop | RedHawk / Voltus | < 阈值（通常 5% VDD） |
| EM | RedHawk / Voltus | 电流密度 < 限值 |
| Power | PrimeTime PX | 满足功耗预算 |
| Formal | Formality | all succeeded |

### 3.17.6 Tapeout

所有检查通过后，把最终 GDS + 相关文档提交 foundry。同时归档：

- GDS（含所有层）
- 网表、SDC、SPEF
- 各阶段报告
- 版本与配置记录（保证可复现）

---

## 3.18 常见问题排查

### 3.18.1 综合阶段

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| `Unresolved reference` | 模块找不到 | 检查 `file_list`、路径、`+define+` |
| `Latch inferred` | 组合逻辑分支不全 | 补 `default` 或默认赋值 |
| 时序大量违例（TNS 很大） | 约束过紧 / 逻辑过深 | 先查 `check_timing`，再看 `Levels of Logic` |
| 面积暴涨 | 约束过紧导致大量 size up | 放宽周期，或限制最大驱动 |
| 网表里出现 `assign` 环 | 组合环 | 查 `report_timing -loops` |
| Formality `Unmatched` | 缺 SVF | 确认 `set_svf` 在 `compile` 前打开 |
| 综合跑了很久不结束 | 大设计 + 少核 | 提高 `-max_cores`；拆分 hierarchy |

### 3.18.2 signoff 阶段

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| DC 时序过、PT 不过 | DC 线延迟估算乐观 | 综合阶段留 10~20% 余量 |
| Setup 过、hold 不过 | CTS skew / OCV | 调 CTS 目标 skew；hold fix |
| 局部热点 IR drop | 电源网格不足 | 加密 strap、加宽金属 |
| SI 违例 | 相邻线耦合 | 增大间距、加 shield、换层 |
| LVS 不过 | 电源连接 / tap cell | 检查 global net、补 tap |

### 3.18.3 单位陷阱（新手常犯）

Synopsys 默认时间单位是 ns，电容单位是 pF。所有 SDC 数字都按这两个单位。

```
# 若库用 ps，需要在 SDC 前统一
set_units -time ns -capacitance pF
```

而且DC 报告默认只显示 2 位小数，10~20 ps 的差异看不出来：

```
report_timing -digits 4          ;
 # 报 4 位小数# 或全局设置set_app_var report_default_significant_digits 4
```

---

## 3.19 附录 A：完整脚本模板

### 3.19.1 A.1 syn/scripts/main.tcl（可直接改用）

```
#===============================================================
# DC Synthesis Main Script#===============================================================#---------------- 用户配置 ----------------set TOP_MODULE    my_designset RTL_FILE_LIST ../file_listset INC_DIR       ../../rtl/incset SDC_FILE      ../sdc/my_design.syn.sdcset CLOCK_PERIOD  1.000set CLOCK_UNCERT  0.050set IO_DLY_RATIO  0.30set MAX_CORE      8set MULTI_ROUND   3#---------------- 结果目录 ----------------set DATE_TIME  [clock format [clock seconds] -format ”%Y%m%d_%H%M%S”]set RESULT_DIR ./RESULTSset REPORT_DIR $RESULT_DIR/$DATE_TIME/reportsset OUTPUT_DIR $RESULT_DIR/$DATE_TIME/outputsfile mkdir $REPORT_DIRfile mkdir $OUTPUT_DIR#---------------- 环境 ----------------set_host_options -max_cores $MAX_COREremove_design -alldefine_design_lib WORK -path ./WORKset_app_var hdlin_auto_save_templates trueset_app_var verilogout_no_tri trueset_app_var report_default_significant_digits 4#---------------- 库 ----------------source ./lib_setup.tclset target_library   $LIB_TTset link_library     [concat * $LIB_TT $LIB_MEM $LIB_IO]set synthetic_library {dw_foundation.sldb}set link_library     [concat $link_library $synthetic_library]#---------------- SVF（Formality 用） ----------------set SVF_FILE $OUTPUT_DIR/${TOP_MODULE}.svfset_svf $SVF_FILE#---------------- 读 RTL ----------------lappend search_path ./ $INC_DIRanalyze -vcs ”+define+SYNTHESIS -f $RTL_FILE_LIST” -format sverilogelaborate $TOP_MODULEcurrent_design $TOP_MODULElink#---------------- 约束 ----------------source -echo -verbose $SDC_FILEset_operating_conditions -max $OPCONDset_wire_load_mode enclosedset_driving_cell -lib_cell $DRV_CELL -pin Z -from_pin I \                 [remove_from_collection [all_inputs] [get_ports clk]]set_load $OUT_LOAD [all_outputs]set_max_fanout 30 [current_design]set_max_transition 0.2 [current_design]set_max_area 0set_critical_range 0.0 [current_design]set_fix_multiple_port_nets -all -buffer_constants#---------------- 路径分组 ----------------group_path -name REG2REG -from [all_registers -clock_pins] -to [all_registers -data_pins]group_path -name IN2REG  -from [all_inputs]                -to [all_registers -data_pins]group_path -name REG2OUT -from [all_registers -clock_pins] -to [all_outputs]group_path -name IN2OUT  -from [all_inputs]                -to [all_outputs]#---------------- 时钟门控样式 ----------------set_clock_gating_style -sequential latch \                       -positive_edge_logic {integrated} \                       -control_point before \                       -control_signal scan_enable \                       -max_fanout 32 \                       -minimum_bitwidth 4#---------------- 约束自检 ----------------check_timing > $REPORT_DIR/check_timing.rptcheck_design > $REPORT_DIR/check_design.rpt#---------------- 编译 ----------------compile_ultra -no_autoungroup -gate_clock -scanfor {set r 2} {$r <= $MULTI_ROUND} {incr r} {    set worst [lindex [lsort -real -increasing \                [get_attribute [get_timing_paths -max_paths 1] slack]] 0]    if {$worst > -0.01} { break }    set_critical_range [expr 0.01 - $worst] [current_design]    puts ”=== Round $r : worst slack = $worst ===”    compile_ultra -no_autoungroup -gate_clock -scan -incremental -timing}#---------------- 后处理 ----------------set uniquify_naming_style ”${TOP_MODULE}_%s_%d”uniquify -forcedefine_name_rules change_bus_naming_style \    -target_bus_naming_style ”%s\[%d\]” -preserve_struct_portschange_names -rules change_bus_naming_style -hierarchy#---------------- 报告 ----------------report_qor                       > $REPORT_DIR/qor.rptreport_timing -max_paths 100 -digits 4 > $REPORT_DIR/timing.rptreport_constraint -all_violators > $REPORT_DIR/constraints.rptreport_area -hierarchy           > $REPORT_DIR/area.rptreport_power                     > $REPORT_DIR/power.rptreport_clock                     > $REPORT_DIR/clocks.rptreport_clock_gating -style       > $REPORT_DIR/gating.rpt#---------------- 输出 ----------------set_svf -offwrite -format verilog -hierarchy -output $OUTPUT_DIR/${TOP_MODULE}.vwrite -format ddc     -hierarchy -output $OUTPUT_DIR/${TOP_MODULE}.ddcwrite_sdc  $OUTPUT_DIR/${TOP_MODULE}.sdcwrite_sdf  $OUTPUT_DIR/${TOP_MODULE}.sdfputs ”=== DONE : $DATE_TIME ===”exit
```

### 3.19.2 A.2 syn/sdc/my\_design.syn.sdc

```
#===============================================================
# SDC : synthesis constraints#===============================================================set clk_period 1.000 #---------------- 时钟 ----------------create_clock -name clk -period $clk_period \             -waveform [list 0 [expr $clk_period*0.5]] [get_ports clk]create_clock -name clk_virt -period $clk_period \             -waveform [list 0 [expr $clk_period*0.5]] set_clock_uncertainty -setup 0.050 [all_clocks]set_clock_uncertainty -hold  0.000 [all_clocks]set_clock_transition 0.050 [all_clocks]set_clock_latency 0 [all_clocks] #---------------- IO ----------------set_input_delay  -clock clk_virt -max [expr $clk_period*0.3] \                 [remove_from_collection [all_inputs] [get_ports clk]]set_output_delay -clock clk_virt -max [expr $clk_period*0.3] [all_outputs] #---------------- 时序例外 ----------------set_false_path -from [get_ports test_mode]set_false_path -from [get_ports scan_en]set_false_path -from [get_ports rst_n] set_clock_groups -asynchronous -group [get_clocks clk] #---------------- 复位 ----------------set_false_path -from [get_ports rst_n] -to [all_registers -async_reset_pins]
```

---

## 3.20 附录 B：检查清单

### 3.20.1 B.1 综合前

- RTL Lint 干净（无 latch / 多驱动 / 组合环）
- 功能仿真与覆盖率达标
- 库文件版本与工具版本兼容（CCS + LVF）
- `file_list`

  完整，无缺失模块
- 黑盒模块已标注
- SDC 已 review（尤其是时序例外）

### 3.20.2 B.2 综合后

- `check_timing`

  无 `no_clock` / `unconstrained_endpoints`
- `check_design`

  无 unresolved reference
- WNS >= 0（或已知违例原因）
- `Levels of Logic`

  合理（一般 < 20）
- 无 inferred latch
- LVT 占比在预算内
- ICG 覆盖率合理
- `uniquify`

  / `change_names` 已执行
- SVF 已保存

### 3.20.3 B.3 交付 PnR 前

- Formality 通过（all succeeded）
- 网表可被 PnR 工具读入
- SDC 可被 PT 干净读入
- `report_reference`

  中无意外单元
- 面积在预算内
- 功耗在预算内

### 3.20.4 B.4 PnR 后

- CTS 后 skew 达标
- Route 后无 DRC
- Setup / Hold 全 corner 通过
- SI / noise 通过
- IR drop / EM 通过
- DRC / LVS / ANT / ERC 全 clean
- 最终 GDS 层号正确
- 归档完整（GDS + 网表 + 约束 + 报告 + 配置）

---

## 3.21 结语

三个最容易翻车的地方：

1. 约束写错（尤其时序例外）---- 综合"通过"了，硅后不工作。所有 `false_path` / `multicycle_path` 必须逐条 review 并留文档。
2. DC 通过 != 硅上通过 ---- DC 用估算线延迟，PnR 后真实寄生会多出 10~25% 延迟。综合阶段必须留余量。
3. Formality 与 LVS 不能省 ---- 综合优化的合法性、版图与网表的一致性，只有这两步能证明。

---
