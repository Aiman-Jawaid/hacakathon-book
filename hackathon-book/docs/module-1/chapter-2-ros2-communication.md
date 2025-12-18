---
sidebar_position: 2
---

# Chapter 2: Communication in ROS 2 (Nodes, Topics, and Services)

## Learning Objectives

By the end of this chapter, you will be able to:
- Explain the role and responsibilities of ROS 2 nodes in a robotic system
- Describe the publish-subscribe communication pattern using topics
- Understand request-response communication using services
- Identify how sensor data and motor commands flow through ROS 2
- Implement simple Python (rclpy) examples demonstrating ROS 2 communication

## Understanding ROS 2 Nodes

In the previous chapter, we introduced nodes as the basic building blocks of ROS 2 systems. Now, let's explore them in greater detail to understand how they function within the robotic nervous system.

### What is a Node?

A node in ROS 2 is an executable process that performs specific computational tasks. Think of nodes as specialized organs in your biological system—each one has a specific function but works together with others to achieve complex behaviors. For example:

- Your eyes are specialized for vision
- Your heart pumps blood
- Your brain processes information
- Your muscles execute movement commands

Similarly, in a robot system:

- A camera node processes visual data
- A motor control node sends commands to actuators
- A navigation node calculates paths
- A sensor fusion node combines data from multiple sources

### Node Responsibilities

Each node in ROS 2 has several key responsibilities:

#### 1. **Computation and Processing**
Nodes perform specific computational tasks such as:
- Processing sensor data (e.g., image recognition, LIDAR point cloud processing)
- Executing control algorithms (e.g., PID controllers for motor positioning)
- Running AI models (e.g., object detection, path planning)
- Managing system state (e.g., keeping track of robot position)

#### 2. **Communication Management**
Nodes handle their communication through:
- Publishing data to topics when they have information to share
- Subscribing to topics to receive relevant information from other nodes
- Providing services when other nodes need specific information or actions
- Calling services when they need specific information from other nodes

#### 3. **Resource Management**
Nodes manage their computational resources:
- Memory allocation for data structures
- CPU usage for processing tasks
- Network bandwidth for communication
- Lifecycle management (starting, stopping, pausing)

### Node Architecture and Design Principles

Effective node design follows several key principles:

- **Single Responsibility**: Each node should have one primary function
- **Loose Coupling**: Nodes should be minimally dependent on other specific nodes
- **High Cohesion**: All functionality within a node should be closely related
- **Clear Interfaces**: Communication interfaces should be well-defined and documented

### Creating Nodes in Python (rclpy)

Let's look at a simple example of how to create a basic node using rclpy, the Python client library for ROS 2:

