# Build and Run the VRX Platform
This tutorial assumes you have already followed either the [Host-based Install Tutorial](https://github.com/osrf/vrx/wiki/host_install_tutorial) or the [Docker Install Tutorial](https://github.com/osrf/vrx/wiki/docker_install_tutorial).

## Build:

First, source the ROS `setup.bash` file:

```bash
$ source /opt/ros/noetic/setup.bash
```

Use `catkin_make` to build the software:

```bash
$ cd ~/vrx_ws
$ catkin_make
```

## Run:
Source the newly created VRX `setup.bash` file*:

```bash
$ source  ~/vrx_ws/devel/setup.bash
```

Launch the VRX simulation with a simple world:

```bash
$ roslaunch vrx_gazebo sandisland.launch
```

* If everything is working properly, Gazebo should launch Sand Island world with a simple environment.
* If you encounter errors, try the [Troubleshooting](https://github.com/osrf/vrx/wiki/Troubleshooting) Setup and Install page.

## Next: [Work Through the Tutorials to Learn About VRX](https://github.com/osrf/vrx/wiki/tutorials)

*Remember to run this command every time you open a new terminal.