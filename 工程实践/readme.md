[TOC]

## 基础背景

- jtop使用；





## Jetson刷机相关操作

- [故障后数据备份](https://blog.csdn.net/qq_43298381/article/details/153790908?sharetype=blogdetail&sharerId=153790908&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118)；
- 刷机后保命三连（重要）；(解决：JetPack 6.0 _ Ubuntu 22.04 （L4T 36.x ）一键彻底关闭自动更新脚本)；
- tw_cfg_camera_ui（reflash后配置基础工具/tw_cfg_camera_ui.md ->相关解决方案）；


| 操作                                                         | 状态   |      |
| ------------------------------------------------------------ | ------ | ---- |
| [【刷机】jetpack5.1.1-＞jetpack6.1-CSDN 博客](https://blog.csdn.net/qq_43298381/article/details/144114730?spm=1001.2014.3001.5502)； |        |      |
| [【刷机】jetpack6.1刷机后续](https://blog.csdn.net/qq_43298381/article/details/144139219?spm=1001.2014.3001.5502)； |        |      |
| [【记录】Jeston AGX Origin 装机问题后续](https://blog.csdn.net/qq_43298381/article/details/145456994?spm=1001.2014.3001.5502)； |        |      |
| [【装机】T906 Jeston AGX Origin厂家版本](https://blog.csdn.net/qq_43298381/article/details/145513895?sharetype=blogdetail&sharerId=145513895&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118)； |        |      |
| [【jetson】opencv编译支持gst cuda](https://blog.csdn.net/qq_43298381/article/details/145464049?spm=1001.2014.3001.5502)； | 待完成 |      |
|                                                              |        |      |



### 相关bug

| BUG                                                          | 解决                                                         |      |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ---- |
| Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process | [here](https://blog.csdn.net/qq_43298381/article/details/153803011?sharetype=blogdetail&sharerId=153803011&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118); |      |
| error while loading shared libraries: libdouble-conversion.so.3 | [here](https://blog.csdn.net/qq_43298381/article/details/153802957?sharetype=blogdetail&sharerId=153802957&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118); |      |
|                                                              |                                                              |      |



刷机遇到问题：

- [【jetson重刷】gzip: /T808_JP6.1/Linux_for_Tegra/kernel/Image: not in gzip format ota_tools/version_upgr-CSDN博客](https://blog.csdn.net/qq_43298381/article/details/148723887?sharetype=blogdetail&sharerId=148723887&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118)；

- [Error: Unrecognized module SKU Error: Failed to generate images for external device-CSDN博客](https://blog.csdn.net/qq_43298381/article/details/148724132?sharetype=blogdetail&sharerId=148724132&sharerefer=PC&sharesource=qq_43298381&spm=1011.2480.3001.8118)；

- 使用双系统ubuntu烧录容易遇到的问题；

  - ```bash
    Waiting for target to boot-up...
    Waiting for device to expose ssh ......Waiting for device to expose ssh ...Run command: flash on fc00:1:1:0::2
    SSH ready
    mount.nfs: access denied by server while mounting [fc00:1:1:0::1]:/home/rooter/T808_JP6.1/Linux_for_Tegra/rootfs
    Flash failure
    Either the device cannot mount the NFS server on the host or a flash command has failed. Check your network setting (VPN, firewall,...) to make sure the device can mount NFS server. Debug log saved to /tmp/tmp.i19Yxc4kRT. You can access the target's terminal through "sshpass -p root ssh root@fc00:1:1:0::2" 
    Cleaning up...
    ```

    - [Jetson NFS 挂载问题](https://chatgpt.com/c/68514b74-b8e0-8013-bd9a-9286ef99c39a);(问题解析，但是还没有解决)；

## 场景应用

- [bisent](https://github.com/Wuyang-Zhang/JETSON/tree/main/reflash%E5%90%8E%E9%85%8D%E7%BD%AE%E5%9F%BA%E7%A1%80%E5%B7%A5%E5%85%B7/env_config);

- [tesnorrt部署.md](https://github.com/Wuyang-Zhang/JETSON/blob/main/tesnorrt%E9%83%A8%E7%BD%B2.md);

