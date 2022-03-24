# Overview

To participate in the VRX competition, teams must create a Docker image that runs their virtual autonomous system. This sequence of tutorials explains how to produce and interact with such and image.

## [Docker Orientation](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_orientation)
A brief explanation of Docker images and containers, and how they relate to the VRX competition.

## Creating a Competitor Image
<details>
<summary>These tutorials describe required preparation, two alternative processes for creating a competitor image, and some minimal working examples.</summary>

### [Preparation](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_setup)
How to install required dependencies and set up a Dockerhub account.

### [Interactive process using `docker commit`](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_interactive)
* In this tutorial we open a terminal into a Docker image and save changes with the Docker commit command.
* This is probably the fastest way to get started for new Docker users. 
* The interactive process is more similar to the experience of developing directly on a machine, and thus has a lower barrier of entry for first-time Docker users.

### [Scripted process using a `Dockerfile`](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_scripted)
* This tutorial explains a fully automated and self-documenting process for building an image using a `Dockerfile`.
* This approach uses a more common workflow for Docker users, but requires more familiarity with Docker's concepts and practices.

### [Minimal Working Examples](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_mwes)
How to find and build the minimal working examples of competitor images provided in the `vrx-docker` repository.

</details>

## [Working with your container](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_commands)
A few simple commands for interacting with a running competitor container.

## [Troubleshooting trial runs](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_troubleshooting)
Overview of how to test and debug a competitor image. Specific topics covered in this tutorial include:

### [Get basic debugging information](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_debug_info)

### [Inspect a running container](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_inspect)

### [Run your container manually](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_manual_run)
 
### [Run a trial manually](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_manual_trial)

