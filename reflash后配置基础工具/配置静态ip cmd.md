```
sudo gedit /etc/NetworkManager/NetworkManager.conf 
managed=true 
```

https://www.cnblogs.com/leozhanggg/p/11772251.html

Failed to restart network.service: Unit network.service not found.

```
sudo systemctl start NetworkManager
sudo systemctl status NetworkManager
```

https://blog.csdn.net/qq_43298381/article/details/145463932?spm=1001.2014.3001.5502

```
lshw -C network
sudo ip link set enP8p1s0 up
sudo ip link set enP1p1s0f0 up
```

start setting jetson and windows(setting---networking)

