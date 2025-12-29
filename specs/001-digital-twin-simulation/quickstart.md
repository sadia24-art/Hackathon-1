# Quickstart Guide: Digital Twin Simulation for Humanoid Robotics

## Overview
This guide provides a quick introduction to setting up and using the Digital Twin Simulation module for humanoid robotics using Gazebo and Unity.

## Prerequisites

### System Requirements
- Ubuntu 20.04/22.04 or Windows 10/11 with WSL2
- At least 8GB RAM (16GB recommended)
- 10GB free disk space
- Modern CPU with SSE2 support

### Software Dependencies
1. **ROS 2 Humble Hawksbill** (or latest LTS version)
   ```bash
   # Follow official ROS 2 installation guide for your OS
   ```

2. **Gazebo Garden** (or latest stable version)
   ```bash
   sudo apt install gazebo
   ```

3. **Unity Hub** and **Unity 2022.3 LTS** (for visualization)
   - Download from Unity website
   - Install with Linux Build Support if on Linux

4. **Python 3.8+** with pip
   ```bash
   sudo apt install python3 python3-pip
   ```

## Installation Steps

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Set up ROS 2 Workspace
```bash
# Create workspace
mkdir -p ~/robot_simulation_ws/src
cd ~/robot_simulation_ws

# Build workspace
colcon build
source install/setup.bash
```

### 3. Install Simulation Dependencies
```bash
# Install Gazebo plugins and models
sudo apt install ros-humble-gazebo-ros-pkgs ros-humble-gazebo-plugins
sudo apt install gazebo-models

# Install ROS Unity bridge (example with rosbridge_suite)
sudo apt install ros-humble-rosbridge-suite
```

### 4. Verify Installation
```bash
# Test Gazebo
gazebo --version

# Test ROS 2
ros2 topic list

# Source ROS workspace
source ~/robot_simulation_ws/install/setup.bash
```

## Running the Digital Twin Simulation

### 1. Launch Basic Humanoid Robot Simulation
```bash
# Navigate to workspace
cd ~/robot_simulation_ws

# Source the workspace
source install/setup.bash

# Launch the simulation
ros2 launch robot_simulation launch_simulation.launch.py
```

### 2. Launch with Gazebo GUI
```bash
# Launch simulation with visualization
ros2 launch robot_simulation launch_simulation_with_gui.launch.py
```

### 3. Launch Unity Visualization (if available)
```bash
# Instructions for Unity bridge would go here
# This typically involves running the Unity application
# and connecting it to the ROS 2 bridge
```

## Example Walkthrough

### Creating Your First Digital Twin

1. **Examine the Robot Model**
   - Check the URDF file in `~/robot_simulation_ws/src/robot_simulation/robot_description/urdf/humanoid_robot.urdf`
   - Note the joint definitions, link properties, and sensor configurations

2. **Modify Simulation Parameters**
   - Edit the configuration file in `~/robot_simulation_ws/src/robot_simulation/config/simulation_params.yaml`
   - Adjust physics parameters like gravity, time step, and real-time factor

3. **Run a Simple Test**
   ```bash
   # Launch with a simple controller
   ros2 run robot_simulation simple_controller_node

   # Observe the robot's behavior in Gazebo
   ```

### Testing Sensor Simulation

1. **View Sensor Data**
   ```bash
   # Check available sensor topics
   ros2 topic list | grep /sensor

   # View LiDAR data
   ros2 topic echo /humanoid_robot/lidar_scan

   # View camera feed
   ros2 run image_view image_view _image:=/humanoid_robot/camera/image_raw
   ```

2. **Validate Sensor Accuracy**
   - Compare simulated sensor data with expected values
   - Check for realistic noise patterns in IMU data
   - Verify point cloud density and range for LiDAR

## Common Commands

### ROS 2 Commands
```bash
# List all topics
ros2 topic list

# Echo a specific topic
ros2 topic echo /topic_name

# List all nodes
ros2 node list

# Run a specific node
ros2 run package_name node_name
```

### Gazebo Commands
```bash
# Launch Gazebo with specific world
gazebo worlds/empty.world

# Launch with GUI
gazebo --verbose worlds/empty.world
```

## Troubleshooting

### Common Issues

**Problem**: Gazebo fails to launch
- **Solution**: Ensure GPU drivers are properly installed and X11 forwarding is enabled if using remote access

**Problem**: ROS 2 nodes cannot communicate
- **Solution**: Check that all terminals have sourced the ROS workspace: `source ~/robot_simulation_ws/install/setup.bash`

**Problem**: Sensor data not publishing
- **Solution**: Verify sensor plugins are properly configured in the robot URDF and Gazebo world files

**Problem**: Simulation runs too slow
- **Solution**: Reduce physics update rate or simplify collision meshes in the robot model

## Next Steps

1. Complete Chapter 1: The Digital Twin Concept
2. Explore Chapter 2: Physics Simulation with Gazebo
3. Build custom environments in Chapter 3
4. Integrate Unity visualization in Chapter 4
5. Test sensor simulation in Chapter 5