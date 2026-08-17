

```bash
nvidia@tegra-ubuntu:~$ sudo add-apt-repository ppa:mozillateam/ppa
PPA publishes dbgsym, you may need to include 'main/debug' component
Repository: 'deb https://ppa.launchpadcontent.net/mozillateam/ppa/ubuntu/ jammy main'
Description:
Mozilla Team's Firefox stable + 140 ESR and Thunderbird 140 ESR builds

Support for Ubuntu 20.04 and later
More info: https://launchpad.net/~mozillateam/+archive/ubuntu/ppa
Adding repository.
Press [ENTER] to continue or Ctrl-c to cancel.
Adding deb entry to /etc/apt/sources.list.d/mozillateam-ubuntu-ppa-jammy.list
Adding disabled deb-src entry to /etc/apt/sources.list.d/mozillateam-ubuntu-ppa-jammy.list
# 说明已经在 /etc/apt/sources.list.d/ 下生成 mozillateam-ubuntu-ppa-jammy.list 文件。 Firefox/Thunderbird 的 PPA 已经可用。
Adding key to /etc/apt/trusted.gpg.d/mozillateam-ubuntu-ppa.gpg with fingerprint 738BEB9321D1AAEC13EA9391AEBDF4819BE21867
Ign:1 https://download.docker.com/linux/ubuntu jammy InRelease                 
Hit:2 http://ports.ubuntu.com/ubuntu-ports jammy InRelease                     
Hit:3 http://ports.ubuntu.com/ubuntu-ports jammy-updates InRelease             
Hit:5 http://ports.ubuntu.com/ubuntu-ports jammy-backports InRelease           
Ign:1 https://download.docker.com/linux/ubuntu jammy InRelease                 
Hit:7 http://ports.ubuntu.com/ubuntu-ports jammy-security InRelease            
Hit:4 https://repo.download.nvidia.cn/jetson/common r36.4 InRelease            
Hit:6 https://repo.download.nvidia.cn/jetson/t234 r36.4 InRelease              
Hit:8 https://repo.download.nvidia.cn/jetson/ffmpeg r36.4 InRelease
Ign:1 https://download.docker.com/linux/ubuntu jammy InRelease
Get:9 https://ppa.launchpadcontent.net/mozillateam/ppa/ubuntu jammy InRelease [24.6 kB]
Get:10 https://ppa.launchpadcontent.net/mozillateam/ppa/ubuntu jammy/main arm64 Packages [35.1 kB]
# 这个问题跟 PPA 本身没关系，而是 Docker 官方仓库的 HTTPS 握手失败（通常是 Jetson 的根证书或时间问题），而添加 PPA 的操作其实已经完成。
Err:1 https://download.docker.com/linux/ubuntu jammy InRelease                 
  Could not handshake: Error in the pull function. [IP: 18.172.31.124 443]
Get:11 https://ppa.launchpadcontent.net/mozillateam/ppa/ubuntu jammy/main Translation-en [7,144 B]
Fetched 66.8 kB in 9s (7,035 B/s)                                              
Reading package lists... Done
# 因为 Jetson 的系统时间或证书过期导致 HTTPS 握手失败
W: Failed to fetch https://download.docker.com/linux/ubuntu/dists/jammy/InRelease  Could not handshake: Error in the pull function. [IP: 18.172.31.124 443]
W: Some index files failed to download. They have been ignored, or old ones used instead.
```

因为 Jetson 的系统时间或证书过期导致 HTTPS 握手失败

```bash
# 校准系统时间（推荐 Jetson 联网状态下执行）
sudo timedatectl set-ntp true

# 更新证书
sudo apt update --allow-insecure-repositories
sudo apt install --reinstall ca-certificates -y

# 如果不使用 Docker，可直接禁用这个源
sudo mv /etc/apt/sources.list.d/docker.list /etc/apt/sources.list.d/docker.list.bak

```

执行完后再运行：

```bash
sudo apt update
```

只是要装 Firefox ESR

```bash
sudo apt install -t 'o=LP-PPA-mozillateam' firefox

```

这样系统会从 Mozilla 团队的 PPA（不是 Ubuntu Snap）安装真正的 `.deb` 版 Firefox。

**总结**

- 你的 PPA 添加成功；
- 错误是 Docker 源的 HTTPS 握手问题，可临时禁用或修复证书；
- 之后可正常用 `apt install` 安装 Firefox/Thunderbird ESR 版本。