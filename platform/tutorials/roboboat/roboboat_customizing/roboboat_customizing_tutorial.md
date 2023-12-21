# Overview
The purpose of this tutorial sequence is to demonstrate how to modify one of the provided Roboboat reference models.


# Creating your custom workspace

Create a workspace to store your brand new model named `my_roboboat`.

```bash
mkdir -p ~/gazebo_maritime/models/my_roboboat && cd ~/gazebo_maritime/models/my_roboboat
```
Let's download the template of this model:

```bash
curl https://raw.githubusercontent.com/wiki/osrf/vrx/files/my_roboboat/model.config -o model.config
curl https://raw.githubusercontent.com/wiki/osrf/vrx/files/my_roboboat/model.sdf -o model.sdf
mkdir meshes
curl https://raw.githubusercontent.com/wiki/osrf/vrx/files/my_roboboat/meshes/gps.dae -o meshes/gps.dae
curl https://raw.githubusercontent.com/wiki/osrf/vrx/files/my_roboboat/meshes/gps.png -o meshes/gps.png
```

For now, this is a very similar model to the RoboBoat01 available in VRX. Let's test it. Open the `<YOUR_VRX_WORKSPACE/src/vrx/vrx_gz/worlds/npark.sdf` file from your VRX workspace with your favorite editor. Then add your custom roboboat model within the `<world>` tag:

```xml
<!-- My custom roboboat -->
<include>
  <name>my_roboboat</name>
  <pose>-175 1120 0 0 0 3.14</pose>
  <uri>my_roboboat</uri>
</include>
```

Let's run Gazebo:

```bash
export GZ_SIM_RESOURCE_PATH=:$HOME/gazebo_maritime/models:$GZ_SIM_RESOURCE_PATH
ros2 launch vrx_gz competition.launch.py world:=nbpark
```

You should see your model successfully loaded within the Nathan Benderson park.

![Screenshot from 2023-12-21 21-30-00](https://github.com/osrf/vrx/assets/1440739/c063e306-9716-4aeb-8f0e-4636af8fa738)


