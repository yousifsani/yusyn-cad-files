# Robot hand

![Robot hand in SOLIDWORKS](<Robot hand.png>)

A robot hand on a stand, with four fingers and a thumb that each bend at three joints.

| | |
| --- | --- |
| Overall size | 183.26 × 313.13 × 136 mm (length × height × width) |
| Different parts | 21 |
| Components | 120 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Robot hand.SLDASM](<Robot hand.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- Five micro servos are meant to bend the fingers by pulling cords.
- The fingers are shown bent by different amounts.
- The cords, their guides and the springs that open the fingers are not modelled.
- Grip strength has not been calculated.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Robot hand" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Hand base](<Hand base.SLDPRT>) | 1 | 140 × 116 × 8 | 125900.92 |
| [Hand foot](<Hand foot.SLDPRT>) | 4 | 26 × 26 × 10 | 5112.95 |
| [Hand back plate](<Hand back plate.SLDPRT>) | 1 | 107.5 × 201 × 4 | 61832.67 |
| [Hand rib](<Hand rib.SLDPRT>) | 2 | 40 × 90 × 4 | 7024 |
| [Hand palm plate](<Hand palm plate.SLDPRT>) | 1 | 107.5 × 65 × 4 | 23236.79 |
| [Hand palm post](<Hand palm post.SLDPRT>) | 3 | 8 × 8 × 16 | 691.15 |
| [Hand knuckle](<Hand knuckle.SLDPRT>) | 5 | 24 × 32.5 × 8 | 4030.54 |
| [Hand finger plate](<Hand finger plate.SLDPRT>) | 10 | 56 × 14 × 3 | 2162.2 |
| [Hand finger core](<Hand finger core.SLDPRT>) | 5 | 18 × 12 × 8 | 1671.46 |
| [Hand middle link](<Hand middle link.SLDPRT>) | 5 | 40 × 12 × 8 | 3479.69 |
| [Hand tip plate](<Hand tip plate.SLDPRT>) | 10 | 32 × 14 × 3 | 1175.41 |
| [Hand tip pad](<Hand tip pad.SLDPRT>) | 5 | 17 × 16 × 8 | 1899.7 |
| [Hand joint pin](<Hand joint pin.SLDPRT>) | 25 | 3 × 3 × 16 | 113.1 |
| [Hand servo](<Hand servo.SLDPRT>) | 5 | 32.2 × 12.2 × 28 | 6650.29 |
| [Hand tendon pulley](<Hand tendon pulley.SLDPRT>) | 5 | 20 × 20 × 4 | 1190.16 |
| [Hand board post](<Hand board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Hand controller board](<Hand controller board.SLDPRT>) | 1 | 56 × 34 × 7.6 | 4009.16 |
| [Hand palm screw](<Hand palm screw.SLDPRT>) | 6 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Hand servo screw](<Hand servo screw.SLDPRT>) | 10 | 3.8 × 3.8 × 7.4 | 33.05 |
| [Hand base screw](<Hand base screw.SLDPRT>) | 8 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Hand board screw](<Hand board screw.SLDPRT>) | 4 | 5.5 × 5.5 × 6.8 | 75.54 |
