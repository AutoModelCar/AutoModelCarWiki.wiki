
Use the latest image file from [FU FTP-Server](ftp://ftp.imp.fu-berlin.de/pub/autonomos/data/modelcar/v2/).

In order to get started, and after you plugged in the eMMC card (64 GB) using the converter, open your terminal. First, check the device name of the eMMC card (/dev/sdb or /dev/mmcblk0 for example).

    $ sudo fdisk -l

You want to make sure you have chosen the right one before starting the installation. If you are not sure, unplug the card and insert it again to un-/show the device.  

For installation use: 

    $ gunzip odroid-modelcar-v2.gz | sudo dd of=/dev/<x> bs=4096 conv=noerror

For example, the driver is /dev/sdb. So your command would be `gunzip odroid-modelcar-v2.gz | sudo dd of=/dev/sdb bs=4096 conv=noerror`.

Be careful, during the installation one step is going to format partitions, which may erase unwanted data. It takes about one hour to write the 64GB to the eMMC card. When it's finished and there were no error messages you can remove the SD card.

# Hands-on

Insert the eMMC card in the Odroid. You can find a switch on the Odroid, to choose between SD and eMMC. Make sure it is turned to eMMC. Now it is time to plug in the power and connect the LAN to the Odroid. The autostart script should run, turning on all connected hardware and starting some ROS nodes. Per default the hostname is set to `Modelcar-129` and the wifi ip address is statically set to `192.168.43.129`.

# Connect

You will need to create a connection -- you want to make sure an Ethernet cable connects your PC with the odroid. You may have to set your PC's IP address to a static one in the 192.168.1.X subnet (for X choose a number between 1 and 254 except 199).
It is time to connect via ssh to the odroid. With `ssh root@192.168.1.199` you can do so. 

     $ ssh root@<your chosen ethernet IP address>
     $ password: elfmeter


# Setup

You can change the hostname of your odroid in the file `/etc/hostname`:

     $ nano /etc/hostname

For changing the wifi IP address change the following part in the file `/etc/network/interfaces`:

```
#
# Wireless interfaces
#

# do not turn on wlan0 automatically, as at least one project must be able
# to run without WIFI - in this case not attaching the Wifi stick will delay
# boot by 2 minutes, so we start wifi manually in the autostart init script.
#auto wlan0

# wpa_supplicant controlled management, suitable for all kinds of networks
iface wlan0 inet static
	address 192.168.43.129     # YOUR WIFI ADDRESS HERE
	netmask 255.255.255.0  
	broadcast 192.168.43.255
	gateway 192.168.43.1
	wpa-conf /etc/wpa_supplicant.conf
	wpa-driver wext
	down killall wpa_supplicant
```

After that you have to change the IP address in `/root/autostart.sh` and `/root/.bashrc` too:
```
export ROS_HOSTNAME=192.168.43.129
export ROS_MASTER_URI=http://192.168.43.129:11311
```

## Basic packages
The odroid image comes with a preinstalled catkin workspace which contains all basic packages in `/root/catkin_ws`. In the case you have to install the basic packages again you can do the following. Clone the [model_car](https://github.com/AutoModelCar/model_car.git) repository in your computer and switch to the version-2 branch. After that copy the files from model_car folder to the odroid using ./copy.sh

     $ git clone https://github.com/AutoModelCar/model_car.git
     $ git checkout version-2
     $ cd model_car
     $ ./copy.sh

If you clone it directly from github to the odroid you may need to update you date-settings with ' date –set ''[year]-[month]-[day] [hour]:[minute]:[second]''  '

     $ date --set "yyyy-mm-dd hh:mm:ss"

After cloning the source code you can go into the `catkin_ws` folder and compile the packages (for safety that the odroid doesn't hang only use two threads) with:

     $ catkin build -j2

The `-j2` option is only used for safety so that the odroid is using maximum two threads for compiling and doesn't get stuck while doing so.

# Test

For testing the installation use './autostart.sh', some error messages may appear. Don't worry about them -- if it compiles, it will work. You can use the [car_control](https://github.com/AutoModelCar/android_app/tree/master/car_control) App to test whether everything works or not.

       $ ./autostart.sh