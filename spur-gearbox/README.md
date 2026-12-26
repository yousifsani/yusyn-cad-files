# Two-stage gearbox

![Two-stage gearbox in SOLIDWORKS](<Two-stage gearbox.png>)

A two-stage spur gearbox on a NEMA 17 motor, with a 6.25:1 reduction.

| | |
| --- | --- |
| Overall size | 250 × 142 × 146 mm (length × height × width) |
| Different parts | 21 |
| Components | 44 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Two-stage gearbox.SLDASM](<Two-stage gearbox.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- Each stage has a 16-tooth pinion and a 40-tooth wheel, module 2 with a 20° pressure angle and 0.2 mm backlash.
- The shafts are 56 mm apart and run in 608 bearings.
- The gears have no keys or grub screws, so add a way to lock them to the shafts.
- The gear outlines are fixed in the sketch instead of dimensioned. To change the teeth, redraw the outline.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Two-stage gearbox" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Gearbox base](<Gearbox base.SLDPRT>) | 1 | 250 × 110 × 8 | 210127.1 |
| [Gearbox foot](<Gearbox foot.SLDPRT>) | 4 | 26 × 26 × 12 | 6160.67 |
| [Gearbox back wall](<Gearbox back wall.SLDPRT>) | 1 | 198 × 130 × 7 | 164561.42 |
| [Gearbox front wall](<Gearbox front wall.SLDPRT>) | 1 | 198 × 130 × 7 | 146970.28 |
| [Gearbox tie](<Gearbox tie.SLDPRT>) | 4 | 10 × 10 × 60 | 4288.27 |
| [Gearbox motor](<Gearbox motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Gearbox first pinion](<Gearbox first pinion.SLDPRT>) | 1 | 35.98 × 35.98 × 12 | 8860.75 |
| [Gearbox wheel](<Gearbox wheel.SLDPRT>) | 2 | 83.99 × 83.99 × 10 | 38193.37 |
| [Gearbox second pinion](<Gearbox second pinion.SLDPRT>) | 1 | 35.98 × 35.98 × 14 | 9908.75 |
| [Gearbox middle shaft](<Gearbox middle shaft.SLDPRT>) | 1 | 8 × 8 × 74 | 3719.65 |
| [Gearbox output shaft](<Gearbox output shaft.SLDPRT>) | 1 | 8 × 8 × 106 | 5328.14 |
| [Gearbox bearing](<Gearbox bearing.SLDPRT>) | 4 | 22 × 22 × 7 | 2215.65 |
| [Gearbox spacer 5](<Gearbox spacer 5.SLDPRT>) | 1 | 12 × 12 × 5 | 314.16 |
| [Gearbox spacer 23](<Gearbox spacer 23.SLDPRT>) | 1 | 12 × 12 × 23 | 1445.13 |
| [Gearbox spacer 8](<Gearbox spacer 8.SLDPRT>) | 1 | 12 × 12 × 8 | 502.65 |
| [Gearbox spacer 40](<Gearbox spacer 40.SLDPRT>) | 1 | 12 × 12 × 40 | 2513.27 |
| [Gearbox spacer 10](<Gearbox spacer 10.SLDPRT>) | 1 | 12 × 12 × 10 | 628.32 |
| [Gearbox output flange](<Gearbox output flange.SLDPRT>) | 1 | 42 × 42 × 20 | 10537.48 |
| [Gearbox screw 12](<Gearbox screw 12.SLDPRT>) | 8 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Gearbox motor screw](<Gearbox motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 12.8 | 117.96 |
| [Gearbox base screw](<Gearbox base screw.SLDPRT>) | 4 | 5.5 × 5.5 × 15.8 | 139.16 |
