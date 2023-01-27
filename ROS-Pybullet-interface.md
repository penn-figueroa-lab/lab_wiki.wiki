## Installation
Follow installation instructions on the github page: [https://github.com/ros-pybullet/ros_pybullet_interface](https://github.com/ros-pybullet/ros_pybullet_interface). However, it is not recommended to follow the installation guides in the [documentation](https://ros-pybullet.github.io/ros_pybullet_interface/installation.html) since it causes the conflict with the previous method.

## Current known errors
Since this project is pretty new and still being developed, there are the following issues that you can run into while using it:
* The velocity and force/torque controllers do not work. For details, check the following github issue: [https://github.com/ros-pybullet/ros_pybullet_interface/issues/7](https://github.com/ros-pybullet/ros_pybullet_interface/issues/7)


## Evaluations
This interface is already good for visualizing the real robot's current state. Position, velocity, and force/torque controllers are available for simulation. A force/torque sensor is also available. However, extra work is needed to change the interface library to test our algorithms. But since it uses Python mostly, its ease of use will do more than fill the gap with Gazebo.

Things that fall short compared to vanilla Pybullet
* **No separate controllers for different robot joints**: You can only use one of the position, velocity, or force/torque controllers for whole robot joints. You cannot use a velocity controller for the robot body and a position controller for the robot gripper separately. However, since our grippers can be used with all controllers, this will be less problematic.
* **No external constraint generation**: You cannot create joints other than those specified in the URDF file. For example, you cannot create a mimic joint for grippers since Pybullet natively does not support reading a mimic joint from a URDF file.
* **No view rotation with mouse**: It's not possible to interactively change the viewing angle using a mouse. However, zoom-in, zoom-out, and robot-mouse control are possible. Keyboard input is also possible, but it works in a separate program window.
* **No lidar sensor**: Ray testing is not implemented in the interface.
* **No saving world**: Like Gazebo, Pybullet can save objects' information. However, this is not implemented in the interface.

Things that fall short compared to Gazebo
* **Slow speed**: Gazebo is implemented in C++, which is faster than Python. However, Pybullet can also be good enough to run at 50–200 Hz for simulating robots.
* **Less sensors**: Gazebo supports GPS, barometer, sonar, radar, and many other sensors. Pybullet supports only lidar and RGBD.
* **No interactive world setup**: To create a test environment, Gazebo has an interface that allows you to drag and drop objects into the world, whereas Pybullet requires you to set them manually using position and orientation variables.

Things that are better than Gazebo
* **Ease of use**: Since it is based on Python, it is easier to learn and use. It did not take much time for me to setup an environment because it reads raw URDF files, whereas Gazebo requires more effort to make good robot model files. Pybullet can also read raw SDF and MJCF files.
* **Better friction and contact model**: Gazebo uses maximally coordinate rigid bodies, and Pybullet uses Featherstone-articulated rigid bodies. Therefore, for robotics, Pybullet has better-suited and faster calculations for articulating body information. Also, Pybullet uses a better cone friction model compared to the pyramid friction model that others use. Therefore, it is good for multi-contact simulation.
* **Easier integration with other libraries**: There has been a lot of effort to use Pybullet in different places. For example, Kubric is a dataset generator that uses Pybullet to generate a realistic rendering of objects in Blender. You can also get optical flow, surface normals, depth, and segmentation images. Therefore, even though Gazebo and Pybullet are both graphically less realistic, Pybullet has more chance to be improved because of its ease of use.