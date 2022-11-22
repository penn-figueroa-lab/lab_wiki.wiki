## PC Setup 
If you are using one of the lab PCs the realtime kernel is already installed, make sure to select the RT kernel from the GRUB Menu. Otherwise if you are controlling the franka from your own PC follow the RT kernel installation instructions in [Real Time Kernel Patch in Ubuntu](https://github.com/penn-figueroa-lab/lab_wiki/wiki/Real-Time-Kernel-Patch-in-Ubuntu) reference page. 

  * RT Kernel patch for Ubuntu 20 is already installed in ``figueroa-lab1`` and ``figueroa-lab2`` PCs. To check if you are in the RT Kernel patch type ``uname -r`` and you should see the version similar too ``5.13.1-rt1``
  * Make sure the CPU frequency is set to "performance" you can check this with ``cpufreq-info`` or graphically using ``indicator-cpufreq``. Both commands can be install by ``sudo apt install ***``.
--- 

## Control Library Installation and Testing

### Step 1: libfranka 
The first step is to install [libfranka](https://github.com/frankaemika/libfranka) C++ library. 
* Recommended installation/compilation from source, follow instructions [here](https://frankaemika.github.io/docs/installation_linux.html). 
* Install this library OUTSIDE of your ``catkin_workspace``.
* Once you have finished compilation **follow the steps below** to check the hardware and library are setup correctly:

 1. Make sure PC is booted in Ubuntu 20 RT kernel [5.13.1-rt10]
 2. Make sure CPU Operation Mode is set to “Performance” (See PC Setup)
 3. Make sure Ethernet IP is set to 172.16.0.1
 4. Login to Desk Web Application 172.16.0.2 with Google Chrome
 5. Lock and Unlock Joints
 6. To run a program, lights must be ***BLUE***! Indicating “Ready” mode in desk app (this is activated with physical button). Franka Research 3 lights must be ***GREEN*** and Desk App in "Execution" mode. 
 7. Click "Activate FCI" in Desk App.
 8. Test that driver is working, run one of the libfranka C++ examples in ``~/code/libfranka/build/examples/``:
     * To perform a communication test (robot will move to an initial configuration):
``./communication_test 172.16.0.2``.   
     * To move the elbow while keeping a static end-effector pose: ``./generate_elbow_motion 172.16.0.2``.   
     * To move the end-effector in a circular motion with joint impedance controller: ``./joint_impedance_control 172.16.0.2``.   

### Step 2: franka_ros
Next step, install [franka_ros](https://github.com/frankaemika/franka_ros) which is the ROS wrapper for libfranka. 
* Recommended installation from source, follow instructions [here](https://frankaemika.github.io/docs/installation_linux.html)
* Once you have finished compilation **follow the steps 1-7 above** and test the ROS interface running the examples below:
 8. Test that libfranka+franka_ros is working, run one of :
    * To perform a communication test (robot will move to an initial configuration):
``./communication_test 172.16.0.2``.   
    * To move the elbow while keeping a static end-effector pose: ``./generate_elbow_motion 172.16.0.2``.   
    * To move the end-effector in a circular motion with joint impedance controller: ``./joint_impedance_control 172.16.0.2``.   