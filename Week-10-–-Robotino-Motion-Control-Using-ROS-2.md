# Week 10 – Robotino Motion Control Using ROS 2 Jazzy and the `velDrive` Web API

## Overview

In this tutorial, you will learn how to control a Robotino robot from ROS 2 Jazzy using the Robotino web interface API.

Unlike the newer REST API endpoint `/data/omnidrive`, this Robotino system uses the older CGI-based API:

```text
http://172.26.1.1/fcgi-bin/?{JSON_COMMAND}
```

The web interface sends velocity commands in the following format:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"velDrive", "vx":0, "vy":-0.3, "omega":0}
```

This means Robotino receives:

- `vx` → forward/backward velocity
- `vy` → sideways velocity
- `omega` → rotational velocity

This tutorial creates a ROS 2 node that:

- Subscribes to `/cmd_vel`
- Converts ROS 2 Twist messages into Robotino velocity commands
- Sends commands to Robotino using HTTP requests
- Allows Robotino to be controlled using the ROS 2 keyboard teleoperation package

---

# 1. Install Required Packages

Update the system:

```bash
sudo apt update
```

Install required Python libraries:

```bash
pip install requests
```

Install the ROS 2 keyboard teleoperation package:

```bash
sudo apt install ros-jazzy-teleop-twist-keyboard
```

---

# 2. Create a ROS 2 Workspace

Create a workspace:

```bash
mkdir -p ~/robotino_ws/src
cd ~/robotino_ws/src
```

---

# 3. Create a ROS 2 Python Package

Create the package:

```bash
ros2 pkg create --build-type ament_python robotino_drive
```

Move into the package:

```bash
cd robotino_drive
```

---

# 4. Create the Python Node

Create the Python node:

```bash
cd robotino_drive
mkdir robotino_drive
gedit robotino_drive/robotino_drive_node.py
```

Add the following code.

---

# 5. Complete Python Code

```python
#!/usr/bin/env python3

import json
import urllib.parse

import requests

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist


class RobotinoDriveNode(Node):

    def __init__(self):
        super().__init__('robotino_drive_node')

        self.robotino_ip = "172.26.1.1"

        self.subscription = self.create_subscription(
            Twist,
            '/cmd_vel',
            self.cmd_vel_callback,
            10
        )

        self.get_logger().info('Robotino Drive Node Started')

    def cmd_vel_callback(self, msg):

        vx = round(msg.linear.x, 2)
        vy = round(msg.linear.y, 2)
        omega = round(msg.angular.z, 2)

        cmd = {
            "TYPE": "velDrive",
            "vx": vx,
            "vy": vy,
            "omega": omega
        }

        json_cmd = json.dumps(cmd)

        url = (
            f"http://{self.robotino_ip}/fcgi-bin/?"
            f"{urllib.parse.quote(json_cmd)}"
        )

        try:
            response = requests.get(url, timeout=0.2)

            self.get_logger().info(
                f"vx={vx}, vy={vy}, omega={omega}"
            )

        except Exception as e:
            self.get_logger().error(f"Connection Error: {e}")


def main(args=None):
    rclpy.init(args=args)

    node = RobotinoDriveNode()

    rclpy.spin(node)

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# 6. Make the File Executable

```bash
chmod +x robotino_drive/robotino_drive_node.py
```

---

# 7. Modify `setup.py`

Open:

```bash
gedit setup.py
```

Replace the `entry_points` section with:

```python
entry_points={
    'console_scripts': [
        'robotino_drive_node = robotino_drive.robotino_drive_node:main',
    ],
},
```

---

# 8. Modify `package.xml`

Open:

```bash
gedit package.xml
```

Add the following dependencies inside the package:

```xml
<exec_depend>rclpy</exec_depend>
<exec_depend>geometry_msgs</exec_depend>
```

---

# 9. Build the Package

Go to the workspace:

```bash
cd ~/robotino_ws
```

Build:

```bash
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 10. Connect to the Robotino Network

Connect the computer to the Robotino Wi-Fi network.

Check communication:

```bash
ping 172.26.1.1
```

---

# 11. Run the Robotino Drive Node

Terminal 1:

```bash
cd ~/robotino_ws
source install/setup.bash

ros2 run robotino_drive robotino_drive_node
```

---

# 12. Run the Keyboard Teleoperation Node

Terminal 2:

```bash
source /opt/ros/jazzy/setup.bash

ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

---

# 13. Keyboard Controls

```text
Moving around:

   u    i    o
   j    k    l
   m    ,    .

q/z : increase/decrease max speeds
w/x : increase/decrease linear speed
e/c : increase/decrease angular speed
```

---

# 14. Understanding the Velocity Commands

Robotino uses omnidirectional drive control.

The command format is:

```json
{
  "TYPE": "velDrive",
  "vx": 0.0,
  "vy": 0.0,
  "omega": 0.0
}
```

Where:

| Parameter | Description |
|---|---|
| `vx` | Forward/backward velocity |
| `vy` | Sideways velocity |
| `omega` | Rotational velocity |

Example:

```json
{
  "TYPE": "velDrive",
  "vx": 0.3,
  "vy": 0.0,
  "omega": 0.0
}
```

moves Robotino forward.

---

# 15. Stop Command

Robotino stops when all velocities are zero:

```json
{
  "TYPE": "velDrive",
  "vx": 0.0,
  "vy": 0.0,
  "omega": 0.0
}
```

---

# 16. Testing the API Manually

You can directly test Robotino motion using a browser.

Example:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"velDrive","vx":0.2,"vy":0,"omega":0}
```

Or using Python:

```python
import requests

url = 'http://172.26.1.1/fcgi-bin/?{"TYPE":"velDrive","vx":0.2,"vy":0,"omega":0}'

requests.get(url)
```

---

# 17. Common Issues

## Robotino does not move

Check:

- Robotino Wi-Fi connection
- IP address
- Ping communication
- Emergency stop status

---

## Python requests module missing

Install:

```bash
pip install requests
```

---

## ROS 2 package not found

Ensure the workspace is sourced:

```bash
source ~/robotino_ws/install/setup.bash
```

---

# 18. Summary

In this tutorial, you:

- Created a ROS 2 Jazzy package
- Subscribed to `/cmd_vel`
- Sent Robotino velocity commands using the `velDrive` API
- Controlled Robotino using the ROS 2 keyboard teleoperation node
- Learned how Robotino omnidirectional motion commands work

This forms the foundation for:

- Autonomous navigation
- Joystick control
- ROS 2 teleoperation
- Vision-based navigation
- Mobile robot autonomy
