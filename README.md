
# AI-Based Autonomous Cargo Quadcopter

![TEKNOFEST](https://img.shields.io/badge/TEKNOFEST-2026-purple)
![SolidWorks](https://img.shields.io/badge/SolidWorks-CAD-red)
![Python](https://img.shields.io/badge/Python-Programming-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![Pixhawk](https://img.shields.io/badge/Pixhawk-Flight%20Control-orange)
![Status](https://img.shields.io/badge/Status-Physical%20Prototype-success)

## Project Overview

The AI-Based Autonomous Cargo Quadcopter is a UAV system developed for TEKNOFEST 2026, combining mechanical engineering, computer vision, embedded systems, and autonomous flight control.

The platform was designed to recognize geometric ground targets and perform mission-specific payload delivery based on target classification.

Unlike a purely conceptual design, this project progressed through physical manufacturing, system integration, flight testing, and practical competition participation.

---

## Competition Status

| Milestone | Status |
|---|---|
| Technical proposal | Accepted |
| Mechanical design | Completed |
| Physical prototype | Manufactured |
| System integration | Conducted |
| Flight testing | Conducted |
| Practical competition stage | Participated |
| Competition finalist | Not qualified |

---

## Project Objectives

- Develop a functional cargo transportation UAV.
- Integrate computer vision with UAV mission logic.
- Recognize geometric ground targets.
- Support selective payload delivery.
- Evaluate mechanical and flight performance through physical testing.
- Investigate payload retrieval functionality.

---

## System Architecture

```mermaid
flowchart TD
    A[Downward-Facing Camera] --> B[Image Processing]
    B --> C[Shape Classification]
    C --> D[Mission Decision Logic]
    D --> E[Flight Control System]
    D --> F[Payload Mechanism]
    E --> G[Mission Execution]
    F --> G
```

The diagram represents the intended functional architecture of the UAV.

---

## Mechanical Engineering

The mechanical development focused on the design and integration of a lightweight quadcopter platform capable of transporting mission-specific payloads.

### Engineering Scope

- Three-dimensional CAD modeling
- Airframe design and assembly
- Mechanical component integration
- Payload compartment design
- Landing gear development
- Component mounting
- Weight distribution assessment
- Manufacturing and assembly
- Prototype evaluation

### Design Considerations

- Structural rigidity
- Overall aircraft mass
- Payload capacity
- Mechanical vibration
- Component accessibility
- Center-of-gravity management
- Manufacturing feasibility

---

## Computer Vision

The proposed computer vision subsystem uses a downward-facing camera to identify geometric targets on the ground.

The intended processing pipeline includes:

- Image acquisition
- Image preprocessing
- Geometric shape detection
- Target classification
- Mission-specific decision logic

Computer vision output is intended to support the selection of the corresponding payload operation.

---

## Flight Control System

The UAV integrates a flight controller with propulsion, navigation, and onboard sensing components.

The flight-control development scope includes:

- Sensor-based stabilization
- PID-based flight control
- Flight controller configuration
- Navigation system integration
- Flight testing
- Flight performance evaluation

---

## Payload System

The payload subsystem was designed around two payload compartments and selective delivery requirements.

The mission concept includes:

- Target recognition
- Payload selection
- Payload release
- Investigation of payload retrieval

The repository does not currently provide independent validation of every autonomous mission function.

---

## Hardware Architecture

| Component | Function |
|---|---|
| Quadrotor airframe | Structural platform |
| Flight controller | Flight stabilization and control |
| Brushless motors | Propulsion |
| ESCs | Motor control |
| Battery | Electrical power |
| Camera | Ground target observation |
| GPS | Position estimation |
| Telemetry | Ground communication |
| Payload mechanism | Cargo transportation and delivery |

---

## Manufacturing and Prototyping

The project progressed beyond the initial design stage into physical prototype development.

The manufacturing process involved mechanical assembly, component installation, electrical integration, and preparation for flight testing.

Physical development provided practical experience in identifying integration challenges that cannot always be predicted during CAD modeling.

---

## Testing and Engineering Challenges

The prototype underwent physical testing during competition preparation.

Key engineering challenges included:

- Mechanical vibration
- Structural rigidity
- Weight management
- Flight stability
- Mechanical-electrical integration
- Payload mechanism reliability

Testing and iterative development provided practical experience in UAV troubleshooting and multidisciplinary system integration.

---

## My Engineering Contribution

My primary responsibility was the mechanical engineering development of the UAV.

My contributions included:

- Mechanical design and CAD modeling
- Airframe and component integration
- Payload system mechanical development
- Manufacturing and assembly
- Mechanical troubleshooting
- Weight optimization
- Participation in prototype testing

The project was developed collaboratively as part of a university engineering team.

---

## Tools and Technologies

| Category | Technologies |
|---|---|
| Mechanical Design | SOLIDWORKS |
| Computer Vision | OpenCV |
| Programming | Python |
| Flight Control | Pixhawk ecosystem |
| Ground Control | Mission Planner / QGroundControl |
| Engineering | Mechanical and embedded system integration |
| Version Control | Git and GitHub |

---

## Repository Structure

```text
ai-autonomous-cargo-quadcopter/
├── cad/
├── docs/
├── images/
├── manufacturing/
├── media/
├── simulations/
├── .gitignore
├── LICENSE
└── README.md
```

Engineering files, manufacturing photographs, demonstration videos, and technical documentation are organized according to their respective development areas.

Additional project documentation may be uploaded when available.

---

## Demonstration

Prototype development and demonstration materials are available in the repository's media and manufacturing directories.

---

## Engineering Skills Demonstrated

- UAV mechanical design
- Three-dimensional CAD modeling
- Multidisciplinary system integration
- Physical prototyping
- Mechanical troubleshooting
- Flight testing
- Engineering documentation
- Team-based product development

---

## Project Outcome

The team advanced to the practical stage of TEKNOFEST 2026 and developed a physical UAV prototype.

Although the project did not qualify for the final stage, it provided practical engineering experience across the complete development process, from mechanical design and manufacturing to system integration and flight testing.

---

## Author

**Yaser Raslan**

Mechatronics Engineering | UAV Design | Mechanical Engineering | Robotics

[GitHub Profile](https://github.com/yasoking)

## License

See [LICENSE](LICENSE).
