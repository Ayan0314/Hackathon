# Chapter 9: Hardware & Lab Architecture


## Learning Objectives
- Understand the hardware requirements for Physical AI & humanoid robotics.  
- Learn about edge computing and high-performance workstations.  
- Explore sensors, actuators, and robot platforms.  
- Design a lab setup for simulation, testing, and real-world deployment.  
- Understand trade-offs between on-premise and cloud-based labs.

---

## Workstation Requirements
### Digital Twin Workstation (Required per Student)
High-performance machines are essential for simulation and AI training.

**Recommended Specs:**
- **GPU:** NVIDIA RTX 4070 Ti (12GB) or higher  
- **CPU:** Intel Core i7 (13th Gen+) or AMD Ryzen 9  
- **RAM:** 64 GB DDR5 (minimum 32 GB)  
- **OS:** Ubuntu 22.04 LTS  
- **Software:** NVIDIA Isaac Sim, Gazebo, Unity, ROS 2  

**Purpose:** Run high-fidelity simulation, AI perception pipelines, and VLA models efficiently.

---

## Edge Computing Kit
Edge devices allow **deploying AI to real robots** without heavy workstation dependency.

**Recommended Components:**
- **Brain:** NVIDIA Jetson Orin Nano (8GB) / Orin NX (16GB)  
- **Eyes (Vision):** Intel RealSense D435i/D455  
- **Inner Ear (Balance):** USB IMU (BNO055)  
- **Voice Interface:** USB Microphone/Speaker (ReSpeaker v2.0)  

**Purpose:** Deploy ROS 2 nodes for perception, navigation, and task execution on real robots.

---

## Robot Lab Options
### Option A: Proxy Approach (Budget-Friendly)
- Robot: Unitree Go2 Edu (~$1,800-$3,000)  
- Pros: Durable, excellent ROS 2 support, cost-effective  
- Cons: Quadruped, not humanoid  

### Option B: Miniature Humanoid
- Robot: Robotis OP3 (~$12,000) or Hiwonder TonyPi (~$600)  
- Pros: Table-top humanoid for basic kinematics and AI testing  
- Cons: Limited AI capability on cheaper kits  

### Option C: Premium Lab
- Robot: Unitree G1 Humanoid (~$3,000+)  
- Pros: True humanoid, fully compatible with ROS 2 and Isaac ROS  
- Cons: Expensive

---

## Sensors and Actuators
- **Cameras:** RGB + Depth (RealSense D435i)  
- **IMUs:** Balance and orientation (BNO055)  
- **Force Sensors:** Detect ground contact  
- **Motors:** Control limbs and manipulators  
- **Edge Device:** NVIDIA Jetson for inference

---

## Lab Design Summary
| Component | Hardware | Function |
|-----------|---------|---------|
| Sim Rig | RTX Workstation | Runs Isaac Sim, Gazebo, Unity |
| Edge Brain | Jetson Orin | Deploys AI stack |
| Sensors | RealSense + LiDAR | Collect real-world data |
| Actuator | Unitree Go2/G1 | Executes motor commands |

---

## Lab / Exercise
**Title:** Building a Personal Robotics Lab  
**Objective:** Design a lab for simulation, testing, and deployment of humanoid robots.  
**Instructions:**  
1. Set up a high-performance workstation with NVIDIA GPU.  
2. Configure Jetson Edge Kit with sensors and actuators.  
3. Connect simulated robot in Gazebo or Isaac Sim to Edge Brain.  
4. Test sensor feedback and actuator response.  
5. Document architecture diagram and workflow.

---

## Summary
A well-designed lab combines **high-performance simulation rigs, edge devices, sensors, and robots**. Students can train AI, test in simulation, and deploy safely to real-world humanoids, ensuring practical Physical AI experience.

---

## Short Quiz
1. Why is an RTX GPU required for simulation?  
2. Name two key components of an Edge Computing Kit.  
3. What are the advantages of using a Proxy robot for learning?  
4. Why is sensor integration important in humanoid labs?  
5. Explain the difference between on-premise and cloud-based labs.
