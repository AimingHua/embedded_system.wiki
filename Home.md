## What is rootfs
 kernel will start 3 process
 1. process 0: idle process
 2. process 1: init process
 3. process 2: kthreadd process, linux kernel deamon process which provide process schedule, memory managment, device management and file system.
 kernel need rootfs to work
## How to create rootfs
###  Configure busybox
 * download busybox 
   https://busybox.net/downloads
 * customization busybox
   make CROSS_COMPILE=arm-linux-gnueabi- menuconfig
 * compile busybox
   make CROSS_COMPILE=arm-linux-gnueabi-
 * install busybox
   make CROSS_COMPILE=arm-linux-gnueabi- install
###  Chose file system type for rootfs
   ubifs,jffs2,ext2/3,ramfs and so on
###  Create rootfs
   mkrootfs.sh
