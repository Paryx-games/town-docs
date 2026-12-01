---
description: Build interactive doors, buttons, cameras, and sound effects in Town.
icon: wifi
cover: .gitbook/assets/attachment.gif
coverY: 0
layout:
  width: default
  cover:
    visible: true
    size: full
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
---

# Wiring guide

## Roblox Town Wiring Guide

Build interactive doors, buttons, cameras, sounds, and more on your plot. A wire is a texture placed on a part. Its settings determine what it does.

{% hint style="info" %}
**Settings shorthand:** **R1** and **R2** are the Repeat boxes. **Img** is Image ID. **O1** and **O2** are Offset boxes. Items marked **debug** are unavailable in the main game.
{% endhint %}

***

### Quick start

{% stepper %}
{% step %}
### Add the wire texture

Use the F3X Texture Tool on the part. Set **Transparency** to `-500`.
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

### Circuit rules

{% hint style="warning" %}
Every circuit needs a **Start (1)** and **End (2)** wire, including **Transmitters (3)** and **Senders (4).** Cameras and monitors are the exception. Group every circuit, or it will not work.
{% endhint %}

* Senders connect to receivers of the same color.
* Cameras connect to monitors of the same color.
* Use the lowest order value first when several wires activate together.

***

### Movement

Use these wires to create doors, moving platforms, and animated objects.

<table><thead><tr><th width="63">Wire</th><th>Friendly Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>1</strong></td><td><strong>Start position</strong></td><td>Sets where the part begins.</td><td><strong>R2:</strong> seconds to reach the end. <strong>Img:</strong> activation sound.</td></tr><tr><td>2</td><td><strong>End position</strong></td><td>Sets where the part ends.</td><td><strong>R2:</strong> seconds to return. <strong>Img:</strong> deactivation sound.</td></tr><tr><td><strong>11</strong></td><td><strong>Easing style</strong></td><td>Changes the movement curve. Add it with wires 1 and 2.</td><td><strong>R2:</strong> <code>1</code> Linear, <code>2</code> Sine, <code>3</code> Quad, <code>4</code> Cubic, <code>5</code> Quart, <code>6</code> Quint, <code>7</code> Exponential, <code>8</code> Circular, <code>9</code> Bounce, <code>10</code> Elastic, <code>11</code> Back.</td></tr><tr><td><strong>12</strong></td><td><strong>Easing direction</strong></td><td>Controls where the easing applies.</td><td><strong>R2:</strong> <code>1</code> In, <code>2</code> Out, <code>3</code> InOut.</td></tr></tbody></table>

For wires **11** and **12**, use **Img** to choose direction: `0` both ways, `1` deactivating only, or `2` activating only.

### Signals and logic

<table><thead><tr><th width="63">Wire</th><th>Friendly Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>3</strong></td><td><strong>Sender</strong></td><td>Sends a signal to same-color receivers.</td><td><strong>R2:</strong> activation order. Lower values run first.</td></tr><tr><td><strong>4</strong></td><td><strong>Receiver</strong></td><td>Receives a same-color sender signal. It activates a start or end wire.</td><td><strong>R2:</strong> activation order. Lower values run first.</td></tr><tr><td><strong>5</strong></td><td><strong>Force gate</strong></td><td>Changes a sender's output.</td><td><strong>R2:</strong> <code>1</code> negative on activation, <code>2</code> positive on activation, <code>3</code> negative on deactivation, <code>4</code> positive on deactivation, <code>5</code> always off, <code>6</code> always on.</td></tr><tr><td><strong>10</strong></td><td><strong>Logic gate</strong></td><td>Uses receiver inputs to choose an output.</td><td><strong>R2:</strong> <code>1</code> OR, <code>2</code> AND, <code>3</code> NOT, <code>4</code> NAND, <code>5</code> NOR, <code>6</code> XOR, <code>7</code> XNOR.</td></tr><tr><td><strong>13</strong></td><td><strong>Debounce</strong></td><td>Prevents reuse after activation.</td><td><strong>R2:</strong> cooldown in seconds.</td></tr></tbody></table>

### Triggers

