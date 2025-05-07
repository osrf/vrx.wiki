# Overview

* The WAM-V's behavior is determined by a set of [Gazebo Plugins](https://gazebosim.org/api/sim/8/createsystemplugins.html).
* The parameters related to hydrodynamics and propulsion characteristics are set in two `xacro` files.
* Hydrodynamic parameters such as drag and added mass are set in `wamv_gazebo_dynamics_plugin.xacro`
* Propulsion characteristics, such as force limits and linear/nonlinear mapping, are set in `wamv_gazebo_thruster_config.xacro`

Details for deriving many of the numerical values, as well as a greater dive into the theory, are discussed in this FAU Publication https://doi.org/10.1016/j.oceaneng.2016.09.037

## Contents
* [Adjusting Hydrodynamic Parameters](https://github.com/osrf/vrx/wiki/hydrodynamic_params_tutorial)

* [Adjusting Propulsion Characteristics]()

<!--
## Location and description of parameters 
| Description | File Location | Notes |
|-------------|---------------|------ |
| Hydrodynamic parameters (drag, added mass, etc.) | vrx_urdf/wamv_gazebo/urdf/dynamics/wamv_gazebo_dynamics_plugin.xacro | Current parameters based on FAU Publication https://doi.org/10.1016/j.oceaneng.2016.09.037 |
| Propulsion characteristics (linear or nonlinear mapping and force limits) | vrx_urdf/wamv_gazebo/urdf/thruster_layouts/wamv_gazebo_thruster_config.xacro | Nonlinear mapping is based on experimental results from FAU https://doi.org/10.1016/j.oceaneng.2016.09.037 |

We hope to provide support and tutorials for customizing these parameters in the near future.
-->