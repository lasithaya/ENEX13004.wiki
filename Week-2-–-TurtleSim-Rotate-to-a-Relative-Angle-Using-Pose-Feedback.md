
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

