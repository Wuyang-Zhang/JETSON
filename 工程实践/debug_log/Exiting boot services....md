## 关机后自动下载更新 → 不断重启 → 最后黑屏卡在 NVIDIA LOGO;然后黑屏，左上角闪烁下划线（无进一步输出） 

在 JetPack 6.0 (L4T 36.4) 上其实已经有不少用户遇到过

屏幕停在 **“NVIDIA LOGO + Jetson System Firmware”** 界面，提示

```bash
PT: Booting Linux Kernel...
PT: Using DTB from configuration table
PT: Loaded initrd from LINUX_EFI_INITRD_MEDIA_GUID device path
PT: Exiting boot services...
```

这说明：

> 系统已经完成了 **bootloader 阶段（UEFI 已退出）**，开始加载 Linux 内核。
>  但之后 **内核没有正常启动到用户空间**（没进入 login shell 或 GUI）

系统在「内核启动 → init 阶段」卡死了

<img src="image/Exiting boot services.../e8671d5d75b2b90b11eb3da4ea0eb519.jpg" alt="e8671d5d75b2b90b11eb3da4ea0eb519" style="zoom:25%;" />

这一阶段表示：

Bootloader（UEFI）→ Linux 内核传递控制权 时，内核启动**未能找到根文件系统或 init 进程**

### 问题可能来源：

1. **文件系统损坏（根分区坏）**
   - Jetson 常见于突然断电、SD卡/SSD拔插后。
   - 内核读不到 `/sbin/init` 或 `/lib/systemd/systemd` 时就会卡在这里。
2. **升级 / 修改后内核镜像错误**
   - JetPack 更新后未正确生成新的 kernel image 或 device tree；
   - 或者启动项指向错误的 `rootfs`。
3. **电源不足 / 电源瞬断**
   - Jetson Orin NX 对供电敏感（≥ 12V/5A），低电压时也可能假死

这种卡在 “Exiting boot services” 的情况**无法通过命令修复**

| 现象                                              | 原因推测                   | 建议               |
| ------------------------------------------------- | -------------------------- | ------------------ |
| 卡在 NVIDIA logo，显示 “Exiting boot services...” | 内核无法加载 rootfs / init | 刷机               |
| 之前能用，最近突然出现                            | 文件系统损坏 / 意外断电    | 刷机或重构 rootfs  |
| 曾手动升级 kernel 或 JetPack                      | 启动项损坏                 | 刷机并重建启动配置 |

### 问题本质

JetPack 6.0 默认启用了 **Ubuntu 22.04 的 unattended-upgrade**（自动安全更新），它会在关机或空闲时自动执行：注意：JetPack 6.0 默认的自动更新逻辑有三层，JetPack 6（基于 Ubuntu 22.04 L4T R36.x）系统中，默认启用的自动更新机制**不完全依赖 `unattended-upgrades` 包**。 即使卸载了它，系统仍可能在后台“自我更新”；具体可以参考[here](https://blog.csdn.net/qq_43298381/article/details/153793993?sharetype=blogdetail&sharerId=153793993&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118);  [解决](https://blog.csdn.net/qq_43298381/article/details/153794310?sharetype=blogdetail&sharerId=153794310&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118)这个问题；

```bash
apt upgrade
```


其中可能自动更新以下关键包：

- nvidia-l4t-*（内核、引导项、驱动）
- initramfs、grub-efi
- systemd 或 udev

一旦版本号与 bootloader 固化配置（UEFI + DTB + kernel + rootfs） 不匹配，Jetson Orin NX 就会出现

```makefile
PT: Exiting boot services...
```

随后循环重启或黑屏。

这不是硬件坏，也不是供电问题，而是 系统自更新导致引导分区和 rootfs 不一致。