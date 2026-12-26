# Cycloidal drive

![Cycloidal drive in SOLIDWORKS](<Cycloidal drive.png>)

A compact cycloidal drive with an 11:1 reduction. Two discs roll inside a ring of twelve pins.

| | |
| --- | --- |
| Overall size | 144 × 124.8 × 124 mm (length × height × width) |
| Different parts | 18 |
| Components | 60 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Cycloidal drive.SLDASM](<Cycloidal drive.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The discs sit on opposite sides of a 1.5 mm eccentric, so they balance each other.
- The disc outline has 0.12 mm clearance to the pins. Adjust it to suit how accurately you can make the parts.
- The disc outline is made of 360 short straight lines and is fixed in the sketch instead of dimensioned.
- The output shaft runs in one bearing. A drive under load needs two.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Cycloidal drive" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Cycloid base](<Cycloid base.SLDPRT>) | 1 | 124 × 124 × 8 | 120341.06 |
| [Cycloid post](<Cycloid post.SLDPRT>) | 4 | 12 × 12 × 50 | 5301.44 |
| [Cycloid motor](<Cycloid motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Cycloid motor plate](<Cycloid motor plate.SLDPRT>) | 1 | 124 × 124 × 6 | 84328.91 |
| [Cycloid housing](<Cycloid housing.SLDPRT>) | 1 | 124 × 124 × 27 | 229215.4 |
| [Cycloid ring pin](<Cycloid ring pin.SLDPRT>) | 12 | 8 × 8 × 41 | 2060.88 |
| [Cycloid disc](<Cycloid disc.SLDPRT>) | 2 | 73.61 × 74.18 × 7 | 21734.22 |
| [Cycloid eccentric](<Cycloid eccentric.SLDPRT>) | 1 | 15 × 12 × 15 | 1401.96 |
| [Cycloid disc bearing](<Cycloid disc bearing.SLDPRT>) | 2 | 22 × 22 × 7 | 1869.25 |
| [Cycloid drive pin](<Cycloid drive pin.SLDPRT>) | 6 | 8 × 8 × 24 | 1206.37 |
| [Cycloid output plate](<Cycloid output plate.SLDPRT>) | 1 | 62 × 62 × 40.5 | 19498.29 |
| [Cycloid cover](<Cycloid cover.SLDPRT>) | 1 | 124 × 124 × 8 | 98150.57 |
| [Cycloid output bearing](<Cycloid output bearing.SLDPRT>) | 1 | 22 × 22 × 7 | 2215.65 |
| [Cycloid output arm](<Cycloid output arm.SLDPRT>) | 1 | 94 × 24 × 13 | 16282.33 |
| [Cycloid arm spacer](<Cycloid arm spacer.SLDPRT>) | 1 | 12 × 12 × 10 | 628.32 |
| [Cycloid motor screw](<Cycloid motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Cycloid screw 16](<Cycloid screw 16.SLDPRT>) | 10 | 5.5 × 5.5 × 17.8 | 153.3 |
| [Cycloid screw 12](<Cycloid screw 12.SLDPRT>) | 10 | 5.5 × 5.5 × 13.8 | 125.02 |
