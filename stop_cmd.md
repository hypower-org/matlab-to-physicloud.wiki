The stop_cmd function is used to stop a given set of robots movement (or all robots)
###usage
    stop_cmd(pc, ids);
    stop_cmd(<pc object>, <cell array of robot id strings>)

If all robots should stop, send no second argment (this function supports variable arguments).