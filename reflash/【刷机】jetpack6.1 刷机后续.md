> 本文由 [简悦 SimpRead](http://ksria.com/simpread/) 转码， 原文地址 [blog.csdn.net](https://blog.csdn.net/qq_43298381/article/details/144139219?spm=1001.2014.3001.5502)

*   [一级目录](#_1)
*   *   [二级目录](#_2)
    *   *   [三级目录](#_3)
    *   [安装 jtop](#jtop_5)
    *   [安装 jtop](#jtop_10)
    *   [安装浏览器](#_26)
    *   [miniconda 安装](#miniconda__40)
    *   [创建 conda 环境](#conda__62)
    *   [添加 cuda 环境变量](#cuda_74)
    *   [torch install](#torch_install_99)
    *   [torchvision 安装](#torchvision___201)
    *   [opencv](#opencv_211)
    *   [cameral](#cameral_222)
    *   [env config](#env_config_244)
    *   [pinyin](#pinyin_282)
    *   [tensorrt](#tensorrt_293)
    *   *   [下载 tar 文件包](#tar_294)
        *   [添加环境变量](#_300)
        *   [安装](#_316)
    *   [vscode 安装](#vscode__322)

### 安装 jtop

[Jetson Orin/Xavier 上轻松安装 jtop，让你的 GPU 使用情况一目了然](https://developer.baidu.com/article/details/3255976)

[如何修复 Linux 中的 systemctl 命令未找到错误](https://cn.linux-console.net/?p=13854)

### 安装 jtop

参考 [Jetson Orin/Xavier 上轻松安装 jtop，让你的 GPU 使用情况一目了然](https://developer.baidu.com/article/details/3255976)

```
sudo apt update
sudo apt install python3
sudo apt install python3-pip
sudo pip3 install jetson-stats
# sudo systemctl restart jtop.service # 可不用重启

```

结果以及查看：

```
WARNING: Running pip as the 'root' user can result in broken permissions and conflicting behaviour with the system package manager. It is recommended to use a virtual environment instead: https://pip.pypa.io/warnings/venv
nvidia@tegra-ubuntu:/usr/local$ sudo jtop

```

出现警告没关系，直接用`sudo jtop`就行

### 安装浏览器

浏览器不是系统自带的，需要自己安装，尤其是 jetpack6.1 以上的系统；  
（不知道这个行不行，随便安装的）  
注意：需要能上网的网，公网没有认证的话不视为联网，会报错 error 或者出警告 w, 连上网就好了。

```
sudo add-apt-repository ppa:mozillateam/ppa  # 添加源
sudo apt update  # 更新
sudo apt install firefox

```

安装了游览器之后，才可以进行私网的认证，认证窗口才会弹出来。  
但是默认使用的游览器可能不安全，只需要复制链接到安全的游览器就好了。比如我不知道默认打开的是什么，会闪退，但是将链接复制到 firefox 再打开就不会再闪退了。  
登陆上之后就可以正常下载东西了。
note:
	After install it, just login in,everything was saved on top of the bar which is in bookmarks.

### miniconda 安装

[https://repo.anaconda.com/miniconda/](https://repo.anaconda.com/miniconda/)  
![](https://i-blog.csdnimg.cn/direct/4b076fae144747c6a3321af725055ab3.png)  
下载自己版本的

```
bash Miniconda3-py38_22.11.1-1-Linux-aarch64.sh

```

成功

```
==> For changes to take effect, close and re-open your current shell. <==

If you'd prefer that conda's base environment not be activated on startup, 
   set the auto_activate_base parameter to false: 
yes
conda config --set auto_activate_base false

Thank you for installing Miniconda3!


```
Miniconda3 will now be installed into this location:
/home/nvidia/miniconda3
yes
### 创建 conda 环境

python310

```
conda create  -n  bisenetv1 python=3.10
conda activate bisenetv1

```

### 添加 cuda 环境变量

为了后面安装 package 的时候可以用到

```
sudo vi ~/.bashrc

```

```
export PATH="/usr/local/cuda-12.6/bin:/usr/src/tensorrt/bin:$PATH"
export LD_LIBRARY_PATH="/usr/local/cuda-12.6/lib64:$LD_LIBRARY_PATH"
export CUDA_HOME="/usr/local/cuda-12.6"

```

```
source ~/.bashrc

```

```
nvidia-smi

```

如果遇到在 usrlocal 中找不到的，在 jetpack6.1 可以自己安装 CUDA

https://developer.nvidia.com/cuda-toolkit

### torch install

[https://forums.developer.nvidia.com/t/torch-2-5-0-module-torch-distributed-has-no-attribute-init-process-group-in-jetpack-6-1/310692](https://forums.developer.nvidia.com/t/torch-2-5-0-module-torch-distributed-has-no-attribute-init-process-group-in-jetpack-6-1/310692)  
这个回答给出了新的方案

还是要多逛论坛，还是要多问

上面提到的 link 中的网站是：[http://jetson.webredirect.org/](http://jetson.webredirect.org/)  
jetpack6.1 ：[http://jetson.webredirect.org/jp6/cu126](http://jetson.webredirect.org/jp6/cu126)  
下载对应版本  
但是这里面 pypi 会不断更新，torch 和 torchvison 的版本的更新速度不一致，导致在这上面找到的最新版本并不匹配。比如上下两张图，是不同时间段的更新，torch2.5 版本和 torchvision0.20.0 版本我用的时候是匹配的。但是我使用 torch2.6.0rc1 和 torchvision0.20.0 就是不匹配的。需要看好版本匹配程度。  
jp6/cu126 index  
[simple index](https://pypi.jetson-ai-lab.dev/jp6/cu126/+simple/)

```
pip install torch-2.5.0-cp310-cp310-linux_aarch64.whl

```

安装时候验证:

```
(bisenetv1) nvidia@tegra-ubuntu:~/Downloads$ python
Python 3.10.15 (main, Oct  3 2024, 07:21:53) [GCC 11.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import torch
/home/nvidia/miniconda38/envs/bisenetv1/lib/python3.10/site-packages/torch/_subclasses/functional_tensor.py:295: UserWarning: Failed to initialize NumPy: No module named 'numpy' (Triggered internally at /opt/pytorch/torch/csrc/utils/tensor_numpy.cpp:84.)
  cpu = _conversion_method_template(device=torch.device("cpu"))
>>> 

```

or

```
nvidia@tegra-ubuntu ~/Downloads> python                                        (bisenetv1) 
Python 3.10.16 (main, Dec 11 2024, 16:18:56) [GCC 11.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import torch 
>>> print(f"CUDA Available: {torch.cuda.is_available()}")
CUDA Available: True
>>> print(torch.__version__)
2.6.0-rc1
 

```

这个默认安装最新的 其实可能版本不兼容

```
pip install numpy

```

```
 import torch
error
A module that was compiled using NumPy 1.x cannot be run in
NumPy 2.1.3 as it may crash. To support both 1.x and 2.x
versions of NumPy, modules must be compiled with NumPy 2.0.
Some module may need to rebuild instead e.g. with 'pybind11>=2.12'.

If you are a user of the module, the easiest solution will be to
downgrade to 'numpy<2' or try to upgrade the affected module.
We expect that some modules will need time to support NumPy 2.

```

numpy2.0 是新发布的，与不同的 python，torch 版本之间的兼容性还不稳定  
[Numpy 兼容报错：A module that was compiled using NumPy 1.x cannot be run inNumPy 2.0.0 as it may crash](https://blog.csdn.net/m0_46330177/article/details/140501823)

```
pip install numpy==1.22.4

```

### torchvision 安装

[https://forums.developer.nvidia.com/t/jetpack6-1-install-torchvision/310007/6](https://forums.developer.nvidia.com/t/jetpack6-1-install-torchvision/310007/6)  
![](https://i-blog.csdnimg.cn/direct/bebce9e48d184fda944a66b9085a0b1e.png)

**jp6/cu126 index** :[http://jetson.webredirect.org/jp6/cu126](http://jetson.webredirect.org/jp6/cu126)

```
pip install torchvision-0.20.0-cp310-cp310-linux_aarch64.whl

```

### opencv

```
(bisenetv1) nvidia@tegra-ubuntu:~/Downloads$ /usr/bin/python
Python 3.10.12 (main, Jul 29 2024, 16:56:48) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import cv2
>>> print(cv2.__file__)
/usr/lib/python3.10/dist-packages/cv2/__init__.py

```

### camera

numpy使用1.23.5

使用相机进行捕获的时候，注意使用的opencv要支持gstreamer,将运行环境中的opencv删除掉；

进行配置：

```
sudo tw_cfg_camera_ui
```

运行结果

```
(base) nvidia@tegra-ubuntu:~$ sudo tw_cfg_camera_ui
QStandardPaths: XDG_RUNTIME_DIR not set, defaulting to '/tmp/runtime-root'
QMetaObject::connectSlotsByName: No matching signal for on_exe_cfg_clicked()
```

打开相机 判断哪个相机连接：

```
sudo tw_camera_cfg bring
sudo tw_camera_cfg 
```

只能默认 1920 *1080，其他分辨率会报错

### env config

```
# PyTorch 1.7.1 and its dependencies do not support Python 3.10.
# python 3.8 is fine
#  cuda 11.0  windows 
# https://pytorch.org/get-started/previous-versions/
conda install pytorch==1.7.1 torchvision==0.8.2 torchaudio==0.7.2 cudatoolkit=11.0 -c pytorch
```

***

```
pip install opencv-python
pip install  loguru
pip install scikit-learn
pip install matplotlib
pip install tensorboard
pip install ptflops
pip install tqdm
pip install pandas
pip install thop
# http://jetson.webredirect.org/jp6/cu126/pycuda/2024.1.2
pip install pycuda-2024.1.2-cp310-cp310-linux_aarch64.whl

```

```
ImportError: Matplotlib requires numpy>=1.23; you have 1.22.4

```

```
# pip install numpy==1.23
pip install numpy==1.23.5

```

```
ERROR: pip's dependency resolver does not currently take into account all the packages that are installed. This behaviour is the source of the following dependency conflicts.
scipy 1.14.1 requires numpy<2.3,>=1.23.5, but you have numpy 1.23.0 which is incompatible.

```

```
pip install numpy==1.23.5

```

home/nvidia/miniconda/envs/bisenetv1/bin/…/lib/libstdc++.so.6: version `GLIBCXX_3.4.30’ not found (required by /lib/libopencv_objdetect.so.408)

[lib/libstdc++.so.6: version `GLIBCXX_3.4.30‘ not found](https://blog.csdn.net/qq_43298381/article/details/145518773?sharetype=blogdetail&sharerId=145518773&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118)

### pinyin

[Jetson Nano 入坑之路 ---- （4）配置拼音输入法](https://blog.csdn.net/qq_25662827/article/details/119378577)

```
sudo apt-get install ibus-pinyin

```

```
ibus-setup

```

将 pinyin 输入法添加进来，如果在 Add 中没有找到，重启系统就可以看到了

### tensorrt

#### 下载 tar 文件包

[https://developer.nvidia.com/tensorrt/download](https://developer.nvidia.com/tensorrt/download)

```
tar xzvf TensorRT-10.5.0.18.l4t.aarch64-gnu.cuda-12.6.tar.gz

```

#### 添加环境变量

```
sudo vi ~/.bashrc 

```

```
export PATH="/home/nvidia/tensorrt/TensorRT-10.5.0.18/bin:/usr/local/cuda-12.6/bin:/usr/src/tensorrt/bin:$PATH"

export LD_LIBRARY_PATH="/home/nvidia/tensorrt/TensorRT-10.5.0.18/lib:/usr/local/cuda-12.6/lib64:$LD_LIBRARY_PATH"

export CUDA_HOME="/usr/local/cuda-12.6"

```

```
source ~/.bashrc

```

#### 安装

另开一个终端

```
conda activate bisenetv1 
pip install  tensorrt-10.5.0-cp310-none-linux_aarch64.whl

```

### vscode 安装

[https://code.visualstudio.com/download#](https://code.visualstudio.com/download#)

```
sudo dpkg -i code_1.95.3-1731512059_arm64.deb

```
