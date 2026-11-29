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
