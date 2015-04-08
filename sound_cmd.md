The sound_cmd function will play one of the preset sounds on the kobuki robot.  
- 0 for ON sound
- 1 for OFF sound
- 2 for RECHARGE sound
- 3 for BUTTON sound
- 4 for ERROR sound
- 5 for CLEANINGSTART sound
- 6 for CLEANINGEND sound

###Usage
    sound_cmd(pc, ids, sound)
    sound_cmd(<pc object>, <cell array of robot id strings>, <number of sound to play>)

###Args
- **pc** - This is the object created on the call to the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) script
- **ids** - this argument can EITHER be:
 1. A matlab/octave cell array composed of the robot ids, i.e. {'robot1', 'robot2', 'robot3'}
 2. A java array of type String, holding the ids, i.e. the **ids** variable that is created with the call to [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc).  NOTE: look at prep_ids for converting a matlab/octave cell array into a java.lang.String array.
- **sound** - any number from 0 - 6