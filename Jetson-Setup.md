
The Jetson software is already installed. Consider running to update apt packages

```sudo apt update```

Install nano

```sudo apt install nano```


1. Connect via SSH

You will primarily interact with the racer over a remote connection. SSH is convenient and usually sufficient, but you can configure a remote desktop if needed. 
```
ssh your-user@your-board-ip
```

<a id="remote-desktop-over-vnc"></a>

3. Installing ROS

Follow the [official ROS2 humble docs](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) to get ROS2 setup on the racer. At the install step, you can choose the ROS-Base Install (Bare Bones), as it is sufficient for working with the racer.

4. Installing rosdep

Rosdep is required to install driver stack dependencies. The [rosdep docs](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Install-Binary.html#installing-and-initializing-rosdep) should be followed to do this.

5. Setting up udev rules for VESC

Since the VESC is connected via USB, it may not reliably appear as the same device to Ubuntu.
Thus, it is necessary to create the following udev rule in the file "/etc/udev/rules.d/99-vesc.rules"

```
sudo nano  /etc/udev/rules.d/99-vesc.rules
```

Copy the line below

```
KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", MODE="0666", GROUP="dialout", SYMLINK+="sensors/vesc"
```

Press CTRL + SHIFT + V  to paste it


The rule must be triggered before it can take effect:

```
sudo udevadm control --reload-rules
sudo udevadm trigger
```

After rebooting the Jetson, the VESC should appear when performing "ls /dev/sensors"

6. Setting up udev rules for Joystick

As above, paste this command

```
sudo nano  /etc/udev/rules.d/99-joypad-f710.rules
```

Copy the line below

```
KERNEL=="js[0-9]*", ACTION=="add", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="c219", SYMLINK+="input/joypad-f710"
```

7. Setting up Lidar connection
(NO GUI)
Over SSH, there is no ui; we have to use NMCLI

nmcli device status  # check for etho or enP8p1s0

# 2. Create the Hokuyo connection (change eth0 in the command below to enP8p1s0) 

sudo nmcli con add type ethernet con-name Hokuyo ifname eth0 \
  ipv4.method manual ipv4.addresses 192.168.0.15/24 ipv4.gateway 192.168.0.10

# 3. Turn it on
sudo nmcli con up Hokuyo

# 4. Check it
ip addr show eth0        # should show 192.168.0.15/24
ping -c 4 192.168.0.10   # the Hokuyo should reply


(GUI)
The Hokuyo 10LX connects to the Jetson via Ethernet. You must configure a static connection so it can be used.

Open "Network Configuration" in the Linux GUI. In the IPv4 tab, add a connection to "eth0" with an IP address of "192.168.0.15", a subnet mask of "255.255.255.0", and a gateway of "192.168.0.10". Save the connection as "Hokuyo". This can then be verified by attempting to ping 192.168.0.10.


First, as root, open /etc/udev/rules.d/99-hokuyo.rules in a text editor to create a new rules file for the Hokuyo. Copy the following rule exactly as it appears below in a single line and save it:

KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="15d1", MODE="0666", GROUP="dialout", SYMLINK+="sensors/hokuyo"

Then open  and add this rule for the joypad:



<a id="driver-stack"></a>



11. Building the F1TENTH driver stack

The [f1tenth_system](https://github.com/f1tenth/f1tenth_system) workspace holds the drivers for the VESC, the Hokuyo lidar and the joystick, and the `ackermann_mux` that lets the joystick override autonomy.
```
mkdir -p ~/f1tenth_ws/src && cd ~/f1tenth_ws/src
git clone -b humble-devel https://github.com/f1tenth/f1tenth_system.git
cd f1tenth_system && git submodule update --init --force --remote
cd ~/f1tenth_ws
rosdep install --from-paths src -i -y
colcon build
echo "source ~/f1tenth_ws/install/setup.bash" >> ~/.bashrc
```
The VESC settings for this car (steering offset, servo limits, motor direction) are not taken from this workspace: exploration starts it with `f1tenth_exploration/vesc_ekf.yaml` from our repo instead.

One edit is needed: in `src/f1tenth_system/f1tenth_stack/config/joy_teleop.yaml`, the `default` mapping publishes zero speed to `teleop` whenever a joystick is connected, which blocks every autonomous command. Change its `topic_name` from `teleop` to `/dev/null_default`, then run `colcon build` again. Holding LB (button 4) still gives manual control and works as the e-stop.

Check it with the car on a stand: `ros2 launch f1tenth_stack bringup_launch.py`, hold LB and move the sticks; the wheels should respond.
