# VRX Tasks: Examples

For each of the individual tasks in the 2022 VRX competition we provide examples of simulation worlds and Gazebo plugins to evaluate and score task performance.  General instructions pertaining to all tasks as well as instructions for running individual examples are given below.

### Notes
* Detailed descriptions of each task, its application interface (API) and scoring is included in the Task Descriptions and Technical Guide, available on the [VRX 2022 website](https://robotx.org/programs/vrx-competition-2022/).
* For instructions on how to participate in each phase of the VRX 2022 competition, please see the [VRX 2022 Overview](https://github.com/osrf/vrx/wiki/vrx_2022-overview).

## General Instructions: ##

### Initial State ###
After launch, e.g., `roslaunch vrx_gazebo sydneyregatta.launch`, all examples given below should begin with the wamv floating on the water near the
shore, as shown:

![Initial position of WAM-V for VRX 2022](images/vrx_2022_initial.png)

Additional course elements will vary from task to task.

### Monitoring Task Status ###

The [vrx_gazebo/Task](https://github.com/osrf/vrx/blob/master/vrx_gazebo/msg/Task.msg) status message includes:

* task state {Initial, Ready, Running, Finished}
* current score
* timing information
* number of WAM-V collisions

Task status is published to `/vrx/task/info`.  We recommend that you monitor the task status during simulation. One way to do this, for example, is to run:

```
rostopic echo /vrx/task/info
```

### Driving instructions

In preparation for developing an automated solution, we recommend using a gamepad or keyboard to drive the USV through the course. To get started quickly, try: 
  * Gamepad: `roslaunch vrx_gazebo usv_joydrive.launch`
  * Keyboard: `roslaunch vrx_gazebo usv_keydrive.launch`

For more guidance and information, check out the [Driving tutorial](https://github.com/osrf/vrx/wiki/vrx_classic_driving_overview_tutorial).


## Individual Tasks ##
The following quick start instructions walk you through the initial process
of launching your environment and subscribing to any available task-specific messages.

### Task 1: [Station Keeping](https://github.com/osrf/vrx/wiki/vrx_2022-station_keeping_task)

### Task 2: [Wayfinding](https://github.com/osrf/vrx/wiki/vrx_2022-wayfinding_task)

### Task 3: [Perception](https://github.com/osrf/vrx/wiki/vrx_2022-perception_task)

### Task 4: [Wildlife Encounter and Avoid](https://github.com/osrf/vrx/wiki/vrx_2022-wildlife_task)

### Task 5: [Channel Navigation, Acoustic Beacon Localization and Obstacle Avoidance](https://github.com/osrf/vrx/wiki/vrx_2022-gymkhana_task)

### Task 6: [Scan and Dock and Deliver](https://github.com/osrf/vrx/wiki/vrx_2022-scan_dock_deliver_task)

