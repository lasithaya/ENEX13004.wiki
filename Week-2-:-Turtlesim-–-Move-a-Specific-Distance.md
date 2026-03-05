# ROS 2 Jazzy Turtlesim – Move a Specific Distance (Pose Feedback, Closed-Loop)

This tutorial improves the earlier “move a distance using time” approach by using **pose feedback** from turtlesim.

Instead of estimating distance with `distance = speed × time`, we subscribe to:

- **`/turtle1/pose`** (`turtlesim/msg/Pose`)

…and compute the **actual distance travelled** in the XY plane. This is a **closed-loop** approach (feedback control), which is closer to real robotics.

---

## What you will build

A ROS 2 node called `turtle_move_distance_pose` that:

- Publishes velocity commands (`geometry_msgs/Twist`) to **`/turtle1/cmd_vel`**
- Subscribes to pose (`turtlesim/Pose`) from **`/turtle1/pose`**
- Moves forward until it has travelled a **target distance**
- Stops automatically

---

## Assumptions about your environment

Your `~/.bashrc` already auto-sources:
- ROS 2 Jazzy: `source /opt/ros/jazzy/setup.bash`
- Your workspace: `source ~/ros2_ws/install/setup.bash`

If not, source manually in the terminal you use:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

---
# ROS 2 Turtlesim Pose Message

## Pose Message Structure

The turtlesim node publishes the turtle's position and motion information using the message type:

`turtlesim/msg/Pose`

This message is continuously published on the topic:

`/turtle1/pose`

---

## Message Definition

```
float32 x
float32 y
float32 theta
float32 linear_velocity
float32 angular_velocity
```

---

## Meaning of Each Field

| Field | Description |
|------|-------------|
| x | Current X position of the turtle |
| y | Current Y position of the turtle |
| theta | Orientation angle of the turtle (in radians) |
| linear_velocity | Forward movement speed |
| angular_velocity | Rotational speed |

---

## Example Message

If you run:

```bash
ros2 topic echo /turtle1/pose
```

You might see:

```
x: 5.54
y: 5.54
theta: 1.57
linear_velocity: 2.0
angular_velocity: 0.5
```

### Interpretation

- The turtle is located at position **(5.54 , 5.54)**
- The orientation **theta = 1.57 rad (~90°)**
- Moving forward with velocity **2.0**
- Rotating with angular velocity **0.5**

---

## Inspect the Message Definition

You can view the message definition directly using:

```bash
ros2 interface show turtlesim/msg/Pose
```








## 0) Install turtlesim (if needed)

```bash
sudo apt update
sudo apt install ros-jazzy-turtlesim
```

---

## 1) Start turtlesim (Terminal 1)

```bash
ros2 run turtlesim turtlesim_node
```

You should see the turtlesim window.

---

## 2) Create (or reuse) a package

### Option A (recommended): Reuse your existing turtlesim package
If you already have `turtle_control_pkg` from the earlier tutorial, reuse it and **skip** to section 3.

### Option B: Create a new package

```bash
cd ~/ros2_ws/src
ros2 pkg create turtle_control_pkg --build-type ament_python --dependencies rclpy geometry_msgs turtlesim
```

**Explanation**
- `geometry_msgs` provides `Twist`
- `turtlesim` provides the `Pose` message

> If you created `turtle_control_pkg` earlier **without** `turtlesim`, you can still use it.  
> Just ensure `turtlesim` is added as a dependency in `package.xml` later if required.

---

## 3) Create the pose-feedback distance controller node

Create this file:

```
~/ros2_ws/src/turtle_control_pkg/turtle_control_pkg/turtle_move_distance_pose.py
```

Paste the code:

