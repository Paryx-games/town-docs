---
keywords:
  - wiring
  - f3x
  - btools
  - wire
  - wires
description: Build interactive doors, buttons, cameras, and sound effects in Town.
icon: wifi
cover: .gitbook/assets/attachment.gif
coverY: 0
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
metaLinks:
  canonical: ./
tags:
  - wiring
  - f3x
---

# Wiring guide

## Roblox Town Wiring Guide

{% hint style="warning" %}
This guide may be a little behind, as it is managed by a single person (me, [paryx](https://paryx.uk/)). **I try to update it as frequently as I can.**
{% endhint %}

Doors that slide. Buttons that actually do things. Security cameras, jumpscare sounds, logic puzzles. All of it runs on **wires**, and a wire is just a **texture placed on a part**. The texture's settings decide what the part does.

New here? Read [Quick start](./#quick-start) and [Circuit rules](./#circuit-rules), then jump to whatever you want to build. This guide is split into [Main Game](./#main-game) and [Debug](./#debug). Already wiring? Each section has a cheat sheet with every wire on one page.

**Jump to:** [Quick start](./#quick-start) · [Circuit rules](./#circuit-rules) · [Main Game](./#main-game) · [Build recipes](./#build-recipes) · [Debug](./#debug) · [Troubleshooting](./#troubleshooting) · [Known gaps](./#known-gaps) · [Quality of life](./#quality-of-life)

***

## Reading this guide

Everything is set in the F3X Texture Tool. **The image below is the most useful reference in this guide, so keep it in mind for every wire you place.**

<div align="left"><figure><img src=".gitbook/assets/Untitled-2026-12-03-1630.png" alt="The F3X Texture Tool with Image ID (Img), Repeat (R1, R2) and Offset (O1, O2) boxes labelled"><figcaption>The F3X Texture Tool. Mode must be Texture and Transparency must be -500 (500 also works). The texture color does not matter.</figcaption></figure></div>

* **R1** is the **wire number**. The **Wire (R1)** column in every table is the value you type into the first Repeat box.
* **R2** is the wire's setting, such as a time, an order or a mode.
* **Img** is the Image ID, used for sounds and extra modes.
* **O1** and **O2** are the Offset boxes (left and right). Only some debug wires use them.

***

## Quick start

{% stepper %}
{% step %}
### Add the wire texture

Use the F3X Texture Tool on the part. Set the mode to **Texture** and **Transparency** to `-500` (`500` also works). The texture color does not matter.
{% endstep %}

{% step %}
### Configure the wire

Set **R1** to the wire number. Set **R2** to its behavior. Use **Img** when the wire needs a sound or mode.
{% endstep %}

{% step %}
### Group and enable the circuit

Select every circuit part and press `Shift + G`. Type `!wc` to enable wiring. Type `!uwc` before editing.
{% endstep %}
{% endstepper %}

Editing a circuit? Always run `!uwc` first, make your changes, then run `!wc` again.

***

## Circuit rules

Every circuit needs a **Start (1)** and **End (2)** wire, including circuits with **Senders (3)** and **Receivers (4)**. Cameras and monitors are the exception. Group every circuit, or it will not work.

* Senders connect to receivers of the **same color**.
* Cameras connect to monitors of the **same color**.
* Use the lowest order value first when several wires activate together.

***

## Main Game

Everything in this section works in the main game: [town - Roblox](https://www.roblox.com/games/4991214437/town)

Wires **1 to 13**, plus wire **14** with Img `1` to `3`, are available here. For everything else, see [Debug](./#debug).

### Main Game cheat sheet

Every Main Game wire at a glance. Details for each one are in the sections below.

| Wire (R1) | Name               | Category | Needs                         |
| --------- | ------------------ | -------- | ----------------------------- |
| **1**     | Start position     | Movement | R2 time, Img sound            |
| **2**     | End position       | Movement | R2 time, Img sound            |
| **3**     | Sender             | Signals  | R2 order                      |
| **4**     | Receiver           | Signals  | R2 order                      |
| **5**     | Force gate         | Signals  | R2 mode `1` to `6`            |
| **6**     | Shoot gate         | Trigger  | Img sound                     |
| **7**     | Touch gate         | Trigger  | R2 mode, Img filter           |
| **8**     | Monitor            | Cameras  | 2+ parts in group             |
| **9**     | Camera             | Cameras  | R2 display order              |
| **10**    | Logic gate         | Signals  | R2 gate `1` to `7`            |
| **11**    | Easing style       | Movement | R2 curve, Img direction       |
| **12**    | Easing direction   | Movement | R2 `1` to `3`, Img direction  |
| **13**    | Debounce           | Signals  | R2 cooldown (seconds)         |
| **14**    | Audio modification | Audio    | Img mode `1` to `3`, R2 value |

***

### Movement

Use these wires to create doors, moving platforms, and animated objects.

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>1</strong></td><td><strong>Start position</strong></td><td>Sets where the part begins.</td><td><strong>R2:</strong> seconds to reach the end. <strong>Img:</strong> activation sound.</td></tr><tr><td><strong>2</strong></td><td><strong>End position</strong></td><td>Sets where the part ends.</td><td><strong>R2:</strong> seconds to return. <strong>Img:</strong> deactivation sound.</td></tr><tr><td><strong>11</strong></td><td><strong>Easing style</strong></td><td>Changes the movement curve. Add it with wires 1 and 2.</td><td><strong>R2:</strong> <code>1</code> Linear, <code>2</code> Sine, <code>3</code> Quad, <code>4</code> Cubic, <code>5</code> Quart, <code>6</code> Quint, <code>7</code> Exponential, <code>8</code> Circular, <code>9</code> Bounce, <code>10</code> Elastic, <code>11</code> Back. <strong>Img:</strong> when it applies (see below).</td></tr><tr><td><strong>12</strong></td><td><strong>Easing direction</strong></td><td>Controls where the easing applies.</td><td><strong>R2:</strong> <code>1</code> In, <code>2</code> Out, <code>3</code> InOut. <strong>Img:</strong> when it applies (see below).</td></tr></tbody></table>

For wires **11** and **12**, **Img** chooses when the setting applies: `0` activation and deactivation, `1` deactivation only, `2` activation only.

Easing changes the feel, not the time. The part takes the same amount of time to reach the end, but its speed along the way is different. Not sure which curve you want? Try a few, or look up easing curves online to see how each one moves.

***

### Signals and logic

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>3</strong></td><td><strong>Sender</strong></td><td>Sends a signal to same-color receivers.</td><td><strong>R2:</strong> activation order. Lower values run first.</td></tr><tr><td><strong>4</strong></td><td><strong>Receiver</strong></td><td>Receives a same-color sender signal. It activates a start or end wire.</td><td><strong>R2:</strong> activation order. Lower values run first.</td></tr><tr><td><strong>5</strong></td><td><strong>Force gate</strong></td><td>Changes a sender's output.</td><td><strong>R2:</strong> mode <code>1</code> to <code>6</code> (see below).</td></tr><tr><td><strong>10</strong></td><td><strong>Logic gate</strong></td><td>Uses receiver inputs to choose an output.</td><td><strong>R2:</strong> <code>1</code> OR, <code>2</code> AND, <code>3</code> NOT, <code>4</code> NAND, <code>5</code> NOR, <code>6</code> XOR, <code>7</code> XNOR.</td></tr><tr><td><strong>13</strong></td><td><strong>Debounce</strong></td><td>Prevents reuse after activation.</td><td><strong>R2:</strong> cooldown in seconds.</td></tr></tbody></table>

<details>

<summary>Force gate modes explained</summary>

The force gate rewrites the signal a sender sends out. Think of a door as the example.

| R2  | Mode                     | What it does                                                                                                         |
| --- | ------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `1` | Negative on activation   | When activated, sends a negative signal. An open door closes. A closed door stays closed. Deactivating does nothing. |
| `2` | Positive on activation   | When activated, sends a positive signal. A closed door opens. An open door stays open. Deactivating does nothing.    |
| `3` | Negative on deactivation | Activating does nothing. When deactivated, sends a negative signal.                                                  |
| `4` | Positive on deactivation | Activating does nothing. When deactivated, sends a positive signal.                                                  |
| `5` | Always off               | Always outputs an off signal, no matter what happens.                                                                |
| `6` | Always on                | Always outputs an on signal, no matter what happens.                                                                 |

</details>

<details>

<summary>Logic gates explained</summary>

Logic gates take receiver inputs (**a** and **b**) and decide the output. The output can also move the group.

| R2  | Gate | Logic            | Output is ON when        |
| --- | ---- | ---------------- | ------------------------ |
| `1` | OR   | a or b           | at least one input is on |
| `2` | AND  | a and b          | both inputs are on       |
| `3` | NOT  | not a            | the input is off         |
| `4` | NAND | not (a and b)    | anything except both on  |
| `5` | NOR  | not (a or b)     | both inputs are off      |
| `6` | XOR  | a or b, not both | exactly one input is on  |
| `7` | XNOR | opposite of XOR  | both on or both off      |

NOT is meant for a single input. See [Known gaps](./#known-gaps) for a note on how it behaves with more than one.

</details>

***

### Triggers

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>6</strong></td><td><strong>Shoot gate</strong></td><td>Activates when shot. Melee does not activate it.</td><td><strong>Img:</strong> sound.</td></tr><tr><td><strong>7</strong></td><td><strong>Touch gate</strong></td><td>Activates when touched.</td><td><strong>R2:</strong> <code>1</code> step on, <code>2</code> step off, <code>3</code> both. <strong>Img:</strong> who can trigger it (see below).</td></tr></tbody></table>

Touch gate **Img** filters:

| Img         | Who triggers it                                       |
| ----------- | ----------------------------------------------------- |
| `0`         | Non-passive humanoids and tools (normal behavior)     |
| `1`         | Humanoids (passive or not) and tools                  |
| `2`         | Humanoids only, passive or not (no tools)             |
| `3`         | Passive humanoids only (no tools)                     |
| `4`         | Tools only (no humanoids)                             |
| `5`         | Non-passive humanoids only (no passive users or tools) |

***

### Cameras

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>8</strong></td><td><strong>Monitor</strong></td><td>Lets players view same-color cameras. Its group needs at least two parts.</td><td>-</td></tr><tr><td><strong>9</strong></td><td><strong>Camera</strong></td><td>Connects to same-color monitors.</td><td><strong>R2:</strong> display order. <code>1</code> shows first.</td></tr></tbody></table>

Players interact with a monitor to flip through its cameras. Camera **R2: 1** always appears before camera **R2: 2**, and so on. Cameras and monitors are the only wires that do **not** need a Start (1) or End (2).

***

### Audio

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>14</strong></td><td><strong>Audio modification</strong></td><td>Changes sound behavior.</td><td><strong>Img:</strong> <code>1</code> looping, <code>2</code> playback speed, <code>3</code> volume. <strong>R2:</strong> speed or volume.</td></tr></tbody></table>

| Img | Mode           | Settings                                                                         |
| --- | -------------- | -------------------------------------------------------------------------------- |
| `0` | Nothing        | No change.                                                                       |
| `1` | Looping        | The wire's state controls the audio. Activation plays it, deactivation stops it. |
| `2` | Playback speed | **R2:** speed.                                                                   |
| `3` | Volume         | **R2:** volume, `0` to `1`.                                                      |

Use playback speed responsibly. As **milda** put it:

> "if you abuse playback speed i will rip it out of your hands and remove it or severely limit it"

***

## Build recipes

Starter layouts pieced together from the rules above. Wire placement details can vary, so test each one in your plot.

{% tabs %}
{% tab title="Button opens a door" %}
**Button group**

* Start (1) and End (2)
* Touch gate (7), or Shoot gate (6) for a shootable button
* Sender (3)

**Door group**

* Start (1) and End (2), with a time in **R2**
* Receiver (4)

Make the sender and receiver the **same color**, group each part, then run `!wc`.
{% endtab %}

{% tab title="Security cameras" %}
**Monitor**

* Monitor (8) on a group of **at least two parts**

**Each camera**

* Camera (9), with **R2** setting the order they show in
* Same color as the monitor

No Start or End needed for either.
{% endtab %}

{% tab title="Timed button" %}
Add a **Debounce (13)** to the button group and set **R2** to the cooldown in seconds. After someone uses it, it cannot be used again until the cooldown ends. Good for stopping button spam.
{% endtab %}

{% tab title="Two-button lock" %}
Give two buttons the same sender color and give the door a receiver for each. Add a **Logic gate (10)** with **R2: 2** (AND) so the door only moves when both are on. Swap to **R2: 6** (XOR) if you want exactly one button held.
{% endtab %}

{% tab title="Sit to interact (debug)" %}
Put **Interact seat (18)** directly on the seat. Any other part or wire in the same group becomes interactable, and interacting with it sits you in the seat. Wire 18 is debug only.
{% endtab %}
{% endtabs %}

***

## Debug

Everything in this section only works in the debug game: [Game - Roblox](https://www.roblox.com/games/6652350934/town-debug)

Wires **15 to 19**, plus wire **14** with Img `4` to `6`, are available here. Everything from [Main Game](./#main-game) also works in debug. Features move to the main game over time, so check the latest update notes. This section reflects the 12/03/26 debug update.

### Debug cheat sheet

Every debug-only wire at a glance. Details for each one are in the sections below.

| Wire (R1) | Name               | Category | Needs                             |
| --------- | ------------------ | -------- | --------------------------------- |
| **14**    | Audio modification | Audio    | Img mode `4` to `6`, O1/O2 ranges |
| **15**    | Sound effects      | Audio    | Img effect, R2/O1/O2              |
| **16**    | Effect priority    | Audio    | R2 priority                       |
| **17**    | Seated             | Trigger  | R2 mode, on the seat itself       |
| **18**    | Interact seat      | Trigger  | On the seat itself, no R2         |
| **19**    | Toggler            | Other    | R2 `1` or `2`                     |

***

### Triggers

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>17</strong></td><td><strong>Seated</strong></td><td>Activates when a player sits or leaves a seat. Apply it directly to the seat.</td><td><strong>R2:</strong> <code>1</code> sits, <code>2</code> leaves, <code>3</code> either.</td></tr><tr><td><strong>18</strong></td><td><strong>Interact seat</strong></td><td>Makes every other part and wire in the seat's group interactable. Interacting sits you in the seat. Apply it directly to the seat.</td><td>R2 is not used.</td></tr></tbody></table>

Since the 12/03/26 update, wires 17 to 19 move along with the non-wire parts in their group.

***

### Audio

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>14</strong></td><td><strong>Audio modification</strong></td><td>Changes sound behavior. Img <code>1</code> to <code>3</code> are in <a href="./#audio">Main Game audio</a>.</td><td><strong>Img:</strong> <code>4</code> playback range, <code>5</code> looping range, <code>6</code> rolloff distance. <strong>O1/O2:</strong> range seconds or distances. Rolloff maximum: 200 studs.</td></tr><tr><td><strong>15</strong></td><td><strong>Sound effects</strong></td><td>Adds an effect to a sound.</td><td><strong>Img:</strong> <code>1</code> pitch shift, <code>2</code> distortion, <code>3</code> equalizer, <code>4</code> chorus. <strong>R2/O1/O2:</strong> effect-specific values.</td></tr><tr><td><strong>16</strong></td><td><strong>Effect priority</strong></td><td>Sets stacking priority for effects of the same type. Place it on the same brick as the effect.</td><td><strong>R2:</strong> priority number. Default: <code>0</code>.</td></tr></tbody></table>

#### Audio modification modes (wire 14)

| Img | Mode             | Settings                                                                  |
| --- | ---------------- | ------------------------------------------------------------------------- |
| `4` | Playback range   | **O1:** start second. **O2:** end second.                                 |
| `5` | Looping range    | **O1:** loop start second. **O2:** loop end second.                       |
| `6` | Rolloff distance | **O1:** lower distance. **O2:** upper distance. Both capped at 200 studs. |

#### Sound effect settings (wire 15)

| Img | Effect      | Settings                                                                                                |
| --- | ----------- | ------------------------------------------------------------------------------------------------------- |
| `1` | Pitch shift | **R2:** octave, `0.5` to `2`.                                                                           |
| `2` | Distortion  | **R2:** level, above `0` up to `1`.                                                                     |
| `3` | Equalizer   | **R2:** low gain, `0` to `90`. **O1:** mid gain. **O2:** high gain. Mid and high range: `-80` to `10`.  |
| `4` | Chorus      | **R2:** depth, `0` to `1`. **O1:** rate. **O2:** mix. See [Known gaps](./#known-gaps) for the ranges.   |

**Equalizer note:** low gain uses the same range as Roblox but shifted up by 80, so `0` to `90` here is the real range.

**Stacking effects:** you can add several effects of the same type to one sound by giving each a different **effect priority (16)**. Effects that share a priority modify the same effect, which is mostly useful for split effects like echo. Wire 16 must go on the **same brick** as the effect it controls, but it is optional (the default priority is `0`).

***

### Other

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>19</strong></td><td><strong>Toggler</strong></td><td>Switches lights and particle emitters.</td><td><strong>R2:</strong> <code>1</code> starts off, <code>2</code> starts on.</td></tr></tbody></table>

The toggler affects **all** light types and particle emitters. Mode `1` is normal and starts disabled. Mode `2` is inverted and starts enabled.

***

## Troubleshooting

Wire not doing anything? Check these in order:

1. Did you group the circuit with `Shift + G`?
2. Did you run `!wc` after your last edit?
3. Does every circuit have a Start (1) and End (2)? Only cameras and monitors skip this.
4. Do senders and receivers (or cameras and monitors) share the **same color**?
5. Is the texture mode set to **Texture** and **Transparency** set to `-500` (or `500`)?
6. Does the monitor's group have at least **two parts**?
7. Are you using a wire from [Debug](./#debug) in the main game? Those wires only work in the debug game.
8. Is a **debounce** cooldown still running?
9. Is the plot **already wired**? If so, nothing will change on live wires that are selected.

***

## Known gaps

* Force gate **Img** values `1` and `2`, plus logic gate **Img** value `1`, need descriptions. The wiki names them Wire Interruption Mode, Change in State Mode and Multi-Bitwise Mode, but does not explain what they do.
* The NOT gate input behavior conflicts between source notes. One says it only supports a single input. Another says it randomly inverts one of several receiver inputs.
* Chorus rate and mix ranges may be reversed. The update notes list rate as `0` to `1` and mix as `0` to `20`, which is the opposite of how Roblox defines them.
* It is untested whether wire **18** also sends a signal like a sender when you interact with it.

***

## Quality of life

### Wire label decals

Put one of these decals on a wire part to tell wires apart at a glance. Paste the decal ID into the Decal tool or open the link.

| Wire (R1) | Name               | Decal ID             | Link                                                                 |
| --------- | ------------------ | -------------------- | -------------------------------------------------------------------- |
| **1**     | Start position     | `79765346106601`     | [Open](https://create.roblox.com/store/asset/79765346106601)         |
| **2**     | End position       | `103645345883761`    | [Open](https://create.roblox.com/store/asset/103645345883761)        |
| **3**     | Sender             | `102828242800067`    | [Open](https://create.roblox.com/store/asset/102828242800067)        |
| **4**     | Receiver           | `134089047080944`    | [Open](https://create.roblox.com/store/asset/134089047080944)        |
| **5**     | Force gate         | `134048666977672`    | [Open](https://create.roblox.com/store/asset/134048666977672)        |
| **6**     | Shoot gate         | `81606988861899`     | [Open](https://create.roblox.com/store/asset/81606988861899)         |
| **7**     | Touch gate         | `125542309936639`    | [Open](https://create.roblox.com/store/asset/125542309936639)        |
| **8**     | Monitor            | `132109736963711`    | [Open](https://create.roblox.com/store/asset/132109736963711)        |
| **9**     | Camera             | `108993688506502`    | [Open](https://create.roblox.com/store/asset/108993688506502)        |
| **10**    | Logic gate         | `138110247184864`    | [Open](https://create.roblox.com/store/asset/138110247184864)        |
| **11**    | Easing style       | `78105067137619`     | [Open](https://create.roblox.com/store/asset/78105067137619)         |
| **12**    | Easing direction   | `126147538258589`    | [Open](https://create.roblox.com/store/asset/126147538258589)        |
| **13**    | Debounce           | `93937491303865`     | [Open](https://create.roblox.com/store/asset/93937491303865)         |
| **14**    | Audio modification | `113499416380188`    | [Open](https://create.roblox.com/store/asset/113499416380188)        |

***

## Credits

**DecodeUnicode** (Town creator, official guide)

**Snqwq** (community guide)
