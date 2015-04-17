On this page I will outline all of the common errors that could occur in the system, and give solutions to such.



1. After turning on a robot and waiting the usual amount of time, if the robot does not beep, indicating it is ready, then something is wrong.  This is most likely a hardware issue or a config file issue.  

Solutions:
* Check to see that the green led indicator on the Kobuki is on. If not, the kobuki is not sufficiently charged.
* Check to see that the green led indicator on the Udoo is on, if not, there is something wrong with the power connection.  
* Check to see that the correct cords are securely plugged in.  There should be two wires connected via USB on the Udoo; one that plugs into the IMU and one that plugs into the Kobuki directly to the right of the LED's.  NOTE: Sometimes the usb cords attached to the IMU like to wiggle free, although they still look attached.
* Check the config.clj file and make sure it is set up correctly.  Common problems with the file could include: not enclosing the text in curly brackets, not prepending the map's keys with a colon ":", misspelling of a key, supplying the wrong IP Adress.  NOTE: if there is 1 robot in system, it needs to be named "robot1", If there is two robots in the system, they need to be named "robot1" and "robot2" etc... any other robot id tags will not correctly set up the system.