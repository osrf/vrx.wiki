# [Creating a Competitor Image](https://github.com/osrf/vrx/wiki/tutorials-vrx_make_competitor_image)
This sequence of tutorials describes required preparation, two alternative processes for creating a competitor image, and some minimal working examples.

## [Preparation](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_setup)
How to install required dependencies and set up a Dockerhub account.

## Image Development
Teams may use either of the two options below to create a competitor image:

### Option 1: [Interactive process using `docker commit`](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_interactive)
In this tutorial we open a terminal into a Docker image and save changes with the Docker commit command. The interactive process is more similar to the experience of developing directly on a machine, and thus has a lower barrier of entry for first-time Docker users. This is probably the fastest way to get started for new Docker users. 

### Option 2: [Scripted process using a `Dockerfile`](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_scripted)
This tutorial explains a fully automated and self-documenting process for building an image using a `Dockerfile`. This approach uses a more common workflow for Docker users, but requires more familiarity with Docker's concepts and practices.

## [Minimal Working Examples](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_mwes)
How to find and build the minimal working examples of competitor images provided in the `vrx-docker` repository.

## [Working with your container](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_commands)
A few simple commands for interacting with a running competitor container.

|Back: |Up: |Next Sequence: |
|:--|:-:|--:|  
|[Docker Orientation for VRX Competitors](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_orientation)|[VRX Docker Image Overview](https://github.com/osrf/vrx/wiki/tutorials-vrx_competitor_image)|[Troubleshooting Overview](https://github.com/osrf/vrx/wiki/tutorials-vrx_make_competitor_image)|
