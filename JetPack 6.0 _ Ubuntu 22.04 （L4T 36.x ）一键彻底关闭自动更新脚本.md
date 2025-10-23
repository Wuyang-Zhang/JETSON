[前文](https://blog.csdn.net/qq_43298381/article/details/153793993?spm=1001.2014.3001.5501)

适用于 **JetPack 6.0 / Ubuntu 22.04 （L4T 36.x）** 的  
**一键彻底关闭自动更新脚本**。

*   停止并禁用所有 APT 自动更新服务；
*   禁止 Snap 后台更新；
*   修改 APT 周期任务配置；
*   输出当前状态确认。

### 使用步骤

#### ① 创建脚本文件

在 Jetson（或通过 SSH 登录后）执行：

```
sudo nano disable_auto_update.sh

```

将下面的内容完整复制进去

```bash
#!/bin/bash
# ======================================================
# JetPack 6 / Ubuntu 22.04 Disable Auto Updates Script
# Author: Joy's assistant :)
# ======================================================

echo "=== Step 1: Stop & Disable APT auto update timers ==="
sudo systemctl stop apt-daily.timer apt-daily-upgrade.timer 2>/dev/null
sudo systemctl disable apt-daily.timer apt-daily-upgrade.timer 2>/dev/null
sudo systemctl mask apt-daily.service apt-daily-upgrade.service 2>/dev/null
echo "APT timers disabled."

echo "=== Step 2: Disable Periodic APT settings ==="
CONF_FILE="/etc/apt/apt.conf.d/10periodic"
sudo touch $CONF_FILE
sudo bash -c "cat > $CONF_FILE" <<EOF
APT::Periodic::Enable "0";
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::AutocleanInterval "0";
APT::Periodic::Unattended-Upgrade "0";
EOF
echo "Periodic APT tasks disabled."

echo "=== Step 3: Disable Snap auto updates ==="
if systemctl list-units --type=service | grep -q snapd.service; then
    sudo systemctl stop snapd.service snapd.socket snapd.seeded.service 2>/dev/null
    sudo systemctl disable snapd.service snapd.socket snapd.seeded.service 2>/dev/null
    sudo systemctl mask snapd.service snapd.socket snapd.seeded.service 2>/dev/null
    echo "Snap services disabled."
else
    echo "Snap is not installed or already removed."
fi

echo "=== Step 4: Verify timers ==="
sudo systemctl list-timers | grep apt || echo "No APT timers found (✓)"

echo "=== Step 5: Optional lock (advanced) ==="
sudo chmod 000 /lib/systemd/system/apt-daily.service 2>/dev/null
sudo chmod 000 /lib/systemd/system/apt-daily-upgrade.service 2>/dev/null
echo "APT services locked (optional)."

echo "=== Step 6: Done! Please reboot to apply changes ==="

```

#### ② 保存并退出

在 nano 中：

*   `Ctrl + O` → 回车保存
*   `Ctrl + X` 退出

#### ③ 赋予执行权限

```bash
sudo chmod +x disable_auto_update.sh

```

#### ④ 运行脚本

```bash
sudo ./disable_auto_update.sh

```

运行结束后会看到提示：

```bash
APT timers disabled.
Snap services disabled.
No APT timers found (✓)
APT services locked (optional).
Done! Please reboot to apply changes.

```

#### ⑤ 验证

重启后执行：

```bash
systemctl status apt-daily.timer
systemctl status apt-daily-upgrade.timer

```

输出应为：

```bash
Loaded: masked (Reason: Unit apt-daily.timer is masked.)
Active: inactive (dead)

```

✅ 表示系统再也不会在后台自动更新、自动重启。