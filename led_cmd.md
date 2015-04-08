The led_cmd function will relay led commands to the robot in terms of led (1 or 2) and color (green, red, or off)

###Usage
    led_cmd(pc, ids, led, color)
    led_cmd(<pc object>, <cell array of robot id strings>, <number 1 or 2>,  <string name of color>)

###Args
- **pc** - This is the object created on the call to the [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) script
- **ids** - this argument can EITHER be:
 1. A matlab/octave cell array composed of the robot ids, i.e. {'robot1', 'robot2', 'robot3'}
 2. A java array of type String, holding the ids, i.e. the **ids** variable that is created with the call to [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc).  NOTE: look at prep_ids for converting a matlab/octave cell array into a java.lang.String array.
- **led** - 1 or 2
- **color** - 'red, 'green', or 'off'