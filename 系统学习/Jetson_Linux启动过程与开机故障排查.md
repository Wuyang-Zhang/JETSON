# Jetson / Linux 启动过程与开机故障排查：系统学习笔记

> 适用对象：正在学习 Jetson、Linux、systemd、驱动、V4L2、网络与嵌入式系统启动机制的工程学习者
> 核心目标：不仅知道“开机顺序”，还要理解每一层**为什么存在、负责什么、与上下层怎么衔接、坏了是什么症状、怎么排查**。

---

# 1. 先建立总框架：Jetson 开机到底发生了什么？

可以先把 Jetson 的启动过程简化为：

```text
Jetson 上电
    ↓
BootROM
    ↓
Firmware / UEFI / Bootloader
    ↓
Linux Kernel
    ↓
initramfs
    ↓
真正的 Ubuntu Root Filesystem
    ↓
/sbin/init → systemd（PID 1）
    ↓
Ubuntu 系统服务
    ↓
GDM
    ↓
Wayland / Xorg
    ↓
GNOME 桌面
    ↓
你的 Python / C++ 应用
```

如果只想记最核心的 8 个阶段，可以记：

```text
① 上电
② BootROM
③ Firmware / UEFI / Bootloader
④ Linux Kernel + Drivers
⑤ initramfs + 挂载真正 RootFS
⑥ systemd + Ubuntu Services
⑦ GDM + Wayland/Xorg
⑧ GNOME Desktop / 用户程序
```

整个启动过程，本质上就是：

> **硬件从“只有电”开始，逐级获得越来越强的运行能力，最终让 Linux 内核接管硬件，再让用户空间和桌面系统运行起来。**

---

# 2. 上电阶段：机器只是“有电”，还没有 Ubuntu

Jetson 接通电源之后，CPU、RAM、NVMe、USB、网卡等硬件逐渐获得供电。

但这时候：

- Ubuntu 没有运行；
- Linux Kernel 没有运行；
- systemd 没有运行；
- `/home`、`/usr` 等文件系统还没有被挂载；
- Python 更不存在于当前执行环境。

CPU 复位之后会从芯片规定好的启动入口开始执行第一段代码。

这通常涉及：

```text
Reset
  ↓
Reset Vector
  ↓
BootROM
```

这里的 **Reset Vector** 可以理解为：

> CPU 复位之后，硬件规定的“第一条指令应该从哪里取”。

---

# 3. BootROM 是什么？

## 3.1 定义

BootROM 是 SoC 芯片内部固化的一小段只读启动代码。

特点：

- 芯片制造阶段就已经存在；
- 用户一般不能像修改普通文件一样修改它；
- 程序体积很小；
- 功能非常有限；
- 它负责启动“下一阶段”。

可以理解为：

```text
CPU刚醒
 ↓
BootROM
 ↓
“我去寻找下一棒”
```

BootROM 可能负责：

- 最基础的芯片初始化；
- 判断启动模式；
- 安全启动相关检查；
- 从指定位置加载后续启动代码；
- Recovery 模式相关入口。

---

# 4. Firmware、UEFI、Bootloader 到底有什么区别？

这是启动知识里最容易混淆的一组概念。

---

## 4.1 Firmware：固件，是一个“大类”

**Firmware（固件）不是某一个固定程序，而是一类靠近硬件的软件。**

它通常存储在：

- ROM
- Flash
- EEPROM
- 芯片内部非易失存储区域

中。

Firmware 可以存在于各种设备内部：

```text
主板 → UEFI Firmware
SSD → SSD Controller Firmware
网卡 → NIC Firmware
GPU → GPU Firmware
摄像头 → Camera Firmware
```

因此：

> **Firmware 不等于“启动程序”。**

很多设备在系统运行过程中也一直依赖 firmware。

### 例子：SSD

Linux 不会直接控制 NAND Flash 每一个物理单元，而更像：

```text
Linux
 ↓
NVMe Driver
 ↓
SSD Controller
 ↓
SSD Firmware
 ↓
NAND Flash
```

SSD Firmware 负责：

- 磨损均衡；
- 坏块管理；
- ECC；
- Flash 映射；
- TRIM；
- 数据搬移。

---

## 4.2 UEFI 是什么？

UEFI：

```text
Unified Extensible Firmware Interface
统一可扩展固件接口
```

它是一套现代启动固件标准和运行环境。

传统 PC 常见：

```text
BIOS
 ↓
Bootloader
 ↓
Operating System
```

现代系统越来越常见：

```text
UEFI
 ↓
OS Loader / Bootloader
 ↓
Operating System
```

UEFI 能做很多事情：

- 初始化部分硬件；
- 识别磁盘；
- 识别 EFI System Partition；
- 管理 Boot Entry；
- 决定 Boot Order；
- 加载 `.efi` 可执行程序；
- 提供标准化启动服务。

所以 UEFI 本身既属于 firmware，又深度参与 boot。

---

## 4.3 Bootloader 是什么？

Bootloader 可以拆成：

```text
boot + loader
启动 + 加载器
```

最核心职责：

> **找到操作系统需要的启动内容，把它们放入 RAM，准备参数，然后把 CPU 控制权交给 Kernel。**

