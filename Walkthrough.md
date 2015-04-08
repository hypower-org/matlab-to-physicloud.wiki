On this page I will give a detailed example of how to use the software within this repository to drive the YCP robotics lab's kobuki robots using octave:

First, Place robots around the room as desired.

Next, you will have to edit their config file to tell them where in the coordinate system they are located, how many neighbors they have, and their robot id tag. 
To do this, open a terminal on a linux machine, and enter the following command to get access to the robot's computer:

    ssh ubuntu@10.10.10.X

where X is the last digit in the ip address of the robot you are configuring.  If you are asked to confirm the ECDSA key fingerprint just type yes and hit enter.  The password is just'ubuntu'.

Once the ssh command succeeds, use the vim editor to edit the config file with the following command:

    vim config.clj

When the file opens, press the 'i' key to enter insert mode, from there you can use arrow keys and keyboard to navigate and edit the file.  Refer to the [wiki home](https://github.com/hypower-org/matlab-to-physicloud/wiki) for what the config.clj file looks like.  When the config file looks ready, press the esc key, then type ':x' and 'ENTER' to save and close the file.  

Type 'exit' in the terminal to close the ssh connection, and repeat the above process to edit the config files of any other robots in the system.  