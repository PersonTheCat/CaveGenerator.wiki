## More preset features

Now that you've got some basic features setup in your preset, let's dive into one of Cave Generator's most important features: **noise generation**.

## Working with caverns

Cavern generation is Cave Generator's single most flexible and robust feature. However, it is controlled much more carefully than most of the other generators. For this reason, it works a bit differently. 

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

There is a more advanced way to control the range of these `min` and `max` height values, which is by defining noise parameters in `ceiling` and `floor`. Before we can do that, we need to explore a kind of object you'll see defined all over the presets: `noise2D`. 

## Working with 2-dimensional noise

It might be tempting to assume that 2-dimensional noise only matters in 2-dimensional space, but this is only partly true. That's because the **input** to this generator works in two dimensions, but the **output is 3-dimensional**. How does this work?

As the name implies, 2-dimensional noise generation is a function of two coordinates: `x` and `z`. This function accepts the two coordinates and produces a 3rd value via random number generation (RNG). Most terrain generators treat this value as `y`. 

The most common use case for this in terrain generation is to produce **heightmaps**. Take a look at this image from [Wikipedia](https://en.wikipedia.org/wiki/Heightmap):

<img src="https://upload.wikimedia.org/wikipedia/commons/2/2f/Heightmap_rendered.png" width=400 alt="Heightmap demo"></img>

This image shows the kind of plane that is often produced by 2-dimensional noise generation. The values produced by the generator are essentially random, but we can smooth them out by taking samples and stretching them together using some kind of **linear** or **waveform interpolation**. How all of this works mathematically is not important, but the concepts behind it can be useful for understanding why some fields are given certain names.

## Back to Cave Generator

Let's look at adding a couple of noise blocks to smooth out the ceiling and floor of our caverns.
```
enabled: true
caverns: {
  enabled: true
  minHeight: 10
  maxHeight: 50
  floor: {
    noise2D: {
      minVal: -3
      maxVal: 3
    }
  }
  ceiling: {
    noise2D: {
      minVal: -10
      maxVal: -5
    }
  }
}
```
This preset is configured to spawn caverns at least 3 coordinates *below* and as high as 3 coordinates *above* y=10 (`minHeight` + `floor`). It is also configured to spawn at *most* 5 or 10 coordinates *below* y=50 **or the surface**, whichever is lower (`maxHeight` + `ceiling`). 

In 1.12 (the only version, for now), CaveGenerator has implemented `HeightMapLocator` to reconstruct the heightmap of the surface terrain in order to ensure that caverns always below the surface, provided `ceiling.noise2D.minVal` **and** `maxVal` are both negative.

## Working with 3-dimensional noise

The magic behind the `caverns` generator is 3-dimensional noise. 3-dimensional noise is just like 2-dimensional noise (in 3D, of course), but because we're operating in 3-dimensional space, we have to treat the output value a little differently. 

We can generate cavern-like **blobs** and pseudo tunnels by supplying 3 coordinates to a noise generator and then selecting values based on a **threshold**. We also do this with `noise2D` to determine placement of some objects, such as `largeStlactites`. 

#### Note
> Any time we work with noise thresholds in Cave Generator, we can introduce another field: `scale`, which will produce a threshold for you from a value of 0 to 1. This only happens when we're using it to determine a single value at any given coordinate pair or triple. 

## Making caverns from noise

Take a look at this preset which customizes the `frequency` of caverns. Frequency controls the distance between peaks on the waveform values produced by the generator, in other words: how large **and** far apart your caverns are. Be careful: this value is **very sensitive**.
```
enabled: true
caverns: {
  enabled: true
  minHeight: 10
  maxHeight: 50
  floor: {
    noise2D: {
      minVal: -3
      maxVal: 3
    }
  }
  ceiling: {
    noise2D: {
      minVal: -10
      maxVal: -5
    }
  }
  noise3D: [
    {
      frequency: 0.02
    }
  ]
}
```
And that's it! We'll look at some of of the other values you can use to customize the shapes and sizes of your caverns on the next page.

#### Note

> `caverns.noise3D` is the **only time** your noise blocks can ever be treated as arrays.

## Continue reading

[Continue to FastNoise](https://github.com/PersonTheCat/CaveGenerator/wiki/FastNoise)