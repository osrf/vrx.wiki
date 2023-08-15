# Phase 1: Hello World

This simple check encourages teams to start early and is a means to identify technical issues with the simulation environment. The goal of this phase is for teams to demonstrate that they can run the VRX simulation environment locally, on their own computers, and to demonstrate early prototype solutions to the VRX tasks.

**New**: To encourage teams to familiarize themselves with the submission process for later phases, we are now requesting that teams also submit a minimal Docker image and WAM-V configuration along with your video. See below for details.

## Deliverables
The deliverables in this phase consist of a video and a minimal competitor image with WAM-V configuration files.

### Video Deliverable

The primary deliverable for this stage of the VRX challenge is an online video. The content of the video is intentionally open-ended. We encourage you to think creatively about how you present your current status. The only requirement is that your video demonstrate that your team has been able to setup the VRX environment locally. To take it to the next level, we suggest teams consider including more information about their status and to show off what they have been able to achieve.  Consider the submission a highlight video of your team's status.  

Videos should be limited to no more than 5 minutes in length.

### Competitor Image Deliverable

In addition to the video, teams should also create and submit a minimal working system, packaged as a Docker image with two WAM-V configuration files. Note that the system does not have to solve any of the tasks yet; the sole purpose of this exercise is to take an early look at the process of packaging your submission for phases two and three. The files needed for this deliverable can be produced by walking through the following tutorials (no customization required):
* [Docker Orientation for VRX Competitors](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_orientation)
* [Creating a Competitor Image](https://github.com/osrf/vrx/wiki/tutorials-vrx_competitor_image)
* [Customizing the WAM-V](https://github.com/osrf/vrx/wiki/Customizing-the-WAM-V)

## Resources for preparing your system

* Teams have access to the [VRX code, documentation and tutorials](https://github.com/osrf/vrx) to support setting up their local development environment.
* The VRX 2023 Task Descriptions document, available on the [VRX website](https://robotx.org/vrx-2023), has all the details about the tasks and about the environmental envelope expected in the unseen competition scenarios.
* For technical support, teams are encouraged to submit to the [VRX issue tracker](https://github.com/osrf/vrx/issues).

## Submission process
To submit an entry, you must do the following:
* Create the required files described in the submission format section (below);
* Follow the instructions in the [submission process tutorial](https://github.com/osrf/vrx/wiki/vrx_2023-submission_process) to submit these files.

### Submission format
We expect to receive four files from each competitor prior to this event: 

* `video_link.txt`: Contains only the URL to the team's online video submission
* `dockerhub_image.txt`: Contains the name of the image to be pulled from DockerHub. 
* `thruster_config.yaml`: Defines the WAM-V thruster configuration ([see tutorial for examples](https://github.com/osrf/vrx/wiki/Customizing-the-WAM-V)).
* `component_config.yaml`: Defines the WAM-V component configuration ([see tutorial for examples](https://github.com/osrf/vrx/wiki/Customizing-the-WAM-V)).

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
| Date                           | Description                            |
|--------------------------------|----------------------------------------|
| 2023, September 4, 23:59 PST   | Deadline for submitting your video     |
| 2023, September 5, 23:59 PST   | Deadline for submitting a correction   |
| 2023, September 6              | Results published                      |

Note on submitting a correction: We allocate an extra day in the schedule for fixing any problems related with the content of `video_link.txt` (e.g.: A typo writing the URL of the video). Teams are not allowed to modify the video after the initial video submission deadline.

## Prizes

While there is no official prizes for this first phase, if there are outstanding entries we hope to be able to recognize them appropriately.

|Back: [Overview](https://github.com/osrf/vrx/wiki/vrx_2023-participation_overview)|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|Next: [Phase 2: Dress Rehearsal](https://github.com/osrf/vrx/wiki/vrx_2023-phase2_dress_rehearsal)|
|:--|:-:|--:|
