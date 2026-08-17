# Modbus TCP 系统复习笔记：从寄存器地址到 Client / Server / Datastore

> 适用场景：Python + PyModbus + Modbus TCP  
> 重点围绕：`write_registers()`、Holding Register、寄存器编号与协议地址、十六进制地址、Client/Server、Master/Slave、`ModbusSequentialDataBlock`、`ModbusSlaveContext`、Datastore 地址映射。  
>
> 这份笔记按“协议层 → 程序库 → Server 内部存储 → 工程调试”的顺序整理，目的是以后看到 Modbus 代码时能迅速判断：**谁在访问谁、访问哪一块数据、地址到底是哪一层的地址。**

---

# 1. 先建立最重要的总模型

Modbus TCP 可以先理解成下面这条链路：

```text
应用参数
  ↓
Python Client API
  ↓
Modbus 功能码 + 协议地址
  ↓
TCP/IP
  ↓
Modbus Server
  ↓
Server Context
  ↓
Datastore / DataBlock
  ↓
Python 内部数据
```

例如：

```python
client.write_registers(30, [100, 200, 300])
```

不要只看成“调用了一个 Python 函数”，而应该看成：

```text
Client
  │
  │ FC16：Write Multiple Registers
  │ Starting Address = 30
  │ Values = [100, 200, 300]
  ▼
Server
  │
  ▼
Holding Register 数据区
  │
  ├─ address 30 ← 100
  ├─ address 31 ← 200
  └─ address 32 ← 300
```

从 Modbus 协议角度，**真正定位一个数据位置的是：**

```text
数据区 / 功能码 + 寄存器地址
```

而不是只有一个数字。

---

# 2. Modbus 的四种基本数据区

Modbus 经典数据模型有四类：

| 数据区 | 常见缩写 | 单元素宽度 | 常见权限 | 典型读功能码 |
|---|---|---:|---|---|
| Coil | CO | 1 bit | 可读写 | FC01 |
| Discrete Input | DI | 1 bit | 只读 | FC02 |
| Holding Register | HR | 16 bit | 可读写 | FC03 |
| Input Register | IR | 16 bit | 只读 | FC04 |

Holding Register 和 Input Register 都是：

```text
1 Register = 16 bit = 2 Byte
```

例如：

```text
HR address 30
```

可以存：

```text
0000 0000 0111 1011
```

也就是十进制：

```text
123
```

如果项目约定按 `int16` 解释，它也可以表示负数。

---

# 3. 功能码决定“访问哪一类数据、做什么操作”

常见功能码：

| 功能码 | 名称 | 作用 |
|---:|---|---|
| 01 | Read Coils | 读 Coil |
| 02 | Read Discrete Inputs | 读 DI |
| 03 | Read Holding Registers | 读 HR |
| 04 | Read Input Registers | 读 IR |
| 05 | Write Single Coil | 写一个 Coil |
| 06 | Write Single Register | 写一个 HR |
| 15 / 0x0F | Write Multiple Coils | 写多个 Coil |
| 16 / 0x10 | Write Multiple Registers | 写多个 HR |

因此：

```text
FC03 + address 30
```

表示：

> 读 Holding Register address 30。

而：

```text
FC16 + address 30
```

表示：

> 从 Holding Register address 30 开始写多个寄存器。

所以：

**功能码决定“干什么”，地址决定“在哪里”。**

---

# 4. 寄存器“编号”和“协议地址”不是一回事

这是 Modbus 最容易混淆的地方之一。

传统文档经常写：

```text
40001
40002
40003
...
```

这里的 `4xxxx` 是一种 **Reference Number / 寄存器参考编号** 的写法，用来告诉人类：

> 这是 Holding Register。

经典对应关系通常是：

```text
Holding Register 40001 ↔ 协议地址 0
Holding Register 40002 ↔ 协议地址 1
Holding Register 40003 ↔ 协议地址 2
...
Holding Register 40031 ↔ 协议地址 30
```

因此经典情况下：

```text
协议地址 = 参考编号 - 40001
```

例如：

```text
40031 - 40001 = 30
```

Python 客户端通常写：

```python
client.read_holding_registers(address=30, count=1)
```

而不是：

```python
client.read_holding_registers(address=40031, count=1)
```

---

# 5. 为什么 Modbus 报文里不需要发送“40001”？

因为功能码已经告诉 Server 数据区。

例如：

```text
FC03
```

已经意味着：

```text
Holding Register
```

所以报文只需要再告诉 Server：

```text
address = 30
```

即可。

也就是说：

```text
40031
```

可以拆成：

```text
数据区：Holding Register
协议地址：30
```

而在线路上实际更接近：

```text
FC03 + address 30
```

---

# 6. 同一个数字地址可以出现在不同数据区

例如：

```text
Coil address 30
Discrete Input address 30
Input Register address 30
Holding Register address 30
```

它们完全可以同时存在，而且互不冲突。

因为：

```text
FC01 + address 30
```

和：

```text
FC03 + address 30
```

访问的是不同数据区。

因此工程上最好说：

