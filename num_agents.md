The num_agents function will query the physicloud system to determine the number of robots in the system.  The user should never have to call this function, as the call to start_pc should automate it and populate the workspace with a agent_count variable. 

###Usage
    num_agents = num_agents(pc)
    num_agents = num_agents(<pc object>)

###Args
- **pc** - This is the object created on the call to the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) script

###Returns
The number of robots in the system.