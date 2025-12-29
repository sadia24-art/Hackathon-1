# Data Model: Vision-Language-Action (VLA) Module

## Core Entities

### VLA System
- **name**: string (unique identifier for the VLA system instance)
- **description**: string (purpose and configuration of the system)
- **components**: array[VLAComponent] (list of integrated components)
- **status**: enum[initializing, active, paused, error] (current operational state)
- **created_at**: timestamp (when the system instance was created)
- **last_interaction**: timestamp (last time the system processed an input)

### VLAComponent
- **type**: enum[speech_recognition, language_model, perception, action_execution] (component category)
- **name**: string (unique component identifier)
- **status**: enum[active, inactive, error] (operational state)
- **configuration**: object (component-specific settings)
- **connection_status**: enum[connected, disconnected, error] (connection to other components)

### SpeechCommand
- **id**: string (unique identifier for the command)
- **raw_audio**: string (path to audio file or stream reference)
- **transcribed_text**: string (text output from speech-to-text)
- **confidence**: number (0-1, confidence score of transcription)
- **timestamp**: timestamp (when the command was received)
- **processed_at**: timestamp (when processing was completed)
- **intent**: string (detected intent from the command)
- **entities**: array[object] (extracted entities like objects, locations)

### CognitivePlan
- **id**: string (unique identifier for the plan)
- **command_id**: string (reference to the original command)
- **status**: enum[pending, executing, completed, failed, cancelled] (execution status)
- **tasks**: array[PlanTask] (ordered list of tasks to execute)
- **constraints**: array[string] (safety and execution constraints)
- **created_at**: timestamp (when the plan was generated)
- **estimated_duration**: number (estimated time in seconds)
- **validation_status**: enum[valid, needs_review, invalid] (safety validation)

### PlanTask
- **id**: string (unique identifier for the task)
- **type**: enum[perception, navigation, manipulation, communication] (task category)
- **description**: string (human-readable task description)
- **parameters**: object (task-specific parameters)
- **dependencies**: array[string] (other task IDs this task depends on)
- **priority**: number (execution priority, higher number = higher priority)
- **timeout**: number (maximum time to complete in seconds)
- **status**: enum[pending, executing, completed, failed, skipped] (current status)

### ROS2Action
- **id**: string (unique identifier for the ROS 2 action)
- **name**: string (name of the ROS 2 action/service)
- **node**: string (name of the ROS 2 node)
- **type**: string (action/service type)
- **parameters**: object (action-specific parameters)
- **status**: enum[available, executing, failed, cancelled] (execution status)
- **result**: object (result of the action execution)
- **execution_time**: number (time taken to execute in seconds)

### PerceptionData
- **id**: string (unique identifier for the perception data)
- **timestamp**: timestamp (when the data was captured)
- **sensor_type**: enum[rgb_camera, depth_camera, lidar, imu, microphone] (type of sensor)
- **data**: object (sensor-specific data payload)
- **frame_id**: string (coordinate frame identifier)
- **objects**: array[PerceivedObject] (detected objects in the scene)
- **environment_state**: object (environmental conditions)

### PerceivedObject
- **id**: string (unique identifier for the object)
- **name**: string (object classification)
- **confidence**: number (0-1, classification confidence)
- **position**: object{x: number, y: number, z: number} (3D position in space)
- **bounding_box**: object{x_min, y_min, x_max, y_max} (2D bounding box in image)
- **properties**: object (object-specific properties like color, size)
- **tracked**: boolean (whether the object is being tracked)

## State Transitions

### VLA System States
- **initializing** → **active**: When all components are connected and ready
- **active** → **paused**: When system is temporarily disabled
- **paused** → **active**: When system is re-enabled
- **active** → **error**: When a critical component fails
- **error** → **active**: When system is recovered from error state

### Cognitive Plan States
- **pending** → **executing**: When plan execution starts
- **executing** → **completed**: When all tasks are successfully completed
- **executing** → **failed**: When a task fails and cannot be recovered
- **executing** → **cancelled**: When plan execution is manually cancelled
- **pending** → **cancelled**: When pending plan is cancelled

## Relationships

- **VLA System** 1 → * **VLAComponent** (one system has multiple components)
- **VLA System** 1 → * **SpeechCommand** (one system processes many commands)
- **SpeechCommand** 1 → 1 **CognitivePlan** (one command generates one plan)
- **CognitivePlan** 1 → * **PlanTask** (one plan contains multiple tasks)
- **PlanTask** 1 → 1 **ROS2Action** (one task maps to one ROS 2 action)
- **VLA System** 1 → * **PerceptionData** (system receives perception data)
- **PerceptionData** 1 → * **PerceivedObject** (one perception can contain multiple objects)

## Validation Rules

### SpeechCommand Validation
- `transcribed_text` must not be empty
- `confidence` must be between 0 and 1
- `timestamp` must be in the past or present

### CognitivePlan Validation
- `tasks` array must not be empty
- `status` must be one of the allowed enum values
- `constraints` must include safety validations

### PlanTask Validation
- `type` must be one of the allowed enum values
- `status` must be one of the allowed enum values
- `timeout` must be greater than 0

### ROS2Action Validation
- `name` must not be empty
- `status` must be one of the allowed enum values
- `execution_time` must be greater than or equal to 0