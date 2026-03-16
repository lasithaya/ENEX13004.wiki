
# Week 2 – TurtleSim Rotate to a Relative Angle (Pose Feedback)

## Aim

In this tutorial, you will create a **ROS 2 Python node** that rotates the turtle by a **relative angle**.

The node will:

- subscribe to the turtle pose from `/turtle1/pose`
- publish velocity commands to `/turtle1/cmd_vel`
- continuously check the current orientation
- stop rotating when the desired angle is reached

This example demonstrates a **simple feedback control loop** using pose data.

---

# Learning Outcomes

By the end of this tutorial, you should be able to:

- subscribe to the `/turtle1/pose` topic
- publish velocity commands to `/turtle1/cmd_vel`
- compute a **relative target angle**
- normalize angles between **−π and π**
- use **`rclpy.spin_once()` with a while loop** to poll sensor data

---

# Before You Start

Make sure:

- ROS 2 Jazzy is installed
- `turtlesim` package is installed
- your workspace is built and sourced

Source ROS 2:

```bash
source /opt/ros/jazzy/setup.bash
```

Source your workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

---

# Step 1 – Start TurtleSim

Open a terminal and run:

```bash
ros2 run turtlesim turtlesim_node
```

A window with a turtle should appear.

---

# Step 2 – Create a Python Package

Navigate to the `src` folder:

```bash
cd ~/ros2_ws/src
```

Create the package:

```bash
ros2 pkg create --build-type ament_python turtlesim_relative_rotate --dependencies rclpy geometry_msgs turtlesim
```

---

# Step 3 – Create the Python Node

Navigate to the package folder:

```bash
cd turtlesim_relative_rotate/turtlesim_relative_rotate
```

Create a file called:

```
rotate_relative_pose.py
```

---

# Step 4 – Python Code

Add the following code.

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node

from geometry_msgs.msg import Twist
from turtlesim.msg import Pose

import math


class RotateRelative(Node):

    def __init__(self):
        super().__init__('rotate_relative')

        self.current_theta = None
        self.target_theta = None
        self.rotating = False

        self.cmd_pub = self.create_publisher(
            Twist,
            '/turtle1/cmd_vel',
            10
        )

        self.pose_sub = self.create_subscription(
            Pose,
            '/turtle1/pose',
            self.pose_callback,
            10
        )

    def rotate(self, relative_angle):

        if self.current_theta is None:
            self.get_logger().warn('Pose not received yet')
            return

        self.target_theta = self.normalize_angle(
            self.current_theta + relative_angle
        )

        self.rotating = True

        self.get_logger().info(
            f'Rotate by {math.degrees(relative_angle):.1f} degrees'
        )

    def pose_callback(self, msg):
        self.current_theta = msg.theta

    def normalize_angle(self, angle):

        while angle > math.pi:
            angle -= 2 * math.pi

        while angle < -math.pi:
            angle += 2 * math.pi

        return angle

    def rotate_step(self):

        if not self.rotating or self.current_theta is None:
            return

        error = self.normalize_angle(
            self.target_theta - self.current_theta
        )

        twist = Twist()

        if abs(error) > 0.01:
            twist.angular.z = 1.0
        else:
            twist.angular.z = 0.0
            self.rotating = False
            self.get_logger().info('Rotation completed')

        self.cmd_pub.publish(twist)


def main(args=None):

    rclpy.init(args=args)

    node = RotateRelative()

    # Set the desired relative rotation
    desired_angle = math.radians(90)

    # Wait until pose data is received
    while rclpy.ok() and node.current_theta is None:
        rclpy.spin_once(node)

    # Start rotation
    node.rotate(desired_angle)

    # Poll pose until rotation is complete
    while rclpy.ok() and node.rotating:
        rclpy.spin_once(node)
        node.rotate_step()

    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# Step 5 – Update setup.py

Open:

```
~/ros2_ws/src/turtlesim_relative_rotate/setup.py
```

Add the node to **console_scripts**.

```python
entry_points={
    'console_scripts': [
        'rotate_relative_pose = turtlesim_relative_rotate.rotate_relative_pose:main',
    ],
},
```

---

# Step 6 – Build the Package

Return to the workspace root:

```bash
cd ~/ros2_ws
```

Build the package:

```bash
colcon build --packages-select turtlesim_relative_rotate
```

Source the workspace:

```bash
source install/setup.bash
```

---

# Step 7 – Run the Node

Start the node:

```bash
ros2 run turtlesim_relative_rotate rotate_relative_pose
```

The turtle will rotate **90 degrees relative to its current orientation**.

---

# Changing the Rotation Angle

Edit this line in the code:

```python
desired_angle = math.radians(90)
```

Examples:

Rotate **45°**

```python
desired_angle = math.radians(45)
```

