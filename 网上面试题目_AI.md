<!-- toc-start -->

# 目录

[1. 专栏汇总](#1-专栏汇总)  
　　[1.1 芯片经典笔试面试题](#11-芯片经典笔试面试题)  
[2. 高频面试题芯片上电后，第一段代码从哪来？](#2-高频面试题芯片上电后第一段代码从哪来)  

<!-- toc-end -->

---

# 1. 专栏汇总
## 1.1 芯片经典笔试面试题
> https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzYyMTg5NTc2MQ==&action=getalbum&album_id=4353542501509546007&subscene=90&scenenote=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzYyMTg5NTc2MQ%3D%3D%26mid%3D2247484208%26idx%3D1%26sn%3D45a7bf1f17e4484a02f91a1fdd3f22bf%26chksm%3Dfe4dac88a84a78e80fcbdae6daa338011442b745be8c414d0d430d7a3f6256e87450874da94b%26xtrack%3D1%26req_id%3D1794803453669735%26scene%3D90%26subscene%3D93%26sessionid%3D1794803563%26flutter_pos%3D8%26clicktime%3D1794803565%26enterid%3D1794803565%26finder_biz_enter_id%3D4%26ranksessionid%3D1794803552%26jumppath%3D1001_1794803551224%252C1103_1794803553203%252C1001_1794803562306%252C50094_1794803563551%26jumppathdepth%3D4%26ascene%3D56%26fasttmpl_type%3D0%26fasttmpl_fullversion%3D8520908-zh_CN-zip%26fasttmpl_flag%3D0%26realreporttime%3D1794803565974%26devicetype%3Dandroid-34%26version%3D28004f3b%26nettype%3D3gnet%26abtest_cookie%3DAAACAA%253D%253D%26lang%3Dzh_CN%26session_us%3Dgh_77644aa3391b%26countrycode%3DCN%26exportkey%3Dn_ChQIAhIQT9pFLbz5jEg142YTHT9NWhLxAQIE97dBBAEAAAAAABAQAa%252Fn7LoAAAAOpnltbLcz9gKNyK89dVj021YYw9P2PJOnBuzXheMmq8KSMilxZJHHI4LC1gcHtK24d5JACpb%252FHgj6fj1sCkLpI120lKx9u%252FMvCFhvjiFybZtKkSjKKJGaDx783tvBUWKHQWQ08s6fqz3Qbu5il9h%252Bg6oF4psDjcVv9y5blKHyXbzcc0pWt2KxWIIeXDs6YAUyNQrMzC3bZSZbPAiSYypg1VyHp4nEL4evDlixCNJ%252B4gRMHAxfaN4we%252FoNeUVmDDayvTXyKd4kwUmumNc9WfM9ZZ2sUPXilPu4OFs%253D%26pass_ticket%3DTZJ8Mk1dPHSvR8mLa3NJ433GxkGe%252Be7bCY5%252FLT9zApE%252BPMoCKrut9GY4%252BfAQYQ%252FQBYjhCaGONRScapMdksu%252FiA%253D%253D%26wx_header%3D3&nolastread=1#wechat_redirect

---

# 2. 高频面试题芯片上电后，第一段代码从哪来？

> 来源：https://mp.weixin.qq.com/s/_GL-AlQIhQvlRzRPRYMB3Q
> 作者：芯片offer收割机
> update 2026/11/29 11 : 28
> **已截图**

最近一个学生面试被问到什么是芯片BOOT启动流程，芯片上电后，CPU第一段代码从哪里来，让他详细介绍，学生当下懵了，这完全没听过，说实话问应届生这个问题有点为难了，所以今天我来简单介绍一下。

![](网上面试题目_AI_assets/image-0001.png)

手机、路由器或开发板按下电源后，CPU 并不会立刻“打开系统”。刚复位时，DRAM、时钟和外设通常还没完成初始化，复杂软件也没有可运行的环境。于是芯片需要一条启动链：从最早能执行的代码出发，逐步把硬件准备好，再把控制权交给操作系统或应用。这段过程就叫 Boot（启动）。

Boot 不是某一个固定程序名，而是一组启动阶段与交接机制。常见 SoC 会先运行芯片内部的 Boot ROM，再从启动设备加载阶段一/阶段二引导程序，最后加载 OS。简单 MCU 也可能由片上 Flash 直接启动应用。具体阶段和名称取决于芯片与产品设计。举个例子：

① 上电与复位：电源PMIC达到条件后，CPU 从芯片指定的复位入口取指。

② Boot ROM：片上只读代码运行，读取启动模式，初始化最小硬件，并访问启动介质。ROM 是“最早执行什么代码”。

③ 早期引导（SPL/一级引导）：在 SRAM 中运行，配置 PLL、时钟和 DDR；DDR 可用后，系统才有更大的运行空间。

④ 后续引导程序（如 U-Boot）：加载内核、设备树，完成必要校验与启动参数设置。

⑤ OS 接棒：跳转到内核(Kernel)入口，内核继续初始化驱动、挂载根文件系统并启动用户空间服务。

注意：SPL、U-Boot、Linux 是常见组合示例，不是所有芯片都采用这套名字或层级。

通常像SPL,OS这些启动程序会保留在片外存储介质，如 FLASH，经常用于保存引导程序、内核。其他常见启动来源还有 SPI NOR/NAND、SD 卡、UFS 等，具体支持哪些由芯片决定。

为什么需要 Boot？

• 复位后给 CPU 一个确定的执行起点，并读取启动配置（如启动引脚、OTP或启动模式寄存器）。

• 在 DDR 尚不可用时，先用片上 SRAM 执行少量代码，完成必要的时钟、引脚和内存控制器配置。

• 从选定介质读取下一阶段镜像，搬到可执行内存，并按产品策略检查完整性或验签。

• 选择正常启动、备用镜像或恢复模式；启动失败时提供重试与诊断入口。

秋招即将结束，你拿到满意的offer了嘛？站在巨人的肩膀上，你会看得更高更远？亡羊补牢，为时未晚，一切都还要机会。

#秋招有路子#芯片设计#芯片验证#秋招#数字IC#数字芯片#IC设计#ic验证#海思#芯片
