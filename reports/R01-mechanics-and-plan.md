# R01: Mechanics, first calculations and plan

*2026-11-23. Section 4 and the first two open decisions were replaced by [R02](R02-rider-balances-like-on-a-bike.md) on the same day. We keep this report to show how the idea changed.*

## 1. Goal

- A one-person vehicle with pedals and electric assist, like an e-bike.
- Four wheels on two axles. The two wheels of an axle sit almost side by side.
- The chassis does not lean; it stands like a car. The **rider leans** like on a bicycle, on a seat that tilts relative to the chassis.
- The axles are joined rigidly, but the rider does not sit on that link, only on the tilting part.
- Each pair of wheels hides under a large spherical cover, so the vehicle seems to roll on two spheres.
- A half-shell above the front sphere carries the handlebar, which really steers the front wheels.
- LEDs on the spheres imitate rolling that follows the speed, the steering and the lean.
- Films such as "Tron: Legacy" inspire only the mood. The design is our own and has to obey physics.

## 2. How a single-track vehicle works

- A bicycle is **statically unstable**. It touches the ground along one line and keeps its balance in motion: the rider and the geometry (head angle, trail) keep moving the contact points under the centre of mass.
- In a turn, the bicycle and rider lean by an angle φ at which the sum of gravity and centrifugal force passes through the contact line: **tan φ = v² / (g·R) = a_y / g**.
- The lean cancels the tipping moment, so a single-track vehicle can be very narrow.
- Entering a turn needs countersteering: a short steer the other way that starts the lean.

## 3. How a multi-track vehicle works

- With three or more points of support a vehicle is **statically stable** and does not lean in a turn, apart from body roll.
- The centrifugal force at the height *h* of the centre of mass creates a tipping moment. The weight resists it on an arm of half the track, t/2.
- **Static rollover threshold:** a_y / g = (t/2) / h. A passenger car reaches about 1.2–1.5 g, so it usually slides first.
- Steering uses knuckles on kingpins, Ackermann geometry (the inner wheel turns more), tie rods, kingpin inclination, caster and toe.
- Suspension is independent (wishbones, McPherson) or dependent (beam axle), with a spring and damper for each wheel and often an anti-roll bar.

## 4. Orbike: both principles together

The literature calls this a **narrow tilting vehicle**. The closest existing design is the **Carver**: its cabin tilts while a rear power unit with two wheels stays upright. Related vehicles are the Toyota i-Road, the Piaggio MP3 and the Yamaha Niken. Here **only the rider leans, on a cradle**, while the whole four-wheeled chassis with the spheres stays level.

### 4.1 The key observation

The cradle turns about a longitudinal pivot fixed to the chassis. If the pivot carries only force and no moment, then in a steady turn **the rider's whole mass acts on the chassis as if it were concentrated at the pivot**. The force points along the sum of g and a_y. The moment balance shows it: the term with the rider's arm vanishes when tan φ = a_y/g.

1. The lean **lowers the effective centre of mass** from the torso (about 1.0 m) to the pivot. The pivot should therefore be as low as possible, about 0.35–0.45 m.
2. A seat hanging freely from a high axis makes things **worse**: it swings outwards and moves the mass to the high axis. Rejected.
3. A cradle with a low pivot is an inverted pendulum, so it is unstable. This report concluded that the rider could not balance it and proposed an actuator that sets φ = atan(a_y/g) from speed, steering and an IMU. **R02 shows why that conclusion was wrong.**
4. A simpler alternative was to couple the lean mechanically to the steering and speed.

### 4.2 First stability figures

Assumptions: chassis with spheres, wheels and battery 45 kg, centre of mass at 0.35 m; rider 80 kg, centre of mass at 1.0 m on a fixed seat; pivot at 0.40 m.

| Track t | Fixed seat (h = 0.77 m) | Leaning cradle (h_eff = 0.38 m) |
| ---: | ---: | ---: |
| 0.40 m | 0.26 g | **0.52 g** |
| 0.50 m | 0.33 g | **0.65 g** |
| 0.60 m | 0.39 g | **0.79 g** |

Leaning the rider roughly **doubles the rollover threshold**. At 25 km/h, the e-bike limit:

| Design a_y | Smallest turn radius | Rider lean φ |
| ---: | ---: | ---: |
| 0.26 g | 18.9 m | 14.6° |
| 0.35 g (proposed working limit) | 14.0 m | 19.3° |
| 0.52 g (limit at t = 0.40 m) | 9.5 m | 27.5° |

### 4.3 Wheels and spheres, first approximation

- 20" wheels (about Ø0.51 m), 2.0" tyres, two per axle, track 0.40 m.
- With the wheel steered 25° inside a sphere centred 0.40 m above the road, the farthest point of the tyre is 0.47 m from the centre. With suspension travel (about 40 mm) and clearance, the sphere needs a **diameter of about 1.0 m**.
- Compact option: 16" wheels and a sphere of about Ø0.92 m.
- The sphere is cut off about 7 cm above the road. From the side it still looks complete.
- **The spheres do not turn.** They are fixed to the chassis; the LEDs imitate rolling. The front wheels steer inside the fixed front sphere.
- Wheelbase about 1.45 m, overall length about 2.45 m.
- Drive proposal: cranks in the cradle, a belt or shaft, and a 250 W motor with a differential on the rear axle. Disc brakes on all wheels.
- To be checked: whether a four-wheeled pedelec counts as a bicycle under EU and Polish law.

## 5. LEDs on the spheres

- **Layout:** an even Fibonacci grid on the visible part of the sphere, about 1,000 addressable LEDs per sphere at a spacing of about 5 cm, plus an "equator" band and 16 meridians that make the rolling easy to read.
- **Rolling:** the virtual angular speed is ω = v / r. At 25 km/h and r = 0.5 m this gives 13.9 rad/s, or 2.2 turns per second.
- **Steering:** the front sphere travels a wider arc than the rear one, so it "rolls" faster: v_front = v_rear / cos δ. Its axis turns with the steering angle δ.
- **Lean:** the axis of the pattern tilts by the rider's lean φ, so the spheres seem to lean with the rider.
- **Braking:** the rear sphere glows red in proportion to the deceleration.
- **Aliasing (wagon-wheel effect):** with 16 meridians, 25 km/h and a 240 Hz refresh, the pattern moves about 3.3° per frame against a spacing of 22.5°. That is a safe margin. LEDs with fast PWM (APA102/SK9822) do not flicker on camera.
- **Power:** about 15–20 W per sphere at an average of 30% brightness.

## 6. Look

Two large spheres joined by a slim, low beam. The cradle with the seat, pedals and handlebar floats above it. The first paint idea was metallic graphite with carbon and polished aluminium, and cool white LEDs.

## 7. Planned stages

0. Research, calculations and concept (this report).
1. Geometry decisions: track, wheels, spheres, wheelbase, pivot height, riding position.
2. Block model: proportions, mannequin, collision checks.
3. Mechanics: wheels, suspension, Ackermann, steering, lean mechanism, drive.
4. Bodywork. 5. LED system. 6. Materials. 7. Studio and cameras. 8. Quality control and final renders.

## 8. Decisions this report left open

Track of 0.40 or 0.50 m; active or mechanical lean; 20" or 16" wheels; colour; render engine. R02 answers them.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
