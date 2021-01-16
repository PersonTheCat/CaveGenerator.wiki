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

## Structures

## Continue reading

[Continue to presets: advanced decorations](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Advanced-Decorations)