# 4.1 Build a new package

To build a new package, make a new workspace catkin_ws_user: 

    $ mkdir catkin_ws_user
    $ cd catkin_ws_user

Put your source folder inside the new workspace, then you can build packages using: 

    $ catkin build <name of the package> 

Do not forget to add the source file: 

    $ source /root/catkin_ws_user/devel/setup.bash

You can use the catkin_make after deleting the devel and build folders: 

    $ catkin_make clean
    $ catkin_make

You may force to run several times catkin_make to build all the packages for the first time.