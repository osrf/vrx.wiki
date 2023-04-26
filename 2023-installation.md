## Installation

### Prerequisite

* Platform: Ubuntu 22.04 (Jammy)
* Gazebo Garden
* ROS 2 Humble

See Installation instructions for:

* Gazebo Garden: https://gazebosim.org/docs/garden/install
* ROS 2 Humble: https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html


### Installation from Source
1. Open a terminal and source your ROS 2 installation.

   ```
   source /opt/ros/humble/setup.bash
   ```

1. Create a colcon workspace and clone the vrx repository

    ```
    mkdir -p ~/vrx_ws/src
    cd ~/vrx_ws/src
    git clone https://github.com/osrf/vrx.git
    ```

1. Clone the `ros_gz` repository and check out the `humble` branch

    ```
    cd ~/vrx_ws/src
    git clone https://github.com/gazebosim/ros_gz.git -b humble
    ```

1. Build the workspace

    ```
    cd ~/vrx_ws
    GZ_VERSION=garden colcon build --merge-install
    ```

    Note: Make sure to set the `GZ_VERSION` to `garden`. This is needed for building the `ros_gz` package.

1. Install dependencies
    ```
    sudo apt install python3-sdformat13
    ```
