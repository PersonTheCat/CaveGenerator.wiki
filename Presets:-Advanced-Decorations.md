## Getting started

In this article, we'll focus on a couple of *unusual* ways you can apply decorators to your world.

## Cluster-based caverns

One of the most highly requested features for this mod is biome-restricted caverns. At one point in time, this was possible. Unfortunately, this feature was *very* far from perfect and thus it was removed altogether. You can force your regular `caverns` to follow biome restrictions by setting `forceEnableCavernBiomes` to `true` in your config file, but this will leave flat walls *all over the place*. 

Some users have come up with a few **extremely** creative ways around this problem, but they are highly convoluted and not likely to perform well. Another solution is to emulate the behavior using **clusters**. 

We'll start with a preset that only spawns in hills biomes.
```
biomes: {
  types: HILLS
}
```

The first thing we'll do is create some clusters that place air underground. This way we can easily see where they're cut off. 
```
biomes: {
  types: HILLS
}
clusters: {
  states: air
}
```

We'll also make them pretty large and have them spawn in almost every chunk, so that everything is covered. The generator is optimized to stop running as soon as a block is placed, but you should still try to reduce these numbers as much as possible to be more efficient.
```
biomes: {
  types: HILLS
}
clusters: {
  states: air
  chance: 0.75
}
```

The next thing we'll do is place them in the very center of the terrain and try to make them stretch from y=12 to y=55 or so. They shouldn't stretch down very far because they don't use `caveBlocks` and thus would cut through any lava you have down there.
```
biomes: {
  types: HILLS
}
clusters: {
  states: air
  chance: 0.75
  radiusY: 23
  startHeight: 36
}
```

These should be fairly wide, but not too wide. We're essentially trying to produce *curvy walls*. 
```
biomes: {
  types: HILLS
}
clusters: {
  states: air
  chance: 0.75
  radiusX: 30
  radiusY: 23
  radiusZ: 30
  startHeight: 36
}
```

Let's add just a small amount of variance to these values. We don't want everything to be perfectly smooth, but too much variation will create wedges instead of curves. 
```
biomes: {
  types: HILLS
}
clusters: {
  states: air
  chance: 0.75
  radiusX: 30
  radiusY: 23
  radiusZ: 30
  radiusVariance: 5
  startHeight: 36
  heightVariance: 6
}
```

At this point, go ahead and hit `/cave reload && jump` to reload everything and teleport into new terrain to see how it looks. You may have to fly around a bit to find the biome you're looking for. This will give you an idea of where your caves can spawn.

Here's a screenshot of how this looks:
<Todo: get screenshot>

The next thing to do is create or copy whichever kind of caverns you want into `noise3D`. I'll just copy from `caverns.cave` to keep it simple. Here's how that looks:
```
biomes: {
  types: HILLS
}
clusters: {
  states: air
  chance: 0.75
  radiusX: 30
  radiusY: 23
  radiusZ: 30
  radiusVariance: 5
  startHeight: 36
  heightVariance: 6
  noise3D: {
    frequency: 0.02
    scale: 0.35
    scaleY: 0.4
  }
}
```

Here's how that looks for me:

<img src="https://i.imgur.com/N2YqSmZ.png" width=480 alt="biome blobs"></img>

And another example with different settings:

<img src="https://i.imgur.com/f1LgV52.png" width=480 alt="biome euclid's tunnels"></img>

And that's it! These caverns aren't quite as advanced as the regular `caverns`, as they're missing `ceiling` and `floor` noise and don't take advantage of `caveBlocks`, but they're able to spawn uniquely in whichever biomes you decide. You can add some extra wide open spaces like this in your hills biomes or have `euclids_tunnels` spawn only in forest biomes. Get creative with it and then head over to the [Discord server](https://discord.gg/UNsXfvA) to show everyone what you made!

## Using seeds to share noise

Every noise block can contain an optional `seed` which is used to **generate** a new, unique seed for each world. You can use this value to explicitly declare which features should line up. 

