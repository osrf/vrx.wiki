# Changing Fog and Ambient Lighting

For more challenging visual conditions, change the [fog](http://sdformat.org/spec?ver=1.6&elem=scene#scene_fog] and [color of the ambient](http://sdformat.org/spec?ver=1.6&elem=scene#scene_ambient).  One way to do this is to edit the `vrx_gazebo/worlds/sandisland.xacro` file and add (or change) the fog and ambient tags within the <scene> definition.  For example, to add fog you might have the scene block look like this..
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
