# R18: Version 7, a mechanical pedal drive

*2026-12-23. Version 7.1, accepted the same day. It is based on version 6 ([R13](R13-version-6.md)) and drive option A from [R15](R15-version-7-drive.md). Reports R16 and R21 are about the [3D print models](https://github.com/orbike-me/orbike-3d-print) of versions 6 and 7.1, and R17 about the logo.*

![Version 7.1 from the front: a helmeted rider above two black spheres covered in LEDs](images/v7.1-front.webp)

## Result

In the version 7 model the pedals turn both rear wheels mechanically, even while the rider leans. A 250 W motor assists at the rear axle. The outside, the rider, the lean, the cockpit, the LEDs and the **flattened spheres** are the same as in version 6.

This is a model of shape and movement, not a design ready to build. The strength of the parts has not been checked. You can [download the Blender file](../model/README.md) and move it yourself.

![The whole drive. The hull, spheres and rider are transparent](images/v7.1-drive-xray.webp)

▶ **[Watch the version 7 film](https://youtu.be/pFDf95ce8Gw)**: a ride through the city. It is a concept film, not a test of the drive.

## Version 7.1: room for the front tyres

In version 7.0 the front wheels had too little room when steered. There were two faults, both carried over from version 6:

- When the wheel dropped, for example into a pothole, the tyre touched the lower edge of the cover. At full steering of 22° about 1.5 cm was enough.
- Above 15° of steering the tyre cut into the spring of the shock absorber, by up to 7 mm.

In version 7.1 the lower edge of both covers is 7 cm above the road instead of 5 cm. The front shock absorbers sit 1 cm closer to the middle and their springs are 14% narrower. The LEDs did not change.

![The lower edge of the front sphere before and after the change](images/v7.1-lower-edge.webp)

After the change the tyre does not touch the cover at up to 25° of steering and wheel movement from −30 to +40 mm. The smallest clearance at full steering of 22° is 6 mm to the cover and 5 mm to the spring (the spring was checked with the wheel in its normal position). Repeated tests of the drive and the covers showed no new collisions. The travel of the front suspension has not been decided, so we assumed the same as at the rear.

From outside you see 2 cm more of the tyres under the covers. The springs are hidden inside the sphere. Version 6 stays as it was.

## The path of the drive

1. **Cranks and chain.** A 36-tooth sprocket, a 52-link chain and a 14-tooth sprocket with a freewheel. The chain is on the right, in a case set into the hull.
2. **Front bevel gearbox** (32 and 20 teeth) under the hull. It hangs on a bracket joined to the crank axle and leans with the rider.
3. **Front shaft** with two universal joints. It slides in and out, so it follows the lean.
4. **Hollow rear lean joint.** The Ø30 mm tube turns only when the rider leans, and a Ø15 mm shaft spins inside it.
5. **Rear shaft** with two joints, which follows the suspension.
6. **Rear axle.** The pedals drive one gear on the axle from the front, and the motor drives the same gear from behind. Both rear wheels have one-way clutches.

Total ratio: 36/14 × 32/20 = 4.11. One turn of the cranks is 4.11 turns of the wheels.

▶ **[Watch the drive move](https://youtu.be/bw3HZExq-7s)**, a 3D animation from the model: first the pedals up close, then the whole drive with a transparent rider.

![Cranks and front gearbox](images/v7.1-crank-gearbox.webp)

![Rear lean joint with the shaft inside](images/v7.1-lean-joint.webp)

![The same joint at 35 degrees of lean](images/v7.1-lean-joint-35.webp)

![Rear axle: pedals and motor on one gear](images/v7.1-rear-axle.webp)

## What changed from version 6

| Place | Version 6 | Version 7 |
| --- | --- | --- |
| Cranks | generator | axle with a sprocket and a force sensor |
| Lean shaft | one, Ø22 mm along the whole length | two separate joints: front Ø22 mm, rear a Ø30 mm tube |
| Rear frame | one arm in the middle | two legs with the shaft between them |
| Parking lock | in front of the rear joint | behind the rear joint, with a cut-out in the keel |
| Rear sphere | full edge | a small cut-out for the shaft at the front, at the bottom; no LED was lost |
| Rear axle | gearbox with half-shafts | one axle, bevel gearbox, one-way clutches in the wheels |
| Motor controller | none | under the battery shelf |

### What turned out differently from R15

- **The small sprocket got a freewheel.** Without it the motor would turn the pedals when the rider stops pedalling.
- **The motor needs its own one-way clutch** inside. Otherwise, with an empty battery, the rider would turn the motor too. Such motors have to be chosen when buying.
- **The front gearbox sits 7 mm further forward**, so that the chain has an even number of links. The joints therefore work at up to 8.5° instead of 8.2°.
- **Leaning turns the cranks slightly**: by up to 8.5° at 35° of lean when the wheels stand still. In one direction the freewheel takes it up; in the other the rider will feel it in the pedals. A prototype has to show if that matters.

## Tests

| Test | Result |
| --- | --- |
| Collisions, 56 settings (lean 0, ±20 and ±35°, eight crank positions, at ±35° also 25° of steering) | no unintended collisions of the new parts |
| Rear suspension, axle movement from −30 to +40 mm | no collisions; at +40 mm the motor is 5 mm from the frame, so travel must be limited to about 40 mm |
| Meshing of three gear pairs over a full tooth cycle | teeth do not cut into each other |
| Shaft rotation before, inside and after the joint, also at 20° and −35° of lean | matches the wheels to 0.01° |
| Joint angle of the front shaft | 5.3° upright, 6.4° at 20°, 8.5° at 35° |
| Length change of the front shaft | 2.6 mm |
| Clearance under the pedal at 35° | 59 mm, as in version 6 |
| Lowest new part that leans (the chain case) | 123 mm above the road |
| LEDs on the spheres | unchanged, the version 6 files for the controller still fit |

On the small sprocket the chain overlaps the teeth by a fraction of a millimetre. That is a simplification of the model, not a fault of the layout.

▶ **[Watch the ride](https://youtu.be/TKVzJeD-j1M)**, a 3D animation from the model: left and right turns with the rider leaning.

![Version 7.1 from behind](images/v7.1-rear.webp)

![The rider leans 20 degrees to the right above the rear sphere, seen from behind](images/v7.1-lean-rear.webp)

## Not checked yet

- Strength: the forked frame, the joint tube, the bearings, the teeth and the gearbox bracket. In version 6 the lean shaft joined the front to the rear; in version 7 only the hull does.
- Exact catalogue sizes of the gearbox, motor and clutches. The bearings have the common sizes 6806 and 6802, but their load rating was not calculated.
- Lubrication, seals, noise, price and assembly.
- Wiring. Only the motor cable is there; the cable of the force sensor still has to find its way through the joint.
- The speed difference between the rear wheels in a turn. In the model both turn alike.
- The front suspension at work. Only the wheel positions relative to the cover and the frame were checked.

## Next: version 8 with full spheres

Two versions will be compared. Version 7 keeps the flattened spheres. Version 8 gets full ones, on a copy of version 7, so the drive, the frame and the rider stay the same. The flattening was a choice of looks made in version 4; the mechanics do not need it.

| | Version 7: flattened | Version 8: full spheres |
| --- | --- | --- |
| Diameter, front and rear | 82 and 84 cm | the same |
| Width of the spheres, front and rear | 62 and 68 cm | 82 and 84 cm |
| Width of the vehicle | about 70 cm | about 84 cm (limit for a bicycle according to [R06](R06-version-2.md): 90 cm) |
| LEDs | 1,965 and 1,959 | at most 2,048 per sphere |

What version 8 has to pass:

1. Collisions while steering, also together with leaning.
2. The cut-out in the rear sphere with the new drive and suspension movement.
3. LED positions on the new shape, new files for the controller and a new test of the rolling picture.
4. Room for the rider's feet and calves next to the wider spheres.
5. Air drag and side wind, at least as an estimate.
6. Renders of both versions from the same cameras, side by side.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
