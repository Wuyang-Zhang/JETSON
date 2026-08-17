# Jetson Orin NX 工程实战笔记：网络、SSH、VS Code、端口、OpenCV 与文件传输

> 适用场景：Jetson Orin NX / JetPack / Ubuntu / NetworkManager / Windows + VS Code Remote SSH  
> 本文基于实际排障过程整理，重点不是“记命令”，而是建立一套工程师可复用的判断方法。

---

# 1. 整体知识框架

Jetson 上的网络与远程开发，可以按下面几层理解：

```text
┌──────────────────────────────┐
│ 应用层                        │
│ Python / Modbus / TCP Server │
│ VS Code / OpenCV / vision    │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│ 传输层                        │
│ TCP / UDP / Port             │
│ 例如 5021 / 5022 / 4025      │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│ 网络层                        │
│ IPv4 / IPv6 / Route          │
│ 192.168.x.x / fe80::         │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│ 链路层                        │
│ Ethernet / MAC / ARP         │
│ enP7p1s0 / enP8p1s0          │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│ 物理层                        │
│ 网卡 / 网线 / RJ45 / PHY     │
│ 100M / 1000M / Link          │
└──────────────────────────────┘
```

排查问题时不要一上来就“重启程序”或“重新插网线”，而应该逐层判断：

1. 网卡是否存在
2. 物理链路是否建立
3. 是否有 IP
4. 路由是否正确
5. 是否能 ping
6. 服务是否监听端口
7. 客户端是否连接了正确 IP + Port
8. 程序内部协议是否正确

---

# 2. Jetson 网卡名称：`enP7p1s0` 和 `enP8p1s0`

实际输出：

```text
2: enP7p1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP ...
3: enP8p1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP ...
```

这两个是两个独立的 Ethernet 接口。

## 2.1 名称含义

```text
enP7p1s0
enP8p1s0
```

其中：

- `en`：Ethernet
- 后面的 `P7p1s0` / `P8p1s0`：与硬件总线拓扑、PCIe/SoC 端口位置有关
- 它们不是“一个接口的两个别名”
- Linux 使用可预测网卡命名，保证重启后名称尽量稳定

---

# 3. `ip link` 输出怎么读

例子：

```text
2: enP7p1s0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    mtu 1500
    qdisc mq
    state UP
    link/ether c6:91:c8:ba:ba:8e
    permaddr 16:f5:04:08:5d:ea
```

## 3.1 `UP`

```text
UP
```

表示：

> 操作系统已经把这个接口启用了。

注意：`UP` 不代表网线一定通。

---

## 3.2 `LOWER_UP`

```text
LOWER_UP
```

表示：

> 网卡驱动检测到了底层物理链路。

通常意味着：

- 网线插着
- 对端设备开机
- PHY 已经建立 link
- 速率协商基本成功

因此：

```text
UP + LOWER_UP
```

是一个很重要的组合。

如果是：

```text
UP
```

但没有：

```text
LOWER_UP
```

则要优先怀疑：

- 网线
- 对端设备
- 交换机
- 转接板
- 网卡协商
- PHY

---

## 3.3 `mtu 1500`

```text
mtu 1500
```

MTU = Maximum Transmission Unit。

普通 Ethernet 常见值：

```text
1500 Bytes
```

意味着一个普通 IP 包的链路层有效载荷通常不超过 1500 字节。

---

## 3.4 `qdisc mq`

```text
qdisc mq
```

`qdisc`：

> Queueing Discipline，排队规则。

`mq`：

> Multi Queue，多队列。

高性能网卡通常有多个 TX/RX 队列，可以让不同 CPU 核并行处理网络数据。

---

# 4. MAC 地址与 `permaddr`

实际出现过：

```text
link/ether c6:91:c8:ba:ba:8e
permaddr 16:f5:04:08:5d:ea
```

含义：

