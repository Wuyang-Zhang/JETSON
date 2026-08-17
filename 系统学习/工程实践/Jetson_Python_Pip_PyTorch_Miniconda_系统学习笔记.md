# Jetson Orin NX 上的 Python / pip / PyTorch / Miniconda 安装与环境管理详解

> 面向 Jetson 初学者与工程实践者的系统复习笔记  
> 主题：Jetson AI Lab PyPI 源、`python -m pip`、`-m`、PyTorch 三件套版本匹配、Miniconda 安装、ARM64/aarch64、Wheel 文件名、常见排错

---

## 0. 这篇笔记解决什么问题？

这次我们围绕 Jetson 上安装 Python 深度学习环境，实际遇到了这些问题：

1. `https://pypi.jetson-ai-lab.dev/` 无法访问怎么办？
2. Jetson AI Lab 的 PyPI 源应该怎么写到 `pip install` 命令中？
3. 下面这条命令每一部分到底是什么意思？

```bash
python3 -m pip install torch==2.11.0 \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

4. `python3 -m pip` 里面的 `-m` 是什么？
5. 为什么不直接写 `pip install ...`？
6. `torch / torchvision / torchaudio` 的版本为什么要匹配？
7. 为什么 Jetson 不能简单照搬普通 PC 上的 PyTorch 安装方式？
8. Miniconda 在 Jetson 上怎么安装？
9. 为什么 Jetson 要下载 `Linux-aarch64` 版本？
10. Conda、Python、pip、CUDA、PyTorch、JetPack 之间到底是什么关系？
11. 怎样检查“我现在到底在使用哪个 Python、哪个 pip、哪个 PyTorch”？
12. 遇到版本冲突、CUDA 不可用、装错环境时怎么定位？

这篇笔记把这些问题串成一个完整知识体系。

---

# 1. 先建立整体认知：Jetson 上到底有哪些层？

在 Jetson 上安装深度学习环境时，最容易混乱的原因，是大家经常把下面这些东西混在一起：

```text
Jetson 硬件
   ↓
Ubuntu Linux
   ↓
JetPack
   ↓
CUDA / cuDNN / TensorRT 等 NVIDIA 组件
   ↓
Python
   ↓
pip / conda
   ↓
PyTorch / torchvision / torchaudio / ultralytics
   ↓
你的项目代码
```

这几层不是一回事。

## 1.1 Jetson 硬件

例如：

```text
Jetson Orin NX
```

它使用 ARM64 架构，而不是普通 PC 最常见的 x86_64。

查看架构：

```bash
uname -m
```

Jetson 通常输出：

```text
aarch64
```

这里：

```text
aarch64 ≈ ARM64
```

在大多数 Linux 软件发行语境里，可以把它们理解成同一类 64 位 ARM 架构名称。

---

# 2. 为什么 Jetson 上不能随便安装普通 PyTorch？

普通 PC 常见的是：

```text
Intel / AMD CPU
架构：x86_64
```

而 Jetson 通常是：

```text
NVIDIA ARM SoC
架构：aarch64
```

这意味着一个编译好的 Python 二进制包，必须同时匹配：

- CPU 架构
- Python 版本
- Python ABI
- 操作系统
- CUDA / JetPack 环境
- PyTorch 自身版本

所以：

```text
“这个包叫 torch”
```

并不意味着：

```text
“所有机器都能装同一个 torch wheel”
```

---

# 3. Wheel 是什么？

Python 中常见安装包后缀：

```text
.whl
```

这叫：

```text
Wheel
```

它通常是已经编译好的 Python 二进制安装包。

例如你在 Jetson AI Lab 仓库中可能看到：

```text
torch-2.11.0-cp310-cp310-linux_aarch64.whl
```

拆开看：

```text
torch
2.11.0
cp310
cp310
linux_aarch64
.whl
```

分别表示：

| 字段 | 含义 |
|---|---|
| `torch` | 包名 |
| `2.11.0` | 软件版本 |
| `cp310` | CPython 3.10 |
| 第二个 `cp310` | CPython 3.10 ABI |
| `linux_aarch64` | Linux ARM64 |
| `.whl` | Wheel 安装包 |

所以如果你的系统是：

```text
Python 3.10
Linux
aarch64
```

这个 Wheel 才有可能匹配。

如果你使用：

```text
Python 3.12
```

却只有：

```text
cp310
```

那么 pip 通常不会把这个 wheel 当作兼容包。

---

# 4. Jetson AI Lab 的 PyPI 源是什么？

普通 Python 包默认主要从 PyPI 获取：

```text
https://pypi.org/
```

而 Jetson 上很多深度学习库需要专门针对：

```text
JetPack
CUDA
ARM64
```

进行编译。

因此 Jetson 社区会提供针对 Jetson 的专用 Python 软件源。

例如：

```text
https://pypi.jetson-ai-lab.io/jp6/cu126
```

可以大致理解为：

```text
pypi.jetson-ai-lab.io
        │
        └── Jetson AI Lab 软件仓库

