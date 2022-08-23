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