The drive_cmd function will relay velocity commands to the robot in terms of v (translational velocity) and w (angular velocity).  v is in units of mm/sec and w is in units of rad/sec.

###Usage
    drive_cmd(pc, ids, vs, ws)
    drive_cmd(<pc object>, <cell array of robot id strings>, <array of linear velocities>,  <array of angular  velocities>)

###Args