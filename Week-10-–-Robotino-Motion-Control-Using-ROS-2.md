# Week 10 – Robotino Motion Control Using ROS 2 Jazzy and the `velDrive` Web API

## Overview

In this tutorial, you will learn how to control a Robotino robot from ROS 2 Jazzy using the Robotino web interface API.

This Robotino system uses the older CGI-based web API:

```text
http://172.26.1.1/fcgi-bin/?{JSON_COMMAND}
```

The velocity command used by the Robotino web interface is:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"velDrive","vx":0,"vy":-0.3,"omega":0}
```

In the browser and Python request, this command is URL encoded as:

```text
http://172.26.1.1/fcgi-bin/?{%22TYPE%22:%22velDrive%22,%20%22vx%22:0,%20%22vy%22:-0.3,%20%22omega%22:0}
```

This tutorial creates a ROS 2 node that:

- Subscribes to `/cmd_vel`
- Reads linear and angular velocity commands
- Converts the ROS 2 `Twist` message into Robotino `velDrive` commands
- Sends velocity commands to Robotino using HTTP requests

---

# 1. Install Required Packages

Update the system:

```bash
sudo apt update
```

Install the Python `requests` library:

```bash
pip install requests
```

If `pip install requests` does not work on Ubuntu 24.04, use:

```bash
sudo apt install python3-requests
```

---

# 2. Create a ROS 2 Workspace

Create a workspace if you do not already have one:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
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

Open the Python node file:

```bash
gedit robotino_drive/robotino_drive_node.py
```

Add the following code.

---

# 5. Complete Python Code

```python
#!/usr/bin/env python3

import requests
import time

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist


class RobotinoDriveNode(Node):

    def __init__(self):
        super().__init__('robotino_drive_node')

        self.subscription = self.create_subscription(
            Twist,
            '/cmd_vel',
            self.cmd_vel_callback,
            1
        )

        self.previous_command = (0.0, 0.0, 0.0)

        self.last_cmd_vel_time = time.time()
        self.cmd_vel_timeout = 1.0

        self.timer = self.create_timer(
            0.1,
            self.check_timeout
        )

        self.active = False

        self.get_logger().info('Robotino Drive Node Started')

    def cmd_vel_callback(self, msg):

        self.last_cmd_vel_time = time.time()
        self.active = True

        vx = round(msg.linear.x, 2)
        vy = round(msg.linear.y, 2)
        omega = round(msg.angular.z, 2)

        # If forward velocity is zero, send stop command
        if vx == 0.0:
            self.send_stop_command()
            self.previous_command = (0.0, 0.0, 0.0)
            return

        current_command = (vx, vy, omega)

        inc_vx = round(
            current_command[0] - self.previous_command[0],
            2
        )

        inc_vy = round(
            current_command[1] - self.previous_command[1],
            2
        )

        inc_omega = round(
            current_command[2] - self.previous_command[2],
            2
        )

        self.send_command(
            inc_vx,
            inc_vy,
            inc_omega
        )

        self.previous_command = current_command

    def check_timeout(self):

        current_time = time.time()

        if (
            self.active and
            (current_time - self.last_cmd_vel_time)
            > self.cmd_vel_timeout
        ):

            self.get_logger().warn(
                'No /cmd_vel received. Sending stop command.'
            )

            self.send_stop_command()

            self.active = False
            self.previous_command = (0.0, 0.0, 0.0)

    def send_command(self, vx, vy, omega):

        url = (
            'http://172.26.1.1/fcgi-bin/'
            '?{%22TYPE%22:%22velDrive%22,'
            f'%20%22vx%22:{vx},'
            f'%20%22vy%22:{vy},'
            f'%20%22omega%22:{omega}'
            '}'
        )

        try:
            response = requests.get(
                url,
                timeout=0.3
            )

            self.get_logger().info(
                f'Sent increment vx={vx}, '
                f'vy={vy}, '
                f'omega={omega}, '
                f'Status={response.status_code}'
            )

        except Exception as e:
            self.get_logger().error(
                f'HTTP Request Failed: {e}'
            )

    def send_stop_command(self):

        stop_url = (
            'http://172.26.1.1/fcgi-bin/'
            '?{%22TYPE%22:%22stop%22}'
        )

        try:
            response = requests.get(
                stop_url,
                timeout=0.3
            )

            self.get_logger().info(
                f'Sent Robotino STOP command. '
                f'Status={response.status_code}'
            )

        except Exception as e:
            self.get_logger().error(
                f'STOP Request Failed: {e}'
            )

    def stop_robot(self):

        self.send_stop_command()

        self.get_logger().info('Stopping Robotino...')


def main(args=None):

    rclpy.init(args=args)

    node = RobotinoDriveNode()

    try:
        rclpy.spin(node)

    except KeyboardInterrupt:
        node.stop_robot()

    node.destroy_node()

    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# 6. Important Note About Direction Mapping

