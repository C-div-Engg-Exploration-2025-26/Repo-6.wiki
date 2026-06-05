## 2D SKETCHES OF ALL PARTS

### Step-climbing wheel assembly

<img width="900" height="488" alt="PIC1" src="https://github.com/user-attachments/assets/e616c23f-1d55-4473-9577-487543f410fd" />

### Battery/electronics housing box

<img width="900" height="536" alt="PIC2" src="https://github.com/user-attachments/assets/7d81251f-a0fa-4df5-85e1-7781c4d65286" />

### WHEELS

<img width="1080" height="808" alt="c2" src="https://github.com/user-attachments/assets/f36be0e1-706c-4f07-b71d-77232d9ab8de" />


### Wheel support bracket/bearing Mount

<img width="900" height="540" alt="pic3" src="https://github.com/user-attachments/assets/deca148e-8be9-47f4-8f85-ff88dc12b5e2" />

### Shaft/axle rod

<img width="900" height="360" alt="pic4" src="https://github.com/user-attachments/assets/098dbbe7-c826-46f4-a1a0-ce91cad6ded6" />

### Clevis Link/Connecting Link

<img width="900" height="496" alt="pic5" src="https://github.com/user-attachments/assets/707d3591-1227-4c88-9ff8-cef04b42b4d4" />

### Space block/Mounting Block

<img width="900" height="516" alt="pic6" src="https://github.com/user-attachments/assets/5d0660c8-50f0-43a9-948b-6fa6028f70e4" />

### Main chassis plate

<img width="900" height="572" alt="pic7" src="https://github.com/user-attachments/assets/ecd6a534-d3f1-4a1d-be91-9c39f3826c9c" />

### Axle Rod

<img width="900" height="424" alt="pic8" src="https://github.com/user-attachments/assets/721b8a96-6539-4fdc-a9fd-3a4a1dc3be4c" />

### Side chassis Frame

<img width="900" height="516" alt="pic9" src="https://github.com/user-attachments/assets/142d5b18-d6fe-4be1-a311-3919859d6ec6" />

### complete Step-climbing robot assembly

<img width="900" height="560" alt="pic10" src="https://github.com/user-attachments/assets/9559434b-9a00-4897-940b-129f4a22cffe" />

## 3D MODELLING

### 3D PARTS

### step climbing wheel assembly

<img width="8090" height="2092" alt="3d1" src="https://github.com/user-attachments/assets/d2f1e2d8-8044-4620-825f-fd89b572bdb6" />

### battery/electronics housing box

<img width="824" height="1600" alt="3d 2" src="https://github.com/user-attachments/assets/8e288bd0-22b5-4f6a-ba5f-09ac88d53472" />

### base plate

<img width="827" height="1600" alt="3d3" src="https://github.com/user-attachments/assets/4273521f-f3c1-45d8-8826-20627448463e" />

### axle rod

<img width="826" height="1600" alt="3d 4" src="https://github.com/user-attachments/assets/8255e2ff-dfa6-425a-80f3-dee77c178f5e" />

### Clevis link/Connecting link

<img width="826" height="1600" alt="3d5" src="https://github.com/user-attachments/assets/92357203-ab0c-4297-8337-f92286e14639" />

### Space block/mounting block

<img width="824" height="1600" alt="3d6" src="https://github.com/user-attachments/assets/3d609845-31e0-4d21-914a-991ef879ae52" />

### axle rod

<img width="822" height="1600" alt="3d7" src="https://github.com/user-attachments/assets/03762663-ccfe-4846-997a-0f57ab754d87" />

### Wheel support Brackets/Bearing mount

<img width="1080" height="2096" alt="3d8" src="https://github.com/user-attachments/assets/7e9af0ee-b86a-44e7-9373-5337438f2b0e" />

### Side chassis panel

<img width="819" height="1600" alt="3d9" src="https://github.com/user-attachments/assets/07b864e1-b6f1-4523-82b6-4c80663b8d6c" />

