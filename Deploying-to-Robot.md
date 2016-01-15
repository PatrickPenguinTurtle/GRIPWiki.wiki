# Benefits
You can deploy GRIP to a roboRIO, where it will run in headless mode.  The advantage over using your driver station to run GRIP in competition is that you don't need to send camera data over the wireless network.  This saves bandwidth and reduces lag.

# How to deploy
To deploy to a roboRIO you need to have a network connection to the robot.

Once you have created a pipeline in GRIP, save your project. Then, go to Tools > FRCDeploy.  Once there, enter your team number or the IP address of the device you want to deploy to. After hitting the deploy button a "Start/Stop" button will appear in the top right of the left screen. Clicking on that button will run the command remotely to start GRIP.

You should see a bunch of log text appear in the top left pane. Eventually you will receive a success message and GRIP will be running.

## Common Problems

**Windows:** MDNS Support is not included with Windows 7 or earlier. You will need to have the WPILib developer tools installed and working in order to deploy to your robot if you want to use the mDNS name (eg. `roboRIO-190-frc.local` instead of `10.1.90.1`).  Keep in mind that the IP address may be different when using USB or link local, so mDNS is useful to have enabled.

