# Task 2: Wayfinding Practice Worlds
**Under construction**: This tutorial is in the process of being updated for VRX 2022. For the VRX 2019 tutorial, see [Phase 2 Task Practice 2019](https://github.com/osrf/vrx/wiki/vrx_2019-phase2_practice)

## Task 2: Wayfinding ##
The three example worlds provided for the Wayfinding task are as follows:

* `wayfinding0.world`: Easy environment. Three waypoints, relatively close together.
* `wayfinding1.world`: Medium difficulty environment. Four waypoints, more widely dispersed.
* `wayfinding2.world`: Hard difficulty environment.  Five waypoints in a more challenging arrangement.

See below for screenshots showing the arrangement of waypoints in each example world.

### Development and Debugging Tips ###

The waypoints (goal poses) for each trial are available via ROS topic:
```
rostopic echo /vrx/wayfinding/waypoints 
```

The waypoint error metrics are also available, e.g.,
```
rostopic echo /vrx/wayfinding/min_errors 
rostopic echo /vrx/wayfinding/mean_error 
```

Note: As discussed in the current VRX Competition and Task Descriptions document, the following ROS API topics are only available for development/debugging, they will not be available to the team's software during scored runs of the competition.

* `/vrx/wayfinding/min_errors`
* `/vrx/wayfinding/mean_error`

### wayfinding0.world ###

Easy environment. Three waypoints, relatively close together.

![wayfinding0.png](images/1116678533-wayfinding0.png)

### wayfinding1.world ###

Medium difficulty environment. Four waypoints, more widely dispersed.

![wayfinding1.png](images/33173320-wayfinding1.png)

### wayfinding2.world ###

Hard difficulty environment.  Five waypoints in a more challenging arrangement.

![wayfinding2.png](images/1278469224-wayfinding2.png)

## Task 3: Perception ##
The three example worlds provided for the Perception task are as follows:

* `perception0.world`: Easy environment.
* `perception1.world`: Medium difficulty environment.
* `perception2.world`: Hard difficulty environment.

See below for screenshots showing the objects spawn in each trial.

### perception0.world ###

In this world, there is up to one object per trial.

![perception_0.png](images/851874491-perception_0.png)

### perception1.world ###

In this world, there is up to two objects per trial and even repeated models.

![perception_1.png](images/3018688757-perception_1.png)

### perception2.world ###

In this world, there is up to six objects per trial, partial occlusions and objects at long distance.

![perception_2.png](images/1612892141-perception_2.png)

## Task 4: Navigation ##
The three example worlds provided for the Navigation task are as follows:

* `nav_challenge0.world`: Easy environment.
* `nav_challenge1.world`: Medium difficulty environment.
* `nav_challenge2.world`: Hard difficulty environment.

See below for screenshots showing the arrangement of the navigation course in each example world.

### nav_challenge0.world ###

This is very similar to the RobotX navigation channel.

![nav_0.png](images/3581781577-nav_0.png)

### nav_challenge1.world ###

This layout has low obstacle density.

![nav_1.png](images/2459925737-nav_1.png)

### nav_challenge2.world ###

This is the hardest layout! Medium obstacle density.

![nav_2.png](images/3187437283-nav_2.png)


## Task 5: Dock ##

Three example worlds are supplied to represent three potential trials of the Dock task.

* `dock0.world`: Easy environment.  Correct bay is the red_cross directly ahead of the WAM-V in its initial position.
* `dock1.world`: Medium difficulty environment.  Correct bay is the green_triangle.
* `dock2.world`: Hard difficulty environment.   The correct bay is red_triangle.

### dock0.world ###

Easy environment.  Correct bay is the red_cross directly ahead of the WAM-V in its initial position.

![dock0.png](images/81999219-dock0.png)

### dock1.world ###

 Medium difficulty environment.  Correct bay is the green_triangle.

![dock1.png](images/3348985337-dock1.png)

### dock2.world ###

Hard difficulty environment.  The correct bay is red_triangle.

![dock2b.png](images/2950511854-dock2b.png)

### Development and Debugging Recommendations ###

The [VRX Tasks: Examples](https://github.com/osrf/vrx/wiki/vrx_2019-task_tutorials#markdown-header-5-and-6-dock-and-scan-and-dock) wiki provides general notes on the API and [Docking Details](https://github.com/osrf/vrx/wiki/tutorials-docking_details) wiki describes the how successful docking is determined and how the docking state is provided to stdout.

## Task 6: Scan-and-Dock ##

The three example trials for this task have the same environmental and dock layout of Task 5: Dock, described above.  In each example world a RoboX Light Buoy is added and the system must find the light buoy, read the code, and infer the correct dock from the light sequence.  

* `scan_and_dock0.world`: Easy environment.  Correct bay is the red_cross (color sequence is "red" "green" "blue") directly ahead of the WAM-V in its initial position.  Light buoy is immediately visible.  
* `scan_and_dock1.world`: Medium difficulty environment.  Correct bay is the green_triangle.
* `scan_and_dock2.world`: Hard difficulty environment.   The correct bay is red_triangle.

### scan_and_dock0.world ###

![scandock0.png](images/2522946443-scandock0.png)

### scan_and_dock1.world ###

![scandock1.png](images/2101582440-scandock1.png)

### scan_and_dock2.world ###

![scandock2b.png](images/1386018359-scandock2b.png)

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