```text
当前 MAC
c6:91:c8:ba:ba:8e

永久 MAC
16:f5:04:08:5d:ea
```

也就是说：

```text
当前 MAC != 永久 MAC
```

## 4.1 为什么 MAC 可以变

硬件通常有永久 MAC，但 Linux / NetworkManager 可以使用：

- cloned MAC
- randomized MAC
- manually assigned MAC

所以 MAC 不是“绝对不可变”。

查看：

```bash
ip link show enP7p1s0
```

查看 NetworkManager 配置：

```bash
nmcli connection show "Wired connection 1"
```

---

# 5. IPv4 和 IPv6：为什么只看到 `fe80::`

例子：

```text
inet6 fe80::5bd2:7048:85ce:4ff5/64 scope link
```

这是 IPv6 Link-Local Address。

典型范围：

```text
fe80::/10
```

它的特点：

- 不需要 DHCP
- 网卡可自动生成
- 只在本地链路有效
- 不能简单理解成“已经联网”

如果没有看到：

```text
inet 192.168.x.x/24
```

就说明该接口没有 IPv4 地址。

快速查看：

```bash
ip -br addr
```

或：

```bash
ip -4 addr show enP7p1s0
```

---

# 6. DHCP 为什么导致有线口反复 connected / disconnected

实际场景：

```text
Jetson ───── 网线 ───── PLC / Windows / 另一设备
```

中间没有：

- Router
- DHCP Server

如果 Jetson 网卡设置为：

```text
IPv4 method = auto
```

NetworkManager 会执行：

```text
发送 DHCP Discover
        ↓
等待 DHCP Offer
        ↓
没人回复
        ↓
超时
        ↓
连接失败
        ↓
重新尝试
```

于是桌面 / `nmcli` 中可能出现：

```text
connecting
connected
disconnected
connecting
...
```

---

# 7. 为什么 Wi-Fi 有网络，但有线直连还是拿不到 IP

这个概念非常关键。

实际结构可能是：

```text
               Wi-Fi 热点
                  │
              DHCP Server
                  │
               wlP1p1s0
                  │
                Jetson
                  │
             enP7p1s0
                  │
                网线
                  │
                 PLC
```

Wi-Fi 和 Ethernet 是两张独立网卡。

Wi-Fi 热点只给：

```text
wlP1p1s0
```

分配 IP。

它不会顺便给：

```text
enP7p1s0
```

分配 IP。

所以：

> “Jetson 已经连上 Wi-Fi” 和 “有线网口有没有 IPv4 地址” 是两个独立问题。

---

# 8. 设备直连为什么应该使用静态 IP

典型工程配置：

```text
Jetson enP7p1s0
192.168.10.22/24

        │
        │ Ethernet
        │

PLC
192.168.10.100/24
```

两台设备都在：

```text
192.168.10.0/24
```

就可以直接通信。

不需要路由器。

通信过程：

```text
Jetson 判断目标 192.168.10.100 在本地网段
        ↓
发送 ARP
        ↓
得到 PLC MAC
        ↓
直接发送 Ethernet Frame
```

这就是：

> 同网段通信通常不经过路由器。

---

# 9. 为什么静态 IP 重启后会消失

如果使用：

```bash
sudo ip addr add 192.168.10.22/24 dev enP7p1s0
```

这个命令只是：

> 修改当前 Linux 内核中的网络状态。

它不是永久配置。

所以：

```text
执行 ip addr add
        ↓
当前内核有 IP
        ↓
reboot
        ↓
内核重新初始化
        ↓
IP 消失
```

---

# 10. NetworkManager 的正确理解

真正应该长期管理 IP 的是：

```text
NetworkManager
```

关键概念：

```text
Device
enP7p1s0

≠

Connection Profile
Wired connection 1
```

`Device` 是接口。

`Connection Profile` 是配置：

```text
Wired connection 1
├── interface
├── IPv4 method
├── IPv4 address
├── gateway
├── DNS
├── route metric
├── autoconnect
└── MAC policy
```

