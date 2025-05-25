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