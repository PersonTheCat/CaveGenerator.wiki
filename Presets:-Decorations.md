## Getting started

Now that you've learned about some of the basic world carvers provided by Cave Generator, let's explore a couple of ways you can decorate those caverns using **clusters**, **large stalactites**, and **structures**. 

Let's start with this basic preset which has regular tunnels, ravines, and nothing else:
```
tunnels: {}
ravines: {}
```

## Clusters

The `clusters` feature is essentially a giant sphere generator which can operate on one chunk at a time without producing any artifacts. It is capable of placing any block underground, can be stretched or skewed along any axis, and supports noise parameters to determine placement. 

Here's the simplest kind of `cluster` you can spawn. Note that `states` **must be defined**.
```
tunnels: {}
ravines: {}
clusters: {
  states: stone:1
}
```

This will produce a giant sphere of type `minecraft:stone:1`, or granite. Here's how we can quickly add more kinds of clusters:
```
tunnels: {}
ravines: {}
clusters: {
  states: [ "stone:1", "stone:3" ]
}
```

Now we have two clusters: one made of granite, and one made of `minecraft:stone:3`, or diorite. 

Let's define exactly how big we want these clusters to be: 
```
tunnels: {}
ravines: {}
clusters: {
  states: [ "stone:1", "stone:3" ]
  radiusX: 32
  radiusY: 32
  radiusZ: 32
}
```

These clusters will **not** be perfectly round because of another variable which we have not yet defined: `radiusVariance`. Let's make that pretty high so we get all kinds of shapes and sizes.
```
tunnels: {}
ravines: {}
clusters: {
  states: [ "stone:1", "stone:3" ]
  radiusX: 32
  radiusY: 32
  radiusZ: 32
  radiusVariance: 16
}
```

Now our clusters can be anywhere from 16-48 blocks in radius, or 32-96 blocks in diameter on each axis.

At this point, you are hopefully seeing that these clusters tend to be pretty large. For this reason, they only spawn **at most** once per chunk. You can control the `chance`, not the frequency, of these clusters spawning in any chunk, like so:
```
tunnels: {}
ravines: {}
clusters: {
  states: [ "stone:1", "stone:3" ]
  radiusX: 32
  radiusY: 32
  radiusZ: 32
  radiusVariance: 16
  chance: 0.01
}
```

Now, both of these clusters **each individually** have a 10% chance of spawning in any given chunk. 

Let's look at how you can change these clusters to each have different parameters. Here's an example that makes the diorite clusters (`stone:3`) half as common as the granite clusters (`stone:1`):
```
tunnels: {}
ravines: {}
clusters: [
  {
    states: stone:1
    radiusX: 32
    radiusY: 32
    radiusZ: 32
    radiusVariance: 16
    chance: 0.01
  }
  {
    states: stone:3
    radiusX: 32
    radiusY: 32
    radiusZ: 32
    radiusVariance: 16
    chance: 0.005
  }
]
```

And that's it! There are two more fields: 
* `heightVariance`, which controls the number of blocks these clusters can move up or down (default: 16). And,
* `noise3D`, which will tell the clusters to check a noise generator before placing any blocks.

Try them out and see what you can produce!

## Large Stalactites

For this example, we're gonna need some extra space. I'll copy the tunnels from `large_caves.cave`, which should be plenty. 

Here's what we have now:
```
tunnels: {
  resizeBranches: false
  scale: {
    startVal: 2.5
    startValRandFactor: 0.9
  }
  scaleY: {
    randFactor: 0.05
    startVal: 0.7
  }
}
```

Now, let's add some large stalactites. You can also add large stalagmites with the `largeStalagmites` feature. It is exactly the same. Notice that `state` must be defined.
```
tunnels: {
  resizeBranches: false
  scale: {
    startVal: 2.5
    startValRandFactor: 0.9
  }
  scaleY: {
    randFactor: 0.05
    startVal: 0.7
  }
}
largeStalactites: {
  state: stone
}
```

As you might have guessed, these stalactites will be made out of regular stone (`minecraft:stone`). I generally prefer my *stone* stalactites to spawn on the bottom of regular stone only. By default, they will spawn on the bottom of any solid block in the given height range (`minHeight` to `maxHeight`). We can constrain this by specifying a list of `matchers`. 

Here's how you can have your stalactites spawn on stone only: 
```
tunnels: {
  resizeBranches: false
  scale: {
    startVal: 2.5
    startValRandFactor: 0.9
  }
  scaleY: {
    randFactor: 0.05
    startVal: 0.7
  }
}
largeStalactites: {
  state: stone
  matchers: stone
}
```

One interesting feature that you might want to take note of is `wide`. When `wide` is enabled (`wide: true`), the base of the structure will expand up to 3 blocks in diameter (center -> sides -> corners). The longer the stalactite, the more likely this is to happen. Let's add that here for clarity:
```
tunnels: {
  resizeBranches: false
  scale: {
    startVal: 2.5
    startValRandFactor: 0.9
  }
  scaleY: {
    randFactor: 0.05
    startVal: 0.7
  }
}
largeStalactites: {
  state: stone
  matchers: stone
  wide: true
}
```

