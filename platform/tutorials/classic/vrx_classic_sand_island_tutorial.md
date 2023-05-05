# Overview

This tutorial is the "hello world" of running the Gazebo WAM-V model with the associated plugins.  The model is the base setup: the Sand Island world with a simple environment (waves) and a vehicle-only model and thrust plugin.

A description of the model implementation (hydrodynamics, waves, and propulsion simulation) is available at https://github.com/bsb808/robotx_docs/blob/master/theoryofoperation/theory_of_operation.pdf

Follow-on tutorials describe how to customize this base for particular vehicle and sensor configurations.

# Setup

Please make sure you've followed the [System Setup Tutorial](https://github.com/osrf/vrx/wiki/vrx_classic_system_setup_tutorials) and installed the VRX simulation platform before running this tutorial.

# Run instructions

Source the ROS `setup.bash` file and the VRX `setup.bash` file:

```bash
source /opt/ros/noetic/setup.bash
source ./devel/setup.bash
```

**Note**: You must source these files every time you start a new tutorial/open a new terminal.

* Use the provided launch file to run the Sand Island example:

```bash
$ roslaunch vrx_2019 sandisland.launch
```

You should see a new Gazebo window similar to this one:

![Screenshot from 2019-07-19 10-47-27.png](images/653091278-Screenshot%20from%202019-07-19%2010-47-27.png)

<!-- You may notice that the USV starts drifting along the x-axis.  That is due to the wind (covered in a [later tutorial](https://github.com/osrf/vrx/wiki/tutorials-ChangingPluginParameters)). -->

If you zoom in you will see the WAM-V model like this (use the scroll wheel for controlling the zoom, and click and hold it to adjust the angle):

![Screenshot from 2019-07-19 10-58-18.png](images/942399769-Screenshot%20from%202019-07-19%2010-58-18.png)

The shoreline is a coarse approximation of the RobotX 2018 competition area, Sand Island, Honolulu, HI.

![map_colage.png](images/869375701-map_colage.png)

The navigation course task is represented by the two pairs of red and green buoys.

![3195009535-out.png](images/3465846643-3195009535-out.png)

For an introduction to the Gazebo Graphical User Interface follow [this tutorial](http://gazebosim.org/tutorials?cat=guided_b&tut=guided_b2).
