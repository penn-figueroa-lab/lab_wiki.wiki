### Installation and Calibration

Detailed instructions on installation and calibration found in this [google doc](https://docs.google.com/document/d/192-khGHeck0nAmSEJKA8Jq16HayaCueXvWBGjYS1uDU/edit?usp=sharing) written by [Chris Fourie](https://interactive.mit.edu/about/people/chrisf). 

General calibration steps:
1. Aim and focus all cameras, instructions here: [https://docs.optitrack.com/hardware/aiming-and-focusing ](https://docs.optitrack.com/hardware/aiming-and-focusing )  WATCH VIDEO, important instructions start at 1:30min
2. Once cameras are installed we can do the calibration with the wand and the set the ground plane frame, instructions here: [https://docs.optitrack.com/motive/calibration](https://docs.optitrack.com/motive/calibration)

### Data Collection
#### Option 1: Using ROS libraries (for Linux)
One way to get tracking data from a Linux computer is to have a local connection with the Windows computer that has Optitrack installed and use ROS as a client. To do so, you first have to connect them with Ethernet wires. However, you should not connect the wire to the same port as Optitrack's cameras since it will create errors later on. If you do not have enough Ethernet ports, use WiFi instead. However, both computers have to be connected to the same WiFi router.

There are three ways to read 6DOF frames/poses of rigid bodies from the Optitrack in ROS: [mocap_optitrack](http://wiki.ros.org/mocap_optitrack), [vrpn_client_ros](http://wiki.ros.org/vrpn_client_ros), and [natnet_ros_cpp](https://github.com/L2S-lab/natnet_ros_cpp). The first two are summarized here: https://tuw-cpsg.github.io/tutorials/optitrack-and-ros/, and the other one is summarized here: https://github.com/L2S-lab/natnet_ros_cpp

We have tested all options, and everything works well EXCEPT mocap_optitrack. For the general cases, [VRPN](https://github.com/vrpn/vrpn/wiki) route works well and only have to install few extra packages (like http://wiki.ros.org/vrpn_client_ros). However, it has to specify every rigid body's name in its configuration file in a certain way, which can be bothersome if you have multiple objects. If so, we recommend you to use [natnet_ros_cpp](https://github.com/L2S-lab/natnet_ros_cpp). It is only supported for ROS Noetic and below, but you only need to clone the repository in the source folder and compile it. When you launch the program, it automatically detects all rigid bodies. And it also supports point tracking for trackers that are not in rigid bodies. However, for point tracking, you have to name every point in the inital.yaml file like the VRPN method.

One good practice for setting these things is to use manual IP addresses for both Windows and Linux computers so that they do not change every time. And also turn off all firewalls. You can easily do that in the WiFi/Ethernet settings. And the way to check the IP addresses is to use command "ipconfig" in Windows's terminal and check IPv4 of the "Ethernet" or "Wi-Fi" part that is not Optitrack's Ethernet, and to use command "ifconfig" in Linux's terminal and check IPv4 of the "eth0"/"enp4s0" or "wl01" part.

For ROS2, check [MOCAP4ROS2](https://github.com/MOCAP4ROS2-Project)

#### Option 2: Using stand-alone NatNet 4.0 SDK (for Windows and Matlab)
This is the method for collecting data on the Windows computer that Optitrack cameras are connected to, or Matlab on a Linux computer. The NatNet SDK is the recommended way to use it for data porting. However, Python is not fully supported, whereas C++ and Matlab are. If you want to use Python, we recommend that you download the NatNet SDK example files, which have Python examples in them, and modify them. It is possible to modify it by using global variables.

Optitrack website NatNet 4.0 SDK:
[https://docs.optitrack.com/developer-tools/natnet-sdk/natnet-4.0](https://docs.optitrack.com/developer-tools/natnet-sdk/natnet-4.0)

Example Python interface with NatNet 3.0
https://github.com/mje-nz/python_natnet

For offline data collection, use Optitrack Motive's native recording option. It supports recording, replay, and export functions. You can export the data into many different formats, including CSV.