jp6
 └── JetPack 6 系列

cu126
 └── CUDA 12.6 对应构建
```

注意：

> 具体有哪些版本、哪些 wheel，以仓库当前实际提供内容为准。

不要因为“版本号看起来新”就直接升级。

---

# 5. `pip install` 到底在做什么？

例如：

```bash
pip install numpy
```

含义就是：

```text
pip
 ↓
寻找 numpy
 ↓
解析依赖
 ↓
下载合适版本
 ↓
安装进某个 Python 环境
```

但这里有一个非常关键的问题：

> 这个 `pip` 到底属于哪个 Python？

这就是为什么工程中更推荐：

```bash
python -m pip
```

---

# 6. `python3 -m pip` 是什么意思？

这是本次最重要的基础知识之一。

命令：

```bash
python3 -m pip
```

拆开看：

```text
python3
-m
pip
```

---

## 6.1 `python3`

表示：

```text
启动这个 Python 3 解释器
```

你可以查看它在哪里：

```bash
which python3
```

例如：

```text
/usr/bin/python3
```

也可以：

```bash
python3 --version
```

例如：

```text
Python 3.10.12
```

---

## 6.2 `-m`

`-m` 中的 `m` 来自：

```text
module
```

因此：

```bash
python3 -m xxx
```

意思是：

> 使用这个 Python 去运行名为 `xxx` 的 Python 模块。

例如：

```bash
python3 -m pip
```

就是：

> 使用当前这个 `python3` 去运行它对应的 `pip` 模块。

---

# 7. `-m` 不只是给 pip 用

例如：

```bash
python3 -m pip
```

运行 pip 模块。

```bash
python3 -m venv myenv
```

运行 `venv` 模块。

```bash
python3 -m http.server
```

运行 Python 自带 HTTP Server 模块。

```bash
python3 -m unittest
```

运行单元测试模块。

所以可以记住：

```text
python -m 模块名
```

就是：

```text
让指定 Python 解释器运行这个模块
```

---

# 8. 为什么推荐 `python -m pip`，而不是直接 `pip`？

这是多 Python 环境中极其重要的问题。

假设系统存在：

```text
/usr/bin/python3
/usr/bin/pip3

/home/nvidia/miniconda3/bin/python
/home/nvidia/miniconda3/bin/pip

/home/nvidia/miniconda3/envs/vision/bin/python
/home/nvidia/miniconda3/envs/vision/bin/pip
```

如果你直接执行：

```bash
pip install torch
```

Shell 会根据：

```text
PATH
```

找到第一个叫 `pip` 的程序。

但是这个 pip 不一定属于你准备运行项目的那个 Python。

于是可能发生：

```text
pip 把 torch 安装到了 Python A
             ↓

你运行项目时使用 Python B
             ↓

Python B 找不到 torch
             ↓

ModuleNotFoundError
```

例如：

```text
ModuleNotFoundError: No module named 'torch'
```

明明刚刚：

```bash
pip install torch
```

显示安装成功，却 import 不到。

---

## 8.1 用 `python -m pip` 避免这个问题

例如：

```bash
/home/nvidia/miniconda3/envs/vision/bin/python -m pip install torch
```

逻辑非常明确：

```text
指定 Python
   ↓
调用这个 Python 自己的 pip 模块
   ↓
安装到这个 Python 对应环境
```

这就是为什么工程实践中推荐：

```bash
python -m pip install ...
```

而不是只写：

```bash
pip install ...
```

---

# 9. 完整解析这条命令

我们使用过：

```bash
python3 -m pip install torch==2.11.0 \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

逐段解析。

---

## 9.1 `python3`

```bash
python3
```

选择 Python 3 解释器。

---

## 9.2 `-m pip`

```bash
-m pip
```

告诉 Python：

```text
运行 pip 模块
```

因此：

```bash
python3 -m pip
```

相当于：

```text
使用这个 python3 所属环境里的 pip
```

---

## 9.3 `install`

```bash
install
```

这是 pip 的子命令：

```text
安装包
```

所以：

```bash
python3 -m pip install
```

就是：

```text
使用这个 Python 的 pip 执行安装操作
```

---

## 9.4 `torch==2.11.0`

```bash
torch==2.11.0
```