<table><thead><tr><th width="63">Wire</th><th>Friendly Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>6</strong></td><td><strong>Shoot gate</strong></td><td>Activates when shot. Melee does not activate it.</td><td><strong>Img:</strong> sound.</td></tr><tr><td><strong>7</strong></td><td><strong>Touch gate</strong></td><td>Activates when touched.</td><td><strong>R2:</strong> <code>1</code> step on, <code>2</code> step off, <code>3</code> both. <strong>Img:</strong> <code>0</code> anyone, <code>1</code> passive allowed, <code>2</code> players only, <code>3</code> passive only, <code>4</code> tools only, <code>5</code> non-passive humanoids only.</td></tr><tr><td><strong>17</strong></td><td><strong>Seated</strong> <em>(debug)</em></td><td>Activates when a player sits or leaves a seat. Place the texture directly on the seat.</td><td><strong>R2:</strong> <code>1</code> sits, <code>2</code> leaves, <code>3</code> either.</td></tr><tr><td><strong>18</strong></td><td><strong>Interact seat</strong> <em>(debug)</em></td><td>Place the texture directly on the seat.</td><td>Behavior needs confirmation.</td></tr></tbody></table>

### Cameras

<table><thead><tr><th width="63">Wire</th><th>Friendly Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>8</strong></td><td><strong>Monitor</strong></td><td>Lets players view same-color cameras. Its group needs at least two parts.</td><td>—</td></tr><tr><td><strong>9</strong></td><td><strong>Camera</strong></td><td>Connects to same-color monitors.</td><td><strong>R2:</strong> display order. <code>1</code> shows first.</td></tr></tbody></table>

### Audio

<table><thead><tr><th width="63">Wire</th><th>Friendly Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>14</strong></td><td><strong>Audio modification</strong></td><td>Changes sound behavior.</td><td><strong>Img:</strong> <code>1</code> looping, <code>2</code> playback speed, <code>3</code> volume, <code>4</code> playback range <em>(debug)</em>, <code>5</code> looping range <em>(debug)</em>, <code>6</code> fade-out distance <em>(debug)</em>. <strong>R2:</strong> speed or volume. <strong>O1/O2:</strong> range seconds or distances. Fade-out maximum: 200 studs.</td></tr><tr><td><strong>15</strong></td><td><strong>Sound effects</strong> <em>(debug)</em></td><td>Adds an effect to a sound.</td><td><strong>Img:</strong> <code>1</code> pitch shift, <code>2</code> distortion, <code>3</code> equalizer, <code>4</code> chorus. <strong>R2/O1/O2:</strong> effect-specific values.</td></tr><tr><td><strong>16</strong></td><td><strong>Effect priority</strong> <em>(debug)</em></td><td>Sets stacking priority for effects of the same type. Place it on the same brick as the effect.</td><td><strong>R2:</strong> priority number. Default: <code>0</code>.</td></tr></tbody></table>

#### Sound effect settings

| Image ID | Effect      | Settings                                                                                               |
| -------- | ----------- | ------------------------------------------------------------------------------------------------------ |
| `1`      | Pitch shift | **R2:** octave, `0.5` to `2`.                                                                          |
| `2`      | Distortion  | **R2:** level, above `0` up to `1`.                                                                    |
| `3`      | Equalizer   | **R2:** low gain, `0` to `90`. **O1:** mid gain. **O2:** high gain. Mid and high range: `-80` to `10`. |
| `4`      | Chorus      | **R2:** depth, `0` to `1`. **O1:** rate. **O2:** mix.                                                  |

{% hint style="warning" %}
Use playback speed responsibly. As **milda** put it:\
\
"if you abuse playback speed i will rip it out of your hands and remove it or severely limit it"
{% endhint %}

### Other

<table><thead><tr><th width="63">Wire</th><th>Friendly Name</th><th>Use</th><th>Settings</th></tr></thead><tbody><tr><td><strong>19</strong></td><td><strong>Toggler</strong> <em>(debug)</em></td><td>Switches lights and particle emitters.</td><td><strong>R2:</strong> <code>1</code> starts off, <code>2</code> starts on.</td></tr></tbody></table>

***

### Known gaps

* Force gate **Img** values `1` and `2`, plus logic gate **Img** value `1`, need descriptions.
* The NOT gate input behavior conflicts between source notes.
* Chorus rate and mix ranges may be reversed.
* Wire **18** needs a description.

### Credits

DecodeUnicode (Town creator, official guide). Snqwq (community guide).