Linux Kernel 一开始只是存储设备上的数据，例如：

```text
/boot/Image
```

Bootloader 要做：

```text
NVMe / eMMC 上的 Kernel
        ↓
       读取
        ↓
        RAM
        ↓
设置 Kernel 启动参数
        ↓
CPU 跳转到 Kernel Entry
```

---

## 4.4 三者关系

最重要的一句话：

> **Firmware 是大类；UEFI 是一种现代 firmware 体系；Bootloader 描述的是“加载 OS”这一角色。**

它们不是严格平级概念。

可以粗略画成：

```text
Firmware
├── 各种设备 Firmware
└── 系统启动 Firmware
       └── UEFI
             ↓
        Bootloader / OS Loader
             ↓
          Linux Kernel
```

不同平台具体实现不同，所以不要死记“UEFI 和 Bootloader 必须是两个完全独立的软件”。

---

# 5. 为什么启动需要这么多级？

一个很自然的问题是：

> 为什么 BootROM 不直接启动 Linux？

因为机器刚上电时能力很有限。

例如：

```text
CPU：能执行非常有限的代码
RAM：可能还没准备好
NVMe：可能还不能正常读取
USB：没初始化
Linux：还完全不存在
```

所以计算机采用**分阶段启动**：

```text
极小的程序
 ↓
更强一点的程序
 ↓
完整启动环境
 ↓
Linux Kernel
```

这就是 **Boot Chain（启动链）**。

可以类比多级火箭：

```text
第一级：先让系统具备最基本能力
第二级：初始化更多硬件
第三级：找到和加载 Kernel
最终：Linux 接管整机
```

---

# 6. Bootloader 为什么要把 Kernel、Device Tree、initrd 放到 RAM？

Bootloader 最关键的工作之一可以概括为：

> **从永久存储介质读取 Linux 启动需要的关键内容，放入 RAM，并准备好交给 Kernel。**

例如：

```text
NVMe / eMMC
│
├── Kernel
├── Device Tree
└── initrd / initramfs
        │
        │ Bootloader读取
        ▼
RAM
│
├── Kernel
├── Device Tree
└── initramfs
        │
        ▼
CPU 跳转到 Kernel
```

这里有三个关键对象：

1. Kernel
2. Device Tree
3. initrd / initramfs

---

# 7. Kernel 是什么？

Kernel 就是操作系统内核。

Linux Kernel 主要负责：

```text
Linux Kernel
├── CPU调度
├── 进程管理
├── 内存管理
├── 中断管理
├── 文件系统
├── 网络协议栈
├── 驱动框架
├── 系统调用
└── 安全与权限基础机制
```

在 ARM64 Jetson 上，Kernel 镜像常见形式之一是：

```text
/boot/Image
```

但磁盘上的 `Image` 文件只是“静态数据”。

它必须先被 Bootloader 读取到 RAM，CPU 才能从 Kernel 的入口地址开始执行。

---

# 8. Device Tree 是什么？

## 8.1 本质

Device Tree 是：

> **Linux Kernel 用来理解这块硬件平台结构的一份硬件描述数据。**

它不是可执行程序，而是数据。

常见编译后的形式：

```text
.dtb
```

Device Tree 可能描述：

```text
CPU
RAM
GPIO Controller
UART
I2C
SPI
USB
PCIe
时钟
中断
电源 regulator
reserved memory
板级设备
```

---

## 8.2 为什么需要 Device Tree？

Linux Kernel 相对通用，它不能在所有地方写死：

```text
这里一定有 UART
UART地址一定是多少
GPIO一定怎么接
PCIe控制器一定如何配置
```

所以 Kernel 需要外部硬件描述。

逻辑是：

```text
Kernel
+
Device Tree
=
通用内核代码
+
当前这块板子的硬件描述
```

可以类比你自己的工程：

```text
vision_gateway.py
+
config.yaml
```

程序本身负责逻辑，配置文件描述当前具体环境。

---

# 9. initrd 和 initramfs 是什么？

严格说：

- `initrd`：initial RAM disk
- `initramfs`：initial RAM filesystem

现代 Linux 更常使用 initramfs，但日常讨论里很多人仍然习惯把它叫 initrd。

最重要的理解是：

> **它是 Linux 真正挂载 Ubuntu 根文件系统之前使用的一个临时、精简的用户空间环境。**

---

# 10. 为什么需要 initramfs？

假设真正 Ubuntu 安装在：

```text
/dev/nvme0n1p1
```

Kernel 要挂载它：

```text
mount /dev/nvme0n1p1 /
```

但 Kernel 可能需要：

- NVMe 相关支持；
- 某些存储模块；
- 文件系统模块；
- LVM；
- RAID；
- 磁盘加密工具；
- 设备发现工具；

才能找到真正 rootfs。

如果这些启动必需内容没有全部静态编进 Kernel，就会出现经典“鸡生蛋”问题：

```text
我要读取真正 rootfs
 ↓
但我需要驱动和工具

驱动和工具在哪里？
 ↓
可能就在 rootfs 里
```

initramfs 就是为了解决这个问题。

---

# 11. 临时文件系统 initramfs 里面到底有什么？

