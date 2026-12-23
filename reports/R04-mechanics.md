# R04: Mechanics

*2026-11-23. Describes version 1. Later versions changed the wheels (R06), the steering link (R07) and the seat support (R09).*

## 1. Scope

This stage added suspension, Ackermann steering, brakes, drive, battery and a lean lock to the block model. Scripts generate everything, and a test script checks the scene.

## 2. Solutions

| System | Solution | Reason |
| --- | --- | --- |
| Front suspension | double wishbones on each wheel, upright knuckle inside the rim, coil-over damper | fits in the sphere at 26° of steering and 50 mm of travel |
| Rear suspension | a trailing arm on each wheel, pivot 0.20 m ahead of the axle, coil-over damper | simple, no rigid axle between the wheels, room for the battery |
| Steering | handlebar on the cradle, hydraulic pump, lines along the frame, cylinder on the front subframe, tie rod | the cradle turns about an axis on the road, so a shaft cannot run coaxially; hydraulics carry the motion 1:1 without electronics |
| Steering geometry | Ackermann: tan δ = L·tan δc / (L ∓ (t/2)·tan δc), L = 1.55 m, t = 0.40 m | the tyres roll without scrubbing |
| Brakes | four Ø160 mm discs with hydraulic calipers | as on an e-bike |
| Drive | **pedal-by-wire**: the cranks turn a generator and two motors in the rear hubs drive the wheels | the cranks lean with the cradle, and a chain or shaft across a virtual axis on the road would be very complex |
| Battery | in the rear sphere between the wheels | hidden, low and away from the cranks |
| Lean lock | a clamp on each cradle carriage that grips the rail | the rider applies it when parked, and the vehicle stands by itself |
| Pedals | bottom bracket raised to 0.33 m, 165 mm cranks | inner pedal clearance at 38° grew from about 1 cm to about 4 cm |

Still to be checked: whether pedal-by-wire, with no mechanical link between crank and wheel, fits the definition of a bicycle with assist (EN 15194).

## 3. Calculations

**Ackermann.** Centre angle δc, inner and outer wheel, and the turn radius of the middle of the rear axle:

| δc | Inner | Outer | Radius |
| ---: | ---: | ---: | ---: |
| 9.8° | 10.0° | 9.6° | 9.0 m |
| 19.2° | 20.0° | 18.4° | 4.5 m |
| 23.7° | 25.0° | 22.6° | 3.5 m |

In the model, 25° at the slider gives wheel angles of 26.4° and 23.7°, which matches the formula.

**Springs and damping.** Mass 125 kg on four wheels, about 31 kg per wheel:

| Wheel rate | Frequency | Static deflection | Damping (ζ = 0.3) |
| ---: | ---: | ---: | ---: |
| 6 kN/m | 2.2 Hz | 51 mm | 260 N·s/m |
| **9 kN/m (chosen)** | **2.7 Hz** | **34 mm** | **320 N·s/m** |
| 12 kN/m | 3.1 Hz | 26 mm | 370 N·s/m |

Wheel travel is about 50 mm up from the static position. With a motion ratio of about 0.6 the spring rate is about 25 kN/m.

When the rider balances correctly, their force enters the road between the wheels, so the suspension carries no roll moment. No anti-roll bar is needed, and the springs only handle bumps.

## 4. Tests

| Test | Range | Result |
| --- | --- | --- |
| Collisions between bodies | 15 positions: lean −38° to 38°, steering −25° to 25°, 79 objects | **0** after fixes |
| Collisions inside the chassis | position 0°/0° | **0** |
| Suspension travel | wheels raised by 30, 40 and 50 mm at −25°, 0° and 25° steering | tyres do not touch the spheres |
| Ackermann | slider ±25° | 26.4° / 23.7° |
| Cradle clearance without rider | 38° lean | 13.9 cm with cranks level; about 4 cm with the pedal down (calculated) |

Found and fixed on the way: the rear arm cut through the disc; a knuckle arm touched the front damper at 25°; the lean clamp entered the sphere; the beam cut through the sphere walls.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
