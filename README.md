# 2-DOF Planar Robotic Arm

End-to-end design, manufacturing, and closed-loop PID control of a 2-DOF planar (R–R) robotic manipulator developed for **EMS511U – Robot Design and Mechatronics** at Queen Mary University of London.

![2-DOF Robotic Arm](media/assembled_robot.jpg)

## Overview
- **Kinematics:** Derived and numerically validated forward and inverse kinematics ($L_1 = 130\text{ mm}$, $L_2 = 105\text{ mm}$; reach: $25\text{–}235\text{ mm}$).
- **Mechanical Design:** Custom Fusion 360 CAD models featuring hexagonal lattice cutouts to minimize mass, 3D-printed in PLA on a Bambu Labs P1S ($0.16\text{ mm}$ layer height, $15\%$ sparse infill), and joined with $8\text{ mm}$ wooden dowels.
- **Control System:** Dual-channel discrete-time PID position controllers implemented in MATLAB/Simulink and deployed to an Arduino Mega 2560, driven manually via a dual-axis analog joystick.

## Repository Structure
- `cad/` – Fusion 360 CAD files, printable STLs, and engineering drawings.
- `simulink/` – Simulink models for forward/inverse kinematics and dual-channel discrete PID control.
- `docs/` – Full project report and presentations.
- `media/` – Assembly photos, wiring diagram, and PID tracking plots.

## Hardware & Bill of Materials

| Component | Specification | Qty |
| :--- | :--- | :---: |
| DC Geared Motors | EMG30 (12 V, 1.5 kg·cm, 170 RPM, built-in encoders) | 2 |
| Motor Driver | L298N Dual H-Bridge | 1 |
| Microcontroller | Arduino Mega 2560 | 1 |
| Input | Dual-axis analog joystick (10 kΩ potentiometers) | 1 |
| Power Supply | 12 V DC bench power supply (5 A) | 1 |
| Bearings | Rotary bearings (9 mm OD, 4 mm ID) | 2 |
| Resistors | 4.7 kΩ (encoder signal conditioning) | 4 |
| Structural Parts | 3D-printed PLA joints & mounts + 8 mm wooden dowels | 1 set |

**Estimated total cost:** ~£165

## Wiring Pinout

| Subsystem | Connection | Arduino Mega Pin |
| :--- | :--- | :--- |
| **Motor 1 (Joint 1)** | Encoder Purple / Blue | D3 / D2 |
| **Motor 2 (Joint 2)** | Encoder Purple / Blue | D18 / D19 |
| **L298N Driver** | ENA / IN1 / IN2 | Pin 9 / Pin 8 / Pin 7 |
| **L298N Driver** | ENB / IN3 / IN4 | Pin 10 / Pin 12 / Pin 13 |
| **Joystick** | X-axis / Y-axis | A0 / A1 |

## Kinematics
**Forward Kinematics:**
$$x = L_1\cos(\theta_1) + L_2\cos(\theta_1 + \theta_2)$$
$$y = L_1\sin(\theta_1) + L_2\sin(\theta_1 + \theta_2)$$

**Inverse Kinematics:**
$$\cos(\theta_2) = \frac{x^2 + y^2 - L_1^2 - L_2^2}{2L_1L_2}, \quad \theta_2 = \operatorname{atan2}(\pm\sqrt{1 - \cos^2(\theta_2)}, \cos(\theta_2))$$
$$\theta_1 = \operatorname{atan2}(y, x) - \operatorname{atan2}(L_2\sin(\theta_2), L_1 + L_2\cos(\theta_2))$$

*(Note: Singularities occur at $\theta_2 = 0^\circ$ and $\theta_2 = \pm 180^\circ$.)*

## PID Control Results
Both joints were tuned independently using a joystick-driven reference tracking test in Simulink:

| Joint | $K_p$ | $K_i$ | $K_d$ | Settling Time (s) | Overshoot (%) | Steady-State Error (rad) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Motor 1 (Base)** | 2.75 | 0.5 | 0.2 | 1.5 | 1.2% | 0.16 |
| **Motor 2 (Elbow)** | 2.6 | 0.4 | 0.1 | 2.2 | 3.2% | 0.10 |

## Future Improvements
- Reprint structural components in PETG or carbon-fiber filament for higher load capacity.
- Use a lighter motor on Joint 2 to reduce torque/inertia load on Motor 1.
- Integrate the Simulink inverse kinematics block directly into real-time joystick control.
- Upgrade to higher-resolution encoders and add an actuated gripper.

