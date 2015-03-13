Beware: page is WORK IN PROGRESS
  
This project's goal is to control the 16 PWM signal outputs on the PCA9685 chip from the web.
The hardware platform of choice is the [Beaglebone Black](http://beagleboard.org/BLACK), just because i had one of those lying around, and the software is a JAVA+JNI (C++) combination.
  
Basically, we'll be using [Jersey](https://jersey.java.net/) to build a RESTful web service to control the frequency and duty cycle of the outputs, optionally with a fine-tunable servo wrapper to directly control the angle of your motors, if your output is connected to one of those.  
  
Details on each part of the system will be available in their own detailed sections.
  
Final note: schematics are as easy as they come so i'll be skipping that part, but if you're interested feel free to email me.