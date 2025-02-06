# Rokubi Mini 2.0 Driver & Calibration Guide  

## Driver Repository  

You can find the driver for the **Rokubi Mini 2.0** on the following GitLab repository:  
🔗 [Rokubi Mini 2.0 Driver](https://gitlab.com/botasys/bota_driver)  

## Running the Driver  

### Launching the ROS Driver  

To start the **Rokubi Mini 2.0** driver in ROS, run:  
- **For SensONE EtherCAT FT Sensor**:  
  ```sh
  roslaunch rokubimini_ethercat rokubimini_ethercat.launch
  ```  
- **For SensONE Serial FT Sensor**: 
  ```sh
  roslaunch rokubimini_serial rokubimini_serial.launch
  ```  

## Sensor Calibration  

### Calibration Command  

To calibrate the sensor, use the following ROS service call:  
```sh
rosservice call /bus0/ft_sensor0/reset_wrench "desired_wrench: {force: {x: 0.0, y: 0.0, z: 0.0}, torque: {x: 0.0, y: 0.0, z: 0.0}}"
```  

## Debugging  

### Fixing Internal Calibration Issues  

If the internal calibration is broken—meaning the sensor displays raw force-torque (FT) values but only shows **zero** for calibrated FT values—follow the steps below:  

- **For SensONE EtherCAT FT Sensor**:  
  Refer to this **private repository** for calibration repair:  
  🔗 [Botasys FT Sensor Repair](https://github.com/penn-figueroa-lab/botasys_ft_sensor_repair)

- **For SensONE Serial FT Sensor**:  
  Contact the **company support team** via email for assistance.  

---  

For further troubleshooting or additional support, consult the repository documentation or reach out to the maintainers.  
