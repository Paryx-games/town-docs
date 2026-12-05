---
keywords:
  - wiring
  - f3x
  - btools
  - wire
  - wires
description: Build interactive doors, buttons, cameras, and sound effects in Town.
icon: wifi
cover: ../.gitbook/assets/attachment.gif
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
  canonical: wiring-guide.md
tags:
  - wiring
  - f3x
  - commands
---

# Wiring guide

## Roblox Town Wiring Guide

{% hint style="warning" %}
This guide may be a little behind, as it is managed by a single person (me, [paryx](https://paryx.uk/)). **I try to update it as frequently as I can.**
{% endhint %}

Doors that slide. Buttons that actually do things. Security cameras, jumpscare sounds, logic puzzles. All of it runs on **wires**, and a wire is just a **texture placed on a part**. The texture's settings decide what the part does.

New here? Read [Requirements](wiring-guide.md#requirements), [Quick start](wiring-guide.md#quick-start) and [Circuit rules](wiring-guide.md#circuit-rules), then jump to whatever you want to build. This guide is split into [Main Game](wiring-guide.md#main-game) and [Debug](wiring-guide.md#debug). Already wiring? Each section has a cheat sheet with every wire on one page.

**Jump to:** [Requirements](wiring-guide.md#requirements) · [Quick start](wiring-guide.md#quick-start) · [Circuit rules](wiring-guide.md#circuit-rules) · [Main Game](wiring-guide.md#main-game) · [Build recipes](wiring-guide.md#build-recipes) · [Debug](wiring-guide.md#debug) · [Troubleshooting](wiring-guide.md#troubleshooting) · [Known gaps](wiring-guide.md#known-gaps) · [Quality of life](wiring-guide.md#quality-of-life)

***

## Reading this guide

Everything is set in the F3X Texture Tool. **The image below is the most useful reference in this guide, so keep it in mind for every wire you place.**

<div align="left"><figure><img src="../.gitbook/assets/Untitled-2026-12-03-1630.png" alt="The F3X Texture Tool with Image ID (Img), Repeat (R1, R2) and Offset (O1, O2) boxes labelled"><figcaption><p>The F3X Texture Tool. Mode must be Texture and Transparency must be -500 (500 also works). The texture color does not matter.</p></figcaption></figure></div>

* **R1** is the **wire number**. The **Wire (R1)** column in every table is the value you type into the first Repeat box.
* **R2** is the wire's setting, such as a time, an order or a mode.
* **Img** is the Image ID, used for sounds and extra modes.
* **O1** and **O2** are the Offset boxes (left and right). Only some debug wires use them.

***

## Requirements

To use wiring you must:

* Be a member of the **Hapless Studios** Roblox group.
* Have a verified Roblox account with a linked email address.
* Have at least **one hour** of playtime in Town.

***

## Quick start

{% stepper %}
{% step %}
### Add the wire texture

Use the F3X Texture Tool on **any face** of the part. It does not have to be the front. Set the mode to **Texture** and **Transparency** to `-500` (`500` also works). The texture color does not matter. The part itself can be made transparent.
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

| Action                            | Command or shortcut |
| --------------------------------- | ------------------- |
| Apply wiring                      | `!wc`               |
| Remove wiring                     | `!uwc`              |
| Group selected parts              | `Shift/Ctrl + G`    |
| Ungroup selected group            | `Shift/Ctrl + U`    |
| Select group or part in the group | `Shift/Ctrl + T`    |

***

## Circuit rules

Every circuit needs a **Start (1)** and **End (2)** wire, including circuits with **Senders (3)**, **Receivers (4)** and **Touch gates (7)**. Cameras and monitors are the exception. **Debounce (13)** and **Audio modification (14)** also only work in a group that has Start and End. Group every circuit, or it will not work.

* Senders connect to receivers of the **same color**.
* Cameras connect to monitors of the **same color**.
* Use the lowest order value first when several wires activate together.

***

## Main Game

Everything in this section works in the main game: [town - Roblox](https://www.roblox.com/games/4991214437/town)

Wires **1 to 13**, plus wire **14** with Img `1` to `3`, are available here. For everything else, see [Debug](wiring-guide.md#debug).

### Main Game cheat sheet

Every Main Game wire at a glance. Details for each one are in the sections below.

| Wire (R1) | Name               | Category | Needs                              |
| --------- | ------------------ | -------- | ---------------------------------- |
| **1**     | Start position     | Movement | R2 time, Img sound                 |
| **2**     | End position       | Movement | R2 time, Img sound                 |
| **3**     | Sender             | Signals  | R2 order                           |
| **4**     | Receiver           | Signals  | R2 order                           |
| **5**     | Force gate         | Signals  | R2 mode `1` to `6`, Img mode       |
| **6**     | Shoot gate         | Trigger  | Img sound                          |
| **7**     | Touch gate         | Trigger  | R2 mode, Img filter                |
| **8**     | Monitor            | Cameras  | Same color as cameras              |
| **9**     | Camera             | Cameras  | R2 display order                   |
| **10**    | Logic gate         | Signals  | R2 gate `1` to `7`, Img mode       |
| **11**    | Easing style       | Movement | R2 curve, Img when it applies      |
| **12**    | Easing direction   | Movement | R2 `1` to `3`, Img when it applies |
| **13**    | Debounce           | Signals  | R2 cooldown (seconds)              |
| **14**    | Audio modification | Audio    | Img mode `1` to `3`, R2 value      |

***

### Movement

Use these wires to create doors, moving platforms, and animated objects. Activating the group moves the part from Start to End. Deactivating it returns the part to Start.

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>1</strong></td><td><strong>Start position</strong></td><td>Sets where the part begins.</td><td><strong>R2:</strong> seconds to reach the end. <strong>Img:</strong> activation sound.</td></tr><tr><td><strong>2</strong></td><td><strong>End position</strong></td><td>Sets where the part ends.</td><td><strong>R2:</strong> seconds to return. <strong>Img:</strong> deactivation sound.</td></tr><tr><td><strong>11</strong></td><td><strong>Easing style</strong></td><td>Changes the movement curve. Needs wires 1 and 2 in the same group.</td><td><strong>R2:</strong> <code>1</code> Linear (default), <code>2</code> Sine, <code>3</code> Quadratic, <code>4</code> Cubic, <code>5</code> Quartic, <code>6</code> Quintic, <code>7</code> Exponential, <code>8</code> Circular, <code>9</code> Bounce, <code>10</code> Elastic, <code>11</code> Back. <strong>Img:</strong> when it applies (see below).</td></tr><tr><td><strong>12</strong></td><td><strong>Easing direction</strong></td><td>Controls where the easing applies. Optional.</td><td><strong>R2:</strong> <code>1</code> In, <code>2</code> Out, <code>3</code> InOut. <strong>Img:</strong> when it applies (see below).</td></tr></tbody></table>

For wires **11** and **12**, **Img** chooses when the setting applies: `0` or blank for activation and deactivation, `1` for deactivation only, `2` for activation only.

Easing changes the feel, not the time. The part takes the same amount of time to reach the end, but its speed along the way is different. If there is no easing direction wire, the direction defaults to **In**. An easing direction does nothing without an easing style. Not sure which curve you want? Try a few, or look up easing curves online to see how each one moves.

To add sound to a door, put an audio ID in the **Img** box of Start, End, or both. Start plays on activation and End plays on deactivation.

***

### Signals and logic

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>3</strong></td><td><strong>Sender</strong></td><td>Sends a signal to same-color receivers. Also called a signal transmitter.</td><td><strong>R2:</strong> activation order. Lower values run first.</td></tr><tr><td><strong>4</strong></td><td><strong>Receiver</strong></td><td>Receives a same-color sender signal. It activates a start or end wire.</td><td><strong>R2:</strong> activation order. Lower values run first.</td></tr><tr><td><strong>5</strong></td><td><strong>Force gate</strong></td><td>Changes the signal a sender sends out, forcing the receiver into a state.</td><td><strong>R2:</strong> mode <code>1</code> to <code>6</code>. <strong>Img:</strong> <code>1</code> Wire Interruption Mode, <code>2</code> Change in State Mode (see below).</td></tr><tr><td><strong>10</strong></td><td><strong>Logic gate</strong></td><td>Uses receiver inputs to choose an output.</td><td><strong>R2:</strong> <code>1</code> OR, <code>2</code> AND, <code>3</code> NOT, <code>4</code> NAND, <code>5</code> NOR, <code>6</code> XOR, <code>7</code> XNOR. <strong>Img:</strong> <code>1</code> Multi-Bitwise Mode.</td></tr><tr><td><strong>13</strong></td><td><strong>Debounce</strong></td><td>Adds a cooldown after activation.</td><td><strong>R2:</strong> cooldown in seconds.</td></tr></tbody></table>

<details>

<summary>Force gate modes explained</summary>

A **negative** force moves the receiving object toward its start state. A **positive** force moves it toward its end state. If the object is already in that state, nothing happens. Think of a door as the example.

| R2  | Mode                     | What it does                                                                                                         |
| --- | ------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `1` | Negative on activation   | When activated, sends a negative signal. An open door closes. A closed door stays closed. Deactivating does nothing. |
| `2` | Positive on activation   | When activated, sends a positive signal. A closed door opens. An open door stays open. Deactivating does nothing.    |
| `3` | Negative on deactivation | Activating does nothing. When deactivated, sends a negative signal.                                                  |
| `4` | Positive on deactivation | Activating does nothing. When deactivated, sends a positive signal.                                                  |
| `5` | Always negative          | Always forces the start state, no matter what happens.                                                               |
| `6` | Always positive          | Always forces the end state, no matter what happens.                                                                 |

</details>

<details>

<summary>Force gate Img modes</summary>

Normally a force gate reacts to its sender turning on or off, and **R2** picks the response (see the modes above). Setting **Img** to `1` or `2` changes what the force gate reacts to. **R1** stays `5`, and **R2** then picks one of the responses in the tables below.

**Quick glossary**

* A **forcing signal** pushes the receiving object into a state. **Negative** means the start state, so a door closes. **Positive** means the end state, so a door opens. If the object is already there, nothing happens.
* A **non-forcing signal** is a normal signal. It does not push the object into a set state.

**Img `1`: Wire Interruption Mode** (R1 `5`, Img `1`)

| R2  | Behavior                                                  | Door example                                        |
| --- | --------------------------------------------------------- | --------------------------------------------------- |
| `1` | On interruption, sends negative as a forcing signal.      | The door closes (or stays closed) when interrupted. |
| `2` | On interruption, sends positive as a forcing signal.      | The door opens (or stays open) when interrupted.    |
| `3` | When not interrupted, sends negative as a forcing signal. | The door closes whenever there is no interruption.  |
| `4` | When not interrupted, sends positive as a forcing signal. | The door opens whenever there is no interruption.   |
| `5` | On interruption, sends a positive non-forcing signal.     | A normal signal is sent when interrupted.           |
| `6` | When not interrupted, sends a non-forcing signal.         | A normal signal is sent when not interrupted.       |

**Img `2`: Change in State Mode** (R1 `5`, Img `2`)

| R2  | Behavior                                                                     | Door example                                                        |
| --- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `1` | When the state changes, sends negative as a forcing signal.                  | The door closes whenever the sender changes state.                  |
| `2` | When the state changes, sends positive as a forcing signal.                  | The door opens whenever the sender changes state.                   |
| `3` | When the state does not change, sends negative as a forcing signal.          | The door closes when the sender's state stays the same.             |
| `4` | When the state does not change, sends positive as a forcing signal.          | The door opens when the sender's state stays the same.              |
| `5` | When the state changes, sends the current state as a forcing signal.         | The receiver copies the sender's new state.                         |
| `6` | When the state does not change, sends the current state as a forcing signal. | The receiver copies the sender's state even when it did not change. |
| `7` | When the state changes, sends a non-forcing signal.                          | A normal signal is sent only when the state changes.                |
| `8` | When the state does not change, sends a non-forcing signal.                  | A normal signal is sent only when the state stays the same.         |

The difference between the two modes: the normal modes (Img blank) react to the sender activating or deactivating. Wire Interruption Mode reacts to the wire being interrupted. Change in State Mode reacts to whether the sender's state changed. R2 `5` in Change in State Mode is the way to make a receiver follow the sender exactly.

</details>

<details>

<summary>Logic gates explained</summary>

Logic gates take receiver inputs and decide the output. The output can also move the group.

| R2  | Gate | Output is ON when                    |
| --- | ---- | ------------------------------------ |
| `1` | OR   | at least one input is on             |
| `2` | AND  | all inputs are on                    |
| `3` | NOT  | the input is off (single input only) |
| `4` | NAND | only one input is on, or none are    |
| `5` | NOR  | none of the inputs are on            |
| `6` | XOR  | either input is on, but not both     |
| `7` | XNOR | both inputs are the same             |

NOT can only have **one** input receiver. For example, an XOR gate with one active red input turns on. If a second, yellow input also turns on, the XOR gate turns off.

**Img `1`: Multi-Bitwise Mode.** The logic operation happens without visibly moving the wire. The setup assumes:

* There are `2n` receivers and `n` transmitters, where `n` is the number of output bits.
* Every receiver has a unique color and a unique R2 value.
* Every transmitter has a unique R2 value.
* Reusing R2 values may work, but the behavior can be random.
* One way to set it up is to pair receivers in order, so six receivers pair as `(1,2)`, `(3,4)` and `(5,6)`.

</details>

***

### Triggers

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>6</strong></td><td><strong>Shoot gate</strong></td><td>Activates when shot. Melee does not activate it.</td><td><strong>Img:</strong> sound. R2 is not used.</td></tr><tr><td><strong>7</strong></td><td><strong>Touch gate</strong></td><td>Activates when touched. It still needs Start and End in its group.</td><td><strong>R2:</strong> <code>1</code> step on, <code>2</code> step off, <code>3</code> both. <strong>Img:</strong> who can trigger it (see below).</td></tr></tbody></table>

Touch gate **Img** filters:

| Img          | Who triggers it                                        |
| ------------ | ------------------------------------------------------ |
| `0` or blank | Non-passive humanoids and tools (normal behavior)      |
| `1`          | Humanoids (passive or not) and tools                   |
| `2`          | Humanoids only, passive or not (no tools)              |
| `3`          | Passive humanoids only (no tools)                      |
| `4`          | Tools only (no humanoids)                              |
| `5`          | Non-passive humanoids only (no passive users or tools) |

***

### Cameras

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>8</strong></td><td><strong>Monitor</strong></td><td>Lets players view same-color cameras. Its group needs at least two parts.</td><td>R2 and Img are not used.</td></tr><tr><td><strong>9</strong></td><td><strong>Camera</strong></td><td>Connects to same-color monitors and sets the viewpoint.</td><td><strong>R2:</strong> display order. <code>1</code> shows first. Img is not used.</td></tr></tbody></table>

Players interact with a monitor to flip through its cameras. Camera **R2: 1** always appears before camera **R2: 2**, and so on. Cameras and monitors are the only wires that do **not** need a Start (1) or End (2).

***

### Audio

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>14</strong></td><td><strong>Audio modification</strong></td><td>Changes the sound played by Start and End. Needs Start and End in the same group.</td><td><strong>Img:</strong> <code>1</code> looping, <code>2</code> playback speed, <code>3</code> volume. <strong>R2:</strong> speed or volume.</td></tr></tbody></table>

| Img | Mode           | Settings                                                                  |
| --- | -------------- | ------------------------------------------------------------------------- |
| `0` | Nothing        | No change.                                                                |
| `1` | Looping        | Activation plays the audio, deactivation stops it. R2 is not used.        |
| `2` | Playback speed | **R2:** speed multiplier. `2` is twice as fast and `0.5` is half as fast. |
| `3` | Volume         | **R2:** volume, `0` to `1`. Decimals such as `0.5` work.                  |

Use playback speed responsibly. As **milda** put it:

> "if you abuse playback speed i will rip it out of your hands and remove it or severely limit it"

***

### Nested wiring

Nested wiring means putting one wired group inside another. It is how you move an object in more than one direction, build movement with several stages or durations, and attach moving parts to other moving parts. Building Tools have nested grouping by default. Wiring uses it together with the wiring system.

For example, if two parts are grouped and that group is grouped with two more parts, ungrouping the outer group gives you two single parts and the original inner group. There is a video tutorial below on nested wiring made by [LocalGaming](https://www.youtube.com/channel/UCKSKpGLMqJW-733QYClt1Hw).

{% embed url="https://youtu.be/W_00a07GvDA" %}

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

Wires **15 to 19**, plus wire **14** with Img `4` to `6`, are available here. Everything from [Main Game](wiring-guide.md#main-game) also works in debug. Features move to the main game over time, so check the latest update notes. This section reflects the 12/03/26 debug update.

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

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>17</strong></td><td><strong>Seated</strong></td><td>Activates when a player sits or leaves a seat. Apply it directly to the seat.</td><td><strong>R2:</strong> <code>1</code> sits, <code>2</code> leaves, <code>3</code> either.</td></tr><tr><td><strong>18</strong></td><td><strong>Interact seat</strong></td><td>Makes every other part and wire in the seat's group interactable. Interacting sits you in the seat. Apply it directly to the seat. It does not send a signal.</td><td>R2 is not used.</td></tr></tbody></table>

With wire 18, if you hover over another seat in the same group and interact, you sit in that seat instead. The seat with wire 18 is the fallback. This only applies to seats.

Since the 12/03/26 update, wires 17 to 19 move along with the non-wire parts in their group.

***

### Audio

<table><thead><tr><th width="90">Wire (R1)</th><th>Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>14</strong></td><td><strong>Audio modification</strong></td><td>Changes sound behavior. Img <code>1</code> to <code>3</code> are in <a href="wiring-guide.md#audio">Main Game audio</a>.</td><td><strong>Img:</strong> <code>4</code> playback range, <code>5</code> looping range, <code>6</code> rolloff distance. <strong>O1/O2:</strong> range seconds or distances. Rolloff maximum: 200 studs.</td></tr><tr><td><strong>15</strong></td><td><strong>Sound effects</strong></td><td>Adds an effect to a sound.</td><td><strong>Img:</strong> <code>1</code> pitch shift, <code>2</code> distortion, <code>3</code> equalizer, <code>4</code> chorus. <strong>R2/O1/O2:</strong> effect-specific values.</td></tr><tr><td><strong>16</strong></td><td><strong>Effect priority</strong></td><td>Sets stacking priority for effects of the same type. Place it on the same brick as the effect.</td><td><strong>R2:</strong> priority number. Default: <code>0</code>.</td></tr></tbody></table>

#### Audio modification modes (wire 14)

| Img | Mode             | Settings                                                                  |
| --- | ---------------- | ------------------------------------------------------------------------- |
| `4` | Playback range   | **O1:** start second. **O2:** end second.                                 |
| `5` | Looping range    | **O1:** loop start second. **O2:** loop end second.                       |
| `6` | Rolloff distance | **O1:** lower distance. **O2:** upper distance. Both capped at 200 studs. |

#### Sound effect settings (wire 15)

| Img | Effect      | Settings                                                                                                           |
| --- | ----------- | ------------------------------------------------------------------------------------------------------------------ |
| `1` | Pitch shift | **R2:** octave, `0.5` to `2`.                                                                                      |
| `2` | Distortion  | **R2:** level, above `0` up to `1`.                                                                                |
| `3` | Equalizer   | **R2:** low gain, `0` to `90`. **O1:** mid gain. **O2:** high gain. Mid and high range: `-80` to `10`.             |
| `4` | Chorus      | **R2:** depth, `0` to `1`. **O1:** rate. **O2:** mix. See [Known gaps](wiring-guide.md#known-gaps) for the ranges. |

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
3. Does every circuit have a Start (1) and End (2)? Only cameras and monitors skip this. Touch gates, debounce and audio modification still need them.
4. Do senders and receivers (or cameras and monitors) share the **same color**?
5. Is the texture mode set to **Texture** and **Transparency** set to `-500` (or `500`)?
6. Does the monitor's group have at least **two parts**?
7. Are you using a wire from [Debug](wiring-guide.md#debug) in the main game? Those wires only work in the debug game.
8. Is a **debounce** cooldown still running?
9. Is the plot **already wired**? If so, nothing will change on live wires that are selected.

***

## Known gaps

* Chorus rate and mix ranges may be reversed. The update notes list rate as `0` to `1` and mix as `0` to `20`, which is the opposite of how Roblox defines them.
* Multi-Bitwise Mode (logic gate Img `1`) only has its setup rules documented. How it picks the operation and maps inputs to outputs is not explained.
* Wire Interruption Mode (force gate Img `1`) does not define what counts as an interruption.
* Wire 1 and 2 **R2** is unconfirmed. This guide says Start's R2 is the time to reach the end and End's R2 is the time to return. The Fandom wiki says the reverse.

***

## Quality of life

### Wire label decals

Put one of these decals on a wire part to tell wires apart at a glance. Paste the decal ID into the Decal tool or open the link.

| Wire (R1) | Name               | Decal ID          | Link                                                          |
| --------- | ------------------ | ----------------- | ------------------------------------------------------------- |
| **1**     | Start position     | `79765346106601`  | [Open](https://create.roblox.com/store/asset/79765346106601)  |
| **2**     | End position       | `103645345883761` | [Open](https://create.roblox.com/store/asset/103645345883761) |
| **3**     | Sender             | `102828242800067` | [Open](https://create.roblox.com/store/asset/102828242800067) |
| **4**     | Receiver           | `134089047080944` | [Open](https://create.roblox.com/store/asset/134089047080944) |
| **5**     | Force gate         | `134048666977672` | [Open](https://create.roblox.com/store/asset/134048666977672) |
| **6**     | Shoot gate         | `81606988861899`  | [Open](https://create.roblox.com/store/asset/81606988861899)  |
| **7**     | Touch gate         | `125542309936639` | [Open](https://create.roblox.com/store/asset/125542309936639) |
| **8**     | Monitor            | `132109736963711` | [Open](https://create.roblox.com/store/asset/132109736963711) |
| **9**     | Camera             | `108993688506502` | [Open](https://create.roblox.com/store/asset/108993688506502) |
| **10**    | Logic gate         | `138110247184864` | [Open](https://create.roblox.com/store/asset/138110247184864) |
| **11**    | Easing style       | `78105067137619`  | [Open](https://create.roblox.com/store/asset/78105067137619)  |
| **12**    | Easing direction   | `126147538258589` | [Open](https://create.roblox.com/store/asset/126147538258589) |
| **13**    | Debounce           | `93937491303865`  | [Open](https://create.roblox.com/store/asset/93937491303865)  |
| **14**    | Audio modification | `113499416380188` | [Open](https://create.roblox.com/store/asset/113499416380188) |

***

## Credits

**DecodeUnicode** (Town creator, official guide)

**Snqwq** (community guide)

The Town (Roblox) Wiki on Fandom,

{% embed url="https://roblox-town.fandom.com/wiki/Wiring" %}