Rotate **180°**

```python
desired_angle = math.radians(180)
```

Rotate **clockwise 90°**

```python
desired_angle = math.radians(-90)
```

---

# Key Concept

This example uses a **feedback loop**:

1. Read the turtle orientation from `/turtle1/pose`
2. Calculate the error between current and target angle
3. Publish angular velocity to `/turtle1/cmd_vel`
4. Stop when the error becomes small

---

# Code Explanation

This section explains the important parts of the program.

## 1. Import Required Libraries

```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from turtlesim.msg import Pose
import math
```

**Explanation**

- `rclpy` – Python client library for ROS 2
- `Node` – Base class used to create ROS 2 nodes
- `Twist` – Message type used to control robot velocity
- `Pose` – Message that contains turtle position and orientation
- `math` – Used for angle calculations

---

## 2. Create the ROS 2 Node

```python
class RotateRelative(Node):
```

This defines a ROS 2 node class called **RotateRelative**.

All publishers, subscribers, and control logic are implemented inside this class.

---

## 3. Node Constructor

```python
def __init__(self):
    super().__init__('rotate_relative')
```

This initializes the node and gives it the name:

```
rotate_relative
```

---

## 4. Node Variables

```python
self.current_theta = None
self.target_theta = None
self.rotating = False
```

These variables store important information.

| Variable | Description |
|--------|--------|
| `current_theta` | current orientation of the turtle |
| `target_theta` | desired orientation |
| `rotating` | indicates whether the turtle is rotating |

---

## 5. Velocity Publisher

```python
self.cmd_pub = self.create_publisher(
    Twist,
    '/turtle1/cmd_vel',
    10
)
```

This publisher sends velocity commands to the turtle.

Topic used:

```
/turtle1/cmd_vel
```

Message type:

```
geometry_msgs/Twist
```

The turtle rotates when **angular velocity** is published.

---

## 6. Pose Subscriber

```python
self.pose_sub = self.create_subscription(
    Pose,
    '/turtle1/pose',
    self.pose_callback,
    10
)
```

This subscriber listens to the turtle pose.

Topic:

```
/turtle1/pose
```

Message type:

```
turtlesim/Pose
```

Every time a new pose message arrives, the function `pose_callback()` runs.

---

## 7. Pose Callback

```python
def pose_callback(self, msg):
    self.current_theta = msg.theta
```

This function receives the turtle orientation.

`msg.theta` contains the turtle heading in **radians**.

---

## 8. Start Rotation

```python
def rotate(self, relative_angle):
```

This function starts the rotation.

The target orientation is calculated as:

```python
self.target_theta = self.normalize_angle(
    self.current_theta + relative_angle
)
```

Example:

| Current | Command | Target |
|---|---|---|
| 30° | rotate 90° | 120° |

---

## 9. Angle Normalization

Angles are kept between:

```
-π  to  π
```

```python
def normalize_angle(self, angle):

    while angle > math.pi:
        angle -= 2 * math.pi

    while angle < -math.pi:
        angle += 2 * math.pi

    return angle
```

This prevents issues when angles wrap around.

---

## 10. Rotation Control Step

```python
def rotate_step(self):
```

This function performs one step of the control loop.

First the orientation error is calculated.

```python
error = self.normalize_angle(
    self.target_theta - self.current_theta
)
```

If the turtle has not reached the target:

```python
twist.angular.z = 1.0
```

If the target angle is reached:

```python
twist.angular.z = 0.0
```

The turtle stops.

---

## 11. Main Function

```python
def main(args=None):
```

This is where the program starts.

ROS 2 is initialized:

```python
rclpy.init(args=args)
```

Then the node is created.

```python
node = RotateRelative()
```

---

## 12. Desired Rotation

```python
desired_angle = math.radians(90)
```

This rotates the turtle **90 degrees** relative to its current orientation.

Students can change this value to test different rotations.

---

## 13. Wait for Pose Data

```python
while rclpy.ok() and node.current_theta is None:
    rclpy.spin_once(node)
```

This waits until the turtle pose is received.

---

## 14. Start the Rotation

```python
node.rotate(desired_angle)
```

The node calculates the target orientation.

---

## 15. Poll Until Rotation Completes

```python
while rclpy.ok() and node.rotating:
    rclpy.spin_once(node)
    node.rotate_step()
```

This loop:

1. processes incoming pose messages
2. checks the orientation
3. publishes velocity commands
4. stops when the target angle is reached

This is called **polling using `spin_once()`**.

---

## Summary

The node performs the following steps:

1. Read the turtle orientation
2. Calculate the target angle
3. Publish angular velocity
4. Continuously check orientation
5. Stop when the target angle is reached

This is a **simple feedback control loop**, commonly used in robotics.