> Holding Register address 30

而不是只说：

> 地址 30

---

# 7. `0x001E` 为什么等于 30？

Python 中：

```python
0x001E
```

只是十六进制写法。

其中：

```text
0x
```

表示：

> 后面的数字按十六进制解释。

计算：

```text
0x001E
= 1 × 16 + 14
= 30
```

所以：

```python
0x001E == 30
```

结果为：

```python
True
```

因此：

```python
client.write_registers(0x001E, values)
```

和：

```python
client.write_registers(30, values)
```

数值意义完全相同。

---

# 8. 常见进制前缀

Python：

```python
0b11110   # 二进制 30
0o36      # 八进制 30
30        # 十进制 30
0x1E      # 十六进制 30
```

它们表示的是同一个整数：

```python
0b11110 == 0o36 == 30 == 0x1E
```

注意：

```text
0x30 ≠ 十进制30
```

而是：

```text
0x30 = 3 × 16 = 48
```

所以设备协议如果写：

```text
0x001E
```

最稳妥的代码就是直接写：

```python
address=0x001E
```

这样和手册最容易一一对应。

---

# 9. 设备协议表里的 `0x0001、0x0002...` 是什么？

如果设备手册明确有一列：

```text
地址起始
0x0001
0x0002
0x0003
...
```

并且页面已经说明这是：

```text
Holding Register
```

那么这些通常应该直接理解成：

> Holding Register 的实际协议地址，以十六进制显示。

例如：

```text
0x0001 = 十进制 1
0x000A = 十进制 10
0x001E = 十进制 30
```

代码可直接写：

```python
client.read_holding_registers(address=0x000A, count=1)
```

不要看到 `0x0001` 就自动减 1。

除非手册明确说这一列是：

```text
Register Number
Reference Number
1-based 编号
```

而不是：

```text
Address
Offset
Protocol Address
```

---

# 10. Modbus Register 地址不是“字节地址”

Holding Register 每个占 2 Byte，但地址仍然按寄存器递增：

```text
address 0x0001 → 2 Byte
address 0x0002 → 2 Byte
address 0x0003 → 2 Byte
```

不是：

```text
0x0001
0x0003
0x0005
```

因为这是：

> Register Addressing

而不是：

> Byte Addressing

例如：

```text
地址       数据
0x0001    AA BB
0x0002    CC DD
0x0003    12 34
```

每个地址对应一个 16-bit Register。

---

# 11. `write_registers(30, values)` 到底做了什么？

例如：

```python
values = [100, 200, 300, 1, 75, 0]

response = client.write_registers(30, values)
```

这里：

```text
30
```

是起始地址。

因为：

```text
len(values) = 6
```

所以连续写：

```text
HR address 30 = 100
HR address 31 = 200
HR address 32 = 300
HR address 33 = 1
HR address 34 = 75
HR address 35 = 0
```

也就是：

```text
Starting Address = 30
Quantity = 6
```

通常对应功能码：

```text
FC16 / 0x10
Write Multiple Registers
```

---

# 12. 为什么批量写比连续调用 6 次单寄存器写更合理？

你可以这样写：

```python
client.write_register(30, 100)
client.write_register(31, 200)
client.write_register(32, 300)
client.write_register(33, 1)
client.write_register(34, 75)
client.write_register(35, 0)
```

但这会产生 6 次请求。

而：

```python
client.write_registers(30, [100, 200, 300, 1, 75, 0])
```

只产生一次 FC16 请求。

优点：

- 网络往返次数少；
- 更新更集中；
- 多个相关参数更接近“同时更新”；
- 减少部分参数已更新、部分还未更新的中间状态。

---

# 13. 你的虚拟苗带代码应该怎样理解？

原始逻辑：

```python
values = [
    encode_int16(round(self.lane1.value() * 10)),
    encode_int16(round(self.lane2.value() * 10)),
    encode_int16(round(self.lane3.value() * 10)),
    int(self.virtual_enabled.isChecked()),
    round(self.virtual_gate.value() * 100),
    int(self.virtual_direct.isChecked()),
]

response = self.modbus.write_registers(30, values)
```

可以整理成协议表：

| 协议地址 | 参数 | 编码方式 |
|---:|---|---|
| HR30 | lane1 | `int16(value × 10)` |
| HR31 | lane2 | `int16(value × 10)` |
| HR32 | lane3 | `int16(value × 10)` |
| HR33 | virtual_enabled | `0/1` |
| HR34 | virtual_gate | `value × 100` |
| HR35 | virtual_direct | `0/1` |

例如：

```text
lane1 = -10.5
lane2 = 0.0
lane3 = 12.8
enabled = True
gate = 0.75
direct = False
```

逻辑值：

```text
-105
0
128
1
75
0
```

如果负数通过 16-bit 补码编码：

```text
-105 → 65431
```

最终发送：

```text
[65431, 0, 128, 1, 75, 0]
```

---

# 14. 为什么需要 `encode_int16()`？

Modbus Register 本质上只是一串 16-bit 数据。

协议本身不知道：

```text
65431
```

