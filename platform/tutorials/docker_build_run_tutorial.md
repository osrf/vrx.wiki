# Build the VRX Image

## Get the Code:
Set up your workspace in the home directory of your host:
```bash
mkdir -p ~/vrx_ws/src
cd ~/vrx_ws/src
```

Clone the vrx source repository:
```bash
git clone https://github.com/osrf/vrx
```

## Build the VRX 2022 Docker image
Run:
```
cd vrx/docker
./build.bash vrx_noetic
```
The first time you run the build script it will download, install and compile a number of packages. This may take 10's of minutes to an hour depending on internet connection speed. If all goes well, the last lines of the output will look something like:

```bash
Built vrx_noetic:2021_07_06_1116 and tagged as vrx_noetic:latest
To run:
./run.bash vrx_noetic:latest
```

## Run the container 
Use the recommended run command to start a container from the image you just built:

```
./run.bash vrx_noetic:latest
```
If all has gone well, the final command will drop you into a bash prompt running inside the container. Your user information will match the user on the host that executed the command, and you should have access to your home directory.

## Open Additional Terminals
When working with the VRX simulation platform, it is often useful to open multiple bash terminals. The `join.bash` script provides an easy way to do this for users running the VRX Docker container. Simply run 
```bash
./join.bash vrx_noetic_runtime
```
to open a new bash session inside the container. Note that the name of the container is set in the run.bash script. If in doubt, you can list currently running containers using the `docker container ls` command. 

## Next: [Build the VRX Simulation Platform](https://github.com/osrf/vrx/wiki/vrx_build_test_tutorial)
