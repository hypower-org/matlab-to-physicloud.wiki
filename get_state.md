The get_state function is used to get state information on the robot.  It includes the robot's x, y, and theta values with respect to the global coordinate system, as well as some other sensor information.

###Usage
    [x, y, t, rest] = get_state(pc, id)
    _OR_
    [x, y, t, bumper, cliff, battery, button] = get_state(pc, id)
    get_state(<pc object>, <robot id string>)

###Args
- **pc** - This is the object created on the call to the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) script
- **id** - 'robot1', 'robot2', or 'robot3'

###Returns
The current states of the requested robot