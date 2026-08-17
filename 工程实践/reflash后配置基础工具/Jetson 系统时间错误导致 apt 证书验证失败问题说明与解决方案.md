Jetson 系统时间错误导致 apt 证书验证失败问题说明与解决方案

*(Jetson 开发调试指南)*

# 一、问题现象

在 Jetson 设备上运行：

```bash
sudo apt update
```

终端出现如下报错：

```
certificate verification failed: The certificate is NOT trusted.
The certificate chain uses not yet valid certificate.
Could not handshake: Error in the certificate verification.
```

同时还会出现：

```
Release file ... is not valid yet (invalid for another XXXXX days)
```

例如：

```
Release file for http://ports.ubuntu.com/... is not valid yet
(invalid for another 19033d 11h 33min)
```

------

# 二、问题原因

该问题 **通常不是网络问题，而是系统时间错误导致的 HTTPS 证书验证失败**。

HTTPS 证书验证需要依赖系统时间进行判断：

```
当前时间 ∈ 证书有效期
```

如果系统时间错误，例如：

```
1970
2000
2015
```

则系统会认为：

```
证书还未生效
```

因此会出现：

```
certificate verification failed
```

------

# 三、为什么 Jetson 经常出现这个问题

Jetson 开发板通常：

```
没有 RTC 电池
```

因此在以下情况下：

```
断电
重新刷机
系统初始化
```

系统时间会被重置为：

```
1970-01-01
```

这就导致：

```
APT HTTPS 证书验证失败
```

------

# 四、如何确认系统时间是否错误

运行：

```bash
date
```

例如正确输出：

```
Sun Mar 16 11:25:32 CST 2026
```

如果输出类似：

```
Thu Jan 1 00:00:00 1970
```

说明：

```
系统时间错误
```

------

# 五、解决方案

## 方案一（推荐）：启用自动网络时间同步

运行：

```bash
sudo timedatectl set-ntp true
```

然后检查：

```bash
timedatectl
```

如果看到：

```
NTP service: active
System clock synchronized: yes
```

说明同步成功。

再次查看时间：

```bash
date
```

------

## 方案二：手动设置时间

如果 NTP 同步失败，可以手动设置时间。

例如当前时间为：

```
2026-03-16 11:30
```

运行：

```bash
sudo date -s "2026-03-16 11:30:00"
```

再次执行：

```bash
sudo apt update
```

问题通常即可解决。

------

# 六、安装相机调试工具

修复时间问题后，可以安装 Jetson 相机调试工具：

```bash
sudo apt install v4l-utils
```

安装后即可使用：

```
v4l2-ctl
```

------

# 七、Jetson 开发最重要的 5 条调试命令

在 **相机开发 / TensorRT部署 / AI推理** 中，以下命令是最常用的。

------

# 1 查看相机设备

```bash
v4l2-ctl --list-devices
```

输出示例：

```
NVIDIA Tegra Video Input Device (platform:tegra-capture-vi):
    /dev/video0
```

说明：

```
CSI camera
通过 V4L2 driver
```

如果看到：

```
uvcvideo
```

说明：

```
USB camera
```

------

# 2 查看相机支持的分辨率

```bash
v4l2-ctl --list-formats-ext -d /dev/video0
```

示例输出：

```
Pixel Format: 'YUYV'
Size: 1920x1080
Size: 1280x720
```

用途：

```
确认 camera 支持的分辨率和格式
```

------

# 3 查看相机驱动信息

```bash
v4l2-ctl --all -d /dev/video0
```

关键字段：

```
Driver name : tegra-video
Card type   : NVIDIA Tegra Video Input
```

说明 pipeline：

```
Sensor
↓
CSI
↓
VI
↓
V4L2
```

------

# 4 查看 Jetson 相机 pipeline

```bash
media-ctl -p
```

这个命令可以看到完整的相机 pipeline：

```
sensor
↓
CSI
↓
VI
↓
driver
```

例如：

```
entity 1: imx219
entity 2: nvcsi
entity 3: vi-output
```

这是 Jetson 相机开发中非常重要的调试工具。

------

# 5 测试 GStreamer 相机 pipeline

### 测试 V4L2 相机

```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! xvimagesink
```

如果能显示画面：

```
camera OK
```

------

### 测试 Argus 相机

```bash
gst-launch-1.0 nvarguscamerasrc ! xvimagesink
```

如果报错：

```
No cameras available
```

说明：

```
相机不支持 Argus
```

通常是：

```
CSI + V4L2
```

------

# 八、Jetson 相机架构理解

Jetson 相机 pipeline 实际结构：

```
Camera Sensor
     ↓
MIPI CSI
     ↓
CSI controller
     ↓
VI (Video Input)
     ↓
Driver
```

Driver 可能是：

```
Argus
V4L2
```

------

# 九、Argus 与 V4L2 区别

| 特性          | Argus            | V4L2       |
| ------------- | ---------------- | ---------- |
| 驱动          | NVIDIA专用       | Linux标准  |
| 接口          | nvarguscamerasrc | /dev/video |
| 是否使用 ISP  | 是               | 否         |
| GPU zero-copy | 是               | 否         |
| 延迟          | 低               | 高         |

------

# 十、Jetson inference 使用相机

如果使用 Argus：

```python
input = videoSource("csi://0")
```

如果使用 V4L2：

```python
input = videoSource("/dev/video0")
```

`videoSource` 会自动构建 GStreamer pipeline。

------

# 十一、Jetson 开发建议

开发过程中建议熟悉以下工具：

```
v4l2-ctl
media-ctl
gst-launch
nvgstcapture
tegrastats
```

这些工具可以帮助快速定位：

```
相机问题
GPU问题
TensorRT性能
pipeline问题
```

------

# 十二、总结

Jetson 开发中遇到：

```
certificate verification failed
Release file is not valid yet
```

优先检查：

```
date
```

因为：

```
Jetson 默认没有 RTC
系统时间容易错误
```

修复时间后：

```
apt update
```

即可恢复正常。

------

