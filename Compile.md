# Prerequisites
* Install ROS, see install pages on the right navigation bar.
* Install catkin tools for compiling: `sudo apt-get install python-catkin-tools`

# Build a new package

To build a new package, make a new workspace catkin_ws_user: 

    $ mkdir catkin_ws_user
    $ cd catkin_ws_user

Put your source folder inside the new workspace, then you can build all packages using:

    $ catkin build 

To build only a single package, you can run:

    $ catkin build <name of the package> 

Do not forget to add the source file: 

    $ source /root/catkin_ws_user/devel/setup.bash

You can use the `catkin clean` to delete the compiled files: 

    $ catkin clean

If the system get stucked while compiling or you got errors like `memory allocation error`, then you should append the `-j` flag to `catkin build` (to only use two cores in parallel: `catkin build -j2`).