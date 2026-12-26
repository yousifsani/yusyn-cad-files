# Reaction wheel pendulum

![Reaction wheel pendulum in SOLIDWORKS](<Reaction wheel pendulum.png>)

A pendulum that balances upright by speeding up and slowing down a heavy wheel. It is a common control engineering experiment.

| | |
| --- | --- |
| Overall size | 200 × 300 × 139 mm (length × height × width) |
| Different parts | 24 |
| Components | 69 |
| Clashes between parts | None, checked in SOLIDWORKS |

Open [Reaction wheel pendulum.SLDASM](<Reaction wheel pendulum.SLDASM>) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Notes

- The pivot and the motor are 120 mm apart, and the wheel is 120 mm in diameter with six brass weights.
- An encoder behind the uprights measures the angle.
- The wheel and arm have not been sized for the motor. Work out the torque and inertia first.
- Motors, servos and bearings have their usual outside sizes but are simplified. Compare them with the ones you buy.
- Parts are fixed in position. There are no mates, so nothing moves.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- This is an original design that nobody has built yet. Strength, motor power and electronics have not been checked.

## License

© 2026 Yousif Sani. This design is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone who uses, changes or shares it must give credit, for example:

> "Reaction wheel pendulum" by Yousif Sani (github.com/yousifsani), licensed under CC BY 4.0

They must also link to the license and say if they changed anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) |
| --- | --- | --- | --- |
| [Pendulum base](<Pendulum base.SLDPRT>) | 1 | 200 × 120 × 8 | 187500.79 |
| [Pendulum foot](<Pendulum foot.SLDPRT>) | 4 | 26 × 26 × 10 | 5112.95 |
| [Pendulum upright](<Pendulum upright.SLDPRT>) | 2 | 50 × 135 × 7 | 39972.95 |
| [Pendulum tie](<Pendulum tie.SLDPRT>) | 2 | 10 × 10 × 40 | 2858.85 |
| [Pendulum bearing](<Pendulum bearing.SLDPRT>) | 2 | 22 × 22 × 7 | 2215.65 |
| [Pendulum shaft](<Pendulum shaft.SLDPRT>) | 1 | 8 × 8 × 77 | 3870.44 |
| [Pendulum washer](<Pendulum washer.SLDPRT>) | 1 | 12 × 12 × 3 | 188.5 |
| [Pendulum arm](<Pendulum arm.SLDPRT>) | 1 | 46 × 161 × 6 | 28990.37 |
| [Pendulum collar](<Pendulum collar.SLDPRT>) | 1 | 24 × 24 × 6 | 2327.94 |
| [Pendulum motor](<Pendulum motor.SLDPRT>) | 1 | 42.3 × 42.3 × 64 | 71002.46 |
| [Pendulum reaction wheel](<Pendulum reaction wheel.SLDPRT>) | 1 | 120 × 120 × 10 | 59217.47 |
| [Pendulum rim weight](<Pendulum rim weight.SLDPRT>) | 6 | 8 × 8 × 14 | 703.72 |
| [Pendulum encoder post](<Pendulum encoder post.SLDPRT>) | 4 | 6 × 6 × 18 | 381.7 |
| [Pendulum encoder plate](<Pendulum encoder plate.SLDPRT>) | 1 | 46 × 46 × 4 | 7951.94 |
| [Pendulum encoder](<Pendulum encoder.SLDPRT>) | 1 | 38 × 38 × 44 | 34313.26 |
| [Pendulum encoder coupling](<Pendulum encoder coupling.SLDPRT>) | 1 | 16 × 16 × 12 | 1941.5 |
| [Pendulum board post](<Pendulum board post.SLDPRT>) | 4 | 6 × 6 × 8 | 169.65 |
| [Pendulum controller board](<Pendulum controller board.SLDPRT>) | 1 | 50 × 70 × 7.6 | 6562.76 |
| [Pendulum power supply](<Pendulum power supply.SLDPRT>) | 1 | 50 × 90 × 34 | 151441.33 |
| [Pendulum screw 10](<Pendulum screw 10.SLDPRT>) | 14 | 5.5 × 5.5 × 11.8 | 110.89 |
| [Pendulum post screw](<Pendulum post screw.SLDPRT>) | 4 | 5.5 × 5.5 × 13.8 | 125.02 |
| [Pendulum encoder screw](<Pendulum encoder screw.SLDPRT>) | 3 | 5.5 × 5.5 × 9.8 | 96.75 |
| [Pendulum board screw](<Pendulum board screw.SLDPRT>) | 4 | 5.5 × 5.5 × 6.8 | 75.54 |
| [Pendulum base screw](<Pendulum base screw.SLDPRT>) | 8 | 5.5 × 5.5 × 13.8 | 125.02 |
