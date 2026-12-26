# Self-balancing robot

![Self-balancing robot in SOLIDWORKS](<Self-balancing robot.png>)

A robot that stands on two wheels and has to keep its balance by driving them.

| | |
| --- | --- |
| Overall size | 85.6 × 226 × 160 mm (length × height × width) |
| Different parts | 20 |
| Components | 57 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Self-balancing robot.SLDASM](<Self-balancing robot.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The wheels are 80 mm in diameter, each driven directly by a NEMA 17 motor.
- A motion sensor sits on the top shelf and a distance sensor looks ahead.
- The motion sensor, the handle and the wheels are placed without their fixing screws.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Self-balancing robot" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Balancer lower shelf](<Balancer lower shelf.SLDPRT>) | 1 | 80 × 114 × 4 | 35266.06 |
| [Balancer middle shelf](<Balancer middle shelf.SLDPRT>) | 1 | 80 × 114 × 4 | 35667.16 |
| [Balancer top shelf](<Balancer top shelf.SLDPRT>) | 1 | 80 × 114 × 4 | 35091.16 |
| [Balancer post](<Balancer post.SLDPRT>) | 8 | 8 × 8 × 60 | 2591.81 |
| [Balancer stud](<Balancer stud.SLDPRT>) | 4 | 3 × 3 × 24 | 169.65 |
| [Balancer motor bracket](<Balancer motor bracket.SLDPRT>) | 2 | 52 × 51 × 4 | 8385.12 |
| [Balancer motor](<Balancer motor.SLDPRT>) | 2 | 42.3 × 42.3 × 64 | 71002.46 |
| [Balancer wheel](<Balancer wheel.SLDPRT>) | 2 | 70 × 70 × 22 | 32515.48 |
| [Balancer tyre](<Balancer tyre.SLDPRT>) | 2 | 80 × 80 × 22 | 25446.9 |
| [Balancer battery](<Balancer battery.SLDPRT>) | 1 | 40 × 72 × 26 | 74522.9 |
| [Balancer board post](<Balancer board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Balancer controller board](<Balancer controller board.SLDPRT>) | 1 | 50 × 60 × 7.6 | 5762.76 |
| [Balancer sensor bracket](<Balancer sensor bracket.SLDPRT>) | 1 | 52 × 34 × 3 | 4968 |
| [Balancer distance sensor](<Balancer distance sensor.SLDPRT>) | 1 | 44 × 20 × 12.6 | 5565.9 |
| [Balancer handle](<Balancer handle.SLDPRT>) | 1 | 72 × 36 × 16 | 14592 |
| [Balancer motion sensor](<Balancer motion sensor.SLDPRT>) | 1 | 16 × 20 × 2.8 | 531.2 |
| [Balancer screw 10](<Balancer screw 10.SLDPRT>) | 8 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Balancer motor screw](<Balancer motor screw.SLDPRT>) | 8 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Balancer board screw](<Balancer board screw.SLDPRT>) | 4 | 5.5 × 5.5 × 7.8 | 82.61 |
| [Balancer short screw](<Balancer short screw.SLDPRT>) | 4 | 5.5 × 5.5 × 8.8 | 89.68 |
