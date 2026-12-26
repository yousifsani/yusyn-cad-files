# Rack and pinion actuator

![Rack and pinion actuator in SOLIDWORKS](<Rack and pinion actuator.png>)

A linear actuator. A gear on a NEMA 17 motor moves a toothed bar along a rail.

| | |
| --- | --- |
| Overall size | 280 × 96.6 × 130 mm (length × height × width) |
| Different parts | 20 |
| Components | 56 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Rack and pinion actuator.SLDASM](<Rack and pinion actuator.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The pinion has 16 teeth and the rack has 26. Both are module 2 with a 20° pressure angle and 0.2 mm backlash.
- One turn of the motor moves the bar about 100.5 mm.
- Two limit switches and two rubber buffers mark the ends of the rail.
- The switches show the position only. Nothing on the bar presses them yet.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Rack and pinion actuator" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Rack base plate](<Rack base plate.SLDPRT>) | 1 | 280 × 130 × 8 | 289192.31 |
| [Rack deck](<Rack deck.SLDPRT>) | 1 | 280 × 130 × 6 | 214459.06 |
| [Rack post](<Rack post.SLDPRT>) | 4 | 12 × 12 × 52 | 5513.5 |
| [Rack motor](<Rack motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Rack pinion](<Rack pinion.SLDPRT>) | 1 | 35.98 × 35.98 × 19 | 8490.36 |
| [Rack rail](<Rack rail.SLDPRT>) | 1 | 240 × 12 × 8 | 22128.15 |
| [Rack block](<Rack block.SLDPRT>) | 2 | 45 × 27 × 10 | 9135.3 |
| [Rack bar](<Rack bar.SLDPRT>) | 1 | 163.36 × 39 × 8 | 47539.89 |
| [Rack tool plate](<Rack tool plate.SLDPRT>) | 1 | 56 × 36 × 6 | 11678.69 |
| [Rack end stop](<Rack end stop.SLDPRT>) | 2 | 12 × 30 × 20 | 6917.28 |
| [Rack stop buffer](<Rack stop buffer.SLDPRT>) | 2 | 8 × 8 × 5 | 251.33 |
| [Rack limit switch](<Rack limit switch.SLDPRT>) | 2 | 24 × 10 × 19 | 3651.5 |
| [Rack driver box](<Rack driver box.SLDPRT>) | 1 | 60 × 70 × 24 | 99510.37 |
| [Rack screw 12](<Rack screw 12.SLDPRT>) | 8 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Rack motor screw](<Rack motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Rack rail screw](<Rack rail screw.SLDPRT>) | 6 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Rack block screw](<Rack block screw.SLDPRT>) | 8 | 5.5 × 5.5 × 12.8 | 117.96 |
| [Rack tool screw](<Rack tool screw.SLDPRT>) | 2 | 5.5 × 5.5 × 14.8 | 132.09 |
| [Rack stop screw](<Rack stop screw.SLDPRT>) | 4 | 5.5 × 5.5 × 17.8 | 153.3 |
| [Rack switch screw](<Rack switch screw.SLDPRT>) | 4 | 5.5 × 5.5 × 21.8 | 181.57 |
