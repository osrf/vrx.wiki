# Task 4: Acoustic Perception
![](images/acoustic_perception_2023.png)

## Summary
An underwater acoustic beacon broadcasts range, bearing and elevation indicating its position relative to the USV, with noise.  The objective of the task is to navigate to the beacon (within 1 m) as quickly as possible. 

## How to Run

### Step 1: Launch the example
```
ros2 launch vrx_gz competition.launch.py world:=acoustic_perception_task
```

### Step 2: Subscribe to the relevant topics 

- The acoustic beacon advertises the range, bearing and elevation from the WAM-V.  Subscribe to its topic (given as a [ros_gz_interfaces::msg::
ParamVec](https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_interfaces/msg/ParamVec.msg) message) via: 
```
ros2 topic echo /wamv/pingers/pinger/range_bearing
```
- For the timeout counter and your current score, subscribe to the `/vrx/task/info` topic:
```
ros2 topic echo /vrx/task/info
```

### Step 3: Complete the task
* In order to complete the task, you can manually drive the WAM-V towards the beacon with a gamepad:
```
ros2 launch vrx_gz usv_joy_teleop.launch
```
The overall performance for each run is scored based on the time it takes for the WAM-V to reach the beacon location.

|Back: [Perception](https://github.com/osrf/vrx/wiki/vrx_2023-perception_task)|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|Next: [Wildlife Encounter and Avoid](https://github.com/osrf/vrx/wiki/vrx_2023-wildlife_task)|
|:--|:-:|--:|