其中：

```text
torch
```

是软件包名称。

```text
==2.11.0
```

表示：

```text
必须使用 2.11.0
```

注意：

```text
==
```

不是 Python 代码里的“比较”场景，而是 pip 的版本约束语法。

例如：

```bash
python -m pip install torch==2.8.0
```

精确安装 2.8.0。

```bash
python -m pip install "torch>=2.8"
```

安装 2.8 或更高兼容版本。

```bash
python -m pip install "torch<2.11"
```

要求版本小于 2.11。

---

# 10. 反斜杠 `\` 是什么？

命令：

```bash
python3 -m pip install torch==2.11.0 \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

这里：

```text
\
```

是 Bash 中的续行符。

意思：

> 这条命令还没结束，下一行继续。

所以上面的两行等价于：

```bash
python3 -m pip install torch==2.11.0 --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

写成多行，只是为了更容易阅读。

---

## 10.1 一个非常重要的细节

Linux Shell 中：

```bash
\
```

后面最好不要再有空格。

正确：

```bash
command \
  --option
```

不推荐：

```bash
command \   
  --option
```

因为反斜杠本质上是在转义紧接着的换行符。

---

# 11. `--index-url` 是什么意思？

例如：

```bash
--index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

意思：

> 告诉 pip，把这个地址作为主要 Python 包索引源。

默认情况下，pip 通常会访问官方 PyPI。

加入：

```bash
--index-url ...
```

之后，pip 会优先/仅以这个指定索引作为主 index 来查找包。

因此：

```bash
python -m pip install torch==2.8.0 \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

就是：

```text
当前 Python
 ↓
运行 pip
 ↓
安装 torch 2.8.0
 ↓
从 Jetson AI Lab 的 JetPack 6 / CUDA 12.6 仓库找
```

---

# 12. 浏览器里的 `+simple/torch/` 又是什么？

你在浏览器中可能看到类似：

```text
.../jp6/cu126/+simple/torch/
```

里面列着很多：

```text
torch-xxxx.whl
```

这本质上是 Python 包索引中的一个包列表页面。

通常安装时你不需要手工写完整：

```text
.../+simple/torch/
```

只要告诉 pip 仓库根索引地址即可，例如：

```bash
--index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

然后 pip 自己寻找 `torch`。

---

# 13. pip 是怎么自动决定下载哪个 wheel 的？

假设仓库里同时有：

```text
torch-xxx-cp310-cp310-linux_aarch64.whl
torch-xxx-cp311-cp311-linux_aarch64.whl
torch-xxx-cp310-cp310-linux_x86_64.whl
```

pip 会读取当前运行环境，例如：

```text
Python = 3.10
Platform = Linux
Arch = aarch64
```

于是它会尝试选择：

```text
cp310
linux_aarch64
```

而不是：

```text
cp311
```

也不会选择：

```text
linux_x86_64
```

---

# 14. 怎样确认当前机器是不是 aarch64？

执行：

```bash
uname -m
```

Jetson Orin 通常：

```text
aarch64
```

普通 Intel/AMD PC 通常：

```text
x86_64
```

因此：

```text
Miniconda3-latest-Linux-x86_64.sh
```

通常适用于普通 PC。

而 Jetson 应使用：

```text
Miniconda3-latest-Linux-aarch64.sh
```

---

# 15. PyTorch 为什么不是只安装 torch 就够了？

深度学习环境里经常同时出现：

```text
torch
torchvision
torchaudio
```

---

## 15.1 torch

核心 PyTorch 框架。

提供：

```text
Tensor
autograd
nn.Module
CUDA tensor
优化器
神经网络运算
```

---

## 15.2 torchvision

面向计算机视觉。

常见内容：

```text
图像 transform
视觉数据集
部分检测算子
NMS
预训练模型
图像处理工具
```

对于 Ultralytics / YOLO 等视觉项目，torchvision 很常见。

---

## 15.3 torchaudio

面向音频。

如果你的项目完全没有音频，有些情况下它不是必要依赖。

---

# 16. 为什么三个版本不能乱配？

你曾经看到环境里：

```text
torch                   2.8.0
torchaudio              2.10.0
torchvision             0.26.0
```

这应该引起警惕。

因为：

```text
torchvision
torchaudio
```

中有很多组件不是纯 Python，而是经过 C/C++/CUDA 编译得到的二进制扩展。

它们在编译时会针对某个 PyTorch ABI/API。

如果版本跨度过大，容易出现：

```text
undefined symbol
```

或者：

```text
operator torchvision::nms does not exist
```

或者：

```text
ImportError
RuntimeError
```

---

# 17. PyTorch 版本匹配的基本思路

例如某一代官方 PyTorch 组合可能是：

```text
torch        2.8.x
torchvision  0.23.x
torchaudio   2.8.x
```

而另一代可能是：

```text
torch        2.11.x
torchvision  0.26.x
torchaudio   2.11.x
```

关键不是死记某个数字，而是建立这个意识：

> `torch / torchvision / torchaudio` 属于一组需要协同考虑的二进制包。

尤其是在 Jetson 上还要额外考虑：

```text
JetPack
CUDA
Python
aarch64
```

所以不要只看到：

```text
torch 2.11 比 2.8 新
```

就认为：

```text
一定应该升级
```

工程系统最重要的是：

```text
兼容性 > 版本新旧
```

---

# 18. 怎么查看当前 Python 包版本？

```bash
python -m pip list
```

例如：

```text
torch        2.8.0
torchvision  0.23.0
numpy        1.26.4
```

也可以：

```bash
python -m pip show torch
```

查看：

```text
Name
Version
Location
Requires
```

---

# 19. 怎样查看 Jetson 仓库有哪些版本？

可以使用：

```bash
python -m pip index versions torch \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

