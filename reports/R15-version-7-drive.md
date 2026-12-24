# R15: Version 7, how the pedals drive the wheels

*2026-12-23. This report compares two drives and picks one. Option A was chosen the same day and then built into the model; [R18](R18-version-7.md) describes the result and what changed on the way. Reports R11 and R14 are about the electronics.*

## Conclusion

The pedals can turn the rear wheels mechanically, even while the rider leans. The recommended drive is a shaft that passes through the middle of the rear lean joint. The assist motor stays at the rear axle, on the part that does not lean.

The accepted lean mechanism, the cams, the riding position and the cranks stay the same. Only the rear joint, the rear arm of the frame and the opening in the rear sphere change.

The drive drawn in version 6, where the cranks turn a generator and a motor turns the wheels, is simpler to build and is a good plan B. The rear axle with its motor can be almost the same in both, so building can start there.

## How it works

![Side and top view of the proposed drive on the version 6 geometry](images/v7-drive-layout.webp)

1. The cranks pull a chain that leans with the rider. The sprockets have 36 and 14 teeth.
2. The chain drives a small bevel gearbox under the hull. It turns the rotation lengthwise and speeds it up 1.6 times.
3. A shaft with two universal joints connects the gearbox to the rear lean joint.
4. A short shaft passes through the middle of that joint, exactly on the lean axis. It stays 14 cm above the road.
5. A second shaft with joints runs to the rear axle and follows the suspension.
6. A 1:1 bevel gearbox turns the rear axle. Each rear wheel has a one-way clutch, like the freewheel of a bicycle.

### Why leaning does not get in the way

![Shaft position at 0, 20 and 35 degrees of lean, and a section of the hollow rear joint](images/v7-lean-section.webp)

The rider's end of the shaft circles around the lean axis, and the cam lifts it as well. Calculated on the version 6 model:

| Lean | Seat lift | Working angle of the joints | Shaft length |
| --- | --- | --- | --- |
| 0° | 0 mm | 5.1° | 396.5 mm |
| 20° | 7.2 mm | 6.1° | 397.2 mm |
| 35° | 21.8 mm | 8.2° | 399.1 mm |

So the shaft has to grow by less than 3 mm. Its two ends stay parallel, so the two joints cancel each other's unevenness and the wheels turn smoothly at any lean. A joint catalogue gives its loads without correction for angles [up to 10°](https://www.elesa-ganter.com/siteassets/technical/universal_joints_EN.pdf).

### Two wheels in a turn

At a radius of 4.1 m the two rear wheels differ in speed by 6%, and at 15 m by 1.6%. One-way clutches are the simplest answer: the faster outer wheel rolls freely and the inner one drives. In a straight line both pull. If one wheel stands on something slippery, the other still pulls, which an ordinary differential does not give you.

The price is no engine braking and no energy recovery. The disc brakes work as before.

## The two options compared

![Block diagram of the two drives](images/v7-drive-options.webp)

| | A. Shaft and motor (chosen) | B. Generator and motor (version 6) |
| --- | --- | --- |
| Riding with an empty battery | Yes, on the pedals alone | In practice no |
| Pedal power that reaches the wheels | 82–89% (our estimate) | 58–75% according to independent sources; a manufacturer says only about 5% more loss than a chain |
| Power at the wheels | Pedals and the 250 W motor add up | Everything goes through the motor, so at most 250 W continuous |
| Climbing 6%, rider at 100 W | about 11 km/h | about 8 km/h |
| Depends on electronics | Only the assist | The whole drive |
| Passing the lean joint | Shaft in a hollow joint | Cable |
| Difficulty of building | Higher: two gearboxes, four universal joints | Lower |
| Gears | One ratio, others at extra cost | Any, set in software |
| Ready-made parts | Separate mechanical parts | Complete systems exist, such as Schaeffler Free Drive and Pendix |

