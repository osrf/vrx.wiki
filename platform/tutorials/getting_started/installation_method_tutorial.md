# Choose your installation method. 
To build the VRX software, you need a development environment with the necessary dependencies installed (these include ROS, Gazebo and some utilities). There are two ways to do this:

### Option A: [Host Machine Installation (default)](https://github.com/osrf/vrx/wiki/preparing_system_tutorial)
Set up your host machine as your development environment. 
* This is the simplest configuration provided you are able to install the specific versions of Ubuntu/ROS/Gazebo listed in the [System Requirements](https://github.com/osrf/vrx/wiki/system_requirements).
* This is the default approach.

### Option B: [VRX Docker Container Installation](https://github.com/osrf/vrx/wiki/docker_install_tutorial)
Set up a Docker container with the necessary dependencies, and run VRX inside the container.
* This involves installing Docker, then installing dependencies into a Docker image.
* The image functions like a lightweight virtual machine that allows you to build and run VRX. 
* This option is a little more complex conceptually, but has the advantage of leaving the configuration of your host machine (mostly) undisturbed. 
* Choose this option if you are using the same host for multiple development projects that make use of different software environments (for example, different ROS versions), or just prefer not to install packages on your host system.

|Back: [Sequence Overview](https://github.com/osrf/vrx/wiki/getting_started_tutorial)|Top: [VRX Tutorials](https://github.com/osrf/vrx/wiki/tutorials)|Next (default): [Prepare Your System](https://github.com/osrf/vrx/wiki/preparing_system_tutorial)|
|:--|:-:|--:|
|||Next (docker alternative): [Prepare Your Docker Container](https://github.com/osrf/vrx/wiki/docker_install_tutorial)|
