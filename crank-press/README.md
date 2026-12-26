# Crank press

![Crank press in SOLIDWORKS](<Crank press.png>)

A small press. A motor turns a crank, and a guided ram pushes a punch into a die.

| | |
| --- | --- |
| Overall size | 200 × 256 × 180 mm (length × height × width) |
| Different parts | 25 |
| Components | 59 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Crank press.SLDASM](<Crank press.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The crank radius is 22 mm, so the ram moves 44 mm.
- The punch is 10 mm and the die hole is 10.4 mm.
- Two start buttons are placed apart so that both hands stay away from the punch.
- The press has no guard, and a NEMA 17 motor driving it directly gives little force. Do not run it without a guard and a proper safety circuit.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Crank press" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Press base](<Press base.SLDPRT>) | 1 | 200 × 180 × 10 | 346376.36 |
| [Press foot](<Press foot.SLDPRT>) | 4 | 26 × 26 × 12 | 6160.67 |
| [Press wall](<Press wall.SLDPRT>) | 1 | 124 × 244 × 8 | 226958.94 |
| [Press rib](<Press rib.SLDPRT>) | 2 | 58 × 210 × 6 | 46668 |
| [Press motor](<Press motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Press crank disc](<Press crank disc.SLDPRT>) | 1 | 66 × 66 × 8 | 24096.03 |
| [Press crank pin](<Press crank pin.SLDPRT>) | 1 | 8 × 8 × 24 | 1206.37 |
| [Press rod spacer](<Press rod spacer.SLDPRT>) | 1 | 14 × 14 × 5 | 518.36 |
| [Press rod](<Press rod.SLDPRT>) | 1 | 110 × 20 × 6 | 9756.11 |
| [Press pin collar](<Press pin collar.SLDPRT>) | 2 | 14 × 14 × 5 | 518.36 |
| [Press rail](<Press rail.SLDPRT>) | 2 | 110 × 12 × 8 | 10104.08 |
| [Press block](<Press block.SLDPRT>) | 2 | 45 × 27 × 10 | 9135.3 |
| [Press ram](<Press ram.SLDPRT>) | 1 | 108 × 54 × 6 | 32671.14 |
| [Press wrist pin](<Press wrist pin.SLDPRT>) | 1 | 8 × 8 × 17 | 854.51 |
| [Press punch holder](<Press punch holder.SLDPRT>) | 1 | 28 × 28 × 14 | 9204.53 |
| [Press punch](<Press punch.SLDPRT>) | 1 | 18 × 18 × 49.62 | 7701.29 |
| [Press die](<Press die.SLDPRT>) | 1 | 54 × 54 × 20 | 43879.38 |
| [Press sheet](<Press sheet.SLDPRT>) | 1 | 90 × 30 × 2 | 5400 |
| [Press button box](<Press button box.SLDPRT>) | 2 | 34 × 40 × 24 | 32197.27 |
| [Press button](<Press button.SLDPRT>) | 2 | 20 × 20 × 9 | 2026.33 |
| [Press motor screw](<Press motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Press rail screw](<Press rail screw.SLDPRT>) | 6 | 5.5 × 5.5 × 10.8 | 103.82 |
| [Press ram screw](<Press ram screw.SLDPRT>) | 8 | 5.5 × 5.5 × 10.8 | 103.82 |
| [Press base screw](<Press base screw.SLDPRT>) | 8 | 5.5 × 5.5 × 17.8 | 153.3 |
| [Press foot screw](<Press foot screw.SLDPRT>) | 4 | 5.5 × 5.5 × 17.8 | 153.3 |
