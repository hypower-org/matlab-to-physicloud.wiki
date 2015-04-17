On this page I will outline all of the common errors that could occur in the system, and give solutions to such.

###Problem 1
After turning on a robot and waiting the usual amount of time, if the robot does not beep, indicating it is ready, then something is wrong.  This is most likely a hardware issue or a config file issue.  
Solutions:
* Check to see that the green led indicator on the Kobuki is on. If not, the kobuki is not sufficiently charged.
* Check to see that the green led indicator on the Udoo is on, if not, there is something wrong with the power connection.  
* Check to see that the correct cords are securely plugged in.  There should be two wires connected via USB on the Udoo; one that plugs into the IMU and one that plugs into the Kobuki directly to the right of the LED's.  NOTE: Sometimes the usb cords attached to the IMU like to wiggle free, although they still look attached.
* Check the config.clj file and make sure it is set up correctly.  Common problems with the file could include: not enclosing the text in curly brackets, not prepending the map's keys with a colon ":", misspelling of a key, supplying the wrong IP Adress, or the wrong number of neighbors.  NOTE: if there is 1 robot in system, it needs to be named "robot1", If there is two robots in the system, they need to be named "robot1" and "robot2" etc... any other robot id tags will not correctly set up the system.


###Problem 2
When calling the start_pc script, if the "physicloud notification" loading bar doesn't dissapear in a matter of seconds, the robots are not connecting. (see problem 3 for a more specific case)
Solutions:
* make sure that the robots were rebooted, and their notification sounds played
* make sure that the script was supplied the correct number of robots
* make sure the ad-hoc network is still up.  You can do this by opening a terminal, and typing "ping 10.10.10.X" where X is the last digit of the robot's ip that you want to ping.  If the ping returns times in milliseconds, the ad-hoc network should be working fine.

###Problem 3
When calling the start_pc script, if the physicloud console returns an error saying something like "cannot bind to socket, address already in use", then you most likely forgot to call the kill_pc script last time the system was run.  
Solutions:
* Just call the [kill_java](https://github.com/hypower-org/matlab-to-physicloud/wiki/kill_java) script and try again.


###Problem 4
If Octave is running a script and it freezes so that even ctrl-c will not kill it (this can happen often), you need to reboot octave.
Solutions:
* from the command line, type "sudo killall -9 octave-gui" and then restart octave.