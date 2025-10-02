# 2025-11 Codeletta 俗雅悦刊

```
11 月吉祥物 : 面壁鸟
作者 : @MrABCDEF
时间 : 2025.10.2.
| <o
|  dOD
|   j
```

## 三十分钟趣学

### 计算机介绍

作者 : @MrABCDEF
时间 : 2025.10.1.

计算机（computer），也就是我们日常生活中的 *电脑* ，是一种由一系列电子元器件组成的机器，具有计算和存储信息的能力。

#### 组成

计算机由硬件系统（hardware system）和软件系统（software system）两部分组成。
> 巧记 : hard adj. 坚硬的 -> soft adj. 柔软的； ware n. 作…用的器皿； system n. 系统

##### 硬件系统
一下是一些主要的硬件
- **处理器（Processor）** 是一台计算机的运算核心和控制核心,它可以解释计算机的指令并处理计算机中的数据。
- **内存（RAM 内部存储器或随机存储器）** 在开机状态时可以存储数据，关机后会自动清空其中的所有数据，我们用的 *操作系统* 和 *软件* 拷贝到内存才能被 CPU 取用。
- **外存（外部存储器）** 是计算机的“文件柜”，断电后数据依旧保留，用于长期保存操作系统、软件和用户文件。常见的外存有硬盘（HDD）、固态硬盘（SSD）、U盘、光盘等。外存容量通常比内存大得多，但读写速度相对较慢，CPU无法直接执行外存中的程序，必须先将数据加载到内存后才能处理。
> 注意 *内存* 和 *外存* 的区别，日常生活中经常出现错误的说法，譬如把 *外存* 说成内存，而原本的 *内存* 说成运存，读者需要注意，同时纠正身边人，改正这个错误
- **输入设备（Input Devices）** 负责 *将用户的信息或指令输入到计算机中* ，例如键盘、鼠标、扫描仪、麦克风等。它们将人类可识别的操作转换为计算机可处理的数字信号。
- **输出设备（Output Devices）** 负责将 *计算机处理后的结果呈现给用户* ，例如显示器、打印机、音响等。它们将数字信号转换为人能感知的形式，如图像、声音或纸质文档。
- **主板（Motherboard）** 是连接所有硬件的“交通枢纽”，提供电源分配、数据传输和通信通道。CPU、内存、外存、输入输出设备都通过主板上的总线（Bus）相互通信，协同完成计算任务。
- **总线（Bus）** 是主板上的一组共享传输线路，负责在CPU、内存和输入/输出设备设备之间传送地址、数据和控制信号。总线的宽度和速度直接影响整机的性能。

##### 软件系统
软件系统主要由以下几部分组成
- **操作系统（Operating System）** 是计算机硬件与用户之间的，负责管理 CPU、内存、外设等资源，让应用程序无需关心底层硬件细节即可运行。常见操作系统 OS 有 Linux、Free BSD、Net BSD、Open BSD等
- **驱动程序（Device Driver）** 是操作系统与硬件设备之间的「翻译官」，将通用的 OS 调用转换为具体设备能理解的电信号。没有驱动，再好的显卡、网卡也无法被系统识别和使用。
- **系统工具** 负责配置、监控与维护计算机运行状态，例如磁盘分区工具（如fdisk）、包管理器（apt/zypper/pacman等）等，它们通常随操作系统一起提供，也可第三方扩展。
- **中间件与运行库** 介于操作系统与应用程序之间，提供常用功能（网络通信、数据库访问、图形渲染、加密算法等），避免开发者重复造轮子。例如 glibc、Qt、ssh 等都属于这一层。
- **应用程序** 直接面向用户解决具体问题：浏览器、办公软件、游戏、IDE（集成开发环境）等。它们调用下层接口，将硬件算力转化为实际生产力或娱乐体验。

#### 用途
计算机可以处理数据、辅助办公、上网娱乐，还可以用于科研、设计、工业控制、AI训练等，几乎覆盖全领域，是现代社会的核心工具。

计算机还有很多有趣的知识，这里就不一一赘述，读者可以自行了解。读者需要掌握打字、开机等基本技能。

