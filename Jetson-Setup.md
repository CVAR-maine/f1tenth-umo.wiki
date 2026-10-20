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

<a id="remote-desktop-over-vnc"></a>

6. Remote Desktop over VNC (optional)

<details>
<summary>Only needed if you want the Jetson's desktop without a monitor. Click to show the setup.</summary>

When you need the GUI (RViz, the network settings in step 10, etc.) without plugging in a monitor, you can view the Jetson's desktop over VNC. The setup below mirrors the real desktop, so a DisplayPort monitor and VNC show the same session, and it keeps working with no monitor attached.

Install x11vnc and set a VNC password (answer `y` to save it):
```
sudo apt install -y x11vnc
x11vnc -storepasswd ~/.vnc/passwd
```

x11vnc can only share an Xorg session, not Wayland, and it needs a logged-in desktop to share. Enable auto-login on Xorg by editing "/etc/gdm3/custom.conf" so the `[daemon]` section reads:
```
[daemon]
AutomaticLoginEnable=true
AutomaticLogin=your-user
WaylandEnable=false
```

Create a user service that starts x11vnc with the desktop session. It only listens on localhost, so it is reached through an SSH tunnel rather than exposed on the network:
```
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/x11vnc.service <<'EOF'
[Unit]
Description=x11vnc mirror of the physical desktop
After=graphical-session.target
PartOf=graphical-session.target

[Service]
ExecStart=/usr/bin/x11vnc -rfbauth %h/.vnc/passwd -rfbport 5900 -localhost -forever -shared -noxdamage -repeat -xrandr
Restart=on-failure
RestartSec=3

[Install]
WantedBy=graphical-session.target
EOF
systemctl --user daemon-reload
systemctl --user enable x11vnc
```

With no monitor attached, the Jetson falls back to a 640x480 screen and GNOME draws nothing, so VNC shows only black. DisplayPort dummy plugs/emulators were not detected by our Orin, so instead we tell the NVIDIA driver that a monitor is always connected to the DisplayPort output (`DFP-0`), and give it that monitor's EDID (the description a monitor reports about itself).

Use the EDID of the monitor you actually plug in. With the monitor connected (through the adapter, if you use one), copy its EDID:
```
sudo cp /sys/class/drm/card*-DP-*/edid /etc/X11/monitor-edid.bin
```
This matters if you use a DisplayPort-to-HDMI adapter. We first tried a generic 1080p EDID: headless VNC worked, but the HDMI monitor went blank, because the driver sent a native DisplayPort signal that the passive adapter could not convert. The monitor's real EDID, read through the adapter, includes its HDMI section, so both the monitor and headless VNC work, at the monitor's native resolution.

If you will never attach a monitor (or only use native DisplayPort ones), you can generate a generic 1080p EDID instead:
```
python3 - <<'EOF'
e = bytes.fromhex(
 "00FFFFFFFFFFFF0031D800000000000001" "1E010380351E780AEE91A3544C99260F5054210800"
 "D1C081C0010101010101010101010101"
 "023A801871382D40582C4500132A2100001E"
 "000000FD00324B1E5311000A202020202020"
 "000000FC005669727475616C44500A202020"
 "000000100000000000000000000000000000" "00")
open("/tmp/edid-1080p.bin", "wb").write(e + bytes([(-sum(e)) % 256]))
EOF
sudo install -m 644 /tmp/edid-1080p.bin /etc/X11/monitor-edid.bin
```

Then back up "/etc/X11/xorg.conf" and add the last two options to its `Device` section:
```
Section "Device"
    Identifier  "Tegra0"
    Driver      "nvidia"
    Option      "AllowEmptyInitialConfiguration" "true"
    Option      "ConnectedMonitor" "DFP-0"
    Option      "CustomEDID" "DFP-0:/etc/X11/monitor-edid.bin"
EndSection
```

Reboot. The board should log in on its own and `DISPLAY=:0 xrandr` should show `DP-0 connected primary` at the monitor's resolution (1920x1080 for the generic EDID). To connect from your computer, open a tunnel and point a VNC viewer (e.g. TigerVNC: `sudo apt install tigervnc-viewer`) at it:
```
ssh -L 5900:localhost:5900 your-user@your-board-ip -N &
vncviewer localhost::5900
```

A monitor plugged into the DisplayPort shows the same desktop as VNC. The driver always uses the EDID in "/etc/X11/monitor-edid.bin", so if you switch to a different monitor, copy its EDID as above and reboot. To undo the forced monitor, remove the two options from "/etc/X11/xorg.conf" and reboot.

</details>

7. Installing ROS

Follow the [official ROS2 humble docs](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) to get ROS2 setup on the racer. At the install step, you can chose the ROS-Base Install (Bare Bones), as it is sufficient for working with the racer.

8. Installing rosdep

Rosdep is required to install driver stack dependencies. The [rosdep docs](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Install-Binary.html#installing-and-initializing-rosdep) should be followed to do this.

9. Setting up udev rules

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

10. Setting up Lidar connection

The Hokuyo 10LX connects to the Jetson via ethernet. It is this necessary to configure a static connection to it so it can be used.

Open "Network Configuration" in the Linux GUI. In the IPv4 tab, add a connection to "eth0" with an IP address of "192.168.0.15", a subnet mask of "255.255.255.0", and a gateway of "192.168.0.10". Save the connection as "Hokuyo". This can then be verified by attempting to ping 192.168.0.10.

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
