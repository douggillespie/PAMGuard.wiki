## Command Line Options

PAMGuard can be launched with a number of command line options which will control it's behaviour once running. 

Some of these are under development and may not be currently available or stable. 

| Option | Purpose |
| ------ | ------- |
| -v | run in Viewer mode |
| -m | run in mixed mode |
| -nogui | run without the graphical user interface |
| -psf "*******" | launch with a specified psfx file "*******" (full path to psfx file, should be OK with spaces if enclosed in ""). The normal dialog where you select the psfx will not appear. |
| -port **** | open a UDP port **** (integer number) to receive UDP commands and status requests.|

Several commands are most sensibly used together, for instance if you launch PAMGuard without the GUI, you'll need to also set the -psf option and may also want to use the -port option to control PAMGuard via [[UDP commands|UDP-Commands]]. 
