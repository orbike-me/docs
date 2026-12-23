# R07: Version 3

*2026-11-23. A picture that turns on three axes, mudguards, and a handlebar that turns like on a bicycle.*

![Version 3: spheres with an LED grid, mudguards and a bicycle handlebar](images/v3-front.webp)

## 1. What changed since version 2

| Point | v2 | v3 |
| --- | --- | --- |
| LEDs | seven upright rings (679 LEDs). Lean and steering only shifted the phase, which did not look like a tilted sphere | **an even geodesic grid over the whole sphere, 2,211 LEDs. The pattern is a virtual sphere turned about X, Y and Z** |
| Front cover | half-shell on the cradle, leaning with the rider | **mudguard 22 mm above the sphere, fixed to it** |
| Rear cover | none | **larger mudguard, 35 mm above the sphere, with rear light, brake light and reflector** |
| Handlebar | rigid on the cradle | **turns about the head tube, 1:1. Grips at 1.10 m** |
| Steering link | hydraulic | **two pull-pull cables between two drums** (section 4) |

## 2. The spheres as a display

### Where the idea comes from

- **Mini Sphere by Carl Bugeja:** 945 LEDs on triangular flexible boards in a geodesic layout, with a diffuser. Its author notes that circles and faces have ragged edges at that pixel count ([Hackaday](https://hackaday.com/2024/05/31/how-to-cram-945-leds-into-a-teeny-tiny-vegas-style-sphere), [Hackster](https://www.hackster.io/news/from-vegas-to-your-desk-carl-bugeja-miniaturizes-the-iconic-sphere-venue-with-flexible-pcbs-cd0156172eda)).
- **Sphere in Las Vegas:** about 1.2 million LED pucks, evenly spaced on panels ([Populous](https://populous.com/project/sphere)).

### Layout: a geodesic grid, ν = 12

- An icosahedron has 20 triangular faces. Each is divided into 12 × 12 small triangles and the nodes are projected onto the sphere: 10·ν² + 2 = **1,442 nodes on a full sphere**. Every node has six neighbours except twelve that have five.
- The spacing is about 4 cm and equal in every direction. There are no poles as on a globe, so a picture can turn freely.
- Without the part near the road and the openings for the beam and cables, there are **1,097 LEDs in front and 1,114 behind, 2,211 in total**.
- To build it, each of the 20 triangles can be one identical board under a translucent shell.

### The picture: a virtual sphere turned about X, Y and Z

Each LED knows its direction **p** on the sphere. The virtual sphere has the orientation **O = Rz(δ)·Rx(φ)·Ry(α)**:

- α = distance / R is the rolling about the transverse axis. The front sphere uses α / cos δ, because it travels a wider arc.
- φ is the rider's lean, so the rolling axis tilts with them.
- δ is the steering (front sphere only), so the rolling axis turns with the wheels.

The colour of an LED is the pattern of the virtual sphere at **q = Oᵀ·p**. The pattern has patches like a ball and an equator in the rolling plane that shows directly how the sphere leans and steers. Any spherical image could be shown instead. This formula is still used today.

### Control, first concept

One controller per sphere with eight parallel outputs, about 140 LEDs per line and about 4 ms per frame, so more than 200 Hz. The controller stores **p** for each LED and calculates one 3×3 rotation per LED per frame. Typical power is estimated at about 20 W per sphere.

## 3. Mudguards

- **Front:** a piece of a concentric sphere 22 mm above the surface, 0.73 m wide, on five spacers. The headlight is at its front edge.
- **Rear:** 35 mm above the sphere, 0.81 m wide, with the rear and brake light at its edge and a red reflector below.
- The vehicle is still **0.88 m** wide.

## 4. Handlebar and steering link

The head tube on the cradle leans back by about 17°. The handlebar carries the displays, a small screen, mirrors, brake levers and a bell, and everything turns with it.

| | Pull-pull cables | Hydraulics (v2) | Steer-by-wire |
| --- | --- | --- | --- |
| Feel and play | direct, no play when preloaded | no play, but may drift with a leak or air | no feel, needs a feedback motor |
| Effect of the leaning cradle | none: moving the housing does not change the length of cable inside it | none | none |
| Reliability and service | simple, cheap, bicycle and kart parts | seals, bleeding, fluid | safety-critical electronics |
| Weight and cost | lowest | medium | highest |

**Chosen: two pull-pull cables in housings**, as in boats and some karts, 1:1 and preloaded. The housings run close to the lean axis, which limits bending at ±38°. Hydraulics stay as a backup in case the friction is too high.

Left for version 4: a caster angle of about 5–8° so that the handlebar centres itself, and a steering damper.

## 5. Tests

| Test | Result |
| --- | --- |
| Collisions, 15 positions (lean ±38°, steering ±25°) | **0** |
| Collisions inside the chassis, with mudguards | **0** |
| Mesh quality | no errors |
| Dimensions | **0.88 m** wide, 2.37 m long |

![Version 3 without spheres: wheels, suspension and steering cables](images/v3-chassis-front.webp)

![Version 3 without spheres, from the side](images/v3-chassis-side.webp)

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