一个典型 initramfs 可能看起来像：

```text
initramfs
├── /init
├── /bin
├── /sbin
├── /usr
├── /lib
├── /lib64
├── /dev
├── /proc
├── /sys
├── /run
└── 各种启动脚本和配置
```

里面最重要的内容包括：

## 11.1 `/init`

临时环境里非常关键的第一个用户态程序。

它负责：

```text
加载必要模块
 ↓
等待启动磁盘出现
 ↓
找到真正 rootfs
 ↓
挂载真正 rootfs
 ↓
切换根文件系统
```

---

## 11.2 基础命令

例如：

```text
sh
mount
mkdir
cat
modprobe
```

很多精简系统会依赖 BusyBox 或类似工具。

---

## 11.3 共享库

如果里面的程序是动态链接的，就需要：

```text
libc
动态链接器
各种 .so
```

否则这些程序自己也无法运行。

---

## 11.4 内核模块

可能包括：

```text
存储驱动
文件系统模块
RAID模块
LVM相关模块
其他启动必需模块
```

---

## 11.5 设备管理逻辑

用于：

```text
发现 /dev/nvme0n1
发现分区
等待 root device
创建/管理设备节点
```

---

## 11.6 磁盘与加密工具

如果系统使用：

```text
LUKS
LVM
RAID
特殊文件系统
```

initramfs 中就可能包含：

```text
cryptsetup
lvm相关工具
mdadm相关工具
```

---

# 12. initramfs 和真正 Ubuntu 的 `/` 不是同一个

这是非常关键的概念。

启动早期：

```text
/
= initramfs 的根目录
```

此时你看到的：

```text
/bin
/lib
/dev
/init
```

属于临时环境。

之后找到真正 rootfs，例如：

```text
/dev/nvme0n1p1
```

完成切换后：

```text
/
= 真正 Ubuntu 根文件系统
```

此时：

```text
/home
/usr
/var
/etc
```

才来自真正 Ubuntu。

所以启动过程中可以理解为：

```text
临时 /
 ↓
找到真正系统
 ↓
switch_root / pivot-like transition
 ↓
真正 /
```

---

# 13. Kernel 是“内核态”吗？

不是。

这是必须严格区分的概念。

---

## 13.1 Kernel 是软件

Kernel 是一组实际存在的程序代码：

```text
scheduler
memory manager
VFS
TCP/IP stack
device drivers
system call implementation
```

---

## 13.2 Kernel Mode 是 CPU 权限状态

“内核态”描述的是：

> **CPU 当前正在以高权限执行代码。**

所以：

```text
Kernel
   ↓
主要运行在 Kernel Mode
```

但不能写成：

```text
Kernel = Kernel Mode
```

因为：

- Kernel 是软件；
- Kernel Mode 是 CPU 权限级别/运行状态。

---

# 14. 用户态和内核态是什么？

操作系统为了隔离普通应用和系统核心，把执行权限分层。

简单理解：

```text
用户态 User Mode
   ↓ 低权限

内核态 Kernel Mode
   ↓ 高权限
```

在 ARM64 中，你经常会接触：

```text
EL0 → 普通用户程序
EL1 → Linux Kernel
```

这里 EL 是 Exception Level。

可以先粗略对应：

```text
EL0 ≈ User Mode
EL1 ≈ Kernel Mode
```

实际 ARM 特权架构还可以有更高 EL，但对普通 Linux 用户空间/Kernel 理解来说先抓住 EL0 和 EL1 即可。

---

# 15. 为什么用户程序不能直接控制硬件？

比如 Python 不能随便：

```text
直接修改页表
直接关闭中断
直接访问任意物理地址
直接控制网卡寄存器
直接改 Kernel 内存
```

否则一个程序 bug 就可能把整个系统直接搞死。

所以：

```text
普通应用
 ↓
System Call
 ↓
Kernel
 ↓
Driver / Kernel subsystem
 ↓
Hardware
```

---

# 16. System Call：用户态如何进入内核态

假设 Python：

```python
f = open("abc.txt")
```

它并不会自己直接访问 NVMe。

实际链路更像：

```text
Python
 ↓
运行库
 ↓
openat() system call
 ↓
CPU从用户态进入内核态
 ↓
Linux Kernel
 ↓
VFS
 ↓
文件系统
 ↓
块设备层
 ↓
NVMe Driver
 ↓
NVMe SSD
```

Kernel 完成后：

```text
Kernel
 ↓
返回结果
 ↓
CPU回到用户态
 ↓
Python继续执行
```

---

# 17. Socket 例子：把之前的网络知识串起来

例如：

```python
sock.send(data)
```

真实结构可以理解为：

```text
你的 Python 程序
User Space
   ↓
socket库
   ↓
send() syscall
====================
进入 Kernel
====================
Socket层
   ↓
TCP
   ↓
IP
   ↓
网卡驱动
   ↓
网卡硬件
```

所以：

```text
Python/socket API
= 用户态

TCP/IP 核心协议栈、驱动
= 主要在 Kernel
```

---

# 18. 操作系统是不是“用户态”？

也不是。

完整操作系统通常包含：

