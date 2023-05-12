# Using the Default WAM-V Configuration
Before we begin customizing the WAM-V, let's take a moment to examine the default configuration. The default WAM-V uses the H thruster configuration, and comes with three cameras, one laser, one ball shooter, one GPS, and one IMU.

To launch an example world using this configuration, run
```
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```
This should launch the Sydney Regatta world and spawn a WAM-V with components and thrusters closely resembling what is shown here:  

![Screenshot from 2022-12-22 21-39-08](https://user-images.githubusercontent.com/1440739/209224230-708b97cc-e00d-4f2d-8dce-e8c91cd534b3.png)

|Back: [Sequence Overview](https://github.com/osrf/vrx/wiki/customizing_wamv_beginner_tutorial)|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|Next: [Creating an "Empty" WAM-V](https://github.com/osrf/vrx/wiki/empty_wamv_tutorial)|
|:--|:-:|--:|
