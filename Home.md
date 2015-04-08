Welcome to the matlab-to-physicloud wiki!

The code in this repository allows for a user to leverage physicloud to control kobuki robots from matlab.  The software is built to support a system of 1, 2, or 3 robots.  Each robot will run localization using data from its encoders and a [Phidget Spatial 1056 imu chip](http://www.phidgets.com/products.php?product_id=1056).  

###Matlab-server namespace
The matlab-server namespace code must be set up and run on a machine that has access to matlab/octave.  More detail on the functionality of this code can be found [here](https://github.com/hypower-org/matlab-to-physicloud/wiki/matlab-server).

###Matlab-client namespace
The matlab-client namespace code must be run on the machines that are connected to the kobuki robots.  More detail on the functionality of this code can be found [here](https://github.com/hypower-org/matlab-to-physicloud/wiki/matlab-client).

###Config.clj
When launching a matlab client, be sure to have a config .clj file in the same directory, **config.clj** which should contain the following keys:

    {:id  :robot1
     :ip  "10.10.10.6"
     :neighbors 2
     :start-x 0
     :start-y 0
     :start-t 1.570796}
Note: if instead of the y-axis, the robot was placed facing the x-axis, start-t is 0.

###Octave/Matlab
To actually control a system of robots, the user must start up octave or matlab and run the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) script.  This script will instantiate a PhysiCloudClient object and pull it into the workspace, called pc (short for physiclient).  This object facilitates communication between the matlab environment and an active physicloud system.  Calls to this object have been wrapped in matlab functions for user simplicity.  

This script will wait until the physicloud system is fully initialized and then count the agents in the system.  Two variables are created; **agent_count**, which tells the user the number of agents, and **ids**, which is a tag that the user can send as an argument to subsequent calls that require all the robot IDs.

###From here ...
Supported robot commands (.m functions) include:
- [drive_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/drive_cmd)
- [stop_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/stop_cmd)
- [reset_state_vars](https://github.com/hypower-org/matlab-to-physicloud/wiki/reset_state_vars)
- [get_state](https://github.com/hypower-org/matlab-to-physicloud/wiki/get_state)
- [led_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/led_cmd)
- [sound_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/sound_cmd)

Utility functions:
- [num_agents](https://github.com/hypower-org/matlab-to-physicloud/wiki/num_agents)
- [prep_vals](https://github.com/hypower-org/matlab-to-physicloud/wiki/prep_vals)
- [prep_ids](https://github.com/hypower-org/matlab-to-physicloud/wiki/prep_ids)


###On termination of system ...
The PhysiCloudClient object has a worker thread running in the background, as well as some gui stuff to inspect the physicloud system. In order to gracefully kill these client processes, call the kill_pc script.

