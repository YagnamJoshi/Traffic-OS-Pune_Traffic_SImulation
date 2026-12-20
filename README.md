<div align="center">

# 🚦 TrafficOS Pune

### A Smart City Operating System Simulator

An interactive browser-based simulation that transforms operating system concepts into a virtual urban traffic network, demonstrating how processes, resources, scheduling and communication interact within a shared system.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## Overview

TrafficOS Pune is an educational operating system simulator that uses an urban traffic network as a visual analogy for computer system resource management.

Instead of demonstrating operating system algorithms independently, TrafficOS integrates process management, CPU scheduling, memory allocation, inter-process communication and deadlock handling into a shared interactive simulation.

The virtual city is inspired by Pune's road network and represents traffic junctions, vehicles and shared infrastructure as components of an operating system.

The project is implemented using vanilla JavaScript, HTML and CSS, without requiring a backend server or external application framework.

## Operating System Concepts

| Operating System Concept | TrafficOS Representation |
|---|---|
| Process | Traffic junction controller or system operation |
| CPU scheduling | Prioritization of competing processes |
| Memory allocation | Simulated allocation of system resources |
| Inter-process communication | Communication between junction controllers |
| Deadlock | Circular dependency involving shared signal locks |
| Priority preemption | Emergency vehicle prioritization |
| Fault handling | Junction controller failure and recovery |
| Process termination | Resource and lock release |

---

## Features

### Interactive Traffic Simulation

- Canvas-based virtual traffic network.
- Multiple Pune-inspired traffic junctions.
- Simulated cars, buses, autos and emergency vehicles.
- Adjustable simulation speed.
- Traffic congestion and emergency scenarios.
- Live simulation statistics.
- Event monitoring.

### Process Management

- Process creation and termination.
- Process control block representation.
- Process and thread management.
- Interactive priority adjustment.
- Process lifecycle visualization.
- Fault injection and recovery.
- Resource reclamation.

### CPU Scheduling

The simulator demonstrates multiple scheduling algorithms:

| Algorithm | Description |
|---|---|
| First Come First Served (FCFS) | Executes processes in arrival order |
| Round Robin (RR) | Distributes processing time using a time quantum |
| Priority Scheduling | Prioritizes processes according to their assigned priority |

Users can switch scheduling algorithms during the simulation and observe changes in execution behavior.

### Memory Management

Interactive memory allocation using:

- First Fit.
- Best Fit.
- Worst Fit.
- Memory allocation and deallocation.
- Memory fragmentation visualization.
- Memory compaction.
- Reserved resources for emergency operations.

### Inter-Process Communication

- Process-to-process message passing.
- Simulated message queues.
- Queue monitoring and control.
- Message delivery visualization.
- Emergency coordination.
- Communication backlog simulation.

### Deadlock Management

TrafficOS provides an interactive environment where simulated junction controllers compete for shared resources.

| Strategy | Implementation |
|---|---|
| Detection | Wait-for graph cycle detection and victim recovery |
| Prevention | Global resource ordering |
| Avoidance | Simplified pre-allocation cycle checking |

The avoidance implementation demonstrates the general principle of avoiding unsafe resource dependencies, rather than implementing the complete Banker's algorithm.

### Progressive Web Application

- Service worker integration.
- Offline-capable static application.
- PWA manifest.
- Browser-based deployment.
- No mandatory account or external API.

---

## System Architecture

```mermaid
flowchart TD
    A[User Interface] --> B[Application Controller]

    B --> C[Simulation Engine]

    C --> D[Traffic Manager]
    C --> E[Process Manager]
    C --> F[CPU Scheduler]
    C --> G[Memory Manager]
    C --> H[IPC Manager]
    C --> I[Deadlock Manager]

    D --> J[Shared Simulation State]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J

    J --> K[UI Renderer]
    J --> L[Event Console]
    J --> M[Statistics and Visualization]

    K --> A
```

### Architecture Principles

- Modular JavaScript components.
- Shared simulation state.
- Centralized simulation update loop.
- Separation of algorithm logic and user interface.
- Interactive visualization of system behavior.
- Client-side execution without a backend dependency.

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3 |
| Programming | Vanilla JavaScript |
| Visualization | HTML5 Canvas |
| Application Architecture | Modular ES modules |
| Offline Support | Service Worker, PWA |
| Deployment | GitHub Pages |
| CI/CD | GitHub Actions |
| Version Control | Git |

