# Planetary gearbox

![Planetary gearbox in SOLIDWORKS](<Planetary gearbox.png>)

A one-stage planetary gearbox on a NEMA 17 motor, with a 4:1 reduction.

| | |
| --- | --- |
| Overall size | 140 × 130.3 × 140 mm (length × height × width) |
| Different parts | 15 |
| Components | 45 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Planetary gearbox.SLDASM](<Planetary gearbox.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The sun gear and the four planets have 16 teeth, and the ring gear has 48. All are module 2 with a 20° pressure angle.
- With the ring held still, the output turns once for every four turns of the motor.
- The ring gear's teeth have straight sides, close to the true curve. Redraw them before cutting a real gear.
- The pins run in plain holes and the output shaft has one bearing.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Planetary gearbox" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Planet base](<Planet base.SLDPRT>) | 1 | 140 × 140 × 6 | 91619.78 |
| [Planet post](<Planet post.SLDPRT>) | 3 | 10 × 10 × 56 | 4002.39 |
| [Planet motor plate](<Planet motor plate.SLDPRT>) | 1 | 124 × 124 × 6 | 69413.68 |
| [Planet motor](<Planet motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Planet ring gear](<Planet ring gear.SLDPRT>) | 1 | 124 × 124 × 26 | 123768.99 |
| [Planet sun gear](<Planet sun gear.SLDPRT>) | 1 | 35.98 × 35.98 × 12 | 8860.75 |
| [Planet gear](<Planet gear.SLDPRT>) | 4 | 35.98 × 35.98 × 12 | 8493.21 |
| [Planet washer](<Planet washer.SLDPRT>) | 4 | 14 × 14 × 1 | 103.67 |
| [Planet pin](<Planet pin.SLDPRT>) | 4 | 12 × 12 × 21 | 1181.24 |
| [Planet carrier](<Planet carrier.SLDPRT>) | 1 | 86 × 86 × 44.5 | 19452.09 |
| [Planet cover](<Planet cover.SLDPRT>) | 1 | 124 × 124 × 8 | 76070.76 |
| [Planet bearing](<Planet bearing.SLDPRT>) | 1 | 22 × 22 × 7 | 2215.65 |
| [Planet screw 16](<Planet screw 16.SLDPRT>) | 9 | 5.5 × 5.5 × 17.8 | 153.3 |
| [Planet screw 12](<Planet screw 12.SLDPRT>) | 9 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Planet screw 10](<Planet screw 10.SLDPRT>) | 4 | 5.5 × 5.5 × 11.8 | 110.89 |
