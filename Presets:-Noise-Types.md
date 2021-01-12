## More preset features

Now that you've got some basic features setup in your preset, let's dive into one of Cave Generator's most important features: **noise generation**.

## Working with caverns

Cavern generation is Cave Generator's single most flexible and robust feature. In a similar vein, it is controlled much more carefully than most of the other generators. For this reason, it works a bit differently. 

Just Like `tunnels` and `ravines`, it is possible to include multiple cavern generators inside of your presets, but the conditions under which they spawn are defined in their own, singular section. 

Have a look at this preset that spawns the most basic caverns you can set up. Notice that the `caverns` section itself must be enabled due to the structure of this object.
```
enabled: true
caverns: {
  enabled: true
}
```
We can add a few settings to constrain the vertical range of this feature, like this:
```
enabled: true
caverns: {
  enabled: true
  minHeight: 10
  maxHeight: 50
}
```
These settings will spawn your caverns between y=10 and y=50. Remember that `caverns` is a global feature by default, so your `biomes` configuration will be ignored here.

## Continue reading

[Continue to FastNoise](https://github.com/PersonTheCat/CaveGenerator/wiki/FastNoise)