查看：

```bash
nmcli device status
```

查看 connection：

```bash
nmcli connection show
```

更简洁：

```bash
nmcli -f NAME,UUID,TYPE,DEVICE,AUTOCONNECT connection show
```

---

# 11. 永久设置静态 IP

假设：

```text
接口：
enP7p1s0

Connection：
Wired connection 1

IP：
192.168.10.22/24
```

配置：

```bash
sudo nmcli connection modify "Wired connection 1" \
    ipv4.method manual \
    ipv4.addresses 192.168.10.22/24
```

开启自动连接：

```bash
sudo nmcli connection modify "Wired connection 1" \
    connection.autoconnect yes
```

重新激活：

```bash
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

查看：

```bash
ip -4 addr show enP7p1s0
```

---

# 12. 要不要配置 Gateway

如果这个网口只是：

```text
Jetson ↔ PLC
Jetson ↔ Camera
Jetson ↔ Windows 控制器
```

通常建议：

```text
IP：填
Mask：填
Gateway：不填
DNS：不填
```

原因：

这个网口不是 Internet 出口。

如果乱填 Gateway，系统可能增加：

```text
default route
```

从而产生多默认路由冲突。

---

# 13. “优先网卡”到底是什么意思

“优先网卡”有两种含义。

## 13.1 业务上优先

例如：

> enP7p1s0 是机器人控制最重要的接口。

这不代表它一定承担 Internet 默认路由。

---

## 13.2 路由意义上的优先

Linux 中默认路由可以有 metric：

```text
default via ... dev enP7p1s0 metric 100
default via ... dev wlP1p1s0 metric 600
```

通常：

```text
metric 越小
优先级越高
```

查看：

```bash
ip route
```

---

# 14. `nmcli device status` 怎么读

实际示例：

```text
wlP1p1s0          wifi      connected               这是二郎神家的网络
l4tbr0            bridge    connected (externally)  l4tbr0
enP7p1s0          ethernet  connected               Wired connection 1
enP8p1s0          ethernet  connected               Wired connection 2
tailscale0        tun       connected (externally)  tailscale0
wlan1             wifi      disconnected            --
enx...            ethernet  unavailable             --
can0              can       unmanaged               --
```

含义：

## connected

```text
connected
```

NetworkManager 已经激活 connection。

---

## disconnected

```text
disconnected
```

设备可用，但当前没有激活 connection。

---

## unavailable

```text
unavailable
```

设备存在，但当前不可使用。

Ethernet 常见原因：

- 没有 carrier
- 网线没插
- 对端未连接
- 底层链路未建立

---

## unmanaged

```text
unmanaged
```

NetworkManager 不负责管理它。

例如：

```text
can0
usb0
```

可能由其他系统组件或驱动管理。

---

# 15. 网口状态排查的标准命令

## 查看设备

```bash
nmcli device status
```

## 查看接口

```bash
ip link
```

## 快速看地址

```bash
ip -br addr
```

## 查看 IPv4

```bash
ip -4 addr
```

## 查看路由

```bash
ip route
```

## 查看物理链路

```bash
sudo ethtool enP7p1s0
```

重点：

```text
Speed:
Duplex:
Link detected:
```

---

# 16. 100M 和 1000M 网卡是什么意思

注意单位。

```text
100M = 100 Mbps

1000M = 1000 Mbps
      = 1 Gbps
```

这里：

```text
b = bit
B = Byte
```

关系：

```text
1 Byte = 8 bit
```

因此理论值：

| 链路 | 理论 bit 速率 | 理论 Byte 速率 |
|---|---:|---:|
| 100M | 100 Mbps | 12.5 MB/s |
| 1000M | 1000 Mbps | 125 MB/s |
| 2.5G | 2500 Mbps | 312.5 MB/s |
| 10G | 10000 Mbps | 1250 MB/s |

实际吞吐通常会低于理论值。

---

# 17. 网卡能力不等于当前协商速度

例如一块千兆网卡支持：

```text
10 / 100 / 1000 Mbps
```

但如果对端只有百兆：

```text
Jetson 1000M
     │
     │
