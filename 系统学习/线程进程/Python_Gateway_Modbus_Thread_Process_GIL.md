# Python 网关程序：状态管理、线程/进程、GIL 与 Modbus TCP 完整学习笔记

> 学习对象：`gateway_state.py` 及其在 `vision_gateway.py / Modbus TCP / 视觉子进程` 架构中的作用  
> 目标：不仅记住“怎么写”，更理解 **Python 对象、线程、进程、Socket、TCP Server、共享内存和 GIL 到底是什么关系**。

---

# 0. 先建立整套知识地图

这次讨论的内容其实可以分成 6 层：

```text
第 1 层：Python 代码组织
    package / module / import

第 2 层：Python 对象
    class / dataclass / field / self / method

第 3 层：共享状态
    GatewayState / RLock / update / snapshot

第 4 层：操作系统并发
    Thread / Process / subprocess.Popen / poll

第 5 层：网络
    socket / TCP Server / Modbus TCP Server / 视觉 TCP

第 6 层：系统架构
    vision_gateway.py
       ├── 主线程
       ├── Modbus TCP 线程
       └── run_dualcam.py 子进程
```

如果这六层分清楚，很多以前容易混淆的说法都会自然变清楚：

```text
“一个 Server” ≠ “一个进程”
“一个 TCP 连接” ≠ “一个线程”
“一个线程” ≠ “一个进程”
“一个 Python 对象” ≠ “一个服务”
“asyncio task” ≠ “线程”
“共享数据” ≠ “进程间通信”
```

---

# 1. package、module、class 到底是什么？

假设工程目录：

```text
vision_project/
│
├── vision_gateway.py
├── gateway_state.py
│
├── camera/
│   ├── __init__.py
│   ├── camera_hub.py
│   └── realsense.py
│
└── calibration/
    ├── __init__.py
    └── calibrator.py
```

## 1.1 module：模块

一个 `.py` 文件通常就是一个 Python module。

例如：

```text
gateway_state.py
```

模块名就是：

```text
gateway_state
```

其他文件可以：

```python
import gateway_state
```

然后：

```python
state = gateway_state.GatewayState()
```

也可以：

```python
from gateway_state import GatewayState
```

然后：

```python
state = GatewayState()
```

---

## 1.2 package：包

例如：

```text
camera/
    __init__.py
    camera_hub.py
    realsense.py
```

`camera` 是 package。

里面：

```text
camera_hub.py
realsense.py
```

是 module。

所以可以建立层次：

```text
package
  ↓
module
  ↓
class / function / variable
```

例如：

```python
from camera.camera_hub import CameraHub
```

拆开：

```text
camera
  ↓ package

camera_hub
  ↓ module

CameraHub
  ↓ class
```

---

## 1.3 pip package 和 import package 不一定同名

例如：

```bash
pip install opencv-python
```

安装包名字：

```text
opencv-python
```

但代码里：

```python
import cv2
```

所以必须区分：

```text
distribution package：opencv-python
import module：cv2
```

再例如：

```bash
pip install pymodbus
```

代码：

```python
import pymodbus
```

这时刚好同名。

---

# 2. `from dataclasses import dataclass, field` 到底干什么？

代码：

```python
from dataclasses import dataclass, field
```

含义：

> 从 Python 标准库模块 `dataclasses` 中导入 `dataclass` 和 `field`。

它们都属于 **Python 标准库**，不是必须通过 `pip` 安装的普通第三方依赖。

---

# 3. `@dataclass` 是什么？

你的代码中有：

```python
@dataclass
class GatewayState:
    ...
```

普通类如果不用 dataclass，往往要手写：

```python
class GatewayState:
    def __init__(self):
        self.mode = MODE_IDLE
        self.error_code = 0
        self.child_status = CHILD_NONE
```

使用：

```python
@dataclass
```

以后可以简化成：

```python
@dataclass
class GatewayState:
    mode: int = MODE_IDLE
    error_code: int = 0
    child_status: int = CHILD_NONE
```

Python 会自动帮你生成初始化逻辑。

于是：

```python
state = GatewayState()
```

会自动得到：

```text
state.mode = MODE_IDLE
state.error_code = 0
state.child_status = CHILD_NONE
```

还可以：

```python
state = GatewayState(mode=MODE_WORK)
```

---

## 3.1 `mode: int = MODE_IDLE` 怎么读？

拆开：

```text
mode
:
int
=
MODE_IDLE
```

含义：

```text
字段名      ：mode
类型提示    ：int
默认值      ：MODE_IDLE
```

注意：

```python
mode: int
```

是 type hint（类型提示），不是强制类型约束。

Python 运行时通常不会阻止：

```python
state.mode = "hello"
```

但 IDE、Pyright、mypy 等工具会据此发现很多错误。

---

# 4. `field()` 是什么？

你的状态类中有：

```python
_lock: RLock = field(default_factory=RLock, repr=False)
```

