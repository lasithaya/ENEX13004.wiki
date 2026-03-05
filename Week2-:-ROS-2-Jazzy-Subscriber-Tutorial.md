# ROS 2 Jazzy Subscriber Tutorial (Works with the Earlier Timer Publisher)

This tutorial adds **only a subscriber node** that listens to the `/chatter` topic published by the **timer publisher node** you created in the earlier tutorial.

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

A ROS 2 node called `listener` that:
- Subscribes to the topic **`/chatter`**
- Receives `std_msgs/String` messages
- Prints each received message to the terminal

---

## 0) Prerequisites

- ROS 2 **Jazzy** installed
- Your earlier **timer publisher** is available (publishing to `/chatter`)
- A ROS 2 workspace at `~/ros2_ws`

Optional (for visualization): `rqt_graph` installed.

### Install rqt_graph (optional)

```bash
sudo apt update
sudo apt install ros-jazzy-rqt-graph
```

---

## 1) Choose where to add the subscriber

You have two common options:

### Option A (recommended): Add `listener.py` to the SAME package as your timer publisher
If your earlier tutorial package is, for example, `timer_pub_pkg` (or similar), you will:
- add `listener.py` inside that same package folder
- add a new entry point in the same `setup.py`
- rebuild the workspace

### Option B: Create a NEW package just for the subscriber
If you prefer a clean separation, create a new package (example name: `timer_sub_pkg`).

This tutorial uses **Option A** (same package) because it keeps publisher + subscriber together.

---

## 2) Create the subscriber node file

Inside your existing package, create:

```
~/ros2_ws/src/<YOUR_PKG_NAME>/<YOUR_PKG_NAME>/listener.py
```

Replace `<YOUR_PKG_NAME>` with the package name from the earlier tutorial (example: `timer_pub_pkg`).

Paste this code:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class Listener(Node):
    def __init__(self):
        super().__init__('listener')

        # Subscribe to /chatter (String messages)
        self.subscription_ = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10
        )

        self.get_logger().info('Listener started. Subscribing to /chatter.')

    def listener_callback(self, msg: String):
        self.get_logger().info(f'Received: "{msg.data}"')


def main(args=None):
    rclpy.init(args=args)
    node = Listener()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 3) Subscriber code explanation (key sections)

### 3.1 Imports

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
```

- `rclpy` provides ROS 2 Python APIs
- `Node` is the base class for nodes
- `String` is the message type being received

### 3.2 Create a subscription

```python
self.subscription_ = self.create_subscription(String, 'chatter', self.listener_callback, 10)
```

- Subscribes to topic `chatter` (appears as `/chatter`)
- Calls `listener_callback` every time a message arrives
- `10` is the queue depth

### 3.3 Callback function

```python
def listener_callback(self, msg):
    ...
```

- Runs for **every incoming message**
- `msg.data` contains the published string

---

## 4) Register the subscriber in `setup.py`

Open your package `setup.py`:

```
~/ros2_ws/src/<YOUR_PKG_NAME>/setup.py
```

In `entry_points`, add **one new line** for the subscriber:

```python
entry_points={
    'console_scripts': [
        # Keep your existing publisher entry point here
        # Example:
        # 'talker_timer = <YOUR_PKG_NAME>.talker_timer:main',

        # Add the subscriber entry point:
        'listener = <YOUR_PKG_NAME>.listener:main',
    ],
},
```

### Important
- Do **not** delete your existing publisher entry point.
- Replace `<YOUR_PKG_NAME>` with your actual package name.

---

## 5) Build with colcon

From the workspace root:

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

**Explanation**
- `--symlink-install` is recommended for Python development.
- It helps changes in `src/` reflect more easily.

---

## 6) Run the subscriber (listener)

### Terminal 1: Start your timer publisher (from the earlier tutorial)
Example (your command may differ depending on package/node name):

```bash
ros2 run <YOUR_PKG_NAME> <PUBLISHER_EXECUTABLE>
```

### Terminal 2: Run the subscriber

```bash
ros2 run <YOUR_PKG_NAME> listener
```

You should see output like:

```
[INFO] [listener]: Received: "Hello ROS 2! count=0"
[INFO] [listener]: Received: "Hello ROS 2! count=1"
...
```

---

## 7) Visualize publisher/subscriber connections with rqt_graph (optional)

### Step 1: Make sure both nodes are running
- Terminal 1: your **timer publisher**
- Terminal 2: `listener`

### Step 2: Run rqt_graph in a third terminal

```bash
rqt_graph
```

### Step 3: If the graph looks empty
In the rqt_graph window:
- Uncheck **Hide Debug** (and other Hide options)
- Zoom in/out
- Ensure both nodes are running

### What you should see
- The publisher node publishing to topic `/chatter`
- The `/listener` node subscribing to topic `/chatter`

---

## 8) Quick checks using ROS 2 CLI

List topics:

```bash
ros2 topic list
```

Echo messages (optional):

```bash
ros2 topic echo /chatter
```

---

## Troubleshooting

### “Package not found”
Source environment manually:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

### “listener executable not found”
- Confirm you added the entry point in `setup.py`
- Rebuild and source:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

## End

You now have a ROS 2 Jazzy **subscriber** node that listens to your earlier timer publisher on `/chatter`.