If forward and backward motion are reversed, change:

```python
vx = round(msg.linear.x, 2)
```

to:

```python
vx = round(-msg.linear.x, 2)
```

If sideways motion is reversed, change:

```python
vy = round(msg.linear.y, 2)
```

to:

```python
vy = round(-msg.linear.y, 2)
```

If rotation is reversed, change:

```python
omega = round(msg.angular.z * 30.0, 2)
```

to:

```python
omega = round(-msg.angular.z * 30.0, 2)
```

---

# 7. Make the Python File Executable

Run:

```bash
chmod +x robotino_drive/robotino_drive_node.py
```

---

# 8. Modify `setup.py`

Open:

```bash
cd ..
gedit setup.py
```

Find the `entry_points` section and replace it with:

```python
entry_points={
    'console_scripts': [
        'robotino_drive_node = robotino_drive.robotino_drive_node:main',
    ],
},
```

---

# 9. Modify `package.xml`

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

# 10. Build the Package

Go to the workspace:

```bash
cd ~/ros2_ws
```

Build the package:

```bash
colcon build --packages-select robotino_drive
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 11. Connect to the Robotino Network

Connect your computer to the Robotino Wi-Fi network.

Check communication:

```bash
ping 172.26.1.1
```

You can also test the working Robotino velocity command directly:

```bash
python3 -c "import requests; print(requests.get('http://172.26.1.1/fcgi-bin/?{%22TYPE%22:%22velDrive%22,%20%22vx%22:0,%20%22vy%22:-0.3,%20%22omega%22:0}', timeout=3).status_code)"
```

If the status code is `200`, the Robotino web API is reachable.

---

# 12. Run the Robotino Drive Node

Open Terminal 1:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run robotino_drive robotino_drive_node
```

You should see:

```text
Robotino Drive Node Started
```

---

# 13. Test Motion Using `/cmd_vel`

Open Terminal 2:

```bash
cd ~/ros2_ws
source install/setup.bash
```

## Move Forward

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.3, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" -r 5
```

## Move Backward

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: -0.3, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" -r 5
```

## Move Sideways Left

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.3, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" -r 5
```

## Move Sideways Right

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: -0.3, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" -r 5
```

## Rotate Left

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}" -r 5
```

## Rotate Right

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: -1.0}}" -r 5
```

## Stop

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" -1
```

---

# 14. Understanding the Velocity Command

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

| Parameter | Description |
|---|---|
| `vx` | Forward/backward velocity |
| `vy` | Sideways velocity |
| `omega` | Rotational velocity |

The ROS 2 node builds a URL in the same format used by the Robotino web interface:

```text
http://172.26.1.1/fcgi-bin/?{%22TYPE%22:%22velDrive%22,%20%22vx%22:0.3,%20%22vy%22:0,%20%22omega%22:0}
```

---

# 15. Stop Command

Robotino stops when all velocity values are zero:

```json
{
  "TYPE": "velDrive",
  "vx": 0.0,
  "vy": 0.0,
  "omega": 0.0
}
```

The equivalent URL is:

```text
http://172.26.1.1/fcgi-bin/?{%22TYPE%22:%22velDrive%22,%20%22vx%22:0,%20%22vy%22:0,%20%22omega%22:0}
```

---

# 16. Common Issues

## Robotino does not move

Check:

- Robotino is powered on
- Emergency stop is released
- Computer is connected to Robotino Wi-Fi
- Robotino IP address is `172.26.1.1`
- The browser command works
- The ROS 2 node prints `Status Code: 200`

---

## Python command works but ROS 2 node does not move Robotino

Rebuild and source the workspace again:

```bash
cd ~/ros2_ws
colcon build --packages-select robotino_drive
source install/setup.bash
```

Make sure the Python file is executable:

```bash
chmod +x ~/ros2_ws/src/robotino_drive/robotino_drive/robotino_drive_node.py
```

Also confirm that the correct file is being used by ROS 2:

```bash
ros2 pkg prefix robotino_drive
```

---

## Robot moves sideways instead of forward

Swap or change the sign of `vx` and `vy` in the Python code.

For example, if the robot moves sideways when you publish `linear.x`, change:

```python
vx = round(msg.linear.x, 2)
vy = round(msg.linear.y, 2)
```

to:

```python
vx = round(msg.linear.y, 2)
vy = round(msg.linear.x, 2)
```

---

# 17. Summary

In this tutorial, you:

- Created a ROS 2 Jazzy Python package
- Created a Robotino drive node
- Subscribed to `/cmd_vel`
- Sent Robotino `velDrive` commands using the CGI web API
- Tested Robotino motion using direct ROS 2 topic publishing

This forms the foundation for:

- Autonomous navigation
- Joystick-based control
- Vision-based navigation
- Mobile robot autonomy