这是 `field()` 的典型用途：

> 对 dataclass 中某个字段进行额外配置。

---

## 4.1 `default_factory=RLock`

不要写成：

```python
default_factory=RLock()
```

而是：

```python
default_factory=RLock
```

因为这里传入的是“如何创建默认值”的构造器。

每次：

```python
state = GatewayState()
```

dataclass 都会自动执行一次：

```python
RLock()
```

于是每个 `GatewayState` 实例得到自己的锁。

---

## 4.2 `repr=False`

dataclass 默认可以生成比较友好的打印结果。

例如：

```python
print(state)
```

可能输出：

```text
GatewayState(mode=0, error_code=0, ...)
```

但是 `_lock` 这种内部同步对象没有必要显示，所以：

```python
repr=False
```

表示：

> 打印对象时忽略 `_lock` 字段。

---

# 5. 为什么叫 `_lock`、`_spawn`？

Python 中：

```python
_lock
_spawn
_internal_method
```

前面的单下划线 `_` 是一种约定：

> 这是内部成员，主要供当前类或模块内部使用，外部代码不要随便直接操作。

它不是 C++ 那种严格的 `private`。

所以：

```python
state._lock
```

技术上仍然可以访问。

但工程习惯上不应该把它当公共 API。

---

# 6. `GatewayState` 的职责是什么？

这个文件的核心思想不是“执行视觉算法”，而是：

> **集中保存 Gateway 当前的运行状态。**

其中包括：

```text
mode
error_code
child_status
last_command_seq
save_status
video_source
video_view
running
```

它相当于：

```text
            GatewayState
                 │
        程序内部唯一状态源
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
Modbus        主循环       子进程管理
```

---

# 7. 为什么要定义 MODE、CMD、CHILD、SAVE？

代码里使用：

```python
MODE_IDLE = 0
MODE_CALIBRATION = 1
MODE_WORK = 2
MODE_STOPPING = 3
MODE_ERROR = 9
```

这是模块级“常量”。

Python 没有真正强制的常量语法，但约定：

```text
全大写变量名
```

表示：

> 不应该被随意修改。

---

## 7.1 MODE：当前处于什么状态？

例如：

```text
MODE_IDLE        = 0
MODE_CALIBRATION = 1
MODE_WORK        = 2
MODE_STOPPING    = 3
MODE_ERROR       = 9
```

可以理解为：

```text
“我现在是什么状态？”
```

---

## 7.2 CMD：外部要求我做什么？

例如：

```text
CMD_START_WORK        = 1
CMD_STOP_WORK         = 2
CMD_START_CALIBRATION = 3
CMD_STOP_CALIBRATION  = 4
CMD_SAVE_CALIBRATION  = 5
CMD_EXIT              = 9
```

可以理解为：

```text
“外部现在要求 Gateway 干什么？”
```

注意：

```text
CMD_START_WORK
```

是命令。

而：

```text
MODE_WORK
```

是状态。

这是两个不同概念。

---

# 8. `command_seq` 为什么存在？

假设：

```text
hr20 = 1
```

代表：

```text
CMD_START_WORK
```

如果 Gateway 每 20 ms 读一次寄存器，而 `hr20` 一直还是 1：

```text
第一次循环 → start_work()
第二次循环 → start_work()
第三次循环 → start_work()
...
```

这显然不行。

所以增加：

```text
hr21 = command_seq
```

第一次命令：

```text
hr20 = 1
hr21 = 101
```

Gateway 执行后：

```text
last_command_seq = 101
```

下一轮仍然看到 101：

```text
101 == last_command_seq
```

说明：

> 已经处理过了。

第二次真正的新命令：

```text
hr20 = 1
hr21 = 102
```

此时：

```text
102 != 101
```

才执行新命令。

这是工业控制里非常典型的：

> 命令值 + 命令序列号

设计。

---

# 9. `RLock` 到底为什么存在？

代码：

```python
from threading import RLock
```

`RLock`：

```text
Reentrant Lock
可重入锁
```

主要解决：

> 多个线程同时访问共享状态时的数据一致性问题。

---

# 10. 什么叫“读到更新了一半的数据”？

假设状态本来：

```text
mode = MODE_IDLE
child_status = CHILD_NONE
```

启动视觉工作后应该一起变成：

```text
mode = MODE_WORK
child_status = CHILD_RUNNING
```

如果没有锁：

```text
主线程：

mode = MODE_WORK

          ← 此时 Modbus 线程刚好读取

child_status = CHILD_RUNNING
```

Modbus 线程可能看到：

```text
mode = MODE_WORK
child_status = CHILD_NONE
```

这就是：

> 中间状态 / 不一致快照。

---

# 11. `update(self, **values)` 怎么理解？

代码思想：

```python
def update(self, **values):
    with self._lock:
        for name, value in values.items():
            setattr(self, name, value)
```

---

## 11.1 `self`

例如：

```python
state = GatewayState()
state.update(...)
```

