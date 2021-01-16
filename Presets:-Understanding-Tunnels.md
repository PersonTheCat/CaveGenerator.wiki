## Moving on

On the last page, you learned how to set up the most basic tunnel generator you can. Now we're going to examine some of the other fields inside of `tunnels`, as well as how the object relates to `ravines` and `rooms`. 

## A deeper look at tunnels

The `tunnels` object has a *lot* of settings that you can use to configure the shapes, sizes, and angles of the tunnel paths produced by the generator.

Before we dive into this, you should have some awareness of how the algorithm works. Remember from a [previous page](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Features#tunnels) that Minecraft tunnels are essentially a **chain of spheres**. When the generator determines where to place new tunnels in each chunk, it makes the choice of whether to spawn these tunnels alone or as part of a **cave system**. We have a key for controlling this, known as `systemChance`. 

This generator has a 1% chance of spawning a new **system** in any given chunk, this is far lower than the default value of 25%, or `0.25`. 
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

## Advanced tunnel generation

When tunnels are generated, their angles get updated at every single path segment. To make things more complicated, *how* the tunnels get updated *also* gets updated at each path segment. Cave Generator provides a consistent means of approaching these updates, known as **scalable floats**. 

Here's how they look:
```
{
  startVal: 1
  startValRandFactor: 2
  factor: 3
  randFactor: 4
  exponent: 5
}
```

Here's the process: 

#### Create the value
1. `value = 1`
2. `value += (2 * randomNumber)`

#### Use the value
3. `value *= 3`
4. `value += (4 * randomNumber)`
5. `value ^= 5`

This is definitely confusing (and I would love to change it), but nonetheless it does mirror what happens in vanilla cave generation almost exactly. 

## Updating tunnel angles

Let's now apply these **scalable floats** where they are used in the presets by creating spirals from our existing preset.

We need a vertical angle (`pitch`) to create horizontal spirals. Without it, each spiral will fold in on itself and create a ball. Here's how we set the `pitch` to 1 and leave it there.
```
tunnels: {
  frequency: 25
  systemChance: 0.01
  systenDensity: 2
  isolatedChance: 0.05
  pitch: {
    startVal: 1
    startValRandFactor: 0
  }
}
```

Now that our vertical angle *starts* with a value of 1, let's look at where it gets changed. `dPitch`, or **delta pitch**, describes how `pitch` changes over time. In this case, `startVal` is an addend to the original angle, and the other values function as you would expect.

Let's make sure these changes never have any effect.
```
tunnels: {
  frequency: 25
  systemChance: 0.01
  systenDensity: 2
  isolatedChance: 0.05
  pitch: {
    startVal: 1
    startValRandFactor: 0
  }
  dPitch: {
    startVal: 0
    startValRandFactor: 0
    factor: 1
    randFactor: 0
  }
}
```

The next thing we need to do is setup the horizontal angle, or `yaw`. I'll apply the default values here for clarity, but changing them doesn't really matter much in this context. 
```
tunnels: {
  frequency: 25
  systemChance: 0.01
  systenDensity: 2
  isolatedChance: 0.05
  pitch: {
    startVal: 1
    startValRandFactor: 0
  }
  dPitch: {
    startVal: 0
    startValRandFactor: 0
    factor: 1
    randFactor: 0
  }
  yaw: {
    startVal: 0
    startValRandFactor: 1
  }
}
```

Finally, we can worry about how this angle changes by editing `dYaw`, or **delta yaw**. We want a consistent angle here so that the spiral continues and doesn't turn into a sort of snake. Remember that a `factor` of 1 means the value is always multiplied by 1, and thus it *never changes*.
```
tunnels: {
  frequency: 25
  systemChance: 0.01
  systenDensity: 2
  isolatedChance: 0.05
  pitch: {
    startVal: 1
    startValRandFactor: 0
  }
  dPitch: {
    startVal: 0
    startValRandFactor: 0
    factor: 1
    randFactor: 0
  }
  yaw: {
    startVal: 0
    startValRandFactor: 1
  }
  dYaw: {
    startVal: 5
    factor: 1
    randFactor: 0
  }
}
```

And that's it! Yes, I know, that didn't make much sense. These values were mapped a very long time ago, long before I had a good understanding of what they were doing. I recommend taking the values form this page and just changing them to see what kinds of shapes you can produce. There are even more values than this, which you can find inside of `TUTORIAL.cave`. Have a look inside, make some changes, and see what you can do!  

## Help needed

I am aware that these values are *very** confusing. In the near future, I would like to completely remove all **scalable floats**. What I need first is an alternate syntax which can be **easily converted** from the original syntax. I will handle converting old presets to the new syntax, but all of the values must match up **almost exactly** for this to work. Send me your examples on Discord or open a new issue here and help me improve this mod. Thanks in advance!

## Continue reading

[Continue to commands]()
