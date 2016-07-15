# 4.1 Build a new package

To build a new package, make a new workspace catkin_ws_user: 

    $ mkdir catkin_ws_user
    $ cd catkin_ws_user

Put your source folder inside the new workspace, then you can build packages using: 

    $ catkin build <name of the package> 

Do not forget to add the source file: 

    $ source /root/catkin_ws_user/devel/setup.bash

You can use the catkin_make after deleting the devel and build folders: 

    $ catkin_make clean
    $ catkin_make

You may force to run several times catkin_make to build all the packages for the first time.

# 4.2 compile Realsense_camera 

To compile Realsense_camera in your computer, you need to install first librealsens with following the lines below:
      
    sudo apt-get install git
	git clone https://github.com/IntelRealSense/librealsense
	sudo apt-get update && sudo apt-get upgrade
	sudo apt-get install libusb-1.0-0-dev
	./librealsense/scripts/install_glfw3.sh
	cd librealsense/
	sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
	sudo cp config/uvc.conf /etc/modprobe.d/
	sudo udevadm control --reload-rules
	make BACKEND=LIBUVC
	sudo make install