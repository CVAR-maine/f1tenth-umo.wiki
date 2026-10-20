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

<a id="wireguard-vpn"></a>

12. WireGuard VPN to your computer (optional)

The racer's WiFi address can change, and on a shared lab or campus network your computer and the racer are often on different subnets that only sometimes route to each other, so SSH and ROS keep dropping. A WireGuard VPN gives each machine a fixed private address (racer `10.0.0.2`, computer `10.0.0.3`) that stays the same on any network, and encrypts the traffic. The racer listens; your computer dials in, so this works even when your computer is behind NAT.

WireGuard only encrypts; it does not find the other machine for you. Your computer must be able to reach the racer's WiFi address on UDP port 51820. Check that first, with no WireGuard installed yet:
```
# on the racer: wait for one packet on UDP 51820
python3 -c "import socket;s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM);s.bind(('0.0.0.0',51820));print(s.recvfrom(100))"

# on your computer: send one
python3 -c "import socket;socket.socket(socket.AF_INET,socket.SOCK_DGRAM).sendto(b'hello',('your-board-ip',51820))"
```
If the racer prints `(b'hello', ...)`, the network is fine. If not, the network blocks UDP between the two, and a relayed VPN such as Tailscale (also WireGuard underneath) is the easier option.

Install WireGuard. The Jetson's L4T kernel is built without the WireGuard module (`zcat /proc/config.gz | grep WIREGUARD` shows `# CONFIG_WIREGUARD is not set`), so the racer also needs `wireguard-go`, the userspace version:
```
# on the racer
sudo apt install -y wireguard-tools wireguard-go
# on your computer (Ubuntu)
sudo apt install -y wireguard-tools
```

Create a key pair on each machine. The private key never leaves the machine it was made on; only the public keys are exchanged:
```
mkdir -p ~/.config/wg && cd ~/.config/wg
umask 077
wg genkey > private.key
wg pubkey < private.key > public.key
cat public.key      # give this to the other machine
```

On the racer, create "/etc/wireguard/wg0.conf" (the racer listens):
```
[Interface]
Address = 10.0.0.2/24
PrivateKey = <racer private.key>
ListenPort = 51820

[Peer]
# your computer
PublicKey = <computer public.key>
AllowedIPs = 10.0.0.3/32
PersistentKeepalive = 25
```

On your computer, create "/etc/wireguard/wg0.conf" (your computer dials the racer):
```
[Interface]
Address = 10.0.0.3/24
PrivateKey = <computer private.key>

[Peer]
# racer
PublicKey = <racer public.key>
AllowedIPs = 10.0.0.2/32
Endpoint = your-board-ip:51820
PersistentKeepalive = 25
```
`PersistentKeepalive` sends a packet every 25 s so the router in between keeps the path open. Make both files readable only by root: `sudo chmod 600 /etc/wireguard/wg0.conf`.

On the racer, `wg-quick` is meant to fall back to `wireguard-go` when the kernel module is missing, but Ubuntu's package installs that program as `/usr/bin/wireguard`, not `wireguard-go`, so the fallback never happens and the service fails with `Error: Unknown device type`. Tell `wg-quick` the real name, then start the tunnel at every boot:
```
sudo mkdir -p /etc/systemd/system/wg-quick@wg0.service.d
sudo tee /etc/systemd/system/wg-quick@wg0.service.d/userspace.conf <<'EOF'
[Service]
Environment=WG_QUICK_USERSPACE_IMPLEMENTATION=wireguard
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now wg-quick@wg0
sudo wg show                  # interface wg0, listening port 51820
```

On your computer, bring the tunnel up and test it:
```
sudo wg-quick up wg0
ping 10.0.0.2
ssh your-user@10.0.0.2
```
To start it at boot as well: `sudo systemctl enable wg-quick@wg0`. A short alias saves typing; add to "~/.ssh/config" on your computer:
```
Host racer
    HostName 10.0.0.2
    User your-user
```

If the racer's WiFi address changes, edit `Endpoint` on your computer and run `sudo wg-quick down wg0 && sudo wg-quick up wg0`. Nothing changes on the racer.

**ROS 2 over the VPN.** WireGuard does not carry multicast, which is how ROS 2 nodes normally find each other, so over the tunnel `ros2 topic list` on your computer shows nothing from the racer even though SSH works. Switch both machines to Cyclone DDS and list the peers explicitly:
```
sudo apt install -y ros-humble-rmw-cyclonedds-cpp
```
Save this as "~/.config/wg/cyclonedds.xml" on both machines:
```
<?xml version="1.0" encoding="UTF-8" ?>
<CycloneDDS xmlns="https://cdds.io/config">
  <Domain id="any">
    <General>
      <Interfaces>
        <NetworkInterface name="wg0"/>
      </Interfaces>
      <AllowMulticast>false</AllowMulticast>
    </General>
    <Discovery>
      <Peers>
        <Peer address="10.0.0.2"/>
        <Peer address="10.0.0.3"/>
      </Peers>
      <ParticipantIndex>auto</ParticipantIndex>
      <MaxAutoParticipantIndex>120</MaxAutoParticipantIndex>
    </Discovery>
  </Domain>
</CycloneDDS>
```
and use these settings in every shell that runs ROS, on both machines, in place of `ROS_LOCALHOST_ONLY=1`:
```
export ROS_DOMAIN_ID=42
export ROS_LOCALHOST_ONLY=0
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI=file://$HOME/.config/wg/cyclonedds.xml
```
Two details matter:
* `MaxAutoParticipantIndex` must be raised. Cyclone's default allows only 9 ROS processes per machine, and the exploration stack runs about 30.
* Using only `wg0` still keeps other machines' ROS traffic on the lab network away from the racer, which is why the exploration stack uses `ROS_LOCALHOST_ONLY=1` (see [[Running Exploration | Running-Exploration]]). Every ROS process on the racer must use the same settings, including the stop command and any safety watchdog, or they will not see each other.

Test with the demo nodes: run `ros2 run demo_nodes_cpp talker` on the racer and `ros2 topic echo /chatter` on your computer. With the stack running, RViz on your computer then shows the racer's map, costmaps and laser scan live, with no VNC. Our computer runs Ubuntu 24.04, which has no ROS 2 Humble packages, so we run RViz from the `osrf/ros:humble-desktop` Docker image with `--network host` (so it sees `wg0`), Cyclone DDS installed, and the X display passed through (`-e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix`, after `xhost +local:docker`). Use Humble on both ends: other versions such as Jazzy may show some topics, but actions and services across versions are not reliable.

To confirm a dropout is the network and not the racer: if `ping 10.0.0.2` fails but `ping your-board-ip` works, restart the tunnel on your computer; if both fail, the racer is off, out of WiFi range, or out of battery.
