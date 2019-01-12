### The Automatic Braking Algorithm includes the following Braking Systems  

*	**Anti-Lock Braking System (ABS)** Anti-lock brakes stop the wheels 
from locking up in a panic braking situation. They sense the motion of 
each wheel and detect skidding or severe braking. If skidding or massive
sudden brake pressure from the driver is detected, the ABS will pump, 
or pulse, the breaks as needed to prevent the car from skidding out of 
control. The anti-lock braking system can pump the brakes hundreds of 
times per second – faster than any human can – which helps the driver 
maintain control of the car.

*	**Emergency Brake Assist (EBA)** Designed to add braking power if 
the driver doesn’t apply enough pressure to the brakes during a panic
stop, this system can override the driver entirely and apply full brake
force. This alone is not an automatic braking system. 

*	**Forward Collision Warning (FCW)** Forward collision warning (FCW)
is a warning system that gives the driver time to take action first and 
prevent an accident – but it is only a warning system. The computer does
not take over and do the braking if the driver does not react in time.

*	**Forward Collision Mitigation (FCM)** A forward collision 
mitigation (FCM) system warns the driver and applies the brakes 
simultaneously. This system should not be confused with forward 
collision warning (FCW) because FCW does not take any action. What 
FCM does is apply the vehicle’s brakes as the computer calculates the
vehicle’s situation, such as velocity and distance. An FCM is not 
necessarily designed to fully stop the car in an emergency situation, 
but reduce , or mitigate, the damaging effects of a collision.

*	**Forward Collision Avoidance (FCA)** Avoiding a collision 
completely is what a Forward Collision Avoidance (FCA) system is 
designed to do. It is the most complex system because the factors 
that must be considered and calculated to actually avoid a collision 
are numerous. An FCA uses automatic braking assistance, 
anti-lock brakes, and even assisted steering in order to achieve its 
goal, but the reality is you’re probably still going to crash. 
An FCA, like an FCM or FCW, will help reduce the severity of a crash. 
________________________________________________________________________

Algorithm :

Using 2D-LiDAR/ RADAR(cheap option), distance of the nearest object
ahead is calculated. (let's this be = y)

Safe Braking Distance is calculated which includes reaction time factor,
min. braking distance and safety factor  ( = z)
z= f(speed)
![](https://lh3.googleusercontent.com/9eIywHKM8eRbk3Qw9LpXmHyvck1CyH-qhH7Ej8P6C6QHlN0kR4KTRnKoY0NhyAcjbAlXEcCrf6V7KywPAnAyxHNc9HhVO5I5a7hp9Q9Szh3gi11X82rRPHRyMRtljhc5Y9P8ZTCVnmqd5-0lkdc5zAk7VQw_rATNq-8nRAcySUkWiVv42JX8TiEWcqCcdh4OD7eOc3u_C1kTx372cr-PIsjUNCCyauQ8_GT_S-z7cLJl8FZEMyvM_Z7MOGA1xX84RY4EeT1tvz26DD2-IWkGzk4p8n1xPfOFFu93Z-CSu9u-kilqKsuORjLBri3lv1IqF07fekZuFLpHIgSRu7n7LT7x8bmnJkFxndrh4r-QEVHIRnlXQL5m0X9jO0X8jAPxD06JV_zf3FXCiwRm9W2qoCt4hQP6wzY-sdvEWAGeFR4cdb3U7n9ex60KSlfFcPoToXNHGn7dV23Ie72WRGOInm1WBZN2n87Fj7EP0AByAs-blKJ6G0TIwrLslco7aLmvPNg2cbKk6z_kJxS_k3sNx0zrAeTNMJFc2IQ1JL3fEl8RVYYguvbHo0SQkvHSV3w2JZmhEKP_rPbgp8RoDMIZfKyY1UbjptaokVwvusNQtl8_e6g8rqpIseXE_TTGhboMAgcaalWUJbWRAmtizqwlneI=w232-h45-no)
z = (initial speed of vehicle at z)x(avg. reaction time of driver)
	+ ((speed of vehicle)^2)/(2x(rate of retardation at maximum braking))

