# Navigation based on the trajectory

**package:** [fub_navigation](https://github.com/AutoModelCar/catkin_ws_user/tree/master/src/fub_navigation/src)

**Input:** [sample_map_origin_map.txt](https://github.com/AutoModelCar/catkin_ws_user/blob/master/src/fub_navigation/src/sample_map_origin_map.txt)

**Output:** [matrix1.npy](https://github.com/AutoModelCar/catkin_ws_user/blob/master/src/fub_navigation/src/matrixDynamic_lane1.npy) : forces' matrix in npy format

**Run [make_force_matrixs.py](https://github.com/AutoModelCar/catkin_ws_user/blob/master/src/fub_navigation/src/make_force_matrixs.py):** 

      python make_force_matrixs.py

**Variables:** 

     map_size_x        600 cmm
     map_size_y        400 cm
     resolution        10 cm



<p align="center">
  <b>Look a head = 0.2 meter</b><br>
  <img src="https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/force20cm.png">
</p>
<p align="center">
  <b>Look a head = dynamic 0.2 + 1/(1*distance +1) meter </b><br>
  <img src="https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/forcedynamic20to120cm.png">
</p>

<p align="center">
  <b>Look a head = 0 meter</b><br>
  <img src="https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/forces_look_a_head_zero.png">
</p>

<p align="center">
  <b>a potential field map for the second lane </b>Look a head = dynamic 0.2 + 1/(0.5*distance +1) meter</b><br>
  <img src="https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/figure_1-7.png">
</p>



# Test example: 


**Run [plot_desired_steering.py](https://github.com/AutoModelCar/catkin_ws_user/blob/master/src/fub_navigation/src/plot_desired_steering.py):** 

      python plot_desired_steering.py

<p align="center">
  <b>Load the "matrixDynamic" and find the steering angle</b><br>
  <img src="https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/test_force_field_dynamic.png">
</p>

# Navigation using the force matrix 

source code: [control.py](https://github.com/AutoModelCar/catkin_ws_user/blob/master/src/fu_navigation/src/control.py)

The controller formula when fx is positive: 

       Kp = 4.0
       steering angle = Kp * arctan(fy/(fx*2.5))

 When fx is negative the maximum steering angle is used, and sign of the steering angle is defined based on sign of fy. 

**Run:** 

      python control.py

<p align="center">
  <b>Load the "matrixDynamic" and publish the desired steering angle and speed</b><br>
  Desired trajectory:Green path, Car odometry: red arrows<br>
  <img src="https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/smoother.png">
</p>

<p align="center">
  <b>Load the "matrix20cm" and publish the desired steering angle and speed</b><br>
  Desired trajectory:Green path, Car odometry: red arrows<br>
  <img src="https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/smoother20cm.png">
</p>

<p align="center">
  <b>Load the "matrixDynamic" and publish the desired steering angle and speed</b><br>
  Desired trajectory:Green path, Car odometry: red arrows<br>
  <img src="https://github.com/AutoModelCar/AutoModelCarWiki/blob/master/Pictures/backward.png">
</p>


[Simulation video1](https://youtu.be/YnfhCAtiITk) Initial position of the car is (0,0).

[Simulation video3:](https://youtu.be/MsKjV596Fak) Moving backward when f_x in car coordinate is negative.

[Simulation video2](https://youtu.be/MnBvLs3xyFE) When the car is on the lane, but rotated 180 degrees, with maximum steering.

[Simulation video4:](https://youtu.be/8uyneVlWjfE) When the car is on the lane, but rotated 180 degrees, without maximum steering.

[Simulation video5:](https://www.youtube.com/watch?v=D5LqBk7yZzs&feature=youtu.be) Lane changing.