```text
Operating System
├── Kernel
│   └── Kernel Space
│
└── User Space
    ├── init/systemd
    ├── glibc
    ├── shell
    ├── system services
    ├── network manager
    ├── display manager
    └── desktop environment
```

Ubuntu 可以粗略理解成：

```text
Ubuntu
├── Linux Kernel
├── systemd
├── GNU/Linux用户空间工具
├── apt/dpkg
├── NetworkManager
├── sshd
├── GDM
└── GNOME
```

所以：

> **Ubuntu ≠ Linux Kernel**

更准确地说：

> Linux 严格意义上主要指 Kernel；Ubuntu 是以 Linux Kernel 为核心的一整套 Linux 发行版。

---

# 19. root 用户和 Kernel Mode 不是一回事

这也是极易混淆的概念。

例如：

```bash
sudo python test.py
```

Python 进程可能：

```text
UID = 0
```

也就是 root。

但是它依然是：

```text
用户态进程
```

仍然不能随便执行内核特权操作。

所以：

```text
root
= 用户空间权限体系中的超级用户
```

而：

```text
Kernel Mode
= CPU硬件权限层面的高权限执行状态
```

这是两个维度。

---

# 20. `/sbin/init` 是什么？

Linux Kernel 完成自身初始化后，需要启动真正的用户空间。

传统约定中非常重要的入口就是：

```text
/sbin/init
```

可以理解为：

> **Kernel 启动的第一个完整用户空间初始化程序。**

现代 Ubuntu 中，它通常最终对应：

```text
systemd
```

因此常见逻辑是：

```text
Linux Kernel
 ↓
/sbin/init
 ↓
systemd
 ↓
PID 1
```

---

# 21. 为什么 systemd 是 PID 1？

PID：

```text
Process ID
```

Kernel 启动用户空间时，第一个关键用户进程就是 init，所以它获得：

```text
PID = 1
```

在现代 Ubuntu：

```text
PID 1 ≈ systemd
```

你可以查看：

```bash
ps -p 1 -f
```

以及：

```bash
pstree -p
```

可以看到 systemd 和它管理的大量服务。

---

# 22. systemd 启动什么？

systemd 是 Ubuntu 用户空间里的“总启动管理器”。

它会启动和管理大量 unit，例如：

```text
systemd
├── systemd-journald.service
├── systemd-udevd.service
├── NetworkManager.service
├── ssh.service
├── gdm.service
├── docker.service
└── 你自己的 vision-gateway.service
```

所以你写：

```bash
sudo systemctl enable vision-gateway.service
```

本质上就是告诉 systemd：

> 这项服务在满足启动依赖条件后，也应该进入系统启动流程。

---

# 23. `/init` 和 `/sbin/init` 不要混

如果系统有 initramfs，可以理解成两个阶段：

```text
Kernel
 ↓
initramfs
 ↓
/init
 ↓
找到真正 rootfs
 ↓
切换到真正 Ubuntu /
 ↓
/sbin/init
 ↓
systemd
```

区别：

| 程序           | 阶段            | 主要职责                   |
| -------------- | --------------- | -------------------------- |
| `/init`      | initramfs       | 找到并切换到真正 rootfs    |
| `/sbin/init` | 真正 Ubuntu     | 启动完整用户空间           |
| systemd        | Ubuntu 用户空间 | 管理服务和整个用户空间启动 |

---

# 24. GDM 是什么？

GDM：

```text
GNOME Display Manager
```

它主要负责：

> **图形登录界面和用户图形会话入口。**

它不是 GNOME 桌面本身。

大致：

```text
systemd
 ↓
GDM
 ↓
Wayland / Xorg
 ↓
登录界面
 ↓
用户认证
 ↓
GNOME Session
 ↓
GNOME Desktop
```

所以：

```text
GDM
≠
GNOME Desktop
```

---

# 25. 为什么黑屏不一定等于系统没启动？

这是 Jetson 工程排障中非常重要的判断。

假设：

```text
Kernel ✔
rootfs ✔
systemd ✔
NetworkManager ✔
sshd ✔
GDM ✘
```

表现可能是：

```text
屏幕黑
没有桌面
```

但你仍然可以：

```bash
ssh nvidia@<Jetson-IP>
```

进去。

所以：

> **桌面不出来，只说明图形栈可能有问题，不等于整个 Ubuntu 没启动。**

---

# 26. Jetson 一般会在哪些层发生开机问题？

可以按照启动链逐层分析。

---

## 26.1 电源 / 硬件层

症状：

```text
完全没反应
反复复位
风扇动一下又停
无法稳定上电
```

可能原因：

- 电源不足；
- 输入电压异常；
- 接触不良；
- PMIC/硬件故障；
- 外设导致供电或硬件异常。

这时候 Linux 甚至可能完全没有运行。

---

## 26.2 BootROM / Firmware / UEFI / Bootloader 层

症状：

```text
进不了 Linux
卡启动界面
启动项异常
找不到启动设备
```

可能原因：

- Boot Order 错误；
- 启动介质异常；
- bootloader/firmware损坏；
- QSPI相关启动内容异常；
- NVMe启动项异常。

---

## 26.3 Kernel 层

典型严重故障：

```text
Kernel panic
```

