# Welcome to the VRX Wiki
This Wiki provides technical documentation and tutorials for the VRX Simulation Environment, as well as virtual events and competitions that the VRX environment supports.

## The VRX Simulation Environment

The versatile VRX Simulation Environment serves as an extensible framework dedicated to facilitating the design, development, and evaluation of uncrewed surface vessel (USV) autonomy. Initially conceived to address the demands of various competitions, such as:

- [2023 Virtual RobotX (VRX) Competition](https://github.com/osrf/vrx/wiki/vrx_2023-participation_overview)
- [2022 Virtual RobotX (VRX) Competition](https://robotx.org/programs/vrx-competition-2022/)
- 2020 Virtual Ocean Robotics Challenge (VORC)
- [2019 Virtual RobotX (VRX) Competition](https://robotx.org/programs/2019-virtual-robotx-competition/)
- [2019 RobotX Interactive Forum Hackathon (PDF)](https://robonation.org/app/uploads/sites/2/2019/09/2019-RobotX-Interactive-Forum-2019-Program.pdf)

Given the parallels with [RobotBoat](https://robonation.org/programs/roboboat/), the team has expanded the environment by incorporating worlds and models to specifically support teams engaged in developing [roboboat solutions](https://github.com/osrf/vrx/wiki/tutorials#roboboat).

The VRX simulation environment has been embraced by the maritime robotics research and development community, evolving to accommodate advancements in perception, learning, and control, along with exploring novel applications for USV capabilities. Refer to [citations](https://ieeexplore.ieee.org/document/8962724/citations?tabFilter=papers#citations) of our OCEANS paper for further details. Notable examples include:

- [Deep-Reinforcement-Learning-Based Motion Control for Unmanned Surface Vehicles with Environmental Disturbances](https://ieeexplore.ieee.org/document/10318284)
- [Dynamic Obstacle Avoidance for USVs Using Cross-Domain Deep Reinforcement Learning and Neural Network Model Predictive Controller](https://www.mdpi.com/1424-8220/23/7/3572)
- [Vision-Guided UAV Landing on a Swaying Ocean Platform in Simulation](https://ieeexplore.ieee.org/document/10249476)
- [COLREG-Compliant Simulation Environment for Verifying USV Motion Planning Algorithms](https://ieeexplore.ieee.org/document/10244676) with corresponding [source code](https://github.com/FieldRoboticsLab/MultiVessel_Simulation)
- [Multi-domain inspection of offshore wind farms using an autonomous surface vehicle](https://link.springer.com/article/10.1007/s42452-021-04451-5)


As of Release 2.0, the VRX Simulation Environment now runs with Gazebo Sim and ROS 2 by default. This is the recommended starting point for new users, and the tutorials linked below assume this configuration.

## [The VRX 2023 Competition](https://github.com/osrf/vrx/wiki/vrx_2023-participation_overview)
The VRX 2023 competition is coming up this fall! Follow the link above for an overview of the competition and information about how to participate.

## [Tutorials](https://github.com/osrf/vrx/wiki/tutorials)
How to use the VRX Simulation Environment.

## VRX Classic
Users who wish to maintain compatibility with Gazebo Classic and ROS 1 may do so by building against the `gazebo_classic` branch of this repository. 
* [Click here to access the Wiki pages for VRX Classic.](https://github.com/osrf/vrx/wiki/VRX-Classic-Home)
* **Important**: We will be transitioning the `gazebo_classic` branch from an officially supported branch to a community supported branch by Spring 2023.

## How to Cite

If you use the VRX simulation in your work, please cite our summary publication, "Toward Maritime Robotic Simulation in Gazebo".
```
@InProceedings{bingham19toward,
  Title                    = {Toward Maritime Robotic Simulation in Gazebo},
  Author                   = {Brian Bingham and Carlos Aguero and Michael McCarrin and Joseph Klamo and Joshua Malia and Kevin Allen and Tyler Lum and Marshall Rawson and Rumman Waqar},
  Booktitle                = {Proceedings of MTS/IEEE OCEANS Conference},
  Year                     = {2019},
  Address                  = {Seattle, WA},
  Month                    = {October}
}
```


