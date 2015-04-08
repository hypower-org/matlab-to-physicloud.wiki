On this page I will give a detailed example of how to use the software within this repository to drive the YCP robotics lab's kobuki robots using octave:

First, Place robots around the room as desired.

Next, you will have to edit their config file to tell them where in the coordinate system they are located, how many neighbors they have, and their robot id tag. 
To do this, open a terminal on a linux machine, and enter the following command to get access to the robot's computer:

    ssh ubuntu@10.10.10.X

where X is the last digit in the ip address of the robot you are configuring.  If you are asked to confirm the ECDSA key fingerprint just type yes and hit enter.  The password is just 'ubuntu'.

Once the ssh command succeeds, use the vim editor to edit the config file with the following command:

    vim config.clj

When the file opens, press the 'i' key to enter insert mode, from there you can use arrow keys and keyboard to navigate and edit the file.  Refer to the [wiki home](https://github.com/hypower-org/matlab-to-physicloud/wiki) for what the config.clj file looks like.  When the config file looks ready, press the esc key, then type ':x' and ENTER to save and close the file.  

Type 'exit' in the terminal to close the ssh connection, and repeat the above process to edit the config files of any other robots in the system.

Once all the config.clj files are set, reboot the robots and they will automatically start up their physicloud processes.  To reboot a robot, either simply toggle its on/off switch OR enter the following command in the terminal while in an active ssh connection with the robot (see above for making ssh connection):

    sudo shutdown -r now

When the robot boots back up, it will eventually make a beep that indicates it is ready to go!

Once all the robots indicate ready status with a beep, the user can load up the octave environment.
To load the octave environment, open a terminal and enter the following command:

    octave --force-gui

The Octave user interface should then load up.  The user will then need to navigate the directory window in the top left to the following directory: /home/user/git/matlab-to-physicloud/src/m .
This directory has all of the matlab/octave code that allows the user to drive the robots.

Once the window in the top left of octave has been navigated to the folder described above, from within the command window, the user should call the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) script 

    start_pc

Octave will then do the 'dirty work' setting up the rest of the physicloud system.  It will retain control of the command window until everything has been appropriately initialized, and then it will notify the user that the system is up, returning control of the command window to the user.

The user can now drive the robots and send various commands which include the following:

- [drive_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/drive_cmd)
- [stop_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/stop_cmd)
- [reset_state_vars](https://github.com/hypower-org/matlab-to-physicloud/wiki/reset_state_vars)
- [get_state](https://github.com/hypower-org/matlab-to-physicloud/wiki/get_state)
- [led_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/led_cmd)
- [sound_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/sound_cmd)

See the code in /matlab-to-physicloud/src/m/gtg_script.m for an example of how these commands can be implemented in a go-to-goal algoirthm.

NOTE: It is prudent to use the [reset_state_vars](https://github.com/hypower-org/matlab-to-physicloud/wiki/reset_state_vars) function to reset the robot's localization state values (x, y, theta) often, because the gyroscope sensor causes a fair amount of drift from the real values, and the wheel encoders slip over time, adding to the error.  Realistically, the robots can only move for a few minutes at the most before requiring a reset or a hard reboot of the system.

In order to terminate the system gracefully, simply call the [kill_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/kill_pc) script.



