<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-on-dark.svg">
    <img alt="Chalkie" src="assets/logo-on-light.svg" height="96">
  </picture>
</p>

<p align="center"><b>A pocket-sized climbing pet that lives on your keychain.<br>Feed it by climbing.</b></p>

---

Chalkie is a tiny pixel-art companion for boulderers. It hatches from an egg, grows with
every route you send and gets hungry when you skip the gym. The more you climb, the happier
it gets. And when you're at a Kilter or Tension board, Chalkie doubles as a remote that
lights up your next problem.

## Raise your pet

- **Hatch an egg.** Every Chalkie starts as an egg. A handful of sends and it cracks open.
- **Meet the crew.** Out comes Crux the ibex, Jug the goat, Smear the gecko or Dyno the
  squirrel. You don't get to choose.
- **Level up.** Every climb you log gives XP. At level 3 your pet earns its own boulder and
  starts climbing it.
- **Keep it fed.** Stay away from the wall too long and your pet falls asleep, and
  eventually it's gone. Lay a new egg and start over; your climbing log stays.

## Log your session

Log every attempt right on the device: **Fell**, **Sent** or **Flash**, at the grade you
climbed. V-scale, Font, UIAA, YDS or Ewbank, whichever you use. No phone needed at the gym.

## Light up the board

Chalkie connects to Kilter and Tension boards over Bluetooth. Scroll through your route
list, pick a problem and the board lights it up. Log the result with the same buttons.

## The companion app

The Chalkie app for iPhone and Android keeps everything in sync:

- see your pet, its level and your best grade live
- build and organise your route lists, or draw your own on the board map
- install firmware updates over Bluetooth, with no cables

## The hardware

Chalkie runs on small ESP32 boards with a colour display, either a LOLIN D32 Pro with a
1.69" or 1.8" screen and six buttons, or a Waveshare ESP32-S3 with a 1.91" AMOLED touch
screen. Custom boards and 3D-printed cases are in the works.

## Status

Chalkie is a personal project in active development. Things change quickly, and there is
no kit or shop yet. A website is coming.

## Firmware releases

This repository is where Chalkie's firmware is published. The companion app checks
[Releases](https://github.com/0x49b/chalkie/releases) for updates and installs them for you, so there is nothing to
download by hand. Each release contains a firmware image per device
(`firmware-d32pro.bin`, `firmware-amoled.bin`) and a `manifest.json` with checksums.