### 认识 Linux

作者 : @MrABCDEF
时间 : 2025.10.2.

#### 介绍

##### Linux 是啥？

- 内核（Kernel）+ GNU 工具 + 软件包 = 操作系统
- **免费、开源、可定制**，从手机（Android）到超级计算机都在用
- 发行版（Distribution）= 厂商打包好的 Linux 套装，新手推荐 Debian linux

Linux，一般指GNU/Linux（Linux 只是一个内核，内核并不可以直接使用，因为他通常搭配GNU套件，因此这么称呼），是一种 *免费使用和自由传播* 的 *类 UNIX 操作系统* ，其内核由林纳斯·本纳第克特·托瓦兹（Linus Benedict Torvalds）于1991年10月5日首次发布。
##### 为啥玩 Linux ?

玩 Linux 无非三点：
1. 自由，不受控制（这一点，Windows 要好好反思一些），免费，开源，没有后门（这一点，Windows 也要好好反思一些）
2. 还是自由，想换主题？自己编译！想精简？随便整。
3. 硬件要求极低（这一点，Windows 更有要好好反思一些）

同时，类 UNIX 有一种独特的美感——

- **优雅的 shell** ：一条管道，把几个小程序串成“乐高塔”，像写诗一样解决大问题；  
  `ls | grep txt | wc -l` 三击回车，瞬间告诉你目录里有多少文本文件，无需鼠标，无需等待。

- **一切皆文件** ：硬盘、键盘、甚至CPU，都藏在 `/dev` 或 `/proc` 某个普通文件里，读写它们就像读写文本——统一、简洁、可预测。

```
titus@divus-titus:~/Codeletta$ ls /dev
acpi_thermal_rel  core             dm-2         full       hwrng         mapper  null       port    rfkill    stdin   tty10  tty17  tty23  tty3   tty36  tty42  tty49  tty55  tty61  ttyS1    userfaultfd  vcs5   vcsa3  vcsu1  vcsu8        video1
autofs            cpu_dma_latency  dma_heap     fuse       initctl       media0  nvme0      ppp     rtc       stdout  tty11  tty18  tty24  tty30  tty37  tty43  tty5   tty56  tty62  ttyS2    v4l          vcs6   vcsa4  vcsu2  vfio         watchdog
block             cuse             dri          gpiochip0  input         mei0    nvme0n1    psaux   rtc0      tpm0    tty12  tty19  tty25  tty31  tty38  tty44  tty50  tty57  tty63  ttyS3    vcs          vcs7   vcsa5  vcsu3  vga_arbiter  watchdog0
btrfs-control     disk             drm_dp_aux0  hidraw0    kmsg          mem     nvme0n1p1  ptmx    shm       tpmrm0  tty13  tty2   tty26  tty32  tty39  tty45  tty51  tty58  tty7   udmabuf  vcs1         vcs8   vcsa6  vcsu4  vhci         zero
bus               divus-titus-vg   drm_dp_aux1  hidraw1    kvm           mqueue  nvme0n1p2  ptp0    snapshot  tty     tty14  tty20  tty27  tty33  tty4   tty46  tty52  tty59  tty8   uhid     vcs2         vcsa   vcsa7  vcsu5  vhost-net
char              dm-0             fb0          hpet       log           net     nvme0n1p3  pts     snd       tty0    tty15  tty21  tty28  tty34  tty40  tty47  tty53  tty6   tty9   uinput   vcs3         vcsa1  vcsa8  vcsu6  vhost-vsock
console           dm-1             fd           hugepages  loop-control  ng0n1   nvram      random  stderr    tty1    tty16  tty22  tty29  tty35  tty41  tty48  tty54  tty60  ttyS0  urandom  vcs4         vcsa2  vcsu   vcsu7  video0
titus@divus-titus:~/Codeletta$ 
```

> 你看，里面 tty、内存（如/dev/mem）、硬盘（如/dev/nvme0n1）等竟然也都是文件

- **静默即成功** ：没有弹窗，没有“叮咚”，命令执行完不吭声，只把结果留给你；出错时才开口，这种“惜字如金”的克制，让每一次输出都值得信任。

