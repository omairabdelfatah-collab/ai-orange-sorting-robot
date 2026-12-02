# 🍊 AI-Based Orange Sorting Robotic Arm

<p align="center">
  <strong>A ROS 2-Based Robotic System for Intelligent Orange Sorting</strong>
</p>
## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Technologies & Tools](#-technologies--tools)
- [My Role & Technical Contributions](#-my-role--technical-contributions)
- [System Architecture](#-system-architecture)
- [Robot Operation Sequence](#-robot-operation-sequence)
- [Project Demo](#-project-demo)
- [Team Collaboration](#-team-collaboration)
- [Original Team Repository](#-original-team-repository)
- [About Me](#-about-me)
## 📌 Project Overview

The AI-Based Orange Sorting Robotic Arm is a collaborative graduation project developed by a team of 10 Mechatronics and Robotics Engineering students.

The project aims to develop an automated robotic system capable of identifying, picking, and sorting oranges using Artificial Intelligence, Computer Vision, and robotic manipulation.

The system integrates mechanical design, electronics, software development, and robotic simulation into one integrated solution.
## 📸 Robot Operation Sequence

The following images illustrate the main stages of the robotic arm operation:

| Home Position | Moving to Target |
|:---:|:---:|
| ![Home Position](1_home_position.jpg) | ![Moving to Target](2_moving_to_target.jpg) |

| Gripping | Ripe Orange Detection |
|:---:|:---:|
| ![Gripping](3_gripping.jpg) | ![Ripe Orange](4_ripe_orange.jpg) |

| Placing Orange | Returning Home |
|:---:|:---:|
| ![Placing Orange](5_place_orange.jpg) | ![Returning Home](6_back_to_home.jpg) |

## 🎥 Project Demo

Watch the robotic arm performing the orange sorting process:

[![Robot Arm Demo](https://img.youtube.com/vi/ujlwI9lmM6A/0.jpg)](https://www.youtube.com/watch?v=ujlwI9lmM6A)

[Watch the full video on YouTube](https://www.youtube.com/watch?v=ujlwI9lmM6A)

## 🎯 Project Objectives

- Design and develop a 4-DOF robotic arm.
- Implement an intelligent orange identification and sorting process.
- Integrate the robotic system using ROS 2.
- Develop a simulation environment for testing and visualization.
- Connect the robot model with simulation and visualization tools.

## 🛠️ Technologies & Tools

| Category            | Technologies      |
| ------------------- | ----------------- |
| Robotics Middleware | ROS 2             |
| Programming         | Python, C++       |
| Robot Description   | URDF              |
| Simulation          | Gazebo            |
| Visualization       | RViz              |
| Robot Communication | TF, ROS 2 Topics  |
| Robot Control       | ROS 2 Controllers |
| Mechanical Design   | SolidWorks        |

## 👨‍💻 My Role & Technical Contributions

**Role: Robotics Software Development – ROS 2, Simulation & Visualization**

As a member of the development team, my primary focus was the robotics software and simulation side of the project.

### 1. Robot Description & URDF Integration

- Worked on building and configuring the robot description using URDF.
- Integrated the robot model into the ROS 2 environment.
- Worked on the robot's structure and link relationships.

### 2. Gazebo Simulation

- Worked on integrating the robot model into Gazebo.
- Configured and tested the simulation environment.
- Troubleshot issues related to robot simulation and integration.

### 3. RViz Visualization

- Configured RViz for robot model visualization.
- Worked with TF frames and robot coordinate relationships.
- Used RViz to inspect and visualize the robot model and its structure.

### 4. ROS 2 Integration & Control

- Worked with ROS 2 Launch Files.
- Worked on integrating ROS 2 Controllers.
- Troubleshot integration issues between the robot model, simulation, and ROS 2 environment.

## 🏗️ System Architecture


```mermaid
flowchart TD
    A[Camera] --> B[Image Processing - OpenCV]
    B --> C[Orange Maturity Detection]
    C --> D[ROS 2 Nodes]
    D --> E[Inverse Kinematics]
    E --> F[Robot Control]
    F --> G[Arduino Controller]
    G --> H[Servo Motors]
    D --> I[Gazebo Simulation]
    D --> J[RViz Visualization]
```

## 👥 Team Collaboration

This was a collaborative graduation project developed by a team.

The team worked across different engineering disciplines, including:

- Mechanical Design.
- Electronics and Hardware.
- Robotics Software.
- Computer Vision and AI.
- System Integration and Testing.

## 🔗 Original Team Repository

The complete project source code, implementation files, and additional documentation are available in the original team repository:

[Sorting Robot Arm – Original Repository](https://github.com/mostafaelzeny/Sorting_Robot_Arm)

This page documents my individual technical contributions to the collaborative project.

## 👨‍🎓 About Me

**Omayer Abdelfattah**

Mechatronics & Robotics Engineer
Robotics Software Development | ROS 2 | Python | C++

Interested in autonomous robotic systems, robot simulation, navigation, and intelligent robotic applications.

---

*This project was developed collaboratively as part of our graduation project.*
