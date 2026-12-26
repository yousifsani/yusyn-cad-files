# Steering robot car

![Steering robot car in SOLIDWORKS](<Steering robot car.png>)

A robot car that steers its front wheels like a real car.

| | |
| --- | --- |
| Overall size | 271.6 × 124 × 162 mm (length × height × width) |
| Different parts | 41 |
| Components | 96 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Steering robot car.SLDASM](<Steering robot car.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- It is shown turning, with one front wheel at 20°. The tie rod sets the angle of the other.
- A servo moves the tie rod, and a NEMA 17 motor drives the rear axle through 16 and 24-tooth gears.
- The rear wheels share one solid axle. A larger car needs a differential.
- There are no springs or dampers.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Steering robot car" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Car chassis](<Car chassis.SLDPRT>) | 1 | 265 × 92 × 4 | 79914.43 |
| [Car lower front plate](<Car lower front plate.SLDPRT>) | 1 | 44 × 92 × 4 | 11820.72 |
| [Car front post](<Car front post.SLDPRT>) | 4 | 8 × 8 × 30 | 1295.91 |
| [Car king pin](<Car king pin.SLDPRT>) | 2 | 6 × 6 × 38 | 1074.42 |
| [Car king pin washer](<Car king pin washer.SLDPRT>) | 2 | 12 × 12 × 6 | 508.94 |
| [Car king pin ring](<Car king pin ring.SLDPRT>) | 2 | 12 × 12 × 4 | 339.29 |
| [Car left knuckle](<Car left knuckle.SLDPRT>) | 1 | 41.5 × 20.5 × 20 | 5599.25 |
| [Car right knuckle](<Car right knuckle.SLDPRT>) | 1 | 41.5 × 20.5 × 20 | 5599.25 |
| [Car stub axle](<Car stub axle.SLDPRT>) | 2 | 8 × 8 × 30 | 1507.96 |
| [Car front rim](<Car front rim.SLDPRT>) | 2 | 46 × 46 × 22 | 23119.63 |
| [Car bearing](<Car bearing.SLDPRT>) | 6 | 22 × 22 × 7 | 2215.65 |
| [Car bearing spacer](<Car bearing spacer.SLDPRT>) | 2 | 12 × 12 × 8 | 502.65 |
| [Car tyre](<Car tyre.SLDPRT>) | 4 | 60 × 60 × 22 | 25132.74 |
| [Car rear rim](<Car rear rim.SLDPRT>) | 2 | 46 × 46 × 22 | 27058.62 |
| [Car tie rod](<Car tie rod.SLDPRT>) | 1 | 71 × 9 × 4 | 2335.68 |
| [Car tie rod pin](<Car tie rod pin.SLDPRT>) | 2 | 4 × 4 × 9 | 113.1 |
| [Car steering pin](<Car steering pin.SLDPRT>) | 1 | 4 × 4 × 15 | 188.5 |
| [Car steering servo](<Car steering servo.SLDPRT>) | 1 | 54.5 × 20 × 42 | 31664.41 |
| [Car servo horn](<Car servo horn.SLDPRT>) | 1 | 45.7 × 18 × 3 | 1475.64 |
| [Car axle hanger](<Car axle hanger.SLDPRT>) | 2 | 34 × 34 × 7 | 4983.06 |
| [Car rear axle](<Car rear axle.SLDPRT>) | 1 | 8 × 8 × 162 | 8143.01 |
| [Car axle gear](<Car axle gear.SLDPRT>) | 1 | 51.99 × 51.99 × 10 | 14412.9 |
| [Car pinion](<Car pinion.SLDPRT>) | 1 | 35.98 × 35.98 × 10 | 7383.96 |
| [Car axle spacer 32](<Car axle spacer 32.SLDPRT>) | 1 | 12 × 12 × 32 | 2010.62 |
| [Car axle spacer 28](<Car axle spacer 28.SLDPRT>) | 1 | 12 × 12 × 28 | 1759.29 |
| [Car wheel spacer](<Car wheel spacer.SLDPRT>) | 2 | 12 × 12 × 14 | 879.65 |
| [Car motor bracket](<Car motor bracket.SLDPRT>) | 1 | 50 × 51 × 4 | 8105.12 |
| [Car motor](<Car motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Car battery](<Car battery.SLDPRT>) | 1 | 48 × 70 × 28 | 93695.43 |
| [Car deck post](<Car deck post.SLDPRT>) | 4 | 8 × 8 × 38 | 1641.48 |
| [Car upper deck](<Car upper deck.SLDPRT>) | 1 | 112 × 88 × 3 | 29053.53 |
| [Car board post](<Car board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Car controller board](<Car controller board.SLDPRT>) | 1 | 60 × 60 × 7.6 | 6722.76 |
| [Car camera bracket](<Car camera bracket.SLDPRT>) | 1 | 36 × 38 × 3 | 3960 |
| [Car camera](<Car camera.SLDPRT>) | 1 | 28 × 26 × 17 | 8357.57 |
| [Car bumper](<Car bumper.SLDPRT>) | 1 | 124 × 28 × 4 | 12544 |
| [Car distance sensor](<Car distance sensor.SLDPRT>) | 1 | 44 × 20 × 12.6 | 5565.9 |
| [Car screw 8](<Car screw 8.SLDPRT>) | 16 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Car servo screw](<Car servo screw.SLDPRT>) | 4 | 5.5 × 5.5 × 7.8 | 82.61 |
| [Car motor screw](<Car motor screw.SLDPRT>) | 4 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Car board screw](<Car board screw.SLDPRT>) | 8 | 5.5 × 5.5 × 7.8 | 82.61 |
