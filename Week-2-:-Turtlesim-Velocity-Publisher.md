# ROS 2 Jazzy Turtlesim Velocity Publisher Tutorial (Python, colcon + ament_python)

This tutorial creates a **ROS 2 Python node** that publishes **velocity commands** to `turtlesim` so the turtle moves automatically.

**Editor note:** Use VS Code (or any editor) only for editing/viewing files.  
All building and running is done in the **terminal**.

> This tutorial assumes your `~/.bashrc` already auto-sources:
> - ROS 2 Jazzy: `source /opt/ros/jazzy/setup.bash`
> - Your workspace: `source ~/ros2_ws/install/setup.bash`
>
> If your terminal does **not** recognize `ros2`, `colcon`, or your packages, source them manually:
> ```bash
> source /opt/ros/jazzy/setup.bash
> source ~/ros2_ws/install/setup.bash
> ```

---

## What you will build

A ROS 2 node called `turtle_vel_pub` that:
- Publishes `geometry_msgs/Twist` messages to `/turtle1/cmd_vel`
- Sends velocity commands at a fixed rate (timer)
- Makes the turtle drive in a gentle curve

---

## 0) Prerequisites

- ROS 2 **Jazzy** installed
- `colcon` installed
- `turtlesim` installed

### Install turtlesim (if missing)

```bash
sudo apt update
sudo apt install ros-jazzy-turtlesim
```

---

## 1) Start turtlesim (Terminal 1)

Run:

```bash
ros2 run turtlesim turtlesim_node
```

You should see the turtlesim window open.

---

## 2) Create a new package (or reuse an existing one)

### Option A (recommended): Create a dedicated package

```bash
cd ~/ros2_ws/src
ros2 pkg create turtle_control_pkg --build-type ament_python --dependencies rclpy geometry_msgs
```

**Explanation**
- `ament_python` creates a Python ROS 2 package
- `geometry_msgs` provides the `Twist` message (linear + angular velocity)

---

## 3) Create the velocity publisher node

Create this file:

```
~/ros2_ws/src/turtle_control_pkg/turtle_control_pkg/turtle_vel_pub.py
```

Paste the code:

```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist


class TurtleVelPublisher(Node):
    def __init__(self):
        super().__init__('turtle_vel_pub')

        # Publish Twist messages to control turtle velocity
        self.publisher_ = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)

        # Publish at 10 Hz
        self.timer_period_ = 0.1  # seconds
        self.timer_ = self.create_timer(self.timer_period_, self.timer_callback)

        self.get_logger().info('turtle_vel_pub started: publishing to /turtle1/cmd_vel at 10 Hz')

    def timer_callback(self):
        msg = Twist()

        # Linear velocity (forward speed) in m/s (turtlesim units)
        msg.linear.x = 1.0

        # Angular velocity (turning) in rad/s
        msg.angular.z = 0.7

        self.publisher_.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = TurtleVelPublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 4) Code explanation (key sections)

### 4.1 Twist message
`geometry_msgs/Twist` has:
- `linear.x, linear.y, linear.z` (translation)
- `angular.x, angular.y, angular.z` (rotation)

For turtlesim movement:
- `linear.x` controls forward/backward motion
- `angular.z` controls turning left/right

### 4.2 Publisher
```python
self.publisher_ = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)
```
- Publishes `Twist` messages to the topic `/turtle1/cmd_vel`
- Queue depth `10` buffers messages if needed

### 4.3 Timer
```python
self.timer_ = self.create_timer(0.1, self.timer_callback)
```
Calls `timer_callback()` every 0.1 seconds (10 Hz).

### 4.4 Publishing
```python
msg.linear.x = 1.0
msg.angular.z = 0.7
self.publisher_.publish(msg)
```
- Drives forward while turning → turtle moves in a curve

---

## 5) Register the node in setup.py

Open:

```
~/ros2_ws/src/turtle_control_pkg/setup.py
```

Add this to `entry_points`:

```python
entry_points={
    'console_scripts': [
        'turtle_vel_pub = turtle_control_pkg.turtle_vel_pub:main',
    ],
},
```

**Explanation**
- Creates the executable `turtle_vel_pub`
- Runs `main()` inside `turtle_vel_pub.py`

---

## 6) Build with colcon

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

If your terminal does not auto-source the workspace, run:

```bash
source ~/ros2_ws/install/setup.bash
```

---

## 7) Run the velocity publisher (Terminal 2)

In a second terminal:

```bash
ros2 run turtle_control_pkg turtle_vel_pub
```

You should see the turtle start moving in a curve.

Stop it with:

- `Ctrl + C`

---

## 8) Observe and verify with ROS 2 CLI

### 8.1 Check the topic exists
```bash
ros2 topic list
```

You should see:
- `/turtle1/cmd_vel`

### 8.2 Echo cmd_vel
```bash
ros2 topic echo /turtle1/cmd_vel
```

You should see `Twist` messages being published repeatedly.

---

## 9) Visualize with rqt_graph (optional)

Install rqt_graph if needed:

```bash
sudo apt update
sudo apt install ros-jazzy-rqt-graph
```

Run (Terminal 3):

```bash
rqt_graph
```

### What you should see
- Node `/turtlesim` subscribing to `/turtle1/cmd_vel`
- Node `/turtle_vel_pub` publishing to `/turtle1/cmd_vel`

If the graph looks empty:
- Uncheck **Hide Debug** (and other Hide options)
- Zoom in/out
- Ensure turtlesim + publisher are running

---

## 10) Useful variations

### Make the turtle go straight
```python
msg.linear.x = 1.0
msg.angular.z = 0.0
```

### Spin in place
```python
msg.linear.x = 0.0
msg.angular.z = 1.0
```

### Change speed
- Faster forward: increase `msg.linear.x`
- Faster turning: increase `msg.angular.z`
- Faster update rate: reduce `self.timer_period_` (e.g., `0.05` for 20 Hz)

---

## Troubleshooting

### Turtle does not move
- Confirm turtlesim is running:
  ```bash
  ros2 run turtlesim turtlesim_node
  ```
- Confirm you are publishing:
  ```bash
  ros2 topic echo /turtle1/cmd_vel
  ```

### “Package not found”
Source environment:
```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

---

## End

You now have a ROS 2 Jazzy Python node publishing velocity commands to `turtlesim`.
