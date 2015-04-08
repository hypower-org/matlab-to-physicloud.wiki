The prep_ids function is a utility function used by [drive_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/drive_cmd) for converting a matlab cell array containing strings into a java.lang.String[] array, so that they can be properly evaluated by the java client.  

The user should rarely have to call this function directly, because the call to [start_pc](https://github.com/hypower-org/matlab-to-physicloud/wiki/start_pc) populates the workspace with an **ids** variable, which can be passed to command functions.  _However_, in the event that a user wants to send a command to just a select number of agents, the user will need to create **the ids** variable using prep_ids.

###Usage
    java_array = prep_ids(matlab_cell_array);

###Args
- **matlab_cell_array** - matlab cell array of strings i.e. {'robot1, 'robot2'}

###Returns
 java.lang.string[] array