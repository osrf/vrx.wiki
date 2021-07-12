# Propulsion: Thruster Articulation #

## Description  ##

The VRX simulator supports the ability to rotate thrusters to change the direction of their thrust. This capability is enabled by default.

## Control thruster articulation with `rqt_publisher`
The `rqt_publisher` tool provides a convenient graphical interface for experimenting with thruster articulation parameters. To set it up, first launch the example world:

```
roslaunch vrx_gazebo vrx.launch
```
This will launch and environment containing a WAM-V with the `T` thruster configuration. Using the Gazebo interface, position the camera even with the surface of the water so all three thrusters are visible:

![WAM-V T Thruster Default Configuration](images/wamv_t_thruster_default.png)
Next, in a separate terminal, run 

```
rostopic list | grep thrust
```
to see a list of all thruster-related topics. Confirm that there is a thrust angle topic and a thrust command topic for each of the three thrusters, and note the full topic names.

We will now create an rqt_publisher as follows: 

```
rosrun rqt_publisher rqt_publisher
```
This will open a new window similar to the one shown below. Click on the _topic_ dropdown menu and scroll to the bottom to choose each of the six thruster angle/command topics you just listed, then press the green plus sign on the right to add them. Expand each by clicking on the arrow to show the current value in the "expression" field:

![rqt_publisher Thruster Topics](images/rqt_pub_thruster_topics.png)

### Publish thrust angles and commands
To see the effect of publishing various values to the thruster topics, double click the expression value for a topic and enter the new desired value. Then click the checkmark next to the topic to start publishing.

#### Example: Changing angle and thrust
* Change `left_thrust_angle` and `right_thrust_angle` to 1.57 to see the left and right thrusters rotate by 90 degrees (pi/2 radians) in the counter-clockwise (positive) direction, as shown below. 

![rqt_publisher Rotated Counter Clockwise](images/rqt_pub_clockwise_spin.png)

* Now set the right and left `thrust_cmd` topics to 2 to cause the WAM-V to spint clockwise.

#### Example: Exceeding Max Angle 
* Reset all values back to 0 to turn off the thrusters and return them to their original position.
* Now change the left and right `thrust_cmd` values back to 2 and change the left and right thruster angles to -10.
* We have set `<maxAngle>${pi/2}</maxAngle>`, so `-10` will be clipped to `${-pi/2}` or `-1.57`.
* This will cause the left and right thrusters to rotate -90 degrees (-pi/2 radians) in the clockwise (negative) direction, as shown below. 

![rqt_publisher Angle Clip Demo](images/rqt_pub_angle_clip.png)

The WAM-V should now spin in a counter-clockwise direction.

#### Note:

The thruster angle is controlled by a pre-tuned PID controller at the rotating joint. It does not move the angle immediately to the position being subscribed to, but uses a PID controller to send force commands to the joint to reach the desired angle quickly and accurately. The PID constants can be tuned for different desired use.


## Configure or disable thruster articulation
This capability is configured in the `wamv_gazebo_thruster_config.xacro` file.

As of June 17, 2019, this means that you can set `<enableAngle>true</enableAngle>` in `wamv_gazebo_thruster_config.xacro` to control the angle of the thrusters during simulation. This allows users to publish angle commands (in radians) to the `angleTopic` (defined in `wamv_gazebo_thruster_config.xacro`) to control the thruster angle dynamically, rather than having the thruster stay at a fixed angle with respect to the boat.

Open the `wamv_gazebo_thruster_config.xacro` file:


```
roscd wamv_gazebo/urdf/thruster_layouts
gedit wamv_gazebo_thruster_config.xacro
```

5. The parameters relevant to thruster_articulation are: 

    * `<angleTopic>`: The topic name that the thruster will subscribe to (only subscribes if `<enableAngle>` is true)
    * `<enableAngle>`: If true, the thruster will subscribe to `<angleTopic>` and change its angle accordingly. If false, the thruster will not subcribe to `<angleTopic>` and will remain fixed in its angle with respect to the boat
    * `<maxAngle>`: The absolute value of the maximum thruster angle [radians] If a larger absolute value is published, it will be clipped to be in either the range [-maxAngle, maxAngle] or [-pi, pi] (whichever is smaller)


* As of June 30, 2019, the thruster angles can be controlled by `usv_keydrive.launch` or `usv_joydrive.launch`. Read [Driving](https://github.com/osrf/vrx/wiki/tutorials-Driving) for more information.


OLD Pictures

![RQT_Publisher.png](images/3233543218-RQT_Publisher.png)

![RQT_PUB_1.png](images/2140541476-RQT_PUB_1.png)

![90 Degree Thrusters.png](images/1573770290-90%20Degree%20Thrusters.png)


![Neg 90 Degree Thrusters.png](images/1788754463-Neg%2090%20Degree%20Thrusters.png)
