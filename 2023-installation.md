## Installation

### Prerequsite

* Platform: Ubuntu 22.04 (Focal)
* Ignition Garden
* ROS2 Humble

See Installation instructions for:

* Ignition Garden: https://gazebosim.org/docs/garden/install
* ROS2 Humble: https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html


### Installation from Source

1. Create a colcon workspace and clone the vrx repository

    ```
    mkdir -p ~/vrx_ws/src
    cd ~/vrx_ws/src
    git clone https://github.com/osrf/vrx.git -b gazebosim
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


