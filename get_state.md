The get_state function will rebase the robot's localization to the given coordinates.  This function is extremely usefuel, because the robot's localization algorithm drifts over time.

###Usage
    [x, y, t, rest] = get_state(pc, id)
    _OR_
    [x, y, t, bumper, cliff, battery, button] = get_state(pc, id)
    get_state(<pc object>, <robot id string>)

###Args
- **pc** - This is the object created on the call to the **start_pc** script
- **id** - 'robot1', 'robot2', or 'robot3'

###Returns
The current states of the requested robot