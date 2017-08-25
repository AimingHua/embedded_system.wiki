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
   `sudo mkdir rootfs`
   `sudo cp busybox-1.27.2/_install/* rootfs/ -arf`
   `sudo cp busybox-1.27.2/examples/bootfloppy/etc rootfs/ -arf`
   `sudo cp /usr/arm-linux-gnueabi/lib rootfs/`
   `sudo rm rootfs/lib/*.a`
   `sudo arm-linux-gnueabi-strip rootfs/lib/*`
   `sudo mkdir -p rootfs/proc`
   `sudo mkdir -p rootfs/sys`
   `sudo mkdir -p rootfs/tmp`
   `sudo mkdir -p rootfs/root`
   `sudo mkdir -p rootfs/var`
   `sudo mkdir -p rootfs/mnt`
   `sudo mkdir -p rootfs/dev`
   `sudo mknod rootfs/dev/tty1 c 4 1`
   `sudo mknod rootfs/dev/tty2 c 4 2`
   `sudo mknod rootfs/dev/console c 5 1 `
   `sudo mknod rootfs/dev/null c 1 3`
   `sudo dd if=/dev/zero of=a9rootfs.ext3 bs=1M count=32`
   `sudo mkfs.ext3 a9rootfs.ext3`
