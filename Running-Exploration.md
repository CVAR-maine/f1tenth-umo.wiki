# Running Exploration

Make sure [this repo](https://github.com/le-manchot-UMO/f1tenth-umo) is cloned on the racer. You will need to interact with the contents of the `f1tenth_exploration` folder.

1. Install required packages

Both `Nav2` and `robot_localization` are required to run the explorer.
```
sudo apt update
sudo apt install -y ros-humble-navigation2 ros-humble-nav2-bringup \
                    ros-humble-robot-localization

# should now report ~30 packages
ros2 pkg list | grep -c nav2
```

2. Fix permissions and timeouts

If anything has ever run ROS as root, there will be problems later. Clear out any previous locked files.
```
sudo rm -f /dev/shm/fastrtps_*    # with the stack stopped
```

Prevent network timout issues with topic publishing.
```
# everything runs on the car, so keep DDS on loopback and off domain 0
export ROS_DOMAIN_ID=42
export ROS_LOCALHOST_ONLY=1
```
With loopback only, tools on your computer cannot see the racer's topics. To run RViz on your computer instead, set up the VPN and Cyclone DDS settings in [Jetson Setup step 11](Jetson-Setup#wireguard-vpn); they replace `ROS_LOCALHOST_ONLY=1` while still keeping other machines' ROS traffic out.

The 64 kB UDP datagram limit can be exceeded, so it should be increased.
```
sudo tee /etc/sysctl.d/60-ros2-large-messages.conf <<'EOF'
net.core.rmem_max=2147483647
net.core.rmem_default=2147483647
net.core.wmem_max=2147483647
net.core.wmem_default=2147483647
net.ipv4.ipfrag_time=3
net.ipv4.ipfrag_high_thresh=134217728
EOF
sudo sysctl -p /etc/sysctl.d/60-ros2-large-messages.conf
```

3. Determining servo limits

* Clear a distance of at least 3m.
* From the `f1tenth_exploration` folder, run `./drive_fwd.sh 0.4 2.0` to drive forwards at 0.4 m/s for 2 s.
* If the car veers to the left, the offset must be raised. If the car veers to the right, the offset must be lowered.
* The offset can be set with `./set_offset.sh <value>`

4. Start the stack

The stack can be started without causing the racer to move so checks can be performed.
```
./run_exploration.sh --no-drive
```
Then, run the following to verify that the stack is properly configured.
```
export ROS_DOMAIN_ID=42 ROS_LOCALHOST_ONLY=1
source /opt/ros/humble/setup.bash
source ~/f1tenth_ws/install/setup.bash

# 1. every Nav2 server must report: active [3]
for n in controller_server planner_server behavior_server \
         bt_navigator waypoint_follower; do
  printf "%-20s " $n; ros2 lifecycle get /$n
done

# 2. the transform chain must be unbroken
python3 wait_for_tf.py map base_link 10

# 3. sensors and fusion
ros2 topic hz /scan               # ~40 Hz
ros2 topic hz /imu/data           # ~60 Hz
ros2 topic hz /odometry/filtered  # ~42 Hz
```
When the checks pass, stop the stack before starting exploration (the launcher refuses to start while a session is already running):
```
./run_exploration.sh --kill
```

5. Starting Exploration

**Safety:** the racer drives itself through space it has not mapped yet. Put it on the ground in a flat, enclosed area with no stairs, drop-offs or cables, and stay with it. The joystick is the e-stop: holding the deadman button (LB, button 4) gives the joystick priority over Nav2, so with the stick left centred the car stops. Do not push the stick while holding it, since manual control is scaled far above Nav2's 0.5 m/s cap. This only works while the joystick is connected and the stack is running, so check it is paired (`ls /dev/input/js*`) before every run.

Running the following will run exploration on the racer with tmux attached to it.
```
./run_exploration.sh --attach
```
To stop the racer, run:
```
./run_exploration.sh --kill
```