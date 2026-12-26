# Six-leg motion platform

![Six-leg motion platform in SOLIDWORKS](<Six-leg motion platform.png>)

A motion platform on six linear actuators, the layout used in flight simulators.

| | |
| --- | --- |
| Overall size | 250 × 189.8 × 250 mm (length × height × width) |
| Different parts | 15 |
| Components | 85 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Six-leg motion platform.SLDASM](<Six-leg motion platform.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The base is 250 mm across and the platform is 180 mm across.
- Each leg has a small motor beside its actuator.
- The leg ends are simple forks and pins. A real platform needs universal or ball joints.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Six-leg motion platform" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Hexapod base](<Hexapod base.SLDPRT>) | 1 | 250 × 250 × 8 | 388771.86 |
| [Hexapod top plate](<Hexapod top plate.SLDPRT>) | 1 | 180 × 180 × 6 | 138034.78 |
| [Hexapod base ear](<Hexapod base ear.SLDPRT>) | 12 | 14 × 27 × 3 | 916.01 |
| [Hexapod top ear](<Hexapod top ear.SLDPRT>) | 12 | 14 × 25 × 3 | 856.01 |
| [Hexapod pin](<Hexapod pin.SLDPRT>) | 12 | 5 × 5 × 18 | 353.43 |
| [Hexapod lower eye](<Hexapod lower eye.SLDPRT>) | 6 | 24 × 28 × 8 | 2535.33 |
| [Hexapod actuator body](<Hexapod actuator body.SLDPRT>) | 6 | 16 × 16 × 78 | 15682.83 |
| [Hexapod actuator motor](<Hexapod actuator motor.SLDPRT>) | 6 | 12 × 12 × 49 | 5287.3 |
| [Hexapod actuator rod](<Hexapod actuator rod.SLDPRT>) | 6 | 8 × 8 × 44.24 | 2223.56 |
| [Hexapod upper eye](<Hexapod upper eye.SLDPRT>) | 6 | 24 × 12 × 8 | 2023.33 |
| [Hexapod board post](<Hexapod board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Hexapod controller board](<Hexapod controller board.SLDPRT>) | 1 | 70 × 54 × 1.6 | 6002.76 |
| [Hexapod driver chip](<Hexapod driver chip.SLDPRT>) | 4 | 14 × 10 × 4 | 455 |
| [Hexapod screw 6](<Hexapod screw 6.SLDPRT>) | 4 | 5.5 × 5.5 × 7.8 | 82.61 |
| [Hexapod screw 10](<Hexapod screw 10.SLDPRT>) | 4 | 5.5 × 5.5 × 11.8 | 110.89 |
