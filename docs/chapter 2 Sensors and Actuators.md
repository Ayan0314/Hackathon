# Chapter 2: Sensors and Actuators in Humanoids


## Learning Objectives
- Understand the types and functions of sensors used in humanoid robots.  
- Learn different actuators and how they control robot movement.  
- Explore how sensors and actuators integrate in a humanoid system.  
- Understand signal processing and feedback loops.  
- Perform basic calibration and testing of robot components.

---

## Types of Sensors in Humanoid Robots
Sensors allow robots to **perceive the environment**. Key sensors include:

### 1. Cameras
- **RGB Cameras**: Capture color images for vision and object recognition.  
- **Depth Cameras**: Measure distance and create 3D maps of surroundings.  
- **Use Case:** Detect objects, humans, and obstacles.

### 2. LiDAR (Light Detection and Ranging)
- Measures distance by sending laser pulses and detecting reflections.  
- **Use Case:** Mapping, localization, and navigation.

### 3. IMU (Inertial Measurement Unit)
- Measures orientation, acceleration, and angular velocity.  
- **Use Case:** Balancing and motion detection.

### 4. Force/Torque Sensors
- Measure force and torque applied at joints or end-effectors.  
- **Use Case:** Grip strength control, safety compliance.

---

## Types of Actuators in Humanoid Robots
Actuators allow robots to **move and interact**. Common actuators:

### 1. Motors
- **DC Motors & Servo Motors**: Control rotational movement of joints.  
- **Brushless Motors**: High efficiency and precise control.

### 2. Grippers
- End-effectors used to hold or manipulate objects.  
- **Types:** Two-finger, three-finger, anthropomorphic.

### 3. Legs & Wheels
- Enable mobility in humanoids: bipedal legs or wheels for faster movement.

---

## Sensor-Actuator Integration
- **Feedback Loops:** Sensors measure results of actuators and adjust accordingly.  
- **Closed-Loop Control:** Robot maintains balance or trajectory using sensor data.  
- **Example:** IMU measures tilt → Controller adjusts motors → Robot maintains balance.

---

## Signal Processing Basics
- Sensors output raw signals.  
- Signals are processed using **filters, thresholds, and transformations**.  
- This ensures accurate perception and stable control.

---

## Lab / Exercise
**Title:** Sensor-Actuator Integration Experiment  
**Objective:** Observe interaction between sensors and actuators.  
**Instructions:**  
1. Connect a servo motor to a microcontroller.  
2. Attach a distance sensor (e.g., ultrasonic) in front of the motor.  
3. Program motor to move only when distance is below a threshold.  
4. Record results and analyze sensor feedback accuracy.  

---

## Summary
Sensors and actuators form the **foundation of humanoid robotics**. Accurate sensing and precise actuation are essential for tasks like walking, object manipulation, and human interaction.

---

## Short Quiz
1. Name two types of cameras used in humanoid robots.  
2. What is LiDAR used for?  
3. How does an IMU help in bipedal robots?  
4. Give one example of a feedback loop.  
5. Why is sensor-actuator integration important in humanoid robots?
