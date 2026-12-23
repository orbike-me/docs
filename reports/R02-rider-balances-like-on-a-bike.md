# R02: The rider balances like on a bike

*2026-11-23. Replaces section 4 of [R01](R01-mechanics-and-plan.md). The principle still holds today. The curved rails described here were replaced by a shaft and a cam in [R09](R09-version-4.md).*

## 1. What changed and why

R01 treated the vehicle as a narrow car in which the rider only helps with stability. That made the track width decide when it tips over. It was a wrong reading of the goal.

The goal is: **the rider balances on an axis and leans like on a bicycle. The human brain decides and the mechanism carries it out.** Recalculated on that basis, the track width hardly affects stability, on one condition: **the axis about which the rider leans must lie at road level**, where the tyre contact line of a bicycle is.

## 2. Why it works like a bicycle

- **Bicycle:** the rider and bicycle are an inverted pendulum standing on the tyre contact line. The brain balances by steering, which moves that line under the centre of mass. In a turn the lean settles at **tan φ = v²/(g·R)** and the resultant force passes exactly through the contact line, so there is no tipping moment.
- **Orbike:** the rider sits in a **cradle** that leans about a **virtual longitudinal axis at road level**, halfway between the left and right wheels. For the rider this axis is what the contact line is on a bicycle.
- **The balance is the same.** The rider turns the handlebar, the chassis steers, and the lean axis, which belongs to the chassis, moves sideways under the rider's centre of mass. Countersteering works too: to turn right you briefly steer left, lean right, then steer right. The brain does this by habit.
- **Why the track width does not matter:** a balanced rider passes a force to the cradle but no moment. The force runs through the lean axis, which lies on the road between the wheels, so it enters the ground exactly between them. Left and right wheel loads stay equal, no load moves to the outer wheel, and nothing tips the chassis.

### Honest limits, the same as on a bicycle

1. **Tyre grip.** The largest lean is about atan μ: about 38° on dry asphalt (μ ≈ 0.8) and less in the wet. At 25 km/h a radius of 10 m needs 26° of lean. A radius of 5 m would need 44.5°, which no bicycle can do.
2. **The mass of the chassis itself** (about 45 kg, centre of mass at about 0.35 m) creates a small sideways moment. Even at 0.8 g a track of about 0.20 m is enough. The track is therefore chosen to fit the wheels and the sphere, not for stability.
3. **Very low speed.** Balancing by steering needs motion. Orbike has an advantage here: when stopped, the rider locks the cradle upright and the vehicle stands on four wheels.
4. **Rider error** (leaning without steering) ends as on a bicycle: the cradle reaches its stop at about ±40° and only then does the moment load the chassis. The stops should be soft and progressive.

## 3. The mechanism

- **A virtual axis at road level.** A bearing cannot sit in the tarmac, so a mechanism must turn the cradle about a point on the ground. Two options were considered:
  - (a) a **curved rail** with its centre at road level and rollers in the beam between the axles (chosen for versions 1–3);
  - (b) a **four-bar linkage** with its instant centre on the ground: compact, but the centre wanders at large angles.
- **The cradle** carries the seat, cranks and handlebar. Everything the rider touches leans with them. At 30° the rider's centre of mass moves sideways by about 0.5 m.
- **Steering** goes from the leaning handlebar to the level chassis through push-pull cables or hydraulics. It is purely mechanical, with no electronics in the balance loop.
- **A lean damper** smooths the motion. An **upright lock** for parking is the rider's decision. Electronics only measure the lean for the LEDs.
- **To be checked:** whether riding without the self-stability that trail gives a bicycle is comfortable. If not, a light spring that couples lean to steering could imitate it.

## 4. Working parameters

| Parameter | Value | Note |
| --- | --- | --- |
| Wheels | 20" (about Ø0.51 m), 2.0" tyre | later replaced, see R06 |
| Track, each axle | 0.40 m | chosen to fit in the sphere |
| Sphere cover | Ø1.0 m, centre 0.44 m above the road, cut at 7 cm | wheel envelope at 25° steering: 0.47 m |
| Wheelbase | about 1.45 m | to be refined in the block model |
| Lean axis | virtual, at road level | |
| Lean range | ±38°, stops at ±40° | grip limit |
| Riding position | trekking bicycle, saddle about 0.85–0.90 m | mannequin 175 cm, 80 kg |

## 5. Effect on the LEDs

The rider's lean φ now reaches the full range of a bicycle, up to 38°. The axis of the light pattern tilts by φ, so the spheres seem to lean with the rider although they stand still.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