```python
import rclpy
from rclpy.node import Node

class SimpleNode(Node):
    def __init__(self):
        # Initialize the node with a name
        super().__init__('simple_node')
        self.get_logger().info('Simple node has been created')

def main(args=None):
    # Initialize the ROS client library
    rclpy.init(args=args)

    # Create an instance of our node
    simple_node = SimpleNode()

    # Keep the node running until interrupted
    try:
        rclpy.spin(simple_node)
    except KeyboardInterrupt:
        pass
    finally:
        # Clean up
        simple_node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

This basic example demonstrates the fundamental structure of a ROS 2 node in Python. The node inherits from the `Node` class, which provides all the necessary communication infrastructure.

## Publish-Subscribe Communication Using Topics

The publish-subscribe pattern is the most common communication mechanism in ROS 2. It enables one-way data flow from publishers to subscribers, making it ideal for sensor data, status updates, and other continuous information streams.

### Understanding Topics

A topic in ROS 2 is a named channel through which data flows. Think of topics like radio stations or TV channels—nodes can broadcast information (publish) to a topic, and other nodes can receive that information (subscribe) without knowing who specifically is publishing it.

This decoupling is crucial for robotic systems because:
- Publishers don't need to know who's listening
- Subscribers don't need to know who's broadcasting
- Multiple nodes can subscribe to the same topic
- Multiple nodes can publish to the same topic (though this requires careful coordination)

### How Publish-Subscribe Works

The publish-subscribe pattern operates in three main steps:

1. **Publishing**: A node sends data to a specific topic
2. **Transport**: ROS 2's middleware delivers the data to all subscribers
3. **Subscribing**: Nodes receive the data from topics they've subscribed to

### Practical Example: Sensor Data Flow

Let's consider a practical example with a camera sensor:

- **Camera Driver Node**: Publishes images to the `/camera/image_raw` topic
- **Object Detection Node**: Subscribes to `/camera/image_raw` to detect objects
- **Navigation Node**: Subscribes to `/camera/image_raw` to avoid obstacles
- **GUI Node**: Subscribes to `/camera/image_raw` to display images to a human operator

The camera driver doesn't need to know about the object detection, navigation, or GUI nodes. It simply publishes images to the topic, and any node that needs camera data can subscribe to it.

### Implementing Publisher and Subscriber in Python

Here's how to implement a simple publisher and subscriber in Python using rclpy:

**Publisher Example:**
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class TalkerNode(Node):
    def __init__(self):
        super().__init__('talker')
        self.publisher = self.create_publisher(String, 'chatter', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World: {self.i}'
        self.publisher.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    talker = TalkerNode()

    try:
        rclpy.spin(talker)
    except KeyboardInterrupt:
        pass
    finally:
        talker.destroy_node()
        rclpy.shutdown()
```

**Subscriber Example:**
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class ListenerNode(Node):
    def __init__(self):
        super().__init__('listener')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')

def main(args=None):
    rclpy.init(args=args)
    listener = ListenerNode()

    try:
        rclpy.spin(listener)
    except KeyboardInterrupt:
        pass
    finally:
        listener.destroy_node()
        rclpy.shutdown()
```

In this example, the talker node publishes "Hello World" messages to the `chatter` topic every 0.5 seconds, and the listener node receives and logs these messages.

### Quality of Service (QoS) Settings

ROS 2 provides Quality of Service (QoS) settings that allow you to fine-tune communication behavior:

- **Reliability**: Whether messages must be delivered reliably or can be lost
- **Durability**: Whether late-joining subscribers should receive previous messages
- **History**: How many messages to keep for late subscribers
- **Deadline**: Maximum time between consecutive messages

For example, sensor data might use best-effort reliability (allowing some loss for real-time performance), while critical safety messages would use reliable delivery.

## Request-Response Communication Using Services

While publish-subscribe is excellent for continuous data streams, many robotic operations require request-response interactions. Services enable nodes to request specific information or actions and receive responses, similar to making a phone call or asking a question.

### Understanding Services

A service in ROS 2 consists of:
- **Service Server**: The node that provides the service
- **Service Client**: The node that requests the service
- **Service Type**: Defines the request and response message structure

The service interaction follows this pattern:
1. Client sends a request to a specific service
2. Server processes the request
3. Server sends a response back to the client
4. Client receives and processes the response

### When to Use Services

Services are appropriate for:
- Actions that have a clear start and end
- Requests for specific information
- Operations that need guaranteed completion
- Synchronous operations where the client must wait for a response

### Practical Example: Navigation Service

Consider a navigation system where a high-level planner needs to request a path from a path-planning service:

- **Path Planner Service**: Provides a service that accepts start and goal positions and returns a calculated path
- **Navigation Node**: Calls the service when it needs to move to a new location
- **User Interface**: Might call the same service to preview potential paths

### Implementing Services in Python

Here's how to implement a simple service server and client in Python:

**Service Server Example:**
```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddTwoIntsService(Node):
    def __init__(self):
        super().__init__('add_two_ints_service')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'Returning {request.a} + {request.b} = {response.sum}')
        return response

def main(args=None):
    rclpy.init(args=args)
    service = AddTwoIntsService()

    try:
        rclpy.spin(service)
    except KeyboardInterrupt:
        pass
    finally:
        service.destroy_node()
        rclpy.shutdown()
