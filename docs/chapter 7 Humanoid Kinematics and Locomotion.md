# Chapter 7: Humanoid Kinematics and Locomotion


## Learning Objectives
- Understand the kinematics of humanoid robots.  
- Learn forward and inverse kinematics for motion planning.  
- Explore bipedal locomotion principles and balance control.  
- Integrate sensors and actuators for stable movement.  
- Apply locomotion strategies in simulation and real robots.

---

## Introduction to Humanoid Kinematics
Kinematics describes **motion without considering forces**.  
- **Forward Kinematics (FK):** Calculate the position of the robot’s end-effector (hand/foot) from given joint angles.  
- **Inverse Kinematics (IK):** Determine joint angles required to reach a desired position.

**Example:**  
- FK: “If the leg joints are at angles X, Y, Z → where is the foot located?”  
- IK: “Move foot to position P → what should joint angles be?”

---

## Humanoid Locomotion
Bipedal robots must **walk, run, and maintain balance** like humans. Key concepts:

### 1. Gait Cycles
- **Single Support Phase:** One foot on the ground, other swinging.  
- **Double Support Phase:** Both feet on the ground briefly.  

### 2. Balance Control
- **Center of Mass (CoM):** Keep CoM over support polygon for stability.  
- **Zero Moment Point (ZMP):** Key metric to maintain upright posture.  

### 3. Walking Strategies
- Predefined gait patterns (offline trajectories)  
- Real-time control using sensor feedback (IMU, force sensors)  
- Adaptive walking over uneven terrain

---

## Integration of Sensors and Actuators
- IMU detects tilt → controller adjusts joint angles → motors correct posture.  
- Force sensors in feet detect ground contact → adjust step timing.  
- Vision sensors help detect obstacles → modify gait in real-time.

---

## Lab / Exercise
**Title:** Simulated Humanoid Walking  
**Objective:** Implement bipedal locomotion and balance control.  
**Instructions:**  
1. Load humanoid robot in Gazebo or Isaac Sim.  
2. Implement forward and inverse kinematics functions.  
3. Simulate a walking gait using FK/IK calculations.  
4. Use IMU and force sensor feedback to maintain balance.  
5. Record the success rate and stability of walking on flat and uneven terrain.

---

## Summary
Humanoid kinematics and locomotion form the **core of robot mobility**. Accurate FK/IK computations, sensor integration, and balance control ensure smooth, stable, and adaptive walking in simulated and real-world scenarios.

---

## Short Quiz
1. What is the difference between forward and inverse kinematics?  
2. Define single support and double support phases in walking.  
3. What is the Zero Moment Point (ZMP)?  
4. How do IMU and force sensors help in locomotion?  
5. Why is adaptive walking important for humanoid robots?
