# Final Assembly

Now that both halves of the racer are assembled, the upper and lower chassis can be joined and connected. The [[Wiring | Wiring]] page shows every connection from this page on one diagram.

1. Mount the Upper Chassis

Attach the upper chassis to the standoffs on the lower chassis using M3 screws. Now is also an appropriate time to do some wire management. Note that the wheels and the driveshaft WILL rotate, and wires should stay away from both of those to avoid being destroyed.
![Upper chassis placed on top of lower chassis.](images/fa-upper-on-lower.jfif)

2. Connect the Drive Motor to the VESC

First, attach barrel connectors to the blue, white, and yellow wires from the motor. This will allow the wires to attach to the VESC wires.
![Barrel connectors attached to motor wires.](images/fa-barrel-on-motor-wires.jfif)

The VESC wires are labeled as A, B, and C. Connect A -> white, B -> yellow, and C -> blue. Incorrect wiring may cause undesired motor operation or damage to the VESC.
![Motor wires connected to the VESC wires.](images/fa-motor-vesc-wires.jfif)

3. Connect the Battery to the VESC

Connect the charge adapter to the battery. Be CERTAIN that you attach the red wire with the red wire, and the black wire with the black wire. This will allow connections to the VESC and the powerboard to be simultaneously made.
![Battery attached to the charge adapter.](images/fa-battery-charge-adapter.jfif)

Connect the other side of the charge adapter to the TRX to XT90 converter. This will allow the connection to the VESC to be made.
![Charge adapter with TRX to XT90 adapter.](images/fa-charge-adapter-trx-xt90.jfif)

The other end of the TRX to XT90 adapter can be connected to the VESC power cable. The white connector from the charge adater can be connected to the powerboard. After connecting both of these, the racer should like something like this:
![Racer with battery connections completed.](images/fa-battery-connections.png)

4. Connect the Jetson to the Powerboard

Use the 12V barrel jack pigtail to connect the Jetson to the powerboard. Be sure to connect the positive and negative terminals correctly.
![Jetson connection on the powerboard.](images/fa-jetson-powered.jfif)

5. Connect the Lidar to the Powerboard

For this step, you will have to strip the Lidar cable that is not ethernet. Then, connect the brown cable to power and the blue cable to ground on an 8V connection of the powerboard. Be VERY careful not to reverse the wires.

6. Connect the Servo to the VESC

The jumper wires used in this step will likely have to be filed down to fit in the PPM port of the VESC. Connect the black servo wire to GND, the red servo wire to 5V, and the white servo wire to servo on the VESC.
![The wire connecting the servo motor to the VESC.](images/fa-vesc-servo.jfif)

7. Connect the VESC to the Jetson

Use a micro-USB cable to connect the micro-USB port on the VESC to a USB-A port on the Jetson.

8. Check the wiring

Compare your car against the [[Wiring | Wiring]] page before connecting the battery. The finished car should look like this:
![The finished car with all connections made.](images/build-finished-car.jpg)