同理：

```bash
python -m pip index versions torchvision \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

以及：

```bash
python -m pip index versions torchaudio \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

这样比“猜版本”可靠。

---

# 20. 最重要的环境检查命令

## 20.1 Python 版本

```bash
python --version
```

或者：

```bash
python3 --version
```

---

## 20.2 Python 路径

```bash
which python
```

例如：

```text
/home/nvidia/miniconda3/envs/vision/bin/python
```

---

## 20.3 pip 路径

```bash
which pip
```

---

## 20.4 最可靠地确认 Python 可执行文件

```bash
python -c "import sys; print(sys.executable)"
```

例如：

```text
/home/nvidia/miniconda3/envs/vision/bin/python
```

这是非常实用的排错命令。

---

## 20.5 查看 pip 到底属于谁

```bash
python -m pip --version
```

例如可能输出：

```text
pip 25.x from /home/nvidia/miniconda3/envs/vision/lib/python3.10/site-packages/pip
```

这说明：

```text
当前 pip 属于 vision 这个 conda 环境
```

---

# 21. 怎样查看 PyTorch 是否识别 GPU？

安装后执行：

```bash
python -c "import torch; print(torch.__version__)"
```

再看 CUDA：

```bash
python -c "import torch; print(torch.version.cuda)"
```

看 PyTorch 能否使用 CUDA：

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

如果正常，通常：

```text
True
```

再看 GPU：

```bash
python -c "import torch; print(torch.cuda.get_device_name(0))"
```

---

# 22. `torch.cuda.is_available() == False` 意味着什么？

不能简单理解成：

```text
Jetson 没有 GPU
```

它可能表示：

```text
PyTorch 装成 CPU 版
CUDA runtime 不匹配
wheel 不兼容
环境变量问题
动态库找不到
PyTorch 与 JetPack 不匹配
当前运行的不是刚才安装 torch 的 Python
```

所以应该逐层排查。

---

# 23. JetPack、CUDA、PyTorch 到底是什么关系？

可以理解成：

```text
JetPack
 ├── CUDA
 ├── cuDNN
 ├── TensorRT
 ├── Jetson 系统组件
 └── 其他 NVIDIA 库

PyTorch
 └── 运行时要调用 CUDA 等底层能力
```

所以 PyTorch 并不是自己“带来 Jetson GPU”。

它需要和系统中的 NVIDIA 软件栈协同。

---

# 24. Miniconda 是什么？

Miniconda 可以理解为：

```text
一个精简版 Conda 发行环境
```

它主要包含：

```text
Python/基础运行环境
conda
少量必要组件
```

然后你可以自己创建多个隔离环境。

例如：

```text
base
vision
yolo
bisenet
test
```

每个环境可以有：

```text
不同 Python 版本
不同 torch 版本
不同 numpy 版本
不同依赖
```

这对于 Jetson 项目特别重要。

---

# 25. 为什么推荐 Jetson 上使用 Miniconda？

因为工程项目很容易出现：

```text
项目 A 需要 Python 3.10 + torch 2.8
项目 B 需要 Python 3.10 + 另一版 torch
项目 C 需要 numpy 1.x
系统工具可能使用系统 Python
```

如果全部安装到：

```text
/usr/lib/python3
```

时间久了会非常混乱。

Conda 环境能够进行隔离：

```text
系统 Python
    │
    ├── 不动
    │
Miniconda
    ├── env A
    ├── env B
    └── env C
```

---

