TODO: publish odometry so the WAM-V will move around in RViz
# Overview
[RViz](http://wiki.ros.org/rviz) is a standard ROS tool for visualizing messages. This tutorial explains how to run RViz2 to display the WAM-V and sensors that you are simulating with Gazebo.  Documentation for RViz2 has not been updated on the wiki, so for additional details you may be interested in looking at the [codebase](https://github.com/ros2/rviz/tree/humble) 

## Launching Gazebo
If you have not done so already, run the simulation:

```
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta

```
Leave this simulation running for the remainder of the tutorial. In the steps below, you will use the robot_state_publisher to make the simulated data available to RViz.

## Running RViz
To open RViz with a configuration made for the WAM-V, open a new terminal and run:
```
ros2 launch vrx_gazebo rviz.launch.py

```

RViz should open and display the WAM-V and a camera! Try [driving around](https://github.com/osrf/vrx/wiki/teleop_tutorial) to see the different sensor measurements in RViz.

TODO: Update image/ gif
![2018-06-28_11-56-12.gif](images/4238727469-2018-06-28_11-56-12.gif)

## Customizing RViz
The example launch file above runs RViz with a preconfigured set of topics. You can add, remove, and edit topics and more from within the RViz GUI to better visualize your robot.

|Back: [Using the Acoustic Pinger](https://github.com/osrf/vrx/wiki/Acoustic-pinger_tutorial) |Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|
|:--|--:|
