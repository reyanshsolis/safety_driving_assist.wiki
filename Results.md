TEST OF MODEL 1 and MODEL 2: 
[SETUP](https://github.com/reyanshsolis/safety_driving_assist/wiki/Getting-Started-and-Setup-Guide)

RESULT VIDEO : 



A initial score of 70,000 is assigned to show result in small video length.
On closing eyes or yawning for greater than a certain frames, alertness score falls down.
It ignores natural blinks and normal mouth movements while talking as it considers a certain number of frames.
If driver is alert again, the score starts rising slowly to its maximum value.
If the Alertness falls below a certain level, then WARNING signs are activated to wake up the driver.
If the driver continues to remain drowsy and some obstacle appears in front, the car is brought to Stop. (In the above video, The Car has CAN interface installed, hence to apply brake only value of retardation is to be published. ROS (Robotic Operating System) takes care of publishing and subscribing velocity. As the brakes signs are activated, AutoBraking System is called.)