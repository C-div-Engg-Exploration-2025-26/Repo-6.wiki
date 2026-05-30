## PUGH CHART

| Design Objectives | Weights | Design 1 | Design 2 (Datum) | Design 3 | Design 4 | Design 5 |
|-------------------|---------|----------|------------------|----------|----------|----------|
| Safety | 9 | -- | datum | + | + | - |
| Ease of Use | 7 | ++ | datum | ++ | - | + |
| Portability | 5 | 0 | datum | -- | ++ | + |
| Use of Standard Parts | 6 | 0 | datum | - | + | + |
| Cost | 6 | 0 | datum | ++ | + | 0 |
| Stability | 6 | ++ | datum | ++ | ++ | ++ |
| Load Capacity | 5 | + | datum | ++ | - | ++ |
| Energy Efficiency | 7 | + | datum | + | + | - |
| Durability | 8 | - | datum | 0 | - | + |
| Ease of Control | 4 | - | datum | + | - | - |
| Score (+) | | 38 | 0 | 68 | 50 | 49 |
| Score (-) | | -30 | 0 | -16 | -24 | -11 |
| Total Score | | 8 | 0 | 52 | 26 | 38 |

## Justification for the Scores Given

| Design No. | Objective | Score | Justification for the Score |
|------------|-----------|-------|-----------------------------|
| 1 | Stability | 6 | Good grip from multiple contact points but high centre of gravity and weight concentration. |
| 1 | Load Capacity | 5 | Limited by leg strength/joint torque; risk of falls on inclines. |
| 1 | Energy Efficiency | 7 | Moderate; uses several motors but can pause limbs efficiently. |
| 1 | Durability | 8 | Robust linkages and fewer exposed parts on ground contact. |
| 1 | Ease of Control | 4 | Complex inverse kinematics for leg placement on stairs. |
| 2 | Stability | - | - |
| 2 | Load Capacity | - | - |
| 2 | Energy Efficiency | - | - |
| 2 | Durability | - | - |
| 2 | Ease of Control | - | - |
| 3 | Stability | 8 | Tracks provide large contact area, low CG, and minimal rocking. |
| 3 | Load Capacity | 7 | Tracks distribute load evenly and can carry heavier payloads. |
| 3 | Energy Efficiency | 5 | Tracks have high friction/rolling resistance; motors work harder on stairs. |
| 3 | Durability | 6 | Tracks can wear or jam at edges. |
| 3 | Ease of Control | 5 | Straightforward drive, but stair mode may need sensor support. |
| 4 | Stability | 5 | Poor on stairs; alternating risks imbalance if one limb misses a step. |
| 4 | Load Capacity | 5 | Limited by individual leg torque; payload may cause sagging. |
| 4 | Energy Efficiency | 8 | High potential; fewer motors if hybrid, or efficient static poses. |
| 4 | Durability | 7 | Legs can absorb shocks, but joints are vulnerable to overload or debris. |
| 4 | Ease of Control | 7 | Easier if using simple patterns. |
| 5 | Stability | 8 | Large continuous track contact area provides maximum grip and distributes weight. |
| 5 | Load Capacity | 8 | Tracks handle heavy payloads well without shifting CG dramatically. |
| 5 | Energy Efficiency | 4 | High friction from tracks causes rolling/sliding resistance on stairs. |
| 5 | Durability | 7 | Robust frame and tracks resist impacts, but tracks can wear out or stretch. |
| 5 | Ease of Control | 6 | Relatively simple, but may require minor speed adjustments. |

## SELECTED DESIGN
<img width="516" height="944" alt="WhatsApp Image 2026-05-30 at 11 39 34 PM" src="https://github.com/user-attachments/assets/23122e11-1b54-427b-a6ef-03fd5991ae28" />

## PRODUCT ARCHITECTURE

The Step Climbing Robot consists of the following major subsystems:

1. Power Supply System
   - 12V Li-ion Battery
   - Power Distribution

2. Control System
   - ESP32 Microcontroller
   - Bluetooth Communication

3. Motor Drive System
   - L298N Motor Drivers
   - DC Geared Motors

4. Mobility System
   - Step Climbing Wheels
   - Wheel Axles
   - Differential Drive Mechanism

5. Structural System
   - Acrylic Chassis
   - Motor Mounts
   - Fasteners and Supports

```text
                    USER
                      │
                      ▼
              Bluetooth Control
                      │
                      ▼
                   ESP32
                      │
        ┌─────────────┴─────────────┐
        │                           │
        ▼                           ▼
  Left L298N Driver         Right L298N Driver
        │                           │
        ▼                           ▼
   Left DC Motor             Right DC Motor
        │                           │
        └─────────────┬─────────────┘
                      │
                      ▼
          Step Climbing Wheels
                      │
                      ▼
            Stair Climbing Motion


              12V Li-ion Battery
                      │
                      ▼
         ESP32 + Motor Drivers
```

## FUNCTION CLUSTERING

<img width="912" height="576" alt="WhatsApp Image 2026-05-30 at 8 59 28 PM" src="https://github.com/user-attachments/assets/4d00fc54-b7e0-47f6-a3a7-5a9236dbc852" />

## Subsystem List

| SL. No. | Subsystem |
|----------|-----------|
| 1 | Step Climbing Wheels |
| 2 | Mechanical Chassis |
| 3 | Power System |
| 4 | Control System (ESP32 & Motor Drivers) |
| 5 | Motor and Drive System |

## Interaction Details

### Subsystem 1 : Step Climbing Wheels

| Interaction Type | Mechanical Chassis | Motor and Drive System |
|------------------|-------------------|-----------------------|
| Spatial | + | + |
| Data | - | - |
| Material | + | + |

### Subsystem 2 : Mechanical Chassis

| Interaction Type | Step Climbing Wheels | Power System |
|------------------|---------------------|-------------|
| Spatial | + | + |
| Data | - | - |
| Material | + | + |

### Subsystem 3 : Power System

| Interaction Type | Mechanical Chassis | Control System |
|------------------|-------------------|---------------|
| Spatial | + | + |
| Data | + | + |
| Material | - | - |

### Subsystem 4 : Control System

| Interaction Type | Power System | Motor and Drive System |
|------------------|-------------|-----------------------|
| Spatial | + | + |
| Data | + | + |
| Material | - | - |

### Subsystem 5 : Motor and Drive System

| Interaction Type | Control System | Step Climbing Wheels |
|------------------|---------------|---------------------|
| Spatial | + | + |
| Data | + | - |
| Material | - | + |