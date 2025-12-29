# Data Model: Digital Twin Simulation for Humanoid Robotics

## Overview
This document defines the data structures and relationships for the Digital Twin Simulation module, focusing on the educational content and simulation parameters rather than runtime data structures.

## Key Entities

### Digital Twin Model
- **Name**: String identifier for the digital twin
- **Description**: Text description of the robot model
- **Physical Properties**:
  - Mass: Float value in kg
  - Dimensions: Vector3 (width, height, depth) in meters
  - Center of Mass: Vector3 (x, y, z) offset
  - Inertia Tensor: 3x3 matrix
- **Joint Configuration**:
  - Joint Names: Array of strings
  - Joint Types: Array of joint type enums (revolute, prismatic, fixed, etc.)
  - Joint Limits: Array of min/max values
- **Link Properties**:
  - Link Names: Array of strings
  - Visual Mesh: Path to 3D model file
  - Collision Mesh: Path to collision geometry
- **Sensor Configuration**:
  - Sensor Types: Array of sensor type enums
  - Mounting Positions: Array of Vector3 positions
  - Parameters: Dictionary of sensor-specific parameters

### Simulation Environment
- **Name**: String identifier for the environment
- **Description**: Text description of the environment
- **Terrain Properties**:
  - Surface Type: Enum (flat, rough, inclined, etc.)
  - Friction Coefficient: Float value
  - Bounce Coefficient: Float value
- **Obstacle Configuration**:
  - Obstacle List: Array of obstacle definitions
  - Positions: Array of Vector3 positions
  - Properties: Array of physical properties
- **Physics Parameters**:
  - Gravity: Vector3 (x, y, z) in m/s²
  - Time Step: Float value in seconds
  - Real-time Factor: Float multiplier for simulation speed

### Sensor Models
- **Type**: Enum (LiDAR, Camera, Depth Camera, IMU, etc.)
- **Name**: String identifier for the sensor
- **Parameters**:
  - Range: Float value in meters (for distance sensors)
  - Resolution: Vector2 (width, height) for cameras
  - Field of View: Float value in degrees
  - Update Rate: Float value in Hz
  - Noise Model**: Parameters for realistic noise simulation
- **Mounting Configuration**:
  - Parent Link: String reference to robot link
  - Position: Vector3 offset from parent link
  - Orientation: Quaternion rotation from parent link

### Simulation Configuration
- **Name**: String identifier for the configuration
- **Robot Model**: Reference to Digital Twin Model
- **Environment**: Reference to Simulation Environment
- **Initial State**:
  - Position: Vector3 (x, y, z) in world coordinates
  - Orientation: Quaternion (x, y, z, w)
  - Joint Positions: Array of initial joint angles/values
- **Simulation Parameters**:
  - Duration: Float value in seconds
  - Real-time Factor: Float multiplier
  - Pause on Error: Boolean flag

## Relationships

### Digital Twin → Sensor Models
- One digital twin can have multiple sensor models attached
- Each sensor model is mounted to a specific link on the robot

### Simulation Environment → Obstacles
- One simulation environment can contain multiple obstacles
- Obstacles have positions and properties defined relative to the environment

### Simulation Configuration → Digital Twin & Environment
- One simulation configuration combines one digital twin and one environment
- Defines how the robot is placed in the environment

## State Transitions

### Simulation States
- **CONFIGURED**: Simulation has been set up but not started
- **RUNNING**: Simulation is actively computing physics
- **PAUSED**: Simulation is temporarily stopped
- **COMPLETED**: Simulation has finished running
- **FAILED**: Simulation encountered an error

## Validation Rules

### Digital Twin Model
- Physical properties must be positive values
- Joint limits must be within acceptable ranges
- Sensor mounting positions must be within robot geometry bounds
- Robot model must have at least one valid joint

### Simulation Environment
- Gravity vector must be within realistic bounds
- Time step must be positive and within stability limits
- Environment must have defined terrain properties

### Sensor Models
- Sensor ranges must be positive values
- Update rates must be within realistic limits
- Mounting positions must be valid relative to parent link

### Simulation Configuration
- Initial position must be valid within the environment
- Robot model and environment must be compatible
- Duration must be positive