Kernel Panic 可以理解为：

> Kernel 遇到了无法安全继续运行的严重错误。

可能原因：

- Kernel 镜像有问题；
- Kernel/module版本不匹配；
- 严重驱动 bug；
- Device Tree 严重错误；
- 存储关键路径失败；
- 内存/硬件异常；
- 关键文件系统无法继续。

---

## 26.4 Device Tree 层

Device Tree 错误可能导致：

轻度：

```text
GPIO不可用
摄像头不出现
UART异常
I2C设备缺失
```

严重：

```text
PCIe异常
NVMe无法发现
关键硬件初始化失败
```

如果系统 rootfs 就在 NVMe 上，那么：

```text
PCIe / NVMe失败
 ↓
找不到rootfs
 ↓
系统无法进入Ubuntu
```

---

## 26.5 initramfs / rootfs 层

典型表现：

```text
Waiting for root device...
```

或者进入：

```text
(initramfs)
```

这通常说明：

> Kernel 已经启动，但真正的 Ubuntu 根文件系统没有成功找到或挂载。

可能原因：

- `/dev/nvme0n1p1` 没出现；
- root= 参数错误；
- UUID 错；
- NVMe/PCIe问题；
- 文件系统损坏；
- 存储驱动问题。

---

## 26.6 systemd 层

可能进入：

```text
emergency mode
```

或者：

```text
某些 service failed
```

但此时 Kernel 和 rootfs 可能已经完全正常。

例如：

```text
vision-gateway.service failed
```

只代表你的应用服务没起来，不代表 Jetson 整体没启动。

---

## 26.7 GDM / Wayland / GNOME 层

表现：

```text
黑屏
登录界面不出现
登录后马上退出
桌面崩溃
```

如果 SSH 正常：

```text
BootROM ✔
Bootloader ✔
Kernel ✔
rootfs ✔
systemd ✔
network ✔
sshd ✔
```

重点就应该转向：

```text
GDM
GPU Driver
Wayland / Xorg
GNOME
```

---

# 27. “开机崩溃”常见症状与故障层对应

| 表现                        | 优先怀疑                            |
| --------------------------- | ----------------------------------- |
| 完全没反应                  | 电源 / 硬件                         |
| 一直反复重启                | 电源 / Firmware / Kernel / 硬件     |
| 卡在启动 Logo               | UEFI / Bootloader / 启动设备        |
| 能进 UEFI 但找不到系统      | Boot Order / 存储 / OS Loader       |
| 出现`Kernel panic`        | Kernel / 驱动 / DT / 内存           |
| `Waiting for root device` | initramfs / NVMe / rootfs           |
| 掉进`(initramfs)`         | rootfs / 文件系统 / 存储            |
| `emergency mode`          | mount / systemd / fstab / 关键 unit |
| 黑屏但 SSH 正常             | GDM / GPU / Wayland / GNOME         |
| 系统正常但应用没启动        | `.service` / Python程序           |
| 某应用不断重启              | systemd Restart策略 + 程序持续失败  |

---

# 28. 为什么“突然断电”值得警惕？

Jetson 现场作业很容易直接总电源断电。

如果系统正在：

```text
写文件
写journal
写数据库
写配置
apt/dpkg安装
写视频
写模型结果
```

突然断电，可能产生：

```text
文件内容未落盘
文件系统元数据异常
数据库损坏
应用状态损坏
```

ext4 有 journaling，确实比没有日志机制的文件系统更抗断电，但：

> **journaling 不是“随便断电绝对安全”。**

所以工程设备最好考虑：

- 正常 shutdown；
- 关机信号；
- UPS / 超级电容；
- 只读根文件系统方案；
- 数据分区；
- 写入策略优化；
- 避免关键更新期间断电。

---

# 29. 磁盘满也会造成“像崩了一样”

常见问题：

```bash
df -h
```

如果：

```text
/
100%
```

可能造成：

- 日志无法写；
- 临时文件无法创建；
- socket/runtime 文件失败；
- 服务启动失败；
- 数据库失败；
- 桌面登录异常；
- apt/dpkg 出错。

Jetson 上很容易占空间的内容包括：

```text
Conda 环境
PyTorch/CUDA库
Docker镜像
模型
录制视频
journal
pip cache
apt cache
```

---

# 30. systemd 服务崩溃和系统崩溃不是一回事

例如：

```text
systemd
 ↓
vision-gateway.service
 ↓
python vision_gateway.py
 ↓
程序报错退出
```

如果 service 配置：

```ini
Restart=on-failure
RestartSec=3
```

会出现：

```text
启动
 ↓
崩
 ↓
3秒
 ↓
再次启动
 ↓
再次崩
```

这时：

```text
Kernel ✔
Ubuntu ✔
systemd ✔
网络 ✔
```

只不过：

```text
你的应用 ✘
```

工程排障一定要区分“系统级崩溃”和“应用级崩溃”。

---

# 31. 工程师最重要的排障原则：最后成功到哪一层？

不要一遇到问题就重刷系统。

先问：

> **启动链最后成功到哪一步？**

例如：

```text
BootROM ✔
UEFI ✔
Kernel ✔
rootfs ✔
systemd ✔
Network ✔
GDM ✘
```

