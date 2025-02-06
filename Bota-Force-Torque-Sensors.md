You can find the driver for the Rokubi Mini 2.0 on this GitHub repository: [Rokubi mini 2.0](https://gitlab.com/botasys/bota_driver)

**Example ROS Launch Command**

To launch the Rokubi Mini 2.0 driver with ROS, use the following command:
```command
roslaunch rokubimini_serial rokubimini_serial.launch
```

**Calibration Command**

To calibrate the sensor, use this ROS service call:
```command
rosservice call /bus0/ft_sensor0/reset_wrench "desired_wrench: {force: {x: 0.0, y: 0.0, z: 0.0}, torque: {x: 0.0, y: 0.0, z: 0.0}}"
```

**Debugging**

If the internal calibration is broken (meaning the sensor displays raw force-torque (FT) values but only shows zero for calibrated FT values) refer to the following private repository:  
[Botasys FT Sensor Repair](https://github.com/penn-figueroa-lab/botasys_ft_sensor_repair)  