# 26. Jetson 上安装 Miniconda

先检查 CPU 架构：

```bash
uname -m
```

如果：

```text
aarch64
```

下载 ARM64 版本：

```bash
cd ~

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh
```

然后运行：

```bash
bash Miniconda3-latest-Linux-aarch64.sh
```

按照安装程序提示操作。

---

# 27. Miniconda 非交互安装

也可以：

```bash
bash Miniconda3-latest-Linux-aarch64.sh \
  -b \
  -p "$HOME/miniconda3"
```

这里：

```text
-b
```

表示：

```text
batch mode
```

即：

```text
非交互安装
```

而：

```bash
-p "$HOME/miniconda3"
```

表示安装位置：

```text
$HOME/miniconda3
```

假设用户：

```text
nvidia
```

那么 `$HOME` 通常：

```text
/home/nvidia
```

最终目录：

```text
/home/nvidia/miniconda3
```

---

# 28. `$HOME` 是什么？

Linux 中：

```bash
echo $HOME
```

例如：

```text
/home/nvidia
```

因此：

```bash
$HOME/miniconda3
```

等于：

```text
/home/nvidia/miniconda3
```

这是 Shell 环境变量展开。

---

# 29. 为什么不推荐 `sudo` 安装 Miniconda？

一般情况下不要：

```bash
sudo bash Miniconda3-xxx.sh
```

因为 Miniconda 本来就适合安装在：

```text
用户 HOME 目录
```

这样：

```text
不污染系统目录
不需要 root 权限
不容易和 Ubuntu 系统 Python 冲突
```

推荐：

```text
/home/nvidia/miniconda3
```

而不是：

```text
/usr/local/...
```

---

# 30. 安装后为什么执行 `conda init bash`？

运行：

```bash
conda init bash
```

Conda 会修改 Bash 的启动配置，使：

```text
conda activate
```

等命令能够方便使用。

之后通常：

```bash
source ~/.bashrc
```

重新读取 Bash 配置。

---

# 31. `source ~/.bashrc` 是什么意思？

`~/.bashrc` 是 Bash 的用户配置文件。

`source` 的含义是：

> 在当前 Shell 中重新执行这个配置文件。

所以：

```bash
source ~/.bashrc
```

表示：

```text
不重新打开终端
直接让刚修改的 bash 配置生效
```

---

# 32. Conda 创建环境

例如：

```bash
conda create -n torch-env python=3.10 -y
```

逐项解释：

```text
conda create
```

创建环境。

```text
-n torch-env
```

环境名：

```text
torch-env
```

```text
python=3.10
```

环境中使用 Python 3.10。

```text
-y
```

自动确认 yes。

---

# 33. 激活 Conda 环境

```bash
conda activate torch-env
```

激活以后，Shell 的 PATH 会发生变化。

此时：

```bash
which python
```

应该类似：

```text
/home/nvidia/miniconda3/envs/torch-env/bin/python
```

这说明你现在使用的是：

```text
torch-env 环境里的 Python
```

而不是：

```text
/usr/bin/python
```

---

# 34. Conda 激活的本质是什么？

很多初学者会误以为：

> `conda activate` 是启动一个虚拟机。

不是。

它主要是在当前 Shell 中修改：

```text
PATH
环境变量
Conda 环境相关变量
```

例如原来：

```text
PATH
 ↓
/usr/bin/python
```

激活之后：

```text
PATH
 ↓
/home/nvidia/miniconda3/envs/torch-env/bin/python
 ↓
/usr/bin/python
```

所以 Shell 优先找到 Conda 环境里的 Python。

---

# 35. Conda 环境不是一个新进程

这个概念也很重要。

```bash
conda activate vision
```

并不是：

```text
创建一个新的 Linux 进程空间
```

也不是：

```text
创建 Docker 容器
```

它主要是：

```text
修改当前 Shell 环境
```

让后面运行的程序使用另一套 Python 和库。

---

# 36. Conda 和 pip 是什么关系？

Conda 是：

```text
环境管理器 + 包管理器
```

pip 是：

```text
Python 包管理器
```

一个 Conda 环境里通常仍然有自己的 pip。

例如：

```text
conda env: vision
       │
       ├── python
       └── pip
```

因此：

```bash
conda activate vision
python -m pip install ultralytics
```

非常常见。

---

# 37. Conda 环境里最推荐的 pip 使用方式

激活环境：

```bash
conda activate vision
```

确认：

```bash
which python
```

然后：

```bash
python -m pip install ...
```

这比：

```bash
pip install ...
```

更稳妥。

---

# 38. 推荐的 Jetson PyTorch 环境安装流程

