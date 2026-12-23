# R05: Version 1

*2026-11-23. The first complete model. Its dimensions and LED layout are out of date; the physics in section 3 is not.*

![Version 1 from the front: two large spheres densely covered in LEDs](images/v1-front.webp)

## 1. Summary

Orbike is a one-person pedelec that looks as if it rides on two spheres. In reality it rides on four 20" wheels hidden under fixed spherical covers one metre across. The rider sits in a **cradle** that leans about a **virtual axis at road level**, so they balance exactly as on a bicycle while the chassis stays level on four wheels. 5,974 LEDs imitate the rolling of the spheres.

## 2. Parameters

| Parameter | Value |
| --- | --- |
| Length / width / height with screen | 2.55 m / 1.00 m / about 1.25 m |
| Wheelbase / track | 1.55 m / 0.40 m |
| Wheels | 4 × 20" (about Ø0.51 m), 2.0" tyre, Ø160 mm discs |
| Sphere covers | Ø1.00 m, centre 0.44 m above the road, cut at 7 cm, 4 mm shell |
| Lean axis | virtual, at road level; two curved rails, R = 0.25 m |
| Lean / steering range | ±38° / ±25° (Ackermann: 26.4° and 23.7°) |
| Suspension | double wishbones in front, trailing arms behind; 9 kN/m per wheel, 2.7 Hz, 50 mm travel |
| Drive | pedal-by-wire: generator at the cranks, two motors in the rear hubs (250 W in total), battery in the rear sphere |
| Riding position | trekking; saddle 1.02 m, bottom bracket 0.33 m, 165 mm cranks (mannequin 175 cm, 80 kg) |

## 3. Why it works

1. **Balance like on a bicycle.** The virtual lean axis lies on the road between the wheels, like the contact line of a bicycle. The rider balances by steering. In a turn the lean settles at tan φ = v²/(g·R).
2. **The track does not decide the stability.** In balance the rider's force passes through the lean axis into the road between the wheels. No load moves to the outer wheel. For the chassis alone (45 kg) a track of about 0.20 m would do even at 0.8 g.
3. **The limits are those of a bicycle:** grip (up to about 38°) and balance at very low speed. When stopped, the rider locks the cradle and the vehicle stands by itself.
4. **One shared axis.** The rails and the half-shell are arcs centred on the lean axis, so the half-shell (R = 1.00 m) never touches the sphere, whose farthest point is 0.94 m from the axis.
5. **Example from the animation:** 25 km/h and 5° of steering give a radius of 17.7 m, 0.28 g of sideways acceleration and 15.5° of lean.

## 4. LEDs

- **Layout:** a Fibonacci grid, 3,096 LEDs in front and 2,878 behind, about 3 cm apart.
- **Pattern:** eight meridians around the rolling axis, an equator band in the rolling plane, and a broken ring on the side that makes the rolling readable in profile.

| Input | Formula | Effect |
| --- | --- | --- |
| Distance | α = −distance / 0.5 m | the pattern turns like a sphere with a radius of 0.5 m, always in step with the speed |
| Steering (front) | axis turned by the steering angle, α_front = α / cos δ | the front sphere rolls where the wheels point, and faster in a turn |
| Lean | pattern tilted by the lean | the spheres seem to lean with the rider |
| Brake (rear) | colour changes to red | braking |

## 5. Tests

| Test | Result |
| --- | --- |
| Collisions between moving bodies, 15 positions, 88 objects | **0** |
| Collisions inside the chassis | **0** |
| Suspension travel of 30, 40 and 50 mm at −25°, 0° and 25° steering | tyres do not touch the spheres |
| Ackermann at ±25° | 26.4° / 23.7°, as calculated |
| Cradle clearance at 38° | 13.9 cm with cranks level; about 4 cm with the inner pedal down (calculated) |
| Mesh quality | no missing materials, degenerate faces, loose vertices or flipped normals |

One lesson: the first LED pattern could not be read from the side, because in profile you look at the poles of the rolling axis. Fading the poles, adding the side ring and tripling the density fixed it.

## 6. Open questions at the time

1. Whether a four-wheeled pedal-by-wire pedelec fits the definition of a bicycle with assist. The alternative is a shaft with joints from the cranks to the rear axle.
2. The vehicle lacks the self-stability that trail gives a bicycle. A light spring that couples lean to steering should be tested on a prototype or in a simulation.
3. The rims are plain discs, the cockpit is simplified and the mannequin is made of blocks.

![Version 1 from behind](images/v1-rear.webp)

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
