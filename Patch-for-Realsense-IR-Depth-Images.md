# Patch for Realsense IR/Depth Images

To get the IR/Depth image processing for the Intel Realsense camera, the kernel module uvcvideo of the odroid has to be patched. In the newest kernel source files this patch should be included when compiling and flashing the eMMC (see [Flashing-the-eMMC-(AutoNOMOS-Model-v3)](https://github.com/AutoModelCar/AutoModelCarWiki/wiki/Flashing-the-eMMC-(AutoNOMOS-Model-v3))). If you have an older system image (before end of April 2017) you should update this kernel module manually via following steps:
1. Download the patched uvcvideo module: [uvcvideo.ko](ftp://ftp.imp.fu-berlin.de/pub/autonomos/data/modelcar/v3/system-images/uvcvideo.ko)
2. Replace the unpatched module on odroid (`/lib/modules/4.9.13/kernel/drivers/media/usb/uvc/uvcvideo.ko`). E.g. copy it via ssh:
```
scp uvcvideo.ko root@192.168.1.199:/lib/modules/4.9.13/kernel/drivers/media/usb/uvc/
```
3. Restart the car

After that you should be able to see the IR and Depth images in RViz.