可以近似理解为：

```python
GatewayState.update(state, ...)
```

所以：

```text
self
```

就是：

```text
当前这个 state 对象
```

---

## 11.2 `**values`

例如：

```python
state.update(
    mode=MODE_WORK,
    child_status=CHILD_RUNNING,
    error_code=0,
)
```

进入函数后：

```python
values
```

就是：

```python
{
    "mode": MODE_WORK,
    "child_status": CHILD_RUNNING,
    "error_code": 0,
}
```

`**kwargs` 和 `**values` 语法作用完全相同，只是变量名不同。

---

## 11.3 `values.items()`

例如：

```python
values = {
    "mode": 2,
    "child_status": 1,
}
```

那么：

```python
values.items()
```

会产生 key/value 对：

```text
("mode", 2)
("child_status", 1)
```

---

## 11.4 `setattr()`

例如：

```python
setattr(self, "mode", 2)
```

等价于：

```python
self.mode = 2
```

所以：

```python
for name, value in values.items():
    setattr(self, name, value)
```

就是：

> 根据传进来的字段名动态修改对象属性。

---

# 12. `with self._lock:` 是什么意思？

```python
with self._lock:
    ...
```

可以近似理解为：

```python
self._lock.acquire()

try:
    ...
finally:
    self._lock.release()
```

进入：

```text
获取锁
```

退出：

```text
释放锁
```

即使中间抛异常，也能更安全地释放锁。

---

# 13. 为什么用 `RLock` 而不是普通 `Lock`？

普通 `Lock`：

```text
同一个线程已经拿到锁
↓
再次获取同一把锁
↓
可能把自己卡住
```

`RLock`：

```text
同一个线程
可以重复获取同一把锁
```

所以适合状态管理类。

例如未来可能：

```text
method_A()
  ↓
获取 _lock
  ↓
调用 method_B()
        ↓
      method_B 又获取 _lock
```

如果是 RLock，同一线程可以重入。

---

# 14. `snapshot()` 为什么也需要锁？

典型逻辑：

```python
def snapshot(self):
    with self._lock:
        return {
            "mode": self.mode,
            "error_code": self.error_code,
            "child_status": self.child_status,
            ...
        }
```

不是只为了“防止一个 int 读坏”。

而是为了：

> 保证一整组字段来自同一个一致时间点。

例如：

```python
s = state.snapshot()
```

然后：

```python
ir20 = s["mode"]
ir21 = s["error_code"]
ir22 = s["child_status"]
```

这样 Modbus 发布的一整组状态是匹配的。

---

# 15. `_spawn()` 是什么？

重点：

```python
self._spawn()
```

不是 Python 内置函数。

这是作者自己定义的类方法。

类中应该有类似：

```python
def _spawn(self, ...):
    ...
```

名字 `spawn` 在进程管理领域通常表示：

```text
创建 / 启动一个新的子进程
```

例如：

```python
def _spawn(self):
    self.process = subprocess.Popen(
        ["python3", "run_dualcam.py"]
    )
```

关系：

```text
ProcessManager
      │
      └── _spawn()
             │
             └── subprocess.Popen(...)
                        │
                        ▼
                 run_dualcam.py
                 新的 OS 进程
```

---

# 16. `self.process` 是什么？

假设：

```python
self.process = subprocess.Popen(...)
```

`self.process` 并不是那个 Python 文件本身。

它是：

> 当前 Gateway 进程中用于控制/观察子进程的 `Popen` 对象。

可以理解为一个“子进程控制句柄”。

例如它可以提供：

```python
self.process.poll()
self.process.wait()
self.process.terminate()
self.process.kill()
self.process.pid
```

---

# 17. `code = self.process.poll()` 是什么意思？

这是非常重要的一句：

```python
code = self.process.poll()
```

含义：

> **非阻塞地检查这个子进程现在是否已经退出。**

返回：

```text
None
```

表示：

```text
子进程仍然活着
```

返回：

```text
0
```

表示：

```text
子进程已经正常退出
```

返回：

```text
非 0
```

通常表示：

```text
子进程已经异常退出
```

例如：

```python
code = self.process.poll()

if code is None:
    print("仍在运行")
elif code == 0:
    print("正常退出")
else:
    print("异常退出", code)
```

---

# 18. `poll()` 和 `wait()` 的区别

## `poll()`

```python
code = process.poll()
```

特点：

```text
看一眼
↓
立即返回
```

所以：

```text
None → 还在跑
数字 → 已结束
```

不会等它结束。

---

## `wait()`

```python
code = process.wait()
```

特点：

```text
当前线程停下来
↓
等待子进程退出
↓
返回退出码
```

所以在 Gateway 主循环里通常更喜欢：

```python
poll()
```

因为主循环还有别的工作要做。

---

# 19. Thread、Process、Server、Socket 必须分开

这是整套知识的核心。