究竟应该解释为：

```text
65431
```

还是：

```text
-105
```

如果双方约定按 `int16` 解释，则负数采用二进制补码。

范围：

```text
int16: -32768 ~ 32767
uint16: 0 ~ 65535
```

例如：

```text
-1
```

16 位补码：

```text
1111 1111 1111 1111
```

如果当无符号看：

```text
65535
```

如果当 `int16` 看：

```text
-1
```

因此应用协议必须明确：

- signed 还是 unsigned；
- 缩放因子；
- 单位；
- 枚举值；
- bit 定义。

---

# 15. 缩放因子为什么常见？

Holding Register 只存整数，而工程参数经常有小数。

例如：

```text
真实值 = 12.3 cm
```

约定：

```text
Register = 真实值 × 10
```

于是：

```text
12.3 → 123
```

接收端：

```text
123 / 10 = 12.3
```

这种方式叫：

> Scaling / Scale Factor

你的代码中：

```text
lane1/2/3：×10
gate：×100
```

意味着分辨率分别是：

```text
0.1
0.01
```

---

# 16. 写地址和读 Holding Register 地址是同一个协议地址空间吗？

**是。**

例如：

```python
client.write_registers(30, [100, 200, 300])
```

写的是：

```text
HR30
HR31
HR32
```

之后：

```python
client.read_holding_registers(address=30, count=3)
```

正常就应该读回：

```text
[100, 200, 300]
```

因为：

```text
FC16 + address 30
```

和：

```text
FC03 + address 30
```

都访问同一个 Holding Register 地址空间。

区别只是：

```text
FC16 = 写
FC03 = 读
```

---

# 17. `write_registers(0, ...)` 可以吗？

从 Modbus 协议地址角度：

```text
address 0
```

是合法的。

例如：

```python
client.write_registers(0, [10, 20, 30])
```

意味着：

```text
HR address 0 = 10
HR address 1 = 20
HR address 2 = 30
```

但是：

> Modbus 协议允许 address 0，不代表具体设备一定定义了 address 0。

如果设备手册从：

```text
0x0001
```

开始，而且没有定义：

```text
0x0000
```

那么写：

```python
write_registers(0, ...)
```

设备可能返回：

```text
Illegal Data Address
```

因此原则是：

> 协议允许什么是一回事，设备 Register Map 定义了什么是另一回事。

---

# 18. Master / Slave 和 Client / Server

传统 Modbus RTU 常说：

```text
Master / Slave
主站 / 从站
```

Modbus TCP 更常说：

```text
Client / Server
客户端 / 服务器
```

可以先这样对应：

```text
Master ≈ Client
Slave  ≈ Server
```

核心不是名字，而是谁主动发起请求：

```text
Client / Master
      │
      │ Request
      ▼
Server / Slave
      │
      │ Response
      ▼
Client / Master
```

---

# 19. 主站和从站最重要的区别

## 主站 / Client

负责：

- 主动建立连接；
- 主动发请求；
- 指定功能码；
- 指定寄存器地址；
- 指定读取数量或写入数据；
- 等待 Server 返回。

典型代码：

```python
client.connect()
client.read_holding_registers(...)
client.write_register(...)
client.write_registers(...)
```

---

## 从站 / Server

负责：

- 监听端口；
- 等待 Client；
- 维护自己的数据模型；
- 根据功能码访问对应数据区；
- 返回响应。

它通常不会自己突然向 Client 发一条普通 Modbus Request。

---

# 20. Client 和 Server 的 IP 配置为什么不一样？

Client 配置：

```python
ModbusTcpClient(
    host="192.168.2.24",
    port=5021
)
```

这里的 host 表示：

> 我要连接谁？

即：

```text
目标 Server IP = 192.168.2.24
```

Server 配置：

```text
bind 192.168.2.24:5021
```

或：

```text
bind 0.0.0.0:5021
```

表示：

> 我要在本机哪个网络接口、哪个端口监听？

因此：

```text
Client host
```

和：

```text
Server bind address
```

含义不同。

---

# 21. `0.0.0.0` 是什么意思？

Server：

```text
0.0.0.0:5021
```

表示：

> 在本机所有可用 IPv4 网络接口上监听 5021。

例如一台 Jetson 有：

```text
eth0  = 192.168.2.24
wlan0 = 192.168.1.130
lo    = 127.0.0.1
```

Server bind：

```text
0.0.0.0:5021
```

意味着这些本机接口都可以承接发往 5021 的连接。

而如果 bind：

```text
192.168.2.24:5021
```

则只绑定该本机地址。

---

# 22. Client 的本地端口为什么不是 5021？

典型 TCP 连接：

```text
Client
192.168.2.10:53724
        │
        ▼
Server
192.168.2.24:5021
```

Server 使用固定监听端口：

```text
5021
```

Client 本地端口通常由操作系统临时分配，例如：

```text
53724
```

所以并不是：

```text
5021 ↔ 5021
```

而通常是：

```text
随机临时端口 → Server 固定端口
```

---

# 23. Server 为什么需要 Datastore？

