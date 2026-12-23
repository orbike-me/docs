<p align="center"><img src="brand/logo-light/orbike-horizontal-banner.png" alt="Orbike" width="420"></p>

# Orbike design documents

[![Documents: CC BY-SA 4.0](https://img.shields.io/badge/documents-CC_BY--SA_4.0-b5efff)](LICENSE)
[![Discord](https://img.shields.io/badge/chat-Discord-5865f2)](https://discord.gg/kVjJN4uqZz)
[![Website](https://img.shields.io/badge/website-orbike.me-ee7a14)](https://orbike.me)

Orbike is a one-person pedal vehicle with electric assist. The rider leans like on a bike while four wheels, hidden under two spheres of light, stay flat on the road. This repository holds the reports behind it: what we calculated, what we tested and what we got wrong.

![Version 7.1 from the front: a helmeted rider above two black spheres covered in LEDs](reports/images/v7.1-front.webp)

▶ **[Watch the version 7 film](https://youtu.be/pFDf95ce8Gw)**, 21 seconds: Orbike starts from its pedals and rides through Koszalin, Poland, into the sunset. Generated with AI: the place is real, the ride is not.

## Start here

1. [The core principle](reports/R02-rider-balances-like-on-a-bike.md): why the rider keeps the balance and the track width hardly matters.
2. [The shaft and the cam](reports/R09-version-4.md#the-seat-support): how ordinary parts put the pivot at road level.
3. [The pedal drive](reports/R15-version-7-drive.md): why a shaft can pass through the lean axis.
4. [Version 7.1](reports/R18-version-7.md): the current model, its tests and what is not checked yet.
5. [The 3D model](model/README.md): a Blender file you can lean, steer and take apart.
6. [All reports](reports/README.md), in order.

You can also [lean the rider yourself](https://orbike.me/#lab) in the simulation on the website.

## Version 7.1 in numbers

| | | | |
| --- | --- | --- | --- |
| Length | 2.49 m | Wheel diameter | 356 mm |
| Width | 0.70 m | Track, each axle | 0.24 m |
| Height with rider | 1.56 m | Lean | up to 35° |
| Seat height | 0.72 m | Turn radius | 4.1 m |
| Wheelbase | 1.66 m | Motor | 250 W, assist up to 25 km/h |
| Pedal drive | chain, shaft and bevel gears | Ratio | 4.11 wheel turns per crank turn |

These numbers come from the 3D model. **Nothing has been built yet**, the strength of the frame has not been calculated, and the masses are estimates.

## Help us find the mistakes

The most useful thing you can do is check a number. Every report ends with a list of what has not been checked, and the [open issues](https://github.com/orbike-me/docs/issues) turn those lists into tasks. Read the [contributing guide](https://github.com/orbike-me/.github/blob/main/CONTRIBUTING.md) or ask on [Discord](https://discord.gg/kVjJN4uqZz).

**No technical skills?** [Put yourself on an Orbike](https://orbike.me/make-a-film/): make a short AI film with your own photo, our pictures and your own scene, then [send us the link](https://github.com/orbike-me/orbike-web/issues/new?template=community-film.yml). See our films on [Higgsfield](https://higgsfield.ai/@prcznsk/projects/orbike).

## Contents

| Folder | What is inside |
| --- | --- |
| [reports](reports) | Design reports with pictures |
| [model](model) | Version 7.1 as a Blender file |
| [brand](brand) | Logo files and colours |

Related repositories: [orbike-electronics](https://github.com/orbike-me/orbike-electronics), [orbike-3d-print](https://github.com/orbike-me/orbike-3d-print), [orbike-web](https://github.com/orbike-me/orbike-web).

## Licence

Copyright (C) 2026 [Visaroy](https://visaroy.com). Full notice: [NOTICE.md](NOTICE.md).

- Reports and pictures: [CC BY-SA 4.0](LICENSE). Credit "Orbike by Visaroy, orbike.me".
- The 3D model and the mechanical design: [CERN-OHL-S-2.0](model/LICENSE).
- The Orbike name and everything in [brand](brand) are not covered by these licences; see the [brand rules](https://github.com/orbike-me/.github/blob/main/TRADEMARKS.md).

The documents are shared without any warranty. If you build from them, you are responsible for testing the result and for the law where you ride.

<sub>Designed by <a href="https://visaroy.com">Visaroy™</a>. Written with the help of AI, see the <a href="https://github.com/orbike-me/.github/blob/main/AI_POLICY.md">AI policy</a>.</sub>