对端 100M
```

最终链路：

```text
100 Mbps
```

查看当前协商速率：

```bash
sudo ethtool enP7p1s0
```

例如：

```text
Speed: 1000Mb/s
Duplex: Full
Link detected: yes
```

---

# 18. Full Duplex

```text
Duplex: Full
```

表示：

> 全双工。

可以同时发送和接收。

概念上：

```text
Jetson ───→ 1 Gbps
Jetson ←─── 1 Gbps
```

不是传统半双工那样必须轮流。

---

# 19. 100M 对 Modbus 够不够

对于：

```text
Modbus TCP
控制量
状态量
寄存器
```

100 Mbps 通常远远够用。

但是视频不同。

例如：

```text
500 KB / frame
20 FPS
```

数据量：

```text
500 KB × 20
≈ 10 MB/s
≈ 80 Mbps
```

已经接近 100M Ethernet 上限。

如果还有：

- TCP overhead
- 视频控制
- 多相机
- 其他传感器

100M 会很紧。

因此：

```text
Modbus 控制 → 100M 完全够
视频 → 推荐 1000M
多路高清图像 → 千兆及以上更合理
```

---

# 20. 从网络问题排查到 TCP 端口

一个非常重要的判断：

```text
ping 通
```

只能说明：

```text
物理层 ✅
链路层基本 ✅
IP 层 ✅
```

并不能说明 TCP Server 正常。

所以要继续查：

```bash
sudo ss -lntp
```

---

# 21. `ss -lntp` 是什么

例如：

```bash
sudo ss -lntp | grep :5021
```

参数：

```text
-l  listening
-n  不解析名称，直接显示数字
-t  TCP
-p  process，显示进程
```

如果没有任何输出：

```text
没有程序监听 5021
```

那么客户端连接：

```text
Jetson_IP:5021
```

一定失败。

---

# 22. 实际案例：5021 为什么连接失败

当时：

```bash
sudo ss -lntp | grep :5021
```

没有输出。

但是：

```bash
ping Jetson_IP
```

可以通。

说明：

```text
网络层 ✅
TCP Server ❌
```

然后查看进程：

```bash
ps aux | grep vision_gateway.py
```

得到：

```text
/home/nvidia/miniconda3/envs/bisenet-ultralytics1/bin/python3.10 \
-u /home/nvidia/Downloads/lanedetect-decision-72/vision_gateway.py \
--host 0.0.0.0 \
--port 5022 \
--video-host 0.0.0.0 \
--video-port 4025
```

关键发现：

```text
--port 5022
```

而客户端在连：

```text
5021
```

因此故障不是网络，而是：

> 客户端与服务器端口不一致。

正确检查：

```bash
sudo ss -lntp | grep :5022
```

---

# 23. `0.0.0.0` 是什么意思

程序参数：

```text
--host 0.0.0.0
```

表示：

> 监听当前主机的所有 IPv4 接口。

例如 Jetson 有：

```text
wlP1p1s0
enP7p1s0
enP8p1s0
```

监听：

```text
0.0.0.0:5022
```

意味着外部设备可以通过任一本机有效 IPv4 地址连接 5022。

---

# 24. `127.0.0.1` 和 `0.0.0.0` 的区别

```text
127.0.0.1
```

只允许本机访问。

如果 Server：

```text
127.0.0.1:5022
```

外部客户端无法连接。

而：

```text
0.0.0.0:5022
```

表示所有接口监听。

因此服务端一般更常用：

```python
host = "0.0.0.0"
```

---

# 25. TCP Server 故障排查标准路径

```text
客户端连不上
      ↓
1. ping Jetson
      ↓
能 ping？
      ↓ yes