Client 通常不需要自己建立一套：

```text
HR0
HR1
HR2
...
```

因为 Client 是去访问别人的寄存器。

Server 则必须维护一套可以被访问的数据：

```text
Server
│
├─ Coil
├─ Discrete Input
├─ Input Register
└─ Holding Register
```

PyModbus 中，这类数据通常由 Datastore / DataBlock 管理。

---

# 24. 解析你的 Server 初始化代码

代码：

```python
def __init__(self, host="192.168.2.24", port=5021):
    self.hr = ModbusSequentialDataBlock(1, [0] * 100)
    self.ir = ModbusSequentialDataBlock(1, [0] * 100)
    self.co = ModbusSequentialDataBlock(1, [False] * 64)
    self.di = ModbusSequentialDataBlock(1, [False] * 64)

    store = ModbusSlaveContext(
        di=self.di,
        co=self.co,
        hr=self.hr,
        ir=self.ir
    )

    self.context = ModbusServerContext(
        slaves=store,
        single=True
    )

    self.host, self.port = host, int(port)
    self.server = None
```

整个结构：

```text
ModbusServerContext
        │
        ▼
ModbusSlaveContext
        │
   ┌────┼────┬────┐
   │    │    │    │
  DI   CO   IR   HR
```

---

# 25. `ModbusSequentialDataBlock(1, [0] * 100)` 是什么？

可以理解成：

```python
ModbusSequentialDataBlock(
    starting_address,
    initial_values
)
```

所以：

```python
ModbusSequentialDataBlock(1, [0] * 100)
```

表示：

> 创建一块连续 DataBlock，从内部地址 1 开始，共 100 个位置，初始值全部为 0。

即：

```text
Datastore address 1   → 0
Datastore address 2   → 0
...
Datastore address 100 → 0
```

---

# 26. 为什么 `[0] * 100` 是 100 个寄存器？

Python：

```python
[0] * 100
```

生成：

```text
[0, 0, 0, ..., 0]
```

共 100 个元素。

所以：

```text
起始地址 = 1
元素数量 = 100
```

覆盖：

```text
1 ~ 100
```

---

# 27. Coil / DI 为什么用 `[False] * 64`？

因为 Coil 和 Discrete Input 是 bit 类数据。

所以：

```python
[False] * 64
```

可以理解为：

```text
64 个初始值为 0 / False 的逻辑位
```

而：

```python
[0] * 100
```

用于 16-bit Register 数据更直观。

---

# 28. 为什么 HR、IR、CO、DI 都可以从地址 1 开始？

因为它们是不同的数据区。

可以同时存在：

```text
HR address 1
IR address 1
CO address 1
DI address 1
```

互不冲突。

就像：

```text
不同文件夹里都可以有一个 1.txt
```

真正定位时还需要知道是哪一个数据区。

---

# 29. `ModbusSlaveContext(...)` 是什么？

它的作用可以理解为：

> 把四块独立 DataBlock 组装成一个 Modbus 逻辑设备的数据上下文。

代码：

```python
store = ModbusSlaveContext(
    di=self.di,
    co=self.co,
    hr=self.hr,
    ir=self.ir
)
```

相当于建立：

```text
一个 Modbus 逻辑设备
│
├─ DI → self.di
├─ CO → self.co
├─ HR → self.hr
└─ IR → self.ir
```

之后 Server 收到不同功能码时，Context 会选择对应的数据区。

---

# 30. `ModbusServerContext(..., single=True)` 是什么？

它在 `SlaveContext` 外面再包一层 Server 级上下文。

```python
self.context = ModbusServerContext(
    slaves=store,
    single=True
)
```

`single=True` 可以先理解成：

> 当前 Server 使用一套统一的数据上下文。

也就是说不是根据多个不同 Slave / Unit ID 分别维护很多套完全独立的数据。

---

# 31. `self.host, self.port = host, int(port)` 做了什么？

仅仅保存：

```python
self.host = host
self.port = int(port)
```

例如：

```text
self.host = "192.168.2.24"
self.port = 5021
```

这一步本身：

> 还没有真正开始监听。

真正 Server 启动通常还会在其他函数里出现：

```python
StartTcpServer(...)
```

或对应 Server 实例的启动逻辑。

---

# 32. `self.server = None` 是什么？

表示：

> 当前还没有保存一个已经启动的 Server 对象。

以后代码可能会：

```python
self.server = ...
```

用来保存真正创建的 Server 实例。

---

# 33. 最关键：协议地址和 Datastore 地址不是同一个“概念”

要区分三层：

```text
① Modbus Protocol Address
② PyModbus Datastore / DataBlock Address
③ Python List Index
```

它们经常数值相近，所以特别容易被误认为是一回事。

---

# 34. 协议地址

例如 Client：

```python
client.write_registers(30, [123])
```

这里：

```text
30
```

是 Client 发进 Modbus 请求里的：

> Protocol Address / Starting Address

即：

```text
FC16
address = 30
```

---

# 35. Datastore 地址

Server 内部：

