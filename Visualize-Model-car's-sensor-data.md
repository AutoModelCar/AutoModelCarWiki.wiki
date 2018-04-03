You can visualize model car’s sensor Data in your computer with Rviz. 

If not already started by the `autostart.sh` script, you should run the desired packages on the model car first. for example:

     $ roslaunch usb_cam usb_cam-test.launch

Then Connect your computer to the same network as the model car (by default: WiFi "ROS" with password “elfmeter”), and define model car as the ROS_MASTER_URI [EnvironmentVariables](http://wiki.ros.org/ROS/EnvironmentVariables) and the IP of your PC as ROS_IP and ROS_HOSTNAME (can be find out with the command `ifconfig`).

Now run [RViz](wiki.ros.org/rviz):

     $ export ROS_MASTER_URI=http://192.168.43.102:11311/
     $ rviz

![RViz](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/rviz.jpg)