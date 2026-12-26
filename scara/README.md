# SCARA robot

![SCARA robot in SOLIDWORKS](<SCARA robot.png>)

A pick-and-place robot with two arms that swing flat and a tool that moves up and down.

| | |
| --- | --- |
| Overall size | 354.36 × 227 × 175.39 mm (length × height × width) |
| Different parts | 20 |
| Components | 49 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [SCARA robot.SLDASM](<SCARA robot.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The shoulder is turned by a NEMA 17 motor and the elbow by a standard servo.
- The arms are 150 mm and 120 mm between joints.
- A second NEMA 17 motor turns a leadscrew inside the quill, which carries a suction cup.
- Nothing stops the quill from rotating yet. A real one needs a spline or a guide.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "SCARA robot" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Scara base plate](<Scara base plate.SLDPRT>) | 1 | 160 × 160 × 8 | 202490.22 |
| [Scara column](<Scara column.SLDPRT>) | 1 | 114 × 114 × 100 | 156083.6 |
| [Scara lid](<Scara lid.SLDPRT>) | 1 | 96 × 96 × 6 | 40597.42 |
| [Scara motor](<Scara motor.SLDPRT>) | 2 | 42.3 × 42.3 × 64 | 71002.46 |
| [Scara shoulder washer](<Scara shoulder washer.SLDPRT>) | 1 | 76 × 76 × 2 | 4492.48 |
| [Scara upper arm](<Scara upper arm.SLDPRT>) | 1 | 214 × 64 × 10 | 101682.32 |
| [Scara elbow servo](<Scara elbow servo.SLDPRT>) | 1 | 54.5 × 20 × 42 | 31664.41 |
| [Scara elbow washer](<Scara elbow washer.SLDPRT>) | 1 | 44 × 44 × 1 | 612.61 |
| [Scara forearm](<Scara forearm.SLDPRT>) | 1 | 181 × 66 × 10 | 90356.47 |
| [Scara bushing](<Scara bushing.SLDPRT>) | 1 | 36 × 36 × 14 | 4982.55 |
| [Scara head post](<Scara head post.SLDPRT>) | 4 | 8 × 8 × 44 | 1900.66 |
| [Scara motor plate](<Scara motor plate.SLDPRT>) | 1 | 66 × 66 × 6 | 23175.28 |
| [Scara coupling](<Scara coupling.SLDPRT>) | 1 | 19 × 19 × 25 | 6229.78 |
| [Scara leadscrew](<Scara leadscrew.SLDPRT>) | 1 | 8 × 8 × 70 | 3518.58 |
| [Scara quill](<Scara quill.SLDPRT>) | 1 | 20 × 20 × 90 | 25258.4 |
| [Scara tool collar](<Scara tool collar.SLDPRT>) | 1 | 34 × 34 × 8 | 4750.09 |
| [Scara suction cup](<Scara suction cup.SLDPRT>) | 1 | 34 × 34 × 20 | 7919.97 |
| [Scara screw 10](<Scara screw 10.SLDPRT>) | 20 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Scara screw 12](<Scara screw 12.SLDPRT>) | 4 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Scara screw 16](<Scara screw 16.SLDPRT>) | 4 | 5.5 × 5.5 × 17.8 | 153.3 |
