# Benefits
You can automatically deploy GRIP in headless mode to a roboRIO along with a save file. This is convenient because it means that you don't need to send camera image frames over the wireless network during a competition.

# How to setup
To deploy to a roboRIO you need to have a network connection to the robot. This can be achieved by either connecting your computer's ethernet port directly to the roboRIO's or by connecting through your D-Link router.

Once you have created a pipeline in GRIP save your project and then go to `Tools > FRCDeploy` once there enter your team number or the IP address of the device you want to deploy to. After hitting the deploy button a "Start/Stop" button will appear in the top right of the left screen. Clicking on that button will run the command remotely to start GRIP.

You should see a bunch of log text appear in the top left pane. Eventually you will receive a success message and GRIP will be running. If you have a network tables publish step in your pipeline you will be able to see the output of the pipeline using the OutlineViewer tool in the tools directory of the WPILib folder.

## Common Problems

**Windows:** MDNS Support is not native with the Windows OS. You will need to have the WPILib developer tools installed and working in order to deploy to your robot if you want to use the MDNS name (eg. `roboRIO-190-frc.local` instead of `10.1.90.1`). If you want to use the numeric IP address you can deploy without MDNS.

