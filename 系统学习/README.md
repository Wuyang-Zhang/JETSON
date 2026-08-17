# Jetson 系统学习

本目录用于系统整理 Jetson、Linux、嵌入式平台及常用外设的基础知识。资料按主题分类，既包含概念说明，也包含命令示例和工程排障方法。

## 基础与系统启动

- [Jetson Linux 启动过程与开机故障排查](./Jetson_Linux启动过程与开机故障排查.md)
- [Jetson Orin NX `/proc/cpuinfo` 完整解读](./Jetson%20Orin%20NX%20_proc_cpuinfo%20完整解读.docx)
- [Jetson Orin NX CPU 信息](./Jetson_Orin_NX_cpuinfo.docx)
- [Jetson Ubuntu `lsmod` 内核驱动清单解读](./Jetson%20Ubuntu%20lsmod%20内核驱动清单逐项解读.docx)
- [Jetson Ubuntu 终端命令](./Jetson‑Ubuntu终端命令.docx)
- [安装脚本 Bash 调试日志](./bash%20-x%20install_jetson_service.sh.txt)

## [外设](./外设/)

- [Linux、Jetson、Camera、V4L2、GStreamer 与 CSI 学习笔记](./外设/Linux_Jetson_Camera_Handle_V4L2_GStreamer_CSI_完整学习笔记.md)
- [V4L2 Jetson Linux 工程师实用手册](./外设/V4L2_Jetson_Linux_工程师实用手册.docx)
- [Linux USB 与串口命令参考手册](./外设/Linux%20USB与串口命令参考手册.docx)
- [Jetson CAN 总线协议与参数检查](./外设/Jetson%20CAN总线协议与参数检查完整方法.docx)
- [MMIO 内存映射 I/O 核心知识点](./外设/MMIO内存映射I_O%20核心知识点总结.docx)
- [T928G 相机配置报错问题解析](./外设/T928G相机配置报错问题解析文档.docx)

## [线程与进程](./线程进程/)

- [Python Gateway、Modbus、线程、进程与 GIL](./线程进程/Python_Gateway_Modbus_Thread_Process_GIL.md)
- [Python 与 C 语言线程对比及 Jetson 实操](./线程进程/Python与C语言线程对比及Jetson%20Orin-NX平台实操指南.docx)
- [超线程、Socket、Core 与 Thread](./线程进程/超线程Socket%20core%20thread.docx)

## [网络通信](./网络通信/)

- [Jetson 网络、SSH、VS Code 与 OpenCV 工程实战](./网络通信/Jetson_Orin_NX_网络_SSH_VSCode_OpenCV_工程实战总结.md)
- [Modbus TCP 地址与 Client、Server、Datastore](./网络通信/Modbus_TCP_地址与Client_Server_Datastore_系统复习笔记.md)
- [Ubuntu Linux 网络管理与排障](./网络通信/Ubuntu_Linux网络管理与排障详解.docx)
- [NAT 分类、P2P 及 TCP/UDP 打洞](./网络通信/Markdown文档‑NAT四种分类、P2P打通难易、TCP‑UDP打洞差异.docx)
- [UDP 打洞（P2P 打洞）](./网络通信/UDP打洞（P2P打洞）.docx)

## 其他专题

- [systemd、journald 与 socket 日志分析](./日志分析/Jetson_Linux_systemd_journald_socket_系统化复习笔记.md)
- [Jetson Python、pip、PyTorch 与 Miniconda](./工程实践/Jetson_Python_Pip_PyTorch_Miniconda_系统学习笔记.md)
- [禁止 Jetson Linux 自动更新](./自动更新/Jetson%20Linux%20Shell%20脚本禁止自动更新.docx)
- [Jetson 远程命令行教程](./远程连接/Jetson远程命令行完整教程.docx)

## [同架构对比](./同架构对比/)

- [STM32 与 Jetson 对比](./同架构对比/stm32vsjetson.md)
- [STM32、ARM、USB、CMSIS-DAP、串口驱动与烧录](./同架构对比/STM32_ARM_USB_CMSIS-DAP_串口_驱动与烧录完整学习笔记.md)

## 建议学习顺序

1. 先了解 Jetson 硬件、CPU 信息和 Linux 启动过程。
2. 学习常用终端命令、内核模块、systemd 和日志分析。
3. 根据项目需求学习 USB、串口、CAN、Camera 或其他外设。
4. 学习线程、进程、网络通信和远程开发。
5. 结合仓库中的工程实践记录进行实际配置和故障排查。

> 文档中的命令可能受到 JetPack、L4T、内核、载板和外设型号影响，执行前请结合实际环境确认。
