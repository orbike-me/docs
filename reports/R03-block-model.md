# R03: Block model

*2026-11-23.*

![The first block model from the side, with a simple mannequin](images/v0-side.webp)

## 1. What was made

A parametric block model of the whole vehicle in Blender with a mannequin on it. A script builds the entire scene, so any change of a dimension can be repeated with one run. Two values on the main object drive the mechanism:

- **lean** turns the cradle about the virtual axis at road level, ±38°;
- **steer** turns the front knuckles, ±25°.

## 2. Parameters that changed since R02

| Parameter | R02 | Block model | Reason |
| --- | --- | --- | --- |
| Wheelbase | about 1.45 m | **1.55 m** | with 170 mm cranks the toes touched the front sphere |
| Overall length | about 2.45 m | **2.55 m** | follows from the wheelbase |
| Width | not set | **1.00 m** | set by the spheres, not by the track |
| Lean rails | arc R ≈ 0.95 m | **two arcs, R = 0.25 m**, at x = ±0.27 m, centred on the road | see section 3 |
| Saddle / bottom bracket | 0.85–0.90 m | 0.99 m / 0.30 m | trekking position for 175 cm |
| Front half-shell | not set | part of a cylinder, R = 1.00 m, ±30°, coaxial with the lean axis | see section 3 |

## 3. The design rule: everything shares one axis

The frame, saddle, handlebar, half-shell and rider all turn about the same axis at road level. The rails and the half-shell are arcs **centred on that axis**. This has two effects:

- The radius of an arc can be anything, as long as its centre lies on the road. Two small rails (R = 0.25 m) between the spheres replace one large one. They are lighter, clear the wheels and need no cut-outs in the spheres.
- The half-shell has a radius of 1.00 m, and the farthest point of the sphere is 0.94 m from the axis. **It can never touch the sphere at any lean.**

## 4. Automatic collision test

All combinations of lean {−38°, −20°, 0°, 20°, 38°} and steering {−25°, 0°, 25°} were checked, 15 positions in total. The cradle, rider and half-shell were tested against the chassis, spheres and wheels, and the tyres against the spheres.

**Result: 0 collisions in all 15 positions.** The lowest point of the cradle at 38° (cranks level) is 12.4 cm above the road.

Notes for the next stage:

1. **Inner pedal at large lean.** With the inner pedal down at 38° there is only about 1–2 cm of clearance. A bicycle has the same limit, which is why riders keep the inner pedal up in a turn. A higher bottom bracket or 165 mm cranks would help.
2. The chassis beam passes through the wall of the sphere just above its lower opening.
3. Ackermann is simplified: both wheels turn by the same angle.
4. Suspension travel is not modelled yet. The tyre has about 3 cm of clearance in the sphere.

![The block model leaning 30 degrees](images/v0-lean.webp)

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
