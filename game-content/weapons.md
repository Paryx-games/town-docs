---
description: >-
  Every drivable vehicle in Town - where to find them, how fast they go, and
  what they can do.
icon: car-rear
cover: ../.gitbook/assets/image (15).png
coverY: 0
coverHeight: 435
layout:
  width: default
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
  - public-server
  - commands
---

# Vehicles

## Summary

In Town, vehicles can be spawned at certain locations on the map to make travelling across it easier. A vehicle can only be spawned if another instance of it is unoccupied or it hasn't been spawned yet. Vehicles can also run over and kill players, though the conditions for this are inconsistent and unclear.

{% hint style="info" %}
Vehicles marked with \* are **Town Debug exclusive**.
{% endhint %}

{% hint style="warning" %}
Vehicle availability can change between Town updates. Spawn locations and stats may differ from this guide.
{% endhint %}

| Image                                    | Name                                                    | Location           | Speed (mph) | Acceleration (mph/s) | Capacity |
| ---------------------------------------- | ------------------------------------------------------- | ------------------ | ----------- | -------------------- | -------- |
| ![](<../.gitbook/assets/image (14).png>) | [Humvee](weapons.md#humvee)                             | Standalone Garages | 65          | 10                   | 5        |
| ![](<../.gitbook/assets/image (23).png>) | [Jeep](weapons.md#jeep)                                 | Gas Station        | 50          | ???                  | 4        |
| ![](<../.gitbook/assets/image (25).png>) | [2023 Vector R5-999S\*](weapons.md#2023-vector-r5-999s) | N/A                | N/A         | N/A                  | 1        |

***

## Humvee

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (15).png" alt=""><figcaption><p>A humvee in the grass</p></figcaption></figure></div>

| Stat         | Value                   |
| ------------ | ----------------------- |
| Manufacturer | Polaristar Technologies |
| Spawn        | Standalone Garages      |
| Health       | 200 (per window)        |
| Top speed    | 65                      |
| Acceleration | 10                      |
| Inventory    | 250                     |
| Capacity     | 5                       |

The Humvee is a large, armored vehicle found in garages scattered across the map. It has four seats inside the vehicle and a fifth poking out of a hatch in the roof called the "gunner's seat", making it the highest capacity vehicle in Town. It also has a large container hidden in the trunk that stores up to 250 pounds of items.

### Design

The Humvee's original design was a featureless grey paint job with a tall antenna sticking out of the rear.

On December 27th, 2024, a new design was introduced in an update for Town Debug that overhauled the model and scripts for the Humvee ([patch notes](https://discord.com/channels/633168725259976713/829043271333314601/1322346858852647064), Hapless Studios Discord). The update:

* fixed the delayed and unresponsive vehicle controls
* introduced a highly detailed redesign with a black paint job, orange accent lights, and various labels referencing Polaristar Technologies
* removed the ability to automatically shift into reverse

### Trivia

* The Humvee is referred to as a "Rapid Response" vehicle by a label above the rear-right wheel.
  * Another label directly above reads "Ballistics EXP ISL 1". It currently has no discernible meaning.
* The text on the "Array" mounted above the driver's side door reads:

> Sensor Array A-12
>
> Designed 2067
>
> This array was provided by **Polaristar Technologies** for only proprietary use by rapid response vehicles within the ballistics island experiment ranging from 2074-\[...]
>
> All rights reserved by **Polaristar** and its proprietary companies

* The gunner's seat can still be occupied while the top hatch is closed, resulting in the occupant phasing directly into the hatch.

### Gallery

{% columns %}
{% column %}
<figure><img src="../.gitbook/assets/image (16).png" alt=""><figcaption><p>Open trunk of a Humvee, containing a storage crate.</p></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../.gitbook/assets/image (19).png" alt=""><figcaption><p>Gunner's seat seen from above, through the roof hatch.</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column %}
<figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption><p>Top of the Array mounted atop a Humvee.</p></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption><p>Original Humvee model.</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

***

## Jeep

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure></div>

Spawned at the Gas Station (Fuel Dispenser 1).

| Stat         | Value                                            |
| ------------ | ------------------------------------------------ |
| Health       | 500                                              |
| Top speed    | 50                                               |
| Acceleration | Around 20                                        |
| Capacity     | 4                                                |
| Radio        | Toggleable, 3 different channels                 |
| Windshield   | Can be flipped up or down (no bullet resistance) |

The Jeep is a jeep that resembles that of a Jeep. It has 4 seats with a roof or protection for the driver and passengers, and it is the fastest car (acceleration wise) in one piece.

{% hint style="danger" %}
Avoid shooting the Jeep's rear gas canister. It can destroy the vehicle and harm nearby players.
{% endhint %}

### Tires

Unlike the [Humvee](weapons.md#humvee), the wheels on the Jeep can be popped by bullets and melee weapons, which makes turning and moving more difficult and eventually makes it unable to move at all if all of them are popped. Tires can be repaired using the Wrench, but they will sometimes disappear or get stuck in the car, making them unrepairable or making the car impossible to drive.

### Gas canister

While it's fast, the Jeep has a red gas canister on the back. If it gets shot, it starts to smoke and eventually blows up the car, killing any player around it.

* If a player is standing on top of the Jeep or is in Passive, the explosion flings them out of the map.
* If a player isn't flung, they can lose limbs and their weapons can sometimes be partly destroyed.
* The explosion can destroy the fuel dispensers, blowing them up and leaving a fire that can burn other players.

### Features

The Jeep features a radio and a toggleable windshield. Neither affects the vehicle itself. The radio gives the driver and passengers music to listen to, and the windshield is purely cosmetic.

### Trivia

* It's unknown what exact model of [Jeep](https://en.wikipedia.org/wiki/Jeep) it is.
* It's the only vehicle in the game that can be destroyed.
  * Because of this, it's the only "weapon" in-game that emits an explosion, and the only way the fuel dispensers can be destroyed.

***

## 2023 Vector R5-999S

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (21).png" alt=""><figcaption><p>Only known photo of the motorbikes</p></figcaption></figure></div>

| Stat         | Value               |
| ------------ | ------------------- |
| Manufacturer | Vector Motorcompany |
| Spawn        | N/A                 |
| Health       | N/A                 |
| Top speed    | N/A                 |
| Acceleration | N/A                 |
| Inventory    | N/A                 |
| Capacity     | 1                   |

The **2023 Vector R5-999S** is a special vehicle in Town Debug that can only be spawned by moderators. It was notably used in the "Haplessian Moto GP" event ([announcement](https://discord.com/channels/633168725259976713/1277789843367268383/1372746402689712178), Hapless Studio Discord).

***

Source (required attribution)

{% embed url="https://roblox-town.fandom.com/wiki/Vehicles" %}
