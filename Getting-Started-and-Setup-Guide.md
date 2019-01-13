To Set This System up for Use : 

![](https://github.com/reyanshsolis/myFolder/blob/master/IMG_20190113_214914.jpg?raw=true)	![](https://github.com/reyanshsolis/myFolder/blob/master/IMG_20190113_214828%20(1).jpg?raw=true)

1. Adjust the Camera : 
The placement of camera should be selected in accordance with four constraints 
   * It should not obstruct the view of the driver.
   * The image acquired should contain driver face at its centre. 
   * Direct light from other vehicles or street lights should not fall on the camera.
   * Effect of vehicle vibration should be minimum.

2. Setup the PYNQ board and Connect the camera’s output to USB port and Monitor's Input to HDMI-OUT port of PYNQ. (if camera being used has a different output port type then use an converter adaptor.

3. Connect the Audio Out Line from PYNQ board to CAN Bus Interface to connect it with Car’s Stereo Audio System, if CAN is not present then a physical alarm can be set up which can be controlled by GPIO pins of PYNQ board. 

PYNQ SETUP GUIDE : 
**Follow the given [link](https://pynq.readthedocs.io/en/latest/getting_started/pynq_z2_setup.html) for setting up your PYNG-Z2 board**
