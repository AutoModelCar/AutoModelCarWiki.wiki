# ModelCar 111
## Calibration
* Steering:
```
    servo_pw = map(val, 0, 180, 600, 2000);     // scale it to use it with the servo (value between 0 and 180)
```
* IMU:
```
    mpu.setXAccelOffset(-3150); 
    mpu.setYAccelOffset(-2787); 
    mpu.setZAccelOffset(1101); // 1688 factory default for my test chip
    mpu.setXGyroOffset(203);
    mpu.setYGyroOffset(-40);
    mpu.setZGyroOffset(-1);
```