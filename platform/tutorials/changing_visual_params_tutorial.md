# Changing Fog and Ambient Lighting
To produce more challenging visual conditions, we can change parameters for the [fog](http://sdformat.org/spec?ver=1.6&elem=scene#scene_fog) and [color of ambient light](http://sdformat.org/spec?ver=1.6&elem=scene#scene_ambient).
* These are standard parameters associated with a scene element.
* They can be specified simply by editing the appropriate `xacro` file for the world.

## Sand Island World Example
To alter the fog and ambient lighting in Sand Island world:
* Open the`vrx_gazebo/worlds/sandisland.xacro` file in an editor.
* Add (or change) the fog and ambient tags within the <scene> definition.

For example, the scene block below adds fog to the environment:
```
    <scene>
      <sky>
        <clouds>
          <speed>12</speed>
        </clouds>
      </sky>
      <grid>0</grid>
      <origin_visual>0</origin_visual>
      <fog>
        <type> linear</type>
        <color> 0.7 0.7 0.7 1 </color>
        <density> 0.0 </density>
      </fog>
      <ambient> 1.0 1.0 1.0 1 </ambient>-->
    </scene>
```

See current version of the [VRX Technical Guide](https://github.com/osrf/vrx/wiki/documentation) for the envelope of values which used in the VRX challenge.

## See also:
### [Changing the Wind](https://github.com/osrf/vrx/wiki/changing_wind_params_tutorial)
### [Changing the Wave Field](https://github.com/osrf/vrx/wiki/changing_wave_params_tutorial)
