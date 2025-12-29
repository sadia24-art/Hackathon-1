# Quick Start: ROS 2 Educational Module

## Overview
This quick start guide will help you get up and running with the ROS 2 Educational Module. This module teaches ROS 2 as middleware for humanoid robot control, connecting AI logic to physical execution.

## Prerequisites
- Basic Python programming knowledge
- Understanding of AI concepts
- Computer with Ubuntu 22.04 LTS or equivalent Linux distribution (or ROS 2 compatible system)
- Internet connection for installation

## Environment Setup

### 1. Install ROS 2 Humble Hawksbill
```bash
# Add ROS 2 repository
sudo apt update && sudo apt install curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros-keyring.gpg | sudo gpg --dearmor -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt update
sudo apt install ros-humble-desktop
```

### 2. Install Python Development Tools
```bash
sudo apt install python3-colcon-common-extensions python3-rosdep python3-vcstool
sudo rosdep init
rosdep update
```

### 3. Source ROS 2 Environment
```bash
source /opt/ros/humble/setup.bash
```

## Running Code Examples

### 1. Create a Workspace
```bash
mkdir -p ~/ros2_workspace/src
cd ~/ros2_workspace
colcon build
source install/setup.bash
```

### 2. Run Your First Node
After completing Chapter 2, you'll be able to create and run your first ROS 2 node using rclpy:
```python
import rclpy
from rclpy.node import Node

class MinimalPublisher(Node):
    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher = self.create_publisher(String, 'topic', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello World'
        self.publisher.publish(msg)

def main(args=None):
    rclpy.init(args=args)
    minimal_publisher = MinimalPublisher()
    rclpy.spin(minimal_publisher)
    minimal_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Navigating the Module

This module is organized into 5 chapters:

1. **ROS 2 as the Robotic Nervous System** - Introduction to ROS 2 architecture and middleware role
2. **Nodes, Topics, and Services** - Core communication primitives
3. **Python Agents with rclpy** - Connecting AI agents to ROS controllers
4. **ROS 2 Control for Humanoids** - Robot control systems and pipelines
5. **URDF for Humanoid Robots** - Robot modeling and simulation

## Best Practices

1. Always follow official ROS 2 documentation standards
2. Use appropriate Quality of Service (QoS) settings for your communication patterns
3. Implement proper error handling in your nodes
4. Test your code examples in a simulated environment before real hardware
5. Use appropriate safety mechanisms when controlling physical robots

## Next Steps

1. Begin with Chapter 1: ROS 2 as the Robotic Nervous System
2. Follow along with the practical examples
3. Run the code examples in your local environment
4. Complete the exercises at the end of each chapter