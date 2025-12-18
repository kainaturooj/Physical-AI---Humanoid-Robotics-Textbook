---
sidebar_position: 3
title: "Bridging AI Agents to Robot Bodies"
---

# Bridging AI Agents to Robot Bodies

This chapter focuses on connecting Python agents to ROS 2 controllers and provides a high-level overview of URDF for humanoid structure. You'll learn how to use rclpy to bridge the gap between AI algorithms and physical robot hardware.

## Introduction to Bridging AI Agents

Modern robotics increasingly relies on AI agents to make intelligent decisions. These agents, often written in Python, need to communicate with the physical robot hardware to execute their decisions. This chapter explains how to establish this connection using ROS 2.

In humanoid robotics, AI agents might be responsible for:

- Decision making and planning
- Natural language processing for human-robot interaction
- Computer vision for object recognition
- Machine learning for adaptive behaviors
- Path planning and navigation

These agents need a reliable communication channel to the robot's control systems to execute their decisions.

## Using rclpy to Connect Python Agents to ROS 2

rclpy is the Python client library for ROS 2. It provides the interface between Python applications and the ROS 2 middleware, allowing your AI agents to:

- Publish messages to robot controllers
- Subscribe to sensor data from the robot
- Call services for specific robot actions
- Create and manage ROS 2 nodes from Python

### Basic rclpy Example

