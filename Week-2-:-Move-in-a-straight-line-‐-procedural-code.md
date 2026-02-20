# turtlesim Tutorial (ROS 2)
# Moving in a Straight Line (Without Using a Class)

---

## 📌 Overview

This tutorial demonstrates how to move the turtle in a straight line in **ROS 2** using a procedural (non-class-based) Python node.

Unlike many ROS 2 examples, this implementation:
- Does NOT use a custom class
- Uses global variables and standalone functions
- Closely resembles the original ROS 1 tutorial structure

---

## 🎯 Learning Objectives

After completing this tutorial, you will understand:

- How to create a publisher in ROS 2
- How to subscribe to a topic
- How to use timers
- How to compute travelled distance
- How to stop a robot using pose feedback

---

# 1️⃣ Run turtlesim

Open Terminal 1:

```bash
source /opt/ros/<your_distro>/setup.bash
ros2 run turtlesim turtlesim_node
```

(Optional) Monitor pose:

```bash
ros2 topic echo /turtle1/pose
```

---

# 2️⃣ Create a ROS 2 Python Package

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python turtle_straight
```

---

# 3️⃣ Create the Node (Procedural Version)

Create:

```
~/ros2_ws/src/turtle_straight/turtle_straight/move_straight.py
```

Paste the following code:

```python
#!/usr/bin/env python3

import math
import rclpy
from geometry_msgs.msg import Twist
from turtlesim.msg import Pose

# Global variables
start_x = None
start_y = None
current_pose = None
speed = 1.0
target_distance = 2.0
publisher = None


def pose_callback(msg):
    global start_x, start_y, current_pose

    current_pose = msg

    if start_x is None:
        start_x = msg.x
        start_y = msg.y


def move():
    global current_pose, start_x, start_y

    if current_pose is None:
        return

    distance_moved = math.hypot(
        current_pose.x - start_x,
        current_pose.y - start_y
    )

    twist = Twist()

    if distance_moved < target_distance:
        twist.linear.x = speed
    else:
        twist.linear.x = 0.0
        publisher.publish(twist)
        print("Target reached. Stopping.")
        rclpy.shutdown()
        return

    publisher.publish(twist)


def main(args=None):
    global publisher

    rclpy.init(args=args)

    node = rclpy.create_node('move_straight_node')

    publisher = node.create_publisher(
        Twist,
        '/turtle1/cmd_vel',
        10
    )

    node.create_subscription(
        Pose,
        '/turtle1/pose',
        pose_callback,
        10
    )

    node.create_timer(0.05, move)

    rclpy.spin(node)

    node.destroy_node()


if __name__ == '__main__':
    main()
```

Make executable:

```bash
chmod +x turtle_straight/turtle_straight/move_straight.py
```

---

# 4️⃣ Update setup.py

Edit:

```
~/ros2_ws/src/turtle_straight/setup.py
```

Add:

```python
entry_points={
    'console_scripts': [
        'move_straight = turtle_straight.move_straight:main',
    ],
},
```

---

# 5️⃣ Build and Run

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
ros2 run turtle_straight move_straight
```

---

# 📖 Detailed Code Explanation

---

## 1️⃣ Why No Class?

In ROS 2, most examples use a class that inherits from `Node`.  
However, this example:

- Uses `rclpy.create_node()` directly
- Uses global variables
- Mimics ROS 1 procedural style

This helps beginners transition from ROS 1 to ROS 2.

---

## 2️⃣ Global Variables

```python
start_x = None
start_y = None
current_pose = None
```

These store:

- Initial position
- Current position
- Travel tracking

---

## 3️⃣ Subscriber Callback

```python
def pose_callback(msg):
```

Runs whenever new pose data arrives.

- Stores current position
- Saves initial position only once

---

## 4️⃣ Timer-Based Control Loop

```python
node.create_timer(0.05, move)
```

- Executes `move()` every 0.05 seconds
- Replaces ROS 1 `rospy.Rate()`

---

## 5️⃣ Distance Calculation

```python
distance_moved = math.hypot(
    current_pose.x - start_x,
    current_pose.y - start_y
)
```

Uses Euclidean distance:

\[
d = \sqrt{(x - x_0)^2 + (y - y_0)^2}
\]

This ensures accurate stopping.

---

## 6️⃣ Motion Logic

```python
if distance_moved < target_distance:
    twist.linear.x = speed
else:
    twist.linear.x = 0.0
```

- If target not reached → move forward
- If reached → stop and shutdown

---

## 7️⃣ rclpy.spin()

```python
rclpy.spin(node)
```

Keeps the node alive and processes callbacks.

---

# 🔄 ROS 1 vs ROS 2 Comparison

| ROS 1 | ROS 2 |
|--------|--------|
| rospy.init_node() | rclpy.init() |
| rospy.Publisher | node.create_publisher |
| rospy.Subscriber | node.create_subscription |
| rospy.Rate() | node.create_timer |
| rosrun | ros2 run |

---

# ✅ Expected Behaviour

The turtle:

- Moves forward
- Tracks travelled distance
- Stops exactly at target distance

---

# 🚀 Suggested Extensions

- Add parameter support
- Add angular correction
- Implement PID control
- Add launch file
- Convert to class-based version

---
