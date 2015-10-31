### Sensors
___
#### Door sensor
A magnetic switch is used for the door sensor. Actually, two different switches are used: one for the closed position; and one for the fully open position. Thus, it is possible to detect if the door is stuck in a midway position. The magnet is placed on the sliding door, as illustrated in Figure 1.

Figure 1: Illustration of the door sensor setup.

The output of the door sensor, i.e. open or closed, is to be used for two different purposes:

1. Display an open/closed status on the web interface.
2. Indicate the status on the exterior of the chicken coop using a LED.

The Arduino code for the door sensor is listed below.

     #/bin/bash
     # Initialise variables: 
     f=2
     # Check if either the upper, lower, or neither switches are active.

This code is written into a separate class called door_status.


___
### Temperature sensor

___
### Humidity sensor