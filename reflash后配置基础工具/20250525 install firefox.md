## 正常步骤

```
sudo add-apt-repository ppa:mozillateam/ppa  # 添加源
sudo apt update  # 更新
sudo apt install firefox
```

## 问题

### 1 Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process

[解决：Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process-CSDN博客](https://blog.csdn.net/Small_Yogurt/article/details/142488708)；

by process 后面的数字 4056477，就是进程号

```
kill -9 4056477 
```



### 2 E:Sub-process /usr/bin/dpkg returned an error code(1)

![6988b8c82d0ec302f03e7fca1be95f0](image/20250525 install firefox/6988b8c82d0ec302f03e7fca1be95f0.jpg)

```
Setup snap "firefox"(6188)security profiles for auto-connectionsoad udev rules:exit status 1(cannot reludev output:Failed to wait for daemon to reply: connection timed out
dpkg: error processing archive /var/cache/apt/archives/firefox 1%3a1snap1-0ubuntu2 arm64.deb(--unpack):new firefox package pre-installation script subprocess returned error exit status 1Errors were encountered while processing:/var/cache/apt/archives/firefox 1%3a1snap1-0ubuntu2 arm64.deb
E:Sub-process /usr/bin/dpkg returned an error code(1)
```



sudo apt autoremove

![0e2f8dfef536e4a5253db20d536230b](image/20250525 install firefox/0e2f8dfef536e4a5253db20d536230b.jpg)

文字解释

```
1LXO0 DCOMMOIUse 'sudo apt autoremove'to remove them.The following NEW packages will be installed:firefox
0 upgraded, 1 newly installed, o to remove and 357 not upgradedNeed to get 0 B/72.3 kB of archives.After this operation, 261 kB of additional disk space will be used.debconf: delaying package configuration, since apt-utils is not installedSelecting previously unselected package firefox.(Reading database ... 198697 files and directories currently installed.)Preparing to unpack .../firefox 1%3a1snap1-0ubuntu2 arm64.deb ..Installing the firefox snapChecking connectivity with the snap storeInstalling the firefox snap二三>
Setup snap "firefox"(6188)security profiles for auto-connections
```

### 解决方案

restart

#### 可能原因

可能是网不好的原因总是连接失败，

导致再失败后再一次连接的是否容易导致进程之间出问题；



### 3 info waiting for automatic snapd restart

不要慌张，等一会儿；

```bash
nvidia@tegra-ubuntu:~$ sudo apt install firefox
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  firefox
0 upgraded, 1 newly installed, 0 to remove and 369 not upgraded.
Need to get 0 B/72.3 kB of archives.
After this operation, 261 kB of additional disk space will be used.
debconf: delaying package configuration, since apt-utils is not installed
(Reading database ... 195436 files and directories currently installed.)
Preparing to unpack .../firefox_1%3a1snap1-0ubuntu2_arm64.deb ...
=&gt; Installing the firefox snap
==&gt; Checking connectivity with the snap store
===&gt; Unable to contact the store
==&gt; Installing the firefox snap
2025-06-17T15:27:22Z INFO Waiting for automatic snapd restart...
firefox 139.0.4-1 from Mozilla✓ installed
=&gt; Snap installation complete
Unpacking firefox (1:1snap1-0ubuntu2) ...
Setting up firefox (1:1snap1-0ubuntu2) ...
update-alternatives: using /usr/bin/firefox to provide /usr/bin/gnome-www-browse
r (gnome-www-browser) in auto mode
update-alternatives: using /usr/bin/firefox to provide /usr/bin/x-www-browser (x
-www-browser) in auto mode
Processing triggers for mailcap (3.70+nmu1ubuntu1) ...
Processing triggers for desktop-file-utils (0.26-1ubuntu3) ...
Processing triggers for hicolor-icon-theme (0.17-2) ...
Processing triggers for gnome-menus (3.36.0-1ubuntu3) ...
W: Operation was interrupted before it could finish
```

### 4 error: snap "firefox" has "install-snap" change in progress

这个错误提示：

```
error: snap "firefox" has "install-snap" change in progress
```

说明当前系统中 `snap` 正在对 `firefox` 执行一个安装任务（`install-snap`），但是你又尝试执行了另一个与其相关的 `snap` 操作，导致冲突。

------

#### 🔧 解决方案如下：

#### ✅ 1. **查看当前 snap 状态**

```bash
snap changes
```

这会列出所有正在进行或失败的 `snap` 操作。例如输出中会看到类似这样的内容：

```
ID   Status  Spawn               Ready               Summary
10   Doing   today at 12:34 UTC  -                   Install "firefox" snap
```

#### ✅ 2. **查看特定任务的详细信息**

```bash
snap change <ID>
```

例如：

```bash
snap change 10
```

#### ✅ 3. **如果确定卡住了，可以尝试中止任务**(对号)

```bash
sudo snap abort <ID>
```

⚠️ **注意**：如果 `firefox` 正在安装过程中中断，可能会导致其不完整。建议仅在确认 snap 安装无响应（挂起）一段时间后才执行 `abort`。

#### ✅ 4. **重新尝试安装或修复**

中止后可以重新安装 Firefox：

```bash
sudo snap install firefox
```

------

#### 💡 小贴士

- 有时这个问题是因为系统关机/重启中断了 snap 的安装过程。
- 建议运行 `snap refresh` 让系统恢复到一个干净状态：

```bash
sudo snap refresh
```

