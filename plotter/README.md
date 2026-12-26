# XY plotter

![XY plotter in SOLIDWORKS](<XY plotter.png>)

A pen plotter with belts on both axes and a servo that lifts the pen.

| | |
| --- | --- |
| Overall size | 540 × 154 × 480 mm (length × height × width) |
| Different parts | 28 |
| Components | 114 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [XY plotter.SLDASM](<XY plotter.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The frame is made of 20 × 20 mm slotted aluminium profile, with a 396 × 292 mm bed.
- Two NEMA 17 motors drive the belts. The belts are plain, without teeth.
- One belt drives one side of the gantry only.
- The beam ends butt together. The end screws are not modelled.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "XY plotter" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Plotter side beam](<Plotter side beam.SLDPRT>) | 2 | 20 × 20 × 400 | 97586.02 |
| [Plotter cross beam](<Plotter cross beam.SLDPRT>) | 2 | 20 × 20 × 300 | 73189.51 |
| [Plotter leg](<Plotter leg.SLDPRT>) | 4 | 20 × 20 × 50 | 12198.25 |
| [Plotter corner plate](<Plotter corner plate.SLDPRT>) | 4 | 40 × 48 × 4 | 7424.53 |
| [Plotter bed](<Plotter bed.SLDPRT>) | 1 | 396 × 292 × 4 | 462414.91 |
| [Plotter side rail](<Plotter side rail.SLDPRT>) | 2 | 350 × 12 × 8 | 32688.15 |
| [Plotter block](<Plotter block.SLDPRT>) | 3 | 45 × 27 × 10 | 9135.3 |
| [Plotter gantry plate](<Plotter gantry plate.SLDPRT>) | 2 | 60 × 64 × 6 | 22699.2 |
| [Plotter gantry beam](<Plotter gantry beam.SLDPRT>) | 1 | 20 × 20 × 380 | 92706.72 |
| [Plotter gantry rail](<Plotter gantry rail.SLDPRT>) | 1 | 340 × 12 × 8 | 31728.15 |
| [Plotter X plate](<Plotter X plate.SLDPRT>) | 2 | 90 × 56 × 4 | 18186.18 |
| [Plotter Y plate](<Plotter Y plate.SLDPRT>) | 2 | 80 × 62 × 4 | 17866.18 |
| [Plotter motor](<Plotter motor.SLDPRT>) | 2 | 42.3 × 42.3 × 64 | 71002.46 |
| [Plotter idler axle](<Plotter idler axle.SLDPRT>) | 2 | 23 × 23 × 20 | 1976.06 |
| [Plotter pulley](<Plotter pulley.SLDPRT>) | 4 | 16 × 16 × 8 | 923.64 |
| [Plotter X belt](<Plotter X belt.SLDPRT>) | 1 | 465 × 15 × 6 | 8481.7 |
| [Plotter Y belt](<Plotter Y belt.SLDPRT>) | 1 | 415 × 15 × 6 | 7581.7 |
| [Plotter carriage plate](<Plotter carriage plate.SLDPRT>) | 1 | 96 × 55 × 4 | 18321.51 |
| [Plotter belt clamp](<Plotter belt clamp.SLDPRT>) | 1 | 31 × 25 × 3 | 2325 |
| [Plotter pen clamp](<Plotter pen clamp.SLDPRT>) | 2 | 24 × 18 × 8 | 2695.79 |
| [Plotter pen](<Plotter pen.SLDPRT>) | 1 | 11 × 11 × 76 | 6854.96 |
| [Plotter pen collar](<Plotter pen collar.SLDPRT>) | 1 | 28 × 28 × 4 | 2082.88 |
| [Plotter lift servo](<Plotter lift servo.SLDPRT>) | 1 | 32.2 × 12.2 × 28 | 6650.29 |
| [Plotter lift cam](<Plotter lift cam.SLDPRT>) | 1 | 18 × 18 × 4 | 951.4 |
| [Plotter screw 9](<Plotter screw 9.SLDPRT>) | 28 | 5.5 × 5.5 × 10.8 | 103.82 |
| [Plotter screw 10](<Plotter screw 10.SLDPRT>) | 10 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Plotter screw 8](<Plotter screw 8.SLDPRT>) | 30 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Plotter servo screw](<Plotter servo screw.SLDPRT>) | 2 | 3.8 × 3.8 × 7.4 | 33.05 |