```python
import math

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from turtlesim.msg import Pose


class TurtleMoveDistancePose(Node):
    def __init__(self):
        super().__init__('turtle_move_distance_pose')

        # Publisher: send velocity commands
        self.cmd_pub_ = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)

        # Subscriber: receive pose feedback
        self.pose_sub_ = self.create_subscription(Pose, '/turtle1/pose', self.pose_callback, 10)

        # Timer: control loop rate (10 Hz)
        self.dt_ = 0.1
        self.timer_ = self.create_timer(self.dt_, self.control_loop)

        # Motion parameters
        self.speed_ = 1.0          # forward speed (turtlesim units/s)
        self.target_dist_ = 3.0    # target travel distance (turtlesim units)

        # Pose tracking
        self.have_start_pose_ = False
        self.start_x_ = 0.0
        self.start_y_ = 0.0
        self.current_x_ = 0.0
        self.current_y_ = 0.0

        # State
        self.done_ = False

        self.get_logger().info(
            f'Started turtle_move_distance_pose: moving forward {self.target_dist_} units using /turtle1/pose feedback.'
        )

    def pose_callback(self, msg: Pose):
        # Save current pose
        self.current_x_ = msg.x
        self.current_y_ = msg.y

        # Capture start pose once (first received pose)
        if not self.have_start_pose_:
            self.start_x_ = msg.x
            self.start_y_ = msg.y
            self.have_start_pose_ = True
            self.get_logger().info(f'Start pose captured at x={self.start_x_:.2f}, y={self.start_y_:.2f}')

    def traveled_distance(self) -> float:
        # Euclidean distance from start pose to current pose
        dx = self.current_x_ - self.start_x_
        dy = self.current_y_ - self.start_y_
        return math.sqrt(dx * dx + dy * dy)

    def stop_turtle(self):
        msg = Twist()
        msg.linear.x = 0.0
        msg.angular.z = 0.0
        self.cmd_pub_.publish(msg)

    def control_loop(self):
        # Wait until we have pose feedback
        if not self.have_start_pose_:
            return

        if self.done_:
            # Ensure turtle stays stopped
            self.stop_turtle()
            return

        dist = self.traveled_distance()

        if dist < self.target_dist_:
            cmd = Twist()
            cmd.linear.x = self.speed_
            cmd.angular.z = 0.0  # straight line
            self.cmd_pub_.publish(cmd)
            self.get_logger().info(f'Distance: {dist:.2f}/{self.target_dist_:.2f}')
        else:
            self.stop_turtle()
            self.done_ = True
            self.get_logger().info(f'Target reached: {dist:.2f} units. Stopping turtle.')
            # Optional: stop timer to reduce logging/CPU
            self.timer_.cancel()


def main(args=None):
    rclpy.init(args=args)
    node = TurtleMoveDistancePose()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 4) Code explanation (key sections)

### 4.1 Pose subscription (feedback)
```python
self.pose_sub_ = self.create_subscription(Pose, '/turtle1/pose', self.pose_callback, 10)
```
- Turtlesim publishes the turtle position on `/turtle1/pose`
- We use it as feedback to measure how far we’ve actually moved

### 4.2 Capturing the start pose
```python
if not self.have_start_pose_:
    self.start_x_ = msg.x
    self.start_y_ = msg.y
    self.have_start_pose_ = True
```
- The first pose message is treated as the start reference

### 4.3 Measuring distance travelled (Euclidean distance)
```python
dx = self.current_x_ - self.start_x_
dy = self.current_y_ - self.start_y_
return math.sqrt(dx*dx + dy*dy)
```
- Computes the straight-line distance from start to current position

### 4.4 Control loop (closed-loop)
- If distance < target → keep publishing forward velocity
- Else → publish zero velocity and stop

---

## 5) Register the node in `setup.py`

Open:

```
~/ros2_ws/src/turtle_control_pkg/setup.py
```

Add this line under `console_scripts`:

```python
'turtle_move_distance_pose = turtle_control_pkg.turtle_move_distance_pose:main',
```

Example `entry_points`:

```python
entry_points={
    'console_scripts': [
        'turtle_vel_pub = turtle_control_pkg.turtle_vel_pub:main',
        'turtle_move_distance_pose = turtle_control_pkg.turtle_move_distance_pose:main',
    ],
},
```

---

## 6) Build and run

### Build
```bash
cd ~/ros2_ws
colcon build --symlink-install
```

### Run (Terminal 2)
```bash
ros2 run turtle_control_pkg turtle_move_distance_pose
```

The turtle should drive forward and stop after ~3 units.

---

## 7) Verify with ROS 2 CLI (optional)

### 7.1 Observe pose
```bash
ros2 topic echo /turtle1/pose
```

### 7.2 Observe cmd_vel
```bash
ros2 topic echo /turtle1/cmd_vel
```

---

## 8) Visualize with rqt_graph (optional)

Install rqt_graph if needed:

```bash
sudo apt update
sudo apt install ros-jazzy-rqt-graph
```

Run in Terminal 3:

```bash
rqt_graph
```

You should see:
- `turtle_move_distance_pose` **publishing** to `/turtle1/cmd_vel`
- `turtle_move_distance_pose` **subscribing** to `/turtle1/pose`
- `turtlesim` subscribing to `/turtle1/cmd_vel` and publishing `/turtle1/pose`

---

## 9) Experiments

### Change target distance
```python
self.target_dist_ = 5.0
```

### Change speed
```python
self.speed_ = 2.0
```

### Add a gentle curve (optional)
```python
cmd.angular.z = 0.3
```
> Note: if you curve, Euclidean distance from the start is **not** the same as path length.  
> For true path length, you would integrate step-to-step pose changes.

---

## End

You now have a **pose-feedback (closed-loop)** controller that moves turtlesim a specific distance using ROS 2 Jazzy.
