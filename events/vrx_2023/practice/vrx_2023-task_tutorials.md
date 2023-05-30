# VRX Tasks: Examples

For each of the individual tasks in the 2023 VRX competition we provide examples of simulation worlds and Gazebo plugins to evaluate and score task performance.  General instructions pertaining to all tasks as well as instructions for running individual examples are given below.

### Notes
* Detailed descriptions of each task, its application interface (API) and scoring is included in the Task Descriptions and Technical Guide, available on the [VRX 2023 website](https://robotx.org/programs/vrx-2023/).
* For instructions on how to participate in each phase of the VRX 2023 competition, please see the [VRX 2023 Overview](https://github.com/osrf/vrx/wiki/vrx_2023-overview).

## General Instructions: ##

### Initial State ###
After launch, e.g., `ros2 launch vrx_gz competition.launch.py world:=sydney_regatta`, all examples given below should begin with the wamv floating on the water near the
shore, as shown:

![Initial position of WAM-V for VRX 2023](images/vrx_2023_initial.png)

Additional course elements will vary from task to task.

### Monitoring Task Status ###

The vrx task status message provides:

* task state {Initial, Ready, Running, Finished}
* current score
* timing information
* number of WAM-V collisions

Task status is published to `/vrx/task/info`.  We recommend that you monitor the task status during simulation. One way to do this, for example, is to run:

```
ros2 topic echo /vrx/task/info
```

### Driving instructions

In preparation for developing an automated solution, we recommend using a gamepad to drive the USV through the course. To get started quickly, try: 
  `ros2 launch vrx_gz usv_joy_teleop.launch`
  

For more guidance and information, check out the [Teleop tutorial](https://github.com/osrf/vrx/wiki/teleop_tutorial).

TODO: Include tutorial on driving via programming


## Individual Tasks ##
The following quick start instructions walk you through the initial process
of launching your environment and subscribing to any available task-specific messages.

TODO: Update placeholders with full tutorials

### Task 1: [Stationkeeping](https://github.com/osrf/vrx/wiki/vrx_2023-stationkeeping_task)

### Task 2: [Wayfinding](https://github.com/osrf/vrx/wiki/vrx_2023-wayfinding_task)

### Task 3: [Perception](https://github.com/osrf/vrx/wiki/vrx_2023-perception_task)

### Task 4: [Acoustic Perception](https://github.com/osrf/vrx/wiki/vrx_2023-acoustic_perception_task)

### Task 5: [Wildlife Encounter and Avoid](https://github.com/osrf/vrx/wiki/vrx_2023-wildlife_task)

### Task 6: [Follow the Path](https://github.com/osrf/vrx/wiki/vrx_2023-follow_the_path_task)

### Task 7: [Acoustic Tracking](https://github.com/osrf/vrx/wiki/vrx_2023-acoustic_tracking_task)

### Task 8: [Scan and Dock and Deliver](https://github.com/osrf/vrx/wiki/vrx_2023-scan_dock_deliver_task)

|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|Next: [Stationkeeping](https://github.com/osrf/vrx/wiki/vrx_2023-stationkeeping_task)|
|:--|--:|
