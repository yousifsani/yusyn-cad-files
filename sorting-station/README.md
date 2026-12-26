# Colour sorting station

![Colour sorting station in SOLIDWORKS](<Colour sorting station.png>)

A conveyor that sorts cubes by colour. A camera looks at each cube and two air cylinders push it into a bin.

| | |
| --- | --- |
| Overall size | 482 × 192 × 320 mm (length × height × width) |
| Different parts | 29 |
| Components | 70 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Colour sorting station.SLDASM](<Colour sorting station.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The belt is 70 mm wide, with rollers 340 mm apart, and is driven by a NEMA 17 motor.
- There are three bins: one behind each cylinder's chute and one at the end of the belt.
- There is no belt tensioner.
- The chutes, the camera and the bins are placed without screws. The air tubes and wiring are not modelled.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Colour sorting station" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Sorter base](<Sorter base.SLDPRT>) | 1 | 480 × 320 × 8 | 1216143.76 |
| [Sorter foot](<Sorter foot.SLDPRT>) | 4 | 26 × 26 × 12 | 6160.67 |
| [Sorter back side](<Sorter back side.SLDPRT>) | 1 | 380 × 84 × 7 | 136901.28 |
| [Sorter front side](<Sorter front side.SLDPRT>) | 1 | 380 × 84 × 7 | 136484.83 |
| [Sorter tie](<Sorter tie.SLDPRT>) | 6 | 10 × 10 × 80 | 5717.7 |
| [Sorter motor](<Sorter motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Sorter drive roller](<Sorter drive roller.SLDPRT>) | 1 | 30 × 30 × 85 | 53780.92 |
| [Sorter idler roller](<Sorter idler roller.SLDPRT>) | 1 | 30 × 30 × 94 | 54626.01 |
| [Sorter bearing](<Sorter bearing.SLDPRT>) | 3 | 22 × 22 × 7 | 2215.65 |
| [Sorter belt](<Sorter belt.SLDPRT>) | 1 | 373 × 33 × 70 | 81790.82 |
| [Sorter belt table](<Sorter belt table.SLDPRT>) | 1 | 280 × 78 × 2 | 43680 |
| [Sorter camera arch](<Sorter camera arch.SLDPRT>) | 1 | 128 × 180 × 6 | 33024 |
| [Sorter camera](<Sorter camera.SLDPRT>) | 1 | 32 × 32 × 44 | 38472.5 |
| [Sorter light ring](<Sorter light ring.SLDPRT>) | 1 | 46 × 46 × 5 | 6047.57 |
| [Sorter cylinder mount](<Sorter cylinder mount.SLDPRT>) | 4 | 30 × 116 × 6 | 18873.29 |
| [Sorter cylinder](<Sorter cylinder.SLDPRT>) | 2 | 18 × 18 × 85 | 16851.5 |
| [Sorter air fitting](<Sorter air fitting.SLDPRT>) | 4 | 8 × 8 × 11 | 398.98 |
| [Sorter pusher](<Sorter pusher.SLDPRT>) | 2 | 36 × 26 × 5 | 4641.37 |
| [Sorter chute](<Sorter chute.SLDPRT>) | 2 | 49 × 27 × 48 | 24696 |
| [Sorter bin](<Sorter bin.SLDPRT>) | 3 | 76 × 76 × 45 | 53154.29 |
| [Sorter red cube](<Sorter red cube.SLDPRT>) | 2 | 28 × 28 × 28 | 21735.68 |
| [Sorter green cube](<Sorter green cube.SLDPRT>) | 1 | 28 × 28 × 28 | 21735.68 |
| [Sorter yellow cube](<Sorter yellow cube.SLDPRT>) | 1 | 28 × 28 × 28 | 21735.68 |
| [Sorter control panel](<Sorter control panel.SLDPRT>) | 1 | 96 × 56 × 36 | 184639.65 |
| [Sorter start button](<Sorter start button.SLDPRT>) | 1 | 14 × 14 × 6 | 923.63 |
| [Sorter stop button](<Sorter stop button.SLDPRT>) | 1 | 14 × 14 × 6 | 923.63 |
| [Sorter tie screw](<Sorter tie screw.SLDPRT>) | 12 | 5.5 × 5.5 × 17.8 | 153.3 |
| [Sorter motor screw](<Sorter motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 12.8 | 117.96 |
| [Sorter base screw](<Sorter base screw.SLDPRT>) | 6 | 5.5 × 5.5 × 15.8 | 139.16 |
