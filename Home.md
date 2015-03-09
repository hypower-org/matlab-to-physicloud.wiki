Welcome to the matlab-to-physicloud wiki!

The code in this repository allows for a user to leverage physicloud to control kobuki robots from matlab.

###matlab-server namespace
The matlab-server namespace code must be set up and run on a machine that has access to matlab/octave, while 
The matlab-client namespace code must be run on the machines that are connected to the kobuki robots.

###config.clj
When launching a matlab client, be sure to have a config text file, **config.clj** which sould be similar to the following:

    {:id  :robot1
     :ip  "10.10.10.6"
     :neighbors 2
     :start-x 0
     :start-y 0
     :start-t 1.570796}
Note: if instead of the y-axis, the robot was placed facing the x-axis, start-t is 0.


