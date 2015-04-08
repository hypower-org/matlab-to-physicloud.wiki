The prep_vals function is a utility function used by [drive_cmd](https://github.com/hypower-org/matlab-to-physicloud/wiki/drive_cmd) for converting matlab arrays into java arrays, so that they can be properly evaluated by the java client.  The user shuld rarely have to call this function directly.  Only works for one-dimensional arrays.

###Usage
    java_array = prep_vals(matlab_array);

###Args
- **matlab_array** - One-dimensional matlab array i.e. [1 2 3]

###Returns
 One-dimensional java array