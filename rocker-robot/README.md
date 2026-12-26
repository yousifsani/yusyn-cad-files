# Six-wheel rocker robot

![Six-wheel rocker robot in SOLIDWORKS](<Six-wheel rocker robot.png>)

A six-wheel robot for rough ground. Its rocker arms let the wheels follow bumps, like the Mars rovers.

| | |
| --- | --- |
| Overall size | 288 × 248 × 244 mm (length × height × width) |
| Different parts | 27 |
| Components | 59 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Six-wheel rocker robot.SLDASM](<Six-wheel rocker robot.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- Each of the six wheels has its own motor and is 68 mm in diameter.
- A bar across the top links the two sides, so the body tilts half as much as the wheels.
- The bar and its links simply touch. A real one needs ball joints there.
- The wheel motors, the solar panel and the mast are placed without screws.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Six-wheel rocker robot" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Rocker floor](<Rocker floor.SLDPRT>) | 1 | 172 × 108 × 4 | 72384 |
| [Rocker body side](<Rocker body side.SLDPRT>) | 2 | 168 × 65 × 4 | 38373.86 |
| [Rocker body end](<Rocker body end.SLDPRT>) | 2 | 92 × 57 × 4 | 20976 |
| [Rocker lid](<Rocker lid.SLDPRT>) | 1 | 172 × 108 × 4 | 72270.94 |
| [Rocker pivot](<Rocker pivot.SLDPRT>) | 2 | 18 × 18 × 44 | 4511.33 |
| [Rocker pivot spacer](<Rocker pivot spacer.SLDPRT>) | 2 | 16 × 16 × 22 | 2695.49 |
| [Rocker arm](<Rocker arm.SLDPRT>) | 2 | 189.97 × 85.99 × 5 | 20562.14 |
| [Rocker bogie](<Rocker bogie.SLDPRT>) | 2 | 140 × 62.93 × 5 | 16878.76 |
| [Rocker joint pin](<Rocker joint pin.SLDPRT>) | 2 | 14 × 14 × 16 | 1115.27 |
| [Rocker wheel motor](<Rocker wheel motor.SLDPRT>) | 6 | 24 × 24 × 68 | 16342.57 |
| [Rocker wheel](<Rocker wheel.SLDPRT>) | 6 | 60 × 60 × 32 | 26662.7 |
| [Rocker tyre](<Rocker tyre.SLDPRT>) | 6 | 68 × 68 × 32 | 18960.36 |
| [Rocker balance bar](<Rocker balance bar.SLDPRT>) | 1 | 26 × 152 × 4 | 8972.17 |
| [Rocker balance post](<Rocker balance post.SLDPRT>) | 1 | 14 × 14 × 29 | 3333.23 |
| [Rocker balance link](<Rocker balance link.SLDPRT>) | 2 | 10 × 82.92 × 4 | 3223.74 |
| [Rocker link pin](<Rocker link pin.SLDPRT>) | 2 | 4 × 4 × 11 | 138.23 |
| [Rocker solar panel](<Rocker solar panel.SLDPRT>) | 1 | 96 × 150 × 4 | 52416 |
| [Rocker panel post](<Rocker panel post.SLDPRT>) | 2 | 10 × 10 × 38 | 2984.51 |
| [Rocker mast](<Rocker mast.SLDPRT>) | 1 | 34 × 34 × 89 | 19732.34 |
| [Rocker camera](<Rocker camera.SLDPRT>) | 1 | 24 × 56 × 22 | 29398.04 |
| [Rocker camera lens](<Rocker camera lens.SLDPRT>) | 2 | 14 × 14 × 8 | 1074.42 |
| [Rocker antenna](<Rocker antenna.SLDPRT>) | 1 | 44 × 44 × 43 | 8556.13 |
| [Rocker battery](<Rocker battery.SLDPRT>) | 1 | 54 × 76 × 40 | 163610.62 |
| [Rocker board post](<Rocker board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Rocker controller board](<Rocker controller board.SLDPRT>) | 1 | 50 × 50 × 7.6 | 4962.76 |
| [Rocker distance sensor](<Rocker distance sensor.SLDPRT>) | 1 | 44 × 20 × 12.6 | 5565.9 |
| [Rocker board screw](<Rocker board screw.SLDPRT>) | 4 | 5.5 × 5.5 × 10.8 | 103.82 |