---

## Simulation Scenarios

### Normal Traffic

Demonstrates routine process execution, scheduling and resource allocation within the urban network.

### Rush Hour

Increases traffic density to demonstrate congestion, scheduling competition and resource pressure.

### Emergency Vehicle

Introduces high-priority emergency operations to demonstrate priority scheduling, resource reservation and inter-process coordination.

### System Fault

Simulates junction controller failures to demonstrate process recovery and resource management.

### Deadlock Scenario

Demonstrates circular resource dependencies and allows users to experiment with alternative deadlock-handling strategies.

---

## Project Structure

```text
TrafficOS-Pune/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── traffic-os-pune/
│   ├── index.html
│   ├── manifest.json
│   ├── service-worker.js
│   │
│   ├── css/
│   │   └── style.css
│   │
│   └── js/
│       ├── app.js
│       ├── state.js
│       ├── simulation.js
│       ├── traffic.js
│       ├── processManager.js
│       ├── processHub.js
│       ├── scheduler.js
│       ├── schedulerLab.js
│       ├── memoryManager.js
│       ├── memoryLab.js
│       ├── ipcManager.js
│       ├── ipcCenter.js
│       ├── deadlock.js
│       ├── deadlockCenter.js
│       ├── eventConsole.js
│       ├── osConcepts.js
│       ├── developer.js
│       └── ui.js
│
├── documents/
└── README.md
```

---

## Getting Started

TrafficOS Pune does not require a build process or a dedicated backend server.

### Clone the Repository

```bash
git clone https://github.com/YagnamJoshi/Traffic-OS-Pune_Traffic_SImulation.git
cd Traffic-OS-Pune_Traffic_SImulation/traffic-os-pune
```

### Start a Local Server

Using Python:

```bash
python -m http.server 8080
```

Open the application at:

```text
http://localhost:8080
```

Running through a local HTTP server is recommended for ES module loading and service worker functionality.

---

## Deployment

The repository contains a GitHub Actions workflow configured to deploy the `traffic-os-pune` application directory to GitHub Pages when changes are pushed to the `main` branch.

No compilation or application build process is required.

---

## Educational Applications

TrafficOS Pune can be used to explore:

- Operating system scheduling algorithms.
- Process management and lifecycle states.
- Resource allocation strategies.
- Memory fragmentation.
- Inter-process communication.
- Deadlock conditions and recovery.
- Priority preemption.
- Interactions between concurrent system components.

By combining multiple operating system concepts within a shared system, the project provides an alternative to isolated algorithm demonstrations.

---

## Technical Challenges

- Coordinating multiple simulation subsystems.
- Maintaining consistent shared application state.
- Implementing interactive scheduling and allocation algorithms.
- Simulating shared resource contention.
- Visualizing concurrent system behavior.
- Managing communication between simulated processes.
- Maintaining responsive browser-based rendering.
- Supporting offline application functionality.

---

## Known Limitations

- The traffic network is a simplified educational model inspired by Pune, not a real-time city traffic management system.
- Traffic routing uses breadth-first search rather than distance-optimized routing.
- Deadlock resource contention is limited to selected junction controllers.
- Deadlock avoidance uses simplified cycle checking rather than the complete Banker's algorithm.
- Some simulation behavior is intentionally simplified for educational clarity.
- Comprehensive automated algorithm and browser testing is a future improvement.

---

## Future Improvements

- Implement the complete Banker's algorithm.
- Introduce additional CPU scheduling algorithms.
- Add paging and virtual memory demonstrations.
- Improve road network routing.
- Expand resource allocation scenarios.
- Add interactive wait-for graph visualization.
- Improve process inspection tools.
- Add automated unit and integration tests.
- Develop guided exercises for operating system students.

---

## Developer

### Yagnam Joshi

B.Tech Computer Science and Engineering  
Specialization in Artificial Intelligence and Data Science

[GitHub](https://github.com/YagnamJoshi) ·
[LinkedIn](https://www.linkedin.com/in/yagnam-joshi-476a67413/)

## Disclaimer

TrafficOS Pune is an educational simulation and is not affiliated with any municipal traffic management authority.

The traffic network and operating system representations are simplified for demonstration and learning purposes.

## Licence

A software licence has not yet been assigned.

---

<div align="center">

**Learning operating systems through simulation.**

</div>