2. ss -lntp
      ↓
端口监听？
      ↓ yes
3. 确认 IP + Port
      ↓
4. 检查 firewall
      ↓
5. 检查协议
```

命令：

```bash
sudo ss -lntp | grep :5022
```

本机测试：

```bash
nc -vz 127.0.0.1 5022
```

Windows 测试：

```powershell
Test-NetConnection 192.168.x.x -Port 5022
```

---

# 26. `ps aux | grep` 怎么看进程

例子：

```bash
ps aux | grep vision_gateway.py
```

得到：

```text
nvidia  1027 185 0.9 ... python3.10 ... vision_gateway.py ...
nvidia  9226 0.0 0.0 ... grep vision_gateway.py
```

真正程序是：

```text
PID 1027
```

下面那条：

```text
grep vision_gateway.py
```

只是搜索命令自己。

---

# 27. 为什么进程存在不代表端口正确

进程：

```text
vision_gateway.py
```

存在，只能说明程序进程活着。

它可能：

- 监听错误端口
- TCP 子模块没启动
- bind 失败
- 只监听 localhost
- 线程异常
- 某模块崩了但主进程还活着

所以：

```text
ps
```

和：

```text
ss
```

要结合使用。

---

# 28. Windows SSH 报 “REMOTE HOST IDENTIFICATION HAS CHANGED”

实际报错：

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
Host key verification failed.
```

原因：

Windows 以前记住过：

```text
192.168.55.1 → 旧 SSH host key
```

后来 Jetson：

- 重刷系统
- 重装 Ubuntu
- 更换设备
- 重新生成 host key

导致：

```text
同一个 IP
新的 SSH Key
```

SSH 为防止中间人攻击，会拒绝连接。

解决：

```powershell
ssh-keygen -R 192.168.55.1
```

然后：

```powershell
ssh nvidia@192.168.55.1
```

重新输入：

```text
yes
```

---

# 29. `known_hosts` 是什么

Windows 通常在：

```text
C:\Users\Administrator\.ssh\known_hosts
```

它保存：

```text
某个服务器地址
       ↓
它以前的 SSH 身份公钥
```

如果同一 IP 的身份变化，就会报警。

---

# 30. VS Code 如何使用 SSH

推荐架构：

```text
Windows
│
│ VS Code
│ Remote - SSH
│
└──── SSH ────→ Jetson
```

Jetson 上不一定需要安装完整 VS Code GUI。

---

# 31. VS Code Remote SSH 基本流程

## 安装扩展

VS Code：

```text
Ctrl + Shift + X
```

搜索：

```text
Remote - SSH
```

---

## 打开命令面板

快捷键：

```text
Ctrl + Shift + P
```

输入：

```text
Remote-SSH: Connect to Host...
```

---

## 添加 Host

例如：

```text
ssh nvidia@192.168.55.1
```

SSH config：

```text
C:\Users\Administrator\.ssh\config
```

可以写：

```sshconfig
Host jetson
    HostName 192.168.55.1
    User nvidia
```

以后：

```powershell
ssh jetson
```

即可。

VS Code 也会显示：

```text
jetson
```

---

# 32. VS Code Remote SSH 的工作原理

结构：

```text
Windows
┌────────────────────┐
│ VS Code GUI        │
│ 编辑器             │
│ Explorer           │
└────────┬───────────┘
         │
         │ SSH
         ▼
Jetson
┌────────────────────┐
│ VS Code Server     │
│ Python             │
│ Git                │
│ Debug              │
│ CUDA               │
│ TensorRT           │
└────────────────────┘
```

所以：

> 界面跑在 Windows，代码实际跑在 Jetson。

---

# 33. VS Code 常用快捷键

```text
Ctrl + Shift + P
命令面板

Ctrl + Shift + X
扩展

Ctrl + `
打开 / 关闭 Terminal