```python
self.hr = ModbusSequentialDataBlock(1, [0] * 100)
```

这里的：

```text
1
```

是 DataBlock 自己的 starting address。

这是 Python Server 内部数据存储层的地址概念。

---

# 36. Python List Index

DataBlock 内部最终还是要落到类似数组的数据结构上。

如果 DataBlock 从：

```text
address 1
```

开始，那么：

```text
Datastore address 1 → values[0]
Datastore address 2 → values[1]
Datastore address 3 → values[2]
...
```

计算关系：

```text
list_index = datastore_address - datastore_start
```

例如：

```text
31 - 1 = 30
```

所以：

```text
Datastore address 31
```

对应：

```python
values[30]
```

---

# 37. 为什么你这套 `DataBlock` 从 1 开始？

这里必须结合你实际使用的 PyModbus API 风格理解。

在较老的 `ModbusSlaveContext` API 中，默认常见行为是：

```text
外部协议地址 0
→ Context 内部转成 datastore 地址 1
```

于是：

```text
Protocol address 0 → Datastore address 1
Protocol address 1 → Datastore address 2
Protocol address 30 → Datastore address 31
```

这就和：

```python
ModbusSequentialDataBlock(1, ...)
```

对应起来。

---

# 38. 最重要的一张地址映射图

以你的旧式 `ModbusSlaveContext + DataBlock(start=1)` 思路为例：

```text
Client / Modbus协议地址
          30
           │
           │ Context 地址映射
           ▼
Datastore address
          31
           │
           │ DataBlock start = 1
           │ 31 - 1
           ▼
Python list index
          30
```

也就是：

```text
30 → 31 → values[30]
```

这三个数字分别属于不同层，不矛盾。

---

# 39. 为什么会出现这种“+1 再 -1”？

因为 Context 和 DataBlock 各自解决不同问题：

## Context

解决：

> 外部 Modbus 地址如何映射到内部逻辑地址。

## DataBlock

解决：

> 内部逻辑地址如何映射到 Python 容器下标。

所以：

```text
协议地址 30
```

进入 Context 后可能变成：

```text
Datastore address 31
```

再进入 `DataBlock(start=1)`：

```text
31 - 1 = list index 30
```

最终还是：

```python
values[30]
```

---

# 40. 直接访问 `self.hr` 和通过 Context 访问有什么区别？

这是非常重要的工程问题。

假设 Client：

```python
client.write_registers(30, [123])
```

如果你的旧式 Context 做了：

```text
30 → 31
```

那么数据最终落在：

```text
self.hr Datastore address 31
```

此时如果 Server 内部直接绕开 Context：

```python
self.hr.getValues(31, 1)
```

才是在直接读 Datastore address 31。

而：

```python
self.hr.getValues(30, 1)
```

读的是 Datastore address 30，是另外一个位置。

---

# 41. 如果通过 `store/context` 读取呢？

如果通过：

```text
ModbusSlaveContext
```

这一层访问，那么应该继续使用“协议语义上的地址”。

例如概念上：

```python
store.getValues(3, 30, count=1)
```

Context 会负责完成它自己的地址转换，再访问实际 DataBlock。

所以要牢记：

```text
通过 Context 访问
≠
直接访问 DataBlock
```

是否需要手工 `+1`，取决于你进入的是哪一层。

---

# 42. 最容易犯的错误

## 错误 1：把协议地址和 Python list index 当成同一个东西

看到：

```python
write_registers(30, ...)
```

就直接认为：

```python
some_list[30]
```

一定是它。

不一定。

中间可能还有：

```text
Context
DataBlock start address
```

的映射。

---

## 错误 2：看到设备手册 `0x0001` 就自动写 0

不能这样。

如果手册写的是：

```text
Address = 0x0001
```

通常应优先写：

```python
address=0x0001
```

只有确定这是“第一个寄存器编号”而不是实际协议地址时，才考虑 1-based / 0-based 转换。

---

## 错误 3：把 HR30 和传统 40030 混在一起

工程师口头说：

```text
HR30
```

可能表示：

```text
Holding Register protocol address 30
```

而传统 `4xxxx` 体系：

```text
protocol address 30
```

常对应：

```text
40031
```

所以协议文档必须明确是：

```text
Address / Offset
```

还是：

```text
Reference Number
```

---

# 43. PyModbus 版本问题必须注意

你的代码：

```python
ModbusSlaveContext(...)
ModbusServerContext(slaves=..., single=True)
```

属于较早期 PyModbus 3.x 常见 API 风格。

PyModbus 后续版本对：

- `ModbusSlaveContext`
- `ModbusDeviceContext`
- `slaves`
- `devices`
- zero-based / one-based 行为
- Server API

都有过调整。

因此以后升级环境时，第一件事应该检查：

```python
import pymodbus
print(pymodbus.__version__)
```

不要默认：

> 新版本地址处理一定和旧项目完全一样。

对于生产项目，建议把 PyModbus 版本固定在依赖文件中。

---

# 44. 一个非常实用的验证实验

如果你怀疑地址是否偏 1，不要猜。

