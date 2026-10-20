# WireGuard VPN (optional)

Set this up after [Jetson Setup](Jetson-Setup) if you want to SSH into the racer and watch it in RViz from your computer over any network. Exploration runs without it.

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
* Using only `wg0` still keeps other machines' ROS traffic on the lab network away from the racer, which is why the exploration stack uses `ROS_LOCALHOST_ONLY=1` (see [[Running Exploration | Running-Exploration]]). Every ROS process on the racer must use the same settings, including the stop command, or they will not see each other.

Test with the demo nodes: run `ros2 run demo_nodes_cpp talker` on the racer and `ros2 topic echo /chatter` on your computer. With the stack running, RViz on your computer then shows the racer's map, costmaps and laser scan live, with no VNC. Our computer runs Ubuntu 24.04, which has no ROS 2 Humble packages, so we run RViz from the `osrf/ros:humble-desktop` Docker image with `--network host` (so it sees `wg0`), Cyclone DDS installed, and the X display passed through (`-e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix`, after `xhost +local:docker`). Use Humble on both ends: other versions such as Jazzy may show some topics, but actions and services across versions are not reliable.

To confirm a dropout is the network and not the racer: if `ping 10.0.0.2` fails but `ping your-board-ip` works, restart the tunnel on your computer; if both fail, the racer is off, out of WiFi range, or out of battery.

The repo's `remote_viz/` folder has this RViz container ready to use (`Dockerfile`, `run_viz.sh` and an RViz layout); see [Files in this Repo](Repo-Files).