### Front chassis panel/rear chassis panel

<img width="1080" height="2100" alt="3d10" src="https://github.com/user-attachments/assets/41b824e7-c9af-487e-bf36-ea2aa11209a5" />

### side chassis frame

<img width="1080" height="2096" alt="3d11" src="https://github.com/user-attachments/assets/5a84022d-5703-4834-bc72-8e1defff7e16" />

### side chassis panel

<img width="819" height="1600" alt="3d12" src="https://github.com/user-attachments/assets/89a32f34-3702-4445-8f18-dffaefd025a7" />

### stair profile side plate

<img width="1080" height="2100" alt="3d13" src="https://github.com/user-attachments/assets/cd606696-b290-4c9e-96bc-8a6507a8c85b" />

### step climbing test platform/stair assembly

<img width="822" height="1600" alt="3d14" src="https://github.com/user-attachments/assets/e2b22058-298b-44ef-80be-635d9980c8d5" />

### step-climbing robot chassis assembly

<img width="8118" height="1599" alt="3d15" src="https://github.com/user-attachments/assets/b78ba8de-149b-47e0-ae8c-24ab0e2c6fe6" />

## FLOWCHART

```mermaid
flowchart TD

A([Start]) --> B[Power ON]
B --> C[Initialize Arduino and Motor Drivers]
C --> D{Battery OK?}

D -- No --> E[Battery Low]
E --> F([Stop])

D -- Yes --> G[Start DC Motors]
G --> H[Move Robot Forward]

H --> I{Obstacle/Stair Detected?}

I -- No --> H

I -- Yes --> J[Position Wheels on Step]
J --> K[Rotate Step-Climbing Wheels]
K --> L[Lift Front Side of Robot]

L --> M{Rear Wheels Reach Step?}

M -- No --> K

M -- Yes --> N[Lift Rear Side of Robot]
N --> O[Robot Reaches Next Step]

O --> P{More Steps Remaining?}

P -- Yes --> J

P -- No --> Q[Move on Flat Surface]

Q --> R{Destination Reached?}

R -- No --> Q

R -- Yes --> S[Stop Motors]
S --> T([End])
```
## 6.5 Bill of Materials

| Sl.No | Part Name / Drawing | Name of Consumable | Specification | Qty |
|--------|--------------------|-------------------|--------------|-----|
| 1 | Chassis | Acrylic Sheet | 27008.39 mm², 4 mm thickness | 1 |
| 2 | Body (X-1) | Acrylic Sheet | 15000 mm², 4 mm thickness | 2 |
| 3 | Body (X-2) | Acrylic Sheet | 9940 mm², 4 mm thickness | 2 |
| 4 | Bottom (B-1) | Acrylic Sheet | 26508.40 mm², 4 mm thickness | 1 |
| 5 | L-Clamps | L-Clamps | 1/2 inch | 8 |
| 6 | Bolts | Nut-Bolts | 10 mm | 8 |
| 7 | Side-1 | Acrylic Sheet | 918.05 cm² | 2 |
| 8 | Side-2 | Acrylic Sheet | 254.44 cm² | 2 |
| 9 | Bottom | Acrylic Sheet | 150.79 cm² | 1 |
| 10 | Motor Connection | Zig-Zag Wheel | Standard Size | 4 |
| 11 | Motor Connection | C-Clamps | Standard Size | 4 |
| 12 | Chassis | Acrylic Sheet | 2900 mm² | 1 |
| 13 | Steps | Foam Sheet | 8 mm Thickness | 1 |
| 14 | Steps | Nails | Standard Size | 20 |
| 15 | Steps | Feviquick | 1 Tube | 1 |
| 16 | Steps | Hinges | Standard Size | 2 |
| 17 | Screw | Screw | 3 mm Diameter × 15 mm Length | 10 |