```text
Thread
  ↓
操作系统线程

Process
  ↓
操作系统进程

Server
  ↓
一套长期对外提供服务的程序逻辑

Socket
  ↓
进程访问内核网络栈的通信端点

Port
  ↓
TCP/UDP 的逻辑端口号
```

所以：

```text
一个 Server ≠ 一个 Thread
一个 Server ≠ 一个 Process
一个 Socket ≠ 一个 Thread
一个 TCP Client ≠ 一个 Thread
一个端口 ≠ 一个进程
```

---

# 20. `ModbusSlaveContext` 是线程还是进程？

都不是。

例如：

```python
store = ModbusSlaveContext(...)
```

本质是：

> 当前 Python 进程内存中的一个 Python 数据对象。

它主要保存：

```text
co：Coils
di：Discrete Inputs
hr：Holding Registers
ir：Input Registers
```

可以理解成：

```text
Python进程内存

store
└── ModbusSlaveContext
      ├── co
      ├── di
      ├── hr
      └── ir
```

它不会因为被创建就自动产生：

```text
新线程
```

也不会自动产生：

```text
新进程
```

---

# 21. Modbus TCP Server 又是什么？

Modbus Context：

```text
负责数据
```

Modbus TCP Server：

```text
负责网络服务
```

典型过程：

```text
TCP Client
    │
    ▼
:502
    │
    ▼
Modbus TCP Server
    │
    ├── 解析 Modbus TCP
    ├── 获取功能码
    ├── 找到寄存器地址
    ▼
Modbus Context
    │
    ▼
hr / ir / co / di
```

所以：

```text
Context = 数据层
Server  = 网络服务层
```

---

# 22. `StartTcpServer()` 是新线程还是新进程？

最重要的结论：

> **`StartTcpServer()` 本身既不是“线程创建函数”，也不是“进程创建函数”。**

它是：

> 启动 Modbus TCP Server 的函数。

是否存在新线程/进程，取决于你从哪里调用它。

---

# 23. 直接在主线程调用会怎样？

例如：

```python
print("A")

StartTcpServer(...)

print("B")
```

通常表现：

```text
MainThread

print A
  ↓
StartTcpServer
  ↓
监听 502
  ↓
处理 Modbus
  ↓
继续监听
  ↓
继续监听
  ↓
...

print B
   ↑
正常运行期间基本到不了
```

所以：

> 它会占住当前执行它的线程。

---

# 24. 放到新线程中会怎样？

例如：

```python
from threading import Thread

def run_modbus():
    StartTcpServer(...)

t = Thread(target=run_modbus)
t.start()

while True:
    gateway_loop()
```

这时：

```text
同一个 Python 进程
│
├── MainThread
│     └── Gateway 主循环
│
└── Thread-1
      └── StartTcpServer()
             └── TCP :502
```

现在：

```text
StartTcpServer
```

仍然占住了：

```text
Thread-1
```

但是：

```text
MainThread
```

可以继续执行。

因此最准确的说法不是：

> “StartTcpServer 不阻塞了。”

而是：

> **它仍然阻塞自己的 Server 线程，但不再阻塞主线程。**

---

# 25. `Thread.start()` 和 `Thread.run()` 不一样

正确创建新线程：

```python
t = Thread(target=run_modbus)
t.start()
```

这会：

```text
创建新的 OS 线程
```

如果写：

```python
t.run()
```

则只是：

> 当前线程直接调用 `run()` 方法。

并不会创建新线程。

这是非常常见的坑。

---

# 26. `join()` 又是什么？

例如：

```python
t.start()
t.join()

print("hello")
```

`join()` 表示：

> 当前线程等待 `t` 线程结束。

Modbus Server 通常长期运行，所以：

```text
MainThread
   │
   ├── t.start()
   │
   ├── t.join()
   │      ↓
   │    一直等
   │
   └── print
         ↑
       执行不到
```

所以：

```text
start() → 启动新线程
join()  → 当前线程等待新线程
```

---

# 27. Python 有真正的线程吗？

有。

Python：

```python
threading.Thread
```

创建的是：

> 真正的操作系统线程。

“Python 没有真正线程”这种说法是不准确的。

真正的问题是：

> 传统 CPython 存在 GIL。

---

# 28. GIL 到底是什么？

GIL：

```text
Global Interpreter Lock
全局解释器锁
```

传统 CPython 中，一个进程里的多个线程：

```text
Thread A
Thread B
Thread C
```

共享一个 Python interpreter 和一个 GIL。

在大量纯 Python 字节码计算的场景下：

```text
Thread A 获得 GIL
↓
执行 Python

Thread B 等待

然后切换

Thread B 获得 GIL
↓
执行 Python
```

所以两个 CPU 密集型 Python 线程通常不能充分利用两个 CPU 核真正同时执行 Python 字节码。

---

# 29. 并发和并行必须分清楚

## 并发 concurrency

```text
任务 A 做一点
↓
任务 B 做一点
↓
任务 A
↓
任务 C
```

