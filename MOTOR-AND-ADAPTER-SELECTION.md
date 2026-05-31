# Motor Sizing Calculations

## Total Mass Estimation

| Component | Estimated Mass (kg) |
|-----------|---------------------|
| Acrylic Chassis | 0.40 |
| 4 DC Motors | 0.28 |
| 4 Wheels | 0.32 |
| Electronics & Wiring | 0.10 |
| Fasteners & Supports | 0.05 |
| **Total Mass** | **1.15** |

Weight Force:

W = m × g

W = 1.15 × 9.81

W = 11.28 N

## Wheel Torque Calculation

Wheel Diameter = 0.08 m

Wheel Radius = 0.04 m

Torque = Force × Radius

Torque = 11.28 × 0.04

Torque = 0.45 N-m

## Factor of Safety

F.O.S = 1.5

Required Torque

= 0.45 × 1.5

= 0.68 N-m

## Motor Selection

Therefore, the selected 12V DC geared motors provide sufficient torque to move the robot and climb stairs.

# Power Supply Calculations

Current per Motor = 0.3 A

Total Motor Current

= 4 × 0.3

= 1.2 A

ESP32 Current

= 0.25 A

Motor Driver Current

= 0.10 A

Total Current

= 1.55 A

Power:

P = V × I

P = 12 × 1.55

P = 18.6 W

## Adapter Selection

Therefore, a 12V, 2A adapter is sufficient to operate the step climbing robot.