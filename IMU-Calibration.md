

* Turn off the car, disconnect the odroid power cable
* Connect the ardunio usb to your computer
* Open serial port "sudo chmod 777 /dev/ttyUSB0"
* Compile [IMU_Zero](https://github.com/AutoModelCar/auto_arduino_nano/tree/version-3-rosserial/IMU_Zero) library and program it on the ardunio

* Turn on the car, run the [rplidar.launch](https://github.com/AutoModelCar/model_car/blob/version-3-kinetic/catkin_ws/src/rplidar_ros/launch/rplidar.launch) node:

       pkill ros
       roslaunch rplidar_ros rplidar.launch

* Using "minicom" to see the output of the program.
       
      minicom -s 

* Wait 5 minutes and read the results.

* Update your main.ino source based on the the numbers

      // supply your own gyro offsets here, scaled for min sensitivity
      mpu.setXAccelOffset(-1643); 
      mpu.setYAccelOffset(589); 
      mpu.setZAccelOffset(1333); // 1688 factory default for my test chip
      mpu.setXGyroOffset(418);
      mpu.setYGyroOffset(-57);
      mpu.setZGyroOffset(69);

* Turn off the car, disconnect the odroid power cable.
* Compile again the main.ino and program it to the arduino
