# Running Exploration

You need the [Jetson setup](Jetson-Setup) done first, including the [F1TENTH driver stack](Jetson-Setup#driver-stack) in `~/f1tenth_ws`.

1. Install required packages and the code

Nav2, SLAM Toolbox and `robot_localization` run the stack; tmux, SciPy and Matplotlib are used by the launcher and the explorer.
```
sudo apt update
sudo apt install -y ros-humble-navigation2 ros-humble-nav2-bringup \
                    ros-humble-slam-toolbox ros-humble-robot-localization \
                    tmux python3-scipy python3-matplotlib

# should now report ~30 packages
ros2 pkg list | grep -c nav2
```

Clone [this repo](https://github.com/StepLogic/f1tenth-umo) on the racer. The scripts expect the exploration folder at `~/f1tenth_exploration`, so link it there; every command below runs from that folder.
```
git clone https://github.com/StepLogic/f1tenth-umo.git ~/f1tenth-umo
ln -s ~/f1tenth-umo/f1tenth_exploration ~/f1tenth_exploration
cd ~/f1tenth_exploration
```

2. Determining servo limits

* Clear a distance of at least 3m.
* From the `f1tenth_exploration` folder, run `./drive_fwd.sh 0.4 2.0` to drive forwards at 0.4 m/s for 2 s.
* If the car veers to the left, the offset must be raised. If the car veers to the right, the offset must be lowered.
* The offset can be set with `./set_offset.sh <value>`

3. Start the stack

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

4. Starting Exploration

**Safety:** the racer drives itself through space it has not mapped yet. Put it on the ground in a flat, enclosed area with no stairs, drop-offs or cables, and stay with it. The joystick is the e-stop: holding the deadman button (LB, button 4) gives the joystick priority over Nav2, so with the stick left centred the car stops. Do not push the stick while holding it, since manual control is scaled far above Nav2's speed cap. This only works while the joystick is connected and the stack is running, so check it is paired (`ls /dev/input/js*`) before every run.

Speed is capped in two independent places: `desired_linear_vel` (0.4 m/s) in `nav2_params.yaml` and `max_speed` (0.6 m/s) in `cmd_vel_to_ackermann.py`. Lower both to slow the car; lowering one alone is not a cap. The bridge also raises any non-zero command to 0.45 m/s, because the motor does not turn below about 0.45 m/s and the car would otherwise sit still while Nav2 thinks it is driving.

Running the following will run exploration on the racer with tmux attached to it.
```
./run_exploration.sh --attach
```
The session has one window each for the hardware bringup, the stack (EKF, SLAM Toolbox, Nav2), the explorer, a bag of every topic and map snapshots. Detach with `Ctrl-b d`; the run keeps going.

To stop the racer, run:
```
./run_exploration.sh --kill
```
Save the map before you kill the stack if you want to keep it:
```
ros2 run nav2_map_server map_saver_cli -f ~/maps/run_$(date +%Y%m%d_%H%M%S)
```

5. How the explorer picks goals

`frontier_explorer.py` re-plans once a second. A *frontier* is the edge between mapped free space and unknown space; driving to it lets the lidar see past it. Every rule below exists because a run on this car failed without it.

* **Only frontiers the car fits through.** It keeps free cells at least 0.15 m (half the car's width) from anything that is not free, then grows them back by the same amount. Thin free streaks painted by lidar beams slipping through gaps drop out, so the car does not chase frontiers behind walls.
* **One goal per frontier cluster, centred in the space.** The goal starts at the nearest frontier cell at least 0.8 m away and outside the car's turning circles (0.94 m radius at full lock). It is then moved up to 1.3 m sideways to where it is furthest from the walls, so the car drives down the middle of a hallway instead of 0.3 m off the wall. It never moves more than 0.3 m back toward the car.
* **Ranked by the real drive, not the straight line.** The top five candidates are planned with Nav2 (Hybrid-A*, within a 3 s budget). Each is scored by the planned path length (reverse metres count double, since there is no rear lidar), minus a small bonus for bigger frontiers, plus a penalty for turning away from the car's heading, plus a penalty for places it has already spent time or already tried. A frontier just through a wall looks 1 m away but can be a 10 m drive.
* **Failed goals are blacklisted, carefully.** A goal Nav2 aborts is blocked within 0.4 m for 30 s, and for good after two aborts. If *every* candidate fails to plan, the problem is where the car is, not the goals, so nothing is blacklisted and the car first nudges 0.3 m forward or back instead.
* **Goals are given up on.** While driving, a goal is dropped once the lidar has seen past it, cancelled if its cell becomes an obstacle, and abandoned after 100 loop steps (100 s), or sooner when Nav2's distance remaining along the path has not dropped by 0.3 m in 20 s. The explorer then picks again from a fresh frontier list.
* **Stuck recovery.** If the car moved less than 0.5 m in 20 s, or three goals failed in a row, it ignores heading and picks candidates at random (unvisited ones more likely). If none plans, it drives to the most open floor 2 to 3.5 m away.

The SLAM map uses 5 cm cells and updates every second, with a scan added every 0.2 m or 0.17 rad of movement, so the frontiers keep up with the car. SLAM adds no scans while the car is parked, so the map at the start of a run is little more than the first scan.

The explorer prints why it chose or rejected each goal in its tmux window. To watch the run from your computer in RViz, see [Jetson Setup step 12](Jetson-Setup#wireguard-vpn).

6. Tuning

All explorer settings are ROS parameters declared near the top of `frontier_explorer.py`, each with a comment on why it has its value. The ones you are most likely to change:

| Parameter | Default | Effect |
|---|---|---|
| `clearance` | 0.15 m | Half-width the car needs; narrower gaps are ignored |
| `min_cluster_size` | 6 cells | Smaller frontiers are ignored |
| `max_goal_distance` | 6.0 m | Frontiers further away are ignored |
| `heading_weight` | 3.0 | How strongly frontiers ahead of the car are preferred |
| `center_radius` | 1.3 m | How far a goal may move to the middle of the space; 0 turns centring off |
| `path_scoring` | true | Rank by planned path length instead of straight-line distance |
| `goal_timeout_steps` | 100 | Loop steps (1 s each) before a goal is abandoned |
| `no_progress_time` / `no_progress_distance` | 20 s / 0.3 m | Abandon a goal sooner when the car is not getting closer |
| `blacklist_radius` / `blacklist_duration` | 0.4 m / 30 s | Area and time a failed goal is blocked |
| `dry_run` | false | Do everything except send goals, for testing with the car still |

The goal counts as reached within 0.30 m at any heading (`xy_goal_tolerance` and `yaw_goal_tolerance` in `nav2_params.yaml`). A tight heading tolerance made the car shuffle back and forth near each goal.

7. Relevant files

All in the `f1tenth_exploration` folder:

| File | What it does |
|---|---|
| `run_exploration.sh` | Starts the tmux session (`--attach`, `--no-drive`, `--kill`) |
| `ros_net.sh` | Picks the DDS settings: loopback only, or the WireGuard tunnel |
| `exploration_launch.py` | IMU conditioner, EKF, SLAM Toolbox, Nav2 and the cmd_vel bridge |
| `frontier_explorer.py` | Picks frontier goals and sends them to Nav2 |
| `cmd_vel_to_ackermann.py` | Turns Nav2's velocity commands into steering and speed, with the speed cap and floor |
| `nav2_params.yaml` | Costmaps, Hybrid-A* planner, controller, goal tolerances |
| `slam_params.yaml` | SLAM Toolbox: 5 cm cells, update rate |
| `ekf.yaml`, `vesc_ekf.yaml` | Odometry fusion and VESC odometry settings |
| `exploration_bt.xml` | Nav2 behaviour tree, including recoveries |
| `wait_for_tf.py` | Waits for a transform; used before Nav2 starts |
| `drive_fwd.sh`, `set_offset.sh` | Steering trim (step 2) |

8. Troubleshooting

Click an issue to see its cause and fix.

<details>
<summary><b>Nodes fail to start with <code>open_and_lock_file failed</code> (Fast DDS shared memory)</b></summary>

**Cause:** something once ran ROS as root and left shared-memory lock files your user cannot open.

**Fix:** stop the stack, then clear them:
```
sudo rm -f /dev/shm/fastrtps_*
```
Do not run ROS with `sudo` again.
</details>

<details>
<summary><b>Every node spams <code>sequence size exceeds remaining buffer</code>, or the costmaps never arrive</b></summary>

**Cause:** another machine on the network is publishing ROS traffic on the default domain, and every node here is flooded with discovery messages it cannot parse.

**Fix:** keep DDS on loopback and off domain 0. `run_exploration.sh` already does this through `ros_net.sh`; set it yourself in any other terminal on the racer:
```
export ROS_DOMAIN_ID=42
export ROS_LOCALHOST_ONLY=1
```
With loopback only, tools on your computer cannot see the racer's topics. To run RViz on your computer, set up the VPN and Cyclone DDS settings in [Jetson Setup step 12](Jetson-Setup#wireguard-vpn); they replace `ROS_LOCALHOST_ONLY=1` while still keeping other machines' ROS traffic out.
</details>

<details>
<summary><b>The map or costmaps arrive late, partly, or not at all</b></summary>

**Cause:** large messages exceed the 64 kB UDP datagram size and the default socket buffers, so fragments get dropped.

**Fix:** raise the limits once on the racer (they persist across reboots):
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
</details>

<details>
<summary><b>Nav2 rejects goals, or there is no <code>odom</code> transform after start-up</b></summary>

**Cause:** the VESC driver publishes no odometry until it has received at least one steering command.

**Fix:** none needed with the launcher: the cmd_vel bridge sends one stationary command at start-up, and Nav2 waits for the `odom -> base_link` transform (`wait_for_tf.py`). If you start the nodes by hand, publish one zero `/drive` command first.
</details>

<details>
<summary><b>The car sits still while Nav2 says it is driving</b></summary>

**Cause:** the motor does not start below about 0.45 m/s (roughly 1000 eRPM), and Nav2 slows right down near goals and obstacles.

**Fix:** `cmd_vel_to_ackermann.py` raises any non-zero speed to `min_move_speed` (0.45 m/s). If your motor needs more, find its threshold with `speed_threshold.py` and raise that value.
</details>

<details>
<summary><b>The car drives backwards when it should drive forwards</b></summary>

**Cause:** the sign of `speed_to_erpm_gain` does not match how the motor is wired. On our car it must be negative (−4614), in `vesc_ekf.yaml`.

**Fix:** flip the sign. Check the direction with the lidar (the range ahead should shrink), not with odometry, because odometry flips sign together with the command.
</details>

<details>
<summary><b>The car shuffles back and forth near a goal, or hugs a wall</b></summary>

**Cause:** a tight heading tolerance makes an Ackermann car three-point-turn at every goal, and frontier cells sit right against walls.

**Fix:** keep `yaw_goal_tolerance: 3.14` (any heading) and `xy_goal_tolerance: 0.30` in `nav2_params.yaml`, and goal centring on (`center_radius` above 0). See steps 5 and 6.
</details>

<details>
<summary><b>The planner reports <code>Starting point in lethal space</code></b></summary>

**Cause:** the car is within a few centimetres of a wall, so its own cell is lethal in the planner's costmap.

**Fix:** the explorer detects this and nudges the car 0.3 m forward or back before planning again. If it keeps happening, stop the run and move the car away from the wall.
</details>

<details>
<summary><b>SSH freezes mid-run, or <code>pkill -f</code> kills your SSH session</b></summary>

**Cause:** out of WiFi range, SSH freezes. Over SSH, `pkill -f name` and `pgrep -f name` also match the SSH command line itself, so they kill your own session or report a process that is not running.

**Fix:** stay within WiFi range and keep the joystick (the e-stop) in hand. Find processes with `ps aux | grep "[n]ame"` (the brackets stop grep matching itself), or kill by PID.
</details>
