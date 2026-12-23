# R13: Version 6, smooth spheres and a natural riding position

*2026-12-22. The mechanics, cockpit and control of the picture are the same as in [R10](R10-version-5.md). Report R12 is about the website and is not published here.*

![Version 6 from the side: the rider's knees are lower than the chest](images/v6-side.webp)

## Spheres

- The fixed mudguards above the spheres are gone, together with their lights. The grid of LEDs now covers the top of each sphere too.
- The only mudguard is the one built into the leaning upper part: the fairing in front and the tail behind.
- The headlight sits under the nose of the fairing and turns with the handlebar. The brake light and reflector are in the tail.

| | Front | Rear |
| --- | --- | --- |
| Number of LEDs (limit 2,048) | 1,965 (v5: 1,821) | 1,959 (v5: 1,697) |
| Sphere radius R, for the rolling | 0.41 m | 0.42 m |
| Distance to the nearest LED | 20–37 mm, usually 31 | 21–38 mm, usually 32 |

The grid is about 2 mm coarser than in version 5. A finer one would exceed 2,048 LEDs per sphere once the top is filled. The LED positions are in [orbike-electronics](https://github.com/orbike-me/orbike-electronics).

![Version 6 from above: smooth spheres with LEDs all over](images/v6-top.webp)

## Riding position

| | v5 | v6 |
| --- | --- | --- |
| Knee at its highest point, relative to the breastbone | 21 cm above | 9 cm below |
| Smallest angle between torso and thigh | 29° | 55° |
| Torso angle from horizontal | 23° | 59° |
| Height with rider | 1.30 m | 1.56 m |

Measured on the surface of the suit over a full turn of the cranks.

### What had to move

- Grips: 13 cm back and 9.5 cm up. The handlebar is still above the front sphere.
- Pedal axis: 3.5 cm down. Cranks: 10 cm instead of 12.5 cm.
- The rider's hips: 8 cm forward and 2 cm up. The seat did not change.
- The cam under the seat: fitted to the higher centre of mass (0.767 m above the shaft instead of 0.69 m).

The body shape, the distance between the spheres, the frame and the suspension did not change.

### What the higher position means

- The mechanism works the same: the centre of mass stays 907 mm from the pivot point on the road, and the seat rises by 21.8 mm at 35°.
- 35° of lean matches a turn at 0.58 g (v5: 0.56 g).
- The parking lock must hold 70 Nm at 5° (v5: 64 Nm).
- Air drag will be higher because the rider sits taller. It has not been calculated.

![The seat support to scale at 0, 20 and 35 degrees](images/v6-support.webp)

## Tests

| Test | Result |
| --- | --- |
| Collisions, 87 settings of steering, lean and cranks (suspension at rest) | none |
| Lowest clearance of moving parts | 58 mm at 35° of lean (v5: 60 mm) |
| Arm reach at up to 22° of steering | hands on the grips, elbows at 126–162° |
| Knee angle over a turn of the cranks | 64–99° |
| LED picture orientation against the formula | matches (difference up to 0.00001) |
| Slip of the picture at the contact point | 0.18% |
| Rolling angle measured on renders | error up to 1.7° in front and 1.1° behind |
| Grid symmetry after a turn about the axle | 32% at most |

Width 0.70 m (v5: 0.77 m, because the mudguards were wider), length 2.49 m.

> **Known fault, found after this report.** The 87 settings did not include suspension movement. A later check found that the front tyre touches the lower edge of its cover when the wheel drops while steered, and reaches the spring above 15° of steering. Version 6 keeps this fault; [version 7.1](R18-version-7.md) fixes it.

The knees bend more than on a bicycle, because the feet have to fit above the frame. Only a full-size mock-up will show whether that is comfortable on a longer ride.

![Version 6 from behind, rider leaning 20 degrees, wheels flat on the ground](images/v6-rear.webp)

## Not checked yet

- Spray. Without mudguards on the spheres, only the fairing and the tail stop water, and they do not cover the sides.
- How the headlight lights the road from its new place, and whether the lights meet the rules.
- The comfort of the position on a real person.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
