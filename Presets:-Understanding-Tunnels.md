## Moving on

On the [last page](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Getting-Started), you learned how to set up the most basic tunnel generator you can. Now we're going to examine some of the other fields inside of `tunnels`, as well as how the object relates to `ravines` and `rooms`. 

## A deeper look at tunnels

The `tunnels` object has a *lot* of settings that you can use to configure the shapes, sizes, and angles of the tunnel paths produced by the generator.

Before we dive into this, you should have some awareness of how the algorithm works. Remember from a [previous page](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Features#tunnels) that Minecraft tunnels are essentially a **chain of spheres**. When the generator determines where to place new tunnels in each chunk, it makes the choice of whether to spawn these tunnels alone or as part of a **cave system**. We have a key for controlling this, known as `systemChance`. 

This generator has a 1% chance of spawning a new **system** in any given chunk, which is far lower than the default value of 25%, or `0.25`. 
```
tunnels: {
  systemChance: 0.01
}
```

Each cave system is given a common **density**. Let's configure this generator to have a low density of tunnels whenever it spawns cave systems. 

```
tunnels: {
  systemChance: 0.01
  systenDensity: 2
}
```

`systemDensity` (default: 4) is an exact number of tunnels to spawn at each system origin, so these caves will be pretty evenly dispersed. Because we are skipping so many systems relative to normal generation, these tunnels will be highly **isolated**. 

Each tunnel or system origin has a given chance to be completely ignored, or skipped, to randomize placement. We can lower this chance by reducing `isolatedChance` (default: 0.142). 
```
tunnels: {
  systemChance: 0.01
  systenDensity: 2
  isolatedChance: 0.05
}
```

Likewise, let's increase the `frequency` (default: 15) of these tunnels to spawn a little more often overall. This will set the number of origins per chunk to be *almost* completely consistent. 
```
tunnels: {
  frequency: 25
  systemChance: 0.01
  systenDensity: 2
  isolatedChance: 0.05
}
```

## Tunnel rooms

At the center of each cave system, a **room** is placed. Rooms are essentially just singular spheres. You can configure their size with the following values: 
```
rooms: {
  scale: 6
  scaleY: 0.5
}
```

This **room** has a radius of 6 and a vertical ratio of 0.5, which yields a vertical radius of 3. 

#### Note:

> You can only have 1 room per preset and it will apply to **all of your tunnels**. My hope is that you'll be able to reuse them in the next version (0.19) by placing them directly inside of your tunnel objects, but this is **not yet possible**.

## Ravines

Ravines are just like tunnels, with two exceptions:

* By default, their vertical scale (or `scaleY`) is much higher (default: 3). And,
* Their horizontal scale is affected by some kind of noise. 

Cave Generator lets you either stick with the regular noise (by doing nothing) or provide a `noise2D` generator to produce smoother walls, like this:
```
ravines: {
  noise2D: {}
}
```

We'll discuss noise generation on a [later page](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Noise-Types)

## Continue reading

[Continue to presets: basic configuration](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Basic-Configuration)
