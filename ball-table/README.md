# Ball balancing table

![Ball balancing table in SOLIDWORKS](<Ball balancing table.png>)

A table that tilts in two directions to keep a ball in the middle, while a camera watches it.

| | |
| --- | --- |
| Overall size | 320 × 327 × 280 mm (length × height × width) |
| Different parts | 26 |
| Components | 63 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Ball balancing table.SLDASM](<Ball balancing table.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The table is 220 × 220 mm and tilts on a joint in the centre.
- Two standard servos tilt it through links.
- The ball is a rounded cylinder, 40 mm in diameter.
- The links have plain pins. A real one needs ball joints, because the table tilts both ways.
- The servo brackets and the joint have no fixing screws or cross pins.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Ball balancing table" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Balance base](<Balance base.SLDPRT>) | 1 | 320 × 280 × 8 | 712639.68 |
| [Balance foot](<Balance foot.SLDPRT>) | 4 | 26 × 26 × 10 | 5112.95 |
| [Balance post](<Balance post.SLDPRT>) | 1 | 20 × 20 × 80 | 24740.04 |
| [Balance lower joint](<Balance lower joint.SLDPRT>) | 1 | 24 × 24 × 21 | 2829.56 |
| [Balance joint block](<Balance joint block.SLDPRT>) | 1 | 12 × 12 × 12 | 1728 |
| [Balance upper joint](<Balance upper joint.SLDPRT>) | 1 | 40 × 40 × 22 | 5993.49 |
| [Balance servo bracket](<Balance servo bracket.SLDPRT>) | 2 | 68 × 70 × 4 | 14518.91 |
| [Balance servo](<Balance servo.SLDPRT>) | 2 | 54.5 × 20 × 42 | 31664.41 |
| [Balance servo arm](<Balance servo arm.SLDPRT>) | 2 | 44 × 18 × 3 | 1419.81 |
| [Balance link](<Balance link.SLDPRT>) | 2 | 9 × 69 × 4 | 2357.92 |
| [Balance table lug](<Balance table lug.SLDPRT>) | 2 | 14 × 21 × 4 | 999.6 |
| [Balance lower pin](<Balance lower pin.SLDPRT>) | 2 | 3 × 3 × 8.5 | 60.08 |
| [Balance upper pin](<Balance upper pin.SLDPRT>) | 2 | 3 × 3 × 9.5 | 67.15 |
| [Balance table](<Balance table.SLDPRT>) | 1 | 220 × 220 × 4 | 193166.91 |
| [Balance table rim](<Balance table rim.SLDPRT>) | 1 | 220 × 220 × 10 | 34560 |
| [Balance ball](<Balance ball.SLDPRT>) | 1 | 40 × 40 × 40 | 34223.08 |
| [Balance mast](<Balance mast.SLDPRT>) | 1 | 20 × 20 × 300 | 73189.51 |
| [Balance camera arm](<Balance camera arm.SLDPRT>) | 1 | 172 × 28 × 6 | 28564.66 |
| [Balance camera](<Balance camera.SLDPRT>) | 1 | 32 × 32 × 36 | 30167.4 |
| [Balance board post](<Balance board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Balance controller board](<Balance controller board.SLDPRT>) | 1 | 62 × 62 × 7.6 | 7113.16 |
| [Balance foot screw](<Balance foot screw.SLDPRT>) | 8 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Balance short screw](<Balance short screw.SLDPRT>) | 8 | 5.5 × 5.5 × 6.8 | 75.54 |
| [Balance servo screw](<Balance servo screw.SLDPRT>) | 8 | 5.5 × 5.5 × 8.8 | 89.68 |
| [Balance camera screw](<Balance camera screw.SLDPRT>) | 2 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Balance post screw](<Balance post screw.SLDPRT>) | 3 | 8.5 × 8.5 × 28 | 656.99 |
