# WAM-V Teleoperation
This guide explains how to manually control (teleoperate) the WAM-V using either a keyboard or a gamepad.

## Start the simulation
We first start the simulation, as we did in the [Sand Island Basic Tutorial](https://github.com/osrf/vrx/wiki/tutorials-Sand_Island_Basic), with the command:

```
roslaunch vrx_gazebo sandisland.launch
```

This launches an environment with a WAM-V that uses the ["H" propulsion configuration](https://github.com/osrf/vrx/wiki/tutorials-PropulsionConfiguration) of two fixed aft thrusters, controlled by the `left_thrust_cmd` and  `right_thrust_cmd` topics. 

**Note**: some customization is required to support teleoperation of other thruster configurations.  



Next, follow the steps below to control the WAM-V using either keyboard or gamepad teleoperation.

## Keyboard Teleoperation

To try out keyboard teleoperation, use the included example launch file: 

```
roslaunch vrx_gazebo usv_keydrive.launch
```
Read the onscreen instructions for the relevant keyboard mappings for controlling the thruster speed and thruster articulation.  

### Implementation Details
* We use the [teleop_twist_keyboard](http://wiki.ros.org/teleop_twist_keyboard) package, along with a custom [twist2thrust.py]( https://github.com/osrf/vrx/blob/master/vrx_gazebo/nodes/twist2thrust.py) node to convert the Twist messages to two Float32 messages for the left and right thrusters.
* The `i` / `,` keys command forward/reverse velocity (twist.linear.x) which is mapped to axial thrust (right+left) 
* The `j` / `l` keys command counter-clockwise/clockwise rotational velocity (twist.linear.z) which is mapped to differential thrust (usvdrive.right-usvdrive.left).
* Thruster articulation is enabled by default (see the [Thruster Articulation](https://github.com/osrf/vrx/wiki/tutorials-thruster_articulation) page for configuration details)
```
Reading from the keyboard and Publishing Thrust Angles!
---------------------------
Change Thrust Angle clockwise: h
Change Thrust Angle counter-clockwise: ;
```

* See the [Keydrive Details](https://github.com/osrf/vrx/wiki/tutorials-keydrive_details) page for the details of how keyboard teleop is setup for the example WAM-V configurations.

## Gamepad Teleoperation

To enable teleoperation using a gamepad, run: 

```
roslaunch vrx_gazebo usv_joydrive.launch
```
The gamepad drives the left and right thrusters directly - similar to a [differential drive wheeled robot](http://planning.cs.uiuc.edu/node659.html).

* the left stick up/down axis (axis 1) is mapped to the left thruster forward/reverse,
* the right stick up/down axis (axis 3) is mapped to the right thruster forward/reverse
* the right stick left/right axis (axis 2) is mapped to rotating the thrusters clockwise/counter-clockwise
  
Therefore, pushing both sticks forward should cause the WAM-V to drive forward.



### Notes for Logitech F310:
If you are using the default configuration:
* Make sure the [Mode light](http://support.logitech.com/en_my/article/21691?product=a0qi00000069ueWAAQ) is unlit.
* The switch on the bottom of the controller must be set to "D", not "X".

### Implementation Details
* We use the [joy](http://wiki.ros.org/joy) and [joy_teleop](http://wiki.ros.org/joy_teleop) packages, along with a custom [twist2thrust.py]( https://github.com/osrf/vrx/blob/master/vrx_gazebo/nodes/twist2thrust.py) node to convert Twist messages from the standard teleop to two Float32 messages for the thruster plugin.
* If you are using a different input device compatible with the joy package, you can edit the [diffdrive.yaml](https://github.com/osrf/vrx/blob/master/vrx_gazebo/config/diffdrive.yaml) configuration file so that the pertinent axis of your device are used.

[[/images/joydrive_graph.png|ALT TEXT]]

