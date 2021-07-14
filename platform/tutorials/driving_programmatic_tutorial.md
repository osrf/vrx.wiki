# Programmatic Operation of WAM-V Thrusters
How to control the WAM-V thrusters by publishing messages to the appropriate ROS topics.

## List thruster topics
Each thruster has two associated topics


## rostopic pub

We can use the `rostopic pub` utility to publish individual messages

```
rostopic pub --once /wamv/thrusters/right_thrust_cmd std_msgs/Float32 "data: 1.0"
```

This will publish one message and cause the WAM-V to rotate about the z-axis.  The command will timeout after a pre-determined amount of time (the default is 1.0 s, but can be changed in the [wamv_gazebo_thruster_config.xacro](https://github.com/osrf/vrx/blob/master/wamv_gazebo/urdf/thruster_layouts/wamv_gazebo_thruster_config.xacro) SDF file).

## rqt_publisher

The [Thruster Articulation wiki](https://github.com/osrf/vrx/wiki/thruster_articulation_tutorial) illustrates how to use the `rqt_publisher` utility to publish thrust and articulation commands to the WAM-V propulsion system.  The [propulsion system is reconfigurable](https://github.com/osrf/vrx/wiki/tutorials-PropulsionConfiguration), so the interface may change (topic names, etc.) with different configurations, but the example uses the same `sandisland.launch` starting point.  The example shows how to publish commands to the appropriate ROS topics.

To extend the `rqt_publisher` example to a more general purpose programmatic interface users can take advantage of a number of ways to publish to the ROS API. The [ROS tutorials](http://wiki.ros.org/ROS/Tutorials) provide examples for writing publishers in C++ and Python.  The Mathworks provides examples of publishing from [MATLAB](https://www.mathworks.com/help/robotics/ref/robotics.publisher.html) or [Simulink](https://www.mathworks.com/help/robotics/ref/publish.html).  Tufts University developed a [LabView ROS interface](https://www.ni.com/en-gb/innovations/case-studies/19/introducing-labview-and-the-robot-operating-system-ros.html) that can publish these messages.