那就不要再折腾 Bootloader。

因为 Bootloader 早就完成任务了。

又例如：

```text
可以 SSH
```

至少强烈说明这些部分基本已经工作：

```text
BootROM
Bootloader
Kernel
rootfs
systemd
网络驱动
网络协议栈
NetworkManager/相关网络配置
sshd
```

此时重点应该查更上层。

---

# 32. Jetson 开机故障树

```text
Jetson开机异常
       │
       ▼
有任何上电反应吗？
   ├── 没有
   │     ↓
   │   电源 / 硬件
   │
   └── 有
         ↓
UEFI/启动界面正常吗？
   ├── 否
   │     ↓
   │   Firmware / Bootloader
   │
   └── 是
         ↓
Kernel有输出吗？
   ├── 否
   │     ↓
   │   Bootloader / Kernel加载问题
   │
   └── 是
         ↓
Kernel panic吗？
   ├── 是
   │     ↓
   │   Kernel / Driver / DT / Hardware
   │
   └── 否
         ↓
找到 rootfs 吗？
   ├── 否
   │     ↓
   │   initramfs / NVMe / rootfs / UUID
   │
   └── 是
         ↓
systemd正常吗？
   ├── 否
   │     ↓
   │   mount / unit / system service
   │
   └── 是
         ↓
能SSH吗？
   ├── 否
   │     ↓
   │   网络 / sshd / firewall / config
   │
   └── 能
         ↓
桌面正常吗？
   ├── 否
   │     ↓
   │   GDM / Wayland / Xorg / GPU / GNOME
   │
   └── 是
         ↓
应用正常吗？
         ↓
   你的 Python / C++ / service
```

---

# 33. 系统还能 SSH 时，第一批排查命令

## 33.1 看失败服务

```bash
systemctl --failed
```

目的：

> 看本次系统中有哪些 systemd unit 已经失败。

---

## 33.2 看本次启动错误日志

```bash
journalctl -b -p err..alert
```

其中：

```text
-b
= 当前 boot

-p err..alert
= error 到 alert 等较严重级别
```

---

## 33.3 看 Kernel 日志

```bash
journalctl -k -b
```

或者：

```bash
dmesg -T
```

重点关注：

```text
NVMe
PCIe
USB
GPU
network
firmware
driver
filesystem
I/O error
timeout
```

---

## 33.4 看磁盘

```bash
df -h
```

目的：

```text
根分区是否满
```

---

## 33.5 看块设备与文件系统

```bash
lsblk -f
```

可以看到：

- NVMe；
- 分区；
- 文件系统；
- UUID；
- mount point。

---

## 33.6 看 Kernel 启动参数

```bash
cat /proc/cmdline
```

这里可能包含：

```text
root=
console=
rootwait
rw
```

等。

---

# 34. Jetson 自动重启过：怎么查“上一次死之前”的日志？

先：

```bash
journalctl --list-boots
```

你可能看到：

```text
-2
-1
 0
```

通常：

```text
0  = 当前启动
-1 = 上一次启动
-2 = 上上次启动
```

查看上一次完整日志：

```bash
journalctl -b -1
```

只看上一次 Kernel：

```bash
journalctl -k -b -1
```

这对于：

```text
“Jetson刚刚突然重启了”
```

特别重要。

---

# 35. Linux 根本没起来时：为什么串口特别重要？

如果 Kernel 或 initramfs 阶段就挂了：

```text
网络没起来
↓
SSH不存在
```

这时调试工具应该往更底层走：

```text
UART Serial Console
```

串口可能看到：

```text
Bootloader log
UEFI log
Kernel log
Kernel panic
initramfs error
systemd early log
```

所以对于“真正开机级故障”：

> **串口 Console 往往比 HDMI 和 SSH 更底层。**

---

# 36. Recovery Mode 是什么角色？

如果正常系统完全起不来，Jetson 平台通常还有恢复/刷写路径。

概念上：

```text
Jetson进入Recovery状态
 ↓
Host PC识别设备
 ↓
重新刷写启动相关组件
 ↓
重新写 Kernel / rootfs 等
```

所以：

> 软件系统坏掉，不等于硬件板卡一定报废。

但也不要一有问题就直接重刷。

正确顺序应该是：

```text
先定位故障层
 ↓
能修配置就修配置
 ↓
能修rootfs就修rootfs
 ↓
确实启动链损坏再考虑flash
```

---

# 37. Driver 和 Firmware 的区别

这组概念也必须分开。

## Driver

通常：

```text
运行在主CPU
属于Kernel的一部分或Kernel模块
```

例如：

```text
uvcvideo
nvme
以太网驱动
USB驱动
```

Driver 的核心问题：

> **操作系统如何控制某个设备。**

---

## Firmware

可能：

```text
运行在设备自己的Controller / MCU / DSP
```

核心问题：

> **设备自身内部如何工作。**

例如摄像头链路：

```text
你的Python
 ↓
OpenCV
 ↓
V4L2
 ↓
Kernel Camera Driver
 ↓
USB / CSI
 ↓
Camera Firmware
 ↓
Sensor
```

---