```

**Service Client Example:**
```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddTwoIntsClient(Node):
    def __init__(self):
        super().__init__('add_two_ints_client')
        self.cli = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Service not available, waiting again...')
        self.req = AddTwoInts.Request()

    def send_request(self, a, b):
        self.req.a = a
        self.req.b = b
        self.future = self.cli.call_async(self.req)
        rclpy.spin_until_future_complete(self, self.future)
        return self.future.result()

def main(args=None):
    rclpy.init(args=args)
    client = AddTwoIntsClient()

    response = client.send_request(2, 3)
    if response:
        client.get_logger().info(f'Result: {response.sum}')

    client.destroy_node()
    rclpy.shutdown()
```

This example demonstrates a simple service that adds two integers. The service server waits for requests and returns the sum, while the client sends requests and receives responses.

## Flow of Sensor Data and Motor Commands

Understanding how sensor data flows through a robot system and how motor commands travel from decision-making nodes to actuators is crucial for grasping the complete communication architecture.

### Sensor Data Flow

The typical flow for sensor data in ROS 2 follows this pattern:

1. **Raw Sensor Reading**: Physical sensors collect data (camera images, LIDAR points, IMU readings)
2. **Driver Node**: Converts raw hardware signals to ROS messages
3. **Topic Publication**: Driver publishes sensor data to appropriate topics
4. **Multiple Subscribers**: Various nodes subscribe to sensor data for different purposes:
   - Perception nodes process data for object detection
   - Navigation nodes use data for obstacle avoidance
   - Monitoring nodes track sensor health
   - Logging nodes store data for later analysis

For example, a camera's data flow might look like:
```
Camera Hardware → Camera Driver Node → /camera/image_raw topic →
Object Detection Node, Navigation Node, GUI Node
```

### Motor Command Flow

Motor commands typically flow in the opposite direction:

1. **High-Level Decision**: AI or control nodes determine desired actions
2. **Command Generation**: Motion planning nodes convert high-level goals to specific commands
3. **Command Publication**: Commands are published to actuator control topics
4. **Low-Level Control**: Hardware interface nodes convert ROS messages to hardware commands
5. **Physical Execution**: Motors and actuators execute the commands

For example, a movement command might flow like:
```
AI Decision Node → Motion Planning Node → /joint_commands topic →
Hardware Interface Node → Physical Motor
```

### Synchronization and Timing

In robotic systems, timing and synchronization are critical:

- **Sensor Timestamps**: All sensor data is timestamped to enable proper fusion
- **Control Loops**: Motor commands often need to be sent at specific frequencies
- **Real-time Requirements**: Some systems require deterministic timing for safety
- **Buffering**: Systems may buffer data to handle timing mismatches between nodes

## Integration with Real-World Robotics

These communication patterns form the backbone of real-world robotic systems. In humanoid robots specifically:

- **Balance Control**: Multiple sensors (IMU, force sensors) publish data to balance controllers
- **Motion Planning**: High-level planners request collision-free paths from services
- **Sensor Fusion**: Data from cameras, LIDAR, and other sensors is combined for situational awareness
- **Behavior Coordination**: Different behavioral modules communicate through topics and services

The publish-subscribe and request-response patterns enable these complex systems to be built from modular, reusable components that can be developed and tested independently.

## Summary

ROS 2's communication system provides the essential infrastructure for complex robotic systems:

- **Nodes** serve as modular computational units with well-defined responsibilities
- **Topics** enable efficient one-way communication for continuous data streams using the publish-subscribe pattern
- **Services** provide synchronous request-response communication for discrete operations
- **Message types** ensure compatibility across different programming languages and systems

Understanding these communication patterns is fundamental to developing effective robotic systems. The decoupled nature of ROS 2 communication allows for flexible, scalable robot architectures where components can be developed, tested, and maintained independently while still working together seamlessly.

In the next chapter, we'll explore how AI agents use these communication patterns through the rclpy library to interact with physical robot systems, and how robot structure is represented using URDF for complete AI-to-robot integration.