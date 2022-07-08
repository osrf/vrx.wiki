## Installation

### Prerequsite

* Platform: Ubuntu 20.04 (Focal)
* Ignition Fortress
* ROS2 Galactic

See Installation instructions for:

* Ignition Fortress: https://ignitionrobotics.org/docs/fortress

* ROS2 Galactic:  https://docs.ros.org/en/galactic/Installation/Ubuntu-Install-Debians.html


### Installation from Source

1. Create a colcon workspace and clone the vrx repository

    ```
    mkdir -p ~/vrx_ws/src
    cd ~/vrx_ws/src
    git clone https://github.com/osrf/vrx.git -b gazebosim
    ```

1. Clone the `ros_ign` repository and check out the `galactic` branch

    ```
    cd ~/vrx_ws/src
    git clone https://github.com/ignitionrobotics/ros_ign.git -b galactic
    ```

1. Build the workspace

    ```
    cd ~/vrx_ws
    IGNITION_VERSION=fortress colcon build --merge-install
    ```

    Note: Make sure to set the `IGNITION_VERSION` to `fortress`. This is needed for building the `ros_ign` package.