宏观上：

```text
多个任务都在推进
```

---

## 并行 parallelism

```text
CPU Core 1：任务 A ███████

CPU Core 2：任务 B ███████
```

真正同时计算。

---

## 传统 CPython 线程

对于纯 Python CPU 密集计算：

```text
多线程
↓
主要是并发
↓
不等于多核 Python 字节码并行
```

---

# 30. 为什么 Modbus TCP 多线程一般没问题？

因为 Modbus TCP 是典型：

> I/O-bound（I/O 密集型）。

它的大量时间实际上是：

```text
等待客户端连接
等待 socket 数据
等待下一条 Modbus 请求
等待网络发送完成
```

例如：

```python
socket.recv(...)
```

如果当前没有数据：

```text
Modbus Thread
  ↓
进入 OS 等待
```

这种等待过程中，不需要一直占着 Python 解释器执行代码。

因此主线程仍然可以运行。

---

# 31. GIL 不代表整个系统一次只能做一件事

这是非常重要的纠正。

即使一个 Python 进程存在 GIL：

```text
网卡
内核 TCP/IP
GPU
磁盘
CUDA
其他进程
```

仍然可以同时工作。

GIL 主要约束：

> 同一个传统 CPython 解释器里，多线程执行 Python 字节码的并行性。

它不是：

```text
整台 Jetson 的全局锁
```

---

# 32. NumPy / OpenCV / PyTorch / CUDA 又是什么情况？

很多重计算实际上会进入：

```text
C
C++
CUDA
GPU Kernel
```

例如：

```python
result = model(image)
```

Python 层主要是：

```text
发起调用
```

真正的大量矩阵计算可能在：

```text
PyTorch C++
CUDA
GPU
```

中进行。

所以不能简单认为：

```text
有 GIL
↓
所有视觉计算都无法并行
```

不成立。

---

# 33. 为什么视觉任务常常更适合独立进程？

假设：

```text
vision_gateway.py
```

负责：

```text
Modbus
状态管理
命令处理
进程管理
```

而：

```text
run_dualcam.py
```

负责：

```text
相机
OpenCV
PyTorch
CUDA
视觉检测
决策
```

那么可以设计：

```text
Linux

PID 1000
vision_gateway.py
│
├── MainThread
├── Modbus Thread
└── GatewayState

           subprocess.Popen()
                  │
                  ▼

PID 1100
run_dualcam.py
│
├── Camera
├── OpenCV
├── PyTorch
└── CUDA
```

不同进程：

```text
不同 Python interpreter
不同地址空间
各自的 GIL
```

所以重计算和网关管理隔离得更好。

---

# 34. Modbus Server 能不能放在同一个进程？

完全可以，而且对于这种网关非常常见。

例如：

```text
vision_gateway.py
一个进程
│
├── MainThread
│     ├── Gateway 主循环
│     ├── process.poll()
│     └── GatewayState
│
└── Modbus Thread
      └── StartTcpServer()
             └── :502
```

这叫：

```text
同进程多线程
```

---

# 35. 同一个进程的线程如何共享寄存器？

这也是最大的优势之一。

假设主线程创建：

```python
context = ModbusServerContext(...)
```

之后把同一个 `context` 交给 Modbus Server：

```python
def run_modbus():
    StartTcpServer(context=context, ...)
```

线程结构：

```text
一个进程的内存
│
├── context
│     ├── hr
│     ├── ir
│     ├── co
│     └── di
│
├── MainThread ───────┐
│                     │
└── Modbus Thread ────┴──→ 同一个 context
```

两个线程看到的是：

> 同一个 Python 对象。

不需要把数据“发”过去。

---

# 36. 这是不是进程间通信 IPC？

不是。

IPC：

```text
Inter-Process Communication
进程间通信
```

只有两个独立进程之间才叫 IPC。

例如：

```text
PID 1000
Gateway

       ↕ IPC

PID 1100
Modbus Server
```

这时可能需要：

```text
Pipe
Queue
Socket
Shared Memory
Manager
```

---

# 37. 同进程线程共享内存

同一个进程：

```text
PID 1000
│
├── Thread A
└── Thread B
```

天然共享：

```text
heap
全局变量
Python 对象
Modbus context
GatewayState
```

所以：

```text
Thread A 修改 context
```

Thread B 以后访问同一个 `context` 时就能看到修改结果。

---

# 38. 共享内存方便，但会带来竞争

正因为线程可以直接共享对象，所以可能：

```text
MainThread 正在修改状态
         ↓
Modbus Thread 同时读取
```

因此要考虑：

```text
Lock / RLock
```

这就是：

```text
同进程多线程
=
共享内存方便
+
需要线程同步
```

---

# 39. 为什么推荐 GatewayState 做“唯一真实状态源”？

不要让很多模块直接乱改 Modbus 寄存器。

比较好的设计：

