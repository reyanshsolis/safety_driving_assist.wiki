TEST OF MODEL 1 and MODEL 2: 
[SETUP](https://github.com/reyanshsolis/safety_driving_assist/wiki/Getting-Started-and-Setup-Guide)


# Result Output : 
![](https://github.com/reyanshsolis/safety_driving_assist/blob/master/drowsy_driver/output.gif?raw=true)


A initial score of 70,000 is assigned to show result in small video length.
On closing eyes or yawning for greater than a certain frames, alertness score falls down.
It ignores natural blinks and normal mouth movements while talking as it considers a certain number of frames.
If driver is alert again, the score starts rising slowly to its maximum value.
If the Alertness falls below a certain level, then WARNING signs are activated to wake up the driver.