And that's it for this example! Here are some of the other fields you can play around with:
* `minHeight`, which defines the *lowest* y-coordinate to check.
* `maxHeight`, which defines the *highest* y-coordinate to check.
* `maxLength`, which defines the maximum possible length of the structure.
* `chance`, which controls the chance to spawn **per block**. And,
* `noise2D`, which determines where the structure can be placed. 

Note that `noise2D` is optional and **does not exist by default**. Try changing these values and see what effects you can produce!

## Structures

The last feature we'll cover is the **structure spawner**. Cave Generator is equipped with a structure spawner intended for spawning small NBT structures less than 16x16 blocks in diameter, though it can handle up to 32x32. 

For this example, we'll start with some large caverns to give us plenty of space.
```
caverns: {
  enabled: true
  noise3D: {
    frequency: 0.018
    scale: 0.3
    scaleY: 0.5
  }
}
```

Let's add two structures to this preset: a giant mushroom stored in `/structures/red_mushroom.nbt`, and one of the built-in Minecraft fossils with a resource ID of `minecraft:fossils/fossil_spine_03`.

First, we'll add the mushroom. Notice that `name` is a **required field**.
```
caverns: {
  enabled: true
  noise3D: {
    frequency: 0.018
    scale: 0.3
    scaleY: 0.5
  }
}
structures: [
  {
    name: red_mushroom
  }
]
```

The first thing we need to do with this sturcture is make sure it spawns **on the ground**. Let's specify the direction as `down`. Other options include: `up`, `down`, `side`, and `all`. 
```
caverns: {
  enabled: true
  noise3D: {
    frequency: 0.018
    scale: 0.3
    scaleY: 0.5
  }
}
structures: [
  {
    name: red_mushroom
    directions: down
  }
]
```

When the structure spawner locates a valid source block, this block itself gets replaced. As a result, our mushroom will spawn one block underground. We can move it up by creating an offset, like this:
```
caverns: {
  enabled: true
  noise3D: {
    frequency: 0.018
    scale: 0.3
    scaleY: 0.5
  }
}
structures: [
  {
    name: red_mushroom
    directions: down
    offset: [ 0, 1, 0 ]
  }
]
```

Let's specify how often we want to see this structure. For this example, we'll give the structure a 50% chance to spawn in any given chunk by setting the spawner to locate 1 position per chunk and giving that position a 50% chance to succeed. Here's how that would look:
```
caverns: {
  enabled: true
  noise3D: {
    frequency: 0.018
    scale: 0.3
    scaleY: 0.5
  }
}
structures: [
  {
    name: red_mushroom
    directions: down
    offset: [ 0, 1, 0 ]
    frequency: 1
    chance: 0.5
  }
]
```

Now we'll set this structure to only spawn if the source block is dirt or grass, like this: 
```
caverns: {
  enabled: true
  noise3D: {
    frequency: 0.018
    scale: 0.3
    scaleY: 0.5
  }
}
structures: [
  {
    name: red_mushroom
    directions: down
    offset: [ 0, 1, 0 ]
    frequency: 1
    chance: 0.5
    matchers: [ "dirt", "grass" ]
  }
]
```

We can also require an air block to be found a few blocks above this source block by specifying a list of `airMatchers`. These are just like `offset` in that they represent a list of x/y/z pairs. Here's how that would look:
```
caverns: {
  enabled: true
  noise3D: {
    frequency: 0.018
    scale: 0.3
    scaleY: 0.5
  }
}
structures: [
  {
    name: red_mushroom
    directions: down
    offset: [ 0, 1, 0 ]
    frequency: 1
    chance: 0.5
    matchers: [ "dirt", "grass" ]
    airMatchers: [
      [ 0, 4, 0 ]
    ]
  }
]
```

Next, we'll add in the fossils. I'll copy the settings from `underground_forest.cave` just for this example. Notice that this new structure includes an `integrity`, which represents a ratio of blocks to randomly remove from the structure as it spawns. 
```
caverns: {
  enabled: true
  noise3D: {
    frequency: 0.018
    scale: 0.3
    scaleY: 0.5
  }
}
structures: [
  {
    name: red_mushroom
    directions: down
    offset: [ 0, 1, 0 ]
    frequency: 1
    chance: 0.5
    matchers: [ "dirt", "grass" ]
    airMatchers: [
      [ 0, 4, 0 ]
    ]
  }
  {
    name: fossils/fossil_spine_03
    offset: [ 0, -4, 0 ]
    matchers: [ "stone", "stone:5", "grass", "gravel" ]
    directions: down
    integrity: 0.7
    chance: 0.03
  }
]
```

And that's it for this example! Here are some other settings inside of `structures`:
* `minHeight`, which sets the lowest y-coordinate **source block** for this structure.
* `minHeight`, which sets the highest y-coorindate source block.
* `solidMatchers`, which is like `airMatchers`, but instead locates solid blocks of any kind.
* `nonSolidMatchers`, which locates non-solid blocks of any kind.
* `waterMatchers`, which looks for water blocks.
* `rotateRandomly`, which rotates the structure to a random orientation. And,
* `debugSpawns`, which will record each source block matched for this structure in the log.

Try changing these values and see what else you can come up with!

## Continue reading

[Continue to presets: advanced decorations](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Advanced-Decorations)