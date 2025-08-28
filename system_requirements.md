# System Requirements for Running VRX
The requirements below apply to VRX 2.0.0 and above (used in the VRX 2023 competition). For older versions, see the [requirements for VRX Classic](https://github.com/osrf/vrx/wiki/system_requirements_classic).

## Recommended system setup

### Hardware

In order to run VRX we recommend the following minimum hardware:

- Modern multi-core CPU, e.g. Intel Core i5
- 8 Gb of RAM
- Nvidia Graphics Card, e.g. Nvidia RTX 3060

Though other hardware configurations may be possible, we only offer official support for systems meeting the above specifications.

The system can be run without a dedicated GPU, but the Gazebo simulation will run much faster (should run in real-time) with access to a GPU.  Without a GPU the simulation is likely to run significantly slower than real-time.

### Software

The [system setup tutorials](https://github.com/osrf/vrx/wiki/tutorials) provide instructions for installing this environment directly on your host computer or by using a Docker container.

The VRX software support is provided for the following software environment:

- Ubuntu Desktop 24.04 Noble (64-bit)
- Gazebo Sim 8.0.0+ (Gazebo Harmonic)
- ROS 2 Jazzy

### Peripherals ###

We also recommend having a gamepad for testing when driving the WAM-V in the simulated world. In the examples we use a Logitech F310 ([walmart](https://www.walmart.com/ip/Logitech-F310-GamePad/16419686)).