```text
业务代码
   │
   ▼
GatewayState
   │
   ▼
snapshot()
   │
   ▼
Modbus ir20-ir26
```

例如：

```python
state.update(
    mode=MODE_WORK,
    child_status=CHILD_RUNNING
)
```

然后发布：

```python
s = state.snapshot()
```

再：

```text
ir20 ← s["mode"]
ir21 ← s["error_code"]
ir22 ← s["child_status"]
...
```

这样：

```text
GatewayState
```

是程序内部真实状态。

而：

```text
Modbus IR
```

只是：

> 对外发布的镜像。

这是非常清晰的架构。

---

# 40. HR 和 IR 的数据方向也要分清楚

例如：

```text
hr20：command
hr21：command_seq
```

主要方向：

```text
外部客户端
   ↓
Gateway
```

而：

```text
ir20-ir26
```

主要方向：

```text
Gateway
   ↓
外部客户端
```

完整闭环：

```text
           写命令
上位机 ─────────────→ hr20/hr21
                         │
                         ▼
                    Gateway
                         │
                         ▼
                   GatewayState
                         │
                         ▼
上位机 ←──────────── ir20-ir26
           读状态
```

---

# 41. 视觉 TCP 又应该怎么理解？

TCP Server 本身也不是线程、也不是进程。

例如：

```python
sock = socket.socket(...)
sock.bind(...)
sock.listen(...)
```

只是：

> 当前进程创建了一个 socket，并通过它监听某个端口。

例如：

```text
TCP :4025
```

如果希望它不阻塞主线程，可以：

```text
方案 A：独立线程
方案 B：asyncio
方案 C：独立进程
```

具体取决于工作量。

---

# 42. 轻量 TCP 和重计算应该分开

例如视觉 TCP 如果只是：

```text
接收命令
发送状态
推一些控制信息
```

适合：

```text
线程 / asyncio
```

如果回调里直接做：

```text
YOLO
大规模 OpenCV
JPEG 重编码
大量 Python 循环
复杂路径规划
```

就可能占用执行流太久。

更好的思路通常是：

```text
TCP
  ↓
负责通信

重视觉任务
  ↓
交给独立进程/GPU任务
```

---

# 43. `asyncio` 和线程有什么区别？

线程：

```text
一个进程
│
├── Thread A
├── Thread B
└── Thread C
```

操作系统负责线程调度。

---

asyncio：

```text
一个进程
│
└── 一个线程
     │
     └── Event Loop
           ├── Task A
           ├── Task B
           └── Task C
```

多个异步任务可以在一个线程中交替运行。

关键点：

```text
Task 遇到 await / I/O
↓
把控制权还给 event loop
↓
event loop 去运行其他任务
```

所以：

```text
asyncio task ≠ thread
```

---

# 44. 什么最容易堵塞 event loop？

例如：

```python
async def handle():
    heavy_python_work()
```

如果：

```python
heavy_python_work()
```

连续执行 3 秒，而且中间没有把控制权交回来：

```text
Event Loop
│
├── Request A
│     └── 重计算 3 秒 █████████████
│
├── Request B
│     └── 等
│
└── Request C
      └── 等
```

所以：

> asyncio 擅长 I/O 等待，不会自动把重计算变成真正并行。

---

# 45. 推荐的 Gateway 整体架构

结合本次讨论，一个非常清晰的思路是：

```text
Jetson / Linux
│
├── PID 1000：vision_gateway.py
│      │
│      ├── MainThread
│      │      ├── Gateway 主循环
│      │      ├── 命令处理
│      │      ├── ProcessManager
│      │      ├── process.poll()
│      │      └── GatewayState
│      │
│      ├── Modbus Thread
│      │      └── Modbus TCP :502
│      │
│      └── 可选视觉/显示 TCP Thread
│             └── TCP :4025
│
└── PID 1100：run_dualcam.py
       │
       ├── Camera
       ├── OpenCV
       ├── PyTorch
       ├── CUDA
       ├── Detection
       └── Decision
```

设计原则：

```text
轻量网络通信
  ↓
线程 / asyncio

同进程共享状态
  ↓
普通 Python 对象 + Lock/RLock

重视觉计算
  ↓
独立进程

GPU计算
  ↓
CUDA/GPU
```

---

# 46. 一次完整的“启动作业”可能怎么流动？

假设上位机发送：

```text
hr20 = CMD_START_WORK
hr21 = 102
```

可能发生：

```text
① 上位机
     │
     ▼
Modbus TCP :502

② Modbus Server
     │
     ▼
更新 hr20 / hr21

③ Gateway 主逻辑
     │
     ├── 发现 command_seq = 102
     │
     ├── 发现不是旧命令
     │
     ▼
执行 START_WORK

④ ProcessManager
     │
     ▼
_spawn()

⑤ subprocess.Popen(...)
     │
     ▼
启动 run_dualcam.py

⑥ GatewayState.update(...)
     │
     ├── mode = MODE_WORK
     └── child_status = CHILD_RUNNING

⑦ Modbus 发布线程
     │
     ▼
state.snapshot()

⑧ 更新
     │
     ├── ir20 = MODE_WORK
     └── ir22 = CHILD_RUNNING

⑨ 上位机读取 ir
     │
     ▼
知道视觉程序已经运行
```