# 38. V4L2、NetworkManager、systemd 在整个架构里的位置

把之前学的知识放回完整系统。

---

## 38.1 V4L2

V4L2 是 Linux 内核的视频设备框架/接口体系。

```text
用户程序
 ↓
OpenCV / GStreamer
 ↓
V4L2 API
================
Kernel
================
V4L2 subsystem
 ↓
Camera Driver
 ↓
Camera Hardware
```

---

## 38.2 NetworkManager

NetworkManager 主要是用户空间网络管理服务。

```text
NetworkManager
User Space
 ↓
Netlink / System Calls 等
================
Kernel
================
Linux Networking Subsystem
 ↓
NIC Driver
 ↓
Network Card
```

所以：

> NetworkManager 不是真正的数据包底层执行者，Kernel networking subsystem 才是核心底层。

---

## 38.3 systemd

systemd：

```text
User Space
PID 1
```

它负责：

```text
启动服务
管理服务
依赖关系
重启策略
启动target
关机流程
```

但：

> systemd 不是 Kernel。

---

# 39. systemd、journald、你的 Python 程序如何衔接？

如果：

```text
vision-gateway.service
```

由 systemd 启动：

```text
systemd
 ↓
ExecStart=
 ↓
Python Interpreter
 ↓
vision_gateway.py
```

程序的 stdout/stderr 可以被 systemd/journald 收集：

```text
Python print()/stderr
 ↓
pipe/socket
 ↓
systemd-journald
 ↓
journal
 ↓
journalctl
```

所以：

```bash
journalctl -u vision-gateway.service
```

可以查看你的服务日志。

---

# 40. 三种“崩溃”一定要区分

## 40.1 应用崩溃

```text
Python Exception
Segmentation fault
应用退出
```

通常：

```text
系统仍然活着
```

---

## 40.2 用户空间服务崩溃

例如：

```text
NetworkManager失败
GDM失败
某service失败
```

Kernel 可能完全正常。

---

## 40.3 Kernel 崩溃

例如：

```text
Kernel panic
```

这是真正系统核心层面的严重故障。

影响范围完全不同。

---

# 41. 从 CPU 权限角度看完整系统

```text
┌──────────────────────────────────────┐
│             User Space               │
│                                      │
│ Python                               │
│ vision_gateway.py                    │
│ GNOME                                │
│ GDM                                  │
│ sshd                                 │
│ NetworkManager                       │
│ systemd                              │
│ glibc                                │
│                                      │
│          ARM64: EL0                  │
└─────────────────┬────────────────────┘
                  │
            System Call
                  │
                  ▼
┌──────────────────────────────────────┐
│            Kernel Space              │
│                                      │
│ Linux Kernel                         │
│ ├── Scheduler                        │
│ ├── Memory Manager                   │
│ ├── VFS                              │
│ ├── TCP/IP                           │
│ ├── USB                              │
│ ├── V4L2                             │
│ └── Drivers                          │
│                                      │
│          ARM64: EL1                  │
└─────────────────┬────────────────────┘
                  │
                  ▼
               Hardware
```

---

# 42. 从“存储”和“运行”角度理解开机

可以把：

```text
NVMe / eMMC
```

理解成：

> 仓库

而：

```text
RAM
```

理解成：

> 工作台

开机前：

```text
仓库：
Kernel
DTB
initramfs
Ubuntu rootfs
程序文件
```

Bootloader 先把启动关键内容搬到工作台：

```text
RAM：
Kernel
DTB
initramfs
```

之后 Kernel 挂载真正 rootfs。

注意：

> **整个 Ubuntu 不会在开机时全部一次性复制进 RAM。**

应用和文件通常按需读取、映射、缓存。

---

# 43. 推荐的 Jetson 启动故障排查顺序

以后实际遇到问题，可以固定按这个顺序。

## 第 1 步：看硬件有没有正常上电

检查：

```text
电源
LED
风扇
串口
异常重启
```

---

## 第 2 步：看启动固件是否工作

关注：

```text
UEFI
启动Logo
Boot Menu
启动介质
```

---

## 第 3 步：看 Kernel 是否成功启动

关注：

```text
Kernel log
panic
driver error
Device Tree
```

---

## 第 4 步：看 rootfs 是否找到

关注：

```text
Waiting for root device
(initramfs)
NVMe
UUID
filesystem
```

---

## 第 5 步：看 systemd

```bash
systemctl --failed
journalctl -b
```

---

## 第 6 步：看网络

```bash
ip addr
ip route
systemctl status NetworkManager
systemctl status ssh
```

---

## 第 7 步：看图形桌面

```bash
systemctl status gdm
```

以及相关 GPU / Wayland / Xorg 日志。

---

## 第 8 步：最后才看你的应用

```bash
systemctl status vision-gateway.service
journalctl -u vision-gateway.service
```

不要把“应用没起来”直接当成“Jetson系统崩了”。

---

# 44. 一个完整工程案例

假设现象：

> Jetson 上电后显示器黑屏，但是另一台电脑能 SSH。

推理：

