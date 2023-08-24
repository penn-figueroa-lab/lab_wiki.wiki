# Intrinsic Calibration

The repository to be used for this purpose is going to be 
[Repository](https://github.com/hongtaowu67/calibration_toolbox)

We are going to use the Checkerboard for calibration and not aruco markers - however if you want to try with that, please visit the repo linked above

Now the installations
- libfranka and franka_ros - please install them from [here](https://frankaemika.github.io/docs/installation_linux.html)
- ROS wrapper for realsense - install it from the step 1 over [here](https://github.com/IntelRealSense/realsense-ros/tree/ros1-legacy). After installing the realsense - do check the working of the depth stream  using the code
```
roslaunch realsense2_camera demo_pointcloud.launch
```
from [here](https://dev.intelrealsense.com/docs/pointcloud-visualization)