# Gripper

![Gripper in SOLIDWORKS](<Gripper.png>)

A parallel gripper. One servo turns a pair of gears, and four links keep the fingers parallel while they open and close.

| | |
| --- | --- |
| Overall size | 138.71 × 188.38 × 73.5 mm (length × height × width) |
| Different parts | 20 |
| Components | 47 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Gripper.SLDASM](<Gripper.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The gears have true involute teeth: module 2, 16 teeth, 20° pressure angle, 0.2 mm backlash.
- It is shown partly open, with 37 mm between the pads.
- The flange has a 63 mm diameter and four 6.4 mm holes on a 50 mm circle, a common robot flange pattern.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Gripper" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Gripper palm plate](<Gripper palm plate.SLDPRT>) | 1 | 92 × 84 × 4 | 23372.45 |
| [Gripper cover plate](<Gripper cover plate.SLDPRT>) | 1 | 92 × 84 × 4 | 26628.47 |
| [Gripper wrist flange](<Gripper wrist flange.SLDPRT>) | 1 | 63 × 6 × 63 | 16779.45 |
| [Gripper post](<Gripper post.SLDPRT>) | 3 | 8 × 8 × 12 | 518.36 |
| [Gripper servo](<Gripper servo.SLDPRT>) | 1 | 54.5 × 20 × 42 | 31664.41 |
| [Gripper servo spacer](<Gripper servo spacer.SLDPRT>) | 4 | 6 × 6 × 5 | 106.03 |
| [Gripper gear](<Gripper gear.SLDPRT>) | 2 | 35.98 × 35.98 × 6 | 4378.54 |
| [Gripper gear washer](<Gripper gear washer.SLDPRT>) | 2 | 10 × 10 × 1 | 50.27 |
| [Gripper drive shaft](<Gripper drive shaft.SLDPRT>) | 1 | 6 × 6 × 12 | 339.29 |
| [Gripper idle shaft](<Gripper idle shaft.SLDPRT>) | 1 | 6 × 6 × 20 | 565.49 |
| [Gripper drive link](<Gripper drive link.SLDPRT>) | 2 | 74 × 14 × 4 | 3812.41 |
| [Gripper follower link](<Gripper follower link.SLDPRT>) | 2 | 74 × 14 × 4 | 3875.23 |
| [Gripper follower pin](<Gripper follower pin.SLDPRT>) | 2 | 4 × 4 × 20 | 251.33 |
| [Gripper follower spacer](<Gripper follower spacer.SLDPRT>) | 2 | 8 × 8 × 7 | 263.89 |
| [Gripper finger](<Gripper finger.SLDPRT>) | 2 | 48 × 97 × 6 | 9647.21 |
| [Gripper pad](<Gripper pad.SLDPRT>) | 2 | 3 × 40 × 12 | 1392 |
| [Gripper finger pin](<Gripper finger pin.SLDPRT>) | 4 | 7 × 7 × 13.5 | 221.48 |
| [Gripper clip](<Gripper clip.SLDPRT>) | 4 | 7 × 7 × 1 | 25.92 |
| [Gripper screw 8](<Gripper screw 8.SLDPRT>) | 6 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Gripper screw 11](<Gripper screw 11.SLDPRT>) | 4 | 5.5 × 5.5 × 12.8 | 117.96 |
