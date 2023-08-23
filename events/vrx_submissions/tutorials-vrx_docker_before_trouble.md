# Troubleshooting Prerequisites
These troubleshooting tutorials are intended to help find and resolve problems with competitor docker images. We therefore assume you have already completed the following steps:
* [Define compliant thruster and component configurations for your WAMV.](https://github.com/osrf/vrx/wiki/tutorials-thruster_component_config)
* [Build a competitor image](https://github.com/osrf/vrx/wiki/tutorials-vrx_make_competitor_image)
* Prepare the submission files for a [phase 1](https://github.com/osrf/vrx/wiki/vrx_2023-phase1_hello_world), [phase 2](https://github.com/osrf/vrx/wiki/vrx_2023-phase2_dress_rehearsal) or [phase 3](https://github.com/osrf/vrx/wiki/vrx_2023-phase3_challenge) submission.
* [Validate your submission files](https://github.com/osrf/vrx/wiki/vrx_2022-validation).
* [Run a trial with the vrx-docker server](https://github.com/osrf/vrx/wiki/vrx_2022-testing).

## Next Steps
If you have completed the steps above and playback of your trial shows that:
* either your WAMV does not move at all or 
* the behavior of your WAMV in the container does not match its behavior when run directly on a host system

then the problem may be your Docker image setup. This sequence of tutorials will guide you through the process of identifying and correcting docker-related problems.

|Back: [Troubleshooting Trial Runs](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_troubleshooting)  |Up: [VRX Docker Image Overview](https://github.com/osrf/vrx/wiki/tutorials-vrx_competitor_image)|Next: [Basic Debugging](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_debug_info)|
|:--|:-:|--:|
