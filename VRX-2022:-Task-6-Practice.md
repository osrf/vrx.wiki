# Task 6: Scan, Dock, and Deliver Practice Worlds

In each example world a RoboX Light Buoy is added and the system must find the light buoy, read the code, and infer the correct dock from the light sequence.

* `scan_dock_deliver0.world`: Easy environment.  Correct bay is the red_rectangle (color sequence is "red" "green" "yellow") directly ahead of the WAM-V in its initial position. 
* `scan_dock_deliver1.world`: Medium difficulty environment.  Correct bay is the yellow_circle.
* `scan_dock_deliver2.world`: Hard difficulty environment.   The correct bay is yellow_triangle.

For each world, the placard targets keep the same position relative to the rest of the dock.

The tutorial for this task can be found [here](https://github.com/osrf/vrx/wiki/vrx_2022-scan_dock_deliver_task).

### scan_dock_deliver0.world ###
Easy environment with the dock bays facing the WAM-V.

![scandock0.png](images/2022_practice_world_sdd_0.png)

### scan_dock_deliver1.world ###
Medium difficulty environment with the dock bay directions offset from the WAM-V heading.

![scandock1.png](images/2022_practice_world_sdd_1.png)

### scan_dock_deliver2.world ###
Difficult environment with the dock bays nearly perpendicular to the WAM-V initial heading. 

![scandock2b.png](images/2022_practice_world_sdd_2.png)

<!-- ### Development and Debugging Recommendations ###

Additional points are awarded when correctly reporting the color sequence through the ROS service API.  For example, for `scan_dock_deliver0.world` if you call the service with the correct color sequence:

```
rosservice call /vrx/scan_dock_deliver/color_sequence "red" "green" "yellow"
```

1. The service will return `success: True` - the service returns this as long as the color sequence is valid (has three items, etc.)  Even if the sequence is incorrect ,it will return `success: True`
2. In the Gazebo terminal stdout will report some debugging information, e.g.,
```[ INFO] [1570143447.600037397, 12.694000000]: Color sequence submission received
[ INFO] [1570143447.600102983, 12.694000000]: Received color sequence is correct.  Additional points will be scored.
```
3. The score will be incremented, which you can see with ` rostopic echo /vrx/task/info`

The [VRX Tasks: Examples](https://github.com/osrf/vrx/wiki/vrx_2022-scan_dock_deliver_task) wiki provides general notes on the API and [Docking Details](https://github.com/osrf/vrx/wiki/tutorials-docking_details) wiki describes the how successful docking is determined and how the docking state is provided to stdout. -->

