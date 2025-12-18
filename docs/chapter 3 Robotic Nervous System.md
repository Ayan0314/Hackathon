# Chapter 3: The Robotic Nervous System (ROS 2)


## Learning Objectives
- Understand the concept of a robotic nervous system.  
- Learn ROS 2 architecture and its core components.  
- Create nodes, topics, services, and actions in ROS 2.  
- Integrate Python agents with ROS 2 using `rclpy`.  
- Learn to use URDF (Unified Robot Description Format) for humanoid robots.

---

## What is the Robotic Nervous System?
Just like humans have a nervous system to **coordinate sensors, brain, and muscles**, robots require a **software-based nervous system** to manage perception, decision-making, and actuation.  

ROS 2 (Robot Operating System 2) is the **middleware that acts as the nervous system** for modern robots. It provides communication between sensors, actuators, and AI modules.

---

## ROS 2 Architecture
ROS 2 is designed for **distributed, modular robotics**. Key components:

- **Nodes**: Individual processes that perform tasks (e.g., sensor reading, motion control).  
- **Topics**: Channels for continuous data streaming (e.g., camera images).  
- **Services**: Request-response mechanism (e.g., “Move arm to position”).  
- **Actions**: Long-running tasks with feedback (e.g., walking a specific distance).  
- **Parameters**: Configurable values for nodes to adjust behavior.

---

## Nodes, Topics, Services, and Actions
### Nodes
- Basic executable units of ROS 2.  
- Example: `camera_node` captures images continuously.  

### Topics
- Publish/subscribe model for data exchange.  
- Example: `camera_topic` streams images to processing nodes.

### Services
- Request-response communication.  
- Example: `pick_object_service` requests robot to pick a particular object.

### Actions
- Designed for tasks that take time and need feedback.  
- Example: Walking to a specific point while reporting progress.

---

## Python Agents with rclpy
`rclpy` is the **Python client library for ROS 2**.  

Example: Creating a simple ROS 2 node in Python:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class TalkerNode(Node):
    def __init__(self):
        super().__init__('talker')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        self.timer = self.create_timer(1.0, self.publish_message)

    def publish_message(self):
        msg = String()
        msg.data = 'Hello from ROS 2'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: {msg.data}')

def main(args=None):
    rclpy.init(args=args)
    node = TalkerNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