下面是一套比较干净的工作流。

## 第一步：确认 Jetson 架构

```bash
uname -m
```

预期：

```text
aarch64
```

---

## 第二步：安装 Miniconda

```bash
cd ~

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh

bash Miniconda3-latest-Linux-aarch64.sh
```

---

## 第三步：初始化 Conda

```bash
source ~/.bashrc
```

查看：

```bash
conda --version
```

---

## 第四步：创建项目环境

```bash
conda create -n vision python=3.10 -y
```

---

## 第五步：进入项目环境

```bash
conda activate vision
```

---

## 第六步：确认 Python

```bash
which python
python --version
```

例如：

```text
/home/nvidia/miniconda3/envs/vision/bin/python
Python 3.10.x
```

---

## 第七步：确认 pip

```bash
python -m pip --version
```

---

## 第八步：确认 JetPack / CUDA

可根据系统情况使用：

```bash
cat /etc/nv_tegra_release
```

以及：

```bash
nvcc --version
```

注意：

> `nvcc` 是否存在还和 CUDA Toolkit 是否安装、PATH 是否配置有关。

不能只用 `nvcc` 一个命令判断整个 CUDA 驱动栈。

---

## 第九步：查看仓库可用 PyTorch 版本

```bash
python -m pip index versions torch \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

---

## 第十步：选择兼容版本安装

示意：

```bash
python -m pip install torch==某个确认兼容的版本 \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

然后再为同一代匹配：

```text
torchvision
torchaudio
```

不要只追求最新版本。

---

# 39. 安装后完整检查

```bash
python -c "import sys; print('Python:', sys.executable)"
```

```bash
python -c "import torch; print('Torch:', torch.__version__)"
```

```bash
python -c "import torch; print('CUDA version:', torch.version.cuda)"
```

```bash
python -c "import torch; print('CUDA available:', torch.cuda.is_available())"
```

如果 CUDA 可用：

```bash
python -c "import torch; print(torch.cuda.get_device_name(0))"
```

---

# 40. 一条工程师常用的环境诊断命令

可以一次打印很多信息：

```bash
python - <<'PY'
import sys
print("Python executable:", sys.executable)
print("Python version:", sys.version)

try:
    import torch
    print("Torch:", torch.__version__)
    print("Torch CUDA:", torch.version.cuda)
    print("CUDA available:", torch.cuda.is_available())
    if torch.cuda.is_available():
        print("GPU:", torch.cuda.get_device_name(0))
except Exception as e:
    print("Torch error:", repr(e))

try:
    import torchvision
    print("Torchvision:", torchvision.__version__)
except Exception as e:
    print("Torchvision error:", repr(e))
PY
```

非常适合现场排错。

---

# 41. `which python` 和 `python -m pip` 为什么一定要一起看？

例如：

```bash
which python
```

输出：

```text
/home/nvidia/miniconda3/envs/yolo/bin/python
```

然后：

```bash
python -m pip --version
```

输出位置也应该属于：

```text
/home/nvidia/miniconda3/envs/yolo/
```

如果不是，就要警惕环境配置异常。

---

# 42. 怎样查看所有 Conda 环境？

```bash
conda env list
```

或者：

```bash
conda info --envs
```

例如：

```text
base
vision
bisenet
ultralytics
```

前面有 `*` 的通常表示当前环境。

---

# 43. 怎样退出 Conda 环境？

```bash
conda deactivate
```

如果你在：

```text
vision
```

执行后可能退回：

```text
base
```

再执行一次可能回到系统 Shell 环境。

---

# 44. 怎样删除 Conda 环境？

例如：

```bash
conda remove -n vision --all
```

含义：

```text
删除整个 vision 环境
```

这比在一个已经装乱的环境里无限修补，有时更可靠。

---

# 45. 为什么 Jetson 工程中“重建环境”经常比“修环境”更好？

深度学习环境有大量二进制依赖：

```text
torch
torchvision
numpy
opencv
cuda extension
tensorrt
onnx
onnxruntime
ultralytics
```

一旦出现多个代际混装：

```text
A 依赖 B
B 依赖 C
C 又要求不同 ABI
```

很容易越修越乱。

所以工程实践中：

```text
旧环境保留
 ↓
创建新环境
 ↓
逐个验证关键依赖
 ↓
项目验证通过
 ↓
再决定是否删除旧环境
```

通常更安全。

---

# 46. 不推荐直接在系统 Python 中 `sudo pip install`

例如不建议：

```bash
sudo pip install torch
```

原因：

```text
可能覆盖 Ubuntu 系统 Python 包
可能破坏 apt 管理的软件依赖
可能造成 root 与普通用户包混用
后期难以判断包到底安装在哪里
```

