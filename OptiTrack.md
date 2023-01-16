### Installation and Calibration

Detailed instructions on installation and calibration found in this [google doc](https://docs.google.com/document/d/192-khGHeck0nAmSEJKA8Jq16HayaCueXvWBGjYS1uDU/edit?usp=sharing) written by [Chris Fourie](https://interactive.mit.edu/about/people/chrisf). 

General calibration steps:
1. Aim and focus all cameras, instructions here: [https://docs.optitrack.com/hardware/aiming-and-focusing ](https://docs.optitrack.com/hardware/aiming-and-focusing )  WATCH VIDEO, important instructions start at 1:30min
2. Once cameras are installed we can do the calibration with the wand and the set the ground plane frame, instructions here: [https://docs.optitrack.com/motive/calibration](https://docs.optitrack.com/motive/calibration)

### Data Collection
#### Option 1: Using ROS libraries
There
are two ways to read 6DOF frames/poses of rigid bodies from the Optitrack in ROS, they are both summarized here: https://tuw-cpsg.github.io/tutorials/optitrack-and-ros/
I tested both options, the one that works best is the [VRPN](https://github.com/vrpn/vrpn/wiki) route. The only hassle is installing extra packages (like http://wiki.ros.org/vrpn_client_ros), but it’s not too painful and once that is done, it is VERY straightforward to use.

#### Option 2: Using stand-alone NatNet 4.0 SDK
Optitrack website NatNet 4.0 SDK:
[https://docs.optitrack.com/developer-tools/natnet-sdk/natnet-4.0](https://docs.optitrack.com/developer-tools/natnet-sdk/natnet-4.0)

Example Python interface with NatNet 3.0
https://github.com/mje-nz/python_natnet