Sources for option B: [CyclingAbout](https://www.cyclingabout.com/are-chainless-digital-drive-bicycles-the-future-of-cycling/) estimates losses of about 20% in the generator, 20% in the motor and 10% in the gearbox, and close to 75% on a flat route for a system with energy recovery. The manufacturer's 5% is quoted by [Electrek](https://electrek.co/2021/08/31/radical-new-electric-bike-drive-systems-requires-no-chains-or-belts-entirely-ride-by-wire/). The Pendix system is described by [ebike24](https://www.ebike24.com/blog/ebike-motor-pendix-edrive-in).

### Rejected

- **A chain that twists along the lean axis.** A sprocket on the lean axis needs about 35 mm of space above and below. The keel starts 22 mm below it and the cams are just above, so the accepted mechanism would have to be rebuilt.
- **A chain straight from the cranks to the rear axle.** At 35° the crank axis moves about 9 cm sideways, so the chain would fall off.
- **Driving one wheel only.** It works and hardly pulls to the side, but only one wheel has grip, which is not enough in the wet.
- **Motors in both hubs.** Possible, but they do not carry the pedal power to the wheels.

## Calculations

| Speed | Cranks | Shaft |
| --- | --- | --- |
| 10 km/h | 36 rpm | 149 rpm |
| 15 km/h | 54 rpm | 224 rpm |
| 20 km/h | 72 rpm | 298 rpm |
| 25 km/h | 91 rpm | 373 rpm |

The total ratio is 4.11: one turn of the cranks gives 4.11 turns of the wheels. The version 6 animations already use almost the same number. It means a slow, heavy start, so the assist is needed when setting off.

### Effect on the rider's balance

The turning shaft tries to tip the rider sideways. It is the only effect a bicycle does not have, so we calculated it:

| Situation | Torque at the cranks | Torque in the shaft | Same as leaning by |
| --- | --- | --- | --- |
| Easy riding, 100 W | 13 Nm | 3 Nm | 0.2° |
| Firm push, 400 N | 40 Nm | 10 Nm | 0.7° |
| Very hard start, 1000 N | 100 Nm | 24 Nm | 1.7° |

The rider should correct this without thinking, as on a bicycle. A prototype has to confirm it, above all when setting off. The rider still keeps the balance, and the motor adds nothing here because it sits on the part that does not lean.

### Strength and space

- Shaft Ø15 mm at 24 Nm: about 37 MPa, a large margin for ordinary steel.
- Gearbox at the cranks: about 1.9 kN on the teeth in the worst case. It needs hardened gears.
- A 250 W motor at 10 km/h gives about 16 Nm at the axle, or about 90 N of thrust.
- Collisions were checked on the version 6 model in 16 settings (lean 0°, 20° and ±35°, four crank positions), with plain cylinders and boxes in place of the new parts. The front shaft has at least 22 mm of clearance to everything.
- The pedals and their ground clearance do not change (58 mm at 35°). The lowest new part is the shaft, 126 mm above the road.

## What has to be rebuilt from version 6

1. Split the lean shaft into two separate joints. The front one stays; the rear one becomes a Ø30 mm tube with larger bearings.
2. Fork the rear arm of the frame, because today it stands exactly in the way of the shaft.
3. Enlarge the opening in the rear sphere for the shaft, including suspension movement.
4. Cut an opening in the bottom of the hull for the sprocket and chain, and add a guard against trouser legs.
5. Move the parking-lock disc behind the rear joint and cut the keel away under it.
6. Replace the generator in the cranks with an axle, a sprocket and a force sensor.
7. Put one-way clutches in the rear wheels instead of the differential.

## Assist and electronics

- The 250 W motor and the 48 V battery stay where they are in version 6: at the rear axle and above it.
- The force sensor in the cranks is wired straight to the motor controller. The motor helps only while the rider pedals and switches off at 25 km/h.
- The LED controller and the app can only give or withdraw permission for the assist. They do not control the drive, and riding on the pedals does not depend on them at all.
- The connections are described in [orbike-electronics](https://github.com/orbike-me/orbike-electronics).

**Rules.** Option A fits the definition of a bicycle: the pedals drive the wheels, and a motor of up to 250 W and 48 V only assists up to 25 km/h ([summary of the Polish rules for 2026](https://portal.bikeworld.pl/artykul/porady/abc_rowerzysty/18202/aktualne_przepisy_rowerowe)). Option B also looks better than [R06](R06-version-2.md) described it: according to [VISION mobility](https://vision-mobility.de/en/news/chain-free-drives-podbike-welcomes-eu-recognition-as-pedelec-134966.html), the EU has treated chain-free drives as electric bicycles since 2022. We have not checked the text of the regulation itself.

## Gears: later

We would start with one ratio. An ordinary hub gear does not fit in the hull: it is [132–135 mm](https://www.sheldonbrown.com/nexus8.shtml) wide, and the hull at the cranks is only about 120 mm. A realistic option is a gearbox at the crank axle, for example [Pinion C1.6](https://pinion.eu/en/c-line/) (6 gears, 295% range, about 1.8 kg). The 100 mm cranks and the hull would have to be adapted to it.

## Facts and assumptions

| Facts | Source |
| --- | --- |
| Wheels Ø356 mm, track 0.24 m, wheelbase 1.66 m | [R09](R09-version-4.md) and the version 6 model |
| Lean axis 14 cm above the road, lift up to 21.8 mm | [R13](R13-version-6.md) and the version 6 model |
| Crank axis 27.5 cm above the road, cranks 10 cm, rear axle 17.8 cm | measured in the version 6 model |
| Generator in the cranks, motor and battery at the rear axle | version 6 model |

| Assumptions | If they are wrong |
| --- | --- |
| Masses: rider 78 kg, cradle 12 kg, chassis 48 kg | climbing speeds and the effect on balance change |
| Shaft efficiency 85% | a different power loss; it has to be measured on a test rig |
| Rolling resistance 0.015 and air drag CdA 0.6 m² | quad-style tyres may roll harder, and riding without a battery would be slower |
| Largest pedal force 1000 N | stronger parts for a larger force |
| Sizes of the gearbox, tube and bearings | preliminary, to be chosen from catalogues |

With these assumptions, a rider at 100 W without a battery does about 12 km/h on the flat and about 5 km/h up a 3% slope.

## Suggested order of work

1. A small 3D-printed model that shows the principle: a shaft through a hollow rear joint. It is now in [orbike-3d-print](https://github.com/orbike-me/orbike-3d-print), where the version 7.1 model follows this drive.
2. A test rig: only the joint with the shaft, leaned to 35° under load. Measure the losses and the tipping torque.
3. The rear axle with motor, clutches and battery. It is useful for both options.
4. The whole drive in the version 7 model ([done](R18-version-7.md)), then in a prototype.

## Not checked yet

- The strength of the frame after forking the rear arm and splitting the lean shaft.
- Gearbox noise, lubrication and protection from water.
- Cost and availability of parts.
- How it feels to the rider when setting off.
- We did not find another pedal vehicle with a shaft through its lean axis like this. That does not mean there is none; if you know one, please tell us.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
