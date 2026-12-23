# R06: Version 2

*2026-11-23. Narrower, on quad-style wheels, with far fewer LEDs.*

![Version 2: smaller spheres with seven rings of LED strip](images/v2-front.webp)

## 1. Rules and drive

Orbike is a prototype. We design it to fit the rules for bicycles where they are clear, and note the points that are not.

> This is our reading of the rules as designers, not legal advice. Check the law where you live.

| Requirement | Source | Version 2 |
| --- | --- | --- |
| Bicycle width ≤ 0.9 m | Polish Road Traffic Act, art. 2(47) | **0.88 m**, set by the spheres |
| Driven by the rider's muscles | same | pedals |
| Assist starts with the pedals, ≤ 48 V, ≤ 250 W continuous, fades out by 25 km/h | same; EU Regulation 168/2013, art. 2(2)(h), excludes such vehicles from type approval | **48 V** battery, one **250 W** motor in the rear axle, **25 km/h** limit in the controller |
| Number of wheels | neither the Polish definition nor the EU exclusion limits it; certified four-wheeled electric cargo bikes exist, for example CityQ (EN 17860) | 4 wheels |
| Bicycle equipment | technical conditions for vehicles, to be confirmed in the current text | headlight, rear light and four disc brakes are there; **to add:** a red rear reflector and a bell |

**Pedal-by-wire** means the cranks turn a generator and an electric motor drives the wheels, with no chain. We found no rule that forbids it, and the motor runs only while the rider pedals. What is unclear is whether a vehicle counts as "driven by muscle power" when that power passes through a cable. Such systems exist on 250 W e-bikes (Schaeffler Free Drive, earlier Mando Footloose). The mechanical alternative is a chain from the cranks to a countershaft on the axis of the rails, then a jointed shaft to the rear axle.

Sources: [Road Traffic Act](https://eli.gov.pl/eli/DU/2021/720/ogl/pol/pdf), [EU rules for e-bikes](https://eu-representa.com/insights/e-bike-e-scooter-eu-rules), [CityQ and EN 17860](https://cityq.com/latest_news/europes-first-4-wheel-cargo-bike-approved-according-to-safety-standards/), Schaeffler Free Drive in [BikeRadar](https://www.bikeradar.com/news/schaeffler-free-drive-chainless-drive-system/) and [IEEE Spectrum](https://spectrum.ieee.org/emotor-chain-free-cargo-bike).

## 2. Dimensions

| Parameter | v1 | v2 |
| --- | --- | --- |
| Width | 1.00 m | **0.88 m** |
| Length | 2.55 m | **2.32 m** |
| Height | 1.25 m | 1.25 m |
| Sphere | Ø1.00 m, centre 0.44 m | **Ø0.88 m, centre 0.40 m**, cut at 6 cm |
| Wheelbase | 1.55 m | **1.43 m** |
| Track | 0.40 m | **0.28 m** (kingpins 0.14 m apart) |
| Wheels | 20" bicycle wheels with spokes | **14x4.10-6 quad or kart type**, steel disc rim |

Stability does not change, because the rider balances on a lean axis at road level (R02). The narrower track only follows from the smaller sphere.

## 3. Wheels and chassis

![Version 2 wheels with solid rims](images/v2-wheels.webp)

- **14x4.10-6 tyre** (Ø356 × 104 mm, tubeless) on a **6" steel disc rim**: a full disc without spokes, with offset and four bolts. Such a rim carries side forces like the wheel of a car, a quad or a golf cart.
- **Brakes:** four Ø132 mm discs with calipers hidden in the rim.
- **Front:** short double wishbones. The kingpin sits 70 mm inside the wheel centre, so the scrub radius is 70 mm, a compromise forced by the width. A prototype has to show whether the handlebar kicks; a steering damper would help. Ackermann is calculated for the kingpins (25° gives 25.5° and 24.5°).
- **Rear, like a golf cart:** a rigid axle with a differential and a 250 W, 48 V motor, on two trailing arms with two dampers.
- **Chassis beam:** an arm on each side passes over the wheels to the subframe, because at full lock the inner wheel moves close to the centre line. The 48 V battery sits on the rear arm above the axle.

## 4. LED system

### 4.1 Grids compared

| Grid | Principle | Good | Bad |
| --- | --- | --- | --- |
| **Fibonacci** (v1) | points on a golden-angle spiral | the most even density | each LED sits alone on a custom board, 5,974 pieces; a rolling pattern flickers on an irregular grid |
| **Geodesic** | an icosahedron divided into triangles | even, flat panels are easy to make | the rolling direction does not follow the grid; many LEDs |
| **Globe** with its poles **on the sides of the sphere** | rings lie in planes parallel to the direction of travel | rolling is just a shift along each ring, and a ring is ordinary LED strip | fewer LEDs near the poles, where the sphere "rolls" slowest |

**Chosen for v2: a globe with seven rings of strip per sphere**, at 0, ±0.13, ±0.25 and ±0.34 m from the rolling plane, 30 LEDs per metre, in grooves with a diffuser.

| | v1 (Fibonacci) | v2 (rings) |
| --- | --- | --- |
| LEDs front / rear / total | 3,096 / 2,878 / 5,974 | **357 / 322 / 679** (−89%) |
| Construction | custom flexible boards | standard addressable strip, about 12 m front and 11 m rear |
| Power (pattern about 25%, half brightness) | about 30–40 W | about 15 W, up to 120 W at full white |

### 4.2 The effect

- **Rolling:** eight bright segments move by α = s / R, where s is the distance and R = 0.44 m. At 25 km/h α grows by 15.8 rad/s, or 2.5 turns per second.
- **Steering** (front only): the pattern turns by δ, which on the rings becomes a phase shift that grows towards the sides. The front sphere speeds up by 1/cos δ.
- **Lean:** a phase shift that depends on the height suggests a tilted rolling axis. R07 explains why this was not convincing enough.
- **Braking:** the rear sphere fades to red in proportion to the braking force.

### 4.3 Control, proposed

- One ESP32-S3 per sphere with seven parallel data outputs, one per ring, up to about 60 LEDs each.
- WS2815 strip (12 V, with a backup data line). 60 LEDs × 30 µs is about 1.8 ms, more than 300 Hz.
- Inputs over CAN: speed, steering angle, lean angle and brake.
- Each frame: α += v·dt / R, then brightness = f(θᵢ + α) for each LED.
- A 48 V to 12 V converter, about 100 W peak.

The current design is in [orbike-electronics](https://github.com/orbike-me/orbike-electronics).

## 5. Tests

| Test | Result |
| --- | --- |
| Collisions, 15 positions (lean ±38°, steering ±25°), 127 objects | **0** |
| Collisions inside the chassis | **0** |
| Suspension travel of 30, 40 and 50 mm at −25°, 0° and 25° | tyres do not touch the spheres |
| Ackermann | 25.5° / 24.5° for the kingpins |
| Overall width | **0.88 m** ≤ 0.90 m |

## 6. Open questions at the time

1. The 70 mm scrub radius: check the force on the handlebar when only one wheel brakes.
2. Add a red rear reflector and a bell.
3. Simulate the balance (cradle and steering) before building a prototype.

## 7. The name

Before "Orbike" was chosen, the ideas included Ballet, Bal4nce, Dubble, Oove, Spheel, Marbl, Roll2 and Gl0b.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
