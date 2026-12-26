# Rotary pendulum

![Rotary pendulum in SOLIDWORKS](<Rotary pendulum.png>)

A rotary inverted pendulum. A motor swings an arm sideways to keep a bar balanced upright. It is a common control engineering experiment.

| | |
| --- | --- |
| Overall size | 206.8 × 354.35 × 160 mm (length × height × width) |
| Different parts | 24 |
| Components | 57 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Rotary pendulum.SLDASM](<Rotary pendulum.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The bar is 170 mm from its pivot to the middle of the weight, and is shown leaning by 8°.
- An encoder on the arm measures the bar's angle.
- The encoder's cable will twist as the arm turns. A real one needs a slip ring or a limit on the turn.
- The motor has not been sized. Work out the torque and inertia first.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Rotary pendulum" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Furuta base](<Furuta base.SLDPRT>) | 1 | 160 × 160 × 8 | 203132.58 |
| [Furuta foot](<Furuta foot.SLDPRT>) | 4 | 26 × 26 × 10 | 5112.95 |
| [Furuta post](<Furuta post.SLDPRT>) | 4 | 12 × 12 × 102 | 10814.93 |
| [Furuta top plate](<Furuta top plate.SLDPRT>) | 1 | 120 × 120 × 6 | 82826.38 |
| [Furuta motor](<Furuta motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Furuta turn ring](<Furuta turn ring.SLDPRT>) | 1 | 74 × 74 × 4 | 7351.33 |
| [Furuta turntable](<Furuta turntable.SLDPRT>) | 1 | 84 × 84 × 12 | 23426.87 |
| [Furuta arm](<Furuta arm.SLDPRT>) | 1 | 172 × 30 × 8 | 32415.78 |
| [Furuta counterweight](<Furuta counterweight.SLDPRT>) | 1 | 24 × 24 × 26 | 11251.61 |
| [Furuta encoder plate](<Furuta encoder plate.SLDPRT>) | 1 | 46 × 55 × 6 | 13333.56 |
| [Furuta encoder](<Furuta encoder.SLDPRT>) | 1 | 38 × 38 × 68 | 37182.32 |
| [Furuta pendulum hub](<Furuta pendulum hub.SLDPRT>) | 1 | 26 × 26 × 9 | 4523.91 |
| [Furuta pendulum bar](<Furuta pendulum bar.SLDPRT>) | 1 | 199 × 40 × 5 | 16418.78 |
| [Furuta pendulum collar](<Furuta pendulum collar.SLDPRT>) | 1 | 18 × 18 × 3 | 678.58 |
| [Furuta pendulum weight](<Furuta pendulum weight.SLDPRT>) | 2 | 40 × 40 × 8 | 9940.01 |
| [Furuta board post](<Furuta board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Furuta controller board](<Furuta controller board.SLDPRT>) | 1 | 60 × 48 × 7.6 | 5570.76 |
| [Furuta screw 14](<Furuta screw 14.SLDPRT>) | 12 | 5.5 × 5.5 × 15.8 | 139.16 |
| [Furuta motor screw](<Furuta motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Furuta arm screw](<Furuta arm screw.SLDPRT>) | 4 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Furuta encoder screw](<Furuta encoder screw.SLDPRT>) | 3 | 5.5 × 5.5 × 12.8 | 117.96 |
| [Furuta weight screw](<Furuta weight screw.SLDPRT>) | 2 | 5.5 × 5.5 × 17.8 | 153.3 |
| [Furuta board screw](<Furuta board screw.SLDPRT>) | 4 | 5.5 × 5.5 × 6.8 | 75.54 |
| [Furuta counterweight screw](<Furuta counterweight screw.SLDPRT>) | 1 | 8.5 × 8.5 × 31 | 715.9 |