优先级通常建议：

```text
项目级 Conda 环境
   >
用户级 Python 环境
   >
系统 Python
```

系统 Python 尽量保持稳定。

---

# 47. apt、pip、conda 三者不要混为一谈

## apt

Ubuntu 系统包管理器。

例如：

```bash
sudo apt install python3-opencv
```

它管理的是：

```text
Linux 系统级软件包
```

---

## pip

Python 包管理器：

```bash
python -m pip install opencv-python
```

管理：

```text
当前 Python 环境里的 Python 包
```

---

## conda

环境 + 包管理：

```bash
conda install numpy
```

也可以管理 Python 之外的一部分底层依赖。

因此：

```text
apt
pip
conda
```

不是同一个层级。

---

# 48. 为什么 Jetson 上尤其容易出现 OpenCV / NumPy 冲突？

因为 JetPack 本身会预装或依赖一些 NVIDIA 定制组件。

例如可能存在：

```text
系统 OpenCV
系统 Python
Jetson Multimedia API
GStreamer
CUDA
```

而你的项目环境里又可能：

```text
pip install opencv-python
pip install numpy
```

于是系统版与 pip 版可能并存。

因此必须养成习惯：

```bash
python -c "import cv2; print(cv2.__file__)"
```

```bash
python -c "import numpy; print(numpy.__file__)"
```

看清当前 Python 实际 import 的是哪一份。

---

# 49. pip 软件源配置怎么检查？

```bash
python -m pip config list
```

如果之前写过旧源，可能会看到：

```text
index-url=...
```

这样可以判断 pip 是否被永久配置到了某个镜像。

---

# 50. 临时指定源 vs 永久指定源

临时：

```bash
python -m pip install torch \
  --index-url https://某个地址
```

只对这条命令生效。

而 pip 配置文件中的：

```text
index-url
```

可能会长期生效。

工程上我更建议：

> 对 Jetson 特殊 wheel，优先在具体安装命令中显式写源。

这样以后复现环境时一眼能看出包来自哪里。

---

# 51. `--index-url` 和 `--extra-index-url` 的区别

`--index-url`：

```text
指定主要索引
```

`--extra-index-url`：

```text
在主索引之外再增加额外索引
```

例如：

```bash
python -m pip install xxx \
  --extra-index-url https://example.com/simple
```

这会让 pip 同时考虑多个来源。

但多个源也会增加：

```text
版本来源混淆
依赖选择不确定性
```

因此 Jetson 二进制环境中应谨慎使用。

---

# 52. 为什么“能 pip install 成功”不代表环境一定正确？

因为成功只说明：

```text
pip 找到了它认为兼容的包并完成安装
```

不意味着：

```text
PyTorch 能正常加载 CUDA
torchvision C++ 扩展兼容
Ultralytics 能正常运行
TensorRT 能正常导出
项目中所有 API 都兼容
```

所以安装后必须测试：

```text
import
CUDA
GPU
关键模型推理
关键 C++/CUDA 算子
```

---

# 53. 一个非常重要的工程原则

不要把：

```text
安装成功
```

等价为：

```text
部署成功
```

完整部署链路应该是：

```text
安装成功
 ↓
import 成功
 ↓
GPU 可用
 ↓
模型加载成功
 ↓
单张推理成功
 ↓
视频/相机推理成功
 ↓
TensorRT / ONNX 等部署链路成功
 ↓
项目长期运行稳定
```

---

# 54. 推荐的环境记录方法

每次环境能稳定运行后：

```bash
python -m pip freeze > requirements.txt
```

同时保存：

```bash
conda env export > environment.yml
```

再记录：

```bash
python --version
```

```bash
uname -m
```

```bash
cat /etc/nv_tegra_release
```

必要时：

```bash
nvcc --version
```

这样以后设备坏了、环境被改乱了，才能复现。

---

# 55. 一个建议的 Jetson 项目环境信息文件

可以在项目中维护：

```text
ENVIRONMENT.md
```

记录：

```text
Hardware:
Jetson Orin NX

Architecture:
aarch64

JetPack:
6.x

CUDA:
12.x

Python:
3.10.x

PyTorch:
x.x.x

Torchvision:
x.x.x

Ultralytics:
x.x.x
```

这比只保留 `requirements.txt` 更有价值。

因为 Jetson 环境不只有 Python 包。

---

# 56. 最常用命令速查表

## 查看 CPU 架构

```bash
uname -m
```

## 查看 Python

```bash
python --version
```

## 查看 Python 路径

```bash
which python
```

