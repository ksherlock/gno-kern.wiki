Each process has a controlling terminal, which is the tty device associated with it.

The terminal is inherited by children.

0 indicates no controlling terminal in effect.

The first time a tty is opened, the processes controlling terminal is set to the tty.

`TIOCSCTTY` - set the controlling terminal to a specified file descriptor

`TIOCNOTTY` - remove the controlling terminal.

There doesn't seem to be any way to *get* the controlling terminal for a process.