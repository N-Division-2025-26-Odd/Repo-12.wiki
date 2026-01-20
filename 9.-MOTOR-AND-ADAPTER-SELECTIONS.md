**MOTOR SIZING CALCULATIONS:**
**X-AXIS MOTOR CALCULATIONS:**

**Mass of acrylic sheets**

Dimensions from drawing:
Length = 210 mm = 21 cm
Width = 150 mm = 15 cm
Thickness = 5 mm = 0.5 cm

Volume of one acrylic sheet
= 21 × 15 × 0.5
= 157.5 cm³

Mass of one acrylic sheet
= 1.19 × 157.5
= 187.43 g

Mass of two acrylic sheets
= 187.43 × 2
= 374.86 g

Mass of bolts and nuts

Mass of 4 bolts and nuts (approx.)
= 24.64 g

Mass of pulleys (PLA)

Radius = 20 mm = 2 cm
Height = 7 mm = 0.7 cm

Volume of one pulley
= π × 2² × 0.7
= 8.8 cm³

Mass of one pulley
= 1.24 × 8.8
= 10.91 g

Mass of 4 pulleys
= 10.91 × 4
= 43.64 g

Total Mass (NEW)

Total mass
= 374.86 + 24.64 + 43.64
= 443.14 g

Total Weight (Same method as old)

Total weight
= 443.14 × 10
= 4431.4 N

Net Horizontal Force

Net horizontal force
= 0.13 × 4431.4
= 576.08 N

Back Driving Torque Required

Assuming effective radius = 5 mm

Torque
= 576.08 × 0.005
= 288 N-mm

Total Torque (Including F.O.S = 1.5)

Total torque
= 288 × 1.5
= 432 N-mm
Motor Selection (X-Axis)

DC Geared Motor
Required torque = 432 N-mm
Required speed = 60 RPM
Required power ≈ 3 W

**Y-AXIS MOTOR CALCULATIONS (NEW – DC MOTOR)**

Total weight
= 4431.4 N

Net horizontal force
= 0.13 × 4431.4
= 576.08 N

Back driving torque required
= 260 N-mm

Total torque (including F.O.S = 1.5)
= 260 × 1.5
= 390 N-mm

Power at 60 RPM
≈ 2.45 W

Motor Selection (Y-Axis)
DC Geared Motor
Torque ≥ 390 N-mm
Speed = 60 RPM

**Z-AXIS MOTOR CALCULATIONS (NEW – DC MOTOR)**

Total mass to be lifted
= 58.08 g

Total force
= 569.76 N

Torque required
= 0.04 N-m (40 N-mm)

Power at 60 RPM
≈ 0.25 W

**Motor Selection (Z-Axis)**
DC Geared Motor
Torque ≥ 40 N-mm
Speed = 60 RPM

Using the same calculation procedure, the new acrylic-based design requires slightly higher torque
At 60 RPM, required power is within DC geared motor capability
DC motors are suitable for X, Y, and Z axes
Design is safe with F.O.S = 1.5

**Adapter selection:**
Adapter required for dc motors with 60rpm = 12V.
Adapter used for motor driver used = 5V.