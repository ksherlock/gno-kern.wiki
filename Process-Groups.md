Each process has a process group.

Each terminal (tty, pty) may have an associates process group.

There is a limits of 32 process groups. 0 indicates no process group.  1 is unused.

The process group is inherited via `fork`.

Each process group has a reference count, consisting of the number of processes and the number of terminals using it.

`int getpgrp(int pid)`

Returns the process group for a pid.  

`int setpgrp(int pid, int pgrp)`

Sets the process group for a pid.

`int tcnewpgrp(int tty)`

Creates a new process group and associates it with the tty.

`int settpgrp(int tty)`

Assigns the process group associated with `tty` to the current process.

`int tctpgrp(int tty, int pid)`

Assigns the process group associated with `tty` to a specific process.

