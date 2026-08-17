# sudo vi ~/.bashrc

```bash
sudo gedit ~/.bashrc # bash env
export PATH="/usr/local/cuda-12.6/bin:/usr/src/tensorrt/bin:$PATH"
export LD_LIBRARY_PATH="/usr/local/cuda-12.6/lib64:$LD_LIBRARY_PATH"
export CUDA_HOME="/usr/local/cuda-12.6"
source ~/.bashrc
```

```bash
nvidia-smi
```

# miniconda

https://repo.anaconda.com/miniconda/

```bash
bash Miniconda3-latest-Linux-aarch64.sh   # /home/nvidia/miniconda3 yes
conda create  -n  bisenet python=3.10 -y
conda activate bisenet
```

# env  must first   torch will be install anto

```bash
pip install loguru scikit-learn matplotlib tensorboard ptflops tqdm pandas thop pyyaml
```

pip install PyQt5 ([sip](https://blog.csdn.net/qq_43298381/article/details/151908269?ops_request_misc=%257B%2522request%255Fid%2522%253A%252276cf5e0bf1e98222ab13cb57456c92b2%2522%252C%2522scm%2522%253A%252220140713.130102334.pc%255Fblog.%2522%257D&request_id=76cf5e0bf1e98222ab13cb57456c92b2&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~blog~first_rank_ecpm_v1~rank_v31_ecpm-1-151908269-null-null.nonecase&utm_term=SIP&spm=1018.2226.3001.4450))

```python
import sys
sys.path.append(“/usr/lib/python3/dist-packages”)
```

pip install numpy==1.26.4

pip install pymodbus==2.5.3

# manul  already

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
```

https://pypi.jetson-ai-lab.dev/jp6/cu126

# torch  torchvision

```
pip uninstall torch torchvision numpy
pip install torch-2.7.0-cp310-cp310-linux_aarch64.whl torchvision-0.22.0-cp310-cp310-linux_aarch64.whl numpy==1.23.5 pymodbus==2.5.3
# pip install torch-2.7.0-cp310-cp310-linux_aarch64.whl
# pip install torchvision-0.22.0-cp310-cp310-linux_aarch64.whl
# pip install numpy==1.23.5
```

http://jetson.webredirect.org/jp6/cu126/pycuda/2024.1.2

```
pip install pycuda-2024.1.2-cp310-cp310-linux_aarch64.whl
```

# 容易出的问题

## RuntimeError: operator torchvision::nms does not exist

查看torch版本 容易2.7.0+cpu，主要会出现在前面安装的时候，会自动安装cpu版本的torch.

卸载之后（一定要先卸载），重新安装一遍