Ctrl + Shift + `
新 Terminal

Ctrl + K，然后 Ctrl + O
打开 Folder
```

Remote SSH 最重要：

```text
Ctrl + Shift + P
→ Remote-SSH: Connect to Host...
```

---

# 34. Conda 与 VS Code

如果 Jetson 有：

```text
/home/nvidia/miniconda3/envs/bisenet-ultralytics1/
```

VS Code Remote SSH 连接 Jetson 后：

```text
Ctrl + Shift + P
```

选择：

```text
Python: Select Interpreter
```

指定：

```text
/home/nvidia/miniconda3/envs/bisenet-ultralytics1/bin/python
```

这样 VS Code 运行 Python 使用的是 Jetson 的 Conda 环境。

---

# 35. Jetson 上系统 OpenCV 到底在哪里

需要区分：

1. Python cv2
2. C/C++ header
3. shared libraries
4. Conda OpenCV
5. pip OpenCV

---

# 36. 查看当前 Python 正在使用哪个 OpenCV

执行：

```bash
python3 -c "import cv2; print(cv2.__version__); print(cv2.__file__)"
```

如果：

```text
/usr/lib/python3/dist-packages/cv2...
```

说明更可能是系统 OpenCV。

如果：

```text
/home/nvidia/miniconda3/.../site-packages/cv2...
```

说明是 Conda / pip 环境里的 OpenCV。

---

# 37. 查看系统安装的 OpenCV package

```bash
dpkg -l | grep -i opencv
```

可能看到：

```text
libopencv-core-dev
libopencv-imgproc-dev
libopencv-videoio-dev
libopencv-dev
python3-opencv
```

---

# 38. 查看 OpenCV 文件到底装到哪里

Python：

```bash
dpkg -L python3-opencv
```

C++：

```bash
dpkg -L libopencv-dev
```

常见目录：

```text
/usr/include/opencv4/
```

C/C++ headers。

动态库：

```text
/usr/lib/aarch64-linux-gnu/
```

例如：

```text
libopencv_core.so
libopencv_imgproc.so
libopencv_videoio.so
```

Python：

```text
/usr/lib/python3/dist-packages/
```

---

# 39. `pkg-config` 看 C++ OpenCV

版本：

```bash
pkg-config --modversion opencv4
```

编译头文件：

```bash
pkg-config --cflags opencv4
```

链接库：

```bash
pkg-config --libs opencv4
```

---

# 40. Jetson 为什么容易出现 OpenCV 环境冲突

Jetson 经常同时存在：

```text
系统 Python
/usr/bin/python3

Conda Python
/home/nvidia/miniconda3/bin/python

某 Conda env
/home/nvidia/miniconda3/envs/xxx/bin/python
```

不同 Python 的：

```text
sys.path
```

不同。

因此：

```text
系统安装 OpenCV
```

并不保证：

```text
Conda Python 能 import cv2
```

反之亦然。

查看：

```bash
which python3
```

然后：

```bash
python3 -c "import sys; print('\n'.join(sys.path))"
```

---

# 41. SSH 如何传输 Python 文件

最简单：

```text
scp
```

从 Windows 到 Jetson：

```powershell
scp C:\Users\Administrator\Desktop\test.py nvidia@192.168.55.1:/home/nvidia/
```

传到项目目录：

```powershell
scp C:\Users\Administrator\Desktop\test.py nvidia@192.168.55.1:/home/nvidia/Downloads/lanedetect-decision-72/
```

---

# 42. Jetson 有同名文件怎么办

`scp` 默认：

> 直接覆盖同名文件。

例如：

```powershell
scp test.py nvidia@192.168.55.1:/home/nvidia/test.py
```

远端已有：

```text
/home/nvidia/test.py
```

会被新文件覆盖。

通常不会交互式询问。

---

# 43. 覆盖前备份

Jetson：

```bash
cp test.py test.py.bak
```

或者：

```bash
cp vision_gateway.py vision_gateway.py.bak
```

