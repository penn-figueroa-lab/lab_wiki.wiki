# Camera Calibration

## Getting the ground work ready

[NOTE]: This has been run and tested for ROS-1 noetic on Ubuntu 20.04 and realsense d435 (however can work with any other D series camera of realsense) mounted on Franka Emika 3.0 or higher

The repository to be used for this purpose is going to be 
[Repository](https://github.com/hongtaowu67/calibration_toolbox)

We are going to use the Checkerboard for calibration and not aruco markers - however if you want to try with that, please visit the repo linked above

Now the installations
- libfranka and franka_ros - please install them from [here](https://frankaemika.github.io/docs/installation_linux.html)
- ROS wrapper for realsense - install it from the step 1 over [here](https://github.com/IntelRealSense/realsense-ros/tree/ros1-legacy). After installing the realsense - do check the working of the depth stream  using the code from [here](https://dev.intelrealsense.com/docs/pointcloud-visualization)
```
roslaunch realsense2_camera demo_pointcloud.launch
```
The purpose of running the depth stream is to see that you get the checkerboard (or any other target you have) within the camera's field of view (will be useful in calibration later). 
- moveit 1.0 - You can install that through [here](https://moveit.ros.org/install/) 
- Panda_moveit_ctrl - It is a third party library, you can download it [here](https://github.com/ChirikjianLab/panda_moveit_ctrl)
- franka_ros_interface - It is built upon franka_ros to provide low level control, download from [here](https://github.com/justagist/franka_ros_interface)
- [Note]: It can happen that panda_moveit_config may not be generated when you created the move_it. If so clone and install from [here](https://github.com/ros-planning/panda_moveit_config). It has an important launch file for the purpose of interfacing with the franka. 
- calibration_toolbox - This is the repository linked above, clone it (do it from [here](https://github.com/hongtaowu67/calibration_toolbox))

## Intrinsic Calibration




