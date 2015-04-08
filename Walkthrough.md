On this page I will give a detailed example of how to use the software within this repository to drive the kobuki robots using octave:

1. Place robots around the room as desired
2. Edit their config file to tell them where in the coordinate system they are located, how many neighbors they have, and their robot id tag. 
  * To do this, open a terminal on a linux machine, and enter the following command:

                               ssh ubuntu@10.10.10.X

, where X is the last digit in the ip address of the robot you are configuring.