Concept evaluation and product architecture
# Task 2: Write Pugh chart for the 4 alternative designs shown in figures

| Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Power Supply | 8 | (++) | Datum | (+) | (++) | (++) |
| Control System | 9 | (+) | Datum | (-) | (++) | (+) |
| Detection / Sensing | 7 | 0 | Datum | (+) | 0 | (+) |
| Operations | 8 | (+) | Datum | (-) | (-) | (+) |
| Body/chassis | 6 | (-) | Datum | (++) | (-) | (-) |
| **Total +** | | **33** | | **27** | **34** | **32** |
| **Total -** | | **6** | | **17** | **20** | **12** |
| **Net Score** | | **27** | | **10** | **14** | **20** |

JUSTIFICATIONS FOR SCORE GIVEN
### Task 3: Justification for the scores given

| Objectives | Weights | Score Allocated | Justification for the Score |
| :--- | :---: | :---: | :--- |
| **Design 1** | | **27** | Uses Li-ion for power and Bluetooth for easy smartphone control. |
| Power Supply | 8 | | Plastic body keeps it lightweight |
| Control System | 9 | | |
| Detection / Sensing | 7 | | |
| Operations | 8 | | |
| Body / Chassis | 6 | | |
| --- | --- | --- | --- |
| **Design 2 (Datum)** | | | Stepper motors and Chain drive provide high torque |
| Power Supply | 8 | | ABS body is very strong for complex moves. |
| Control System | 9 | | |
| Detection / Sensing | 7 | | |
| Operations | 8 | | |
| Body / Chassis | 6 | | |
| --- | --- | --- | --- |
| **Design 3** | | **10** | Brushless motors make it very fast. 3D printing allows custom aerodynamic shapes. |
| Power Supply | 8 | | |
| Control System | 9 | | |
| Detection / Sensing | 7 | | |
| Operations | 8 | | |
| Body / Chassis | 6 | | |
| --- | --- | --- | --- |
| **Design 4** | | **14** | Metal frame makes it "unbreakable." DC motors and IR control make it the most budget friendly. |
| Power Supply | 8 | | |
| Control System | 9 | | |
| Detection / Sensing | 7 | | |
| Operations | 8 | | |
| Body / Chassis | 6 | | |
| --- | --- | --- | --- |
| **Design 5** | | **20** | USB power means no battery charging issues. RF remote gives a very long control range. |
| Power Supply | 8 | | |
| Control System | 9 | | |
| Detection / Sensing | 7 | | |
| Operations | 8 | | |
| Body / Chassis | 6 | | |

FUNCTIONAL CLUSTERING

# Functional Clustering: RC Mechanized Transformer Car

| 1. CONTROL SYSTEM | 2. POWER MANAGEMENT | 3. SENSOR SYSTEM | 4. MECHANICAL SYSTEM | 5. VISUAL & AUDIO FEEDBACK |
|---|---|---|---|---|
| **Central Unit & Comms** | **Power System** | **Awareness & Alert** | **Actuation & Drives** | **System Feedback** |
| Remote Command Signal Reception | Power Supply | Obstacle Detection | Hinge Rotation | LED Lights |
| Signal Decoding | Low Power Detection | Indication | Transformation of Motion | Sound Effects |
| Mode Switching | Voltage Regulation |  | Build Body | Mode Indicators |
| Signal Synchronization | Power Backup Control |  | Movement of the Car |  |
|  | Battery Management |  |  |  |

---

SUBSYSTEM LIST
### Activity 2.2 : Subsystem List

| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Control system |
| 2 | Power Management |
| 3 | Sensor system |
| 4 | Mechanical System |
| 5 | Visual & Audio Feedback |

INTERACTION BETWEEN SUBSYSTEMMS

# System Interaction Matrix – RC Mechanized Transformer Car

## Control System

| Parameter | Power Management | Sensor System | Mechanical System | Visual & Audio Feedback |
|-----------|-----------------|---------------|------------------|-------------------------|
| Spatial   | yes | yes | yes | - |
| Data      | yes | - | - | yes |
| Material  | - | - | - | - |

---

## Power Management

| Parameter | Control System | Sensor System | Mechanical System | Visual & Audio Feedback |
|-----------|---------------|---------------|------------------|-------------------------|
| Spatial   | - | - | yes | - |
| Data      | yes | yes | - | yes |
| Material  | - | - | - | - |

---

## Sensor System

| Parameter | Control System | Power Management | Mechanical System | Visual & Audio Feedback |
|-----------|---------------|-----------------|------------------|-------------------------|
| Spatial   | - | - | yes | - |
| Data      | data | yes | - | yes |
| Material  | - | - | - | - |

---

## Mechanical System

| Parameter | Control System | Sensor System | Power Management | Visual & Audio Feedback |
|-----------|---------------|--------------|-----------------|-------------------------|
| Spatial   | - | - | - | - |
| Data      | yes | yes | yes | yes |
| Material  | - | - | - | - |

---

## Visual & Audio Feedback

| Parameter | Control System | Sensor System | Mechanical System | Power Management |
|-----------|---------------|--------------|------------------|-----------------|
| Spatial   | - | - | yes | - |
| Data      | data | yes | - | yes |
| Material  | - | - | - | - |

<img width="1024" height="668" alt="image" src="https://github.com/user-attachments/assets/0e992499-c553-44f6-848a-d6ee69eab41b" />
