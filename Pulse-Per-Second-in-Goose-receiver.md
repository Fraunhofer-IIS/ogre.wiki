1PPS - Pulse Per Second at measurement interrupt to synchronize the IMU with Goose receiver
Pulse Per Second at measurement interrupt to synchronize the IMU with Goose receiver
Pulse per second is an electrical signal that has a width of less than one second and a sharply rising or abruptly falling edge that accurately repeats once per second.
There are two measures of the signal: one is the signal accuracy and the other is its precision.
1. Accuracy is how close the signal edge is to the actual UTC 
2. The second measurement is the precision, which is how much the PPS signal edge changes from one second to the other.
The below pictures describes, how to test the pulse per second output.
The Goose GCBB board has x1001 GPIO'S Pin which can be used for external input/output by the user
* Run the ogre_console program 
* Use the oscilloscope with passive probe cable (10:1 300MHz) with a ground lead cable 
* Use the probe and connect it with pin4 in GCBB board, shown in the picture below:
![X1002 GPIO's ](https://github.com/Fraunhofer-IIS/ogre/blob/master/PPS_GPIO.jpg )
* The 1Hz waves can be seen on the oscilloscope screen
![X1002 GPIO's ](https://github.com/Fraunhofer-IIS/ogre/blob/master/PPS.png)

The above picture demonstrates that there is a synchronization between the pseudoranges and the pulse every 1 sec. 
Even if we increase the measurement rate from 1 to 8(Hz) the output pulse is 1Hz at every pseudorange.

This pulse can be outputted to the external IMU to synchronize it with the goose receiver. 