# Quickstart: Vision-Language-Action (VLA) Module

## Prerequisites

- Ubuntu 22.04 LTS
- ROS 2 Humble Hawksbill installed
- Python 3.11+
- NVIDIA GPU with CUDA 11.8+ (for optimal performance)
- OpenAI or Anthropic API key (for LLM integration)
- Microphone for speech input

## Installation

### 1. Set up ROS 2 Environment

```bash
# Install ROS 2 Humble Hawksbill
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update
sudo apt install ros-humble-desktop
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential

# Source ROS 2 environment
source /opt/ros/humble/setup.bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

### 2. Create Workspace

```bash
# Create workspace directory
mkdir -p ~/vla_ws/src
cd ~/vla_ws

# Build workspace
colcon build
source install/setup.bash
```

### 3. Install Python Dependencies

```bash
# Create virtual environment
python3 -m venv vla_env
source vla_env/bin/activate

# Install required packages
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install openai anthropic openai-whisper
pip install transformers accelerate
pip install rclpy  # ROS 2 Python client library
pip install fastapi uvicorn
```

### 4. Install Whisper Model

```bash
# Download Whisper model for offline speech recognition
python3 -c "import whisper; whisper.load_model('base')"
```

## Running the VLA System

### 1. Start ROS 2 Core

```bash
# In a new terminal
source /opt/ros/humble/setup.bash
ros2 daemon start
```

### 2. Launch VLA Components

```bash
# Terminal 1: Launch perception nodes
source ~/vla_ws/install/setup.bash
ros2 launch vla_perception perception_nodes.launch.py

# Terminal 2: Launch action execution nodes
source ~/vla_ws/install/setup.bash
ros2 launch vla_actions action_nodes.launch.py
```

### 3. Start VLA Service

```bash
# Terminal 3: Start the main VLA service
source vla_env/bin/activate
cd ~/vla_ws/src/vla_examples
python3 -m vla.main --api-key YOUR_API_KEY
```

## Basic Usage Example

### Simple Voice Command

```python
# Example: Simple "move forward" command
import rospy
from std_msgs.msg import String

# Publish a text command
pub = rospy.Publisher('/vla/text_command', String, queue_size=10)
rospy.init_node('vla_tester')
pub.publish("Move forward 1 meter")
```

### Complete Interaction Flow

1. **Voice Input**: Speak "Pick up the red ball"
2. **Speech Recognition**: Whisper converts speech to text
3. **Language Understanding**: LLM processes the command and generates action plan
4. **Perception**: Robot identifies the red ball in its environment
5. **Action Execution**: Robot executes manipulation to pick up the ball
6. **Feedback**: System confirms successful completion

## API Endpoints

### Speech-to-Text
```
POST /api/v1/speech_to_text
Content-Type: audio/wav

# Response
{
  "text": "Pick up the red ball",
  "confidence": 0.92,
  "command_id": "cmd_12345"
}
```

### Plan Generation
```
POST /api/v1/generate_plan
Content-Type: application/json

{
  "command_id": "cmd_12345",
  "command_text": "Pick up the red ball",
  "context": {
    "environment": "indoor",
    "objects": ["red ball", "table", "chair"]
  }
}

# Response
{
  "plan_id": "plan_67890",
  "tasks": [
    {
      "id": "task_1",
      "type": "perception",
      "description": "Locate red ball",
      "parameters": {"object_name": "red ball"}
    },
    {
      "id": "task_2",
      "type": "navigation",
      "description": "Navigate to red ball",
      "parameters": {"target_position": {"x": 1.2, "y": 0.5, "z": 0.0}}
    },
    {
      "id": "task_3",
      "type": "manipulation",
      "description": "Pick up red ball",
      "parameters": {"object_id": "ball_123"}
    }
  ]
}
```

## Configuration

### Environment Variables

```bash
export OPENAI_API_KEY="your-openai-api-key"
export ANTHROPIC_API_KEY="your-anthropic-api-key"  # Optional, for Claude models
export VLA_ROS_DOMAIN_ID=42  # ROS 2 domain ID to avoid conflicts
export WHISPER_MODEL="base"  # Whisper model size (tiny, base, small, medium, large)
```

### Configuration File Example

Create `~/vla_ws/src/vla_examples/config/vla_config.yaml`:

```yaml
vla_system:
  speech_recognition:
    model: "base"
    language: "en"
    timeout: 10.0
  language_model:
    provider: "openai"  # or "anthropic"
    model: "gpt-4-turbo"  # or "claude-3-opus"
    max_tokens: 1000
    temperature: 0.3
  action_execution:
    safety_timeout: 5.0
    validation_enabled: true
    max_action_duration: 30.0
  perception:
    update_rate: 10.0  # Hz
    detection_confidence: 0.7
```

## Troubleshooting

### Common Issues

1. **Speech Recognition Not Working**
   - Verify microphone access: `arecord -l`
   - Check audio format: Whisper expects 16kHz, mono, WAV format
   - Ensure sufficient GPU memory for Whisper model

2. **LLM Requests Failing**
   - Verify API key is set in environment
   - Check network connectivity
   - Confirm billing account is active (for OpenAI)

3. **ROS 2 Nodes Not Communicating**
   - Check ROS_DOMAIN_ID environment variable
   - Verify ROS 2 daemon is running: `ros2 daemon status`
   - Confirm all nodes are on the same network

### Performance Tips

- Use a dedicated GPU for Whisper and LLM processing
- Pre-load models to reduce response latency
- Use smaller Whisper models for faster processing (with slight accuracy trade-off)
- Implement caching for frequently requested plans