# Drone-Based Arrhythmia Assessment System (DBAAS)

**UAV Design | Medical Payload Integration | Autonomous Navigation**

## 1. Project Overview

The Drone-Based Arrhythmia Assessment System (DBAAS) is an engineering project focused on developing a UAV-based system for transporting medical assessment equipment.

The project explores UAV airframe design, payload accommodation, propulsion selection, flight-performance estimation and autonomous navigation.

## 2. Project Objectives

- Design a UAV capable of accommodating the intended medical payload.
- Develop a suitable airframe configuration.
- Establish the maximum take-off mass (MTOW).
- Evaluate motors, propellers, ESCs and battery selection.
- Estimate thrust requirements and flight endurance.
- Develop autonomous route-planning methods.
- Investigate obstacle avoidance and mission execution.

## 3. Current Design Configuration

| Parameter | Current design value |
|---|---:|
| Airframe | X-frame quadrotor |
| MTOW | 6.0 kg |
| Medical payload | 2.0 kg |
| Implied UAV mass including battery, excluding payload | 4.0 kg |
| Motors | 4 × 5008, 340 KV |
| ESC | 4-in-1, stated 70 A |
| Flight controller | MicoAir 743 V2 |
| Battery | 6S LiPo, 8000 mAh |
| Propeller diameter | 18 in |
| Reported total maximum thrust | 12 kgf |

**Performance note:** The 12 kgf total maximum thrust is currently a reported design figure, not independently validated test data. The resulting calculated thrust-to-weight ratio is 2.0 at 6.0 kg MTOW. Motor/propeller thrust, ESC rating interpretation and electrical compatibility require datasheet or controlled test verification.

## 4. Payload Specifications

- Payload mass: 2.0 kg.
- Payload enclosure dimensions: To be confirmed against the final design.
- Payload integration: UAV-mounted medical equipment compartment.

## 5. Autonomous Navigation

The project investigates autonomous route planning using:

- Theta* algorithm
- MKDD algorithm

These methods are considered for route generation and navigation planning.

## 6. Hardware and Software

**Hardware**
- UAV airframe and propulsion system
- Medical payload mounting
- Flight controller
- Battery and power distribution
- Navigation and sensing components

**Software and Tools**
- MATLAB
- ROS 2
- Gazebo
- ArduPilot
- Mission Planner

Only tools and components actually used in the relevant project stage should be identified as implemented.

## 7. Engineering Documentation

Detailed technical documentation, design calculations, diagrams and available simulation results are maintained in the repository. See the `Engineering_Analysis/` directory for weight estimation and preliminary propulsion sizing.

## 8. Project Status

Academic engineering capstone project – Work in progress. Component compatibility, flight endurance and maximum thrust remain subject to verification.

## 9. Author

**Shree Meenakshi V**  
Aeronautical Engineering  
Madras Institute of Technology, Anna University

**Areas of Interest:** UAV Systems, Aerospace Design, Aerodynamics, Autonomous Navigation and Flight Control.