这是一个完整控制闭环。

---

# 47. 一次子进程异常退出又怎么流动？

假设：

```text
run_dualcam.py
异常退出
return code = 1
```

Gateway 主循环：

```python
code = self.process.poll()
```

得到：

```text
1
```

于是：

```text
code is not None
```

说明子进程已经退出。

如果非零：

```text
child_status = CHILD_FAILED
mode = MODE_ERROR
error_code = 100 + abs(code)
```

例如：

```text
code = 1
```

则：

```text
error_code = 101
```

然后通过：

```text
GatewayState
↓
snapshot
↓
Modbus IR
↓
上位机
```

把错误状态发布出去。

---

# 48. 为什么多进程和多线程的共享方式不同？

## 多线程

```text
一个进程
│
├── Thread A
└── Thread B
```

共享：

```text
地址空间
Python heap
全局变量
对象
context
```

因此：

```text
通信简单
```

但：

```text
需要锁
```

---

## 多进程

```text
PID 1000
PID 1100
```

内存默认隔离。

一个进程：

```python
x = 10
```

另一个进程并不会自动看到。

需要：

```text
Queue
Pipe
Socket
SharedMemory
Manager
```

因此：

```text
隔离更强
但通信更复杂
```

---

# 49. Thread 和 Process 怎么选？

## 适合线程

```text
Modbus TCP
普通 TCP
串口
文件 I/O
网络请求
轻量状态管理
```

特点：

```text
I/O 多
等待多
计算轻
需要共享对象
```

---

## 适合独立进程

```text
重 Python CPU 计算
视觉主流程
需要故障隔离的业务程序
长期独立服务
```

特点：

```text
任务重
需要真正多核
希望隔离崩溃
希望拥有独立解释器/GIL
```

---

# 50. Linux 上如何确认到底几个进程、几个线程？

不要猜，直接看系统。

## 50.1 看进程

```bash
ps aux | grep vision_gateway.py
```

或者：

```bash
ps -ef | grep run_dualcam.py
```

---

## 50.2 看一个进程的线程

假设 PID 为 1027：

```bash
ps -T -p 1027
```

或者：

```bash
ps -L -p 1027
```

可以看到：

```text
PID
SPID/LWP
线程
```

---

## 50.3 看进程树

```bash
pstree -p
```

或者：

```bash
pstree -p 1027
```

如果：

```text
vision_gateway.py(1027)---python3(1200)
```

说明 Gateway 创建了子进程。

---

## 50.4 看哪个进程占用 TCP 端口

例如 Modbus：

```bash
sudo ss -lntp | grep :502
```

视觉 TCP：

```bash
sudo ss -lntp | grep :4025
```

可能看到：

```text
LISTEN ... 0.0.0.0:502 ... users:(("python3",pid=1027,...))
```

说明：

```text
502 这个 listening socket
属于 PID 1027
```

注意：

> `ss` 通常告诉你 socket 属于哪个进程，不一定直接告诉你 Python 内部具体哪个线程负责业务逻辑。

---

## 50.5 看某个进程的线程目录

Linux 中：

```bash
ls /proc/1027/task
```

每一个目录对应一个线程 ID。

例如：

```text
1027
1030
1031
1035
```

说明这个进程里有多个线程。

---

# 51. 一个特别重要的认识：Socket 真正在哪里？

Python 写：

```python
sock = socket.socket(...)
```

Python 得到一个 socket 对象。

但是 TCP 协议真正大量工作发生在：

```text
Linux Kernel
```

包括：

```text
TCP连接状态
重传
确认 ACK
接收缓冲区
发送缓冲区
端口匹配
网络协议栈
```

所以可以画成：

```text
Python进程
│
├── socket Python对象
│
└── file descriptor
       │
       ▼
Linux Kernel
│
└── TCP socket
      │
      └── :502
```

这也是为什么网络线程等待数据时，不是 Python 在一直“死循环盯着网卡”。

---

# 52. 常见错误理解纠正

## 错误 1

> “ModbusSlaveContext 启动了 Modbus 线程。”

错。

正确：

```text
ModbusSlaveContext
=
数据对象
```

---

## 错误 2

> “StartTcpServer 一执行就自动产生一个新进程。”

错。

正确：

```text
StartTcpServer
=
启动服务器逻辑
```

它在哪个线程执行，就占哪个线程。

---

## 错误 3

> “一个 Server 就一定对应一个线程。”

错。

一个 Server 可以：

```text
运行在主线程
运行在线程
运行在 asyncio event loop
运行在独立进程
```

---

## 错误 4

