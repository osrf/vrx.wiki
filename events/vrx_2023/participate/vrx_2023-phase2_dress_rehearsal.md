# Phase 2 - Dress Rehearsal

For the 2023 Phase 2 - Dress Rehearsal, teams will submit their system so that it can be run against previously-unseen scenarios.
Teams have already been exposed to all of the tasks that will be present in the Dress Rehearsal scenarios.
A single system must be designed to solve any of the VRX 2023 tasks.

## What to expect

The VRX 2023 Task Descriptions and Technical Guide, available at the [VRX 2023 Competition website](https://robotx.org/programs/vrx-competition-2023/), contain all the details about the tasks and about the environmental envelope expected in the unseen competition scenarios.

## Preparing your system

To ensure that your system can adapt to previously-unseen scenarios, teams should test their system at least against all released sample tasks.

To help you prepare, we have provided 3 [example worlds](https://github.com/osrf/vrx/tree/main/vrx_gz/worlds/2023_practice) for each task in VRX 2023. These example worlds are roughly representative of the task configurations and environmental conditions specified in the task documentation. The [Phase 2 Practice Worlds tutorial](https://github.com//osrf/vrx/wiki/vrx_2023-phase2_practice_worlds) tutorial explains how these worlds are labeled and how to use them to practice for the competition.

For the evaluation of your Phase 2 submissions, the solutions will be run through each of the example worlds, along with some new configurations that are not released prior to the Phase 2 deadline.  The objective of this approach is to allow teams to practice with some of the actual scenarios they will see in the Phase 2 competition, so that they can compare their local performance with the results from the phase.  We also introduce new, previously-unseen scenarios, to exercise the solutions' ability to deal with new configurations and conditions.

## Submission process
To submit an entry, you must do the following:
* Create a solution to one or more tasks.
* [Create a Docker image containing your solution and upload it to Docker Hub.](https://github.com/osrf/vrx/wiki/tutorials-vrx_competitor_image)
* Create the required files described in the submission format section (below);
* Follow the instructions in the [submission process tutorial](https://github.com/osrf/vrx/wiki/vrx_2023-submission_process) to submit these files.

### Submission format
We expect to receive three files from each competitor prior to this event: 

* `dockerhub_image.txt`: Contains the name of the image to be pulled from DockerHub. 
* `thruster_config.yaml`: Defines the WAM-V thruster configuration ([see tutorial for examples](https://github.com/osrf/vrx/wiki/Customizing-the-WAM-V)).
* `component_config.yaml`: Defines the WAM-V component configuration ([see tutorial for examples](https://github.com/osrf/vrx/wiki/Customizing-the-WAM-V))..

#### Important: 
* If you're using a private DockerHub repository, please grant access to the `virtualrobotx` DockerHub user. Otherwise we will not be able to evaluate your submission.
* Follow the [WAMV Compliance Tutorial](https://github.com/osrf/vrx/wiki/wamv_compliance) to ensure your WAM-V configuration complies with the competition guidelines.

### Submission testing

Before submitting your pull request we recommend that you validate your submission and evaluate it to verify that it works as expected. See the following tutorials for a walk through of this process:
* [How to validate your submission](https://github.com/osrf/vrx/wiki/vrx_2023-validation)\*.
* [How to run a trial and score yourself](https://github.com/osrf/vrx/wiki/vrx_2023-testing)\*.

Once you submit the pull request, the VRX technical team will do two things before merging (accepting) the submission:

1. Check that the WAM-V thruster and component configuration complies with the configuration constraints described in the VRX Technical Guide.
2. Check that the DockerHub image is accessible by the `virtualrobotx` DockerHub user.

Once those two requirements are met, the pull request will be merged and your submission is considered ready.

## Important dates

| Date                          | Description                            |
|-------------------------------|----------------------------------------|
| 2023, October 2, 23:59 PDT    | Deadline for submitting your solution  |
| 2023, October 3, 23:59 PDT    | Deadline for submitting a correction   |
| 2023, October 10              | Results published                      |

**Note on submitting a correction**: we allocate an extra day in the schedule for fixing any problems related with the content of the submission files (e.g.: a noncompliant component or thruster configuration, a typo pointing to the DockerHub image, a problem with DockerHub permissions not letting us to download your solution image). Teams are not allowed to modify the DockerHub image after the deadline for submitting a solution.

## Scoring and Results

From the VRX Competition and Task Descriptions, "To be eligible for Phase 3, teams must submit their solution for automatic evaluation as described in the VRX Technical Guide." All teams that provide the three files will move on to Phase 3.

The submissions will be scored by the technical team and the scores will be made available to the teams, but the dress rehearsal score is not counted toward the final score. It is only for helping the teams get ready for the final.

### Note About Docker Optional Arguments

Some features of docker require extra command line arguments. If your team would like to specify an extra command line argument when executing your submitted docker image, please let the VRX Technical Team know as soon as possible by creating a new issue in the issue tracker. We will deal with these requests on a case by case basis.  We will make every effort to be as flexible as we can with the team solutions while providing a fair competition for all.  

We do not expect many teams to want or need the flexibility to add additional command line arguments, but in cases where it can allow teams to innovate without giving them an unfair competitive advantage, we want to work to make that happen.

|Back: [Phase 1: Hello World](https://github.com/osrf/vrx/wiki/vrx_2023-phase1_hello_world)|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|Next: [Phase 2 Practice Worlds](https://github.com/osrf/vrx/wiki/vrx_2023-phase2_practice_worlds)|
|:--|:-:|--:|
