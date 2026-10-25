<!-- toc-start -->

# 目录

[1. EDA工具安装：Synopsys SCL【Version 2024.06】安装部署保姆级教程](#1-eda工具安装synopsys-sclversion-202406安装部署保姆级教程)  
　　[1.1 概念](#11-概念)  
　　[1.2 环境](#12-环境)  
　　[1.3 安装过程](#13-安装过程)  
[2. Synopsys2024安装教程](#2-synopsys2024安装教程)  
　　[2.1 我新颖的点](#21-我新颖的点)  
　　[2.2 系统设置](#22-系统设置)  
　　　　[2.2.1 我自己喜欢用的bashrc设置](#221-我自己喜欢用的bashrc设置)  
　　　　[2.2.2 国内软件下载源](#222-国内软件下载源)  
　　[2.3 安装EDA](#23-安装eda)  
　　　　[2.3.1 将安装数据传输到系统里](#231-将安装数据传输到系统里)  
　　　　[2.3.2 补充依赖库](#232-补充依赖库)  
　　　　[2.3.3 开始安装SCL、Verdi、VCS](#233-开始安装sclverdivcs)  
　　　　[2.3.4 Patch/Crack](#234-patchcrack)  
　　　　[2.3.5 生成证书](#235-生成证书)  
　　　　[2.3.6 成功的标志](#236-成功的标志)  
　　　　[2.3.7 如果失败了？](#237-如果失败了)  
　　　　[2.3.8 一些踩过的坑](#238-一些踩过的坑)  

<!-- toc-end -->

---

# 1. EDA工具安装：Synopsys SCL【Version 2024.06】安装部署保姆级教程

> 来源：https://mp.weixin.qq.com/s/CP4bAw54R3o69zrx2sD7Rw
> 作者：陕西IT老张
> update 2026/08/16 03 : 05
**声明：相关软件环境仅供测试学习使用！**

本文仅用于技术学习与交流目的，所涉及的操作步骤、工具使用及配置方法均基于公开资料整理。文中提及的软件为商业授权产品，其合法使用须遵守相关软件许可协议及所在国家/地区的法律法规。

作者及发布平台不鼓励、不支持、亦不承担任何因使用破解工具、绕过授权机制或违反软件许可条款而引发的法律风险、系统安全问题或知识产权纠纷。建议用户在正式开发或生产环境中使用正版授权软件，相关内容如有侵权，请联系作者删除。

## 1.1 概念

SCL (Synopsys Common License) 软件为 Synopsys License 统一管理工具。该软件完成后，Synopsys 其他相关工具的安装无需再单独设置，只需要安装对应工具并指定相关 PATH 变量就可以直接使用。

Synopsys的工具，是需要官方授权的license认证，才可以运行的。因此需要搭建license服务器，以提供license服务。Synopsys提供了scl工具，用来搭建license服务器。

## 1.2 环境

操作系统：CentOS Linux release 7.9.2009 (Core)

installer安装包：synopsysinstaller\_v5.9

scl安装包：scl\_v2024.06【更新使用2024版本】

安装用户：eda

## 1.3 安装过程

```
## 规划好目录结构，soft按厂商分类、tool按厂商安装、license单独存放；
、
、
[eda@wg-eda ~]$ cd /data/tool/wg_tool/soft/synopsys/[eda@wg-eda synopsys]$ ll -ahl总用量 32Kdrwxr-xr-x. 8 eda  rnd  4.0K 8月   9 13:50 .drwxr-xr-x. 5 eda  rnd  4.0K 7月  27 15:35 ..drwxr-xr-x. 3 eda  rnd  4.0K 1月  29 2026 scl_keygen_2030drwxr-xr-x  3 root root 4.0K 1月  29 2026 scl_v2024.06drwxr-xr-x. 6 eda  rnd  4.0K 7月  24 17:43 synopsysinstaller_v5.9drwxr-xr-x. 2 eda  rnd  4.0K 7月  27 11:49 tweaker_S-2021.06-SP5drwxr-xr-x. 2 root root 4.0K 12月  3 2025 tweakersuite_vU-2022.12-SP4[eda@wg-eda synopsys]$ tree -L 3 scl_v2024.06/scl_v2024.06/├── scl_v24.06-Linux64│   └── Linux64│       ├── Patch│       ├── scl_v2024.06_common.spf│       └── scl_v2024.06_linux64.spf├── scl_v24.06-Linux64.zip└── scl_v24.06-Windows.zip
3 directories, 4 files[eda@wg-eda synopsys]$ ll -ahl /data/tool/wg_tool/soft/synopsys/synopsysinstaller_v5.9总用量 72Kdrwxr-xr-x.  6 eda rnd 4.0K 7月  24 17:43 .drwxr-xr-x.  8 eda rnd 4.0K 8月   9 13:50 ..-rwxr-xr-x.  1 eda rnd 9.0K 2月   5 2025 batch_installerdrwxr-xr-x.  2 eda rnd 4.0K 2月   5 2025 container_setupdrwxr-xr-x.  3 eda rnd 4.0K 2月   5 2025 doc-rwxr-xr-x.  1 eda rnd  633 2月   5 2025 efttooldrwxr-xr-x. 10 eda rnd 4.0K 2月   5 2025 install_bin-rwxr-xr-x.  1 eda rnd  11K 2月   5 2025 installer-rwxr-xr-x.  1 eda rnd  16K 7月  24 17:43 installer.logdrwxr-xr-x.  3 eda rnd 4.0K 2月  15 23:39 .ocad-rwxr-xr-x.  1 eda rnd  463 2月   5 2025 setup.sh[eda@wg-eda synopsys]$ /data/tool/wg_tool/soft/synopsys/synopsysinstaller_v5.9/setup.sh
```

![](EDA安装_AI_assets/image-0001.png)

![](EDA安装_AI_assets/image-0002.png)

![](EDA安装_AI_assets/image-0003.png)

![](EDA安装_AI_assets/image-0004.png)

![](EDA安装_AI_assets/image-0005.png)

![](EDA安装_AI_assets/image-0006.png)

```
[eda@wg-eda synopsys]$ tree -L 4 /data/tool/wg_tool/synopsys/scl/2024.06/
@wg
-
-
L
4
/data/
/wg_tool/
/scl/
2024.06
/
/data/tool/wg_tool/synopsys/scl/2024.06/└── scl    └── 2024.06        ├── admin        │   ├── license        │   └── logs        ├── doc        │   ├── DONGLE_README.TXT        │   ├── FLEXnet_ID_Dongle_Drivers.pdf        │   ├── FlexNetLicensingEndUserGuide.pdf        │   ├── foss        │   ├── SCL_2024.06_Administration_Guide.pdf        │   ├── SCL_2024.06_Install.pdf        │   └── SCL_2024.06_Release_Notes.pdf        ├── examples        │   ├── rotate_lic_server.sh        │   ├── scl_boot.sh        │   ├── sysmon.README        │   ├── sysmon.sh        │   └── watchlog.c        ├── install.log        ├── LICENSE.TXT        └── linux64            ├── bin            └── drivers
11 directories, 13 files
[eda@wg-eda scl]$ ll -ahl /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/snpslmd-rwxr-xr-x 1 eda rnd 15M 5月  27 2024 /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/snpslmd[eda@wg-eda scl]$ mv /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/snpslmd /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/snpslmd.bak[eda@wg-eda scl]$ cp /data/tool/wg_tool/soft/synopsys/scl_v2024.06/scl_v24.06-Linux64/Linux64/Patch/snpslmd  /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/[eda@wg-eda scl]$ chmod 755 /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/snpslmd[eda@wg-eda scl]$ ll /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/snpslmd-rwxr-xr-x 1 eda rnd 14930152 8月   9 14:19 /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/snpslmd[eda@wg-eda scl]$ /data/tool/wg_tool/soft/synopsys/scl_keygen_2030/1patch -ecc /data/tool/wg_tool/synopsys/scl/2024.06Start self extract...Running....<INFO-1> Current directory: /data/tool/wg_tool/synopsys/scl<INFO-3> Change directory to: /data/tool/wg_tool/synopsys/scl/2024.06...<INFO-2> Start patching...Generic ECC patcher by tanker, v1.4, 2020-04Type -h for more help..FTW done with ret code = 0, all file checkedTotal search 42 files.Total 0 file are changed.Generic synopsys file checksum patcher & string extractor by tanker, v1.6, 2020-05Type -h for more help..Searching..... please wait....FTW done with ret code = 0, all file checkedTotal search 42 files.Total 0 file are changed.<INFO-3> Patched:/data/tool/wg_tool/synopsys/scl/2024.06...<INFO-6> Go back to: /data/tool/wg_tool/synopsys/scl...Finished.
```

![](EDA安装_AI_assets/image-0007.png)

```
## Windows系统下操作：
Windows系统下操作：
D:\Soft\EDA Tool\EDA-JH\scl_keygen_2030>fix.bat Synopsys.datAdd dummy SIGN to license file...please wait...移动了         1 个文件。## 记事本打开Synopsys.dat文件修改，在第二行末尾加上安装路径，格式如下：SERVER wg-eda 005056b3abcb 27000DAEMON snpslmd /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/snpslmd## 上传服务器器后查看确认；head -n 10 /data/tool/wg_tool/synopsys/license/Synopsys.dat[eda@wg-eda ~]$ /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/lmgrd -c /data/tool/wg_tool/synopsys/license/Synopsys.dat -l /data/tool/wg_tool/synopsys/license/lic.log[eda@wg-eda ~]$ /data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/lmutil lmstat -a -c /data/tool/wg_tool/synopsys/license/Synopsys.dat## 设置开机自启；vim  /etc/rc.d/rc.localsu - eda -c '/data/tool/wg_tool/synopsys/scl/2024.06/scl/2024.06/linux64/bin/lmgrd -c /data/tool/wg_tool/synopsys/license/Synopsys.dat -l /data/tool/wg_tool/synopsys/license/lic.log'chmod +x /etc/rc.d/rc.localps aux | grep lmgrd | grep -v grepss -tulpn | grep -E "lmgrd|snpslmd"ss -tulpn | grep 27000pgrep -l lmgrd && pgrep -l snpslmd
```

```
## 整体.cshrc环境整理；
## 整体.cshrc环境整理；

#! /bin/csh############################################################################# 统一 EDA 工具 .cshrc# 支持Cadence IC618 / Spectre / MMSIM / Calibre / RedHawk / Innovus211# 支持Synopsys VCS / Verdi / DC / PT / FM / StarRC / ICC2 / FineSim / XA / tweaker############################################################################
setenv  os_type         `uname -s`setenv  linux_ver       `uname -r`setenv  hostnm          `hostname`umask 022
#===============================================================================# 常用别名#===============================================================================alias cls     'clear'alias vi      'gvim'alias g       'gedit'alias chm     'chmod -R 755'alias rh      'redhawk_sc_et &'alias rh_v    'redhawk_sc_et -v'alias cp_cds  'cp -r /data/tool/wg_tool/cshrc/.cdsinit .'alias proj    'cd /data/project'alias vir     'virtuoso &'alias cali    'calibre -gui &'#alias pt_shell 'script -q /dev/null -c "pt_shell" |& grep -v "PT-063"'#===============================================================================# 快速切换环境：ddi23 / eda_old#===============================================================================alias ddi23  'source /data/tool/wg_tool/cshrc/use_ddi23.cshrc'alias eda_old 'source /data/tool/wg_tool/cshrc/.cshrc'
#----------------------------------------------------------------------# Synopsys 许可服务操作#----------------------------------------------------------------------alias lmg_start   'lmgrd -c /data/tool/wg_tool/synopsys/license/Synopsys.dat -l /data/tool/wg_tool/synopsys/license/lic.log'alias lmg_stop    'lmdown -q -c 27000@wg-eda'alias lmg_check   'lmutil lmstat -a -c 27000@wg-eda'
#----------------------------------------------------------------------# Innovus 环境#----------------------------------------------------------------------alias use_innovus 'setenv LD_LIBRARY_PATH $INNOVUS_HOME/lib; setenv OA_HOME $CADHOME/INNOVUS211/oa_v22.60.052'
#===============================================================================# 统一工具根目录#===============================================================================setenv TOOL_HOME       /data/tool/wg_toolsetenv CADHOME         ${TOOL_HOME}/cadencesetenv MENTOR_HOME     ${TOOL_HOME}/mentorsetenv REDHAWK_HOME    ${TOOL_HOME}/other/RedHawk-SC_Electrothermal_Linux64e7_V2023R2.1setenv SYNPS_HOME      ${TOOL_HOME}/synopsys
#===============================================================================# 1. Cadence IC618 + Spectre + MMSIM#===============================================================================setenv SPECTRE_DEFAULTS        -Esetenv LANG                    Csetenv CDS_Netlisting_Mode     Analogsetenv CDS_ENABLE_VMS          1setenv CDS_LOAD_ENV            CWDsetenv CDS_AUTO_64BIT          ALLsetenv OA_UNSUPPORTED_PLAT     linux_rhel50_gcc44x
setenv CDS              ${CADHOME}/IC618setenv CDSDIR           ${CDS}setenv CDSHOME          ${CDS}setenv CADENCE_DIR      ${CDS}setenv CDS_INST_DIR     ${CDS}setenv CDS_ROOT         ${CDS}setenv CDSROOT          ${CDS}
setenv CDS_LIC_FILE     ${CADHOME}/license/license.datsetenv CDS_LIC_ONLY     1
setenv SPECTRE_HOME     ${CADHOME}/SPECTRE181setenv MMSIMHOME        ${CADHOME}/MMSIM151setenv INNOVUS_HOME     ${CADHOME}/INNOVUS211
#===============================================================================# 2. Calibre#===============================================================================setenv CALIBRE_HOME             ${MENTOR_HOME}/calibre2019/aoj_cal_2019.3_15.11setenv MGC_HOME                 ${CALIBRE_HOME}setenv MGLS_LICENSE_FILE        ${MENTOR_HOME}/license/license.datsetenv MGC_LIB_PATH             ${CALIBRE_HOME}/libsetenv CALIBRE_ENABLE_SKILL_PEXBA_MODE  1setenv MGC_CALIBRE_REALTIME_VIRTUOSO_ENABLED 1setenv MGC_CALIBRE_REALTIME_VIRTUOSO_SAVE_MESSENGER_CELL 1setenv MGC_CALIBRE_SAVE_ALL_RUNSET_VALUES 1
#===============================================================================# 3. RedHawk#===============================================================================setenv APACHEDA_LICENSE_FILE    ${REDHAWK_HOME}/license/ansyslmd.lic
#===============================================================================# 4. Synopsys 工具 (VCS / Verdi / DC / PT / FM / StarRC / ICC2 / FineSim / XA)#===============================================================================#setenv SCL_HOME                 ${SYNPS_HOME}/scl/2023.09setenv SCL_HOME ${SYNPS_HOME}/scl/2024.06/scl/2024.06setenv VERDI_LICENSE_FEATURE    Verdi
setenv VCS_TARGET_ARCH          amd64setenv HSPICE_64                1setenv SW_SX_64                 1setenv HSIM_64                  1setenv XA_64                    1
setenv VCS_HOME                 ${SYNPS_HOME}/vcs2022Patched/vcs/T-2022.06setenv VERDI_HOME               ${SYNPS_HOME}/verdi2022/verdi/T-2022.06setenv SYN_HOME                 ${SYNPS_HOME}/syn201806setenv PTS_HOME                 ${SYNPS_HOME}/pt201806setenv FM_HOME                  ${SYNPS_HOME}/fm/V-2023.12-SP5setenv STARRC_HOME              ${SYNPS_HOME}/starrc201806setenv ICC2_HOME                ${SYNPS_HOME}/icc2_201806setenv FINESIM_HOME             ${SYNPS_HOME}/finesim/finesim/O-2018.09-SP2setenv CUSTOMSIM_HOME           ${SYNPS_HOME}/xa/xa/V-2023.12-SP1
# Synopsys Licensesetenv SNPSLMD_LICENSE_FILE     27000@wg-edasetenv LM_LICENSE_FILE          27000@wg-eda
#===============================================================================# PATH 统一顺序，后加的优先级高#===============================================================================set path = ( \    $SCL_HOME/linux64/bin \    $VCS_HOME/bin \    $VERDI_HOME/bin \    $SYN_HOME/bin \    $PTS_HOME/bin \    $FM_HOME/bin \    $STARRC_HOME/bin \    $ICC2_HOME/bin \    $FINESIM_HOME/bin \    $CUSTOMSIM_HOME/bin \    $CDSDIR/tools/bin \    $CDSDIR/tools/dfII/bin \    $SPECTRE_HOME/bin \    $SPECTRE_HOME/tools/bin \    $MMSIMHOME/bin \    $MMSIMHOME/tools/relxpert/bin \    $MMSIMHOME/tools/dfII/bin \    $MMSIMHOME/tools/spectre/bin \    $MMSIMHOME/tools/ultrasim/bin \    $MMSIMHOME/tools/bin \    $CALIBRE_HOME/bin \    $INNOVUS_HOME/bin \    $REDHAWK_HOME/bin \    $path \)
#===============================================================================# LD_LIBRARY_PATH#===============================================================================if (! $?LD_LIBRARY_PATH) then    setenv LD_LIBRARY_PATH ""endif
setenv LD_LIBRARY_PATH \${FINESIM_HOME}/lib:${CALIBRE_HOME}/shared/pkgs/icv/tools/calibre_client/lib/64:$LD_LIBRARY_PATH
#===============================================================================# 修复 PrimeTime PT-063 警告#===============================================================================#setenv SYNOPSYS_LIB_COMP_HOME $SYN_HOME# 强制屏蔽 PrimeTime PT-063 警告#setenv PT_DISABLE_LIB_COMP_CHECK 1#setenv SNPS_SKIP_LIB_COMP_CHECK 1
#===============================================================================# 额外优化#===============================================================================setenv CDS_SPECTRERF_FBENABLE   1setenv CDS_SPECTRE_FBENABLE     1
#===============================================================================# Tweaker S-2021.06-SP5 (patched)#===============================================================================setenv TWEAKER_HOME /data/tool/wg_tool/synopsys/tweaker_S-2021.06-SP5/tweaker_S-2021.06-SP5set path = ($TWEAKER_HOME/bin $path)

#===============================================================================# Login Environment Info#===============================================================================echo ""echo "========================================================================"echo "  Current Environment: Default Classic EDA Flow"echo "  Tools available: IC618 | Spectre | MMSIM | Calibre | RedHawk | Innovus211 (use_innovus)"echo "                   VCS | Verdi | DC | PT | FM | StarRC | ICC2 | FineSim | XA | tweaker"echo ""echo "  Quick Switch Commands:"echo "      ddi23      Switch to DDI23.14 (Genus / Innovus23 / Joules)"echo "      eda_old    Switch back to Classic EDA Environment"echo "========================================================================"echo ""
## use_ddi23.cshrc环境整理；
#!/bin/csh -f
# 先清空旧环境关键变量，避免冲突unsetenv CDS_LIC_FILEunsetenv LM_LICENSE_FILEunsetenv CDSunsetenv CDSDIRunsetenv CDSHOMEunsetenv INNOVUS_HOMEunsetenv OA_HOMEunsetenv SNPSLMD_LICENSE_FILE
# DDI23.14 独立许可setenv CDS_LIC_FILE     /data/tool/wg_tool/cadence/license/license_ddi23.datsetenv LM_LICENSE_FILE  /data/tool/wg_tool/cadence/license/license_ddi23.dat
# 许可兼容参数setenv CDS_ALLOW_OLD_LICENSE        1setenv CDS_SKIP_VERSION_CHECK       1setenv CDS_LIC_ONLY                 1setenv CDS_NO_LIC_WARNING           1setenv CDS_ALLOW_UNLICENSED         1setenv CDNS_LICENSE_SKIP_VERIFY     1setenv CDNS_SKIP_LIC_SIGN_CHECK     1setenv CDS_AUTO_64BIT               ALLsetenv OA_UNSUPPORTED_PLAT          linux_rhel70_gcc93x
# DDI23 主目录setenv DDI23_HOME /data/tool/wg_tool/cadence/DDI23.14.000.ISR4
# 优先使用 DDI23 工具set path = ( \    $DDI23_HOME/GENUS231/tools.lnx86/bin \    $DDI23_HOME/INNOVUS231/tools.lnx86/bin \    $DDI23_HOME/JSTUDIO231/tools.lnx86/bin \    $DDI23_HOME/bin \    $path \)
rehashecho "=> 已切换到 DDI23.14 环境 (Genus / Innovus23 / Joules)"
```

至此，SCL v2024.06版本安装测试完成；

---

# 2. Synopsys2024安装教程

> 来源：https://mp.weixin.qq.com/s/lbV4n3P0qBrbAW_3RuK_mg
> 作者：不抽烟的酒精
> update 2026/10/25 12 : 55

###### 2.0.0.0.0.1 感谢以下人员的互联网贡献精神：

    佳乐

    TonyStark8

## 2.1 我新颖的点

不但包含了所有需要操作的点，

同时最重要的！！！

**我会告诉你每个点操作到什么程序才是正确的，**

**有哪些错误是可以忽略的**

最后哪怕你不会操作，那么直接使用我做的虚拟机也是可以的

## 2.2 系统设置

### 2.2.1 我自己喜欢用的bashrc设置

```
#修改权限
modc() {
if [ -z "$1" ]; then
    echo"❗ 请输入路径，比如 modc . 或 modc /path/to/dir"
    return 1
fi
sudochmod -R 777 "$1" && sudols -l "$1"
}

#查找文件
fd() {
if [ -z "$1" ]; then
    echo"❗ 请输入要搜索的关键词，例如：fd lmgrd"
    return 1
fi
  find "$(pwd)" -type f -iname "*$1*" 2>/dev/null
}

#新建文件夹
new_f() {
    if [ -z "$1" ]; then
        echo"❗ 请输入文件夹名称，例如：new_f my_folder"
        return 1
    fi
    sudomkdir"$1"
    sudochmod 777 -R "$1"
    echo"✅ 文件夹 '$1' 创建完成，并已设置权限为 777"
}

#复制路径
fp() {
    local abs
    echo"👉 输入参数：$1"
    abs=$(realpath"$1")
    echo"👉 解析路径：$abs"

    if [ -z "$abs" ]; then
        echo"❌ 错误：无法解析路径"
        return 1
    fi

    if [ -n "$DISPLAY" ]; then
        echo -n "$abs" | xclip -selection clipboard
        echo"✅ Copied: $abs"
    else
        local b64
        b64=$(echo -n "$abs" | base64 | tr -d '\n')
        printf"\e]52;c;%s\a""$b64"
        echo"✅ Copied via OSC52: $abs"
    fi
}

#快速查看当前的文件夹大小
space() {
if [[ "$1" =~ ^-[0-9]+$ ]]; then
    depth="${1#-}"
    du --max-depth="$depth" -h .
else
    echo"❌ 用法错误：请使用格式 space -<数字>，例如 space -1"
fi
}

#快速复制
alias cpp='sudo rsync -a --progress'
```

### 2.2.2 国内软件下载源

注意！对应的是AlamaLinux8.10，其他系统版本的操作类似（问AI你想要的库叫什么名字，再问他国内有哪些镜像站）

大部分使用上海交大的软件源，速度非常可以

```
#删掉所有的镜像源
sudo rm -rf /etc/yum.repos.d/*
```

```
#编辑我们自己的镜像设置
sudo nano /etc/yum.repos.d/almalinux.repo
```

```
[baseos]
name=AlmaLinux 8.10 - BaseOS - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/BaseOS/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/BaseOS/x86_64/os/RPM-GPG-KEY-AlmaLinux

[appstream]
name=AlmaLinux 8.10 - AppStream - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/AppStream/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/AppStream/x86_64/os/RPM-GPG-KEY-AlmaLinux

[extras]
name=AlmaLinux 8.10 - Extras - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/extras/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/extras/x86_64/os/RPM-GPG-KEY-AlmaLinux

[powertools]
name=AlmaLinux 8.10 - PowerTools - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/PowerTools/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/PowerTools/x86_64/os/RPM-GPG-KEY-AlmaLinux

[highavailability]
name=AlmaLinux 8.10 - HighAvailability - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/HighAvailability/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/HighAvailability/x86_64/os/RPM-GPG-KEY-AlmaLinux

[resilientstorage]
name=AlmaLinux 8.10 - ResilientStorage - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/ResilientStorage/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/ResilientStorage/x86_64/os/RPM-GPG-KEY-AlmaLinux

[rt]
name=AlmaLinux 8.10 - RT (Real Time) - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/RT/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/RT/x86_64/os/RPM-GPG-KEY-AlmaLinux

[plus]
name=AlmaLinux 8.10 - Plus - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/plus/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/plus/x86_64/os/RPM-GPG-KEY-AlmaLinux

[devel]
name=AlmaLinux 8.10 - Devel - SJTUG
baseurl=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/devel/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=https://mirrors.sjtug.sjtu.edu.cn/almalinux/8.10/devel/x86_64/os/RPM-GPG-KEY-AlmaLinux

[epel]
name=Extra Packages for Enterprise Linux 8 - Aliyun
baseurl=https://mirrors.aliyun.com/epel/8/Everything/x86_64/
enabled=1
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/epel/RPM-GPG-KEY-EPEL-8
```

安装我们想要的软件

```
#使用当前的设置更新所有的源
sudo dnf clean all
sudo dnf makecache
sudo dnf update -y
```

```
#安装全套的构建编译软件
sudo dnf install make -y
sudo dnf groupinstall "Development Tools" -y
```

```
#一个可以看速度的解压软件
sudo dnf install pv -y
```

## 2.3 安装EDA

### 2.3.1 将安装数据传输到系统里

这里我使用的是Vmware共享文件夹

大家只要将我给出的安装包文件都放到这个路径即可：/home/test/synopsys\_2024

```
#我自己用的传输脚本
new_f /home/test/VM_Share
sudo mount -t fuse.vmhgfs-fuse .host:/Synopsys2024 /home/test/VM_Share -o allow_other
new_f /home/test/synopsys_2024
pv /home/test/VM_Share/Synopsys2024.tar.gz | tar -xzvf - -C /home/test/
modc /home/test/Synopsys2024
```

### 2.3.2 补充依赖库

将所有需要的软件合并安装

安装脚本：

```
#!/bin/bash
echo"🔧 正在安装 Verdi 和图形安装器依赖..."
sudo dnf groupinstall "Development Tools" -y
sudo dnf install libXScrnSaver.x86_64 -y
sudo dnf install -y \
    libXScrnSaver \
    xcb-util \
    xcb-util-wm \
    xcb-util-image \
    xcb-util-keysyms \
    xcb-util-renderutil \
    libXext \
    libXrender \
    libXtst \
    libXi \
    libXrandr
echo "✅ 所有依赖安装完成！"
```

### 2.3.3 开始安装SCL、Verdi、VCS

安装Synopsys的安装器

选路径的时候回车即可，在当前目录建立

```
cd Synopsys2024/Installer_5.8/
sudo ./SynopsysInstaller_v5.8.run
```

建立好我们的安装目录

**安装的目标路径不能有东西**

```
new_f /home/test/synopsys_2024
```

启动安装脚本：

```
/home/test/Synopsys2024/Installer_5.8/setup.sh
```

需要输入的源路径：

安装scl：

```
/home/test/Synopsys2024/scl_24.06/
```

安装vcs：

```
/home/test/Synopsys2024/vcs_all_vW-2024.09-SP1/
```

安装verdi：

```
/home/test/Synopsys2024/verdi_vW-2024.09-SP1/
```

检查是否安装完成

```
clear
clear
echo "✅scl的情况"
cat /home/test/installer.log | grep succes  | grep scl
echo "✅vcs的情况"
cat /home/test/installer.log | grep succes  | grep vcs
echo "✅verdi的情况"
cat /home/test/installer.log | grep succes  | grep verdi
echo "❌错误情况"
cat /home/test/installer.log | grep error
```

环境变量设置

```
###Synopsys
#这个写自己的主机名字
export SNPSLMD_LICENSE_FILE=27000@localhost.localdomain

#vcs
export VCS_HOME=/home/test/synopsys_2024/vcs/W-2024.09-SP1
export PATH=$PATH:$VCS_HOME/bin

#verdi
export LD_LIBRARY_PATH=/home/test/synopsys_2024/verdi/W-2024.09-SP1/share/PLI/VCS/linux64
export VERDI_HOME=/home/test/synopsys_2024/verdi/W-2024.09-SP1
export PATH=$PATH:$VERDI_HOME/bin
#scl
export SCL_HOME=/home/test/synopsys_2024/scl/2024.06
export PATH=$PATH:$SCL_HOME/linux64/bin
export VCS_ARCH_OVERRIDE=linux

#LICENCE
export LM_LICENSE_FILE=/home/test/synopsys_2024/scl/2024.06/admin/license/Synopsys.dat
alias lmg="lmgrd -c /home/test/synopsys_2024/scl/2024.06/admin/license/Synopsys.dat"
```

### 2.3.4 Patch/Crack

目前crack工具有多种：

SynopsysMonoSlayer

pubkey\_v1.6（里面包含了pubkey\_verify、synopsys\_checksum）

我们就全部用一遍，每个工具对所有软件的安装目录进行一遍Patch

将Patch程序复制到所有的软件目录下

复制命令

```
clear
clear

cpp /home/test/Synopsys2024/Patch_tools/* /home/test/synopsys_2024/scl/2024.06/
ls -l /home/test/synopsys_2024/scl/2024.06/ | grep pubkey_verify
ls -l /home/test/synopsys_2024/scl/2024.06/ | grep synopsys_checksum
ls -l /home/test/synopsys_2024/scl/2024.06/ | grep SynopsysMonoSlayer

cpp /home/test/Synopsys2024/Patch_tools/* /home/test/synopsys_2024/verdi/W-2024.09-SP1/
ls -l /home/test/synopsys_2024/verdi/W-2024.09-SP1/ | grep pubkey_verify
ls -l /home/test/synopsys_2024/verdi/W-2024.09-SP1/ | grep synopsys_checksum
ls -l /home/test/synopsys_2024/verdi/W-2024.09-SP1/ | grep SynopsysMonoSlayer

cpp /home/test/Synopsys2024/Patch_tools/* /home/test/synopsys_2024/vcs/W-2024.09-SP1/
ls -l /home/test/synopsys_2024/vcs/W-2024.09-SP1/ | grep pubkey_verify
ls -l /home/test/synopsys_2024/vcs/W-2024.09-SP1/ | grep synopsys_checksum
ls -l /home/test/synopsys_2024/vcs/W-2024.09-SP1/ | grep SynopsysMonoSlayer
```

SCL部分的Patch

```
cd /home/test/synopsys_2024/scl/2024.06
./pubkey_verify -y
./synopsys_checksum -y
./SynopsysMonoSlayer -a
```

标准正确的Patch结果

![](EDA安装_AI_assets/image-0008.png)

VCS部分的Patch

```
cd /home/test/synopsys_2024/vcs/W-2024.09-SP1
./pubkey_verify -y
./synopsys_checksum -y
./SynopsysMonoSlayer -a
```

标准正确的Patch结果

![](EDA安装_AI_assets/image-0009.png)

Verdi部分的Patch

```
cd /home/test/synopsys_2024/verdi/W-2024.09-SP1/
./pubkey_verify -y
./synopsys_checksum -y
./SynopsysMonoSlayer -a
```

标准正确的Patch结果

![](EDA安装_AI_assets/image-0010.png)

**Patch完成后，关机拍摄快照。**

### 2.3.5 生成证书

背景知识：

1.2019版本之后，license的.dat文件需要额外补充一些信息

2.2018及之前的synopsys 只需要生成license.dat，不需要进行Crack

3.sssverify只能测试2018及之前版本的license.daty有效性

4.开启证书服务器的时候，最好断网（不断网的影响我正在测试中）

证书操作步骤：

1.使用scl\_keygen.exe生成证书文件Synopsys.dat

![](EDA安装_AI_assets/image-0011.png)

绿色填mac地址（当前我使用的是d8bbc1149a68）

黄色填hostname

其他没必要进行修改

2.使用fix.bat对Synopsys.dat进行补充

我的建议是用cmd，然后进入到fix.bat所在的目录

然后输入下面命令即可，相信我，fix.bat修改得没问题

```
fix.bat Synopsys.dat
```

3.添加snpslmd的路径

修改证书第二行的内容（后面添加到路径就是SCL软件实际的snpslmd路径）

从

```
DAEMON snpslmd
```

修改为

```
DAEMON snpslmd /home/test/synopsys_2024/scl/2024.06/linux64/bin/snpslmd
```

4.将证书放到服务器上

我的环境里是这个路径：

```
/home/test/synopsys_2024/scl/2024.06/admin/license/
```

最终的证书路径

```
/home/test/synopsys_2024/scl/2024.06/admin/license/Synopsys.dat
```

**5.关机，断网**

6.开机，开启证书服务器

```
lmg
```

**可能会出现的问题：**

没有这个feature

这个问题我也没弄清楚是什么原因，但是有一点可以肯定，

只要Patch的时候三个软件回显的东西，跟我的截图一样，那么肯定是能过这个feature的

```
22:50:53 (snpslmd) Feature Formality-FuSa is not enabled yet
22:50:53 (snpslmd) Feature PrimeTime-C-Interface is not enabled yet
22:50:53 (snpslmd) Feature checker is not enabled yet
22:50:53 (snpslmd) Feature oemunlock is not enabled yet
22:50:53 (snpslmd) Feature BasePolicySO is not enabled yet
22:50:53 (snpslmd) Feature gui is not enabled yet
22:50:53 (snpslmd) Feature SYNOPSYS_ANOMALY is not enabled yet
22:50:53 (snpslmd) Feature PrimeTime-New-Technology10 is not enabled yet
22:50:53 (snpslmd) License server system started on localhost.localdomain
22:50:53 (snpslmd) No features to serve, exiting
22:50:53 (snpslmd) EXITING DUE TO SIGNAL 36 Exit reason 4
22:50:53 (lmgrd) snpslmd exited with status 36 (No features to serve)
22:50:53 (lmgrd) snpslmd daemon found no features.  Please correct
22:50:53 (lmgrd) license file and re-start daemons.
22:50:53 (lmgrd)
22:50:53 (lmgrd) This may be due to the fact that you are using
22:50:53 (lmgrd) a different license file from the one you expect.
22:50:53 (lmgrd) Check to make sure that:
22:50:53 (lmgrd) /home/test/synopsys_2024/scl/2024.06/admin/license/Synopsys.dat
22:50:53 (lmgrd) is the license file you want to use.
22:50:53 (lmgrd)
```

证书无效

我也遇到过，但是只能重新生成证书（实际很可能不行）

所以建议从零开始，重新搭建一个虚拟机

### 2.3.6 成功的标志

**Verdi测试**

能正常打开软件，等圈圈转完后，能正常点击界面就成功了

虚拟机的网络设置为，仅主机，就连接主机，跟外网断绝联系。这样是可以正常打开verdi的，就是要等一会而已。

**VCS测试**

进入下面这个目录，输入make

```
/home/test/synopsys_2024/vcs/W-2024.09-SP1/doc/examples/FGP/Multi_Socket_Mode
```

能正常跑完编译就是ok

### 2.3.7 如果失败了？

来吧，少年，Remake命令也准备好给你了

```
sudo rm -rf /home/test/synopsys_2024/
sudo rm -rf /home/test/installer.log
```

### 2.3.8 一些踩过的坑

安装包数据放在Windows上，Installer程序解压的时候没弄好，将Part解压错误，安装程序一直用错误的安装文件。

###### 2.3.8.0.0.1 公众号回复：Synopsys         获取相应资源（就回复Synopsys喔，不要加上后面这些文字）

###### 2.3.8.0.0.2 扫码进行技术解答

![](EDA安装_AI_assets/image-0012.jpg)
