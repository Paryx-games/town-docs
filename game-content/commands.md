---
description: Every command for creating, saving, rotating and sharing your plot.
icon: terminal
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
tags:
  - commands
  - private-server
  - public-server
  - wiring
  - f3x
---

# Commands

## Commands

Everything you need to manage plots, circuits, meshes, and private-server maps. Every command has a short alias, so use whichever you prefer.

### Building and plots

| Command   | Alias         | What it does                                    |
| --------- | ------------- | ----------------------------------------------- |
| `!btools` | `!bt`         | Gives you Building Tools                        |
| `!pc`     | `!createplot` | Creates a 99x99 plot                            |
| `!clp`    | `!clearplot`  | Clears your plot without deleting it            |
| `!rmp`    | `!removeplot` | Deletes your plot and frees it for someone else |
| `!rtp`    | `!rotateplot` | Rotates your plot by 90, 180, or -90 degrees    |
| `!svp`    | `!saveplot`   | Saves your plot                                 |
| `!lp`     | `!loadplot`   | Loads a saved plot                              |
| `!svg`    | `!savegui`    | Opens the save, load, and create menu           |
| `!pt`     | `!ptrust`     | Lets a player build in your plot                |
| `!unpt`   | `!puntrust`   | Removes a player's plot trust                   |

### Wiring

| Command | Alias | What it does                                            |
| ------- | ----- | ------------------------------------------------------- |
| `!wc`   | —     | Applies wiring to the selected circuit. Owner only.     |
| `!uwc`  | —     | Removes wiring so you can edit the circuit. Owner only. |

### Maps and private servers

| Command          | Alias                 | What it does               |
| ---------------- | --------------------- | -------------------------- |
| `!lm <map name>` | `!loadmap <map name>` | Loads a private-server map |

Available map names: `office`, `swamp`, `flattywoods`, `default`, `baseplate`, `halloween`, `towns`, and `castles`.

### Other commands

| Command | Alias           | What it does                          |
| ------- | --------------- | ------------------------------------- |
| `!tms`  | `!togglemeshes` | Toggles meshes on or off for yourself |

### Command notes

`!rtp` accepts only `90`, `180`, or `-90`. Use `-90` instead of `270`.

`!svg` includes save, load, create, and backup controls. Use it to manage multiple plots.

Only the plot owner can use `!wc` and `!uwc`. Group every circuit part before applying wiring.

## Building and plot commands

### Building Tools

#### Get Building Tools

`!btools` or `!bt`

Gives you Building Tools. Use it after claiming a plot.

### Creating and removing plots

#### Create a plot

`!pc` or `!createplot`

Creates a **99x99** plot. Plot height is 100 studs by default, or 200 with the [Building Tools+](https://www.roblox.com/game-pass/676660110/Building-Tools+) gamepass.

#### Clear a plot

`!clp` or `!clearplot`

Clears everything on your plot. The plot itself is **not** deleted, so you keep it.

#### Remove a plot

`!rmp` or `!removeplot`

Deletes your plot and frees it for someone else to use.

#### Rotate a plot

`!rtp` or `!rotateplot`

Rotates your plot in 90-degree steps. Only `90`, `180`, and `-90` work.

{% hint style="warning" %}
`270` and other values fail. Use `-90` instead.
{% endhint %}

### Saving and loading

#### Save a plot

`!svp` or `!saveplot`

Saves your plot under a name. A new name creates a new save. Without a name, it uses the save selected in the save GUI.

#### Load a plot

`!lp` or `!loadplot`

Loads a saved plot by name.

#### Save GUI

`!svg` or `!savegui`

Opens the menu for saving, loading, and creating plots. It also includes backups and simplifies managing multiple plots.

### Plot trust

#### Trust a player

`!pt` or `!ptrust`

Lets a player build in your plot. They must already be inside it. Trust does not allow wiring or unwiring.

#### Untrust a player

`!unpt` or `!puntrust`

Removes a player's plot trust immediately. They do not need to be inside your plot.

{% hint style="danger" %}
You are responsible for what trusted players build. Only trust players you trust.
{% endhint %}

## Wiring commands

Only the plot owner can use these commands.

### Apply wiring

`!wc`

Applies wiring to the selected circuit. Group every circuit part before using it.

### Remove wiring

`!uwc`

Removes wiring so you can edit the circuit. Run `!wc` again after your changes.

## Map commands

### Load a map

`!lm <map name>` or `!loadmap <map name>`

Loads the selected map in a private server. Available map names are:

* `default`
* `baseplate`
* `office`
* `swamp`
* `flattywoods`
* `halloween`
* `towns`
* `castles`

## Other commands

### Toggle meshes

`!tms` or `!togglemeshes`

Toggles meshes on or off for yourself. Players who disable meshes may not see mesh-based builds as intended.
