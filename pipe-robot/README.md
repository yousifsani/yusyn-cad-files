# Pipe inspection robot

![Pipe inspection robot in SOLIDWORKS](<Pipe inspection robot.png>)

A robot that drives through a pipe to inspect it, held in the middle by three sprung legs.

| | |
| --- | --- |
| Overall size | 286 × 209.5 × 208 mm (length × height × width) |
| Different parts | 21 |
| Components | 106 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Pipe inspection robot.SLDASM](<Pipe inspection robot.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- It is shown in half of a sample pipe with a 200 mm inside diameter.
- Each leg has two wheels on parallel links. The motors are meant to be inside the wheels.
- It has a camera and six lights at the front, and a cable at the back.
- The springs are simplified shapes, and their force has not been calculated.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Pipe inspection robot" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Pipe robot body](<Pipe robot body.SLDPRT>) | 1 | 60 × 60 × 160 | 269742.32 |
| [Pipe robot leg bracket](<Pipe robot leg bracket.SLDPRT>) | 6 | 96 × 24 × 3 | 6753 |
| [Pipe robot link](<Pipe robot link.SLDPRT>) | 12 | 65.25 × 12 × 3 | 1749.73 |
| [Pipe robot wheel beam](<Pipe robot wheel beam.SLDPRT>) | 6 | 94 × 14 × 3 | 3682.81 |
| [Pipe robot bridge](<Pipe robot bridge.SLDPRT>) | 3 | 16 × 12 × 20 | 3698.64 |
| [Pipe robot pin](<Pipe robot pin.SLDPRT>) | 12 | 5 × 5 × 36 | 706.86 |
| [Pipe robot clip](<Pipe robot clip.SLDPRT>) | 24 | 9 × 9 × 1.5 | 65.97 |
| [Pipe robot wheel](<Pipe robot wheel.SLDPRT>) | 6 | 27 × 27 × 14 | 7340.35 |
| [Pipe robot tyre](<Pipe robot tyre.SLDPRT>) | 6 | 35 × 35 × 14 | 5453.8 |
| [Pipe robot spring](<Pipe robot spring.SLDPRT>) | 3 | 9 × 9 × 41.5 | 1728.29 |
| [Pipe robot front cap](<Pipe robot front cap.SLDPRT>) | 1 | 60 × 60 × 6 | 13652.03 |
| [Pipe robot camera](<Pipe robot camera.SLDPRT>) | 1 | 26 × 26 × 24 | 12233.36 |
| [Pipe robot light](<Pipe robot light.SLDPRT>) | 6 | 6 × 6 × 3 | 84.82 |
| [Pipe robot rear cap](<Pipe robot rear cap.SLDPRT>) | 1 | 60 × 60 × 6 | 16535.8 |
| [Pipe robot cable gland](<Pipe robot cable gland.SLDPRT>) | 1 | 18 × 18 × 14 | 2858.85 |
| [Pipe robot cable](<Pipe robot cable.SLDPRT>) | 1 | 8 × 8 × 70 | 3518.58 |
| [Pipe robot battery](<Pipe robot battery.SLDPRT>) | 1 | 34 × 34 × 110 | 99871.23 |
| [Pipe robot sample pipe](<Pipe robot sample pipe.SLDPRT>) | 1 | 208 × 104 × 280 | 358895.54 |
| [Pipe robot stand](<Pipe robot stand.SLDPRT>) | 2 | 160 × 43.55 × 10 | 27912.01 |
| [Pipe robot cap screw](<Pipe robot cap screw.SLDPRT>) | 6 | 5.5 × 5.5 × 15.8 | 139.16 |
| [Pipe robot bridge screw](<Pipe robot bridge screw.SLDPRT>) | 6 | 5.5 × 5.5 × 10.8 | 103.82 |
