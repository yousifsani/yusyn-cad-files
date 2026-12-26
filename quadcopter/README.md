# Quadcopter

![Quadcopter in SOLIDWORKS](<Quadcopter.png>)

A quadcopter with four brushless motors, a flight controller, a camera and GPS.

| | |
| --- | --- |
| Overall size | 383.25 × 139 × 383.25 mm (length × height × width) |
| Different parts | 19 |
| Components | 80 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Quadcopter.SLDASM](<Quadcopter.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The motors are 340 mm apart across the diagonal, and the propellers are 198 mm long.
- The propeller blades are flat. Real ones are twisted, so buy propellers instead of making these.
- The battery strap and wiring are not modelled. Balance and thrust have not been calculated.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Quadcopter" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Drone lower plate](<Drone lower plate.SLDPRT>) | 1 | 110 × 110 × 2 | 21233.82 |
| [Drone upper plate](<Drone upper plate.SLDPRT>) | 1 | 110 × 110 × 2 | 21318.62 |
| [Drone post](<Drone post.SLDPRT>) | 4 | 6 × 6 × 30 | 636.17 |
| [Drone arm](<Drone arm.SLDPRT>) | 4 | 155 × 34 × 5 | 12697.34 |
| [Drone motor](<Drone motor.SLDPRT>) | 4 | 28.5 × 28.5 × 32 | 12174.26 |
| [Drone propeller](<Drone propeller.SLDPRT>) | 4 | 198 × 22 × 6 | 8105.81 |
| [Drone propeller nut](<Drone propeller nut.SLDPRT>) | 4 | 9 × 9 × 5 | 219.91 |
| [Drone speed controller](<Drone speed controller.SLDPRT>) | 4 | 30 × 14 × 5.5 | 1980 |
| [Drone landing leg](<Drone landing leg.SLDPRT>) | 2 | 150 × 62 × 3 | 5915.56 |
| [Drone board post](<Drone board post.SLDPRT>) | 4 | 5 × 5 × 8 | 100.53 |
| [Drone flight controller](<Drone flight controller.SLDPRT>) | 1 | 36 × 36 × 3.2 | 2188.36 |
| [Drone battery](<Drone battery.SLDPRT>) | 1 | 80 × 40 × 24 | 76470.37 |
| [Drone camera](<Drone camera.SLDPRT>) | 1 | 18 × 26 × 22 | 10182.9 |
| [Drone camera lens](<Drone camera lens.SLDPRT>) | 1 | 14 × 14 × 8 | 1074.42 |
| [Drone GPS mast](<Drone GPS mast.SLDPRT>) | 1 | 6 × 6 × 38 | 1074.42 |
| [Drone GPS](<Drone GPS.SLDPRT>) | 1 | 34 × 34 × 9 | 8171.28 |
| [Drone screw 6](<Drone screw 6.SLDPRT>) | 14 | 5.5 × 5.5 × 7.8 | 82.61 |
| [Drone board screw](<Drone board screw.SLDPRT>) | 4 | 5.5 × 5.5 × 6.8 | 75.54 |
| [Drone screw 8](<Drone screw 8.SLDPRT>) | 24 | 5.5 × 5.5 × 9.8 | 96.75 |
