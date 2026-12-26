# Palletising robot arm

![Palletising robot arm in SOLIDWORKS](<Palletising robot arm.png>)

A robot arm that stacks boxes on a pallet. Extra rods keep the gripper level as the arm moves.

| | |
| --- | --- |
| Overall size | 383.55 × 358.21 × 200 mm (length × height × width) |
| Different parts | 33 |
| Components | 74 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Palletising robot arm.SLDASM](<Palletising robot arm.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- Three NEMA 17 motors turn the base, the upper arm and the forearm.
- The upper arm is 170 mm between joints and the forearm is 160 mm.
- The gripper has four suction cups. The vacuum hoses are not modelled.
- The motors drive the joints directly. A real arm needs gearboxes there.
- The pallet and boxes are samples. The pallet stands on the bench and is not fastened.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Palletising robot arm" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Pallet arm base](<Pallet arm base.SLDPRT>) | 1 | 210 × 200 × 10 | 416666.4 |
| [Pallet arm column](<Pallet arm column.SLDPRT>) | 1 | 118 × 118 × 52 | 109460.9 |
| [Pallet arm lid](<Pallet arm lid.SLDPRT>) | 1 | 98 × 98 × 6 | 42425.83 |
| [Pallet arm motor](<Pallet arm motor.SLDPRT>) | 3 | 42.3 × 42.3 × 64 | 71002.46 |
| [Pallet arm turn ring](<Pallet arm turn ring.SLDPRT>) | 1 | 80 × 80 × 4 | 8029.91 |
| [Pallet arm turntable](<Pallet arm turntable.SLDPRT>) | 1 | 118 × 118 × 14 | 63920.19 |
| [Pallet arm cheek](<Pallet arm cheek.SLDPRT>) | 2 | 78 × 105 × 6 | 41439.02 |
| [Pallet arm upper link](<Pallet arm upper link.SLDPRT>) | 2 | 202 × 32 × 5 | 28195.79 |
| [Pallet arm link spacer](<Pallet arm link spacer.SLDPRT>) | 2 | 10 × 10 × 40 | 2858.85 |
| [Pallet arm shaft collar](<Pallet arm shaft collar.SLDPRT>) | 2 | 14 × 14 × 7 | 940.12 |
| [Pallet arm forearm](<Pallet arm forearm.SLDPRT>) | 1 | 224 × 24 × 12 | 50004.48 |
| [Pallet arm crank](<Pallet arm crank.SLDPRT>) | 1 | 60 × 22 × 6 | 6039.56 |
| [Pallet arm drive rod](<Pallet arm drive rod.SLDPRT>) | 1 | 184 × 14 × 6 | 14864.36 |
| [Pallet arm level rod](<Pallet arm level rod.SLDPRT>) | 1 | 182 × 12 × 6 | 12579.32 |
| [Pallet arm top rod](<Pallet arm top rod.SLDPRT>) | 1 | 172 × 12 × 6 | 11859.32 |
| [Pallet arm elbow plate](<Pallet arm elbow plate.SLDPRT>) | 1 | 55.97 × 51.99 × 6 | 7193.24 |
| [Pallet arm wrist plate](<Pallet arm wrist plate.SLDPRT>) | 1 | 34 × 78 × 6 | 9938 |
| [Pallet arm wrist cheek](<Pallet arm wrist cheek.SLDPRT>) | 1 | 32 × 50 × 6 | 8339.11 |
| [Pallet arm elbow pin](<Pallet arm elbow pin.SLDPRT>) | 1 | 8 × 8 × 54 | 2714.34 |
| [Pallet arm wrist pin](<Pallet arm wrist pin.SLDPRT>) | 1 | 6 × 6 × 28 | 791.68 |
| [Pallet arm drive pin](<Pallet arm drive pin.SLDPRT>) | 2 | 6 × 6 × 18 | 508.94 |
| [Pallet arm level pin](<Pallet arm level pin.SLDPRT>) | 1 | 6 × 6 × 28 | 791.68 |
| [Pallet arm rod pin](<Pallet arm rod pin.SLDPRT>) | 3 | 6 × 6 × 12 | 339.29 |
| [Pallet arm tool plate](<Pallet arm tool plate.SLDPRT>) | 1 | 74 × 74 × 6 | 29880.09 |
| [Pallet arm cup stem](<Pallet arm cup stem.SLDPRT>) | 4 | 16 × 16 × 20 | 1910.09 |
| [Pallet arm suction cup](<Pallet arm suction cup.SLDPRT>) | 4 | 34 × 34 × 20 | 7919.97 |
| [Pallet arm carton](<Pallet arm carton.SLDPRT>) | 8 | 68 × 80 × 45 | 244528 |
| [Pallet arm pallet](<Pallet arm pallet.SLDPRT>) | 1 | 140 × 176 × 20 | 224112 |
| [Pallet arm foot screw](<Pallet arm foot screw.SLDPRT>) | 4 | 5.5 × 5.5 × 15.8 | 139.16 |
| [Pallet arm lid screw](<Pallet arm lid screw.SLDPRT>) | 4 | 5.5 × 5.5 × 15.8 | 139.16 |
| [Pallet arm motor screw](<Pallet arm motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Pallet arm shoulder screw](<Pallet arm shoulder screw.SLDPRT>) | 8 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Pallet arm spacer screw](<Pallet arm spacer screw.SLDPRT>) | 4 | 5.5 × 5.5 × 13.8 | 125.02 |