可以做最小实验。

Client：

```python
client.write_registers(0, [111])
client.write_registers(1, [222])
client.write_registers(30, [333])
```

然后 Server 侧分别检查附近地址。

目标是建立实际映射表：

```text
Client address 0  → Datastore ?
Client address 1  → Datastore ?
Client address 30 → Datastore ?
```

只要测试 3 个值，地址机制马上就能确定。

---

# 45. 读回验证法

Client 写：

```python
client.write_registers(30, [12345])
```

马上读：

```python
result = client.read_holding_registers(
    address=30,
    count=1
)
```

如果返回：

```text
12345
```

说明协议层：

```text
write HR30
read HR30
```

是一致的。

如果 Server 内部自己读取时得到别的位置，则问题多半在：

```text
Context ↔ DataBlock
```

的内部地址映射上，而不是 Modbus 网络地址本身。

---

# 46. 建议工程里统一写 Register Map

不要让地址只藏在代码中。

建议建立明确表格：

| 参数名 | 数据区 | 协议地址 | Hex | 类型 | Scale | 单位 | 读写 |
|---|---|---:|---|---|---:|---|---|
| lane1 | HR | 30 | 0x001E | int16 | 0.1 | cm | R/W |
| lane2 | HR | 31 | 0x001F | int16 | 0.1 | cm | R/W |
| lane3 | HR | 32 | 0x0020 | int16 | 0.1 | cm | R/W |
| enabled | HR | 33 | 0x0021 | uint16 | 1 | bool | R/W |
| gate | HR | 34 | 0x0022 | uint16 | 0.01 | - | R/W |
| direct | HR | 35 | 0x0023 | uint16 | 1 | bool | R/W |

这样以后：

```python
write_registers(0x001E, values)
```

和协议表能直接对应。

---

# 47. 最好不要在代码里大量裸写魔法数字

不推荐：

```python
client.write_registers(30, values)
```

更推荐：

```python
HR_VIRTUAL_LANE_START = 0x001E

client.write_registers(
    HR_VIRTUAL_LANE_START,
    values
)
```

甚至：

```python
HR_LANE1 = 0x001E
HR_LANE2 = 0x001F
HR_LANE3 = 0x0020
HR_VIRTUAL_ENABLE = 0x0021
HR_VIRTUAL_GATE = 0x0022
HR_VIRTUAL_DIRECT = 0x0023
```

优点：

- 和协议文档一致；
- 减少 off-by-one；
- 调试更容易；
- 以后别人接手代码也容易理解。

---

# 48. Client 和 Server 最好统一“协议地址”语言

例如团队讨论时统一说：

```text
Holding Register protocol address 0x001E
```

而不是有人说：

```text
HR30
```

有人说：

```text
40031
```

还有人说：

```text
第31个寄存器
```

否则三个人可能说的是同一个位置，却以为是三个不同位置。

---

# 49. 一个完整 Modbus TCP 请求可以分成几层

例如：

```python
client.write_registers(30, [123])
```

从高到低：

```text
应用层：
lane1 = 12.3

↓ ×10

应用编码：
123

↓

Modbus：
FC16
address = 30
value = 123

↓

TCP：
连接到 Server IP:Port

↓

Server：
解析请求

↓

Context：
选择 Holding Register
处理地址映射

↓

DataBlock：
定位内部元素

↓

Python：
实际保存数值
```

---

# 50. IP、Slave ID、Register Address 三种“地址”不要混

## IP 地址

例如：

```text
192.168.2.24
```

回答：

> 网络上是哪台机器？

---

## Unit ID / Slave ID

例如：

```text
1
```

回答：

> Modbus 逻辑设备是谁？

在 RTU 和 TCP↔RTU Gateway 场景尤其重要。

---

## Register Address

例如：

```text
0x001E / 30
```

回答：

> 这台 Modbus 设备内部哪个寄存器？

逻辑关系：

```text
IP
 ↓
Modbus Server
 ↓
Unit ID
 ↓
数据区 HR
 ↓
Register Address 30
```

---

# 51. Modbus TCP Server 中 Unit ID 为什么有时看起来不重要？

纯 TCP 点对点场景下，Server 往往只有一套 Context，所以 Unit ID 可能不会造成明显区别。

但如果存在：

```text
Modbus TCP Client
      ↓
TCP-to-RTU Gateway
      ↓
RS485 多个从站
```

那么 Unit ID 就可以用来区分后面的 RTU 从站。

所以不能把 Unit ID 和 Register Address 混成一回事。

---

# 52. Modbus TCP 报文的高层结构

Modbus TCP 大体：

```text
MBAP Header
+
PDU
```

PDU 里包含：

```text
Function Code
+
Function Data
```

例如 FC16：

```text
Function Code
Starting Address
Quantity of Registers
Byte Count
Register Values
```

假设：

```python
write_registers(30, [100, 200])
```

关键部分：

```text
FC      = 0x10
Address = 0x001E
Count   = 0x0002
Bytes   = 0x04

Data:
00 64
00 C8
```

因为：

