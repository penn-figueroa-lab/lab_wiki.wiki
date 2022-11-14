Adapted from [Franka Doc] (https://frankaemika.github.io/docs/installation_linux.html#setting-up-the-real-time-kernel)
## Dependencies and Preparations

Install dependencies
```
sudo apt-get install build-essential bc curl ca-certificates gnupg2 libssl-dev lsb-release libelf-dev bison flex dwarves zstd libncurses-dev
```

Determine what generic kernel version you currently have
```
uname -r
```

Download the source files. First, select the version that is the closest to your current version from last step (If you have 5.13.0, you can choose 5.13.1, etc.). Fill in the ```xx``` placeholder.
```
curl -SLO https://www.kernel.org/pub/linux/kernel/v5.x/linux-5.xx.xx.tar.xz
curl -SLO https://www.kernel.org/pub/linux/kernel/v5.x/linux-5.xx.xx.tar.sign
curl -SLO https://www.kernel.org/pub/linux/kernel/projects/rt/5.xx/patch-5.xx.1-rt20.patch.xz
curl -SLO https://www.kernel.org/pub/linux/kernel/projects/rt/5.xx/patch-5.xx.1-rt20.patch.sign
```

Decompress them
```
xz -d *.xz
```

## Compiling (Important difference from the Franka Doc!)

Extract source code and apply the patch
```
tar xf linux-*.tar
cd linux-*/
patch -p1 < ../patch-*.patch
```

Copy current ```.config``` as the default for the new kernel
```
cp -v /boot/config-$(uname -r) .config
```

Bring up the config menu with
```
make olddefconfig
make menuconfig
```

After seeing a GUI, navigate it with arrow key and enter. Follow the steps
```
General Setup -> Preemption Model -> Fully Preemptible Kernel (Real-Time)
```
Use ESC to return to the previous menu, then
```
Cryptographic API -> Certificates for signature checking (at the very bottom of the list) -> Provide system-wide ring of trusted keys -> Additional X.509 keys for default system keyring
```
Remove the “debian/canonical-certs.pem” from the prompt and press Ok. Save this configuration to .config and exit the GUI.

<b>Important!</b>  
In the current directory, open ```.config``` with your editor.  
- Change CONFIG_SYSTEM_TRUSTED_KEYS to ""  
- Change CONFIG_SYSTEM_REVOCATION_KEYS to ""  

Compile the kernel, this will take a while. Take a break and sip a cup of coffee, please.
```
make -j$(nproc) deb-pkg
```

## Installation
You are ready to install the kernel
```
sudo dpkg -i ../linux-headers-*.deb ../linux-image-*.deb
```

## Verifying
Restart the computer, open the Grub boot menu (pressing Esc after the startup the screen), and choose the kernel with ```RT```

After restarting, check ```uname -a```, you should see that it contains the string ```PREEMPT RT```

## Post-Installation Config
Add user group
```
sudo addgroup realtime
sudo usermod -a -G realtime $(whoami)
```

For Franka, add limits to the realtime group in ```/etc/security/limits.conf```
```
@realtime soft rtprio 99
@realtime soft priority 99
@realtime soft memlock 102400
@realtime hard rtprio 99
@realtime hard priority 99
@realtime hard memlock 102400
```
