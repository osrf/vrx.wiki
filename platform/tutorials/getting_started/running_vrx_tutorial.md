This pages provides a description of the environment and demonstrates how to spawn a USV in this world. It also assume that you have gone through the [installation_tutorial tutorial](https://github.com/osrf/vrx/wiki/2023/installation_tutorial) and are familiar with the basics of running the Gazebo simulator and ROS development tools.

## The Sydney Regatta environment

The entire Sydney International Regatta Centre, venue for the 2023 RobotX competition.

![VRX](https://github.com/osrf/vrx/blob/main/images/sydney_regatta_gzsim.png)

## Set `PYTHONPATH` environment variable
```
export PYTHONPATH=$PYTHONPATH:<YOUR_GAZEBO_WS>/install/lib/python
```
Here's an example:
```
export PYTHONPATH=$PYTHONPATH:/home/caguero/garden_ws/install/lib/python
```

## Spawn Location

This can take some time due to size of the environment. The first time this world is launched, it will also download 3D models from the [vrx collection on Fuel](https://app.ignitionrobotics.org/OpenRobotics/fuel/collections/vrx)

```sh
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```


|Back: [Installing VRX](https://github.com/osrf/vrx/wiki/installation_tutorial)|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|
|:--|--:|
