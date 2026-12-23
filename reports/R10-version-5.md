# R10: Version 5, LEDs and cockpit

*2026-12-22. The bodywork, mechanics and rider are the same as in [R09](R09-version-4.md). The LEDs, the lights near the spheres and the cockpit changed.*

![Version 5 without a rider, lights on](images/v5-front.webp)

## LEDs

The LEDs sit on the triangular grid of a geodesic dome, as in version 3.

| | Front | Rear |
| --- | --- | --- |
| Number of LEDs (limit 2,048) | 1,821 | 1,697 |
| Sphere radius R, for the rolling | 0.41 m | 0.42 m |
| Half width of the cover | 0.31 m | 0.34 m |
| Distance to the nearest LED | 18–34 mm, usually 28 | 20–36 mm, usually 30 |

The covers are slightly flattened at the sides, which is why there are two dimensions. The grid is turned so that its own symmetry does not line up with the wheel axle, the steering axis or the direction of travel.

**Removed:** the glowing ring on the sides of the spheres and the hub cap, and the glowing arcs on the mudguard edges. They all showed an axis that does not move.

**Headlight:** switched off it looks like dark glass, switched on it is white.

### The wheel picture

- Orientation: Rz(steering) · Rx(lean) · Ry(rolling).
- Rolling is the integral of v / (R · cos lean), in front also divided by cos steering. The rear sphere does not steer.
- The pattern has three blue trails on the tread, a white rim, three spokes and a white hub. The hub and rim show where the axle is.
- The LEDs switch on from the bottom up, first the rear and then the front.

## Cockpit and parking

![The cockpit when parked, a tablet in the handlebar with the phone in its holder](images/v5-cockpit.webp)

- A 29 × 16 cm tablet is part of the handlebar and turns with it and with the fairing.
- In the middle is a holder with clamps for a 15 × 7 cm phone. Speed, lean and steering are shown beside it.
- The screens are matt so they can be read in sunlight. This is a design of the look, not a working app.
- **Parked mode:** the vehicle stands upright, the rolling stops, and turning the handlebar turns the picture on the front sphere. The screen shows "P".

## Tests

| Test | Result |
| --- | --- |
| Picture orientation in the model against the formula | matches (difference up to 0.00001) |
| Slip of the picture at the contact point, up to 22° of steering and 35° of lean | 0.18% |
| Rolling angle measured on renders | error up to 0.9° |
| Parked: cradle lean and picture | 0°, and the picture follows the handlebar |
| Grid symmetry: LEDs that land on others after a turn about the axle | 29% at most |
| Collisions, 87 settings of steering, lean and cranks | none |

Width 0.77 m, length 2.49 m, height with rider 1.30 m, as in version 4.

The symmetry test counts how many LEDs land within 6 mm of another one after a turn. For comparison, circular rows as in version 4 give 78% and a fully random layout 17%, both calculated on a plain sphere.

![Version 5 from behind, seat leaning 20 degrees, wheels flat on the ground](images/v5-rear.webp)

## Not checked yet

- How visible real LEDs are in sunlight. The brightness in the renders is chosen for the picture.
- Whether the tablet hides the road, and how comfortable the screen is to read.
- Whether the tablet and phone mounts survive vibration.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
