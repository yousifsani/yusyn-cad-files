# Coil winder

![Coil winder in SOLIDWORKS](<Coil winder.png>)

A machine that winds copper wire onto a bobbin. A guide moves along the bobbin to lay the wire evenly.

| | |
| --- | --- |
| Overall size | 302 × 128 × 159 mm (length × height × width) |
| Different parts | 24 |
| Components | 42 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Coil winder.SLDASM](<Coil winder.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- One NEMA 17 motor turns the bobbin and another turns the leadscrew that moves the guide.
- The bobbin has 50 mm of winding width.
- The coil is modelled as a solid ring, and the wire between the spool and the bobbin is not shown.
- The leadscrew thread is not modelled.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Coil winder" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Winder base](<Winder base.SLDPRT>) | 1 | 300 × 150 × 8 | 347426.78 |
| [Winder foot](<Winder foot.SLDPRT>) | 4 | 26 × 26 × 10 | 5112.95 |
| [Winder drive frame](<Winder drive frame.SLDPRT>) | 1 | 107 × 108 × 6 | 63243.37 |
| [Winder middle frame](<Winder middle frame.SLDPRT>) | 1 | 44 × 100 × 7 | 27243.27 |
| [Winder end frame](<Winder end frame.SLDPRT>) | 1 | 107 × 108 × 7 | 74674.53 |
| [Winder motor](<Winder motor.SLDPRT>) | 2 | 42.3 × 42.3 × 64 | 71002.46 |
| [Winder coupling](<Winder coupling.SLDPRT>) | 2 | 19 × 19 × 25 | 6229.78 |
| [Winder bearing](<Winder bearing.SLDPRT>) | 3 | 22 × 22 × 7 | 2215.65 |
| [Winder spindle](<Winder spindle.SLDPRT>) | 2 | 8 × 8 × 150 | 7539.82 |
| [Winder guide rod](<Winder guide rod.SLDPRT>) | 1 | 8 × 8 × 154 | 7740.88 |
| [Winder bobbin](<Winder bobbin.SLDPRT>) | 1 | 64 × 64 × 56 | 47253.7 |
| [Winder copper coil](<Winder copper coil.SLDPRT>) | 1 | 46 × 46 × 50 | 52307.52 |
| [Winder long spacer](<Winder long spacer.SLDPRT>) | 1 | 12 × 12 × 21 | 1319.47 |
| [Winder clamp collar](<Winder clamp collar.SLDPRT>) | 1 | 20 × 20 × 12 | 3166.73 |
| [Winder carriage](<Winder carriage.SLDPRT>) | 1 | 36 × 72 × 24 | 59795.44 |
| [Winder guide pin](<Winder guide pin.SLDPRT>) | 1 | 10 × 10 × 14 | 392.7 |
| [Winder guide pulley](<Winder guide pulley.SLDPRT>) | 1 | 24 × 24 × 8 | 2456.74 |
| [Winder spool post](<Winder spool post.SLDPRT>) | 1 | 10 × 10 × 92 | 7225.66 |
| [Winder wire spool](<Winder wire spool.SLDPRT>) | 1 | 58 × 58 × 62 | 36317.19 |
| [Winder spool wire](<Winder spool wire.SLDPRT>) | 1 | 48 × 48 × 56 | 76001.41 |
| [Winder spool washer](<Winder spool washer.SLDPRT>) | 1 | 20 × 20 × 4 | 942.48 |
| [Winder control box](<Winder control box.SLDPRT>) | 1 | 92 × 34 × 32 | 74953.5 |
| [Winder motor screw](<Winder motor screw.SLDPRT>) | 8 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Winder foot screw](<Winder foot screw.SLDPRT>) | 4 | 5.5 × 5.5 × 13.8 | 125.02 |
