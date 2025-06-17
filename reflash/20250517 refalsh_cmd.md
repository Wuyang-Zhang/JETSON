# step
tar xf Jetson_Linux_R36.4.0_aarch64.tbz2 
sudo tar xpf Tegra_Linux_Sample-Root-Filesystem_R36.4.0_aarch64.tbz2  -C Linux_for_Tegra/rootfs/
mv Tw_Rootfs_R36.4.0_V2.0.0.tar Linux_for_Tegra/
mv bsp-twsetup-T208_T808-release-v2.0.2-20241024_164339.tar Linux_for_Tegra/
cd Linux_for_Tegra/
sudo tar xvf bsp-twsetup-T208_T808-release-v2.0.2-20241024_164339.tar
cd twsetup/
sudo ./install.sh
cd ../

start from here

 *floder:rooter2004@ubuntu:~/T808_JP6.1/Linux_for_Tegra$*

lsusb
sudo ./tools/kernel_flash/l4t_initrd_flash.sh --external-device nvme0n1p1 -c tools/kernel_flash/flash_l4t_t234_nvme.xml -p "-c bootloader/generic/cfg/flash_t234_qspi.xml" --showlogs --network usb0 jetson-orin-nano-devkit internal