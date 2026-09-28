# Upper Chassis

Now that the [[Lower Chassis | Lower-Chassis]] is complete, we can mount the electronics to the racer.

1. Preapre the Nvidia Jetson

The Jetson comes with a stock plastic housing that must first be removed. Unscrew the housing from the board.
![Nvidia Jetson with housing screws marked.](images/uc-jetson-plastic-screws.jfif)

Then, unclip the WiFi antenna to free the plastic housing from the board.
![Nvidia Jetson with WiFi antenna clips marked.](images/uc-jetson-wifi-antenna.jfif)

You will also need to install the NVMe SSD to the M.2 slot on the underside of the Jetson, next to the WiFi card.

2. Prepare the WiFi Antenna

Screw the standoffs into the antenna bracked before attaching the antenna. Using pliers or a wrench will be helpful to get the screws fully seated.
![WiFi antenna bracket with screws and standoffs.](images/uc-antenna-bracket.png)

Then, remove the brass washers from the antenna so the antenna can be slotted into the bracket. Reattach the washers once the antenna are slotted in so they are secure.
![WiFi antenna slotted into bracket.](images/uc-antenna-attach.png)

3. Attach Components to Platform Deck

Components will be placed onto the platform deck. The directions FRONT, BACK, AWAY, and TOWARDS are marked as they will be subsequentyl used.
![Platform deck with component locations labeled.](images/uc-platform-deck-diagram.jfif)

4. Mount the VESC

Place the VESC on the platform deck so the two power wires face AWAY from you and the 3 wires A, B, C face TOWARDS you.
![Platform deck with VESC placed on top.](images/uc-vesc-location.jfif)

On the underside of the platform deck, secure the VESC with two diaognally placed M5 screws.
![Underside of platform deck with VESC screws labeled.](images/uc-vesc-screws.jfif)

5. Mount the antenna

Use screw the antenna bracket standoffs into the BACK of the platform deck so the antenna wires face to the FRONT of the platform deck.
![Wifi antenna mounted on the platform deck.](images/uc-antenna-location.jfif)

6. Mount the Nvidia Jetson

Before securing the Jetson, flip the board over and connect the WiFi antenna clips to the Wifi card.
![Nvidia Jetson with WiFi antenna clipped in.](images/uc-jetson-with-antenna.jfif)

Then, screw on M3 standoffs to the middle of the platform deck. Screw the Jetson on to these standoffs.
![Nvidia Jetson screwed on to mounting standoffs.](images/uc-jetson-screwed-on.jfif)

7. Mount the Powerboard

If you have not yet soldered together the powerboard, now would be a good time to do so. 
Use standoffs to mount the powerboard over the VESC. Only three of the four mounting holes will be used, and there should be space between the VESC and the powerboard.
![Powerboard mounted to platform deck with standoffs and screws labeled.](images/uc-powerboard-mounted.jfif)

8. Mount the Lidar

Use the marked screw holes to mount the Hokuyo UST-10LX using four M3 screws from underneath the platform deck.
![Platform deck with Lidar mounting screw holes marked.](images/uc-lidar-screws.jfif)