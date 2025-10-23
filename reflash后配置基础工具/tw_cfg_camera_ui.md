## 1  error while loading shared libraries: libdouble-conversion.so.3:

```bash
nvidia@tegra-ubuntu:~$ sudo tw_cfg_camera_ui
[sudo] password for nvidia: 
tw_cfg_camera_ui: error while loading shared libraries: libdouble-conversion.so.3: cannot open shared object file: No such file or directory
```

说明系统在运行 `tw_cfg_camera_ui` 时找不到 `libdouble-conversion.so.3` 这个共享库文件。

安装缺失的库

```bash
sudo apt update
sudo apt install libdouble-conversion3
```

结果

```bash
nvidia@tegra-ubuntu:~$ sudo apt install libdouble-conversion3
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  libdouble-conversion3
0 upgraded, 1 newly installed, 0 to remove and 363 not upgraded.
Need to get 37.0 kB of archives.
After this operation, 99.3 kB of additional disk space will be used.
Get:1 http://ports.ubuntu.com/ubuntu-ports jammy/universe arm64 libdouble-conversion3 arm64 3.1.7-4 [37.0 kB]
Fetched 37.0 kB in 1s (33.3 kB/s)               
debconf: delaying package configuration, since apt-utils is not installed
Selecting previously unselected package libdouble-conversion3:arm64.
(Reading database ... 196313 files and directories currently installed.)
Preparing to unpack .../libdouble-conversion3_3.1.7-4_arm64.deb ...
Unpacking libdouble-conversion3:arm64 (3.1.7-4) ...
Setting up libdouble-conversion3:arm64 (3.1.7-4) ...
Processing triggers for libc-bin (2.35-0ubuntu3.8) ...
/sbin/ldconfig.real: /lib/aarch64-linux-gnu/libmd4c.so.0 is not a symbolic link

/sbin/ldconfig.real: /lib/aarch64-linux-gnu/libQt5Core.so.5 is not a symbolic li
nk

/sbin/ldconfig.real: /lib/aarch64-linux-gnu/libQt5XcbQpa.so.5 is not a symbolic 
link

/sbin/ldconfig.real: /lib/aarch64-linux-gnu/libQt5Gui.so.5 is not a symbolic lin
k

/sbin/ldconfig.real: /lib/aarch64-linux-gnu/libQt5Widgets.so.5 is not a symbolic
 link

/sbin/ldconfig.real: /lib/aarch64-linux-gnu/libQt5DBus.so.5 is not a symbolic li
nk
```

安装完成后再次运行

```bash
sudo tw_cfg_camera_ui
```

