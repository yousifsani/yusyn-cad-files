# Warehouse lift robot

![Warehouse lift robot in SOLIDWORKS](<Warehouse lift robot.png>)

A low robot that drives under a load, lifts it and carries it away.

| | |
| --- | --- |
| Overall size | 316 × 239.6 × 232 mm (length × height × width) |
| Different parts | 23 |
| Components | 67 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Warehouse lift robot.SLDASM](<Warehouse lift robot.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The deck is 312 × 232 mm. Two NEMA 17 motors drive 80 mm wheels, with a caster at each corner.
- Four lifting actuators raise the platform. They are simplified shapes.
- It has a lidar, a distance sensor at each end and a stop button.
- The casters do not swivel. Real ones need to.
- The panels, the platform and the box have no fixing screws. The box is only a sample load.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Warehouse lift robot" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Warehouse chassis](<Warehouse chassis.SLDPRT>) | 1 | 292 × 212 × 4 | 219662.91 |
| [Warehouse motor bracket](<Warehouse motor bracket.SLDPRT>) | 2 | 56 × 53 × 4 | 9649.12 |
| [Warehouse motor](<Warehouse motor.SLDPRT>) | 2 | 42.3 × 42.3 × 64 | 71002.46 |
| [Warehouse wheel](<Warehouse wheel.SLDPRT>) | 2 | 68 × 68 × 24 | 49442.42 |
| [Warehouse tyre](<Warehouse tyre.SLDPRT>) | 2 | 80 × 80 × 24 | 33476.81 |
| [Warehouse caster fork](<Warehouse caster fork.SLDPRT>) | 8 | 26 × 61 × 3 | 4383.58 |
| [Warehouse caster wheel](<Warehouse caster wheel.SLDPRT>) | 4 | 40 × 40 × 16 | 19653.8 |
| [Warehouse caster axle](<Warehouse caster axle.SLDPRT>) | 4 | 6 × 6 × 28 | 791.68 |
| [Warehouse post](<Warehouse post.SLDPRT>) | 4 | 10 × 10 × 40 | 2858.85 |
| [Warehouse battery](<Warehouse battery.SLDPRT>) | 1 | 110 × 76 × 36 | 267345.27 |
| [Warehouse deck](<Warehouse deck.SLDPRT>) | 1 | 312 × 232 × 4 | 272221.43 |
| [Warehouse end panel](<Warehouse end panel.SLDPRT>) | 2 | 208 × 86 × 4 | 67452.01 |
| [Warehouse side panel](<Warehouse side panel.SLDPRT>) | 2 | 292 × 86 × 4 | 78289.12 |
| [Warehouse distance sensor](<Warehouse distance sensor.SLDPRT>) | 2 | 44 × 20 × 12.6 | 5565.9 |
| [Warehouse bumper](<Warehouse bumper.SLDPRT>) | 2 | 200 × 16 × 8 | 25600 |
| [Warehouse lift actuator](<Warehouse lift actuator.SLDPRT>) | 4 | 32 × 32 × 72 | 43429.38 |
| [Warehouse platform](<Warehouse platform.SLDPRT>) | 1 | 236 × 180 × 6 | 254364.96 |
| [Warehouse platform pad](<Warehouse platform pad.SLDPRT>) | 4 | 24 × 24 × 3 | 1206.37 |
| [Warehouse sample box](<Warehouse sample box.SLDPRT>) | 1 | 210 × 154 × 90.6 | 2913624 |
| [Warehouse lidar](<Warehouse lidar.SLDPRT>) | 1 | 36 × 36 × 24 | 21438.23 |
| [Warehouse stop button](<Warehouse stop button.SLDPRT>) | 1 | 28 × 28 × 17 | 7577.52 |
| [Warehouse screw 10](<Warehouse screw 10.SLDPRT>) | 8 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Warehouse motor screw](<Warehouse motor screw.SLDPRT>) | 8 | 5.5 × 5.5 × 9.8 | 96.75 |