In this example. We'll create an additional cluster in a **new preset** which shares the same seed. 

Here's another version of the biome clusters which only spawns in ocean biomes. We'll set this one up to be shorter, so it never cuts into the water:
```
biomes: {
  types: OCEAN
}
clusters: {
  states: air
  chance: 0.8
  radiusX: 20
  radiusY: 10
  radiusZ: 20
  radiusVariance: 5
  startHeight: 20
  heightVariance: 3
  noise3D: {
    frequency: 0.02
    scale: 0.35
    scaleY: 0.4
  }
}
```

Now, let's setup a common `seed` in both of these presets. Which number you pick doesn't really matter, but it shouldn't be too long. Anything higher than 2^15 (32768) will probably overflow and yield different results than you're expecting. This will do:
```
biomes: {
  types: OCEAN
}
clusters: {
  states: air
  chance: 0.8
  radiusX: 20
  radiusY: 10
  radiusZ: 20
  radiusVariance: 5
  startHeight: 20
  heightVariance: 3
  noise3D: {
    frequency: 0.02
    scale: 0.35
    scaleY: 0.4
    seed: 1337
  }
}
```

The last thing you have to do is add the same seed, `1337`, into the original preset. What you'll see now is that your `OCEAN` caverns will always line up perfectly with your `HILLS` caverns.

## A better way to work with seeds

A better way to write your seeds is to create **variables** for them. This way, you can see exactly where they're coming from and how they're related without having to think about which *numbers* match. You'll also get a helpful error that your variable is undefined if you type it incorrectly, which you *won't* get when you're typing regular numbers. 

This seed is used in two separate files, so we'll have to create an **import** file that can be reused in both presets. Let's create a file called `imports/seeds.cave`. The name isn't really important; just call it whatever you like.

Everything at the root level of this new file is a **variable** implicitly. It's a good practice to put your variables in uppercase to help distinguish them from regular fields. I'll create a new variable for this seed and call it `EXTRA_CAVERNS_SEED`, like this:
```
EXTRA_CAVERNS_SEED: 1337
```  

Remember that this is just regular JSON data and you **can** write this in a regular `.json` file, if you like. Here's how that would look:
```
{
  "EXTRA_CAVERNS_SEED": 1337
}
```

Now all you have to do is **import** this variable in any preset that uses it. For this example, I'll use a syntax that explicitly tells the reader where this variable is coming from, so that no questions are asked. Here's how that looks in my ocean caverns preset:
```
imports: [
  seeds.cave::EXTRA_CAVERNS_SEED
]
biomes: {
  types: OCEAN
}
clusters: {
  states: air
  chance: 0.8
  radiusX: 20
  radiusY: 10
  radiusZ: 20
  radiusVariance: 5
  startHeight: 20
  heightVariance: 3
  noise3D: {
    frequency: 0.02
    scale: 0.35
    scaleY: 0.4
    seed: 1337
  }
}
```

Now all we have to do is use it!
```
imports: [
  seeds.cave::EXTRA_CAVERNS_SEED
]
biomes: {
  types: OCEAN
}
clusters: {
  states: air
  chance: 0.8
  radiusX: 20
  radiusY: 10
  radiusZ: 20
  radiusVariance: 5
  startHeight: 20
  heightVariance: 3
  noise3D: {
    frequency: 0.02
    scale: 0.35
    scaleY: 0.4
    seed: $EXTRA_CAVERNS_SEED
  }
}
```

Hopefully, you can see how variables enable us to attribute meaning to arbitrary values. You should use them **any time** you have multiple fields intentionally sharing the same value. We'll talk about this in greater detail on the next page.

#### Note:

> In 0.19, it will be possible to override biomes per object, and thus all of this will be possible in a single preset. The variable system introduced in 0.18 is intended to help you shrink some larger objects and thus make them a little easier to read. This has always been the holdup with adding more restrictions to each object.

## Continue reading

[Continue to presets: variables](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Variables)