- **可组合的小工具哲学** ：`find` 负责找人，`grep` 负责挑词，`awk` 负责切列，`sort` 负责排队……每个程序只做一件事，可以组合形成复杂的功能

- **文本即通用货币** ：配置、日志、数据库导出、甚至图像元数据，都能用 `cat` 一窥究竟，即使不用专有软件，也能在终端里洞察一切——透明，是 Unix 美学的底色。

#### 如何获取 Linux

Linux Linux 只是一个内核，内核并不可以直接使用，因此我们需要下载一个 Linux 发行版。

你有三种方法去安装 Linux :
- 使用容器
- 安装虚拟机
- 在实体机上安装

如果你已经装过了，当我什么也没有说。
如果你是其他系统，我建议选择容器，虚拟机太麻烦了（大，性能要求高），实体机会让你失去原本的系统（对于那些使用家长或别人电脑的可能会被打成肉饼）。虚拟机、实体机网络上有很多教程就不一一赘述了，这里，我只讲简单的容器。

##### 容器安装 Linux

容器使用 *宿主机的操作系统内核* ，并在其自身环境中隔离应用程序进程。因此，容器快速启动、停止和运行。简单的将容器是 *共享一个内核的隔离小房间* ，开机秒进、关机秒退，互不打扰，省资源。有了它，你就不必在宿主机安装一个操作系统了。

> 笔者注：值得一提的是，对于使用家长或别人电脑的读者，这简直是太爽了，出了问题终于不用背锅了（事实上家长或别人可能会说:"都是你装容器搞的"）。笔者小学的亲身经历，出了问题都是我的错。

要在容器里安装 Linux，首先就得安装容器。

###### Windows 篇

虽然 Windows 是一个 *可恶的、闭源的、商业化、优化差、后门多*的操作系统*，但是仍然有大量的用户。唉，算了，读者是无辜的！所以我需要讲 Windows 下容器的安装教程。

首先安装一个容器软件，就两部
1. 打开 https://podman-desktop.io/downloads ，每错，*网站是英文的，没关系* ，不要怕，不用你看懂，找到 Windows那边，点击 **Download now** 即可。
2. 双击下载好的 **安装包** -> 无脑 **Next** -> Finish，桌面出现图标，完工！

###### Mac OS 篇

虽然我没有用过 Mac OS，但是类 UNIX 系统大体是一样的。

打开 shell，复制命令即可

```
brew install podman
podman machine init && podman machine start
```

###### Linux 篇

既然用 Linux 了，就不必在去安一遍吧？想学，教你吧！

Debian 为例
```
sudo apt install -y podman
```
###### 一样的

安装好，就要在容器里安装 Linux 了。

在此，我建议安装 Alphine Linux，首先，它很小;其次，它功能完善。

1. 安装系统镜像。请使用浏览器打开链接
```
https://mirror.nju.edu.cn/alpine/latest-stable/releases/x86_64/alpine-minirootfs-3.22.1-x86_64.tar.gz
```

2. 制作你的容器镜像。import alpine-minirootfs-3.22.1-x86_64.tar.gz改成你下载的文件的地址，这里的 my-alphine 可以改成任意名字， **:** 后面是版本号，随便填
```
podman import alpine-minirootfs-3.22.1-x86_64.tar.gz my-alpine:3.22.1
```

3. 运行，注意改成自己写的名字和版本
```
podman run -it --rm my-alpine:3.22 /bin/sh
```

然后，你应该看到这样的画面
```
titus@divus-titus:~/CodelettaAlphine$ podman run -it --rm codeletta-alpine:3.22.1 /bin/sh
/ # 
```

> 小贴士：如果想要退出，可以输入 exit 然后回车。

## 小玩具

学这这么多知识，想必读者头都大了，歇息，玩会儿。

### sl 大火车

进入 Alphine Linux。

1. 首先下载 sl。 **apk add** 可以下载一个软件包， **--nochache** 是安装完清理安装包。
```
apk add --no-cache sl
``` 

2. 运行
```
sl
```

接下来你就可以看到终端前面一辆火车自右向左飞驰而来
