The reset_state_vars function will rebase the robot's localization to the given coordinates.  This function is extremely usefuel, because the robot's localization algorithm drifts over time.

###Usage
    reset_state_vars(pc, id, field)
    reset_state_vars(<pc object>, <robot id string>, <field to be "zeroed">)

###Args
- **pc** - This is the object created on the call to the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc)* script
- **id** - 'robot1', 'robot2', or 'robot3'
- **field** - 'x', 'y', 't', or 'all'