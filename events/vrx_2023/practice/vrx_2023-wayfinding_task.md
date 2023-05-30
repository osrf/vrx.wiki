# Task 2: Wayfinding 

![](images/wayfinding_2023.png)
## Summary
Navigate through each of the published waypoints, such that vehicle achieves, as closely as possible, the positions and orientations specified.

## How to Run
### Step 1: Launch the example
```
ros2 launch vrx_gz competition.launch.py world:=wayfinding_task

```

### Step 2: Subscribe to relevant topics
* After starting the example, subscribe to the task-specific topics provided by the wayfinding scoring plugin.
    * The list of waypoints (given as a [geometry_msgs/msg/PoseArray](https://docs.ros2.org/foxy/api/geometry_msgs/msg/PoseArray.html) message):
```
rost2 opic echo /vrx/wayfinding/waypoints
```
* For the timeout counter and your current score, subscribe to the `/vrx/task/info` topic:
```
ros2 topic echo /vrx/task/info
```
### Step 3: Complete the task
* In order to complete the task, you can manually drive and orient the WAM-V to each of the waypoint positions with either a gamepad:
```
ros2 launch vrx_gz usv_joy_teleop.launch
```
For more guidance and information, check out the [Teleop tutorial](https://github.com/osrf/vrx/wiki/teleop_tutorial).

* Keep track of your minimum errors for each waypoint so far,
```
ros2 topic echo /vrx/wayfinding/min_errors
```
* and the mean of the minimum errors:
```
ros2 topic echo /vrx/wayfinding/mean_error
```
<!-- ### Notes
* You are encouraged to explore the scoring code, `wayfinding_scoring_plugin`, found [here](https://github.com/osrf/vrx/blob/master/vrx_gazebo/include/vrx_gazebo/wayfinding_scoring_plugin.hh). -->

|Back: [Stationkeeping](https://github.com/osrf/vrx/wiki/vrx_2023-stationkeeping_task)|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|Next: [Perception](https://github.com/osrf/vrx/wiki/vrx_2023-perception_task)|
|:--|:-:|--:|
