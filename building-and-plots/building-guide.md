---
description: Build amazing plots, bases, houses and more!
icon: hammer
cover: ../.gitbook/assets/image (20).png
coverY: -32.580357142857146
coverHeight: 480
layout:
  width: wide
  cover:
    visible: true
    size: background
    mask: radial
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
  - f3x
  - commands
  - public-server
---

# Building guide

Got a plot and a head full of ideas? This guide walks you from your very first part to a finished base. You'll learn how to claim a plot, use the building tools, make your build look good, and keep it safe.

Building in Town runs on **Building Tools**, a gear based on the open source F3X suite. You'll also hear it called _Btools_ or just _F3X_. If you've used it in other Roblox games, you'll feel right at home.

{% hint style="info" %}
Looking for plot, save, and mesh commands? See [#building-and-plot-commands](../game-content/commands.md#building-and-plot-commands "mention").
{% endhint %}

## Before you start

To use Building Tools you need **all three** of these:

* An email verified Roblox account
* One hour of total play time (buying any gamepass skips this)
* Membership in the [Hapless Studios](https://www.roblox.com/communities/5502618/Hapless-Studios) Roblox community

## Your first build

Here's the fastest path from nothing to something:

1. **Claim a plot** with `!pc`.
2. **Get the tools** with `!bt` or `!btools`.
3. **Make a part.** Open the New Part tool (`J`) and pick a shape. A Normal part is a good start.
4. **Shape it.** Use Move (`Z`) to position it, Resize (`X`) to stretch it, and Rotate (`C`) to turn it.
5. **Style it.** Paint (`V`) for color, Material (`N`) for texture and feel.
6. **Save it** with `!svp`, or open the save menu with `!svg`.

Do that a few times and you've got walls, a floor and a roof. Everything else in this guide is about doing it faster, cleaner or fancier.

## Know your plot

Your plot is your build space. You can't build outside of it. If something ends up outside your plot, it is impossible to retrieve without a mod's help.

| Thing  | Value                                                                                                           |
| ------ | --------------------------------------------------------------------------------------------------------------- |
| Width  | 99x99 studs                                                                                                     |
| Height | 100 studs (200 with the [Building Tools+](https://www.roblox.com/game-pass/676660110/Building-Tools+) gamepass) |

You can invite friends to build with you using plot trust. Trusted players can build but **cannot wire or unwire**. That's owner only.

{% hint style="warning" %}
You're responsible for what trusted players build. If they break the game's rules, it's on you unless you can prove it was them. Only trust people you actually trust.
{% endhint %}

## The big three: Move, Resize, Rotate

Almost everything you build comes from these three tools. Learn them well and the rest is easy.

{% tabs %}
{% tab title="Move (Z)" %}
Moves your selection along all three axes. Pick the mode that fits the job:

* **Global** - axes follow the world, great for lining things up on the map
* **Local** - axes follow each part, great for tilted pieces
* **Last** - axes follow the last part you selected, great for moving a group relative to one anchor piece

Don't want to use the handles? Use **Drag** to grab a part and pull it around directly.
{% endtab %}

{% tab title="Resize (X)" %}
Stretches or shrinks your selection. Two modes:

* **Normal** - grows a part in one direction
* **Both** - grows a part outward from both sides at once

Use **Both** when you want a part to stay centered while it grows.
{% endtab %}

{% tab title="Rotate (C)" %}
Turns parts in any direction. Three modes:

* **Center** - spins the whole selection around its middle
* **Local** - spins every part on its own
* **Last** - spins around the last part you selected

You can also rotate around a part's edge, which is great for hinges and angled walls.
{% endtab %}
{% endtabs %}

### Use increments

Move, Resize and Rotate each have an increment setting. Smaller increments give you fine control, larger ones snap you quickly into a tidy grid. Switch between them as you go instead of fighting the handles.

### Snap parts together

Hold **R** while using Move, Resize or Rotate to snap to other parts. It's the cleanest way to get seams that line up.

* **Move** - snaps to the corners, edges and surfaces of another part
* **Resize** - stretches a part until it touches another part
* **Rotate** - moves the pivot onto another part's corner or edge
* **Paint** - turns into a colorpicker that copies another part's color

## Making it look good

Once the shapes are in, these tools handle the look.

| Tool     | Key | Use it to                                                                         |
| -------- | --- | --------------------------------------------------------------------------------- |
| Paint    | `V` | Pick a color from the presets or the slider                                       |
| Material | `N` | Set the material, cast shadow, transparency and reflectance                       |
| Surface  | `B` | Change a part's SurfaceType                                                       |
| Texture  | `G` | Add Decals and Textures                                                           |
| Mesh     | `H` | Add SpecialMeshes to a part                                                       |
| Lighting | `U` | Add SpotLights, PointLights and SurfaceLights, with custom color, angle and range |

{% hint style="warning" %}
Lots of meshes can cause lag, and that's a Roblox limitation. Players can also turn meshes off with `!tms`, so a base that depends on meshes may look wrong for people on low end devices. Build it so it still looks fine without them.
{% endhint %}

## Making it work

* **New Part (`J`)** - the shapes available are Normal, Truss, Wedge, Corner, Cylinder, Ball, Seat, Vehicle Seat and Spawn.
* **Collision (`K`)** - turn collision off on parts players should walk through, or back on for solid ones.
* **Wiring** - add power and logic to your build. See the [wiring-guide.md](wiring-guide.md "mention"). Only the plot owner can wire.

{% hint style="info" %}
You won't find the Anchor or Weld tools from other F3X versions. Parts are anchored for you, and welding isn't really needed in Town.
{% endhint %}

## Working with lots of parts

Big builds are all about selecting and managing many parts at once.

| Action                                     | Hotkey                 |
| ------------------------------------------ | ---------------------- |
| Add a part to your selection               | Shift + Click          |
| Select with a box                          | Shift + Click and drag |
| Select parts inside your current selection | Shift + K              |
| Group parts                                | Shift + G              |
| Clone                                      | Shift + C              |
| Delete                                     | Shift + X              |
| Undo                                       | Shift + Z              |
| Redo                                       | Shift + Y              |

{% hint style="info" %}
The selection, group and clone hotkeys come from upstream F3X. They aren't covered in the original Town wiki, so they may need a quick in-game check.
{% endhint %}

Deleting is rarely permanent, and you can usually bring things back with Undo. Be careful with huge undo or redo actions, though, like restoring hundreds of deleted parts at once. They can fail or behave strangely.

## Protect your work

* Save often. The save GUI (`!svg`) is the best option since it has a **backup menu** and makes juggling multiple plots easy.
* Clearing your plot with `!clp` wipes the build but keeps the plot, so save first.
* Plot owners can trust friends to build, but remember the responsibility that comes with it.

## Building and plot commands

See the [#building-and-plot-commands](../game-content/commands.md#building-and-plot-commands "mention").

## Take it to Roblox Studio

Press **Shift + P** to export your build. This uses Buildverse Cloud to move it into Roblox Studio, and you'll need the [Import from Building Tools by F3X](http://www.roblox.com/Import-from-Building-Tools-by-F3X-item?id=142485815) plugin on the Studio side.

Know the limits before you rely on it:

* Grouped selections aren't supported
* Wired selections aren't supported
* Uploads from Buildverse's servers can't be imported

## Trusted builders and VFX

The **Decorate** tool adds visual effects like fire, smoke and sparkles. It's only for **Trusted builders**, players the staff team hand picks for exceptional builds. You can't buy it or request it, so the best way to get it is to build something great.

## Hotkey cheat sheet

| Key         | Action                   |
| ----------- | ------------------------ |
| `Z`         | Move                     |
| `X`         | Resize                   |
| `C`         | Rotate                   |
| `V`         | Paint                    |
| `B`         | Surface                  |
| `N`         | Material                 |
| `K`         | Collision                |
| `J`         | New Part                 |
| `H`         | Mesh                     |
| `G`         | Texture                  |
| `U`         | Lighting                 |
| `R` (hold)  | Snapping and colorpicker |
| `Shift + P` | Export                   |

## Good to know

* "Btools" comes from the command of the same name, which puts the tools in your inventory.
* Building Tools is one of three items that can't be dropped. The others are Detain and Fists.

## Gallery

Common Building Tools (btools) colors and modes include:

{% columns %}
{% column %}
<figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption><p>Building Tools in move mode</p></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption><p>Building Tools in scale mode</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column %}
<figure><img src="../.gitbook/assets/image (28).png" alt=""><figcaption><p>Building Tools in rotate mode</p></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption><p>Building Tools in paint mode</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column %}
<figure><img src="../.gitbook/assets/image (30).png" alt=""><figcaption><p>Building tools in surface, material, mesh, and texture modes</p></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../.gitbook/assets/image (31).png" alt=""><figcaption><p>Building tools in collision, new part, and lighting tools</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}