然后再：

```powershell
scp ...
```

工程开发中这是一个非常实用的习惯。

---

# 44. 从 Jetson 下载到 Windows

```powershell
scp nvidia@192.168.55.1:/home/nvidia/test.py C:\Users\Administrator\Desktop\
```

---

# 45. 传整个目录

加：

```text
-r
```

例如：

```powershell
scp -r C:\Users\Administrator\Desktop\project nvidia@192.168.55.1:/home/nvidia/
```

---

# 46. 如果已经配置 SSH Host

SSH config：

```sshconfig
Host jetson
    HostName 192.168.55.1
    User nvidia
```

那么：

```powershell
scp test.py jetson:/home/nvidia/
```

比每次输入完整 IP 更方便。

---

# 47. Jetson 工程网络推荐设计

一个较合理的机器人网络结构：

```text
                      Internet
                         │
                    Wi-Fi 热点
                         │
                    wlP1p1s0
                         │
                       Jetson
                  ┌──────┴──────┐
                  │             │
             enP7p1s0       enP8p1s0
             静态 IP        静态 IP
                  │             │
               控制器         相机/PLC
```

推荐：

```text
Wi-Fi：
DHCP
负责 Internet / SSH 备用

有线接口：
Static IP
负责设备实时通信
```

---

# 48. 示例地址规划

例如：

```text
Jetson enP7p1s0
192.168.10.22/24

PLC
192.168.10.100/24
```

另一个网口：

```text
Jetson enP8p1s0
192.168.20.22/24

Camera
192.168.20.100/24
```

Wi-Fi：

```text
wlP1p1s0
DHCP
```

这样不同用途分不同子网：

```text
192.168.10.0/24
192.168.20.0/24
```

可以有效减少路由和地址冲突。

---

# 49. 一套工程师级网络排查流程

遇到：

> “客户端连接不上 Jetson”

不要乱试。

按以下顺序：

## 第 1 步：网卡有没有

```bash
ip link
```

## 第 2 步：网线有没有通

```bash
ip link show enP7p1s0
```

找：

```text
LOWER_UP
```

进一步：

```bash
sudo ethtool enP7p1s0
```

找：

```text
Link detected: yes
```

## 第 3 步：有没有 IPv4

```bash
ip -4 addr show enP7p1s0
```

## 第 4 步：NetworkManager 正不正常

```bash
nmcli device status
```

## 第 5 步：IP 是否永久配置

```bash
nmcli connection show
```

## 第 6 步：路由

```bash
ip route
```

## 第 7 步：Ping

客户端：

```powershell
ping Jetson_IP
```

## 第 8 步：端口

Jetson：

```bash
sudo ss -lntp
```

## 第 9 步：进程

```bash
ps aux | grep 程序名
```

## 第 10 步：核对启动参数

例如：

```text
--port 5022
```

客户端却连接：

```text
5021
```

则直接找到故障。

---

# 50. 一个完整的故障树

```text
客户端连接 Jetson 失败
           │
           ▼
       ping 通吗？
       /        \
     否          是
     │            │
     ▼            ▼
IP / 网线 /      ss 看端口
路由问题          │
                 ▼
              有 LISTEN？
              /       \
            否         是
            │           │
            ▼           ▼
        Server 未启   核对 IP/Port
        动/端口错误   firewall/协议
```

再往下：

```text
没有 IP
   │
   ├── DHCP？
   │     └── 是否有 DHCP Server
   │
   └── Static？
         └── 是否保存到 NetworkManager
```

---

# 51. 这次实际排障最重要的几个经验

## 经验 1：`connected` 不等于应用一定正常

NetworkManager 显示 connected，只代表网络 connection 已激活。

不代表：

```text
5022 服务一定存在
```

---

## 经验 2：`ping` 通不等于 TCP 通

```text
ping
```

使用 ICMP。

客户端：

```text
TCP 5022
```

