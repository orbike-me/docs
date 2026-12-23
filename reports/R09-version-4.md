# R09: Version 4, a sporty model from scratch

*2026-12-22. The seat support on a shaft and a cam, introduced here, is still the current design. The riding position changed again in [R13](R13-version-6.md).*

![Version 4 from the side: a helmeted rider leaning low over two black spheres](images/v4-side.webp)

## What changed since version 3

| | v3 | v4 |
| --- | --- | --- |
| Seat height | 1.02 m | 0.72 m |
| Grip height | 1.10 m | 0.905 m, above the front cover |
| Seat support | curved rails and rollers | a shaft in bearings on the lower frame and two cams |
| LEDs | looked as if they were inside the cover | lenses stand about 4 mm above the black surface |
| Width | 0.88 m | 0.77 m |

The rider's torso is 23° from horizontal. The vehicle is 2.49 m long and 1.30 m high with the rider. Wheelbase 1.66 m, track 0.24 m, wheel diameter 356 mm. At this seat height the rider can reach the ground with their feet.

## The seat support

The question was: can the support sit on the lower frame while the seat turns and rises as if its pivot were on the road? Yes, and ordinary parts are enough.

![The seat support to scale at 0, 20 and 35 degrees](images/v4-support.webp)

1. **Shaft.** A shaft lies in four bearings on the lower frame, 14 cm above the road. The seat, cranks and handlebar form one cradle that turns on it from side to side.
2. **Guides.** The cradle stands on the shaft on two pairs of short guides and can slide out by 25 mm.
3. **Cams.** Two fixed plates with a calculated shape are bolted to the frame. A roller on the cradle runs along the plate, which lifts it: 1.8 mm at 10°, 7.1 mm at 20°, 15.8 mm at 30° and 21.4 mm at 35°. A second plate above the roller stops the cradle from jumping.
4. **Lock.** A small disc on the shaft and a clamp on the frame hold the cradle when parked and at very low speed. At 5° of lean this takes about 64 Nm.

Thanks to the cam, the rider's centre of mass always stays the same distance from a point on the road between the wheels. The same is true on a bicycle, so the rider keeps the balance and not the electronics.

### Wheel loads in a turn (inner / outer, newtons)

| Sideways acceleration | Fixed seat | Hinge only | Hinge and cam |
| ---: | ---: | ---: | ---: |
| 0.1 g | 319 / 1035 | 572 / 781 | 624 / 730 |
| 0.3 g | −398 / 1752 (tips over) | 363 / 990 | 518 / 836 |
| 0.6 g | −1473 / 2827 (tips over) | 50 / 1304 | 359 / 995 |

The inner wheel lifts at 0.19 g with a fixed seat and at 0.65 g with a hinge only. With the cam, the range ends earlier at the 35° stop (0.56 g). So the hinge alone already prevents tipping. The cam evens out the loads and makes the vehicle behave like a bicycle.

Assumptions: rider 78 kg, cradle 12 kg, chassis 48 kg. The vehicle masses are estimates, because there is no prototype.

## Other mechanics

- Steering: cables from the handlebar to the knuckles, wheels up to 22°, handlebar up to 13°. The inner wheel turns more (22.45° and 21.77°). Turn radius about 4.1 m.
- 6° of caster, so the wheels return to straight ahead by themselves.
- The pedals drive a generator and an electric motor drives the rear axle, as in versions 2 and 3.
- The covers, mudguards and chassis stay level. Only the body with the seat, cranks and handlebar leans.

## LEDs

There are 1,701 LEDs on the front cover and 1,762 on the rear one, evenly 30 mm apart, with two modes:

- **Tyre on a glowing rim:** three light trails on the tread, a rim ring and three curved spokes.
- **Rolling sphere:** a chequered pattern and a glowing equator.

The pattern turns with the distance travelled, and its axis follows the steering and the rider's lean. Under braking the rear cover glows red.

| Test | Result |
| --- | --- |
| Speed of the pattern at the contact point against the speed of the vehicle | 0.15% difference |
| Rolling axis at up to 22° of steering and 35° of lean | matches |
| Rotation measured on side renders, every 15° | error up to 4.2° in front and 6.8° behind, less than two LEDs along the circumference |

## Tests of the model

- 75 positions: lean up to 35° both ways, steering up to 22°, a full turn of the cranks, suspension compressed by 30 mm. **0 collisions**, including the rider. The trousers press into the body by 8.6 mm, which loose fabric can take.
- Lowest clearance of moving parts: 60 mm (the shoe on the lower pedal at 35°).
- The animated ride covers 54 m in 10 s at up to 22 km/h with 27.5° of lean (0.43 g). Lean, steering, wheels, pedals and light all follow from the same route.

![Version 4 with the rider leaning 33 degrees, wheels flat on the ground](images/v4-lean.webp)

## Not checked yet

- The strength of the frame, the shaft and the cams.
- How the suspension works on bumps while leaning.
- Real masses. The shape of the cam depends on them, so weigh the parts before cutting it.
- The choice of specific tyres and motor.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
