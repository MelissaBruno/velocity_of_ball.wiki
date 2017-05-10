# Intro

For this simple project we are measuring the speed of a ping pong ball using an Arduino, which is defined as the distance traveled over some amount of time. We will be using two photoresistors set at a measured distance apart. When the amount of light hitting a photoresistor changes, it changes its resistance, and thus the voltage that the Arduino is reading. When the shadow of the ball rolls over the first photoresistor, it will begin a timer. When the ball's shadow rolls over the second photoresistor, it will stop the time and calculate the time passed. Using this and some simple math, we can find speed and print it out on the serial monitor.

<p align="center">
<b>Demo Video:</b>
<br><br>
<a href="https://www.youtube.com/watch?v=s6tNsh7ayeo
" target="_blank"><img src="https://github.com/MelissaBruno/velocity_of_ball/blob/master/video_title.png?raw=true" 
alt="Demo Video" width="402" height="217" border="10" /></a>
</p>

# Components Used

* Arduino Uno
* USB cord (for uploading)
* Two photoresistors
* Two 10k ohm resistors
* Breadboard and jumper wires
* Popsicle sticks/tape (for building the track over the photoresistors that the ball will roll on)

# Circuit

* One additional adjustment I made was to put cylinders of black paper around the photoresistors to help remove changes from other light sources in the room.

<p align="center">
<img src="https://github.com/MelissaBruno/velocity_of_ball/blob/master/breadboard_schematic.png?raw=true">
</p>

# Code

### **Code can be found [here](https://github.com/MelissaBruno/velocity_of_ball/blob/master/VelocityOfBall.ino).**

At line 27 and line 32, the program is waiting to see if the values being read from the sensor, `sensor1Value` and `sensor2Value`, pass a certain threshold. My thresholds were 800 and 830, but this value will change if you are in a brighter or darker room than me. Uncomment lines 24 and 25 to preview the analog pin readings and adjust the thresholds for your settings.