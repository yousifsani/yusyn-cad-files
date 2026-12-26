# Solar tracker

![Solar tracker in SOLIDWORKS](<Solar tracker.png>)

A small solar panel that turns and tilts to follow the sun.

| | |
| --- | --- |
| Overall size | 189.85 × 243.24 × 180 mm (length × height × width) |
| Different parts | 19 |
| Components | 51 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Solar tracker.SLDASM](<Solar tracker.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- Two standard servos move the panel, which is shown tilted by 35°.
- Four light sensors around a cross-shaped shade show which way the sun is.
- The panel is 204 × 156 mm with 12 cells.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Solar tracker" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Solar base](<Solar base.SLDPRT>) | 1 | 150 × 150 × 6 | 133267.62 |
| [Solar post](<Solar post.SLDPRT>) | 4 | 10 × 10 × 50 | 3573.56 |
| [Solar deck](<Solar deck.SLDPRT>) | 1 | 120 × 120 × 4 | 53774.45 |
| [Solar servo](<Solar servo.SLDPRT>) | 2 | 54.5 × 20 × 42 | 31664.41 |
| [Solar turn ring](<Solar turn ring.SLDPRT>) | 1 | 104 × 104 × 6 | 12798.85 |
| [Solar turntable](<Solar turntable.SLDPRT>) | 1 | 110 × 110 × 5 | 46415.23 |
| [Solar drive upright](<Solar drive upright.SLDPRT>) | 1 | 36 × 112 × 4 | 10944.78 |
| [Solar idle upright](<Solar idle upright.SLDPRT>) | 1 | 36 × 112 × 4 | 13094.95 |
| [Solar tilt pin](<Solar tilt pin.SLDPRT>) | 1 | 14 × 14 × 17 | 1165.53 |
| [Solar tilt washer](<Solar tilt washer.SLDPRT>) | 1 | 14 × 14 × 6 | 622.04 |
| [Solar drive ear](<Solar drive ear.SLDPRT>) | 1 | 28 × 42 × 4 | 4062.42 |
| [Solar idle ear](<Solar idle ear.SLDPRT>) | 1 | 28 × 42 × 4 | 3974.46 |
| [Solar panel](<Solar panel.SLDPRT>) | 1 | 204 × 156 × 4 | 126660.39 |
| [Solar cell](<Solar cell.SLDPRT>) | 12 | 46 × 46 × 1.6 | 3348.8 |
| [Solar sensor board](<Solar sensor board.SLDPRT>) | 1 | 24 × 24 × 4 | 2304 |
| [Solar sensor shade](<Solar sensor shade.SLDPRT>) | 1 | 24 × 24 × 18 | 1336.32 |
| [Solar light sensor](<Solar light sensor.SLDPRT>) | 4 | 5 × 5 × 2 | 39.27 |
| [Solar screw 8](<Solar screw 8.SLDPRT>) | 8 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Solar servo screw](<Solar servo screw.SLDPRT>) | 8 | 5.5 × 5.5 × 7.8 | 82.61 |
