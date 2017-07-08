# Welcome to the linux-utilite wiki!

This git repo is for Linux kernel 4.11.8 on the Utilite Pro PC.

Use the "linux-utilite" branch.

Quick summary:

What works:
1) Both ethernet interfaces.
2) Bridge and IP Tables enabled in the Linux kernel ./arch/arm/configs/utilite_defconfig.
3) Console port
4) If you install armhf kernel, you can use the latest ubuntu xenial ports.ubuntu.com
5) Boot Linux from the SD card  (MMC)
6) Boot Linux from internal SSD (SATA)
7) The ./arch/arm/configs/utilite_defconfig supports filesystems ext2,ext4,btrfs.
8) USB ports.
9) Sound output.
10) Power/reset button.  Using acpid, can be set to poweroff or reboot.

What does not work:
1) The HDMI display output  (See Issue#1. Almost working. Device Tree issue)
2) Access to the UBoot partitions from within Linux. E.g. access to the uboot environment config. (Device tree issue)
3) Anything else not mentioned on the "What works" section!!!