> “Python 没有真正线程。”

错。

`threading.Thread` 是真正 OS 线程。

准确说法：

> 传统 CPython 的多个线程共享一个 GIL，限制纯 Python CPU 密集代码的多核并行。

---

## 错误 5

> “有 GIL，所以 Modbus TCP 会卡住主线程。”

不一定。

Modbus 主要是 I/O 等待，多线程非常适合这种场景。

---

## 错误 6

> “两个线程共享寄存器，所以需要进程间通信。”

错。

同一进程里的线程天然共享内存。

需要解决的是：

```text
线程同步
```

而不是：

```text
IPC
```

---

## 错误 7

> “线程共享变量，所以不用锁。”

错。

共享对象虽然方便，但多线程读写可能产生：

```text
竞态条件
状态不一致
中间状态
```

因此要根据访问模式使用：

```text
Lock
RLock
Queue
Event
Condition
```

---

# 53. 高频术语表

| 术语 | 含义 |
|---|---|
| package | Python 包 |
| module | Python 模块，一般对应 `.py` 文件 |
| class | 类 |
| object / instance | 对象 / 实例 |
| method | 类中的函数 |
| `self` | 当前实例 |
| dataclass | 数据类辅助机制 |
| field | dataclass 字段配置 |
| Thread | 操作系统线程 |
| Process | 操作系统进程 |
| GIL | CPython 全局解释器锁 |
| concurrency | 并发 |
| parallelism | 并行 |
| socket | 网络通信端点 |
| TCP Server | TCP 服务端逻辑 |
| context | 上下文/数据容器 |
| IPC | 进程间通信 |
| Lock | 普通互斥锁 |
| RLock | 可重入锁 |
| subprocess | 子进程管理标准库 |
| Popen | 创建并管理子进程 |
| poll | 非阻塞检查子进程是否退出 |
| wait | 等待子进程退出 |
| PID | Process ID |
| TID/LWP | 线程 ID / Linux 轻量级进程 ID |

---

# 54. 最终记忆框架

以后看到一段 Gateway 代码，按照下面顺序判断：

## 第一步：这是对象还是执行实体？

```python
GatewayState(...)
ModbusSlaveContext(...)
ModbusServerContext(...)
```

先理解为：

```text
Python对象
```

不要立刻认为是线程/进程。

---

## 第二步：有没有显式创建线程？

找：

```python
Thread(...)
threading.Thread(...)
.start()
```

有才说明创建新线程。

---

## 第三步：有没有显式创建进程？

找：

```python
subprocess.Popen(...)
multiprocessing.Process(...)
```

有才说明创建了独立进程。

---

## 第四步：Server 跑在哪里？

找：

```text
StartTcpServer()
socket.listen()
asyncio.start_server()
```

然后继续追：

```text
这个函数是谁调用的？
```

如果：

```python
Thread(target=run_server)
```

就是线程里跑。

如果主程序直接调用：

```python
StartTcpServer()
```

就是当前线程里跑。

---

## 第五步：共享状态在哪里？

找：

```text
GatewayState
Modbus context
global objects
```

如果多个线程共享：

```text
考虑 Lock / RLock
```

如果多个进程需要共享：

```text
考虑 IPC
```

---

# 55. 一句话总结整套架构

可以把整个系统理解成：

```text
vision_gateway.py
=
轻量控制与通信中心

GatewayState
=
线程安全的内部状态中心

Modbus Context
=
Modbus 寄存器数据容器

Modbus TCP Server
=
通过 TCP :502 把寄存器暴露给外部客户端

Thread
=
让长期阻塞的网络 Server 与主控制逻辑并发运行

subprocess.Popen
=
把 run_dualcam.py 启动成独立视觉进程

poll()
=
Gateway 非阻塞地检查视觉子进程是否还活着

RLock
=
防止多个线程读写状态时看到“不完整状态”

GIL
=
限制传统 CPython 同进程多个线程的纯 Python CPU 并行，
但不会让网络 I/O、多进程、GPU 全部停止并行工作
```

---

# 56. 最后建议你以后画程序架构时一定画 4 层

不要只画“模块”。

建议固定画：

```text
第一层：Linux Process
第二层：Thread
第三层：Python Object / Event Loop
第四层：Socket / Port / External Client
```

例如：

```text
Linux
│
├── PID 1000 vision_gateway.py
│      │
│      ├── MainThread
│      │      ├── GatewayState
│      │      └── ProcessManager
│      │
│      └── ModbusThread
│             ├── ModbusServerContext
│             └── TCP socket :502
│
└── PID 1100 run_dualcam.py
       │
       ├── MainThread
       ├── Camera
       ├── OpenCV
       ├── PyTorch
       └── CUDA/GPU
```

如果能够画到这个层次，你对一个 Linux/Python 工程“到底谁在运行、谁在共享数据、谁会阻塞、谁能并发、谁能并行”的理解就已经非常接近真正的工程调试视角了。
