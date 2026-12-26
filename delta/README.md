# Delta robot

![Delta robot in SOLIDWORKS](<Delta robot.png>)

A three-arm delta robot that keeps its tool level while it moves.

| | |
| --- | --- |
| Overall size | 329.57 × 336 × 318.44 mm (length × height × width) |
| Different parts | 19 |
| Components | 80 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Delta robot.SLDASM](<Delta robot.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- Three standard servos turn 90 mm upper arms.
- The forearms are pairs of links, 220 mm between pivots.
- The pivots are plain pins. A real delta robot needs ball joints there to move sideways.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Delta robot" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Delta base plate](<Delta base plate.SLDPRT>) | 1 | 310 × 310 × 8 | 602871.7 |
| [Delta foot](<Delta foot.SLDPRT>) | 3 | 26 × 26 × 10 | 5112.94 |
| [Delta column](<Delta column.SLDPRT>) | 3 | 16 × 16 × 307 | 55698.08 |
| [Delta roof plate](<Delta roof plate.SLDPRT>) | 1 | 310 × 310 × 8 | 590409.81 |
| [Delta servo bracket](<Delta servo bracket.SLDPRT>) | 3 | 68 × 44 × 4 | 7382.91 |
| [Delta servo](<Delta servo.SLDPRT>) | 3 | 54.5 × 20 × 42 | 31664.41 |
| [Delta upper arm](<Delta upper arm.SLDPRT>) | 3 | 110 × 20 × 6 | 10412.1 |
| [Delta forearm](<Delta forearm.SLDPRT>) | 6 | 232 × 12 × 5 | 8153.46 |
| [Delta pin](<Delta pin.SLDPRT>) | 6 | 6 × 6 × 52 | 1470.27 |
| [Delta clip](<Delta clip.SLDPRT>) | 12 | 10 × 10 × 1.5 | 75.4 |
| [Delta knee spacer](<Delta knee spacer.SLDPRT>) | 6 | 10 × 10 × 15 | 753.98 |
| [Delta wrist washer](<Delta wrist washer.SLDPRT>) | 6 | 10 × 10 × 3 | 150.8 |
| [Delta wrist block](<Delta wrist block.SLDPRT>) | 3 | 15 × 22 × 30 | 7791.83 |
| [Delta tool plate](<Delta tool plate.SLDPRT>) | 1 | 94 × 94 × 6 | 36640.14 |
| [Delta suction tube](<Delta suction tube.SLDPRT>) | 1 | 18 × 18 × 43 | 4275.75 |
| [Delta suction cup](<Delta suction cup.SLDPRT>) | 1 | 34 × 34 × 20 | 7919.97 |
| [Delta screw 7](<Delta screw 7.SLDPRT>) | 12 | 5.5 × 5.5 × 8.8 | 89.68 |
| [Delta column screw](<Delta column screw.SLDPRT>) | 6 | 9 × 9 × 23 | 579.17 |
| [Delta foot screw](<Delta foot screw.SLDPRT>) | 3 | 9 × 9 × 17 | 461.36 |
