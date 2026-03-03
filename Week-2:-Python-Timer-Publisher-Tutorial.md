# ROS 2 Python Timer Publisher Tutorial (Jazzy, colcon + ament_python)

This tutorial extends the basic Colcon workflow by creating a **ROS 2 Jazzy** Python node that uses a **timer** to publish messages repeatedly.

**VS Code (or any editor) is used only for editing and viewing files.**  
All building and running is done in the **terminal**.

---

## What you will build

A ROS 2 package containing a node called `talker_timer` that:
- Creates a publisher on the topic `/chatter`
- Publishes a string message every **0.5 seconds**
- Increments a counter each time it publishes

---

## Prerequisites

- ROS 2 **Jazzy** installed
- `colcon` installed
- A ROS 2 workspace (we will create one if you do not have it)

In a new terminal, source ROS 2 Jazzy:

```bash
source /opt/ros/jazzy/setup.bash
```

---

## 1) Create (or reuse) a workspace

If you already have `~/ros2_ws`, you can reuse it.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

**Explanation**
- `ros2_ws` is the workspace root
- `src/` is where your packages live

---

## 2) Create a Python package

Go into `src` and create a package named `timer_pub_pkg`:

```bash
cd ~/ros2_ws/src
ros2 pkg create timer_pub_pkg --build-type ament_python --dependencies rclpy std_msgs
```

**Explanation**
- `--build-type ament_python` creates a Python ROS 2 package
- `rclpy` is the ROS 2 Python library
- `std_msgs` provides standard message types like `String`

Your folder will look like:

```
timer_pub_pkg/
 ├── package.xml
 ├── setup.py
 ├── setup.cfg
 └── timer_pub_pkg/
```

---

## 3) Create the timer publisher node

Create this file (edit using VS Code or any editor):

```
~/ros2_ws/src/timer_pub_pkg/timer_pub_pkg/talker_timer.py
```

Paste the code below:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class TalkerTimer(Node):
    def __init__(self):
        super().__init__('talker_timer')

        # 1) Create a publisher that publishes String messages on the topic /chatter
        self.publisher_ = self.create_publisher(String, 'chatter', 10)

        # 2) Create a counter so we can see multiple messages
        self.count_ = 0

        # 3) Create a timer that calls self.timer_callback every 0.5 seconds
        timer_period = 0.5  # seconds
        self.timer_ = self.create_timer(timer_period, self.timer_callback)

        self.get_logger().info('Talker timer node started. Publishing on /chatter every 0.5s.')

    def timer_callback(self):
        # Create the message
        msg = String()
        msg.data = f'Hello ROS 2! count={self.count_}'

        # Publish the message
        self.publisher_.publish(msg)

        # Log to terminal
        self.get_logger().info(f'Publishing: "{msg.data}"')

        # Increment counter
        self.count_ += 1


def main(args=None):
    rclpy.init(args=args)
    node = TalkerTimer()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 4) Code explanation (by section)

### 4.1 Imports

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
```

- `rclpy` provides ROS 2 Python APIs
- `Node` is the base class for ROS 2 nodes
- `String` is a message type from `std_msgs`

### 4.2 Create a Node

```python
class TalkerTimer(Node):
    def __init__(self):
        super().__init__('talker_timer')
```

- Defines a node class
- Registers the node name as `talker_timer` in the ROS graph

### 4.3 Create a publisher

```python
self.publisher_ = self.create_publisher(String, 'chatter', 10)
```

- Creates a publisher of type `String`
- Publishes on topic `chatter` (which appears as `/chatter`)
- `10` is the queue size (QoS history depth)

### 4.4 Create a timer

```python
timer_period = 0.5
self.timer_ = self.create_timer(timer_period, self.timer_callback)
```

- Calls `timer_callback()` every 0.5 seconds
- This is how we publish messages repeatedly without using a loop + sleep

### 4.5 Publish inside the callback

```python
msg = String()
msg.data = f'Hello ROS 2! count={self.count_}'
self.publisher_.publish(msg)
```

- Creates the message object
- Assigns the string text
- Publishes the message

---

## 5) Register the node as a console script (setup.py)

Open:

```
~/ros2_ws/src/timer_pub_pkg/setup.py
```

In the `entry_points` section, add:

```python
entry_points={
    'console_scripts': [
        'talker_timer = timer_pub_pkg.talker_timer:main',
    ],
},
```

**Explanation**
- Creates a runnable command named `talker_timer`
- It executes `main()` inside `timer_pub_pkg/talker_timer.py`

---

## 6) Build with colcon

Go back to workspace root and build:

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

**Explanation**
- Builds all packages (or just this one if it is the only package)
- `--symlink-install` helps Python development update faster

---

## 7) Source the workspace

```bash
source ~/ros2_ws/install/setup.bash
```

**Explanation**
- Makes the newly built package discoverable to `ros2 run`

---

## 8) Run the timer publisher

In terminal:

```bash
ros2 run timer_pub_pkg talker_timer
```

You should see repeated messages like:

```
[INFO] [talker_timer]: Publishing: "Hello ROS 2! count=0"
[INFO] [talker_timer]: Publishing: "Hello ROS 2! count=1"
...
```

---

## 9) Verify messages are being published (in a second terminal)

Open a **second terminal** and source ROS 2 + your workspace:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

### 9.1 List topics

```bash
ros2 topic list
```

You should see:

- `/chatter`

### 9.2 Echo the topic

```bash
ros2 topic echo /chatter
```

You should see the messages printing repeatedly.

---

## 10) Useful variations

### Change the timer frequency

- 1 Hz (once per second): `timer_period = 1.0`
- 10 Hz (ten per second): `timer_period = 0.1`

### Stop the node

Press:

- `Ctrl + C`

---

## Troubleshooting

### “Package not found” when running `ros2 run`
Make sure you sourced the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

### Changes not showing after editing Python file
Rebuild with symlink install:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

## End

You now have a ROS 2 Jazzy node that publishes messages repeatedly using a timer.
