# 🐢 ROS 2 Turtlesim Tutorial  
# Moving in a Straight Line (Class-Based Version)

---

## 📌 Overview

This tutorial demonstrates how to move the turtle in a straight line in **ROS 2** using a **class-based Python node**.

This is the recommended and professional approach for ROS 2 development.

---

# 🎯 Learning Objectives

After completing this tutorial, you will be able to:

- Create a class-based ROS 2 node
- Implement publishers and subscribers
- Use timers for control loops
- Compute travelled distance using pose feedback
- Understand and configure ROS 2 entry points

---

# 1️⃣ Run turtlesim

Open Terminal 1:

```bash

ros2 run turtlesim turtlesim_node
```

(Optional) Monitor pose:

```bash
ros2 topic echo /turtle1/pose
```

---

# 2️⃣ Create a ROS 2 Python Package

```bash

cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python turtle_straight --dependencies rclpy geometry_msgs turtlesim.msg math
```

---

# 3️⃣ Create the Node (Class-Based)

Create the file:

```
~/ros2_ws/src/turtle_straight/turtle_straight/move_straight.py
```

Paste the following code:

```python

import math
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from turtlesim.msg import Pose


class MoveStraight(Node):

    def __init__(self):
        super().__init__('move_straight_node')

        # Parameters
        self.declare_parameter('speed', 1.0)
        self.declare_parameter('distance', 2.0)

        self.speed = float(self.get_parameter('speed').value)
        self.target_distance = float(self.get_parameter('distance').value)

        # Publisher
        self.publisher_ = self.create_publisher(
            Twist,
            '/turtle1/cmd_vel',
            10
        )

        # Subscriber
        self.subscription = self.create_subscription(
            Pose,
            '/turtle1/pose',
            self.pose_callback,
            10
        )

        # State variables
        self.start_x = None
        self.start_y = None
        self.current_pose = None

        # Timer (20 Hz control loop)
        self.timer = self.create_timer(0.05, self.move)

        self.get_logger().info(
            f"Speed: {self.speed}, Distance: {self.target_distance}"
        )

    def pose_callback(self, msg):
        self.current_pose = msg

        if self.start_x is None:
            self.start_x = msg.x
            self.start_y = msg.y

    def move(self):

        if self.current_pose is None:
            return

        distance_moved = math.hypot(
            self.current_pose.x - self.start_x,
            self.current_pose.y - self.start_y
        )

        twist = Twist()

        if distance_moved < self.target_distance:
            twist.linear.x = self.speed
        else:
            twist.linear.x = 0.0
            self.publisher_.publish(twist)
            self.get_logger().info("Target reached. Stopping.")
            rclpy.shutdown()
            return

        self.publisher_.publish(twist)


def main(args=None):
    rclpy.init(args=args)
    node = MoveStraight()
    rclpy.spin(node)
    node.destroy_node()


if __name__ == '__main__':
    main()
```



# 4️⃣ Update setup.py (Entry Point Configuration)

Edit:

```
~/ros2_ws/src/turtle_straight/setup.py
```

Add the entry point:

```python
entry_points={
    'console_scripts': [
        'move_straight = turtle_straight.move_straight:main',
    ],
},
```

---

# Run the node

- Build the package
- Run turtle sim node
- Run the move_straight node

```
ros2 run turtle_straight move_straight --ros-args -p speed:=2.0 -p distance:=5.0
```





# 📖 Detailed Code Explanation

---

## 1️⃣ Class-Based Node

```python
class MoveStraight(Node):
```

The node inherits from `Node`, giving access to:

- Publishers
- Subscribers
- Timers
- Parameters
- Logging
- ROS 2 infrastructure

This is the recommended ROS 2 design pattern.

---

## 2️⃣ Parameters

```python
self.declare_parameter('speed', 1.0)
self.declare_parameter('distance', 2.0)
```

Parameters allow runtime configuration:

```bash
ros2 run turtle_straight move_straight --ros-args -p speed:=2.0 -p distance:=5.0
```

---

## 3️⃣ Publisher

```python
self.publisher_ = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)
```

Publishes velocity commands.

Forward motion:

```python
twist.linear.x = speed
```

---

## 4️⃣ Subscriber

```python
self.create_subscription(Pose, '/turtle1/pose', self.pose_callback, 10)
```

Receives pose updates and tracks distance travelled.

---

## 5️⃣ Timer-Based Control Loop

```python
self.timer = self.create_timer(0.05, self.move)
```

Runs at 20 Hz.

This replaces ROS 1 `rospy.Rate()` loops.

---

## 6️⃣ Distance Calculation

```python
distance_moved = math.hypot(...)
```

Implements Euclidean distance:

\[
d = \sqrt{(x - x_0)^2 + (y - y_0)^2}
\]

Ensures accurate stopping.

---

# 🔑 What Is an Entry Point?

An **entry point** connects a terminal command to a Python function.

In `setup.py`:

```python
'move_straight = turtle_straight.move_straight:main'
```

This means:

| Part | Meaning |
|------|----------|
| move_straight | Executable name used in terminal |
| turtle_straight.move_straight | Python module (package.file) |
| main | Function to execute |

When you run:

```bash
ros2 run turtle_straight move_straight
```

ROS 2:

1. Looks up the entry point
2. Finds the `main()` function
3. Executes it

Without an entry point, `ros2 run` will not work.

---

# 🏗 Why Entry Points Are Important

- Registers executables during `colcon build`
- Makes Python scripts behave like ROS nodes
- Allows clean deployment
- Integrates with ROS 2 build system

---

# 🔄 ROS 1 vs ROS 2 Execution

| ROS 1 | ROS 2 |
|--------|--------|
| rosrun | ros2 run |
| Executable file directly | Entry point in setup.py |
| Catkin | ament + colcon |

---

# ✅ Expected Behaviour

The turtle:

- Moves forward
- Monitors pose
- Stops exactly at target distance

---

# 🚀 Suggested Extensions

- Add angular alignment
- Implement PID control
- Add launch file
- Convert to Lifecycle Node
- Integrate into multi-node system

---
