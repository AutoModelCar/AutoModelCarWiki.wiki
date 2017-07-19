Download the bag files from link below:

[bagfiles](http://ftp.imp.fu-berlin.de/pub/autonomos/data/modelcar/)

Edit the run.launch file and replace the name of the desired launch file. 

Run the run.launch 

        roslaunch run.launch

You can visualize the data in Rviz:

![](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/rosbag_modelcar.png)

The Rosbag contains
* /scan 
* /rgb 
* /depth 
* /ir 
* /odom 
* /steering 
* /speed