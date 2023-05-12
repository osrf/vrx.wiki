# Using the Default WAM-V Configuration
Before we begin customizing the WAM-V, let's take a moment to examine the default configuration. The default WAM-V uses the H thruster configuration, and comes with three cameras, one laser, one ball shooter, one GPS, and one IMU.

To launch an example world using this configuration, run
```
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```
This should launch the Sydney Regatta world and spawn a WAM-V with components and thrusters closely resembling what is shown here:  

![default_wamv_2023](https://github.com/osrf/vrx/assets/8611855/6cece4a7-e943-4301-86fd-d7e2d092ab01)

|Back: [Sequence Overview](https://github.com/osrf/vrx/wiki/customizing_wamv_beginner_tutorial)|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|Next: [Creating an "Empty" WAM-V](https://github.com/osrf/vrx/wiki/empty_wamv_tutorial)|
|:--|:-:|--:|
