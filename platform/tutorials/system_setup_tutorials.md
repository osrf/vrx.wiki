# System Setup

## System Requirements
* Make sure to review the [System Requirements](https://github.com/osrf/vrx/wiki/system_requirements) before you begin.    

## Set up Your Development Environment
To build the VRX software, you need to set up a development environment with the necessary dependencies installed (these include ROS, Gazebo and some utilities). There are two ways to do this:

### [Configure Your Host Machine](https://github.com/osrf/vrx/wiki/host_install_tutorial)
Set up your host machine as your development environment. This involves installing all dependencies on the host itself. This is the simplest option provided you are willing to configure your machine to use the specific version of Ubuntu/ROS/Gazebo listed in the [System Requirements](https://github.com/osrf/vrx/wiki/system_requirements).

### [Use a Docker Image](https://github.com/osrf/vrx/wiki/docker_install_tutorial)
Install Docker on your Linux host and build a Docker container that has the necessary dependencies installed inside it. This option is a little more complex conceptually, but has the advantage of leaving the configuration of your host machine (mostly) undisturbed. Use this option if you are using the same host for multiple development projects that make use of different software environments (for example, different ROS versions), or just prefer not to install packages on your host system.

## [Build the VRX Platform](https://github.com/osrf/vrx/wiki/vrx_build_test_tutorial)
This tutorial walks you through building and running the VRX software itself.
