# Jetson Setup

Setting up the Nvidia Jetson involves installing Nvidia Jetpack onto it and configuring Ubuntu to create a development environment appropriate for F1Tenth.

1. Flash the Nvidia Jetson

Use the Nvidia SDK manager with a host machine running Ubuntu to flash Jetpack 6 to the board. This will allow for Jetpack to be installed directly to the NVMe, bypassing the slow SD card storage. See Nvidia website for [official SDK manager flashing guide](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/setup_bsp.html#option-2-nvidia-sdk-manager).

2. Completing Ubuntu setup

Connect the Jetson to a monitor and keyboard/mouse to complete basic initialization of Ubunut. Setup a user, the date/time/timezone, and connect to WiFi. Be sure to find and record the IP address of the board once it connects so you will be able to remotely access the board while the racer drives (using ifconfig in CLI is one way you could do this). 

3. Update Packages

The Jetpack image is not automatically updated. Thus, it is necessary to manually run:
```
sudo apt update
sudo apt full-upgrade
sudo reboot
```

4. Create a Swapfile

The Jetson has limited memory, so it is reccomended to create a swapfile to prevent memory-related errors.
```
sudo fallocate -l 4G /var/swapfile
sudo chmod 600 /var/swapfile
sudo mkswap /var/swapfile
sudo swapon /var/swapfile
sudo bash -c 'echo "/var/swapfile swap swap defaults 0 0" >> /etc/fstab'
```

5. Connect via SSH

You will primarily interact with the racer over a remote connection. SSH is convenient and usually sufficient, but you can of course configure a remote desktop if necessary. 
```
ssh your-user@your-board-ip
```

6. Installing ROS

Follow the [official ROS2 humble docs](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) to get ROS2 setup on the racer. At the install step, you can chose the ROS-Base Install (Bare Bones), as it is sufficient for working with the racer.

7. Installing rosdep

Rosdep is required to install driver stack dependencies. The [rosdep docs](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Install-Binary.html#installing-and-initializing-rosdep) should be followed to do this.

8. Setting up udev rules

Since the VESC is connected via USB, it may not reliably appear as the same device to Ubunut. Thus, it is necessary to create the following udev rule in the file "/etc/udev/rules.d/99-vesc.rules"
```
KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", MODE="0666", GROUP="dialout", SYMLINK+="sensors/vesc"
```

The rule must be triggered before it can take effect:
```
sudo udevadm control --reload-rules
sudo udevadm trigger
```

After rebooting the Jetson, the VESC should appear when performing "ls /dev/sensors"

9. Setting up Lidar connection

The Hokuyo 10LX connects to the Jetson via ethernet. It is this necessary to configure a static connection to it so it can be used.

Open "Network Configuration" in the Linux GUI. In the IPv4 tab, add a connection to "eth0" with an IP address of "192.168.0.15", a subnet mask of "255.255.255.0", and a gateway of "192.168.0.10". Save the connection as "Hokuyo". This can then be verified by attempting to ping 192.168.0.10.