```text
100 = 0x0064
200 = 0x00C8
```

---

# 53. 为什么 `0x001E` 不会以字符串形式在网络上传输？

代码：

```python
address = 0x001E
```

`0x` 只是源码写法。

实际程序里的值就是整数：

```text
30
```

网络中地址字段发送的是二进制：

```text
0000 0000 0001 1110
```

按字节看：

```text
00 1E
```

所以：

```text
0x001E
30
0000 0000 0001 1110
```

只是同一个数的不同表示法。

---

# 54. Response 和 `isError()`

Client：

```python
response = client.write_registers(30, values)
```

返回：

```python
response
```

因为 Modbus 是请求/响应协议。

正常：

```text
Client Request
      ↓
Server 执行
      ↓
Server Response
```

代码：

```python
if response.isError():
    ...
```

是在检查 Server 是否返回 Modbus 异常响应。

常见异常：

```text
Illegal Function
Illegal Data Address
Illegal Data Value
Slave/Server Device Failure
```

---

# 55. 仅判断 `self.modbus` 存在，不等于连接一定正常

例如：

```python
if not self.modbus:
    ...
```

只能说明：

> Client 对象是否存在。

即使对象存在：

```text
网线可能断了
Server 可能重启了
端口可能不监听
TCP 可能超时
```

所以实际工程代码最好还需要：

```python
try:
    response = self.modbus.write_registers(...)
except Exception as e:
    ...
```

并区分：

```text
TCP连接失败
Modbus异常响应
业务数据错误
```

---

# 56. Modbus TCP 的故障定位建议

遇到“写不进去/读不到”时按层排查。

## 第 1 层：网络

检查：

```bash
ping 192.168.2.24
```

以及端口：

```bash
ss -lntp | grep 5021
```

---

## 第 2 层：TCP

确认：

```text
Client 连接的是正确 IP
Client 连接的是正确 Port
Server 确实处于 LISTEN
防火墙没有阻断
```

---

## 第 3 层：Modbus

确认：

```text
功能码正确
Unit ID 正确
Register Address 正确
Count 正确
```

---

## 第 4 层：数据区

确认：

```text
你读的是 HR，而不是 IR
你写的是 HR，而不是 Coil
```

---

## 第 5 层：地址映射

确认：

```text
协议 address
Context address
Datastore start address
Python list index
```

是否存在 `+1/-1`。

---

## 第 6 层：业务编码

确认：

```text
int16 / uint16
×10 / ×100
单位
bit 位定义
大小端
32-bit 数据寄存器顺序
```

---

# 57. 建议你以后调试地址时做“单点实验”

不要一次写六个复杂参数。

先：

```python
client.write_registers(30, [1234])
```

然后：

```python
client.read_holding_registers(30, count=1)
```

确保读回：

```text
1234
```

再逐步扩展：

```python
client.write_registers(30, [111, 222, 333])
```

确认：

```text
30 = 111
31 = 222
32 = 333
```

这样最容易定位地址问题。

---

# 58. 如果怀疑正好偏 1 怎么办？

测试：

```python
write address 30 = 1111
```

然后分别观察：

```text
30
31
29
```

哪一个真正变化。

如果：

```text
Client address 30
```

在直接 DataBlock 观察中变成：

```text
Datastore 31
```

说明中间 Context 做了 one-based 映射。

这种办法比凭感觉猜更可靠。

---

# 59. 你目前应该形成的核心心智模型

```text
                           ┌──────────────────┐
                           │   Application    │
                           │ lane1 = -10.5    │
                           └────────┬─────────┘
                                    │ ×10
                                    ▼
                                  -105
                                    │
                                    │ int16 encode
                                    ▼
                                  65431
                                    │
                                    ▼
┌───────────────┐           Modbus Client
│ Python GUI    │ write_registers(30, ...)
└───────────────┘                  │
                                   │ FC16
                                   │ address 30
                                   ▼
                           ┌───────────────┐
                           │ Modbus Server │
                           └───────┬───────┘
                                   │
                                   ▼
                         ModbusSlaveContext
                                   │
                                   ▼
                           Holding Register
                                   │
                                   ▼
                         Datastore / DataBlock
                                   │
                                   ▼
                           Python 内部数据
```

---

# 60. 一句话理解每个核心概念

## Register

> 一个 Modbus 数据位置。

## Holding Register

> 一个 16-bit、通常可读写的寄存器数据区。

## Register Address

> 这个数据区中的协议位置。

## 40001

> 传统参考编号，不一定是报文里的直接地址。

## `0x001E`

> 十六进制写法，数值等于十进制 30。

## `write_registers(30, values)`

> 从 HR 协议地址 30 开始连续写多个 16-bit 寄存器。

## `read_holding_registers(30, count=n)`

> 从同一个 HR 协议地址空间的 30 开始连续读取。

## Client

> 主动发 Modbus Request。

## Server

> 被动监听、维护数据、返回 Response。

## Master

> 传统 Modbus 中的主动方。

## Slave

> 传统 Modbus 中的被动方。

## Datastore

