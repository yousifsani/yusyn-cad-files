# Peristaltic pump

![Peristaltic pump in SOLIDWORKS](<Peristaltic pump.png>)

A peristaltic pump. Three rollers press along a tube to move liquid without touching it.

| | |
| --- | --- |
| Overall size | 120 × 91.6 × 155 mm (length × height × width) |
| Different parts | 16 |
| Components | 33 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Peristaltic pump.SLDASM](<Peristaltic pump.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- A NEMA 17 motor turns the rollers directly.
- The tube is modelled as a solid strip, about 8 mm square. The rollers come within 0.2 mm of it but do not squeeze it.
- A real pump has to squeeze the tube shut, so adjust the gap to suit your tube.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Peristaltic pump" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Pump base](<Pump base.SLDPRT>) | 1 | 120 × 120 × 6 | 84894.24 |
| [Pump post](<Pump post.SLDPRT>) | 4 | 10 × 10 × 52 | 3716.5 |
| [Pump motor plate](<Pump motor plate.SLDPRT>) | 1 | 100 × 100 × 6 | 56982.63 |
| [Pump motor](<Pump motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Pump housing](<Pump housing.SLDPRT>) | 1 | 100 × 100 × 20 | 77452.07 |
| [Pump lower rotor](<Pump lower rotor.SLDPRT>) | 1 | 58 × 58 × 3.5 | 9046.61 |
| [Pump upper rotor](<Pump upper rotor.SLDPRT>) | 1 | 58 × 58 × 3 | 6736.36 |
| [Pump roller](<Pump roller.SLDPRT>) | 3 | 16 × 16 × 10 | 1884.96 |
| [Pump roller pin](<Pump roller pin.SLDPRT>) | 3 | 4 × 4 × 16.5 | 207.35 |
| [Pump rotor hub](<Pump rotor hub.SLDPRT>) | 1 | 12 × 12 × 10 | 934.62 |
| [Pump tube](<Pump tube.SLDPRT>) | 1 | 76 × 116 × 8 | 16545.49 |
| [Pump hose fitting](<Pump hose fitting.SLDPRT>) | 2 | 13 × 13 × 17 | 982.55 |
| [Pump cover](<Pump cover.SLDPRT>) | 1 | 100 × 100 × 4 | 26895.65 |
| [Pump screw 35](<Pump screw 35.SLDPRT>) | 4 | 5.5 × 5.5 × 36.8 | 287.6 |
| [Pump screw 12](<Pump screw 12.SLDPRT>) | 4 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Pump motor screw](<Pump motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 11.8 | 110.89 |
