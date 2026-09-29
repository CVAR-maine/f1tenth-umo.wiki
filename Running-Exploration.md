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
* Run `set_drive.sh 0.4 2.0` to attempt to drive forwards.
* If the car veers to the left, the offset must be raised. If the car veers to the right, the offset must be lowered.
* The offset can be set with `set_offset.sh <value>`

4. Start the stack

The stack can be started without causing the racer to move so checks can be performed.
```
./run-exploration.sh --no-drive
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

5. Starting Exploration

Running the following will run exploration on the racer with tmux attached to it.
```
./run_exploration.sh --attach
```
To stop the racer, run:
```
./run_exploration.sh --kill
```