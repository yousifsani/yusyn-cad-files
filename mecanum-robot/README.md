# Mecanum robot

![Mecanum robot in SOLIDWORKS](<Mecanum robot.png>)

A robot on four mecanum wheels. It can drive forwards, sideways and diagonally, and turn on the spot.

| | |
| --- | --- |
| Overall size | 285.2 × 147 × 241.6 mm (length × height × width) |
| Different parts | 20 |
| Components | 117 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Mecanum robot.SLDASM](<Mecanum robot.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- Each wheel has eight rollers set at 45° and is about 76 mm in diameter.
- Each wheel is driven directly by its own NEMA 17 motor.
- The rollers are stepped cylinders. Real ones are barrel-shaped so that the wheel rolls smoothly.
- It has a lidar on top and a distance sensor at each end.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Mecanum robot" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Mecanum chassis](<Mecanum chassis.SLDPRT>) | 1 | 270 × 166 × 4 | 176931.16 |
| [Mecanum motor bracket](<Mecanum motor bracket.SLDPRT>) | 4 | 50 × 50 × 4 | 7809.12 |
| [Mecanum motor](<Mecanum motor.SLDPRT>) | 4 | 42.3 × 42.3 × 64 | 71002.46 |
| [Mecanum wheel hub](<Mecanum wheel hub.SLDPRT>) | 4 | 70 × 70 × 30 | 28524.14 |
| [Mecanum wheel cover](<Mecanum wheel cover.SLDPRT>) | 4 | 70 × 70 × 4 | 13273.24 |
| [Mecanum roller](<Mecanum roller.SLDPRT>) | 32 | 14 × 14 × 32.6 | 3331.34 |
| [Mecanum post](<Mecanum post.SLDPRT>) | 4 | 10 × 10 × 42 | 3001.79 |
| [Mecanum upper plate](<Mecanum upper plate.SLDPRT>) | 1 | 244 × 140 × 4 | 133529.32 |
| [Mecanum battery](<Mecanum battery.SLDPRT>) | 1 | 130 × 48 × 30 | 186787.96 |
| [Mecanum motor driver](<Mecanum motor driver.SLDPRT>) | 4 | 44 × 30 × 14 | 5556 |
| [Mecanum sensor bracket](<Mecanum sensor bracket.SLDPRT>) | 2 | 50 × 32 × 3 | 4440 |
| [Mecanum distance sensor](<Mecanum distance sensor.SLDPRT>) | 2 | 44 × 20 × 12.6 | 5565.9 |
| [Mecanum board post](<Mecanum board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Mecanum controller board](<Mecanum controller board.SLDPRT>) | 1 | 62 × 62 × 7.6 | 7113.16 |
| [Mecanum lidar](<Mecanum lidar.SLDPRT>) | 1 | 66 × 66 × 37 | 106845.57 |
| [Mecanum screw 10](<Mecanum screw 10.SLDPRT>) | 12 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Mecanum motor screw](<Mecanum motor screw.SLDPRT>) | 16 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Mecanum wheel screw](<Mecanum wheel screw.SLDPRT>) | 12 | 5.5 × 5.5 × 15.8 | 139.16 |
| [Mecanum board screw](<Mecanum board screw.SLDPRT>) | 4 | 5.5 × 5.5 × 7.8 | 82.61 |
| [Mecanum short screw](<Mecanum short screw.SLDPRT>) | 4 | 5.5 × 5.5 × 7.8 | 82.61 |
