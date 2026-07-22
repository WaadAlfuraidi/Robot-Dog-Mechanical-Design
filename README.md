# Simple Robot Dog – Initial Mechanical Design

## Project Overview

This project presents the initial mechanical design of a simple quadruped robot dog. The purpose of the project is to understand the mechanical principles that allow a robot to stand, remain stable, and walk.

The design includes a rectangular body, four articulated legs, eight total degrees of freedom, high-torque servo motors, a preliminary torque calculation, a stability analysis, a proposed crawl gait, and a list of expected mechanical challenges.

The 3D model was created using **Tinkercad**.

---

## Project Objectives

- Design the body and mechanical frame of a simple robot dog.
- Design four legs with hip and knee joints.
- Determine the number of joints and degrees of freedom.
- Select suitable motors for the joints.
- Calculate the preliminary torque required for one hip joint.
- Study the robot’s stability and center of gravity.
- Propose a stable walking method.
- Identify expected mechanical problems and suitable solutions.

---

## 3D Design

The initial 3D model was created in Tinkercad. It includes:

- A rectangular main body
- A robot head
- Four legs
- Upper and lower leg segments
- Hip and knee joint locations
- Four flat feet
- A simple tail

### Tinkercad View 1

![Robot Dog Tinkercad View 1](tinkercad_view_1.png)

### Tinkercad View 2

![Robot Dog Tinkercad View 2](tinkercad_view_2.png)

---

## Body and Frame Specifications

| Item | Value |
|---|---:|
| Body length | 260 mm |
| Body width | 140 mm |
| Body height | 80 mm |
| Upper leg length | 100 mm |
| Lower leg length | 100 mm |
| Estimated robot mass | 2.4 kg |

The main proposed material for the prototype is **3D-printed PLA plastic** because it is lightweight, inexpensive, and easy to manufacture. Aluminum supports may be added around the joints if greater rigidity is required.

---

## Leg Design and Degrees of Freedom

Each leg consists of:

- An upper leg segment
- A lower leg segment
- A hip joint
- A knee joint
- A flat foot

The hip joint moves the leg forward and backward, while the knee joint bends and extends the leg.

Each leg has **2 degrees of freedom**:

- DOF 1: Hip rotation
- DOF 2: Knee rotation

The total number of degrees of freedom is:

```text
4 legs × 2 DOF = 8 total DOF
```

---

## Motor Selection

High-torque metal-gear servo motors were selected because they provide accurate joint-angle control and can hold the joint in position.

| Joint | Motor Type | Recommended Torque | Quantity |
|---|---|---:|---:|
| Hip | High-Torque Servo | 25 kg·cm or higher | 4 |
| Knee | Metal-Gear Servo | 20–25 kg·cm | 4 |

A total of **8 servo motors** is required for the complete design.

Motor selection should not be based only on ideal calculations. The weight of the leg, acceleration during movement, friction, and an appropriate safety factor must also be considered.

---

## Preliminary Torque Calculation

The preliminary torque is calculated for one hip joint.

### Assumptions

- Estimated robot mass: 2.4 kg
- Two legs support the robot during the conservative walking condition
- Gravitational acceleration: 9.81 m/s²
- Distance from the joint axis to the load point: 0.10 m
- Safety factor: 2

### Force on One Supporting Leg

```text
F = (m × g) ÷ 2
F = (2.4 × 9.81) ÷ 2
F = 11.77 N
```

### Static Torque

```text
τ = F × r
τ = 11.77 × 0.10
τ = 1.18 N·m
```

### Design Torque with Safety Factor

```text
Design torque = 1.18 × 2
Design torque = 2.35 N·m
Design torque ≈ 24.0 kg·cm
```

### Recommended Selection

A high-torque metal-gear servo motor rated at **25 kg·cm or higher** is recommended for the hip joint.

This calculation is an initial estimate. The torque must be recalculated using the actual weight and dimensions when the physical prototype is built.

---

## Stability and Center of Gravity

The battery and control unit should be installed near the center of the body and as low as possible to reduce the center of gravity.

The robot remains stable when its center of gravity stays inside the support polygon formed by the feet that are touching the ground.

Stability can be improved by:

- Keeping the body low
- Distributing the mass evenly
- Positioning heavy components near the center
- Using sufficiently wide leg spacing
- Using flat feet with good ground contact

---

## Proposed Walking Method

The robot uses a stable **crawl gait**. Only one leg moves during each step, while the other three legs remain on the ground.

The proposed movement sequence is:

1. Front left leg
2. Rear right leg
3. Front right leg
4. Rear left leg

This method improves stability and reduces the probability of the robot tipping over.

---

## Expected Mechanical Problems and Solutions

| Problem | Proposed Solution |
|---|---|
| Insufficient motor torque | Use a higher-torque servo and include a safety factor |
| Robot tipping over | Lower the center of gravity and widen the leg base |
| Foot slipping | Add a rubber surface under each foot |
| Joint backlash | Use tight shafts and secure mechanical connections |
| Poor alignment | Use accurate mounting guides and templates |
| Motor overheating | Reduce the load and speed and include rest periods |
| Tangled wires | Route and secure the wires inside the body |

---

## Software and Tools

- **Tinkercad** – 3D mechanical design
- **Microsoft Word** – Report preparation
- **GitHub** – Project documentation and submission

---

## Repository Structure

```text
robot-dog-mechanical-design/
│
├── README.md
├── Robot_Dog_Mechanical_Design_Report.pdf
├── robot_dog_tinkercad_ready.stl
├── tinkercad_view_1.png
└── tinkercad_view_2.png
```

---

## Project Files

- `Robot_Dog_Mechanical_Design_Report.pdf`  
  Complete English mechanical design report.

- `robot_dog_tinkercad_ready.stl`  
  Three-dimensional model of the robot dog.

- `tinkercad_view_1.png`  
  First Tinkercad view of the design.

- `tinkercad_view_2.png`  
  Second Tinkercad view of the design.

---

## Conclusion

The proposed design satisfies the main requirements of the mechanical engineering task. It includes a clear body structure, four articulated legs, eight degrees of freedom, suitable motor selection, an initial torque calculation, stability and center-of-gravity analysis, a stable walking method, and solutions for expected mechanical problems.

The design can be improved in future versions after testing a physical prototype and measuring the actual weight, dimensions, joint friction, and motor performance.

---

## Submission

This project was completed as part of the **Smart Methods Summer Training 2026**.
