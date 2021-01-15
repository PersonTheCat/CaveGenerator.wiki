## Moving on

Now that you've got some basic features up and running, let's look at some more quick ways you can operate on simple entities.

## Merging vanilla features

One common way to setup your presets is to treat them as overrides for a vanilla-style generator. Cave Generator comes with all of the vanilla settings in a reusable **import file** called `imports/defaults.cave`.

You can bring these fields into your variables by **importing** the file, like so.
```
imports: [
  defaults.cave
]
```
It's important to keep this statement at the top of your file. This is not a hard requirement for the file to work, but placing it anywhere else means that readers have to scan the entire file before they know where your variables are coming from.

The next step is to **merge** some of the vanilla fields into your current preset. `defaults.cave` stores the entire vanilla preset in a variable called `VANILLA`. Here's how you can apply **all** of its fields to your preset:
```
imports: [
  defaults.cave
]
$VANILLA: ALL
```
We'll discuss how these [imports](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Imports) and [merge statements](https://github.com/PersonTheCat/CaveGenerator/wiki/Presets:-Variables) work in greater detail at a later time. For now, this is probably the most common use of imports and merges because it sets your current preset into a *vanilla-like* state. You'll see a some very similar statements in several of the example presets for this exact reason.

### Note:
> Because `imports` is an array with only one element, you *can* write it in shorthand, like this: `imports: defaults.cave`. The merge statement, `$VANILLA: ALL`, is also technically an array, but it is collapsed here to help clarify its purpose; we are *not* specifying which values to merge.

## Keeping it simple

This variable, `VANILLA`, is the only **global variable**. This means that you do not need to import it if you want to save time. It is clear enough where `VANILLA` is coming from when not imported because it is used in so many presets. However, if you would like to import **any other variable**, you will need to import it manually.

It is perfectly acceptable to just write this line at the top of your file to import all of the vanilla settings:
```
$VANILLA: ALL
```

## Working with minimal entities

The last page showed how you can set up a very simple `tunnels` generator. This object requires no fields because what it spawns comes from `caveBlocks`, which if empty yields `air`. Many of the other features require that some sort of `state` be defined in order to work, as **they cannot work without it**. Here's an example object containing the most basic form of each object that you can define.
```
tunnels: [
  {}
]
ravines: [
  {}
]
rooms: { 
  scale: 6
}
caverns: { 
  enabled: true
}
structures: [
  {
    name: fossils/fossil_spine_03
  }
]
caveBlocks: [
  {
    states: [ "stone" ]
  }
]
wallDecorators: [
  {
    states: [ "stone" ]
  }
]
clusters: [
  {
    states: [ "stone" ]
  }
]
stoneLayers: [
  {
    state: stone
  }
]
largeStalactites: [
  {
    state: stone
  }
]
largeStalagmites: [
  {
    state: stone
  }
]
giantPillars: [
  {
    state: stone
  }
]
```

## Continue reading

[Continue to commands.](https://github.com/PersonTheCat/CaveGenerator/wiki/Commands)