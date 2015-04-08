The drive_cmd function will relay velocity commands to the robot in terms of v (translational velocity) and w (angular velocity).  v is in units of mm/sec and w is in units of rad/sec.

###Usage
    drive_cmd(pc, ids, vs, ws)
    drive_cmd(<pc object>, <cell array of robot id strings>, <array of linear velocities>,  <array of angular  velocities>)

###Args
- **pc** - This is the object created on the call to the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) script
- **ids** - this argument can EITHER be:
 1. A matlab/octave cell array composed of the robot ids, i.e. {'robot1', 'robot2', 'robot3'}
 2. A java array of type String, holding the ids, i.e. the **ids** variable that is created with the call to [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc).  HINT: look at prep_ids for converting a matlab/octave cell array into a java.lang.String array.
- **vs** - This argument should be a matlab/octave array of linear velocity values.  Each index of **vs** corresponds to the robot in each index of **ids**.  Therefore, vs should be the same length as **ids**.
- **ws** - This argument should be a matlab/octave array of rotational velocity values.  Each index of **ws** corresponds to the robot in each index of **ids**.  Therefore, ws should be the same length as **ids**.