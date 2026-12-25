# Rover

![The rover in SOLIDWORKS](Rover.png)

A laser-cut, four-wheel rover with a cargo box and a camera head. It has 31 different parts and 79 components.

Open [Rover.SLDASM](Rover.SLDASM) in SOLIDWORKS 2026 or later. Download the whole folder, because the assembly loads its parts from the same place.

## Where it comes from

The model was reconstructed from one dimensioned picture of an existing kit. It is not the kit maker's own CAD. The picture gives seven dimensions, and the model matches all of them:

| Dimension | Picture (mm) | Model (mm) |
| --- | --- | --- |
| Length | 244 | 244 |
| Width | 178 | 178 |
| Height | 142 | 142 |
| Cargo length | 135 | 135 |
| Cargo width | 100 | 100 |
| Head length | 78 | 78 |
| Head width | 40 | 40 |

**Everything else is estimated from the picture**, to about 1–2 mm, or chosen so that the parts fit together. That includes sheet thickness, hole positions, screws, motors and the inside of the body. Measure the real parts before you cut or order anything.

## Parts

Sizes and volumes were measured in SOLIDWORKS after each file was saved and reopened. Sizes are in the part's own axes.

| Part | Quantity | Size (mm) | Volume (mm³) | Colour |
| --- | --- | --- | --- | --- |
| [Chassis side](<Chassis side.SLDPRT>) | 2 | 179.5 × 73.5 × 3 | 24879.77 | orange |
| [Chassis floor](<Chassis floor.SLDPRT>) | 1 | 156 × 3 × 72 | 31086 | white |
| [Chassis roof](<Chassis roof.SLDPRT>) | 1 | 41 × 3 × 72 | 7564.2 | white |
| [Front face](<Front face.SLDPRT>) | 1 | 3 × 37 × 72 | 7479.02 | white |
| [Lower front face](<Lower front face.SLDPRT>) | 1 | 3 × 22.2 × 72 | 4515.19 | white |
| [Sloped front](<Sloped front.SLDPRT>) | 1 | 14 × 3 × 72 | 2916 | white |
| [Bulkhead](<Bulkhead.SLDPRT>) | 1 | 3 × 62.5 × 72 | 12393 | white |
| [Chassis back](<Chassis back.SLDPRT>) | 1 | 3 × 33.5 × 72 | 6813 | white |
| [Cargo side](<Cargo side.SLDPRT>) | 2 | 135 × 41.8 × 3 | 15399.11 | orange |
| [Cargo floor](<Cargo floor.SLDPRT>) | 1 | 127 × 3 × 100 | 35731.2 | white |
| [Cargo front wall](<Cargo front wall.SLDPRT>) | 1 | 3 × 34 × 100 | 9272.13 | white |
| [Cargo rear wall](<Cargo rear wall.SLDPRT>) | 1 | 3 × 31 × 100 | 8765.4 | white |
| [Cargo lid](<Cargo lid.SLDPRT>) | 1 | 122 × 3 × 100 | 32406 | white |
| [Head side](<Head side.SLDPRT>) | 2 | 78 × 32.5 × 3 | 6768.34 | orange |
| [Head floor](<Head floor.SLDPRT>) | 1 | 67 × 3 × 35 | 7035 | white |
| [Head roof](<Head roof.SLDPRT>) | 1 | 70 × 3 × 40 | 5619 | orange |
| [Head back](<Head back.SLDPRT>) | 1 | 3 × 27 × 40 | 2946.6 | orange |
| [Camera](<Camera.SLDPRT>) | 1 | 32 × 25.9 × 28 | 18366.65 | black |
| [Servo](<Servo.SLDPRT>) | 1 | 32.2 × 23.5 × 12.2 | 6617.84 | blue |
| [Servo horn](<Servo horn.SLDPRT>) | 1 | 14 × 3 × 14 | 461.81 | white |
| [Suspension arm](<Suspension arm.SLDPRT>) | 4 | 72.74 × 26 × 3 | 4913.84 | orange |
| [Gearbox](<Gearbox.SLDPRT>) | 4 | 37 × 22.5 × 28.8 | 15734.78 | orange |
| [Motor](<Motor.SLDPRT>) | 4 | 28 × 18.8 × 18.8 | 7772.55 | grey |
| [Pivot spacer](<Pivot spacer.SLDPRT>) | 4 | 16 × 16 × 2 | 387.99 | grey |
| [Pivot disc](<Pivot disc.SLDPRT>) | 4 | 16 × 16 × 2 | 387.99 | white |
| [Tension link](<Tension link.SLDPRT>) | 2 | 63 × 5 × 2 | 591 | black |
| [Tyre](<Tyre.SLDPRT>) | 4 | 65 × 65 × 26 | 31580.2 | black |
| [Wheel](<Wheel.SLDPRT>) | 4 | 51 × 51 × 22 | 17521.29 | white |
| [Wheel cap](<Wheel cap.SLDPRT>) | 4 | 15 × 15 × 1 | 176.71 | orange |
| [Short screw](<Short screw.SLDPRT>) | 4 | 5.5 × 5.5 × 7.8 | 82.58 | grey |
| [Screw](<Screw.SLDPRT>) | 18 | 5.5 × 5.5 × 13.8 | 125 | grey |

## Details

- Every part has a normal feature tree with named, fully defined sketches, so its dimensions can be edited.
- The SOLIDWORKS interference check found no clashes between parts.
- Parts are fixed in position. There are no mates, so the wheels and suspension do not move.
- No materials are set, so SOLIDWORKS cannot give a real weight.
- Strength, motor power and electronics have not been checked.

The recipe is in [`backend/cad/rover.py`](../../backend/cad/rover.py). To build it again:

```powershell
.venv\Scripts\python -m backend.cad.rover OUTPUT_FOLDER
```
