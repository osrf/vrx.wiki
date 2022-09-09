This pages provides a description of the environment and demonstrates how to spawn a USV in this world. It also assume that you have gone through the [installation tutorial](https://github.com/osrf/vrx/wiki/2023/installation) and are familiar with the basics of running the Gazebo simulator and ROS development tools.

# The Sydney Regatta environment

The entire Sydney International Regatta Centre, venue for the 2023 RobotX competition.

![VRX](https://github.com/osrf/vrx/blob/master/images/sydney_regatta.png)


# Spawn Location

1. This can take some time due to size of the environment. The first time this world is launched, it will also download 3D models from the [vrx collection on Fuel](https://app.ignitionrobotics.org/OpenRobotics/fuel/collections/vrx)

    ```sh
    ros2 launch vrx_ros competition_local.launch.py ign_args:="-v 4 -r sydney_regatta.sdf"
    ```

2. Spawn the WAM-V:

    ```sh
    ros2 launch vrx_ign spawn.launch.py name:=wamv world:=sydney_regatta model:=wam-v x:=-532 y:=162 z:=0 R:=0 P:=0 Y:=1
    ```

## Gamepad Teleoperation

To enable teleoperation using a gamepad, run:

```
ros2 launch vrx_ign usv_joy_teleop.py
```

The gamepad drives the left and right thrusters directly - similar to a [differential drive wheeled robot](http://planning.cs.uiuc.edu/node659.html).

You should press the `LB` button while commanding the WAM-V (dead man's switch).
The left stick up/down axis is mapped to the left thruster forward/reverse,
the right stick up/down axis is mapped to the right thruster forward/reverse,
the left stick left/right axis is mapped to rotating the left thruster clockwise/counter-clockwise
the right stick left/right axis is mapped to rotating the right thruster clockwise/counter-clockwise.
Therefore, pushing both sticks forward should cause the WAM-V to drive forward.

You can activate the ball shooter with the `x` button.