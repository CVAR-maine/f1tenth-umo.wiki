# VESC Setup

There is much tuning that can be done to the VESC to change how the car drives. The bare minimum will be covered here, but know that more advanced tuning (including PID tuning) is possible to perform should you desire to do so.

1. Install VESC tool

To configure the VESC, the [VESC tool](https://vesc-project.com/vesc_tool) must first be installed to your machine. It will require you to make an account, but it does not require any more information than an email address. The free tier of the tool is sufficient for this guide.

2. Power the VESC

Make sure the battery is connected to the charge adapter so the VESC is powered. The powerboad does not have to be turned on, however.
![Charge adapter with battery properly connected](images/vs-charge-adapter.jfif)

Then, connect the VESC to your device running VESC tool using the micro-USB connection from the VESC: 
![The VESC with the micro-USB port on it labeled](images/vs-micro-usb.jfif)

3. Connecting the VESC to VESC tool

Launch VESC tool while the VESC is connected to your device. Select the "AutoConnect" option.
![VESC tool with the AutoConnect option labeled](images/vs-autoconnect.png)

4. Update VESC firmware

Before doing any configuration, you must ensure that the VESC firmware is up to date. Click on the "Firmware" tab on the left side of the screen and download the latest version to the board using the "Download Latest" button. The VESC will automatically reboot and reconnect when it completes. Do NOT unplug the VESC while its firmware is updating.

5. Enable servo output

By default, the VESC does not enable servo output on the PPM port. We must enable it to be able to steer the racer.
Go into "App Settings" > "General" > "Enable Servo Output". Set this option to True. Use the "Write App Configuration" button (down arrow with letter 'A') on the right side of the screen to save this to the VESC. If you are not sure that it wrote correctly, there is no harm in pressing the "Write App Configuration" button several times.

6. Upload Config XML

Select "File" > "Load Motor Configuration XML" and select the [provided XML config file](https://github.com/CVAR-maine/f1tenth-umo/blob/main/config/vesc6_upenn_foc.xml). After the file is uploaded, use the "Write Motor Configuration" button (down arrow with letter 'M') on the right side of the screen to upload this config.
![VESC tool showing load motor config XML option.](images/vs-upload-xml.png)

7. Detecting / Calculating Motor Parameters

To calculate the FOC motor parameters, go to the "FOC" tab under "Motor Settings" on the left side of the screen. Follow the buttons at the bottom of the screen reading left to right in order of the arrows to complete all of the steps.
![VESC tool showing FOC motor parameter tuning](images/vs-detect-motor.png)

Be sure to use the "Apply" button at the bottom of the screen to apply the detected parameters. Then, save this to the VESC using the "Write Motor Configuration" button.
![VESC tool showing saving FOC motor paramters to VESC](images/vs-apply-motor.png)

8. Changing Openloop settings

Go to the "Sensorless" tab at the top of the screen. Change both the "Openloop Hysteresis" and "Openloop Time" to 0.01. Be sure to save this to the VESC using the "Write Motor Configuratoin" button when you are done.
![VESC tool showing Openloop setting changes](images/vs-openloop.png)

## Calibrating VESC odometry

Follow the instructions [here](https://f1tenth-doc.readthedocs.io/en/latest/getting_started/driving/drive_calib_odom.html)