是另一个层次。

---

## 经验 3：进程活着不等于端口正确

`ps` 看进程。

`ss` 看 socket。

两个都要查。

---

## 经验 4：DHCP 需要服务器

“自动获取 IP”不是设备凭空自己生成 IPv4。

必须有：

```text
DHCP Server
```

例如：

- 路由器
- 热点
- 专门 DHCP 服务

设备直连时经常不存在。

---

## 经验 5：静态 IP 最好用 NetworkManager 保存

临时测试：

```bash
ip addr add ...
```

长期使用：

```bash
nmcli connection modify ...
```

---

## 经验 6：设备通信网络与 Internet 网络最好分开

例如：

```text
Wi-Fi → Internet
Ethernet → 控制器
```

是非常合理的设计。

---

# 52. 推荐记住的命令清单

## 网络状态

```bash
ip link
ip -br addr
ip -4 addr
ip route
```

## NetworkManager

```bash
nmcli device status
nmcli connection show
nmcli connection show "Wired connection 1"
```

## 网卡物理状态

```bash
sudo ethtool enP7p1s0
```

## TCP

```bash
sudo ss -lntp
sudo ss -lntp | grep :5022
```

## 进程

```bash
ps aux | grep vision_gateway.py
```

## SSH

```powershell
ssh nvidia@192.168.55.1
```

SSH key 冲突：

```powershell
ssh-keygen -R 192.168.55.1
```

## 文件传输

```powershell
scp test.py nvidia@192.168.55.1:/home/nvidia/
```

## OpenCV

```bash
python3 -c "import cv2; print(cv2.__version__); print(cv2.__file__)"
dpkg -l | grep -i opencv
pkg-config --modversion opencv4
```

---

# 53. 推荐的工程师思维

以后遇到 Linux / Jetson 网络问题，不要从“软件名字”开始猜。

应该从层次开始判断：

```text
硬件有没有
↓
Link 有没有
↓
IP 有没有
↓
Route 对不对
↓
Ping 通不通
↓
TCP 有没有 Listen
↓
Process 对不对
↓
启动参数对不对
↓
协议对不对
```

这套方法不仅适用于 Jetson，也适用于：

- Ubuntu Server
- PLC
- 工业 PC
- ROS 机器人
- 相机
- 边缘计算设备
- Linux 服务器
- Modbus TCP
- TCP Socket
- UDP 视频流

---

# 54. 最后总结

这次实际问题可以总结成几个典型案例：

### 案例 A：有线口反复连接断开

根因：

```text
DHCP
+
没有 DHCP Server
```

解决：

```text
静态 IP
```

---

### 案例 B：重启后静态 IP 消失

根因：

```text
只使用 ip addr add
```

属于内核运行时配置。

正确做法：

```text
NetworkManager Connection Profile
```

---

### 案例 C：客户端可以 ping，但 TCP 连不上

先查：

```bash
ss -lntp
```

实际发现：

```text
客户端：5021

Server：
--port 5022
```

根因：

```text
端口不一致
```

---

### 案例 D：SSH 提示 host identification changed

根因：

```text
known_hosts 中保存的是旧 host key
```

解决：

```powershell
ssh-keygen -R 192.168.55.1
```

---

### 案例 E：Jetson“系统有 OpenCV”，但不知道在哪里

必须区分：

```text
系统 OpenCV
Conda OpenCV
pip OpenCV
C++ OpenCV
Python cv2
```

最直接：

```bash
python3 -c "import cv2; print(cv2.__file__)"
```

---

### 案例 F：Windows 给 Jetson 覆盖 Python 脚本

```powershell
scp test.py nvidia@Jetson_IP:/目标目录/
```

同名文件默认覆盖。

---

这套知识真正的核心不是这些命令本身，而是：

> **知道每一个命令在检查 OSI / Linux 网络栈的哪一层，以及上一层出问题之前，先证明下一层是正常的。**

