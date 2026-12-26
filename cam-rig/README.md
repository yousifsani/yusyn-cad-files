# Cam test rig

![Cam test rig in SOLIDWORKS](<Cam test rig.png>)

A test rig for a cam and roller follower, with a probe that measures the follower's position.

| | |
| --- | --- |
| Overall size | 162 × 314 × 123 mm (length × height × width) |
| Different parts | 20 |
| Components | 35 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Cam test rig.SLDASM](<Cam test rig.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The cam lifts the follower 14 mm, with a rest at the top and at the bottom.
- The rise and fall follow a cosine curve.
- The follower is shown at the top.
- The spring is a plain tube, and the guides are placed on the wall without screws.
- The cam outline is fixed in the sketch instead of dimensioned.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Cam test rig" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Cam rig base](<Cam rig base.SLDPRT>) | 1 | 160 × 120 × 8 | 146174.06 |
| [Cam rig foot](<Cam rig foot.SLDPRT>) | 4 | 26 × 26 × 10 | 5112.95 |
| [Cam rig wall](<Cam rig wall.SLDPRT>) | 1 | 112 × 285 × 8 | 245802.77 |
| [Cam rig rib](<Cam rig rib.SLDPRT>) | 2 | 42 × 120 × 6 | 13824 |
| [Cam rig motor](<Cam rig motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Cam rig cam](<Cam rig cam.SLDPRT>) | 1 | 70.28 × 70 × 14 | 28534.3 |
| [Cam rig roller](<Cam rig roller.SLDPRT>) | 1 | 16 × 16 × 8 | 1451.42 |
| [Cam rig roller pin](<Cam rig roller pin.SLDPRT>) | 1 | 5 × 5 × 16 | 314.16 |
| [Cam rig fork](<Cam rig fork.SLDPRT>) | 2 | 14 × 28 × 4 | 1321.22 |
| [Cam rig fork block](<Cam rig fork block.SLDPRT>) | 1 | 14 × 8 × 14 | 1285.26 |
| [Cam rig rod](<Cam rig rod.SLDPRT>) | 1 | 8 × 8 × 98.5 | 4731.24 |
| [Cam rig guide](<Cam rig guide.SLDPRT>) | 2 | 44 × 23 × 16 | 7310.58 |
| [Cam rig bushing](<Cam rig bushing.SLDPRT>) | 2 | 12 × 12 × 16 | 1005.31 |
| [Cam rig spring](<Cam rig spring.SLDPRT>) | 1 | 14 × 14 × 32 | 1884.96 |
| [Cam rig spring seat](<Cam rig spring seat.SLDPRT>) | 1 | 16 × 16 × 4 | 603.19 |
| [Cam rig probe](<Cam rig probe.SLDPRT>) | 1 | 18 × 18 × 64 | 10998.72 |
| [Cam rig probe clamp](<Cam rig probe clamp.SLDPRT>) | 1 | 44 × 27 × 16 | 9560.81 |
| [Cam rig controller](<Cam rig controller.SLDPRT>) | 1 | 36 × 44 × 22 | 34564.94 |
| [Cam rig motor screw](<Cam rig motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Cam rig base screw](<Cam rig base screw.SLDPRT>) | 6 | 5.5 × 5.5 × 15.8 | 139.16 |
