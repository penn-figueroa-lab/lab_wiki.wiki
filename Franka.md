**PC Setup**  
If you are using one of the lab PCs the realtime kernel is already installed, make sure to select the RT kernel from the GRUB Menu. Otherwise if you are controlling the franka from your own PC follow the RT kernel installation instructions in [Real Time Kernel Patch in Ubuntu](https://github.com/penn-figueroa-lab/lab_wiki/wiki/Real-Time-Kernel-Patch-in-Ubuntu) reference page. 

  * RT Kernel patch for Ubuntu 20 is already installed in ``figueroa-lab1`` and ``figueroa-lab2`` PCs. To check if you are in the RT Kernel patch type ``uname -r`` and you should see the version similar too ``5.13.1-rt1``
  * Make sure the CPU frequency is set to "performance" you can check this with ``cpufreq-info`` or graphically using ``indicator-cpufreq``. Both commands can be install by ``sudo apt install ***``.

**Control Library Installation and Testing**

***Step 1: Libfranka***  
The first step is to install [libfranka](https://github.com/frankaemika/libfranka) C++ library. 
* Recommended installation/compilation from source, follow instructions [here](https://frankaemika.github.io/docs/installation_linux.html). * Install this library OUTSIDE of your ``catkin_workspace``.


2. Next step, install [franka_ros](https://github.com/frankaemika/franka_ros) which is the ROS wrapper for libfranka. Recommended installation from source, follow instructions [here](https://frankaemika.github.io/docs/installation_linux.html)