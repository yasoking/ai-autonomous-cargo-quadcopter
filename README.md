
# AI-Based Autonomous Cargo Quadcopter

### TEKNOFEST 2026 | UAV Engineering | Mechanical Design | Computer Vision | Flight Testing

![TEKNOFEST](https://img.shields.io/badge/TEKNOFEST-2026-7B2CBF)
![SOLIDWORKS](https://img.shields.io/badge/SOLIDWORKS-CAD-red)
![CFD](https://img.shields.io/badge/CFD-Flow%20Simulation-blue)
![Python](https://img.shields.io/badge/Python-Programming-3776AB)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![Pixhawk](https://img.shields.io/badge/Pixhawk-Flight%20Control-orange)
![Status](https://img.shields.io/badge/Status-Physical%20Prototype-success)

---

## 1. Project Overview

The **AI-Based Autonomous Cargo Quadcopter** is a multidisciplinary unmanned aerial vehicle (UAV) engineering project developed for **TEKNOFEST 2026**.

The project combines mechanical design, CAD modeling, aerodynamic simulation, carbon-fiber manufacturing, embedded electronics, flight control, and computer vision.

The primary mission concept involves recognizing geometric ground targets and performing corresponding cargo delivery operations.

Unlike a purely conceptual project, the system progressed through physical manufacturing, hardware integration, prototype assembly, and flight testing.

**Competition outcome:** Advanced to the practical competition stage but did not qualify as a finalist.

### UAV CAD Visualization

![SOLIDWORKS UAV Render](images/solidworks-render.jpg)

---

## 2. Project Development Status

| Development Stage | Status |
|---|---|
| Technical proposal | Accepted |
| Mechanical design | Completed |
| CAD modeling | Completed |
| Aerodynamic simulation | Conducted |
| Carbon-fiber manufacturing | Conducted |
| Hardware integration | Conducted |
| Physical prototype | Built |
| Flight testing | Conducted |
| TEKNOFEST practical stage | Reached |
| Finalist qualification | Not achieved |

**Important:** The physical prototype and flight testing are documented. Full end-to-end autonomous target recognition, payload release, and retrieval performance should not be inferred solely from the flight footage.

---

## 3. Project Objectives

The engineering objectives included:

- Develop a lightweight quadcopter capable of transporting mission-specific payloads.
- Design and integrate a functional mechanical airframe.
- Use computer vision to recognize geometric ground targets.
- Connect target classification with mission decision-making.
- Develop a selective cargo delivery concept.
- Investigate payload retrieval functionality.
- Evaluate aerodynamic and structural design considerations.
- Manufacture and assemble the UAV prototype.
- Perform initial flight testing and iterative troubleshooting.

---

## 4. System Architecture

The intended autonomous mission architecture is:

```mermaid
flowchart TD
    A[Downward-Facing Camera] --> B[Image Acquisition]
    B --> C[Computer Vision Processing]
    C --> D[Geometric Target Classification]
    D --> E[Mission Decision Logic]
    E --> F[Flight Controller]
    E --> G[Payload Release Mechanism]
    F --> H[Navigation and Stabilization]
    G --> I[Payload Delivery]
```

This diagram illustrates the intended functional architecture. Not every autonomous operation is independently validated by the material currently published in this repository.

---

## 5. Mechanical Design and CAD Engineering

Mechanical engineering was a major component of the project.

The development process involved:

- Three-dimensional modeling in SOLIDWORKS
- Quadcopter airframe design
- Mechanical assembly development
- Payload compartment integration
- Landing gear design
- Flight controller and electronics mounting
- Motor and propeller integration
- Mechanical clearance evaluation
- Weight distribution assessment
- Manufacturing and assembly preparation

### Engineering Considerations

The design process considered several important UAV constraints:

| Parameter | Engineering Importance |
|---|---|
| Total aircraft mass | Determines propulsion and energy requirements |
| Structural rigidity | Influences mechanical integrity and vibration |
| Center of gravity | Affects flight stability and control |
| Payload capacity | Determines mission capability |
| Component placement | Influences maintainability and assembly |
| Landing gear | Protects components during ground operations |
| Vibrations | Can affect onboard sensors and flight control |

### SOLIDWORKS Assembly

![UAV CAD Assembly](images/solidworks-render.jpg)

### Mechanical Prototype

![Initial Mechanical Prototype](manufacturing/plastic-prototype.jpg)

---

## 6. CFD and Aerodynamic Simulation

Computational fluid dynamics (CFD) studies were conducted to visualize airflow behavior around the UAV geometry.

The simulation work included:

- Airflow visualization
- Velocity contour analysis
- Flow trajectory inspection
- Local flow-field evaluation
- Investigation of aerodynamic interactions with the airframe

### Flow Trajectories

![CFD Flow Trajectories](simulations/cfd-flow-trajectories.jpg)

### Velocity Contours

![CFD Velocity Contours](simulations/cfd-velocity-contours.jpg)

### Vertical Velocity Distribution

![CFD Vertical Velocity](simulations/cfd-vertical-velocity.jpg)

These simulation figures document numerical visualization studies. Quantitative aerodynamic conclusions require the corresponding simulation conditions, mesh information, boundary conditions, and validation data.

---

## 7. Carbon-Fiber Manufacturing

A major engineering component involved manufacturing and preparing structural components for the physical UAV.

The manufacturing activities included:

- Carbon-fiber plate preparation
- Structural component layout
- CNC machining
- Carbon-fiber component fabrication
- Mechanical finishing
- Component inspection
- Mechanical assembly

### Carbon-Fiber Plate Preparation

![Carbon Fiber Manufacturing Fixture](manufacturing/carbon-fiber-fixture.jpeg)

### CNC Machining

![CNC Machining](manufacturing/cnc-machining.jpg)

### Manufactured Carbon-Fiber Arm

![Manufactured Carbon Fiber Arm](manufacturing/manufactured-carbon-fiber-arm.jpeg)

### Manufacturing Demonstration

**[Watch Carbon-Fiber Cutting Video](manufacturing/carbon-fiber-laser-cutting.mp4)**

The video documents part of the manufacturing process used during the project's development.

---

## 8. Electrical and Hardware Integration

The UAV hardware architecture combines propulsion, flight-control electronics, electrical power, communication, and mechanical components.

### Main Hardware Subsystems

| Subsystem | Function |
|---|---|
| Quadcopter frame | Main structural platform |
| Brushless motors | Generate thrust |
| Electronic speed controllers | Regulate motor operation |
| Flight controller | Stabilization and flight control |
| Battery | Main electrical power source |
| GPS and telemetry | Navigation and communication |
| Camera system | Ground target observation |
| Payload mechanism | Cargo carrying and release concept |

### Hardware Integration

![Electronics Integration](manufacturing/electronics-integration.jpg)

### Components and Assembly Preparation

![Hardware Components](manufacturing/hardware-components.jpg)

![Hardware Assembly](images/hardware-assembly.jpg)

### Integrated System

![System Integration](images/system-integration.jpg)

---

## 9. Computer Vision and Autonomous Mission Concept

The proposed autonomous mission uses a downward-facing camera and computer vision to detect geometric ground targets.

The intended workflow consists of:

1. Acquiring camera images.
2. Processing the image using computer vision.
3. Detecting and classifying geometric shapes.
4. Identifying the corresponding mission requirement.
5. Selecting the appropriate cargo operation.
6. Coordinating the mission with the UAV control system.

### Development Technologies

- Python
- OpenCV
- Geometric shape recognition
- Image processing
- Mission decision logic
- UAV flight controller integration

**Validation note:** This repository documents the development concept and associated engineering work. The available material should not be interpreted as proof of completed autonomous target recognition or fully autonomous payload retrieval.

---

## 10. Flight Control and System Integration

Flight-control development involved configuring and integrating the quadcopter's propulsion, stabilization, and supporting electronic systems.

Key engineering activities included:

- Flight controller integration
- Motor and ESC configuration
- Sensor-based stabilization
- PID control considerations
- Electrical system integration
- Mechanical vibration troubleshooting
- Flight test preparation
- Iterative prototype evaluation

The project provided practical experience in integrating mechanical and embedded systems into a physical UAV platform.

---

## 11. Testing and Validation

The project underwent physical testing during prototype development and competition preparation.

### 11.1 Ground Testing

Initial ground-level activities included hardware inspections, mechanical checks, and system integration testing.

![Prototype Ground Testing](testing/prototype-ground-testing.jpg)

### 11.2 Electronic Inspection

Electronics and components were inspected during prototype development and troubleshooting.

![Microscope Inspection](testing/microscope-inspection.jpg)

### 11.3 Thermal Inspection

Thermal inspection was included among the hardware evaluation activities.

![Thermal Inspection](testing/thermal-inspection.jpg)

### 11.4 Initial Indoor Flight Testing

Initial flight tests were performed inside an indoor sports hall before progressing to outdoor testing.

The indoor tests supported preliminary evaluation of:

- Takeoff behavior
- Initial controllability
- Flight stabilization
- Propulsion response
- Landing behavior
- Flight-test risk management

**[Watch Indoor Flight Test](https://photos.app.goo.gl/QmeYtke3arJPdGE58)**

### 11.5 Outdoor Flight Testing

The team subsequently conducted outdoor flight testing at a football stadium in Karabük, Türkiye.

The outdoor tests provided an opportunity to evaluate flight behavior in a less constrained environment.

![Outdoor Flight Testing](testing/outdoor-flight-testing.heic)

![Team Field Testing](testing/team-field-testing.jpg)

**[Watch Outdoor Flight Test](https://photos.app.goo.gl/wxrkuqn2UxvgcMs56)**

### 11.6 Project Video

A longer project demonstration is available on YouTube.

[![Watch UAV Project Demonstration](https://img.youtube.com/vi/bYmGhXo6PuE/hqdefault.jpg)](https://www.youtube.com/watch?v=bYmGhXo6PuE)

**[Watch Full Project Video on YouTube](https://www.youtube.com/watch?v=bYmGhXo6PuE)**

---

## 12. Engineering Challenges

The development process involved several engineering challenges commonly encountered in UAV prototyping.

### Mechanical Vibration

Motor and propeller operation introduced vibration considerations relevant to structural rigidity and flight controller performance.

### Weight Distribution

Component placement required balancing propulsion, battery, avionics, structural members, and payload requirements.

### Mechanical Integration

The final airframe needed sufficient accessibility and suitable mounting arrangements for electrical and mechanical components.

### Manufacturing Constraints

Manufacturing and assembly introduced practical tolerances, alignment issues, and fabrication considerations beyond the CAD environment.

### Testing and Iteration

Physical testing highlighted the importance of repeated verification and troubleshooting throughout prototype development.

---

## 13. My Engineering Contributions

**Role: Mechanical Design and UAV Development**

My main responsibilities focused on mechanical engineering and physical prototype development.

### Mechanical Design

- Airframe CAD modeling and mechanical assembly
- Mechanical integration of components
- Payload mechanism development
- Landing gear and structural mounting considerations
- Weight distribution and mechanical troubleshooting

### Simulation and Engineering Analysis

- Aerodynamic simulation and flow visualization
- Mechanical design assessment
- Structural engineering considerations
- Evaluation of practical integration challenges

### Manufacturing and Testing

- Manufacturing preparation and component fabrication
- Carbon-fiber structural component work
- Prototype assembly
- Hardware integration support
- Participation in flight testing
- Engineering troubleshooting and iterative refinement

The project was developed collaboratively by a university engineering team.

---

## 14. Tools and Technologies

| Category | Tools and Technologies |
|---|---|
| CAD | SOLIDWORKS |
| Aerodynamic simulation | SOLIDWORKS Flow Simulation |
| Mechanical engineering | Airframe design, structural integration |
| Programming | Python |
| Computer vision | OpenCV |
| Flight control | Pixhawk ecosystem |
| Ground control | Mission Planner / QGroundControl |
| Electronics | Embedded and electrical integration |
| Manufacturing | Carbon-fiber fabrication, CNC machining |
| Documentation | Git, GitHub |

---

## 15. Project Gallery

### UAV Design

![UAV SolidWorks Render](images/solidworks-render.jpg)

### System Integration

![Integrated Hardware](images/system-integration.jpg)

### Manufacturing

![Carbon Fiber Structural Component](manufacturing/manufactured-carbon-fiber-arm.jpeg)

### Aerodynamic Simulation

![CFD Results](simulations/cfd-flow-trajectories.jpg)

### Prototype Testing

![Drone Ground Test](testing/prototype-ground-testing.jpg)

### Team Development

![Engineering Team](images/team-development.jpg)

---

## 16. Repository Structure

```text
ai-autonomous-cargo-quadcopter/
│
├── cad/
│   └── .gitkeep
│
├── images/
│   ├── engineering-development.heic
│   ├── hardware-assembly.jpg
│   ├── solidworks-render.jpg
│   ├── system-integration.jpg
│   └── team-development.jpg
│
├── manufacturing/
│   ├── carbon-fiber-fixture.jpeg
│   ├── carbon-fiber-laser-cutting.mp4
│   ├── cnc-control-panel.heic
│   ├── cnc-machine.heic
│   ├── cnc-machining.jpg
│   ├── electronics-integration.jpg
│   ├── hardware-components.jpg
│   ├── machining-tools.heic
│   ├── manufactured-carbon-fiber-arm.jpeg
│   ├── plastic-prototype.jpg
│   └── using-sandpaper-machine
│
├── media/
│   └── flight-test-01.mp4
│
├── simulations/
│   ├── cfd-flow-trajectories.jpg
│   ├── cfd-velocity-contours.jpg
│   └── cfd-vertical-velocity.jpg
│
├── testing/
│   ├── microscope-inspection.jpg
│   ├── outdoor-flight-testing.heic
│   ├── prototype-ground-testing.jpg
│   ├── team-field-testing.jpg
│   └── thermal-inspection.jpg
│
└── README.md
```

**Repository notes:**

- The `cad/` folder currently contains a placeholder.
- The `media/flight-test-01.mp4` file is currently a placeholder, not a playable flight video.
- Actual flight demonstrations are linked externally above.
- Some development photos use HEIC format, which may not preview consistently in GitHub browsers.

---

## 17. Engineering Skills Demonstrated

This project demonstrates practical experience in:

- UAV mechanical engineering
- Three-dimensional CAD design
- Quadcopter system integration
- CFD simulation
- Carbon-fiber manufacturing
- CNC machining
- Embedded hardware integration
- Mechanical troubleshooting
- Prototype development
- UAV flight testing
- Technical documentation
- Multidisciplinary engineering teamwork

---

## 18. Project Outcome

The team successfully progressed from the initial engineering proposal to physical UAV development and practical-stage participation in TEKNOFEST 2026.

The project included mechanical design, simulation, manufacturing, electronics integration, and flight testing.

Although the team did not qualify for the final competition stage, the project provided valuable experience in the practical engineering challenges involved in developing a UAV system.

It also strengthened capabilities in mechanical design, rapid prototyping, systems engineering, and UAV testing.

---

## 19. Team and Acknowledgments

Developed as part of **WD Drone**, a university engineering team participating in TEKNOFEST 2026.

The project involved collaborative work across mechanical engineering, electronics, flight control, computer vision, and system integration.

---

## 20. Author

**Yaser Raslan**  
Mechatronics Engineer

**Specializations:** UAV Design, Mechanical Engineering, SOLIDWORKS, CFD, Robotics, Automation

- [GitHub Profile](https://github.com/yasoking)
- [LinkedIn](https://www.linkedin.com/in/yaso-raslan-b913b6255/)
- [Project Repository](https://github.com/yasoking/ai-autonomous-cargo-quadcopter)

---

## 21. Project Resources

| Resource | Link |
|---|---|
| Project repository | [GitHub](https://github.com/yasoking/ai-autonomous-cargo-quadcopter) |
| Indoor flight testing | [Google Photos](https://photos.app.goo.gl/QmeYtke3arJPdGE58) |
| Outdoor flight testing | [Google Photos](https://photos.app.goo.gl/wxrkuqn2UxvgcMs56) |
| Project video | [YouTube](https://www.youtube.com/watch?v=bYmGhXo6PuE) |
| Manufacturing footage | [Carbon-Fiber Cutting](manufacturing/carbon-fiber-laser-cutting.mp4) |

---

*This repository documents an engineering prototype and its development process. Described autonomous mission capabilities should be distinguished from features independently demonstrated through testing.*
