
# Overview
[RViz](http://wiki.ros.org/rviz) is a standard ROS tool for visualizing messages. This tutorial explains how to run RViz2 to display the WAM-V and sensors that you are simulating with Gazebo.  Documentation for RViz2 has not been updated on the wiki, so for additional details you may be interested in looking at the [codebase](https://github.com/ros2/rviz/tree/humble) 

## Launching Gazebo
Run the simulation with our custom WAM-V, set up to provide simulated odometry (replace the path with your own home directory and workspace name):

```
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta urdf:='/home/username/vrx_ws/src/vrx/vrx_urdf/wamv_gazebo/urdf/wamv_ground_truth.urdf'
```
Leave this simulation running for the remainder of the tutorial. In the steps below, you will use the robot_state_publisher and joint_state_publisher to make the simulated data available to RViz.  If you do not already have the joint_state_publisher on your system, install it to allow RVIZ to see non-static joint states' transforms:
```
sudo apt-get install ros-humble-joint-state-publisher
```

## Running RViz
To open RViz with a configuration made for the WAM-V, open a new terminal and run:
```
ros2 launch vrx_gazebo rviz.launch.py
```

RViz should open and display the WAM-V and a camera! Try [driving around](https://github.com/osrf/vrx/wiki/teleop_tutorial) to see the different sensor measurements in RViz.


![rviz_video](images/rviz_video.gif)

## Customizing RViz
The example launch file above runs RViz with a preconfigured set of topics. You can add, remove, and edit topics and more from within the RViz GUI to better visualize your robot.

|Back: [Using the Acoustic Pinger](https://github.com/osrf/vrx/wiki/Acoustic-pinger_tutorial) |Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|
|:--|--:|
