# Autonomous Drone with Depth-Based Obstacle Avoidance Simulation

## Overview

This project demonstrates an autonomous drone capable of road following and real-time obstacle avoidance using a front-facing depth camera. The simulation is developed using PX4, ROS 2, Gazebo, and MAVROS, enabling the drone to navigate safely while detecting and avoiding obstacles without relying on object detection models such as YOLO.

The drone follows a predefined road path, detects obstacles using depth information, performs avoidance maneuvers, and rejoins the original path after clearing the obstacle.

---

## Project Objective

The primary objective of this project is to develop a lightweight autonomous navigation system that:

* Follows a road using computer vision techniques.
* Detects obstacles using depth information.
* Avoids collisions through reactive obstacle avoidance.
* Resumes normal navigation after obstacle clearance.
* Operates without deep learning-based object detection models.

---

## Key Features

### Road Following

* Uses a downward-facing camera.
* Detects and follows the road path.
* Generates navigation commands for autonomous movement.

### Depth-Based Obstacle Detection

* Front-facing RGB-D camera provides depth information.
* Continuously monitors the environment ahead.
* Detects nearby obstacles within a predefined safety threshold.

### Reactive Obstacle Avoidance

* Stops when obstacles are detected.
* Scans left, right, and upward directions.
* Selects the safest path for avoidance.
* Executes avoidance maneuvers in real time.

### Path Recovery

* Rejoins the original road path after obstacle avoidance.
* Smooth transition between avoidance and tracking modes.

---

## System Architecture

1. Road Detection Module
2. Depth Camera Processing Module
3. Obstacle Detection Module
4. Escape Direction Planner
5. PX4 Velocity Controller
6. Autonomous Navigation Manager

---

## Technologies Used

* PX4 SITL
* ROS 2 Humble
* Gazebo Simulation
* MAVROS
* Python
* OpenCV
* RViz2
* RGB-D Depth Camera

---

## Simulation Environment

### Vehicle

* PX4 X500 Drone Model

### Simulator

* Gazebo Baylands Environment

### Operating System

* Ubuntu 22.04 LTS

### Communication

* MAVROS OFFBOARD Control

---

## Obstacle Avoidance Algorithm

### Step 1: Depth Image Acquisition

The front depth camera continuously captures depth information from the environment.

### Step 2: Obstacle Detection

The system analyzes a region of interest in the depth image and identifies obstacles within a safe distance threshold.

### Step 3: Free Space Analysis

The algorithm scans:

* Left Region
* Right Region
* Upper Region

to identify a collision-free direction.

### Step 4: Escape Maneuver

The drone generates velocity commands to move toward the safest direction.

### Step 5: Path Rejoining

After clearing the obstacle, the drone resumes normal road-following behavior.

---

## Project Workflow

1. Launch PX4 SITL
2. Start Gazebo Simulation
3. Initialize ROS 2 Nodes
4. Receive Camera Data
5. Perform Road Following
6. Detect Obstacles
7. Execute Avoidance Maneuver
8. Continue Autonomous Navigation

---

## Results


### Successfully Achieved

* Autonomous road following.
* Real-time depth-based obstacle detection.
* Dynamic obstacle avoidance.
* Stable path recovery after avoidance.
* Smooth PX4 OFFBOARD control integration.

---

## Applications

* Autonomous Drone Navigation
* Smart Surveillance Systems
* Search and Rescue Missions
* Agricultural Drone Operations
* Warehouse Inspection
* Infrastructure Monitoring

---

## Future Improvements

* Dynamic Obstacle Avoidance
* SLAM Integration
* Multi-Drone Coordination
* Path Planning Algorithms
* Real-World Hardware Deployment
* GPS-Based Autonomous Navigation

---

## Conclusion

This project demonstrates a practical approach to autonomous drone navigation using depth-based obstacle avoidance. By combining PX4, ROS 2, Gazebo, and RGB-D sensing, the system achieves reliable navigation without requiring computationally expensive object detection models. The project serves as a strong foundation for advanced autonomous aerial robotics applications.
