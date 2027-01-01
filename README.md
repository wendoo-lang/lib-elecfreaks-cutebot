# Cutebot for Wendoo

<img src="icons/drive.svg" alt="A Cutebot seen from above, with an arrow pointing forward" width="160">

Use an [ELECFREAKS Cutebot](https://shop.elecfreaks.com/products/elecfreaks-micro-bit-smart-cutebot-kit-without-micro-bit-board)
with your [BBC micro:bit](https://microbit.org/buy/bbc-microbit-single/), and
program it in Wendoo. Build a line follower, keep the robot inside a taped-off
area, or drive it by remote control with a gamepad.

## What is this?

**[Wendoo](https://github.com/wendoo-lang/wendoo-lang)** is a programming
language made of tiles. You place tiles side by side to make rules, and each
rule reads like a sentence: WHEN something happens, DO something.

**The [BBC micro:bit](https://microbit.org/buy/bbc-microbit-single/)** is a pocket-sized computer with
buttons, lights, sensors and a radio.

**The [Cutebot](https://shop.elecfreaks.com/products/elecfreaks-micro-bit-smart-cutebot-kit-without-micro-bit-board)**
is a small robot car, controlled by a micro:bit that plugs into it.

This library adds tiles for the Cutebot to Wendoo.

## What you need

- A [BBC micro:bit V2](https://microbit.org/buy/bbc-microbit-single/)
- The [ELECFREAKS Cutebot](https://shop.elecfreaks.com/products/elecfreaks-micro-bit-smart-cutebot-kit-without-micro-bit-board),
  sold as the **Smart Cutebot Kit**. The Cutebot Pro is a different robot, and
  this library is not made for it.
- The [Wendoo micro:bit app](https://microbit.playwendoo.com), which runs in
  your web browser

## Getting started

1. Open the [Wendoo micro:bit app](https://microbit.playwendoo.com) and create a
   project.
2. Open **Libraries**, find **Cutebot** and add it.
3. Try the new tiles, starting with the example below.
4. Send your program to the micro:bit, then plug the micro:bit into the Cutebot
   and switch the robot on.

This example drives forward while you hold button A:

```
WHEN [button A] [held]   DO [cutebot drive]
```

Release the button and the robot stops.

## Tiles to start with

| | Tile | What it does |
| --- | --- | --- |
| <img src="icons/drive.svg" alt="" width="48"> | **cutebot drive** | Drives forward or backward |
| <img src="icons/turn.svg" alt="" width="48"> | **cutebot turn** | Turns while moving forward |
| <img src="icons/pivot.svg" alt="" width="48"> | **cutebot pivot** | Rotates in place |
| <img src="icons/stop.svg" alt="" width="48"> | **cutebot stop** | Stops the robot |
| <img src="icons/line-left.svg" alt="" width="48"> | **cutebot line** | Detects a dark line on the floor |

Every tile has a help page in the app, with examples and options.

## Follow a line

Put black tape on a light-colored floor, and use these rules:

```
WHEN [cutebot line (left)] [and] [cutebot line (right)]   DO [cutebot drive]
ELSE [cutebot line (left)]                                DO [cutebot turn] [left]
ELSE [cutebot line (right)]                               DO [cutebot turn] [right]
```

The robot drives while both sensors are over the line. When it drifts to one
side, it turns back.

## Drive it with a gamepad

With a second micro:bit and a Yahboom gamepad, you can drive the Cutebot by
remote control. On the robot, add the
**[Yahboom Gamepad](https://github.com/wendoo-lang/lib-yahboom-gamepad)**
library alongside this one, and use this rule:

```
WHEN [receive stick position]   DO [cutebot drive]
```

The gamepad needs a program too. See the
[Yahboom Gamepad page](https://github.com/wendoo-lang/lib-yahboom-gamepad#drive-a-robot).

## More ideas

- Drive forward and stop at a line.
- Mark out an area with black tape and keep the robot inside it.
- Play a sound each time the robot crosses a line.
- Count line crossings and show the total on the display.
