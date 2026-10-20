# Wiring

Every connection on the car on one page. Use it as a checklist after [[Final Assembly | Final-Assembly]], or to trace a fault.

![Wiring drawn on the finished car. Numbered parts: 1 LiPo (under the deck), 2 XT90 lead to the VESC, 3 power board, 4 VESC, 5 Jetson, 6 lidar, 7 RealSense camera, 8 Wi-Fi antennas, 9 drive motor, 10 steering servo.](images/wiring-photo-overlay.jpg)

Red is power, blue is data, amber is motor and servo, green is the Wi-Fi antennas. Dashed markers and dotted runs are hidden under the deck or behind the bumper. (The XT90 lead is unplugged in this photo.)

![Wiring diagram and connection table.](images/wiring-diagram.png)

## Connections

| # | From | To | Cable / connector | Notes |
|---|---|---|---|---|
| 1 | LiPo battery | Charge adapter | Traxxas iD | Red to red, black to black. Never reverse it. |
| 2 | Charge adapter | VESC | TRX → XT90 adapter | Main motor power. Powers the VESC even with the board switched off. |
| 3 | Charge adapter | Power board | White connector | Board input, through the toggle switch |
| 4 | Power board | Jetson | 12 V barrel jack pigtail | Check + and − before plugging in |
| 5 | Power board | Hokuyo lidar | 8 V screw terminal | Brown to +, blue to −. Be very careful not to reverse them. |
| 6 | Jetson | Hokuyo lidar | Ethernet | Static IP 192.168.0.15, lidar at 192.168.0.10 ([[Jetson Setup | Jetson-Setup]]) |
| 7 | Jetson | VESC | USB-A → micro-USB | udev rule makes it `/dev/sensors/vesc` |
| 8 | Jetson | DualShock 4 | Bluetooth | Check `ls /dev/input/js*` before every run |
| 9 | Jetson | RealSense D435i | USB 3 | Optional |
| 10 | VESC | Steering servo | PPM port, jumper wires | Black → GND, red → 5 V, white → servo. Enable servo output in [[VESC Setup | VESC-Setup]]. |
| 11 | VESC | Drive motor | Bullet connectors | A → white, B → yellow, C → blue |
| 12 | Jetson | Wi-Fi antennas | U.FL → SMA bracket | Mounted at the back of the platform deck |

## Before powering on

* The LiPo is a fire hazard. Never leave it connected when the car is not in use, and disconnect it right away at any smoke, bloating or popping.
* Check the polarity of the Jetson barrel pigtail and the lidar leads twice. They are the easiest wires to reverse.
* Keep wires clear of the wheels and the driveshaft.
