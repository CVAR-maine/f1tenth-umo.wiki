# Files in this Repo

[This repo](https://github.com/StepLogic/f1tenth-umo) contains the code needed to run real-time exploration on the racer.

## `config`

| File | What it is |
|---|---|
| `vesc6_upenn_foc.xml` | Prewritten VESC motor configuration (see [VESC Setup](VESC-Setup)) |
| `BOM.xlsx` | Every part needed to build the car (see [BOM](BOM)) |
| `wireguard/wg0-car.conf.example`, `wireguard/wg0-computer.conf.example` | WireGuard configs for the racer and your computer, with placeholders for the keys (see [Jetson Setup step 11](Jetson-Setup#wireguard-vpn)) |

## `f1tenth_exploration`

Everything for autonomous exploration. It runs on the racer; see [Running Exploration](Running-Exploration) for how to use it.

### Running

| File | What it does |
|---|---|
| `run_exploration.sh` | Starts everything in a tmux session called `explore` (`--attach`, `--no-drive`, `--kill`) |
| `run_watchdog.sh` | Stops the run after a time limit, on low battery, or when the VESC disappears |
| `ros_net.sh` | Sets the DDS network: loopback only, or the WireGuard tunnel when `~/.config/wg/ros_net` says `wg` (see [Jetson Setup step 11](Jetson-Setup#wireguard-vpn)) |
| `exploration_launch.py` | Launches the IMU conditioner, EKF, SLAM Toolbox, Nav2 and the cmd_vel bridge |
| `frontier_explorer.py` | Picks frontier goals and sends them to Nav2 |
| `cmd_vel_to_ackermann.py` | Converts Nav2's velocity commands to steering angle and speed, with the 0.6 m/s cap and 0.45 m/s floor |
| `vesc_imu_conditioner.py` | Cleans up the VESC's IMU data for the EKF |
| `wait_for_tf.py` | Waits until a transform exists; the launcher uses it so Nav2 starts only once odometry is up |

### Configuration

| File | What it sets |
|---|---|
| `nav2_params.yaml` | Costmaps, Hybrid-A* planner, Regulated Pure Pursuit controller, speed (0.4 m/s), goal tolerances |
| `slam_params.yaml` | SLAM Toolbox: 5 cm cells, map update rate, when scans are added |
| `ekf.yaml` | robot_localization EKF fusing wheel odometry and the IMU |
| `vesc_ekf.yaml` | VESC driver settings for the EKF setup, including the motor direction (`speed_to_erpm_gain` must be negative on our car) |
| `exploration_bt.xml` | Nav2 behaviour tree, including the recoveries |

### Calibration

| File | What it does |
|---|---|
| `drive_fwd.sh` | Drives straight for a short burst to check the steering trim |
| `set_offset.sh` | Sets the steering servo offset |
| `steering_trim.py` | Calibrates the trim so a zero command drives straight |
| `hold_centre.sh` | Holds the steering at centre so the linkage can be adjusted |
| `sweep_steering.sh` | Sweeps the steering left and right with the car still |
| `servo_limit_test.sh` | Finds the servo's real travel limits |
| `speed_threshold.py` | Finds the lowest speed that actually turns the wheels |
| `safe_drive.sh` | Drives forward only if there is room |

### Diagnostics

| File | What it does |
|---|---|
| `map_snapshot.py` | Saves the map and both costmaps as PNGs, plus a polar plot of the scan |
| `map_recorder.py` | Records the map and costmaps as video frames during a run |
| `make_demo.sh` | Turns a run's recordings into videos |
| `space_probe.py` | Reports clearance around the car and the cost under its footprint |
| `path_probe.py` | Samples costmap cost along the planned path, for controller aborts |
| `gap_probe.py` | Measures how wide the gaps in the map are |
| `fwd_probe.py` | Drives straight while logging every stage of the command chain and the lidar range ahead |
| `mount_probe.py`, `mount_probe_near.py` | Locate close lidar returns in the car's frame |

## `remote_viz`

Runs on your computer, to watch the racer in RViz over WireGuard. It uses ROS 2 Humble in Docker, so it works on Ubuntu 24.04.

| File | What it does |
|---|---|
| `Dockerfile` | Builds the `f1tenth-humble-viz` image: Humble desktop plus Cyclone DDS (`docker build -t f1tenth-humble-viz remote_viz`) |
| `run_viz.sh` | Starts RViz in the container with the display passed through; `./run_viz.sh bash` gives a ROS shell instead |
| `rviz/explore.rviz` | RViz layout: map, both costmaps, scan, plan and the car |
| `cyclonedds_pc.xml` | Cyclone DDS settings for your computer: `wg0` only, with the racer as a unicast peer |
| `cyclonedds_car.xml` | The matching settings for the racer; copy to `~/.config/wg/cyclonedds.xml` |
