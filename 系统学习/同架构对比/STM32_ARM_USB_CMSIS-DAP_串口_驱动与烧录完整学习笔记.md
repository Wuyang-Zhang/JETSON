# STM32、ARM、USB、CMSIS-DAP、串口与驱动：从硬件到软件的完整体系

> 一份面向嵌入式初学者的系统复习笔记  
> 核心目标：把 STM32、Jetson、ARM、CMSIS-DAP、USB、UART、COM 口、驱动、枚举/匹配/注册、VS Code 编译烧录等看似零散的概念串成一套完整的工程认知。

---

## 目录

1. [先建立一张总地图](#1-先建立一张总地图)
2. [STM32 只有一个核心吗？](#2-stm32-只有一个核心吗)
3. [STM32 和 Jetson 都是 ARM，为什么差别这么大？](#3-stm32-和-jetson-都是-arm为什么差别这么大)
4. [单核 STM32 为什么能同时控制多个外设？](#4-单核-stm32-为什么能同时控制多个外设)
5. [CMSIS-DAP 到底是什么？](#5-cmsis-dap-到底是什么)
6. [COM9、CDC、HID、SWD、UART 的关系](#6-com9cdchidswduart-的关系)
7. [USB 和 UART 是不是同一种总线？](#7-usb-和-uart-是不是同一种总线)
8. [一根 USB 线为什么能同时传调试和串口数据？](#8-一根-usb-线为什么能同时传调试和串口数据)
9. [USB 的通信格式、地址、Interface 和 Endpoint](#9-usb-的通信格式地址interface-和-endpoint)
10. [到底是谁决定什么时候发送哪种 USB 数据？](#10-到底是谁决定什么时候发送哪种-usb-数据)
11. [为什么串口在设备异常时经常还能看到信息？](#11-为什么串口在设备异常时经常还能看到信息)
12. [串口通常打印什么调试信息？](#12-串口通常打印什么调试信息)
13. [串口是不是程序员预留的“保底入口”？](#13-串口是不是程序员预留的保底入口)
14. [枚举、匹配、注册、调度、状态机](#14-枚举匹配注册调度状态机)
15. [把 USB、串口、摄像头和网卡放进同一套 Linux 模型](#15-把-usb串口摄像头和网卡放进同一套-linux-模型)
16. [`/dev`、`/sys`、`/proc` 到底分别是什么？](#16-devsysproc-到底分别是什么)
17. [STM32 里面有没有驱动？](#17-stm32-里面有没有驱动)
18. [VS Code 能不能烧录 STM32？](#18-vs-code-能不能烧录-stm32)
19. [编译器从哪里来？arm-none-eabi-gcc 是什么？](#19-编译器从哪里来arm-none-eabi-gcc-是什么)
20. [从源码到 STM32 Flash 的完整链路](#20-从源码到-stm32-flash-的完整链路)
21. [工程师排障思维](#21-工程师排障思维)
22. [核心概念速查表](#22-核心概念速查表)

---

# 1. 先建立一张总地图

以后接触任何嵌入式设备，都可以先问五个问题：

```text
① 物理设备是什么？
        ↓
② 它通过什么总线/接口连接？
        ↓
③ 谁负责驱动这个硬件？
        ↓
④ 系统把它抽象成什么接口？
        ↓
⑤ 应用程序最终通过什么 API 使用？
```

例如 USB 虚拟串口：

```text
STM32 / 调试板
      ↓
USB
      ↓
USB CDC 驱动
      ↓
Windows：COM9
Linux：/dev/ttyACM0
      ↓
Serial API
      ↓
串口助手 / Python / C++
```

摄像头：

```text
Camera
  ↓
USB
  ↓
UVC Driver
  ↓
V4L2
  ↓
/dev/video0
  ↓
OpenCV / GStreamer
```

网卡：

```text
NIC
 ↓
PCIe / USB
 ↓
NIC Driver
 ↓
Linux Network Subsystem
 ↓
eth0 / enp... / wlan...
 ↓
Socket / NetworkManager
```

**核心思想：**

> 硬件提供能力，协议定义规则，驱动负责操作硬件，操作系统提供抽象，应用程序使用抽象。

很多“自动发生”的事情，本质上只是底层规则和程序已经被别人提前写好了。

---

# 2. STM32 只有一个核心吗？

不能说所有 STM32 都只有一个核心。

以常见的 **STM32F407VET6** 为例：

```text
STM32F407
└── ARM Cortex-M4
    └── 单 CPU Core
```

因此 STM32F407 是：

- MCU
- ARM Cortex-M4
- 单核

但 STM32 家族也存在双核产品，例如某些 STM32H7：

```text
STM32H747
├── Cortex-M7
└── Cortex-M4
```

因此正确表述是：

> STM32 是一个 MCU 产品家族，大量型号为单核，也有双核型号；STM32F407 属于单核 Cortex-M4 MCU。

---

# 3. STM32 和 Jetson 都是 ARM，为什么差别这么大？

“ARM”不是一颗具体 CPU。

可以粗略理解：

```text
ARM 体系
│
├── 指令集架构
│
├── CPU Core / IP
│   ├── Cortex-M
│   ├── Cortex-A
│   └── ...
│
└── 芯片厂商基于 ARM 体系设计产品
    ├── ST → STM32
    ├── NVIDIA → Jetson SoC
    ├── Qualcomm → Snapdragon
    └── ...
```

## Cortex-M

主要面向：

- MCU
- 实时控制
- GPIO
- Timer
- PWM
- ADC
- CAN
- UART
- SPI
- I2C
- 电机控制

例如：

```text
Encoder
   ↓
STM32
   ↓
PID
   ↓
PWM
   ↓
H-Bridge
   ↓
Motor
```

## Cortex-A / 高性能应用处理器

主要面向：

- Linux
- 多进程
- 虚拟内存
- OpenCV
- Python
- ROS
- 网络服务
- AI 推理

Jetson 还包含：

```text
ARM CPU
+
NVIDIA GPU
+
Tensor Core
+
DLA
+
ISP
+
视频编解码器
+
PCIe / USB / Ethernet 等
```

因此 Jetson 是典型的**异构计算平台**。

### 对比

| 项目 | STM32F407 | Jetson |
|---|---|---|
| 类型 | MCU | 高性能 SoC / 计算平台 |
| CPU | Cortex-M4 | 多核 ARM CPU |
| OS | 裸机 / RTOS | Linux |
| GPU | 无高性能 CUDA GPU | NVIDIA GPU |
| 实时控制 | 很强 | 通常不是主要优势 |
| AI | 非主要用途 | 很强 |
| GPIO/Timer/PWM | 核心能力 | 有，但通常不是核心定位 |
| Python/OpenCV/PyTorch | 通常不这么使用 | 常规使用 |

机器人中常见：

```text
Camera
  ↓
Jetson
  ├── 视觉
  ├── AI
  ├── 决策
  └── 轨迹规划
       ↓
CAN / UART / Ethernet
       ↓
STM32
  ├── Encoder
  ├── PID
  ├── PWM
  └── 实时控制
       ↓
Motor / Hydraulic / Actuator
```

---

# 4. 单核 STM32 为什么能同时控制多个外设？

**CPU 核心数量 ≠ 芯片只能同时做几件事情。**

STM32 内部还有大量独立硬件外设：

```text
                 STM32
┌────────────────────────────────┐
│ Cortex-M4 CPU                  │
│                                │
│ Timer     UART      CAN        │
│ ADC       SPI       I2C        │
│ DMA       GPIO      Interrupt  │
└────────────────────────────────┘
```

例如 CPU 配置 Timer：

```text
PWM frequency = 20 kHz
Duty = 60%
```

配置完成后，不需要 CPU 每次手工拉高/拉低 GPIO。

Timer 硬件自己产生 PWM：

```text
CPU
 ↓ 配置一次
Timer
 ↓ 自动工作
PWM
 ↓
Motor Driver
```

DMA 也是类似：

```text
UART
 ↓
DMA
 ↓
RAM

CPU → 同时执行其他任务
```

因此单核 MCU 可以通过：

- 外设硬件
- 中断
- DMA
- Timer
- 状态机

实现大量并发行为。

---

# 5. CMSIS-DAP 到底是什么？

CMSIS-DAP 是 ARM 生态中的一种标准调试访问方案。

可以理解成：

> PC 和 ARM Cortex-M MCU 之间的调试桥梁。

典型链路：

```text
PC
 ↓ USB
CMSIS-DAP Debugger
 ↓ SWD
STM32
```

它可以帮助：

- 下载程序
- 擦写 Flash
- 设置断点
- 暂停 CPU
- 单步执行
- 查看寄存器
- 查看内存

它和以下工具属于相近角色：

- ST-LINK
- J-Link
- DAPLink / CMSIS-DAP 调试器

注意：

> CMSIS-DAP 不是 STM32F407 CPU 本身。

---

# 6. COM9、CDC、HID、SWD、UART 的关系

假设电脑识别到：

```text
设备：CMSIS-DAP
串口：COM9
串口接口：CMSIS-DAP CDC
调试接口：CMSIS-DAP HID
VID/PID：C251:F001
```

可以理解为：

```text
                         PC
                          │
                         USB
                          │
                 CMSIS-DAP Device
                          │
             ┌────────────┴────────────┐
             │                         │
        HID Interface             CDC Interface
             │                         │
      CMSIS-DAP Debug                COM9
             │                         │
            SWD                       UART
             │                         │
             └──────────┬──────────────┘
                        ↓
                    STM32F407
```

## HID

HID = Human Interface Device。

虽然鼠标、键盘经常使用 HID，但 HID 也可以作为 CMSIS-DAP 的 USB 通信承载方式。

调试链：

```text
Keil / Debugger
 ↓
CMSIS-DAP HID
 ↓
USB
 ↓
CMSIS-DAP Hardware
 ↓
SWD
 ↓
STM32
```

## CDC

CDC = Communications Device Class。

它可以让 USB 设备向操作系统表现为通信设备/虚拟串口。

```text
CMSIS-DAP CDC
 ↓
Windows Driver
 ↓
COM9
```

## COM9

COM9 是 Windows 给这个串口抽象分配的名称。

它不是：

- STM32 的第 9 个 UART
- USB Endpoint 9
- 一个新的物理串口

而是 Windows 的设备命名。

---

# 7. USB 和 UART 是不是同一种总线？

不是。

它们是两套不同的通信体系。

典型 USB-to-UART 链：

```text
Application
   ↓
COM9
   ↓
CDC / Serial Driver
   ↓
USB Host Controller
   ↓
========= USB =========
   ↓
Bridge / Debug MCU
   ↓
========= UART =========
   ↓
STM32
```

电脑这一段：

> USB

桥接器到 STM32：

> UART

COM9：

> 操作系统的软件抽象。

### UART

典型信号：

```text
TX
RX
GND
```

通常约定：

```text
115200 baud
8 data bits
No parity
1 stop bit
```

即：

```text
115200 8N1
```

### USB

USB 有：

- Host / Device
- Descriptor
- VID/PID
- Device Address
- Configuration
- Interface
- Endpoint
- Packet
- Transaction
- Transfer

复杂度远高于 UART。

---

# 8. 一根 USB 线为什么能同时传调试和串口数据？

关键概念：

> **Multiplexing（复用）**

同一根 USB 物理链路可以承载多个逻辑通信通道。

例如：

```text
同一根 USB
   │
   ├── HID Debug
   ├── CDC Serial
   └── ...
```

在 USB 2.0 中，物理数据通常通过 D+ / D− 传输。

线上可能按时间交错：

```text
时间 →

[HID][CDC][CDC][HID][CDC]...
```

并不是：

```text
一根物理线专门调试
另一根物理线专门串口
```

USB 使用：

```text
Device Address
+
Endpoint
```

来区分目标。

可以类比网络：

```text
IP Address + Port
```

注意：只是帮助理解，USB Endpoint 和 TCP Port 不是同一种机制。

---

# 9. USB 的通信格式、地址、Interface 和 Endpoint

## 9.1 USB Device Address

Host 会给 USB Device 分配地址。

经典 USB 设备地址字段为 7 bit：

```text
0 ~ 127
```

地址 0 有特殊用途，主要用于设备刚连接、尚未完成地址配置阶段。

## 9.2 Endpoint Number

Endpoint Number 通常为 4 bit：

```text
0 ~ 15
```

Endpoint 0 很特殊：

> 每个 USB Device 都必须支持 EP0，用于控制传输和枚举。

## 9.3 Interface

Interface 表示一个设备提供的逻辑功能。

例如复合设备：

```text
USB Device
│
├── Interface 0
│   └── HID Debug
│
└── Interface 1
    └── CDC Serial
```

可以把：

- Device 类比成一栋楼
- Interface 类比成部门
- Endpoint 类比成收发窗口

## 9.4 Endpoint Address

例如：

```text
0x81
```

二进制：

```text
1000 0001
```

常见解释：

```text
bit7 = 1 → IN
低位 endpoint number = 1
```

所以：

```text
0x81 → EP1 IN
0x01 → EP1 OUT
```

IN / OUT 是站在 **USB Host** 角度：

```text
IN  = Device → Host
OUT = Host → Device
```

---

## 9.5 USB Packet

不同 USB Packet 格式不同，但可以概念化为：

```text
┌──────┬─────┬──────────────┬─────┐
│ SYNC │ PID │ Fields/Data  │ CRC │
└──────┴─────┴──────────────┴─────┘
```

Packet 类型包括：

- Token Packet
- Data Packet
- Handshake Packet
- SOF 等

Token Packet 中会包含用于寻址的字段，例如：

```text
ADDR
ENDP
```

### 示例

Host 要向：

```text
Device Address = 5
Endpoint = 2
```

发送数据 `0x41`：

```text
Host                         Device 5
 │
 │ OUT ADDR=5 EP=2
 │────────────────────────────→
 │
 │ DATA: 0x41
 │────────────────────────────→
 │
 │             ACK
 │←────────────────────────────
```

典型 OUT transaction 可以理解为：

```text
OUT Token
   ↓
DATA
   ↓
ACK
```

IN：

```text
Host                         Device
 │
 │ IN ADDR=5 EP=2
 │────────────────────────────→
 │
 │           DATA
 │←────────────────────────────
 │
 │ ACK
 │────────────────────────────→
```

这体现了 USB 的 Host-centric 特性。

---

## 9.6 PID 不要和 Product ID 混淆

USB 中会碰到两种 PID 说法。

### VID/PID 中的 PID

```text
VID = Vendor ID
PID = Product ID
```

属于设备身份信息。

### USB Packet PID

Packet Identifier，例如：

```text
IN
OUT
SETUP
DATA0
DATA1
ACK
NAK
STALL
```

两者完全不同。

---

## 9.7 Descriptor

设备刚接入时，Host 不知道它有什么能力。

因此设备提供 Descriptor：

```text
Device Descriptor
│
├── VID
├── PID
├── USB Version
└── ...
     ↓
Configuration Descriptor
     ↓
Interface Descriptor
     ↓
Endpoint Descriptor
```

这就是 USB 的**自描述机制**。

---

# 10. 到底是谁决定什么时候发送哪种 USB 数据？

需要分层回答。

## 第一层：谁决定“要发什么？”

应用程序。

例如串口助手：

```text
User 输入 "hello"
 ↓
Serial Application
 ↓
COM9
```

Keil：

```text
点击 Read Memory
 ↓
Debugger
 ↓
CMSIS-DAP Command
```

所以：

```text
串口内容 → 串口应用/设备程序决定
调试命令 → Debugger 决定
```

## 第二层：谁决定走哪个 Endpoint？

主要由：

```text
Descriptor
+
Driver
```

决定。

例如：

```text
CDC → EP2
HID → EP1
```

应用程序通常不需要自己处理 Endpoint。

## 第三层：谁决定什么时候真正占用 USB 物理链路？

主要由：

> USB Host Controller + OS USB Stack

负责调度。

例如：

```text
CDC Request
HID Request
Mouse Request
Camera Request
     ↓
USB Host Scheduling
     ↓
[Camera][Mouse][CDC][Camera][HID]...
```

所以：

> 软件层可以并发提出请求，但物理总线上的事务会按照 USB 规则被调度。

---

# 11. 为什么串口在设备异常时经常还能看到信息？

因为 UART：

- 简单
- 层级低
- 依赖少
- 经常被专门作为 Console / Debug Port

例如网络日志可能依赖：

```text
Application
 ↓
Python
 ↓
Socket
 ↓
TCP/IP
 ↓
Network Driver
 ↓
NIC
 ↓
Network
```

UART Console 可能只有：

```text
Kernel / Firmware
 ↓
UART Driver/Register
 ↓
UART Hardware
 ↓
TX
```

因此系统如果死在：

```text
Linux Kernel Init
```

那么：

- SSH 可能根本没起来
- NetworkManager 可能没起来
- 用户程序没起来

但 UART Console 可能已经工作。

### Jetson/Linux 启动

```text
Power On
 ↓
BootROM
 ↓
Bootloader / UEFI
 ↓
Linux Kernel
 ↓
systemd
 ↓
NetworkManager
 ↓
SSH
 ↓
Application
```

串口可能从很早阶段就输出：

```text
Boot...
Loading kernel...
Starting kernel...
Kernel panic...
```

所以嵌入式工程经常把 UART 当作重要的故障观测入口。

但是：

> 串口不是永远有效。

如果：

- 没初始化 UART
- 电源掉了
- CPU 完全不执行
- UART 时钟没开
- 引脚配置错误
- 硬件损坏

一样不会输出。

---

# 12. 串口通常打印什么调试信息？

常见五类。

## 12.1 启动流程

```text
[BOOT] STM32F407 start
[INIT] UART OK
[INIT] CAN OK
[INIT] Motor OK
```

## 12.2 关键变量

```text
[MOTOR] target=120 rpm actual=116 rpm pwm=62%
```

## 12.3 通信数据

```text
[UART RX] AA 01 03 00 FF
[CAN RX] ID=0x201 DLC=8 ...
[MODBUS] write reg 2 = 35
```

## 12.4 状态机

```text
[STATE] IDLE -> RUNNING
[STATE] RUNNING -> ERROR
```

## 12.5 错误/异常

```text
[ERROR] encoder timeout
[FAULT] HardFault
PC=0x08001234
LR=0xFFFFFFF9
```

推荐格式：

```text
[时间][模块][级别] 内容
```

例如：

```text
[12.341][MOTOR][INFO] target=100 actual=96
[12.356][CAN][RX] id=0x201
[12.410][SYS][ERROR] encoder timeout
```

注意不要高频疯狂打印。

例如 1 kHz 控制循环不应该每 1 ms 都打印大量文本，否则串口和 `printf` 本身可能影响实时性。

---

# 13. 串口是不是程序员预留的“保底入口”？

很多工程里确实如此，但不是天然如此。

UART 本身只是通信能力。

如果程序员写：

```c
printf("Boot OK\r\n");
```

它可以作为日志输出。

如果进一步实现：

```text
status
motor 1 50
reboot
```

就可以成为交互式维护终端：

```text
Serial Console
 ↓
Command Parser
 ↓
status / motor / reboot
 ↓
Device Control
```

如果代码根本没有实现串口：

```text
UART未初始化
+
没有发送程序
+
没有命令解析
```

那么串口不会“自己打印”。

即使看到 Linux/Jetson 开机自动打印：

```text
BootROM...
UEFI...
Linux...
systemd...
```

也仍然是：

```text
BootROM code
Bootloader code
Kernel printk
Console service
```

主动产生的数据。

**UART 只是通道，不会自己创造日志。**

---

# 14. 枚举、匹配、注册、调度、状态机

这是理解“为什么设备看起来自动工作”的核心。

## 14.1 枚举 Enumeration

回答：

> 系统里来了什么设备？

USB：

```text
Device Connected
 ↓
Host Detect
 ↓
Reset
 ↓
Read Descriptor
 ↓
Assign Address
 ↓
Read Configuration
 ↓
Configure Device
```

枚举就是：

> 从“有一个未知设备”变成“知道它是谁、有什么能力”。

---

## 14.2 匹配 Matching

回答：

> 谁负责这个设备？

例如：

```text
USB Device
Class = CDC
 ↓
OS 查找 Driver
 ↓
CDC ACM Driver Match
 ↓
Bind
```

匹配失败可能表现为：

```text
Unknown Device
No Driver
黄色感叹号
```

---

## 14.3 注册 Registration

驱动接管设备后，还要把能力挂进系统框架。

例如：

```text
USB CDC Driver
 ↓
Register TTY Device
 ↓
/dev/ttyACM0
```

摄像头：

```text
UVC Driver
 ↓
Register V4L2 Device
 ↓
/dev/video0
```

网卡：

```text
NIC Driver
 ↓
Register net_device
 ↓
eth0 / enp...
```

所以：

```text
枚举 = 发现/识别
匹配 = 找谁负责
注册 = 把能力接入系统
```

---

## 14.4 调度 Scheduling

回答：

> 多个任务都想使用有限资源，谁什么时候运行？

CPU：

```text
Thread A
Thread B
Thread C
 ↓
Scheduler
 ↓
CPU Core
```

USB：

```text
Camera
Mouse
CDC
HID
 ↓
USB Host Scheduling
 ↓
Physical Bus
```

调度的核心：

> 有限资源下，按照规则分配执行机会。

---

## 14.5 状态机 State Machine

回答：

> 系统当前是什么状态？下一步允许进入什么状态？

例如电机：

```text
OFF
 ↓
INITIALIZING
 ↓
READY
 ↓
RUNNING
 ↓
FAULT
```

USB Device：

```text
Detached
 ↓
Attached
 ↓
Powered
 ↓
Default
 ↓
Addressed
 ↓
Configured
```

NetworkManager：

```text
Disconnected
 ↓
Connecting
 ↓
Obtaining IP
 ↓
Connected
```

V4L2：

```text
Open
 ↓
Set Format
 ↓
Allocate Buffer
 ↓
Queue Buffer
 ↓
Stream On
 ↓
Capture
```

所谓“自动”，往往就是：

```text
Event
 ↓
State Machine
 ↓
Driver / Component
 ↓
Scheduler
 ↓
Next State
```

---

# 15. 把 USB、串口、摄像头和网卡放进同一套 Linux 模型

## 串口

```text
Application
 ↓
PySerial
 ↓
/dev/ttyACM0
 ↓
TTY Subsystem
 ↓
CDC ACM Driver
 ↓
USB Subsystem
 ↓
USB Controller
 ↓
Hardware
```

## 摄像头

```text
OpenCV / GStreamer
 ↓
V4L2
 ↓
/dev/video0
 ↓
UVC Driver
 ↓
USB
 ↓
Camera
```

## 网卡

```text
Application
 ↓
Socket
 ↓
TCP/IP
 ↓
Linux Network Subsystem
 ↓
NIC Driver
 ↓
PCIe / USB
 ↓
NIC
```

统一模型：

```text
                 User Space
────────────────────────────────────
Application
   │
   ├── PySerial
   ├── OpenCV
   └── Socket
   ↓
════════════ System Call Boundary ═══
                 Kernel
────────────────────────────────────
TTY / V4L2 / Network
        ↓
Device Driver
        ↓
Bus Subsystem
        ↓
Hardware Controller
════════════════════════════════════
                Hardware
```

---

# 16. `/dev`、`/sys`、`/proc` 到底分别是什么？

## `/dev`

主要是：

> 设备访问入口。

例如：

```text
/dev/ttyACM0
/dev/ttyUSB0
/dev/video0
/dev/i2c-0
/dev/sda
```

## `/sys`

主要体现：

> Linux 设备模型、总线、驱动、设备属性和关系。

例如：

```text
/sys/bus/usb/
/sys/class/tty/
/sys/class/video4linux/
/sys/class/net/
```

## `/proc`

主要体现：

> 进程和内核运行信息。

例如：

```text
/proc/PID/cmdline
/proc/PID/cwd
/proc/cpuinfo
/proc/meminfo
```

简记：

```text
/dev → 使用设备
/sys → 看设备/驱动/总线关系
/proc → 看进程和系统运行状态
```

---

# 17. STM32 里面有没有驱动？

有。

但 STM32 裸机里的驱动和 Linux Kernel Driver 所处层级不同。

STM32：

```text
Application
 ↓
HAL / LL / Custom Driver
 ↓
Register
 ↓
Peripheral Hardware
```

例如：

```c
HAL_UART_Transmit(&huart1, data, len, 1000);
```

最终会操作 USART 外设寄存器。

STM32Cube 工程常见：

```text
Drivers/
├── CMSIS/
└── STM32F4xx_HAL_Driver/
    ├── Inc/
    └── Src/
        ├── stm32f4xx_hal_gpio.c
        ├── stm32f4xx_hal_uart.c
        ├── stm32f4xx_hal_tim.c
        └── stm32f4xx_hal_can.c
```

### HAL

高级抽象：

```c
HAL_GPIO_WritePin(...)
HAL_UART_Transmit(...)
HAL_CAN_Start(...)
```

### LL

更接近寄存器：

```c
LL_USART_Enable(...)
LL_GPIO_SetOutputPin(...)
```

### 直接寄存器

还可以：

```c
GPIOA->ODR |= (1 << 5);
```

因此：

> STM32 驱动通常就是固件的一部分，与应用一起编译、链接、烧入 Flash。

Linux：

```text
User Application
 ↓
System Call
 ↓
Kernel
 ↓
Kernel Driver
 ↓
Hardware
```

这是两种不同的软件体系。

---

# 18. VS Code 能不能烧录 STM32？

可以。

但是：

> VS Code 自己不是烧录器，也不是 ARM 编译器。

它主要是：

- 编辑器
- 扩展平台
- 调试前端
- Task 管理器
- Terminal

真正工作的是：

```text
VS Code
│
├── arm-none-eabi-gcc → 编译
├── arm-none-eabi-gdb → 调试
├── OpenOCD / pyOCD → Debug Server
└── CMSIS-DAP → 硬件调试器
```

典型链：

```text
VS Code
 ↓
Cortex-Debug
 ↓
GDB
 ↓
OpenOCD / pyOCD
 ↓
CMSIS-DAP
 ↓
SWD
 ↓
STM32F407
```

---

# 19. 编译器从哪里来？arm-none-eabi-gcc 是什么？

STM32F407 是 ARM Cortex-M4。

在 Windows PC 上编译给 STM32 使用的代码属于：

> Cross Compilation（交叉编译）

```text
Windows x86-64
     │
arm-none-eabi-gcc
     ↓
ARM Cortex-M4 Machine Code
     ↓
STM32F407
```

常见编译器：

```text
arm-none-eabi-gcc
```

名字可以粗略拆成：

```text
arm  → ARM 目标
none → 不针对普通桌面 OS
eabi → Embedded ABI
gcc  → GNU Compiler Collection
```

工具链里通常还有：

```text
arm-none-eabi-gcc
arm-none-eabi-g++
arm-none-eabi-as
arm-none-eabi-ld
arm-none-eabi-gdb
arm-none-eabi-objcopy
arm-none-eabi-size
```

Windows 可以检查：

```powershell
arm-none-eabi-gcc --version
```

寻找位置：

```powershell
where.exe arm-none-eabi-gcc
```

如果命令找不到：

```text
① 没安装
或
② 安装了但 bin 目录没加入 PATH
```

### PATH

例如：

```text
C:\ARM\bin\arm-none-eabi-gcc.exe
```

把：

```text
C:\ARM\bin
```

加入 PATH 后，就可以直接：

```powershell
arm-none-eabi-gcc --version
```

---

# 20. 从源码到 STM32 Flash 的完整链路

这是整篇最值得记住的一条链。

## 20.1 编译

```text
main.c
motor.c
uart.c
pid.c
 ↓
arm-none-eabi-gcc
 ↓
.o Object Files
```

## 20.2 链接

```text
.o
+
Startup Code
+
Libraries
+
Linker Script
 ↓
Linker
 ↓
firmware.elf
```

## 20.3 转换

可以进一步得到：

```text
firmware.hex
firmware.bin
```

例如使用：

```text
arm-none-eabi-objcopy
```

## 20.4 烧录

```text
firmware.elf / bin / hex
 ↓
OpenOCD / pyOCD / Programmer
 ↓
CMSIS-DAP
 ↓
SWD
 ↓
STM32 Flash
```

## 20.5 运行

```text
Power / Reset
 ↓
STM32 Boot
 ↓
Vector Table
 ↓
Reset_Handler
 ↓
Startup Code
 ↓
System Init
 ↓
main()
 ↓
while(1)
```

## 20.6 调试

```text
VS Code
 ↓
Cortex-Debug
 ↓
GDB
 ↓
OpenOCD
 ↓
CMSIS-DAP
 ↓
SWD
 ↓
Cortex-M4 Debug Hardware
```

于是可以：

- Breakpoint
- Step
- Continue
- Read Register
- Read Memory
- Watch Variable

---

# 21. 工程师排障思维

以后看到：

```text
/dev/ttyUSB0
```

不要只问：

> “这是什么文件？”

应该反推：

```text
/dev/ttyUSB0
 ↑
哪个 Linux subsystem？
 ↑
TTY
 ↑
哪个 Driver？
 ↑
CH340 / CP210x / FTDI？
 ↑
什么 Bus？
 ↑
USB
 ↑
VID/PID？
 ↑
lsusb
 ↑
到底是哪块物理设备？
```

摄像头：

```text
/dev/video0
 ↑
V4L2
 ↑
UVC Driver
 ↑
USB
 ↑
Camera
```

网卡：

```text
enp...
 ↑
Network Subsystem
 ↑
NIC Driver
 ↑
PCIe / USB
 ↑
NIC
```

真正通用的排障方向：

```text
Application
 ↓
API / OS Abstraction
 ↓
Subsystem
 ↓
Driver
 ↓
Bus
 ↓
Controller
 ↓
Physical Device
```

如果从硬件往软件查：

```text
Physical Device
 ↓
Bus Enumeration
 ↓
Driver Matching
 ↓
Driver Binding
 ↓
Registration
 ↓
OS Interface
 ↓
Application
```

这套方法比死记命令更重要。

---

# 22. 核心概念速查表

| 概念 | 一句话理解 |
|---|---|
| ARM | CPU 架构/IP 生态，不是一颗具体 CPU |
| Cortex-M4 | 面向 MCU/实时控制的 ARM Core |
| STM32F407 | ST 的单核 Cortex-M4 MCU |
| Jetson | ARM CPU + NVIDIA GPU/DLA 等组成的高性能异构平台 |
| UART | 简单的异步串行通信硬件接口 |
| USB | Host 控制的复杂通用串行总线 |
| CMSIS-DAP | ARM 调试访问标准/方案 |
| SWD | Cortex-M 常用硬件调试接口 |
| CDC | USB 通信设备类，可用于虚拟串口 |
| HID | USB Device Class，CMSIS-DAP 可通过它通信 |
| COM9 | Windows 暴露给应用程序的串口名称 |
| `/dev/ttyACM0` | Linux 中常见 USB CDC ACM 串口设备节点 |
| `/dev/ttyUSB0` | Linux 中常见 USB-to-Serial 设备节点 |
| VID/PID | USB 产品身份信息 |
| Device Address | USB 总线运行时设备地址 |
| Interface | 一个 USB Device 提供的逻辑功能 |
| Endpoint | USB Device 内部实际数据通信端点 |
| Enumeration | 发现并识别设备及其能力 |
| Matching | 找到能够处理设备的驱动 |
| Registration | 把设备能力挂进 OS 子系统 |
| Scheduling | 决定有限资源什么时候给谁使用 |
| State Machine | 描述当前状态及允许的状态转移 |
| Driver | 操作硬件并向上提供抽象的软件 |
| HAL | STM32 高层硬件抽象驱动 |
| LL | STM32 更贴近寄存器的底层驱动 |
| GCC | 编译器工具链的一部分 |
| `arm-none-eabi-gcc` | 为裸机/嵌入式 ARM 目标交叉编译 |
| GDB | 调试器 |
| OpenOCD | GDB 与硬件调试器之间常用的 Debug Server |
| CMake | 构建系统生成/组织工具，不是编译器 |
| Make/Ninja | 执行构建规则，不是编译器 |
| VS Code | 编辑器/开发前端，本身不是 STM32 编译器或烧录器 |

---

# 结语：真正需要建立的是“分层”思维

学习嵌入式最容易遇到的问题是：

```text
COM9
CMSIS-DAP
USB
UART
SWD
Driver
HAL
GCC
OpenOCD
V4L2
/dev
```

所有名词同时出现，看起来像一团。

实际上只要不断问：

```text
它属于哪一层？
它的输入是什么？
它的输出是什么？
它的上游是谁？
它的下游是谁？
它负责“编译、驱动、通信、调试、调度”中的哪件事情？
```

很多问题就会自然拆开。

最终应该形成下面这张总图：

```text
                         USER / APPLICATION
                                │
                   VS Code / Python / OpenCV
                                │
════════════════════════════════╪══════════════════════
                         SOFTWARE ABSTRACTION
                                │
             COM / TTY / V4L2 / Socket / Debug API
                                │
════════════════════════════════╪══════════════════════
                       DRIVER / SUBSYSTEM
                                │
             USB / TTY / V4L2 / Network / HAL
                                │
════════════════════════════════╪══════════════════════
                         BUS / PROTOCOL
                                │
              USB / UART / SWD / CAN / PCIe
                                │
════════════════════════════════╪══════════════════════
                            HARDWARE
                                │
            STM32 / Camera / NIC / Jetson / Motor
```

**一句话总结：**

> 所谓“设备自动工作”，并不是硬件自己突然懂了软件，而是从硬件、总线、协议、驱动、子系统、状态机、调度器一直到应用程序，每一层都提前定义好了规则；当事件发生时，各层按照这些规则协同工作，于是从用户视角看起来像“自动完成”。  
