# Jetson 学习与工程实践笔记

本仓库用于整理 NVIDIA Jetson 平台的学习资料、系统知识和实际项目中的配置与排障记录，内容主要围绕 Jetson Orin NX、JetPack 6.x 和 Ubuntu 22.04。

## 内容导航

### [工程实践](./工程实践/)

记录 Jetson 在安装、配置、部署和故障排查过程中的实际问题与解决方案，包括：

- JetPack 刷机及刷机后的环境配置
- 网络、相机、TensorRT 和 jtop 使用记录
- 串口日志、启动异常与硬件问题排查
- 自动更新控制、数据备份和多线程问题
- 常用工具及项目环境配置

详细内容可查看[工程实践说明](./工程实践/readme.md)。

### [系统学习](./系统学习/)

按知识领域整理 Jetson 与 Linux 的系统化学习资料，包括：

- Linux 启动流程、CPU、内核与驱动
- USB、串口、CAN、V4L2、GStreamer 和 MMIO
- 线程、进程、Python GIL 与系统日志
- 网络管理、Modbus TCP、UDP/P2P 和远程连接
- Jetson 与 STM32 等平台的架构对比

详细内容可查看[系统学习导航](./系统学习/README.md)。

## 使用说明

- Markdown 文件可直接在 GitHub 中阅读。
- Word 和 PDF 文档适合下载后查看。
- 工程命令与配置可能依赖具体的 JetPack、L4T、载板和硬件版本，使用前请确认运行环境。
- 涉及刷机、分区、系统服务和自动更新的操作，建议先备份重要数据。

## 主要环境

- NVIDIA Jetson Orin NX
- JetPack 6.x / L4T 36.x
- Ubuntu 22.04

本仓库会随学习和项目实践持续补充。
