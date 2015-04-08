This script initializes the matlab/octave environment, and starts a physicloud instance to communicate with the robots.  

It first asks the user how many robots are in the system, and then creates a physicloud instance to math those system requirements.  It will block progression in the octave/matlab command window until physicloud is up and running, as well as produce some UI output for system inspection.

Also, this script will spawn the background java process from the java class PhysiCloudClient, which will facilitate communication between the physicloud network and the octave/matlab environment.  This java object is also returned, named **pc** (short for physiclient).

For convenience purposes, start_pc will also populate the workspace with 2 more variables:
- **ids** - the array that can be passed to robot commands
- **agent_count** - number of robots in system

When finished, to kill any running physicloud network within octave/matlab, call the kill_pc script.  