The reset_state_vars function will rebase the robot's localization to the given coordinates.  This function is extremely usefuel, because the robot's localization algorithm drifts over time.

###Usage
    reset_coords(pc, id, m_coords)
    reset_coords(<pc object>, <robot id string>, <matlab array of [x y t]>)

###Args
- **pc** - This is the object created on the call to the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) script
- **id** - 'robot1', 'robot2', or 'robot3'
- **m_coords** - something like [1, 2, pi/2], this should always be length 3