## 精确查看 Python 可执行文件

```bash
python -c "import sys; print(sys.executable)"
```

## 查看 pip

```bash
python -m pip --version
```

## 查看已安装包

```bash
python -m pip list
```

## 查看某个包

```bash
python -m pip show torch
```

## 查看 torch

```bash
python -c "import torch; print(torch.__version__)"
```

## 查看 torch 的 CUDA

```bash
python -c "import torch; print(torch.version.cuda)"
```

## 检查 CUDA 可用性

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

## 查看 GPU

```bash
python -c "import torch; print(torch.cuda.get_device_name(0))"
```

## 查看 Conda 环境

```bash
conda env list
```

## 创建环境

```bash
conda create -n vision python=3.10 -y
```

## 激活环境

```bash
conda activate vision
```

## 退出环境

```bash
conda deactivate
```

## 保存 pip 环境

```bash
python -m pip freeze > requirements.txt
```

## 保存 Conda 环境

```bash
conda env export > environment.yml
```

---

# 57. 建议你真正理解的一条主线

以后再看到：

```bash
python3 -m pip install torch==2.8.0 \
  --index-url https://pypi.jetson-ai-lab.io/jp6/cu126
```

脑子里应该自动翻译成：

```text
我要使用 python3
        ↓
让它运行自己的 pip 模块
        ↓
执行 install
        ↓
安装名字叫 torch 的 Python 包
        ↓
版本精确限定为 2.8.0
        ↓
不要单纯从默认 PyPI 找
        ↓
而是从 Jetson AI Lab 的
JetPack 6 / CUDA 12.6 软件索引寻找
        ↓
pip 再根据
Python 版本 + ABI + Linux + aarch64
筛选兼容 wheel
        ↓
把它安装进当前 python3 所属环境
```

如果你真正理解了这条链路，后面绝大多数 Python 环境问题就不再只是“照抄命令”。

---

# 58. 从“使用命令”提升到“工程师排错”

一个初学者遇到：

```text
No module named torch
```

可能会马上：

```bash
pip install torch
```

工程师首先应该问：

```text
1. 当前运行的是哪个 python？
2. 当前 python 的 pip 是哪个？
3. torch 装在哪里？
4. 当前是不是 conda 环境？
5. Python 版本是多少？
6. CPU 架构是什么？
7. torch wheel 是针对哪个平台编译的？
8. JetPack / CUDA 是否匹配？
```

所以第一组命令往往不是安装，而是：

```bash
which python
python --version
python -m pip --version
python -m pip show torch
uname -m
```

这就是：

```text
先建立系统状态
再修改系统
```

也是工程排障和“不断试命令”的根本区别。

---

# 59. 本次知识点最终结构

```text
Linux / Jetson
│
├── CPU 架构
│   └── aarch64
│
├── JetPack
│   ├── CUDA
│   ├── cuDNN
│   └── TensorRT
│
├── Python
│   ├── 系统 Python
│   └── Conda Python
│
├── pip
│   ├── python -m pip
│   ├── install
│   ├── ==version
│   └── --index-url
│
├── Wheel
│   ├── cp310
│   ├── ABI
│   └── linux_aarch64
│
├── PyTorch
│   ├── torch
│   ├── torchvision
│   └── torchaudio
│
├── Miniconda
│   ├── create
│   ├── activate
│   ├── deactivate
│   └── 环境隔离
│
└── 工程排错
    ├── which python
    ├── sys.executable
    ├── python -m pip --version
    ├── pip show
    ├── torch.cuda.is_available()
    └── 版本与 ABI 对齐
```

---

# 60. 最后记住 8 条原则

1. **Jetson 是 ARM64/aarch64，不要随便下载 x86_64 包。**
2. **项目环境优先使用 Conda 隔离，不要轻易污染系统 Python。**
3. **安装包优先写 `python -m pip`，而不是盲目写 `pip`。**
4. **`-m` 的本质是“让指定 Python 运行一个模块”。**
5. **Jetson PyTorch 必须同时考虑 JetPack、CUDA、Python、aarch64 和 wheel。**
6. **torch、torchvision、torchaudio 要看成一个需要版本协同的整体。**
7. **“安装成功”不等于“CUDA/项目运行正确”，安装后必须验证。**
8. **排错先查当前状态，再改环境；不要一报错就不断重装。**

---

## 建议的复习顺序

第一次复习：

```text
第 1～17 节
```

先理解 Python、pip、wheel、PyTorch。

第二次复习：

```text
第 24～37 节
```

理解 Miniconda 和环境隔离。

真正做工程时：

```text
第 38～56 节
```

作为安装和排错手册使用。

