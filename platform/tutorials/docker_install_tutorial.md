# Run VRX Using a Docker Container
Instead of installing ROS and other dependencies directly on your host machine, you can use a Docker Container to create the environment you need to build and run the VRX simulation platform. 

## Step 1: Install Dependencies
* Follow the [Docker installation instructions](https://docs.docker.com/engine/install/ubuntu/) to install Docker.
* Complete the [Linux Postinstall steps](https://docs.docker.com/engine/install/linux-postinstall/) to allow you to manage Docker as a non-root user.
* Follow Nvidia's instructions to install the [Nvidia Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#setting-up-nvidia-container-toolkit) for Ubuntu.
* Install [Rocker](https://github.com/osrf/rocker) using one of the methods given in the official [installation instructions](https://github.com/osrf/rocker#installation) (either using `apt` with the Debian package or using `pip` install).

## Step 2: [Build and Run the VRX Image](https://github.com/osrf/vrx/wiki/docker_build_run_tutorial)
These instructions walk you through building and running a Docker image that contains all the dependencies needed to build and use the VRX simulation platform.

## Next: [Build the VRX Simulation Platform](https://github.com/osrf/vrx/wiki/vrx_build_test_tutorial)
This tutorial walks you through building the VRX software itself.
