You can visualize model car’s sensor Data in your computer with Rviz. 

You should run the desired packages on the model car first. for example:

     $ roslaunch usb_cam usb_cam-test.launch

Then Connect your computer to the ROS hotspot, password “elfmeter”, and define model car as the ROS_MASTER_URI [EnvironmentVariables](http://wiki.ros.org/ROS/EnvironmentVariables) ,then run [RViz](wiki.ros.org/rviz):

     $ export ROS_MASTER_URI=http://192.168.43.102:11311/
     $ rviz

![RViz](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/rviz.jpg)