# 🐢 ROS 2 Turtlesim – Move in a Straight Line

This tutorial demonstrates how to move the turtle in a straight line using **ROS 2 (rclpy)**.

---

# 1️⃣ Run Turtlesim

Open Terminal 1:

```bash
source /opt/ros/<your_distro>/setup.bash
ros2 run turtlesim turtlesim_node
```

(Optional) Check the turtle pose in another terminal:

```bash
source /opt/ros/<your_distro>/setup.bash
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

# 3️⃣ Create the Python Node

Create this file:

```
~/ros2_ws/src/turtle_straight/turtle_straight/move_straight.py
```

Paste the following code:

```python
#!/usr/bin/env python3

import math
import rclpy
from rclpy.node import Node

from geometry_msgs.msg import Twist
from turtlesim.msg import Pose


class MoveStraight(Node):

    def __init__(self):
        super().__init__('move_straight')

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

        self.start_x = None
        self.start_y = None
        self.current_pose = None

        # Timer (20 Hz)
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
            self.get_logger().info("Target distance reached. Stopping.")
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

Make it executable:

```bash
chmod +x turtle_straight/turtle_straight/move_straight.py
```

---

# 4️⃣ Update setup.py

Edit:

```
~/ros2_ws/src/turtle_straight/setup.py
```

Add inside `entry_points`:

```python
entry_points={
    'console_scripts': [
        'move_straight = turtle_straight.move_straight:main',
    ],
},
```

---

# 5️⃣ Build the Workspace

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

---

# 6️⃣ Run the Node

```bash
ros2 run turtle_straight move_straight
```

Override parameters (example):

```bash
ros2 run turtle_straight move_straight --ros-args -p distance:=5.0 -p speed:=2.0
```

---

# 📘 Code Explanation

This section explains how the program works.

---

## 1️⃣ Imports

```python
import math
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from turtlesim.msg import Pose
```

- `rclpy` → ROS 2 Python client library  
- `Node` → Base class for ROS 2 nodes  
- `Twist` → Velocity command message  
- `Pose` → Turtle position feedback  
- `math` → Used to calculate travelled distance  

---

## 2️⃣ Node Initialization

```python
class MoveStraight(Node):
```

This defines a ROS 2 node called `move_straight`.

Inside `__init__()`:

- Declares parameters (`speed`, `distance`)
- Creates:
  - A **publisher** to `/turtle1/cmd_vel`
  - A **subscriber** to `/turtle1/pose`
- Creates a **timer** that runs every 0.05 seconds (20 Hz)

---

## 3️⃣ Publisher

```python
self.publisher_ = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)
```

This sends velocity commands to move the turtle.

- `linear.x` → forward speed  
- `angular.z` → rotation  

---

## 4️⃣ Subscriber

```python
self.subscription = self.create_subscription(
    Pose,
    '/turtle1/pose',
    self.pose_callback,
    10
)
```

This reads the turtle's current position.

The callback:

```python
def pose_callback(self, msg):
```

- Stores the current position
- Saves the starting position when first received

---

## 5️⃣ Distance Calculation

```python
distance_moved = math.hypot(
    self.current_pose.x - self.start_x,
    self.current_pose.y - self.start_y
)
```

Uses the Euclidean distance formula:

\[
distance = \sqrt{(x - x_0)^2 + (y - y_0)^2}
\]

This ensures accurate stopping.

---

## 6️⃣ Motion Control Logic

```python
if distance_moved < self.target_distance:
    twist.linear.x = self.speed
else:
    twist.linear.x = 0.0
```

- If distance not reached → move forward  
- If reached → stop and shutdown  

---

## 7️⃣ Main Function

```python
rclpy.init()
rclpy.spin(node)
```

- Initializes ROS 2
- Keeps the node running
- Shuts down when finished

---

# 🔄 ROS 1 → ROS 2 Differences

| ROS 1 | ROS 2 |
|-------|-------|
| rospy | rclpy |
| rospy.Rate() | create_timer() |
| rosrun | ros2 run |
| rostopic | ros2 topic |

---

# ✅ Expected Result

The turtle:

- Moves forward  
- Monitors its pose  
- Stops exactly at the desired distance  

---
