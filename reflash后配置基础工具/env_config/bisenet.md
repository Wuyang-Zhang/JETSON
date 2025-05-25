# sudo vi ~/.bashrc

```
sudo gedit ~/.bashrc # bash env
export PATH="/usr/local/cuda-12.6/bin:/usr/src/tensorrt/bin:$PATH"
export LD_LIBRARY_PATH="/usr/local/cuda-12.6/lib64:$LD_LIBRARY_PATH"
export CUDA_HOME="/usr/local/cuda-12.6"
source ~/.bashrc
```

```
nvidia-smi
```

# miniconda

https://repo.anaconda.com/miniconda/

```
bash Miniconda3-latest-Linux-aarch64.sh   # /home/nvidia/miniconda3 yes
conda create  -n  bisenet python=3.10 -y
conda activate bisenet
```

# env  must first   torch will be install anto

```
pip install loguru scikit-learn matplotlib tensorboard ptflops tqdm pandas thop pyyaml
```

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
