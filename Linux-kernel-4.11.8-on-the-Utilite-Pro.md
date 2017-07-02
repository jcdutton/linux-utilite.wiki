# Welcome to the linux-utilite wiki!

This git repo is for Linux kernel 4.11.8 on the Utilite Pro PC.

Quick summary:
What works:
1) Both ethernet interfaces.
2) Console port
3) If you install armhf kernel, you can use the latest ubuntu xenial ports.ubuntu.com
4) Boot Linux from the SD card  (MMC)
5) Boot Linux from internal SSD (SATA)
6) The ./arch/arm/configs/utilite_defconfig supports filesystems ext2,ext4,btrfs.

What does not work:
1) The HDMI display output  (See Issue#1)
2) Access to the UBoot partitions from within Linux
3) The reset button
4) Anything else not mentioned on the "What works" section!!!



