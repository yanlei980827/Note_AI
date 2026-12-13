<!-- toc-start -->

# 目录

[1. Synopsys VIP的安装使用](#1-synopsys-vip的安装使用)  
　　[1.1 文件和环境准备](#11-文件和环境准备)  
　　[1.2 安装及运行example](#12-安装及运行example)  
[2. 聊聊 uvm_callback：VIP 不让你改源码？给它打个补丁就行](#2-聊聊-uvm_callbackvip-不让你改源码给它打个补丁就行)  
　　[2.1 写在最前](#21-写在最前)  
　　[2.2 callback 是怎么转起来的](#22-callback-是怎么转起来的)  
　　[2.3 挂载和摘除：补丁按实例贴，也按实例撕](#23-挂载和摘除补丁按实例贴也按实例撕)  
　　[2.4 error injection：callback 最经典的主场](#24-error-injectioncallback-最经典的主场)  
　　[2.5 覆盖率拓展：不改 VIP，也能补它的边角](#25-覆盖率拓展不改-vip也能补它的边角)  
　　[2.6 callback 翻车现场速查](#26-callback-翻车现场速查)  
　　[2.7 写在最后](#27-写在最后)  
[3. 分享一套开源 UVM VIP，AXI/APB 可以直接上手](#3-分享一套开源-uvm-vipaxiapb-可以直接上手)  
　　[3.1 新思axi vip集成冒烟 | 付费文章](#31-新思axi-vip集成冒烟-付费文章)  
[4. Synopsys VC VIP AXI UVM 用户指南·学习笔记（1）· 第1章 ~ 第2章](#4-synopsys-vc-vip-axi-uvm-用户指南学习笔记1-第1章-第2章)  
　　[4.1 引言（Introduction）](#41-引言introduction)  
　　　　[4.1.1 引言（Introduction）](#411-引言introduction)  
　　　　[4.1.2 前置条件（Prerequisites）](#412-前置条件prerequisites)  
　　　　[4.1.3 参考文献（References）](#413-参考文献references)  
　　　　[4.1.4 产品概览（Product Overview）](#414-产品概览product-overview)  
　　　　[4.1.5 语言与方法学支持（Language and Methodology Support）](#415-语言与方法学支持language-and-methodology-support)  
　　　　[4.1.6 支持的特性（Features Supported）](#416-支持的特性features-supported)  
　　　　[4.1.7 不支持的特性（Features Not Supported）](#417-不支持的特性features-not-supported)  
　　[4.2 安装与设置（Installation and Setup）](#42-安装与设置installation-and-setup)  
　　　　[4.2.1 硬件要求（Verifying the Hardware Requirements）](#421-硬件要求verifying-the-hardware-requirements)  
　　　　[4.2.2 软件要求（Verifying Software Requirements）](#422-软件要求verifying-software-requirements)  
　　　　[4.2.3 安装前准备（Preparing for Installation）](#423-安装前准备preparing-for-installation)  
　　　　[4.2.4 下载与安装（Downloading and Installing）](#424-下载与安装downloading-and-installing)  
　　　　[4.2.5 安装之后（What's Next?）](#425-安装之后whats-next)  

<!-- toc-end -->

---

# 1. Synopsys VIP的安装使用

> 来源：https://mp.weixin.qq.com/s/EdWrZOPTJ7ZgcvIBt0QTTg
> 作者：geoege
> update 2026/10/25 12 : 54

总结下vip的安装使用，这里以axi为示例，其他vip的使用方法一样。

## 1.1 文件和环境准备

    Synopsys VIP一般为.run文件形式 ，VIP文件为vip\_amba\_svt\_R-2020.12.run。vip版本为T-2022.06，有建议说VIP版本不能晚于VCS版本。

## 1.2 安装及运行example

    1. 在.bashrc中增加 ：

      export DESIGNWARE\_HOME=/home/synopsys/vc\_vip

这个路径是vip的安装位置，可以根据需要进行修改，一般不建议改动。我使用的是《芯王国》2022版本的eda环境，可以根据自己的情况进行修改。

2.运行(./vip\_amba\_svt\_O-2018.09.run )文件，完成后会在vc\_vip文件夹中出现bin和vip文件夹；

3.在需要跑example的位置，安装自带的example, 如amba\_vip\_module/

在amba\_vip\_module文件夹下运行：

$DESIGNWARE\_HOME/bin/dw\_vip\_setup -path ./-e amba\_svt/tb\_axi\_svt\_uvm\_basic\_sys -svtb

经过这样三步vip就已经安装完毕，并且在3步骤的路径下就可以跑vip的example了，在example目录下运行tb:

make USE\_SIMULATOR=vcsvlog random\_test WAVES='fsdb'

要在Verdi中看代码，需要在vcs的编译选项中增加-kdb，具体操作：在仿真目录下的vcs\_build\_options中增加-kdb：

![](Synopsys_VIP_AI_assets/image-0001.png)

跑完之后，输入以下来看波形：

verdi -ssf test\_top.fsdb -dbdir ./output/simvcssvlog.daidir/

至于如何将vip移植到自己的验证环境中，后面会再手把手更新一篇。

---

# 2. 聊聊 uvm_callback：VIP 不让你改源码？给它打个补丁就行

> 来源：https://mp.weixin.qq.com/s/yVSMsJgaMwNpzlPReOSu7g
> 作者：芯中的视界
> update 2026/11/29 10 : 50
> **已截图**

![](Synopsys_VIP_AI_assets/image-0002.jpg)

uvm\_callback，给 VIP 打补丁

> VIP 的行为不符合你的预期，又改不了它的源码——这是每个用商业 VIP 的验证工程师都会撞上的墙。uvm\_callback 就是翻过去的那架梯子：不改它一行代码，运行时在它预留的钩子上挂一段你自己的逻辑，error injection、覆盖率拓展，都靠这一手。

## 2.1 写在最前

场景应该不陌生：买回来或复用的 VIP，driver 驱动得好好的，但你就是想让某一个包的 CRC 错一次，看 DUT 的错误处理走没走对。直接改 VIP 源码？不可能——商业 VIP 加密、第三方交付、下次升级还得重新打一遍，哪条都堵死。

uvm\_callback 就是给这个局面准备的：VIP 作者在关键位置留一个「钩子」，你在运行时把自己的代码挂上去，它执行到钩子时就会回头调你这一段。源码一行没改，行为被你在运行中改了。

这篇讲四件事：

1、callback 机制到底怎么转起来？

2、怎么往组件上挂和摘？

3、error injection 怎么用它落地？

4、覆盖率怎么靠它补边角？

## 2.2 callback 是怎么转起来的

先别急着抄代码，把机制想明白。

callback 本质上是 VIP 作者和 VIP 使用者之间的一个约定：我在这些点留空钩子，你想插手就在这些点塞代码。这个约定拆成 4 个零件，缺一个都转不起来。

![](Synopsys_VIP_AI_assets/image-0003.jpg)

driver 留了 hook，运行时挂上你的 callback 类，源码一行没改

第一个零件是callback基类。它 extends uvm\_callback，里面定义一堆 virtual 的空方法——每个方法就是一个将来可能被调用的钩子。方法是空的、是 virtual 的，意思很明白：默认什么都不干，等着你来 override。

```
class spi_driver_cbs extends uvm_callback;
  `uvm_object_utils(spi_driver_cbs)  function new(string name = "spi_driver_cbs");    super.new(name);  endfunction  // 空钩子：默认什么都不做，等子类 override  virtual task pre_drive(spi_transaction tr);  endtask  virtual function void post_drive(spi_transaction tr);  endfunctionendclass
```

第二个零件是`uvm\_register\_cb。VIP 的组件（比如 driver）在类里用这组宏把自己和上面那类 callback 登记到一起，相当于告诉 UVM：「我这个组件接受 spi\_driver\_cbs 这类补丁」。没有这句登记，后面挂载就是白费。

第三个零件是`uvm\_do\_callbacks。VIP 作者在它认为你可能想插手的地方，写上这组宏。driver 每跑到这一行，就会把所有挂在它身上的 callback 挨个调一遍对应的方法。这就是钩子的「触发点」——VIP 作者把钩子打在 drive 之前，你就能在包上总线前动手脚。

第四个零件是 uvm\_callbacks#(T,CB)::add / delete 。轮到你这个 test 出场：在 build\_phase 或 run 开始时，用 add 把你写好的 callback 实例挂到某个具体的 driver 上；不需要了就 delete 摘掉。挂载是运行时的、按实例的——这是它最值钱的地方，后面详说。

```
// VIP 侧：driver 里登记 + 留钩子
class spi_driver extends uvm_driver #(spi_transaction);  `uvm_component_utils(spi_driver)  `uvm_register_cb(spi_driver, spi_driver_cbs)   // 零件二：登记  task run_phase(uvm_phase phase);    spi_transaction tr;    forever begin      seq_item_port.get_next_item(tr);      `uvm_do_callbacks(spi_driver, spi_driver_cbs, pre_drive(tr))  // 零件三：触发钩子      drive_transaction(tr);      seq_item_port.item_done();    end  endtaskendclass

// test 侧：挂上你的 callbackclass error_test extends uvm_test;  function void build_phase(uvm_phase phase);    super.build_phase(phase);    // 零件四：往这个 driver 实例上挂一个我的 callback    uvm_callbacks #(spi_driver, spi_driver_cbs)::add(        env.agent.driver, my_cb);  endfunctionendclass
```

这四个零件里，前三个是 VIP 作者预埋的，最后一个是你的。所以用不用得上callback，前提是 VIP 作者确实留了钩子。商业 VIP 一般会留——这是它卖给你「可定制」的卖点之一；要是你用的 VIP 一个钩子都没留，那 callback 这条路对它就是关着的，得另想办法。

## 2.3 挂载和摘除：补丁按实例贴，也按实例撕

callback 和 factory override 最大的区别，在于作用的粒度。factory 的override是「换类型」，一换全环境同类型组件都换，是编译期的、全局的。callback 的 add 是「贴补丁」，贴在某个具体实例上，运行时才生效。

看 add 的第一个参数就懂了——它接受一个具体组件的句柄。你可以只往 env.agent0.driver 上贴，env.agent1.driver 干干净净不受影响。同一个 VIP 类型，两个实例，一个注错一个正常，互不干扰。这种「只对这个 driver 生效」的精度，是 override 给不了的。

还有 delete。补丁不是贴上去就撕不下来的胶布，它是磁吸的。你可以在跑到一半时 delete 摘掉，再换个 callback add 上去，同一个仿真里切换行为。比如前 1000 个包正常跑，第 1001 个包挂上 error injection 打一针，打完摘掉恢复正常——这种「打到一半变行为」的花活，靠 add/delete 的运行时切换就能做

```
task run_phase(uvm_phase phase);
  phase.raise_objection(this);  // 先跑一段正常流量  repeat (1000) send_normal_traffic();  // 中途挂上 error injection，只贴 agent0 的 driver  uvm_callbacks #(spi_driver, spi_driver_cbs)::add(      env.agent0.driver, err_cb);  send_one_packet();          // 这个包被打针  // 打完摘掉，恢复干净  uvm_callbacks #(spi_driver, spi_driver_cbs)::delete(      env.agent0.driver, err_cb);  repeat (1000) send_normal_traffic();  // 后面又正常了  phase.drop_objection(this);endtask
```

一句话记这个区别：override 是出厂就换了个零件，callback是运行时往现有零件上贴了张便签。便签想贴哪张贴哪张，想撕就撕，VIP 本体纹丝不动。

## 2.4 error injection：callback 最经典的主场

讲清楚了机制，来看它最值钱的用途。验证一个 DUT 的错误处理逻辑，最大的难题从来不是「正常流量对不对」——那是 scoreboard 的活——而是「错误来了 DUT 接不接得住」。错误不会自己从天上掉下来，得有人往包里注入。VIP 按协议规规矩矩发包，从不犯错；让包出错，就得靠 callback 在钩子点改包。

![](Synopsys_VIP_AI_assets/image-0004.jpg)

正常流量里翻转 1 个 bit，只有这个 test 看见错误

套路是固定的：写一个 callback 子类，override 那个会在驱动前被调用的钩子，在方法体里对传进来的 transaction 动手——翻转一个 bit、改坏 CRC、塞进非法字段。因为钩子打在 pre\_drive，你改完的包接着就被 driver 驱上总线，DUT 收到的就是一个带错的包。

```
class spi_error_cb extends spi_driver_cbs;
  `uvm_object_utils(spi_error_cb)  int error_count = 0;  function new(string name = "spi_error_cb");    super.new(name);  endfunction  // override 那个空钩子：driver 驱动前会调到这里  virtual task pre_drive(spi_transaction tr);    if (should_inject()) begin      tr.data[3] = ~tr.data[3];   // 翻转第 3 位      tr.corrupt_crc = 1;          // 顺便把 CRC 标坏      error_count++;      `uvm_info("ERR_INJ", $sformatf(        "injected bit-flip, count=%0d", error_count), UVM_MEDIUM)    end  endtask  function bit should_inject();    return ($urandom_range(0,99) < 5);  // 5% 概率注错  endfunctionendclass
```

注意整个链条里你碰了什么、没碰什么：你写了 spi\_error\_cb，override 了钩子方法；你在 test 里 add 挂载。VIP 的 driver源码、spi\_driver\_cbs 基类，一个字节都没改。这就是「打补丁」三个字的分量——补丁是外挂的，原系统完好。

真实项目里这套比上面的玩具更讲究。DVCon 上有篇论文专门讲子系统级 UVM 平台怎么做 error injection：他们把注错策略封装成一个独立对象，callback 只是个壳，真正决定「这次注不注、注哪种错」的逻辑收在那个策略对象里，callback 运行时把这个对象读进来[3]。这样做的好处是注错策略能集中管理、跨 test 复用，而不是散在一堆 callback 里各写各的。商业 VIP 也顺着这个思路给钩子，比如 Synopsys 的 PCIe VIP 就有专门的 exception list 机制让你挂 callback 注入协议错误。思路都一样：钩子是 VIP 留的门，error injection 是你从门里递进去的那张纸条。

## 2.5 覆盖率拓展：不改 VIP，也能补它的边角

callback 的另一只手是覆盖率。VIP 自带的 covergroup 是按协议通用情况打的，但你的 DUT 总有自己的边角场景——某个特定寄存器配置下的时序、某种异常恢复路径——VIP 作者不知道你的 DUT 长这样，自然不会替你打这些点。

![](Synopsys_VIP_AI_assets/image-0005.jpg)

在钩子里补打 VIP 没覆盖的边角 bin，不用改 VIP

没有 callback，你想补这些覆盖点就得改 VIP 的 monitor 或 driver 加 covergroup，又回到改源码那条死路。有了 callback，思路就顺了：在钩子里拿到 transaction，往你自己的 covergroup 里 sample。钩子在驱动完成或监测到包时触发，正好是你想采样协议行为的时机。

```
class spi_cov_cb extends spi_driver_cbs;
  `uvm_object_utils(spi_cov_cb)  // 我自己的 covergroup：专打 VIP 没覆盖的边角  covergroup corner_cg;    cp_mode:    coverpoint cur_tr.mode {      bins cpha1_cpol1 = {2'b11};   // 我的 DUT 独有的模式组合    }    cp_back2back: coverpoint cur_tr.gap {      bins zero_gap = {0};          // 背靠背无间隔，VIP 没打这个    }    cross cp_mode, cp_back2back;  endgroup  spi_transaction cur_tr;  function new(string name = "spi_cov_cb");    super.new(name);    corner_cg = new();  endfunction  virtual function void post_drive(spi_transaction tr);    cur_tr = tr;    corner_cg.sample();   // 钩子里采样，VIP 一行没改  endfunctionendclass
```

这样一来，VIP 自带的覆盖率照收，你的边角 bin 靠 callback 补上，两份合在一起才是完整的覆盖闭环。关键是全程没动 VIP——它哪天升级了，你的 callback 和 covergroup 原样保留，重新挂上就能用。这种「我的东西和 VIP 解耦」的隔离性，正是 callback 比「改源码」高出一头的地方。

## 2.6 callback 翻车现场速查

机制不复杂，但坑都藏在「以为会调、其实没调」里。callback 出问题最常见的症状不是报错，而是你的钩子安安静静地一次都没被调到——仿真跑完一片绿，你以为注错生效了，其实 callback 压根没挂上。下面这张表收了几个高频翻车点。

| 症状 | 病根 | 怎么破 |
| --- | --- | --- |
| 钩子一次没被调 | VIP 没写 `uvm\_register\_cb 登记 | 查 VIP 源码有没有这句；没有就是没留门，换路子 |
| 钩子没被调 | add 挂错了实例句柄 | 打印句柄确认挂的是跑流量的那个 driver |
| 钩子没被调 | callback 基类和 VIP 注册的不是一类 | add 的 CB 类型必须和 `uvm\_register\_cb 里那对得上 |
| 注错没生效 | 在 hook 里改了 tr 的副本 | 确认钩子传的是引用，直接改传进来的那个 tr |
| 仿真变慢 | 挂了一长串 callback，每个包都全调一遍 | 精简挂载数量，不用的及时 delete |
| 行为串台 | 上一个 test 的 callback 没 delete 干净 | test 收尾把挂的都摘掉，别留给下一个 test |

这里最阴的是前三个——它们都不报错，只是钩子不触发。排查套路也固定：先在钩子方法里加一句 `uvm\_info 打印，跑一次看它出没出来。没出来，就往上查是登记没做、还是挂载句柄不对、还是类型没对上。别在没确认「钩子确实被调了」之前，去怀疑你 override 的逻辑写得对不对——方向反了。

## 2.7 写在最后

uvm\_callback 讲到底就一句话：VIP 作者留门，你递纸条。它解决的是一个非常具体的痛点——东西不让你改，但行为你又想插手。

机制上四个零件：基类留空钩子、组件 `uvm\_register\_cb 登记、hook 点 `uvm\_do\_callbacks 触发、test 用 add/delete 挂载摘除。

用途上两只手：error injection 往包里注错，覆盖率拓展补 VIP 没打的边角。两张牌都不碰 VIP 源码，这就是它比 override 和改源码都高级的地方——解耦，升级无忧。

前提是那扇门真的存在：用之前先翻一眼你的 VIP 有没有留钩子、留了哪几个。留了，callback 就是手术刀；一个都没留，趁早想别的办法，别在不存在的门上贴便签。

参考：

[1] The Art of Verification：How UVM Callback Works（spi\_driver bit-flip 完整示例）https://theartofverification.com/how-uvm-callback-works/

[2] VLSI Mentor：UVM Callbacks（APB driver 四步法与 error\_inject/delay 示例）https://vlsimentor.com/uvm/callbacks

[3] DVCon Proceedings：Error Injection in a Subsystem-level Constrained Random UVM Testbench（EIS 策略对象 + 真实 VIP callback 案例）https://dvcon-proceedings.org/wp-content/uploads/error-injection-in-a-subsystem-level-constrained-random-uvm-testbench.pdf

---

# 3. 分享一套开源 UVM VIP，AXI/APB 可以直接上手

> 来源：https://mp.weixin.qq.com/s/VHLxxjs4EYnATfz9urDDhw
> 作者：芯片验证那些事儿
> update 2026/11/29 11 : 54
> **已截图**

![](Synopsys_VIP_AI_assets/image-0006.png)

做验证的人都知道，AXI、APB 这类总线 VIP 要么用商业的，要么自己写。商业 VIP 要 license，自己写又费时间。该项目作为开源的 UVM VIP 补的就是这个空缺：一套开放授权的 UVM VIP，覆盖常见互联协议。 文末有github仓库链接。

该项目的结构清楚，例子能直接跑，值得看一看。 

**一、现在有什么**

![表格 1](Synopsys_VIP_AI_assets/image-0007.png)

后续计划先做 AHB，再做 OCP。 

**二、三个值得借鉴的设计**

- 跨仿真器：每个 VIP 都以 Modelsim/Questa、VCS、Xcelium 三家可移植为目标。
- 集成成本低：每个 VIP 只有一个编译 filelist，加一个环境变量，两行就能接进现有流程。
- 公共部分不重复写：memory model、类型辅助、sequence 基类这类真正共用的东西，统一放在 “verif/ovip\_common/”。

第三点对自己搭 VIP 的团队最有参考价值。很多团队每个 VIP 各写一套 memory model，后期维护很痛苦。

**三、五分钟跑起来**

需要一个支持 UVM-1.2 的仿真器。 

**代码示例（bash）：**

```
cd examples/ovip_axi/01_minimal_loopback make SIM=modelsim   # 或 SIM=vcs / SIM=xcelium
```

跑完看到 “UVM\_ERROR : 0” 就算成功。 

没有商业 license 也能玩：loopback 例子已在 Modelsim 上验证过，Intel/Altera 的 FPGA Starter Edition 是免费的。 

接入自己的 testbench 也是同样思路，以 AXI 为例：

**代码示例（bash）：**

```
export OVIP_ROOT=/path/to/this/repo  # Modelsim/Questa vlog -sv -mfcu -f $OVIP_ROOT/verif/ovip_axi/ovip_axi.f # VCS vcs -sverilog -ntb_opts uvm-1.2 -f $OVIP_ROOT/verif/ovip_axi/ovip_axi.f # Xcelium xrun -uvm -uvmhome CDNS-1.2 -sv -f $OVIP_ROOT/verif/ovip_axi/ovip_axi.f
```

**四、例子本身就是学习材料**

这几个 example 对初学者很友好，每个只讲一个协议特性。

- AXI “01\_minimal\_loopback”：最小可运行环境，适合看 VIP 的基本搭法。
- AXI “02\_out\_of\_order\_reads”：slave 按 3、2、1、0 的逆序返回读响应，演示 “rd\_out\_of\_order\_depth”、“rd\_scheduling\_alg” 和逐事务的 “data\_delay”。
- AXI “03\_axi3\_write\_interleaving”：两笔 AXI3 写的 W beat 在总线上交织，逐拍打印 “wid”，演示 “wr\_interleave\_depth”。
- AXI “04\_response\_timing”：slave 在 WLAST 后插入可配的 “bresp\_delay”，读通道用逐拍 “data\_delay[]” 做出阶梯延迟。
- AXI-Stream “01\_loopback”：transmitter 和 receiver 挂在同一个 interface 上，发 4 个单拍包。
- AXI-Stream “02\_rx\_to\_mem”：接收端 subscriber 用 “trans.get\_data\_bytes()” 取数据（null/position 字节已按协议过滤），写入 “ovip\_mem” 再读回比对。
- APB “01\_loopback”：requester 加 memory completer，4 次写后自检读回。

乱序读和 AXI3 写交织是面试高频题。与其背概念，不如把 02 和 03 跑一遍，对着波形看 ID 和 beat 的顺序。

**五、使用前要知道的坑**

- ACE VIP 不要直接用：作者明确标注它是实验性、AI 生成、未经验证的。它能编译并跑基本的 coherent 流量，但 snoop 通道和协议检查尚未确认。
- VCS 和 Xcelium 没有实测背书：make target 已经接好，但 README 只说 loopback 在 Modelsim 上验证过。
- 完整验证环境在另一个仓库：testbench、回归套件、runner 脚本和各 VIP 的自检测试集都在 “idanzaguri/ovip-dev”。
- 项目成熟度有限：提交和用户都少，用在正式项目前要自己做充分评估。

我的建议是把它当学习和参考材料：学生和转行的同学可以拿来练 UVM VIP 架构，在职工程师可以参考它的 filelist 组织和公共库拆分。

项目地址：https://github.com/idanzaguri/ovip

## 3.1 新思axi vip集成冒烟 | 付费文章
> https://mp.weixin.qq.com/s/p9HMqzUzntedXdTJojjhrQ

---

# 4. Synopsys VC VIP AXI UVM 用户指南·学习笔记（1）· 第1章 ~ 第2章

> 来源：https://mp.weixin.qq.com/s/_waGfR373PvNyZrGcTj9XA
> 作者：Hope
> update 2026/12/13 20 : 03
> **已截图**

📖 本篇导读

本文是《Synopsys VC VIP AXI UVM 用户指南·学习笔记》的**1篇**，覆盖第1章至第2章，共2个章节。先看这份地图，能帮你快速定位想读的内容：

• **第1章**：引言：System Env 装四大件（Master/Slave agent、Interconnect Env、System Monitor）且可单独例化；协议/验证/方法学三层能力总览

• **第2章**：安装与设置：dw\_vip\_setup 造 design\_dir、UVM 用户必须定义 UVM\_DISABLE\_AUTO\_ITEM\_RECORDING、许可变量优先级、四个 model 名

—— 以下进入正文 ——

## 4.1 引言（Introduction）

本章是整份 AXI UVM VIP 用户指南的总纲：先说这套 VIP 是什么、面向谁、带来哪些收益，再给出它最核心的架构——**System Env（系统环境）**与**可独立使用的 Agent**，最后用三张表把协议、验证、方法学三层支持能力一次列清。读完这章，你会对「Synopsys 的 AXI VIP 到底能干什么、怎么组织」有一个全局认识。

◆ 核心观点：AXI UVM VIP 是一套 **基于 UVM 的验证组件套件**，核心是一个 **System Env**——它内部装好 Master agents、Slave agents、Interconnect Env 和 System Monitor 四大件，用来仿真 AXI 事务并对协议正确性做检查、记录与覆盖；这四大件**也可以脱离 System Env 单独例化**（standalone 模式），灵活度极高。

◆ 术语约定：按照 AMBA 渐进术语（Progressive Terminology）更新，文档里的 **Master** 一律理解为 **Manager**，**Slave** 一律理解为 **Subordinate**——后文不再重复说明。

### 4.1.1 引言（Introduction）

AXI VIP 用于验证那些实现了 AXI 规范的 SoC 设计接口，本文档讲的是它在 **SystemVerilog + UVM** 测试平台里的用法。用这套 VIP 相当于站在 UVM 的肩膀上，直接获得这些能力：

• 协议功能与抽象（protocol functionality and abstraction）；

• 约束随机验证（constrained random verification）；

• 功能覆盖率（functional coverage）；

• 快速搭建复杂测试（rapid creation of complex tests）；

• 模块化、可复用、可扩展、可伸缩的测试平台架构；

• 经过验证的验证方法与流程；

• 事务级模型（transaction-level models）；

• 自检测试（self-checking tests）；

• 面向对象接口，可直接用 OOP 手法扩展。

一句话：把「AXI 协议细节」封装成事务级组件，让验证工程师把精力花在测试意图上，而不是信号级握手上。

### 4.1.2 前置条件（Prerequisites）

动手前需要熟悉四样东西：**AXI 协议本身、面向对象编程（OOP）、SystemVerilog、当前版本的 UVM**。缺了 UVM 基础，后面第 3 章的 agent/sequence/config 结构会读不懂。

### 4.1.3 参考文献（References）

类参考（Class Reference）是随 VIP 一起分发的权威 API 文档，路径固定为：

```
$DESIGNWARE_HOME/vip/svt/amba_svt/latest/doc/class_ref/axi_svt_uvm_class_reference/html/index.html
```

查具体类的字段、方法、默认值都以它为准。

### 4.1.4 产品概览（Product Overview）

VIP 的核心组织方式（图见第 3 章）是 **AXI System Env**，它内部包含四类组件：

|  |  |
| --- | --- |
| 组件 | 职责 |
| **Master agents** | 作为主动/被动方产生、检查、记录主方事务 |
| **Slave agents** | 作为主动/被动方响应、检查、记录从方事务 |
| **Interconnect Env** | 在多个主从端口之间做事务路由 |
| **System Monitor** | 跨互连的主从端口做**系统级检查** |

Master/Slave agents 同时具备主动（active）与被动（passive）UVM 组件的全部能力：产生事务、检查并上报协议正确性、事务记录、功能覆盖。你例化 System Env 之后，可以**自由选择并组合主动/被动 agent**，搭出针对 DUT 某个 AXI 特性的验证环境。

关键的一点：Master agents、Slave agents 和 Interconnect Env **都能以 standalone 模式直接例化进测试平台**，不一定要套 System Env——这让轻量级、单端口场景也能用。

### 4.1.5 语言与方法学支持（Language and Methodology Support）

|  |  |
| --- | --- |
| 维度 | 支持 |
| 语言 | SystemVerilog |
| 方法学 | UVM 1.1d、UVM 1.2 |

### 4.1.6 支持的特性（Features Supported）

分三层，逐层由「协议」到「验证」再到「方法学」。

1.6.1 协议特性

|  |  |
| --- | --- |
| 协议 | 支持要点 |
| AXI3 | 通道握手（valid/ready）、全部寻址选项（突发长度/类型/大小）、响应信号（OKAY/DECERR/SLVERR）、顺序模型（事务 ID、读写顺序、写数据交织）、独占访问、锁定访问、数据总线（写选通、窄传输）、非对齐传输、复位功能 |
| AXI4 | 读/写、接口类别（只读/只写）、QoS、Region、AWCACHE/ARCACHE 属性、更长突发、User 信号 |
| AXI4-Lite | 全支持 |
| ACE / ACE5 | ACE 支持；ACE5 为 Early Adopter（早期采用） |
| 其他 | AXI4-Stream |

1.6.2 验证特性

• 默认功能覆盖（事务、状态、翻转覆盖）；

• 协议检查（protocol checking）；

• 调试端口（debug port）；

• 当 valid 为低时，可在所有通道信号上**编程指定值**（X / Z / 保持前值）；

• 延迟与超时控制；

• 内建从设备存储器（built-in slave memory）；

• 验证计划器（Verification Planner）；

• 协议分析器（Protocol Analyzer）；

• VC Auto Testbench（自动测试平台）；

• AutoPerformance（自动性能分析）。

1.6.3 方法学特性

• VIP 组织为 System Env（Master/Slave agents + Interconnect Env + System Monitor），各部件也能 standalone；

• **Analysis port**：把 Master/Slave Agent 连到 Scoreboard 或任意组件；

• **Callback**：Master、Slave、Interconnect Env 都提供回调；

• **Notification**：标记事务的开始与结束。

### 4.1.7 不支持的特性（Features Not Supported）

详见随 VIP 分发的 **AMBA SVT VIP Release Notes** 的 Known Issues / Limitations 章节：

```
$DESIGNWARE_HOME/vip/svt/amba_svt/latest/doc/PDFs/amba_svt_rel_notes.pdf
```

◆ 记忆要点：这套 VIP 的骨架可以浓缩成一句——**「一个 System Env 装四大件（Master/Slave agent、Interconnect Env、System Monitor），四大件又能拆出来单独用」**；能力分**协议 / 验证 / 方法学**三层，协议覆盖 AXI3→AXI4→AXI4-Lite→ACE→ACE5→AXI4-Stream，验证靠覆盖+协议检查+调试端口，方法学靠 analysis port + callback + notification。

## 4.2 安装与设置（Installation and Setup）

本章走一遍从「下载 VIP」到「例子里跑通测试平台」的完整链路：硬件/软件要求、环境变量、从 SolvNetPlus 下载 `.run` 文件、解包安装，最后落到本章的重头戏——**用 `dw_vip_setup` 工具把 VIP 集成进你的测试平台**。这一章是纯「使用方法」，与 AXI 协议无关，任何一款 Synopsys VC VIP 都走同一套流程。

◆ 核心观点：Synopsys VIP 的安装与集成围绕一个工具 **`dw_vip_setup`** 展开——它负责在一个「**design directory**」里增/删/改 VIP 模型、生成示例与仿真脚本。你要记住的一条铁律是：**UVM 用户必须定义 `UVM_DISABLE_AUTO_ITEM_RECORDING` 宏**，否则 VIP 直接报 FATAL。

### 4.2.1 硬件要求（Verifying the Hardware Requirements）

• 平台：Solaris 或 Linux 工作站；

• 磁盘：安装需约 **1.44 GB** 可用空间；

• 内存：建议 **16 GB** 虚拟内存。

### 4.2.2 软件要求（Verifying Software Requirements）

2.2.1 平台/OS 与仿真器

平台和仿真器要用**经过鉴定（qualified）的版本**。具体哪版 OS、哪个 VCS 版本支持，查 SVT 类 VIP 的 support matrix：

```
amba_svt_release_notes.pdf
```

2.2.2 Synopsys 公共许可（SCL）

**SCL（Synopsys Common Licensing）** 提供 VIP 的许可证功能，安装过程在 2.5.1 的「许可信息」里讲。

2.2.3 第三方软件

• Adobe Acrobat Reader：看 PDF 文档；

• HTML 浏览器：看类参考文档（支持 IE 6+、Firefox 1+、Netscape 7.x）。

### 4.2.3 安装前准备（Preparing for Installation）

1. 把 `DESIGNWARE_HOME` 指向 VIP 要装到的绝对路径：

```
   setenv DESIGNWARE_HOME <absolute_path>
```

2. 配好环境变量和 `PATH`，尤其是四类许可证变量（后文 2.5.2 详述优先级）：

• `LM_LICENSE_FILE`：第三方工具的 license key；

• `SNPSLMD_LICENSE_FILE`：Synopsys 软件（VIP 及其他）的 license；

• `DW_LICENSE_FILE`：VIP 产品软件的 license。

### 4.2.4 下载与安装（Downloading and Installing）

从 Synopsys **EST（Electronic Software Transfer，即 SolvNetPlus 下载中心）** 下载，用 HTTPS 或 FTP（FTP 必须是 **passive mode**）。

2.4.1 从 SolvNetPlus（Download Center）下载

![](Synopsys_VIP_AI_assets/image-0008.png)

图 2-1　SolvNetPlus 下载 VIP 的选择（SolvNetPlus Selections for VIP Download）

在 SolvNetPlus 登录后按顺序选（图 2-1）：

1. `Downloads` 标签；

2. `VC VIP Library` 产品发布；

3. `<release_version>` 版本号；

4. `Download Here` 按钮；

5. `Yes, I Agree to the Above Terms` 按钮；

6. `Download .run file` 下载 VIP 的 `.run` 文件；

7. 设好 `DESIGNWARE_HOME` 后，**执行 `.run` 文件**即可解包安装。关键点是**先设 `DESIGNWARE_HOME`、再执行 `.run`**，`.run` 可从任意目录执行。

◆ 注意：AMBA VIP 套件打包了 AHB/APB/AXI/ATB 所有 AMBA 接口的模型，必须下载 **VC VIP for AMBA** 套件才能拿到 AXI。

2.4.2 用浏览器走 FTP 下载

与 2.4.1 步骤相同，只是把第 4 步的 `Download Here` 换成 `Download via FTP` 链接，再点 `Click Here To Download`，选文件、选目标位置。

### 4.2.5 安装之后（What's Next?）

2.5.1 许可信息（Licensing Information）

VIP 用 SCL 控制使用。两个实用点：

• **License 轮询（polling）**：请求不到 license 时默认直接退出；把 `DW_WAIT_LICENSE` 设为 `1` 可让请求**排队等 license 释放**，不设则轮询关闭（默认）。

• **License 挂起（suspension）**：所有 Synopsys VIP 支持仿真挂起时**归还 token**、恢复时再取回，能省 license 占用；但这是**仿真器相关**能力，不是所有仿真器都支持挂起时 check-in。

2.5.2 环境变量与路径（Environment Variable and Path Settings）

四个关键变量：

|  |  |
| --- | --- |
| 变量 | 含义 |
| `DESIGNWARE_HOME` | VIP 安装的绝对路径 |
| `DW_LICENSE_FILE` | VIP 产品软件的 license 文件路径或 `port@host` |
| `SNPSLMD_LICENSE_FILE` | Synopsys 软件（VIP 或工具）的 license |
| `LM_LICENSE_FILE` | Synopsys + 第三方工具的 license |

**优先级**（查找顺序）：`DW_LICENSE_FILE` → `SNPSLMD_LICENSE_FILE` → `LM_LICENSE_FILE`。而且一旦设了 `DW_LICENSE_FILE`，VIP 会**忽略**后面两个。所以为了最快 checkout，把只含 VIP license 的服务器放进 `DW_LICENSE_FILE`。

2.5.3 查询模型版本（Determining Your Model Version）

◆ VIP 是按**套件（suite）**发布和版本化的，不是按单个模型；模型版本号即套件版本号。

• 查 `$DESIGNWARE_HOME` 树里装的 VIP 版本：

```
  $DESIGNWARE_HOME/bin/dw_vip_setup -i home
```

• 查 design directory 里的版本：

```
  $DESIGNWARE_HOME/bin/dw_vip_setup -p design_dir_path -i design
```

2.5.4 把 VIP 集成进测试平台（Integrating the VIP into Your Testbench）

![](Synopsys_VIP_AI_assets/image-0009.png)

图 2-2　dw\_vip\_setup 创建的 design directory（Design Directory Created by dw\_vip\_setup）

#### 4.2.5.1 design directory 概念

**design directory** 是一份「设置好、可直接用于测试平台」的 VIP 副本，由 `dw_vip_setup` 创建。它的价值在于**与 `DESIGNWARE_HOME` 安装隔离**——你可以单独控制测试平台里 VIP 的版本，想升级时再用 `dw_vip_setup` 更新。

一份 design directory 包含四样东西（图 2-2）：

|  |  |
| --- | --- |
| 目录/文件 | 作用 |
| `examples/` | 示例测试平台 + 仿真脚本 |
| `include/` | 语言相关的 include 文件（含 VIP 模型关键信息），仿真命令里要指定 |
| `src/` | VIP 专属 include 文件（非所有 VIP 都用），仿真命令里可能要指定 |
| `.dw_vip.cfg` | **所有 VIP 模型的数据库** ，`dw_vip_setup` 靠它重建/复建设置 |

◆ 两个坑：① **不要改 `.dw_vip.cfg`**——`dw_vip_setup` 依赖它的原始内容；② 用 design\_dir 跑仿真时，**建立它的那个 `DESIGNWARE_HOME` 必须和跑仿真时 shell 里的是同一个**。

#### 4.2.5.2 AXI VIP 的四个组件名

AXI VIP 含四个可单独或整体设置的组件（model 名，`dw_vip_setup` 的 `-add` 参数）：

```
axi_system_env_svt          系统环境（顶层，设它会带上整个套件） axi_master_agent_svt        主方 agent axi_slave_agent_svt         从方 agent axi_interconnect_env_svt    互连环境
```

◆ **必读注意**：UVM 用户必须定义宏 **`UVM_DISABLE_AUTO_ITEM_RECORDING`**。AXI 是流水线协议（上一笔事务未完成就可以开始新事务），所以 VIP **自己**负责 begin/end 事件触发与事务记录，不用 UVM 的自动事务记录。不定义这个宏，VIP 会报 **FATAL**。

#### 4.2.5.3 dw\_vip\_setup 命令与开关

通用形式：

```
dw_vip_setup [-p[ath] directory] switch (model [-v[ersion] latest|version_no]) … dw_vip_setup [-p[ath] directory] switch -m[odel_list] filename
```

常用开关（Table 2-1 精简）：

|  |  |  |
| --- | --- | --- |
| 开关 | 作用 |  |
| `-a[dd]` | 往 design\_dir 添加模型（默认最新版） |  |
| `-r[emove]` | 删除模型所有版本（不删 include 文件） |  |
| `-u[pdate]` | 更新到指定版本（默认最新） |  |
| `-e[xample] {scenario\ | model/scenario}` | 配置示例/系统测试平台，生成仿真运行脚本 |
| `-i[nfo] design\ | home` | 报告 design\_dir 或安装目录的产品/版本/示例内容 |
| `-c[lean]` | 清掉指定场景文件再恢复 Synopsys 原始文件 |  |
| `-svtb` | 只为 SystemVerilog UVM 设置（精简目录） |  |
| `-b[ridge]` | 让 design\_dir 指向当前 DESIGNWARE\_HOME 安装 |  |
| `-pa` | 生成的脚本支持 Protocol Analyzer |  |
| `-waves` | 生成的脚本支持 fsdb 波形 |  |
| `-doc [-methodology <name>] [-copy]` | 把相关文档链接/复制进 design\_dir |  |
| `-suite_list` / `-model_list <file>` | 从文件批量增/删/改 suite 或 model |  |
| `-simulator <vendor>` | 与 `-example` 联用，限定 VCS/MTI/NCV |  |

添加模型示例：

```
$DESIGNWARE_HOME/bin/dw_vip_setup -path /tmp/design_dir -add axi_system_env_svt -svlog
```

删除模型示例（模型名来自 `del_list` 文件）：

```
$DESIGNWARE_HOME/bin/dw_vip_setup -p /d/test2/daily -r -m ~/scratch/del_list
```

◆ 注意：一个仿真**只能有一个 design\_dir 安装**（不管项目里有几个 Synopsys IP），且**不要**在 `$DESIGNWARE_HOME` 里创建它。

#### 4.2.5.4 多套 VIP 协议装进同一 design\_dir

同一项目的所有 VIP（如 AXI + Ethernet + USB）**必须装进同一个 design\_dir**：

```
dw_vip_setup -path /tmp/design_dir -add axi_system_env_svt -svlog dw_vip_setup -path /tmp/design_dir -add ethernet_system_env_svt -svlog dw_vip_setup -path /tmp/design_dir -add usb_system_env_svt -svlog
```

默认所有 VIP 用最新版 SVT，且向后兼容，所以可以混用旧版 SVT 的模型。

#### 4.2.5.5 免 design\_dir 的 `+incdir+` 直连流

新版支持**直接从 `DESIGNWARE_HOME` 拉文件**，免建 design\_dir（省磁盘、好打补丁）。运行示例时加 `-incdir` 开关，版本控制移到命令行。编译时加这些 define/incdir：

```
+define+DESIGNWARE_INCDIR=<DESIGNWARE_HOME> +define+SVT_LOADER_UTIL_ENABLE_DWHOME_INCDIRS +incdir+<DESIGNWARE_HOME>/vip/svt/amba_svt/<vip_version>/sverilog/include
```

#### 4.2.5.6 运行脚本/ Makefile 的帮助

生成的 `run_xxx` 脚本带 `--help`（列出 `-32 / -incdir / -verbose / -debug_opts / -waves / -seed / -clean / -nobuild / -buildonly / -norun / -pa` 等开关与所有 scenario、simulator）；Makefile 用 `gmake help` 看 `USE_SIMULATOR / WAVES / SEED` 等变量。

2.5.5 把模型文件 include / import 进测试平台（Include and Import）

顶层测试平台里按这个顺序 include/import：

```
`include "uvm_pkg.sv"          // VIP include 之前先 include UVM 包 `include "svt_amba.uvm.pkg"    // AMBA SVT UVM 包 import uvm_pkg::*; import svt_uvm_pkg::*; import svt_amba_uvm_pkg::*;
```

编译脚本里还要加这些 `+incdir+`（`<vendor>` 支持 VCS/MTI/NCV）：

```
+incdir+<design_dir>/include/verilog +incdir+<design_dir>/include/sverilog +incdir+<design_dir>/src/verilog/<vendor> +incdir+<design_dir>/src/sverilog/<vendor>
```

2.5.6 编译与运行选项（Compile and Run Time Options）

每个示例都带一组选项文件，位于：

```
$DESIGNWARE_HOME/vip/svt/<model>/latest/examples/sverilog/<example_name>
```

|  |  |
| --- | --- |
| 文件 | 内容 |
| `sim_build_options` / `sim_run_options` | 各仿真器通用的编译 / 运行选项 |
| `vcs_build_options` / `vcs_run_options` | VCS 专用 |
| `mti_build_options` / `mti_run_options` | MTI 专用 |
| `ncv_build_options` / `ncv_run_options` | IUS/NCV 专用 |

AXI VIP 的必需（Required）与可选（Optional）开关：

• **vcs\_build\_options**：必需 `+define+UVM_DISABLE_AUTO_ITEM_RECORDING`、必需 `+define+SVT_<model>_INCLUDE_USER_DEFINES`；可选 `-timescale=1ns/1ps`。

• **vcs\_run\_options**：必需 `+UVM_TESTNAME=$scenario`（scenario 就是传给 VCS 的 UVM 测试名）。

◆ 关于 `UVM_PACKER_MAX_BYTES`：AMBA SVT 实现不依赖它；但如果你要在测试平台里对事务句柄做 `pack/unpack`，就得定义它并设成各 VIP 需求的最大值（如一个要 8192、另一个要 500000，就设 500000）。

◆ 记忆要点：安装集成的核心就三件事——① **`dw_vip_setup` 造 design\_dir、管模型版本**；② **UVM 用户必须 `+define+UVM_DISABLE_AUTO_ITEM_RECORDING`**（否则 FATAL）；③ **许可变量优先级 `DW_LICENSE_FILE > SNPSLMD_LICENSE_FILE > LM_LICENSE_FILE`**。AXI 的四个 model 名是 `axi_system_env_svt` / `axi_master_agent_svt` / `axi_slave_agent_svt` / `axi_interconnect_env_svt`。
