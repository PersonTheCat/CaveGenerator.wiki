## Getting started

In this article, we're going to examine some of the more complicated values you will find in Cave Generator. Let's start with this simple preset which spawns tunnels, infrequently and alone:
```
tunnels: {
  systemChance: 0.001
}
```

In this preset, we'll be creating vertical spirals, so we're gonna have to disable a feature that reduces vertical noise, like this:
```
tunnels: {
  systemChance: 0.001
  noiseYReduction: false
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
  systemChance: 0.001
  noiseYReduction: false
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
  systemChance: 0.001
  noiseYReduction: false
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
  systemChance: 0.001
  noiseYReduction: false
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
  systemChance: 0.001
  noiseYReduction: false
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

I am aware that these values are *very* confusing. In the near future, I would like to completely remove all **scalable floats**. What I need first is an alternate syntax which can be **easily converted** from the original syntax. I will handle converting old presets to the new syntax, but all of the values must match up **almost exactly** for this to work. Send me your examples on Discord or open a new issue here and help me improve this mod. Thanks in advance!

## You reached the end!

That's it for this guide! If something is missing, please create a new issue or send me a message on [Discord](https://discord.gg/UNsXfvA) about whatever information you'd like added to the guide. If enjoyed this guide, like the mod, or just want to show me some support, please give us a star by clicking the `star` button at the top of the page. Thanks a lot for your help!