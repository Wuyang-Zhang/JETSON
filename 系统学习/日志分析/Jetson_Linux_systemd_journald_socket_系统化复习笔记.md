# Jetson / Linux 工程基础：systemd、Shell、日志、文件描述符与 Socket 系统化笔记

> 适用场景：Jetson Orin NX / Ubuntu / systemd / Python 视觉程序 / TCP & UDP 通信 / 服务自启动 / 工程部署
> 目的：把日常调试中常见的零散命令，连接成一套完整的 Linux 工程运行模型。

---

# 目录

1. [先建立整体工程视角](#1-先建立整体工程视角)
2. [systemd 与 service 是什么](#2-systemd-与-service-是什么)
3. [一个 service 文件逐项怎么读](#3-一个-service-文件逐项怎么读)
4. [Unit 依赖、顺序与开机启动](#4-unit-依赖顺序与开机启动)
5. [start、restart、enable、active 的区别](#5-startrestartenableactive-的区别)
6. [daemon-reload 到底做什么](#6-daemon-reload-到底做什么)
7. [Shell、sudo、bash -x 与脚本执行](#7-shellsudobash--x-与脚本执行)
8. [sed 模板替换机制](#8-sed-模板替换机制)
9. [Python -m pip 与安装参数](#9-python--m-pip-与安装参数)
10. [dpkg-query 与 JetPack 软件包查询](#10-dpkg-query-与-jetpack-软件包查询)
11. [journalctl 与 journald](#11-journalctl-与-journald)
12. [Linux 的 stdout / stderr / FD](#12-linux-的-stdout--stderr--fd)
13. [print 为什么会进入 journalctl](#13-print-为什么会进入-journalctl)
14. [pipe、socket 与 Unix Domain Socket](#14-pipesocket-与-unix-domain-socket)
15. [Socket 是什么](#15-socket-是什么)
16. [TCP Server 的 socket 生命周期](#16-tcp-server-的-socket-生命周期)
17. [TCP、UDP、Unix Socket 的区别](#17-tcpudpunix-socket-的区别)
18. [端口、IP、Socket、FD 的关系](#18-端口ipsocketfd-的关系)
19. [/var 目录体系](#19-var-目录体系)
20. [把所有知识串成你的 Jetson 运行链](#20-把所有知识串成你的-jetson-运行链)
21. [常用排错命令速查](#21-常用排错命令速查)
22. [容易混淆的概念总表](#22-容易混淆的概念总表)

---

# 1. 先建立整体工程视角

你现在的 Jetson 工程，表面上看是：

```text
开机
→ 相机程序
→ Python 视觉程序
→ TCP / UDP
→ 日志
```

但 Linux 底层实际涉及很多层：

```text
Jetson 上电
    ↓
Linux Kernel
    ↓
systemd（PID 1）
    ↓
读取 .service
    ↓
启动 tw-camera.service
    ↓
启动 vision-gateway.service
    ↓
Python 解释器
    ↓
vision_gateway.py
    ↓
打开 TCP / UDP socket
    ↓
stdout / stderr 输出日志
    ↓
systemd-journald
    ↓
journalctl 查看
```

因此，很多看似独立的问题，其实属于同一套系统。

---

# 2. systemd 与 service 是什么

## 2.1 systemd

`systemd` 是现代 Ubuntu/Linux 上最核心的系统初始化与服务管理器之一。

它通常是：

```text
PID 1
```

系统启动后，大量后台服务都是 systemd 拉起来的。

例如：

```text
NetworkManager.service
ssh.service
docker.service
tw-camera.service
vision-gateway.service
```

systemd 负责：

- 启动服务
- 停止服务
- 重启服务
- 设置启动顺序
- 处理依赖
- 监控进程
- 异常重启
- 接收 stdout / stderr
- 和 journald 配合记录日志
- 开机自启动

---

## 2.2 `.service` 是什么

例如：

```text
/etc/systemd/system/vision-gateway.service
```

它只是一个**配置文件**。

它告诉 systemd：

> 这个服务是谁、什么时候启动、用哪个用户运行、执行哪个程序、崩溃后怎么办。

注意：

```text
.service 文件 ≠ 运行中的程序
```

`.service` 是配置。

真正运行的是它的：

```ini
ExecStart=...
```

所指定的程序。

---

# 3. 一个 service 文件逐项怎么读

你的例子：

```ini
[Unit]
Description=Lane Detect Vision Gateway
After=network-online.target tw-camera.service
Wants=network-online.target
Requires=tw-camera.service

[Service]
Type=simple
User=@USER@
Group=@GROUP@
WorkingDirectory=@PROJECT_DIR@
ExecStart=@PYTHON_BIN@ -u @PROJECT_DIR@/vision_gateway.py --host 192.168.2.24 --port 5021 --video-host 192.168.1.22 --video-port 4025
Restart=on-failure
RestartSec=3
TimeoutStopSec=15
KillSignal=SIGTERM
Environment=PYTHONUNBUFFERED=1
Environment=PYTHONPATH=@PROJECT_DIR@

[Install]
WantedBy=multi-user.target
```

---

## 3.1 `[Unit]`

描述：

- 这个服务叫什么
- 和其他 Unit 有什么关系
- 谁先启动
- 依赖谁

### `Description=`

```ini
Description=Lane Detect Vision Gateway
```

只是描述文字。

执行：

```bash
systemctl status vision-gateway.service
```

时会显示。

---

### `After=`

```ini
After=network-online.target tw-camera.service
```

含义：

> 如果这些 Unit 都要启动，那么当前服务排在它们之后。

重点：

```text
After = 顺序关系
```

不等于“强依赖”。

---

### `Wants=`

```ini
Wants=network-online.target
```

含义：

> 启动当前服务时，希望 network-online.target 也参与启动。

属于较弱依赖。

---

### `Requires=`

```ini
Requires=tw-camera.service
```

含义：

> 当前服务强依赖 tw-camera.service。

通常和：

```ini
After=tw-camera.service
```

配合使用。

二者解决两个问题：

```text
Requires = 要不要它
After    = 谁先谁后
```

---

## 3.2 `[Service]`

描述程序具体怎么运行。

---

### `Type=simple`

```ini
Type=simple
```

表示：

> `ExecStart=` 启动出来的进程就是主进程。

适合：

```bash
python app.py
./server
./camera_runtime
```

这类长期前台运行程序。

---

### `User=`

```ini
User=nvidia
```

表示服务以 `nvidia` 用户运行。

---

### `Group=`

```ini
Group=nvidia
```

表示进程主组。

影响：

- 文件访问
- 设备权限
- socket 权限
- `/dev/*` 访问

---

### `WorkingDirectory=`

```ini
WorkingDirectory=/home/nvidia/project
```

可以近似理解成启动前：

```bash
cd /home/nvidia/project
```

主要影响相对路径：

```python
open("config.yaml")
torch.load("weights/best.pt")
```

---

### `ExecStart=`

例如：

```ini
ExecStart=/home/nvidia/miniconda3/envs/bisenet/bin/python \
-u \
/home/nvidia/project/vision_gateway.py \
--host 192.168.2.24 \
--port 5021 \
--video-host 192.168.1.22 \
--video-port 4025
```

它真正完成：

```text
systemd
  ↓
指定 Conda Python
  ↓
vision_gateway.py
  ↓
解析命令行参数
```

---

### Python 的 `-u`

```bash
python -u
```

`-u` 表示 unbuffered：

> 尽量让 stdout/stderr 立即输出，不长期缓冲。

对 systemd 日志尤其有用。

---

### `Restart=on-failure`

```ini
Restart=on-failure
```

异常失败时重启。

比如：

```text
exit 1
Python 未处理异常
segmentation fault
```

正常 `exit 0` 通常不自动拉起。

---

### `Restart=always`

另一种：

```ini
Restart=always
```

表示无论正常退出还是异常退出，都重新启动。

---

### `RestartSec=3`

```ini
RestartSec=3
```

失败后等 3 秒再重启。

防止：

```text
启动
→ 立即崩
→ 立即启动
→ 立即崩
```

无限高速循环。

---

### `TimeoutStopSec=15`

```ini
TimeoutStopSec=15
```

停止服务时，最多给进程 15 秒清理资源。

---

### `KillSignal=SIGTERM`

```ini
KillSignal=SIGTERM
```

停止服务时先发送：

```text
SIGTERM = signal 15
```

它是“请正常退出”。

不同于：

```bash
kill -9
```

即 SIGKILL。

---

### `Environment=`

```ini
Environment=PYTHONUNBUFFERED=1
```

等价于给进程设置环境变量：

```bash
export PYTHONUNBUFFERED=1
```

---

```ini
Environment=PYTHONPATH=/home/nvidia/project
```

告诉 Python：

> import 模块时，把这个目录加入搜索路径。

注意：

```text
WorkingDirectory
    = 相对文件路径基准

PYTHONPATH
    = Python import 模块搜索路径
```

不是一回事。

---

## 3.3 `[Install]`

```ini
[Install]
WantedBy=multi-user.target
```

主要服务于：

```bash
systemctl enable
```

意思：

> 当系统进入 `multi-user.target` 时，希望这个服务自动启动。

---

# 4. Unit 依赖、顺序与开机启动

## 4.1 `After` 不等于等待应用真正 Ready

比如：

```ini
After=tw-camera.service
```

而 `tw-camera.service`：

```ini
Type=simple
ExecStart=/usr/local/bin/tw_camera_cfg
```

systemd 只能知道：

> 进程已经启动。

它不知道程序内部：

```text
打开 USB
→ 初始化相机
→ 加载配置
→ 等设备稳定
```

是否全部完成。

所以：

```text
service 启动
≠
应用 Ready
```

这是工程里非常重要的区别。

---

# 5. start、restart、enable、active 的区别

## 5.1 `start`

```bash
sudo systemctl start vision-gateway.service
```

意思：

> 现在启动。

如果已经运行，通常不会重新启动。

---

## 5.2 `restart`

```bash
sudo systemctl restart vision-gateway.service
```

近似：

```text
stop
+
start
```

即：

```text
旧进程
↓
SIGTERM
↓
退出
↓
重新执行 ExecStart
↓
新进程
```

---

## 5.3 `enable`

```bash
sudo systemctl enable vision-gateway.service
```

意思：

> 加入开机自启动关系。

不是“现在启动”。

---

## 5.4 `active`

```text
Active: active (running)
```

表示：

> 此刻正在运行。

---

## 5.5 `enabled`

```bash
systemctl is-enabled vision-gateway.service
```

如果：

```text
enabled
```

表示：

> 下次开机时会自动启动。

---

## 5.6 四种组合

| enabled | active | 含义                     |
| ------- | ------ | ------------------------ |
| 是      | 是     | 现在运行，开机也自启     |
| 是      | 否     | 现在没运行，下次开机启动 |
| 否      | 是     | 现在运行，下次开机不自启 |
| 否      | 否     | 现在不运行，也不开机自启 |

---

# 6. daemon-reload 到底做什么

正确命令：

```bash
sudo systemctl daemon-reload
```

意思：

> 让 systemd 重新读取 Unit 配置文件。

例如你修改：

```text
/etc/systemd/system/vision-gateway.service
```

正确流程：

```bash
sudo systemctl daemon-reload
sudo systemctl restart vision-gateway.service
```

二者区别：

```text
daemon-reload
= systemd 重新读配置

restart
= 按当前配置重新启动程序
```

如果只改了：

```text
vision_gateway.py
```

一般只需要：

```bash
sudo systemctl restart vision-gateway.service
```

---

# 7. Shell、sudo、bash -x 与脚本执行

命令：

```bash
sudo bash -x deploy/install_jetson_service.sh
```

拆开：

```text
sudo
= root 权限

bash
= 用 Bash 解释脚本

-x
= 打印 Bash 实际执行的命令

deploy/install_jetson_service.sh
= 脚本路径
```

---

## 7.1 `bash -x`

假设脚本：

```bash
NAME=nvidia
echo "hello ${NAME}"
```

执行：

```bash
bash -x test.sh
```

看到：

```text
+ NAME=nvidia
+ echo 'hello nvidia'
hello nvidia
```

所以 `-x` 特别适合看变量到底展开成什么。

---

## 7.2 `sudo bash`

表示：

```text
当前用户
↓
sudo
↓
root 身份的 bash
↓
执行整个脚本
```

因此脚本里的：

```bash
cp ... /etc/systemd/system/
systemctl ...
chmod ...
```

都有 root 权限。

---

## 7.3 `SUDO_USER`

如果：

```text
nvidia 用户
↓
sudo bash script.sh
↓
脚本实际 UID = root
```

但原始用户通常可以通过：

```bash
$SUDO_USER
```

得到：

```text
nvidia
```

安装脚本经常用它避免把服务用户错误设置成 root。

---

# 8. sed 模板替换机制

你的例子：

```bash
sed \
    -e "s|@USER@|${INSTALL_USER}|g" \
    -e "s|@GROUP@|${INSTALL_GROUP}|g" \
    -e "s|@PROJECT_DIR@|${PROJECT_DIR}|g" \
    -e "s|@PYTHON_BIN@|${PYTHON_BIN}|g" \
    "${TEMPLATE}" > "${TMP_SERVICE}"
```

整体意思：

> 读取模板，批量替换占位符，把结果写入新文件。

---

## 8.1 `sed`

`sed`：

```text
stream editor
```

即流式文本编辑器。

最经典格式：

```bash
sed 's|旧内容|新内容|g'
```

---

## 8.2 `-e`

```bash
-e "规则"
```

表示：

> 添加一条编辑表达式。

多条：

```bash
-e "规则1"
-e "规则2"
-e "规则3"
```

表示连续执行多个替换。

---

## 8.3 `s|A|B|g`

例如：

```bash
s|@USER@|nvidia|g
```

拆开：

```text
s
= substitute

@USER@
= 查找对象

nvidia
= 替换内容

g
= 当前行所有匹配都替换
```

---

## 8.4 为什么使用 `|` 而不是 `/`

因为路径里很多 `/`：

```text
/home/nvidia/miniconda3/envs/test/bin/python
```

使用：

```bash
s|A|B|g
```

可以避免大量：

```text
\/
```

转义。

---

## 8.5 `${VARIABLE}` 是谁展开的

例如：

```bash
"${INSTALL_USER}"
```

不是 sed 变量。

是 Bash 在调用 sed 前先展开。

流程：

```text
脚本
↓
Bash
↓
${INSTALL_USER} → nvidia
↓
sed 收到真正字符串
```

---

## 8.6 `>` 重定向

```bash
"${TEMPLATE}" > "${TMP_SERVICE}"
```

`>` 是 Shell 的输出重定向。

sed 默认把结果输出到 stdout。

这里变成：

```text
sed stdout
↓
TMP_SERVICE 文件
```

所以原模板并没有被修改。

---

# 9. Python -m pip 与安装参数

命令：

```bash
$PY -m pip install --no-build-isolation --no-cache-dir PACKAGE
```

---

## 9.1 `$PY`

Shell 变量。

例如：

```bash
PY=/home/nvidia/miniconda3/envs/bisenet/bin/python
```

那么：

```bash
$PY
```

实际就是这个 Python。

---

## 9.2 `-m pip`

```bash
python -m pip
```

意思：

> 用这个 Python 执行它所属环境里的 pip 模块。

比：

```bash
pip install ...
```

更明确。

避免：

```text
当前 Python = Conda 环境 A
pip          = 系统 Python B
```

这种错位。

---

## 9.3 `--no-build-isolation`

意思：

> 源码构建时，不创建独立临时构建环境，直接使用当前 Python 环境里的构建依赖。

常见于：

- Jetson
- CUDA
- PyTorch C++ Extension
- 依赖当前 numpy / torch / CUDA 的源码包

代价：

> 构建依赖必须自己准备好。

---

## 9.4 `--no-cache-dir`

意思：

> 本次 pip 不使用缓存。

适合调试：

- 错误 wheel
- 旧版本缓存
- Jetson ARM64 包
- CUDA 构建残留

---

# 10. dpkg-query 与 JetPack 软件包查询

命令：

```bash
dpkg-query --show nvidia-jetpack
```

意思：

> 查询本机 dpkg 软件包数据库中 `nvidia-jetpack` 包的信息。

---

## 10.1 `dpkg-query`

查询 Debian/Ubuntu 已安装软件包数据库。

---

## 10.2 `--show`

显示指定包。

短写：

```bash
-W
```

---

## 10.3 `nvidia-jetpack`

通常属于 meta package。

它通过依赖关系关联：

```text
CUDA
cuDNN
TensorRT
VPI
Jetson 相关组件
```

---

## 10.4 数据在哪里

dpkg 相关状态数据主要位于：

```text
/var/lib/dpkg/
```

所以：

```text
dpkg-query
↓
读取 /var/lib/dpkg
↓
得到包名、版本、状态
```

---

# 11. journalctl 与 journald

## 11.1 journalctl 不是 service

```bash
journalctl
```

是命令行工具。

真正后台运行的是：

```text
systemd-journald.service
```

关系：

```text
程序
↓
systemd-journald
↓
Journal 日志
↓
journalctl 查询
```

---

## 11.2 常用命令

```bash
sudo journalctl -u vision-gateway.service -n 300 --no-pager
```

拆开：

```text
sudo
= root 权限

journalctl
= 查日志

-u vision-gateway.service
= 只筛选这个 Unit

-n 300
= 最近 300 行

--no-pager
= 不进入 less，一次性打印
```

---

## 11.3 实时跟踪

```bash
sudo journalctl -u vision-gateway.service -f
```

`-f`：

```text
follow
```

类似：

```bash
tail -f
```

---

## 11.4 本次开机

```bash
journalctl -b
```

---

## 11.5 上一次开机

```bash
journalctl -b -1
```

---

## 11.6 日志存在哪里

临时日志常见：

```text
/run/log/journal/
```

持久化日志：

```text
/var/log/journal/
```

---

## 11.7 Journal 不是普通文本文件

它是结构化日志。

一条记录可能包含：

```text
MESSAGE=FPS=19.8
_PID=1027
_UID=1000
_SYSTEMD_UNIT=vision-gateway.service
_COMM=python
_HOSTNAME=tegra-ubuntu
```

所以：

```bash
journalctl -u vision-gateway.service
```

本质上是在按 `_SYSTEMD_UNIT` 过滤。

---

# 12. Linux 的 stdout / stderr / FD

Linux 普通进程通常有：

```text
FD 0 = stdin
FD 1 = stdout
FD 2 = stderr
```

FD：

```text
File Descriptor
```

文件描述符。

---

## 12.1 stdout 不是屏幕

非常关键：

```text
stdout ≠ terminal
stdout = FD 1
```

FD 1 可以指向：

```text
终端
普通文件
pipe
socket
/dev/null
journald
```

---

## 12.2 stderr

```text
stderr = FD 2
```

Python traceback 通常进入 stderr。

---

## 12.3 shell 重定向

```bash
python app.py > app.log
```

本质：

```text
FD 1 → app.log
```

---

```bash
python app.py > app.log 2>&1
```

过程：

```text
FD 1 → app.log
FD 2 → FD 1 当前指向的位置
```

结果：

```text
stdout
stderr
  ↓
app.log
```

---

# 13. print 为什么会进入 journalctl

Python：

```python
print("FPS = 20")
```

并不知道 journalctl。

它只是：

```text
print()
↓
sys.stdout
↓
FD 1
↓
write()
↓
Linux Kernel
```

大致可以理解成底层：

```c
write(1, "FPS = 20\n", ...);
```

---

## 13.1 systemd 启动程序前做了什么

systemd 会提前准备：

```text
UID
GID
cwd
Environment
FD 0
FD 1
FD 2
cgroup
signal
```

然后：

```text
FD 1 → journald 日志通道
FD 2 → journald 日志通道
```

最后才：

```text
execve(Python)
```

所以 Python 启动后继承这些 FD。

---

## 13.2 完整链路

```text
vision_gateway.py
       ↓
print()
       ↓
sys.stdout
       ↓
FD 1
       ↓
write()
       ↓
Linux Kernel
       ↓
journald 接收通道
       ↓
systemd-journald
       ↓
Journal
       ↓
journalctl
       ↓
终端
```

---

## 13.3 为什么 `python -u` 有用

正常：

```text
print
↓
Python 缓冲
↓
过一会儿 write()
```

加：

```bash
python -u
```

变成更接近：

```text
print
↓
尽快 write()
↓
journald
```

所以日志更实时。

---

# 14. pipe、socket 与 Unix Domain Socket

## 14.1 pipe

pipe 是一种本机 IPC。

典型：

```bash
command1 | command2
```

本质：

```text
command1 stdout
       ↓
pipe
       ↓
command2 stdin
```

---

## 14.2 socket

socket 是操作系统提供的：

> 通信端点。

可用于：

- 网络通信
- 本机进程间通信

---

## 14.3 Unix Domain Socket

不走 IP/网卡，只用于本机：

```text
进程 A
↓
Unix Socket
↓
Kernel
↓
进程 B
```

典型场景：

- journald
- Docker daemon
- X11
- 本地数据库
- 服务进程 IPC

---

# 15. Socket 是什么

最重要的一句话：

> Socket 是 Linux 内核里的通信对象；用户进程通常通过一个 FD 引用它。

例如：

```python
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

内核创建 socket 后，进程可能得到：

```text
FD 3
```

于是：

```text
Python socket 对象
↓
FD 3
↓
内核 socket
```

---

## 15.1 socket 不是 IP

```text
socket ≠ IP
```

---

## 15.2 socket 不是 port

```text
socket ≠ port
```

---

## 15.3 socket 不是 TCP

```text
socket ≠ TCP
```

TCP 是协议。

Socket 是程序使用通信协议的接口/端点。

---

# 16. TCP Server 的 socket 生命周期

Python：

```python
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind(("192.168.2.24", 5021))
s.listen()

conn, addr = s.accept()
data = conn.recv(1024)
conn.send(b"hello")
```

逐步解释。

---

## 16.1 `socket()`

```python
socket.socket(AF_INET, SOCK_STREAM)
```

表示：

```text
AF_INET
= IPv4

SOCK_STREAM
= 字节流 socket，通常对应 TCP
```

内核创建 socket：

```text
FD 3 → TCP socket
```

---

## 16.2 `bind()`

```python
s.bind(("192.168.2.24", 5021))
```

表示：

> 把该 socket 绑定到本机地址 `192.168.2.24:5021`。

如果这个 IP 不是本机地址，可能：

```text
Cannot assign requested address
```

---

## 16.3 `listen()`

```python
s.listen()
```

将 socket 变成监听 socket。

```text
FD 3
→ LISTEN
→ 192.168.2.24:5021
```

---

## 16.4 `accept()`

```python
conn, addr = s.accept()
```

关键：

> 原来的 listening socket 不会消失。

accept 成功后会得到另一个 socket。

例如：

```text
FD 3 → listening socket
FD 4 → client A connection
FD 5 → client B connection
```

---

## 16.5 `send()` / `recv()`

```python
conn.send(data)
conn.recv(1024)
```

最终进入内核。

发送路径：

```text
Python
↓
socket FD
↓
Kernel socket buffer
↓
TCP
↓
IP
↓
网卡驱动
↓
网卡
```

接收反向。

---

# 17. TCP、UDP、Unix Socket 的区别

| 类型        | 典型 family/type      | 是否走网络 | 是否连接   | 可靠性     |
| ----------- | --------------------- | ---------- | ---------- | ---------- |
| TCP         | AF_INET + SOCK_STREAM | 是         | 是         | 可靠、有序 |
| UDP         | AF_INET + SOCK_DGRAM  | 是         | 通常无连接 | 不保证     |
| Unix Socket | AF_UNIX               | 否         | 可有连接   | 本机 IPC   |

---

## 17.1 TCP

特点：

```text
可靠
有序
字节流
有重传
有 ACK
有拥塞控制
```

---

## 17.2 UDP

特点：

```text
数据报
低开销
不保证到达
不保证顺序
```

适合视频等对少量丢包可容忍的场景。

---

# 18. 端口、IP、Socket、FD 的关系

这是最容易混淆的一组。

---

## 18.1 IP

例如：

```text
192.168.2.24
```

描述网络接口/主机地址。

---

## 18.2 Port

例如：

```text
5021
```

是传输层端口号。

---

## 18.3 Socket

内核通信对象。

内部可能包含：

```text
protocol = TCP
local IP = 192.168.2.24
local port = 5021
state = LISTEN
send buffer
recv buffer
```

---

## 18.4 FD

FD 是进程引用 socket 的整数编号。

例如：

```text
FD 8
   ↓
TCP socket
   ↓
192.168.2.24:5021
```

---

## 18.5 TCP 四元组

一条 TCP 连接通常由：

```text
源 IP
源 Port
目的 IP
目的 Port
```

标识。

例如：

```text
192.168.2.100:53001
        ↔
192.168.2.24:5021
```

---

## 18.6 `ss` 在看什么

命令：

```bash
sudo ss -lntp | grep :5021
```

拆开：

```text
-l = listening
-n = 数字显示
-t = TCP
-p = process
```

它实际在查看：

> Linux 内核当前的 socket 状态。

例如：

```text
LISTEN 0 128 192.168.2.24:5021 0.0.0.0:* users:(("python",pid=1027,fd=8))
```

这里：

```text
pid=1027
fd=8
```

说明：

> PID 1027 的 Python 进程，FD 8 是这个 listening socket。

---

# 19. `/var` 目录体系

`/var`：

```text
variable
```

主要放：

> 系统运行过程中不断变化的数据。

---

## 19.1 `/var/log`

日志。

例如：

```text
/var/log/syslog
/var/log/journal/
```

---

## 19.2 `/var/lib`

长期运行状态数据。

例如：

```text
/var/lib/dpkg/
/var/lib/apt/
/var/lib/docker/
```

---

## 19.3 `/var/cache`

缓存。

例如：

```text
/var/cache/apt/
```

---

## 19.4 `/var/tmp`

较长期临时文件。

---

## 19.5 `/var/spool`

等待处理的队列数据。

---

## 19.6 与其他目录对比

```text
/etc
= 配置

/usr
= 程序、库、共享资源

/var
= 运行过程中变化的数据

/home
= 用户自己的数据

/run
= 本次启动周期的运行时数据

/dev
= 设备节点

/proc
= 进程和内核信息

/sys
= 设备、驱动、内核对象接口
```

---

# 20. 把所有知识串成你的 Jetson 运行链

你的系统可以这样理解：

```text
Jetson 上电
    ↓
Linux Kernel
    ↓
systemd PID 1
    ↓
network-online.target
    ↓
tw-camera.service
    ↓
相机 runtime
    ↓
vision-gateway.service
    ↓
Conda Python
    ↓
vision_gateway.py
    ↓
┌─────────────────────────────┐
│ FD 0 → stdin                │
│ FD 1 → journald             │
│ FD 2 → journald             │
│ FD 7 → TCP LISTEN :5021     │
│ FD 8 → TCP client           │
│ FD 9 → UDP video socket     │
└─────────────────────────────┘
    ↓
Linux Kernel
    ↓
TCP/IP / UDP / Unix Socket
    ↓
网卡或本机 IPC
```

日志链：

```text
print()
↓
sys.stdout
↓
FD 1
↓
Kernel
↓
journald
↓
/run/log/journal
或 /var/log/journal
↓
journalctl
```

服务链：

```text
.service 模板
↓
sed 替换
↓
正式 service
↓
install 到 /etc/systemd/system/
↓
daemon-reload
↓
enable
↓
开机自动启动
```

---

# 21. 常用排错命令速查

## systemd 状态

```bash
systemctl status vision-gateway.service
```

---

## 是否启用开机自启

```bash
systemctl is-enabled vision-gateway.service
```

---

## 现在启动

```bash
sudo systemctl start vision-gateway.service
```

---

## 重启

```bash
sudo systemctl restart vision-gateway.service
```

---

## 停止

```bash
sudo systemctl stop vision-gateway.service
```

---

## 修改 service 后重新读取

```bash
sudo systemctl daemon-reload
```

---

## 最近 300 行日志

```bash
sudo journalctl -u vision-gateway.service -n 300 --no-pager
```

---

## 实时日志

```bash
sudo journalctl -u vision-gateway.service -f
```

---

## 当前监听 socket

```bash
sudo ss -lntp
```

---

## 检查 5021

```bash
sudo ss -lntp | grep :5021
```

---

## 找 vision_gateway.py 进程

```bash
ps aux | grep vision_gateway.py
```

---

## 查看 systemd 主 PID

```bash
systemctl show -p MainPID --value vision-gateway.service
```

---

## 查看进程打开的 FD

```bash
PID=$(systemctl show -p MainPID --value vision-gateway.service)
sudo ls -l /proc/$PID/fd/
```

---

## 查看完整启动命令

```bash
tr '\0' ' ' < /proc/$PID/cmdline
echo
```

---

## 查看工作目录

```bash
readlink -f /proc/$PID/cwd
```

---

## 查询 JetPack

```bash
dpkg-query --show nvidia-jetpack
```

---

## 查看 journal 占用空间

```bash
sudo journalctl --disk-usage
```

---

# 22. 容易混淆的概念总表

| 概念                 | 真正含义                   |
| -------------------- | -------------------------- |
| `.service`         | systemd 配置文件           |
| systemd              | 服务管理器，通常 PID 1     |
| `start`            | 现在启动                   |
| `restart`          | 停止再启动                 |
| `enable`           | 设置开机自启动             |
| `active`           | 当前正在运行               |
| `enabled`          | 下次开机会自动启动         |
| `daemon-reload`    | systemd 重新读 Unit 配置   |
| `journalctl`       | 日志查询命令               |
| `systemd-journald` | 日志收集服务               |
| stdout               | FD 1                       |
| stderr               | FD 2                       |
| FD                   | 进程访问内核 IO 对象的编号 |
| socket               | 内核通信端点               |
| port                 | socket 网络地址的一部分    |
| IP                   | 网络地址                   |
| pipe                 | 单机进程间数据通道         |
| TCP                  | 可靠面向连接传输协议       |
| UDP                  | 无连接数据报协议           |
| Unix Socket          | 本机进程间 socket 通信     |
| `/etc`             | 配置                       |
| `/usr`             | 程序和库                   |
| `/var`             | 可变运行数据               |
| `/run`             | 当前开机周期运行数据       |
| `/proc`            | 进程与内核信息             |

---

# 最终核心理解

如果只记住一套逻辑，请记住下面这条：

```text
systemd
负责“谁启动、怎么启动、什么时候启动”

.service
负责“描述启动规则”

ExecStart
负责“真正执行哪个程序”

Python 程序
通过 FD 和 Linux 内核交互

stdout / stderr
其实就是 FD 1 / FD 2

systemd
提前把 FD 1 / FD 2 接到 journald

journald
负责收日志

journalctl
负责查日志

socket
是内核通信对象

FD
是进程引用 socket / 文件 / pipe 等内核对象的编号
```

从工程师视角看，你平时遇到的：

```text
程序为什么开机自动启动？
为什么 restart 后 PID 变了？
为什么 print 能在 journalctl 看到？
为什么 5021 没监听？
为什么绑定 IP 会失败？
为什么 ss 能看到 pid 和 fd？
为什么 systemd 能管住 Python？
```

其实都属于同一套 Linux 运行机制：

```text
进程
+
文件描述符
+
内核对象
+
systemd
+
IPC / 网络
```

一旦把这套底层关系建立起来，后续再看 Docker、NetworkManager、V4L2、CAN、串口、epoll、异步 IO、进程间通信，都会容易很多。
