To use the toolbox a ROS indigo installation with catkin set-up and the following extra packages are required:

```
libeigen3-dev
ros-indigo-tf
ros-indigo-octomap
ros-indigo-octomap-msgs
```

Once these are there, a baseline example on how to get and install the tool is the following:

```sh
$ mkdir catkin_ws_repos # assuming you want to enter a new catkin directory
$ cd catkin_ws_repos # alternatively just cd your normal catkin workspace
$ mkdir src # assuming this folder does not exist
$ cd src/
$ catkin_init_workspace
$ git clone git@github.com:ethz-asl/StructuralInspectionPlanner.git
$ cd ..
$ catkin_make
$ source devel/setup.bash
```

The build process should then be executed and successfully complete. Subsequently open two separate shells and run the following two commands to execute the baseline demo of the algorithm:

Shell #1
```sh
roslaunch koptplanner kopt.launch
```
Shell #2
```sh
rosrun request request 
```
