Code to use:
[https://github.com/penn-figueroa-lab/iiwa_ros](https://github.com/penn-figueroa-lab/iiwa_ros)

Private KUKA-FRI: [https://github.com/penn-figueroa-lab/kuka_fri](https://github.com/penn-figueroa-lab/kuka_fri)

Update with any crucial instruction and changes...

TODO: Install KUKA Sunrise Workbench software and upload new control application to control box.

For setting up IP address, refer to the diagram in [this issue](https://github.com/epfl-lasa/iiwa_ros/issues/17)

## Basic Usage:
Make sure the KUKA-FRI is installed properly on the SmartPad.
1. Turn on the controller box (with the green switch)
2. Activate ``AUT`` mode (turn the key right, select AUT, turn the key left)
3. In the Application tab, select ```FRIOverlay```
4. ```catkin build```
5. ```source devel/setup.bash```
6. Within ten seconds, perform the next two steps  
  a. ```roslaunch iiwa_driver iiwa_bringup.launch```  
  b. Press the ``Play`` button on the SmartPad
7. Select the control mode (Hold the robot first if you are planning to use the torque mode, it will drop)

## Safety Notice:
#### Position Referencing
It happens often to iiwa 14. If you see a yellow light on the safety tab, and it says "axis position not referencing", etc., do the following steps to calibrate:
1. Activate ``AUT`` mode (turn the key right, select AUT, turn the key left)
2. In the Application tab, select ```PositionAndGMSReferencing```
3. Press the ```Play``` button on the SmartPad
4. Let the robot runs by itself for a while until it reaches the straight up home position

#### Recovery from Joint/Safety Limits
If the robot reaches the joint limits or safety limits, do the following steps to recover:
1. Activate ``KRF`` mode (turn the key right, select KRF, turn the key left)
2. Hold the enabling switch and manually control the joint back to normal position
3. Activate back to the original mode
