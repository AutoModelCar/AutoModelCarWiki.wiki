# Wiki
Calibrate​ ​ the​ ​ steering​ ​ angle​ ​ of​ ​ the​ ​ car​ ​ (bicycle​ ​ model)​ ​ by​ ​ using​ ​ the​ ​ lidar​ ​ scan​ ​ of​ ​ a ​ ​ wall.

# Run

Connect to the car via WiFi. Place​ ​ the​ ​ car​ ​ to​ ​ the​ ​ wall,​ ​ facing​ ​ the​ ​ wall. Run the script [./calibration.sh](https://github.com/AutoModelCar/model_car/blob/version-3.1-kinetic/catkin_ws/src/fub_steering_calibration/scripts/calibration.sh)

The Script ​ sets​ ​ a ​ ​ steering​ ​ value​ ​ (0°,​ ​ 30°,​ ​ 60°,​ ​ 90°,​ ​ 120°,​ ​ 150°,​ ​ 180°​ ​ servo​ ​ motor​ ​ scale​ ​-altogether​ ​ 7 ​ ​ values)​ ​ and​ ​ drives​ ​ some​ ​ centimeters​ ​ backwards. The​ ​ turning​ ​ radius​ ​ R and angle (gamma) are calculated and be saved in [SteerAngleActuator.xml](https://github.com/AutoModelCar/model_car/blob/version-3.1-kinetic/catkin_ws/src/fub_steering_calibration/scripts/SteerAngleActuator.xml). The XML file will be use in **odometry** code. Therefore the XML file will be copied to [odometry/cfg/](https://github.com/AutoModelCar/model_car/tree/version-3.1-kinetic/catkin_ws/src/odometry/cfg) folder.

[Test Viedo](s)

# Equations 
Calculate​ ​ the​ ​ turning​ ​ radius​ ​ R ​ ​ with​ ​ respect​ ​ to​ ​ the​ ​ center​ ​ of​ ​ the​ ​ rear​ ​ axle​ ​ (for​ ​ simplicity
assume​ ​ the​ ​ lidar​ ​ is​ ​ on​ ​ the​ ​ rear​ ​ axle​ ​ center).

![Steering calibration ](https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/steering_calibration.png)

# code
1-calculate the​ ​ angle​ ​ and distance of​ ​ the​ ​ car w.r.t.​ ​ the​ ​ wall​.

2-Calculate​ ​ the​ ​ turning​ ​ radius​ ​ R 