# Orbike 3D model, version 7.1

![Side view of version 7.1. The blue shafts of the pedal drive run low between the spheres](../reports/images/v7.1-side.webp)

[orbike-v7.1.blend](orbike-v7.1.blend) (7 MB) is the complete model for [Blender](https://www.blender.org/download/), with the rider, the LEDs and the pedal drive. It was saved in Blender 5.3. The screen pictures are packed inside, and the file needs no add-ons or scripts.

It is a model of shape and movement, not a CAD design ready to build. The strength of the parts has not been calculated, and nothing has been built yet. For something you can print, see the [3D print model](https://github.com/orbike-me/orbike-3d-print) of version 6.

▶ Animations rendered from this model: [how the pedal drive works](https://youtu.be/bw3HZExq-7s) and [the ride](https://youtu.be/TKVzJeD-j1M).

## Move it yourself

Select `Orbike_Root` in the Outliner, open **Object Properties > Custom Properties** and change a value:

| Property | What it does |
| --- | --- |
| `lean` | lean of the seat and rider, up to 35° either way; plus is to the right |
| `steer` | front wheels, up to 22° either way; plus is to the left |
| `distance` | distance travelled in metres; turns the wheels, cranks, chain and shafts |
| `led_mode` | 0 is a tyre on a glowing rim, 1 is a rolling ball |
| `parked` | 1 is parked: the LED picture follows the handlebar |
| `on_front`, `on_rear`, `on_body`, `on_screen` | lights, from 0 (off) to 1 (on) |

To look inside, hide the collections `ORB_Housings`, `ORB_LED`, `ORB_Body` and `ORB_Rider`. The drive is in `ORB_Drive`.

![The rider leans 20 degrees into a turn while the wheels stay flat on the road](../reports/images/v7.1-lean.webp)

## What changed from version 6

- **A mechanical pedal drive.** The pedals turn both rear wheels through a chain and shafts; in version 6 they turned a generator. A 250 W motor assists at the rear axle.
- **Two separate lean joints.** The rear one is hollow, and the drive shaft spins inside it.
- **More room for the front tyres.** The covers end 7 cm above the road, 2 cm higher than before, and the front springs are narrower.
- **The same LEDs.** 1,965 in front and 1,959 at the back, in the same places.

The full story, with tests and open questions, is in report [R18](../reports/R18-version-7.md).

## Found a mistake?

[Open an issue](https://github.com/orbike-me/docs/issues) or ask on [Discord](https://discord.gg/kVjJN4uqZz). A screenshot with the values of `lean`, `steer` and `distance` helps a lot.

## Licence

Copyright (C) 2026 [Visaroy](https://visaroy.com). The model is Open Hardware under [CERN-OHL-S-2.0](LICENSE): you may use and change it, and what you publish from it stays open. Pictures and this text are under [CC BY-SA 4.0](../LICENSE). The Orbike name and logo are not covered; see the [brand rules](https://github.com/orbike-me/.github/blob/main/TRADEMARKS.md).
