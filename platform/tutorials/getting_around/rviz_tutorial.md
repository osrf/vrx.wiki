
# Overview
[RViz](http://wiki.ros.org/rviz) is a standard ROS tool for visualizing messages. This tutorial explains how to run RViz2 to display the WAM-V and sensors that you are simulating with Gazebo.  Documentation for RViz2 has not been updated on the wiki, so for additional details you may be interested in looking at the [codebase](https://github.com/ros2/rviz/tree/humble) 

## Launching Gazebo
Run the simulation:

```
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta 
```
Leave this simulation running for the remainder of the tutorial. In the steps below, you will run two nodes from the launch file: one to publish the urdf to the `robot_description` topic, which makes the data available to RViz, and a second to launch RViz with a custom configuration that we have provided.  

## Running RViz
To open RViz with a configuration made for the WAM-V, open a new terminal and run:
```
ros2 launch vrx_gazebo rviz.launch.py
```

RViz should open and display the WAM-V and a camera! Try [driving around](https://github.com/osrf/vrx/wiki/teleop_tutorial) to see the different sensor measurements in RViz.


![rviz_video](images/rviz_video.gif)

## Customizing RViz
The example launch file above runs RViz with a preconfigured set of topics. You can add, remove, and edit topics and more from within the RViz GUI to better visualize your robot.
By default RViz will look for transforms and try to display all of the links and joints specified in the urdf.  Since we are not providing all of these transforms, RViz reports an error with the RobotModel and you may want to disable those visuals.  You can individually select or deselect elements as shown below.
![Screenshot from 2023-06-26 10-01-04](https://github.com/osrf/vrx/assets/61019526/5ee886a2-19a5-4886-8bf1-5535f000d9a5)
|Back: [Using the Acoustic Pinger](https://github.com/osrf/vrx/wiki/Acoustic-pinger_tutorial) |Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|
|:--|--:|