> Server 内部保存 Modbus 数据的存储层。

## DataBlock

> Datastore 中某一段连续地址的数据块。

## Context

> 在 Modbus 请求与 DataBlock 之间进行数据区选择、地址处理、设备上下文管理。

---

# 61. 一张终极对照表

| 你看到的东西 | 属于哪一层 | 示例 | 意义 |
|---|---|---|---|
| `192.168.2.24` | TCP/IP | IP | 找哪台机器 |
| `5021` | TCP | Port | 找哪个网络服务 |
| Unit ID | Modbus | `1` | 找哪个逻辑设备 |
| FC03 | Modbus | `03` | 读 HR |
| FC16 | Modbus | `0x10` | 写多个 HR |
| Protocol Address | Modbus | `30` | HR 中哪个位置 |
| Hex Address | 表示法 | `0x001E` | 同一个 30 |
| `40031` | 文档参考编号 | `40031` | 经典 HR reference |
| DataBlock Start | PyModbus Server | `1` | 内部数据块起始地址 |
| Datastore Address | PyModbus Server | `31` | 内部逻辑存储地址 |
| List Index | Python | `30` | Python 容器下标 |

---

# 62. 复习题

## 题 1

```python
client.write_registers(0x001E, [10, 20, 30])
```

写了哪些协议地址？

答案：

```text
0x001E = 30
0x001F = 31
0x0020 = 32
```

所以：

```text
HR30 = 10
HR31 = 20
HR32 = 30
```

---

## 题 2

```python
client.read_holding_registers(30, count=3)
```

和上面的写操作是否访问同一组位置？

答案：

> 是。两者都访问 Holding Register 协议地址 30~32。

---

## 题 3

`0x30` 等于十进制多少？

答案：

```text
3 × 16 = 48
```

不是 30。

---

## 题 4

经典 `40031` 对应协议地址多少？

答案：

```text
40031 - 40001 = 30
```

---

## 题 5

如果设备手册直接写：

```text
Address = 0x0001
```

是否一定要在 Python 写 `address=0`？

答案：

> 不一定，而且通常不应该擅自减 1。先确认手册这一列到底是实际协议地址，还是 1-based reference number。

---

## 题 6

Client 和 Server 哪个主动发请求？

答案：

```text
Client
```

传统叫法近似：

```text
Master
```

---

## 题 7

Server 为什么要有 Datastore？

答案：

> 因为 Server 必须有地方保存和提供 Coil、DI、IR、HR 等 Modbus 数据。

---

## 题 8

`ModbusSequentialDataBlock(1, [0] * 100)` 的 `1` 是什么？

答案：

> DataBlock 的内部 starting address，不是 IP，不是 TCP Port，也不是 Python list index。

---

## 题 9

为什么 DataBlock address 31 可能对应 Python `values[30]`？

答案：

因为 DataBlock start=1：

```text
31 - 1 = 30
```

---

## 题 10

为什么 Client protocol address 30 可能最终对应 DataBlock address 31？

答案：

> 取决于你当前 PyModbus Context 的地址映射行为。较老的 `ModbusSlaveContext` API 常见默认模式会把协议地址映射为 one-based datastore 地址。

---

# 63. 最后必须背下来的 12 句话

1. **Modbus TCP Client 是主动方，Server 是被动响应方。**
2. **传统 Master ≈ Client，Slave ≈ Server。**
3. **Holding Register 每个是 16 bit = 2 Byte。**
4. **`write_registers()` 写的是 Holding Register。**
5. **`read_holding_registers()` 和 `write_registers()` 使用同一个 HR 协议地址空间。**
6. **`write_registers(30, [a,b,c])` 写的是 address 30、31、32。**
7. **`0x001E` 和十进制 `30` 是同一个整数。**
8. **`0x` 只是十六进制表示方式，不是 Modbus 特殊地址类型。**
9. **40001 这类通常是传统参考编号，不一定是线路上的直接地址。**
10. **协议地址、Datastore 地址、Python list index 是三个不同层次。**
11. **PyModbus 版本和 Context 配置可能影响协议地址到 Datastore 地址的映射。**
12. **遇到地址问题不要猜，用单寄存器写入 + 读回 + Server 内部观察做最小实验。**

---

# 64. 最终工程思维

以后再看到：

```python
self.modbus.write_registers(30, values)
```

应该立即在脑中展开成：

```text
谁？
→ Modbus Client

干什么？
→ FC16 写多个 Holding Register

从哪里开始？
→ Protocol Address 30 = 0x001E

写几个？
→ len(values)

写到哪里？
→ Server 的 Holding Register 数据区

Server 内部怎么存？
→ Context → Datastore → DataBlock

有没有可能偏 1？
→ 看 PyModbus 版本、Context 行为和 DataBlock 起始地址

业务值是什么？
→ 再看 int16、scale、单位、bit 定义
```

真正把这套链路想清楚之后，Modbus 就不再是“神秘寄存器”，而只是：

> **一套请求/响应协议 + 四类逻辑数据区 + 明确的地址映射 + 你自己定义的业务数据协议。**
