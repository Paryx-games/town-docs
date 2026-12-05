---
description: Every command for creating, saving, rotating and sharing your plot.
icon: terminal
---

# Plot commands

Everything you need to manage your plot. For how to actually build once you have one, check the [Building guide](building-guide.md).

Every command has a short alias, so use whichever you like.

## Quick reference

| Command | Alias | What it does |
| --- | --- | --- |
| `!pc` | `!createplot` | Creates a 99x99 plot |
| `!clp` | `!clearplot` | Clears your plot without deleting it |
| `!rmp` | `!removeplot` | Deletes your plot and frees it for someone else |
| `!rtp` | `!rotateplot` | Rotates your plot by 90, 180 or -90 degrees |
| `!svp` | `!saveplot` | Saves your plot |
| `!lp` | `!loadplot` | Loads a saved plot |
| `!svg` | `!savegui` | Opens the save, load and create menu |
| `!pt` | `!ptrust` | Lets a player build in your plot |
| `!unpt` | `!puntrust` | Removes a player's plot trust |
| `!tms` | `!togglemeshes` | Toggles meshes on or off for yourself |

## Creating and removing plots

### Create a plot

`!pc` or `!createplot`

Creates a **99x99** plot. Plot height is 100 studs by default, or 200 if you own the [Building Tools+](https://www.roblox.com/game-pass/676660110/Building-Tools+) gamepass.

### Clear a plot

`!clp` or `!clearplot`

Clears everything on your plot. The plot itself is **not** deleted, you keep it.

### Remove a plot

`!rmp` or `!removeplot`

Deletes your plot and frees it up so someone else can use it.

### Rotate a plot

`!rtp` or `!rotateplot`

Rotates your plot in 90 degree steps. Only these values work:

* `90`
* `180`
* `-90`

{% hint style="warning" %}
`270` and any other value will fail. Use `-90` instead of `270`.
{% endhint %}

## Saving and loading

### Save a plot

`!svp` or `!saveplot`

Saves your plot under a name.

* If the name doesn't exist yet, a new save is created with that name.
* If you don't give a name, it saves to the same save used in the save GUI.

### Load a plot

`!lp` or `!loadplot`

Loads a saved plot by name.

### Save GUI

`!svg` or `!savegui`

Opens a menu where you can save, load and create plots. It's the preferred way to manage saves because it also has a **backup menu**, and it makes handling multiple plots a lot easier.

## Plot trust

### Trust a player

`!pt` or `!ptrust`

Lets a player build in your plot.

* The player must already be **inside your plot** before you can trust them.
* It does **not** let them wire or unwire. Only the plot owner can do that. If they try, it happens on their own plot instead.

### Untrust a player

`!unpt` or `!puntrust`

Removes someone's plot trust. They don't need to be inside your plot, and their permission to build is revoked immediately.

{% hint style="danger" %}
When you plot trust someone, you're responsible for what gets built. If they build something that breaks the game's rules, that's on you, unless you can prove it was them.
{% endhint %}

## Other commands

### Toggle meshes

`!tms`

Turns meshes on or off for you. If your base relies on meshes, people with this off, like players on low end devices, may see it looking wrong.

## Notes

* Spamming meshes can be laggy. That's a Roblox limitation and nothing the game can control.
* Plot height is 100 studs by default and 200 with the Building Tools+ gamepass.