Here's a simple example of how to create a Python node that publishes messages to control a robot:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class RobotController(Node):
    def __init__(self):
        super().__init__('robot_controller')
        self.publisher = self.create_publisher(String, 'robot_commands', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello Robot: {self.i}'
        self.publisher.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    robot_controller = RobotController()
    rclpy.spin(robot_controller)
    robot_controller.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

This example shows how a Python agent can publish messages to a ROS 2 topic that robot controllers can subscribe to.

### Subscribing to Robot Data

Python agents also need to receive information from the robot:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState

class RobotDataSubscriber(Node):
    def __init__(self):
        super().__init__('robot_data_subscriber')
        self.subscription = self.create_subscription(
            JointState,
            'joint_states',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'Received joint positions: {msg.position}')
        # Process the joint data and make decisions
```

### Calling Robot Services

For synchronous operations, Python agents can call ROS 2 services:

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from example_interfaces.srv import SetBool

class RobotServiceClient(Node):
    def __init__(self):
        super().__init__('robot_service_client')
        self.cli = self.create_client(SetBool, 'robot_enable')

    def send_request(self, data):
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Service not available, waiting again...')

        request = SetBool.Request()
        request.data = data
        self.future = self.cli.call_async(request)
        rclpy.spin_until_future_complete(self, self.future)
        return self.future.result()
```

## High-level Overview of URDF for Humanoid Structure

URDF (Unified Robot Description Format) is an XML format used to describe robot models in ROS. For humanoid robots, URDF defines:

- The physical structure (links)
- The joints connecting different parts
- The kinematic relationships between components
- Visual and collision properties
- Inertial properties for simulation
- Transmission elements for actuators

### Understanding Links and Joints

In URDF, a robot is modeled as a collection of **links** connected by **joints**:

- **Links** represent rigid parts of the robot (like body segments, limbs)
- **Joints** define how links move relative to each other (like hinges, ball joints)
- Together, they form a kinematic chain that describes the robot's possible movements

For humanoid robots, this typically includes:
- A torso or base link
- Limbs (arms, legs) with multiple segments
- A head with neck joints
- Hands with multiple finger joints

### URDF Structure Example

A simplified URDF for a humanoid robot arm might look like:

```xml
<?xml version="1.0"?>
<robot name="humanoid_arm">
  <!-- Links -->
  <link name="shoulder">
    <visual>
      <geometry>
        <cylinder radius="0.05" length="0.1"/>
      </geometry>
    </visual>
    <collision>
      <geometry>
        <cylinder radius="0.05" length="0.1"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="0.5"/>
      <inertia ixx="0.01" ixy="0.0" ixz="0.0" iyy="0.01" iyz="0.0" izz="0.01"/>
    </inertial>
  </link>

  <link name="upper_arm">
    <visual>
      <geometry>
        <cylinder radius="0.04" length="0.3"/>
      </geometry>
    </visual>
    <collision>
      <geometry>
        <cylinder radius="0.04" length="0.3"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="0.8"/>
      <inertia ixx="0.02" ixy="0.0" ixz="0.0" iyy="0.02" iyz="0.0" izz="0.02"/>
    </inertial>
  </link>

  <link name="forearm">
    <visual>
      <geometry>
        <cylinder radius="0.03" length="0.25"/>
      </geometry>
    </visual>
    <collision>
      <geometry>
        <cylinder radius="0.03" length="0.25"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="0.6"/>
      <inertia ixx="0.015" ixy="0.0" ixz="0.0" iyy="0.015" iyz="0.0" izz="0.015"/>
    </inertial>
  </link>

  <!-- Joints -->
  <joint name="shoulder_yaw" type="revolute">
    <parent link="shoulder"/>
    <child link="upper_arm"/>
    <axis xyz="0 0 1"/>
    <origin xyz="0 0 0.05"/>
    <limit lower="-1.57" upper="1.57" effort="100" velocity="1"/>
  </joint>

  <joint name="elbow_pitch" type="revolute">
    <parent link="upper_arm"/>
    <child link="forearm"/>
    <axis xyz="0 1 0"/>
    <origin xyz="0 0 0.3"/>
    <limit lower="-2.36" upper="0" effort="100" velocity="1"/>
  </joint>
</robot>
```

This URDF defines the physical structure of a humanoid arm with appropriate joint limits, kinematic relationships, and physical properties.

### URDF in the ROS 2 Ecosystem

URDF files are used throughout the ROS 2 ecosystem for:

- **Simulation**: Creating accurate physics models in Gazebo or other simulators
- **Visualization**: Displaying robot models in RViz
- **Motion planning**: Providing kinematic models for trajectory planning
- **Collision detection**: Defining collision geometries for safety
- **Robot calibration**: Providing initial geometric relationships

### Working with URDF in Python

Python agents can access URDF information through ROS 2 services and parameters:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
import urdf_parser_py.urdf as urdf

class URDFProcessor(Node):
    def __init__(self):
        super().__init__('urdf_processor')

        # Get URDF from parameter server
        self.declare_parameter('robot_description', '')
        robot_description = self.get_parameter('robot_description').value

        if robot_description:
            # Parse the URDF
            self.robot_model = urdf.Robot.from_xml_string(robot_description)
            self.get_logger().info(f'Loaded robot model: {self.robot_model.name}')

            # Access robot properties
            self.get_logger().info(f'Robot has {len(self.robot_model.links)} links')
            self.get_logger().info(f'Robot has {len(self.robot_model.joints)} joints')
```

This allows Python agents to understand the robot's physical structure and plan appropriate movements based on the kinematic model.

## Mapping Software Commands to Physical Joints and Sensors

One of the key challenges in robotics is translating high-level software commands into specific movements of physical joints. This section explains how this mapping works and how URDF facilitates this process.

### Joint State Mapping

When an AI agent sends a command like "raise your right arm", the system needs to:

1. Interpret the high-level command
2. Plan the required joint movements using the URDF kinematic model
3. Generate specific joint angle commands
4. Send these commands to the appropriate joint controllers
5. Monitor feedback to ensure the movement is executed correctly

### Control Architecture

The typical control architecture involves:

- **High-level AI agents** that make decisions based on goals and perception
- **Motion planning nodes** that convert goals into joint trajectories
- **Joint controllers** that execute specific movements
- **Sensor feedback** to monitor actual robot state

This layered approach allows AI agents to work at a high level while the lower layers handle the detailed physics and control.

## Integration Examples

### Example 1: Object Recognition and Grasping

```python
# AI agent detects an object and decides to grasp it
def on_object_detected(self, object_msg):
    # Plan the grasping motion
    grasp_pose = self.calculate_grasp_pose(object_msg.position)

    # Send the grasp command to the motion planner
    self.send_grasp_request(grasp_pose)

    # Monitor the result
    result = self.wait_for_grasp_result()
    if result.success:
        self.get_logger().info("Grasp successful!")
    else:
        self.get_logger().info("Grasp failed, trying alternative approach")
```

### Example 2: Human-Robot Interaction

```python
# AI agent processes speech and responds with appropriate gestures
def on_speech_recognized(self, speech_msg):
    intent = self.classify_intent(speech_msg.text)

    if intent == "greeting":
        # Send gesture command for waving
        self.send_joint_command("right_arm", wave_trajectory)
    elif intent == "pointing":
        # Send gesture command for pointing
        self.send_joint_command("right_arm", point_trajectory)
```

These examples show how AI agents can integrate with the robot's physical capabilities through ROS 2.

## Summary

This chapter has shown you how to connect Python AI agents to ROS 2 controllers using rclpy. You've learned about:

- Creating publisher and subscriber nodes in Python
- Calling services for synchronous operations
- Understanding URDF for humanoid robot structure
- Mapping high-level commands to physical joint movements
- Integration examples showing practical applications

### Key Takeaways

- rclpy provides the Python interface to ROS 2 functionality
- URDF defines the physical structure and kinematic properties of robots
- Python AI agents can publish, subscribe, and call services to interact with robot hardware
- The layered control architecture separates high-level decision making from low-level control

### Test Your Understanding

1. How would you create a Python node that subscribes to sensor data and publishes commands?
2. What information does a URDF file provide that is essential for robot control?
3. Explain the difference between publishing to a topic and calling a service in ROS 2.

## Next Steps

With this foundation in ROS 2 fundamentals and AI-robot integration, you're now prepared for more advanced topics in robotics, AI integration, simulation, and VLA (Vision-Language-Action) modules.

[Return to Module Overview](./index.md) | [Back to Documentation Home](../intro.md)