```text
能SSH
 ↓
说明CPU已经运行
 ↓
BootROM基本成功
 ↓
Bootloader基本成功
 ↓
Kernel已经成功
 ↓
rootfs已经成功挂载
 ↓
systemd工作
 ↓
网卡驱动和网络协议栈工作
 ↓
网络配置工作
 ↓
sshd工作
```

所以重点不应该是：

```text
重新刷Kernel
重新刷Bootloader
```

而应该先查：

```text
GDM
GPU Driver
Wayland/Xorg
GNOME
显示输出
```

这就是“按层定位”的价值。

---

# 45. 第二个工程案例

现象：

```text
启动时出现：
Waiting for root device...
```

推理：

```text
Bootloader至少已经加载Kernel
 ↓
Kernel已经执行
 ↓
现在卡在寻找真正rootfs
```

优先查：

```text
NVMe是否识别
PCIe是否正常
root= 是否正确
UUID是否正确
initramfs是否有必要支持
文件系统是否损坏
```

而不是先查：

```text
GNOME
GDM
Python
```

因为这些层根本还没有机会启动。

---

# 46. 第三个工程案例

现象：

```text
Jetson桌面正常
SSH正常
但是 vision_gateway.py 没运行
```

说明：

```text
BootROM ✔
Bootloader ✔
Kernel ✔
rootfs ✔
systemd ✔
network ✔
GDM ✔
GNOME ✔
```

此时重点：

```bash
systemctl status vision-gateway.service
journalctl -u vision-gateway.service -b
```

检查：

- `ExecStart=` 路径；
- Python 环境；
- conda 环境；
- WorkingDirectory；
- 权限；
- 依赖；
- 端口占用；
- Restart 策略。

---

# 47. 核心术语速查表

| 名词           | 核心含义                                |
| -------------- | --------------------------------------- |
| BootROM        | 芯片上电后最先执行的固化启动代码        |
| Firmware       | 靠近硬件的一类底层软件                  |
| UEFI           | 现代标准化启动 Firmware 环境            |
| Bootloader     | 找到并加载操作系统的启动程序/角色       |
| Kernel         | 操作系统核心软件                        |
| Device Tree    | 描述板级硬件结构的数据                  |
| initramfs      | 真正 rootfs 之前的临时启动用户空间      |
| RootFS         | 真正系统的根文件系统`/`               |
| User Space     | 普通用户态程序的运行空间                |
| Kernel Space   | Kernel使用的受保护空间                  |
| User Mode      | CPU低权限执行模式                       |
| Kernel Mode    | CPU高权限执行模式                       |
| root           | 用户空间里的超级用户，不等于Kernel Mode |
| system call    | 用户态请求Kernel服务的标准入口          |
| `/init`      | initramfs阶段的启动程序                 |
| `/sbin/init` | 正式系统中的init入口                    |
| systemd        | 现代Ubuntu常见PID 1，用户空间总管理器   |
| GDM            | GNOME图形登录管理器                     |
| GNOME          | 桌面环境                                |
| V4L2           | Linux视频设备框架/API                   |
| NetworkManager | 用户空间网络配置管理服务                |
| journald       | systemd日志服务                         |
| Kernel Panic   | Linux内核无法继续安全运行的严重错误     |

---

# 48. 最终应形成的整体认识

不要把 Jetson 看成一个“Ubuntu 黑盒”。

应该把它理解成分层系统：

```text
Hardware
   ↓
BootROM / Firmware
   ↓
UEFI / Bootloader
   ↓
Linux Kernel
   ↓
Drivers / Kernel Subsystems
   ↓
initramfs
   ↓
Ubuntu RootFS
   ↓
systemd
   ↓
System Services
   ↓
GDM / GNOME
   ↓
Python / C++ Application
```

任何一个现象都应该问：

> **这个问题发生在哪一层？**

而不是直接问：

> “Jetson是不是坏了？”

---

# 49. 最值得背下来的五句话

1. **Firmware 是大类，UEFI 属于启动 Firmware；Bootloader 的核心角色是加载操作系统。**
2. **Kernel 是软件，Kernel Mode 是 CPU 权限状态，两者不是一个概念。**
3. **Ubuntu 不是只有用户态，也不是只有 Kernel；它由 Kernel 和完整用户空间共同组成。**
4. **initramfs 是临时启动工具箱，它的核心任务是找到并挂载真正 rootfs。**
5. **Jetson 排障最重要的不是“重刷”，而是判断启动链最后成功到哪一层。**

---

# 50. 建议实际练习

在一台正常 Jetson 上依次运行：

```bash
# PID 1是谁
ps -p 1 -f

# 看进程树
pstree -p

# 看Kernel启动参数
cat /proc/cmdline

# 看块设备
lsblk -f

# 看根分区空间
df -h

# 看本次Kernel日志
journalctl -k -b

# 看失败服务
systemctl --failed

# 看本次严重错误
journalctl -b -p err..alert

# 看启动历史
journalctl --list-boots

# 看上一次启动日志
journalctl -b -1
```

练习时不要只看输出，而要问：

```text
这个命令属于哪一层？
它能证明启动链已经成功到哪里？
如果这个命令还能执行，哪些层一定已经工作？
```

做到这一点以后，你就从“会敲 Linux 命令”开始真正进入“会做系统级故障定位”的阶段。
