<!-- toc-start -->

# 目录

[1. Synopsys VIP的安装使用](#1-synopsys-vip的安装使用)  
　　[1.1 文件和环境准备](#11-文件和环境准备)  
　　[1.2 安装及运行example](#12-安装及运行example)  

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
