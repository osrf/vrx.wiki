# Task 6: Scan, Dock, and Deliver Practice Worlds

The three example trials for this task have the same environmental and dock layout of Task 5: Dock, described above.  In each example world a RoboX Light Buoy is added and the system must find the light buoy, read the code, and infer the correct dock from the light sequence.  

* `scan_dock_deliver0.world`: Easy environment.  Correct bay is the red_rectangle (color sequence is "red" "green" "yellow") directly ahead of the WAM-V in its initial position.  Light buoy is immediately visible.  
* `scan_dock_deliver1.world`: Medium difficulty environment.  Correct bay is the yellow_circle.
* `scan_dock_deliver2.world`: Hard difficulty environment.   The correct bay is yellow_triangle.

### scan_and_dock0.world ###

![scandock0.png](images/2022_practice_world_sdd_0.png)

### scan_and_dock1.world ###

![scandock1.png](images/2022_practice_world_sdd_1.png)

### scan_and_dock2.world ###

![scandock2b.png](images/2022_practice_world_sdd_2.png)

### Development and Debugging Recommendations ###

Additional points are awarded when correctly reporting the color sequence through the ROS service API.  For example, for `scan_and_dock0.world` if you call the service with the correct color sequence:

```
rosservice call /vrx/scan_dock/color_sequence "red" "green" "blue"
```

1. The service will return `success: True` - the service returns this as long as the color sequence is valid (has three items, etc.)  Even if the sequence is incorrect ,it will return `success: True`
2. In the Gazebo terminal stdout will report some debugging information, e.g.,
```[ INFO] [1570143447.600037397, 12.694000000]: Color sequence submission received
[ INFO] [1570143447.600102983, 12.694000000]: Received color sequence is correct.  Additional points will be scored.
[Msg] Adding <10> points for correct reporting of color sequence
```
3. The score will be incremented, which you can see with ` rostopic echo /vrx/task/info`

The [VRX Tasks: Examples](https://github.com/osrf/vrx/wiki/vrx_2019-task_tutorials#markdown-header-5-and-6-dock-and-scan-and-dock) wiki provides general notes on the API and [Docking Details](https://github.com/osrf/vrx/wiki/tutorials-docking_details) wiki describes the how successful docking is determined and how the docking state is provided to stdout.

