These instructions are a copy from [rmw_zenoh](https://github.com/ros2/rmw_zenoh)

## SSH Port Forwarding

We will forward the port `localhost:7447` on the robot zenoh router uses to our laptops' port `7447`

```bash
ssh -L 7447:localhost:7447 -X f1-prime@10.4.119.8
```

## On the robot

In one of the terminals
```bash
export RMW_IMPLEMENTATION=rmw_zenoh_cpp # tell ROS about the middleware
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=1
ros2 run rmw_zenoh_cpp rmw_zenohd &
```
In another terminal
```bash
export RMW_IMPLEMENTATION=rmw_zenoh_cpp # tell ROS about the middleware
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=1
ros2 run demo_nodes_cpp talker
```

## On the laptop

In one of the terminals
```bash
export RMW_IMPLEMENTATION=rmw_zenoh_cpp # tell ROS about the middleware
export ZENOH_CONFIG_OVERRIDE='mode="client";connect/endpoints=["tcp/localhost:7447"]'
export ROS_DOMAIN_ID=1
source /opt/ros/humble/setup.bash
ros2 run rmw_zenoh_cpp rmw_zenohd &
```

In another terminal
```bash
export RMW_IMPLEMENTATION=rmw_zenoh_cpp # tell ROS about the middleware
export ZENOH_CONFIG_OVERRIDE='mode="client";connect/endpoints=["tcp/localhost:7447"]'
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=1
ros2 run demo_nodes_cpp listener
```

This should lead to the commands being communicated from talker to listener.
