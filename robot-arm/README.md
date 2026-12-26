# Robot arm

![Robot arm in SOLIDWORKS](<Robot arm.png>)

A desktop robot arm that turns at the base, shoulder, elbow and wrist, and picks things up with a suction cup.

| | |
| --- | --- |
| Overall size | 319.09 × 278.88 × 160 mm (length × height × width) |
| Different parts | 25 |
| Components | 61 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Robot arm.SLDASM](<Robot arm.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- Base and shoulder: NEMA 17 stepper motors. Elbow and wrist: standard hobby servos.
- The upper arm is 140 mm between joints and the forearm is 120 mm.
- The shoulder motor drives the arm directly. A real arm would probably need a gearbox there.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Robot arm" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Arm base plate](<Arm base plate.SLDPRT>) | 1 | 160 × 8 × 160 | 202716.42 |
| [Arm base housing](<Arm base housing.SLDPRT>) | 1 | 110 × 50 × 110 | 81053.2 |
| [Arm housing lid](<Arm housing lid.SLDPRT>) | 1 | 110 × 4 × 110 | 36125.3 |
| [Arm motor](<Arm motor.SLDPRT>) | 2 | 42.3 × 42.3 × 64 | 71002.46 |
| [Arm thrust washer](<Arm thrust washer.SLDPRT>) | 1 | 80 × 80 × 2 | 4398.23 |
| [Arm turntable](<Arm turntable.SLDPRT>) | 1 | 90 × 18 × 90 | 39786.86 |
| [Arm shoulder bracket](<Arm shoulder bracket.SLDPRT>) | 2 | 56 × 94 × 5 | 19469.23 |
| [Arm shaft hub](<Arm shaft hub.SLDPRT>) | 1 | 20 × 20 × 10 | 1361.9 |
| [Arm shoulder pivot](<Arm shoulder pivot.SLDPRT>) | 1 | 54 × 54 × 19 | 12054.29 |
| [Arm upper link drive side](<Arm upper link drive side.SLDPRT>) | 1 | 184 × 44 × 4 | 24755.23 |
| [Arm upper link idle side](<Arm upper link idle side.SLDPRT>) | 1 | 184 × 44 × 4 | 27923.26 |
| [Arm upper spacer](<Arm upper spacer.SLDPRT>) | 2 | 10 × 10 × 40 | 2858.85 |
| [Arm servo](<Arm servo.SLDPRT>) | 2 | 54.5 × 20 × 42 | 31664.41 |
| [Arm servo horn](<Arm servo horn.SLDPRT>) | 2 | 20 × 20 × 3 | 857.65 |
| [Arm elbow pin](<Arm elbow pin.SLDPRT>) | 1 | 14 × 14 × 21 | 1366.59 |
| [Arm elbow washer](<Arm elbow washer.SLDPRT>) | 1 | 14 × 14 × 8 | 829.38 |
| [Arm forearm drive side](<Arm forearm drive side.SLDPRT>) | 1 | 160 × 40 × 4 | 19512.12 |
| [Arm forearm idle side](<Arm forearm idle side.SLDPRT>) | 1 | 160 × 40 × 4 | 22793.26 |
| [Arm forearm spacer](<Arm forearm spacer.SLDPRT>) | 2 | 8 × 8 × 16 | 691.15 |
| [Arm hand](<Arm hand.SLDPRT>) | 1 | 71 × 28 × 6 | 11253.64 |
| [Arm tool holder](<Arm tool holder.SLDPRT>) | 1 | 40 × 28 × 24 | 21697.52 |
| [Arm suction tube](<Arm suction tube.SLDPRT>) | 1 | 18 × 18 × 77 | 7693.83 |
| [Arm suction cup](<Arm suction cup.SLDPRT>) | 1 | 34 × 34 × 20 | 7919.97 |
| [Arm screw 6](<Arm screw 6.SLDPRT>) | 28 | 5.5 × 5.5 × 7.8 | 82.61 |
| [Arm screw 9](<Arm screw 9.SLDPRT>) | 4 | 5.5 × 5.5 × 10.8 | 103.82 |
