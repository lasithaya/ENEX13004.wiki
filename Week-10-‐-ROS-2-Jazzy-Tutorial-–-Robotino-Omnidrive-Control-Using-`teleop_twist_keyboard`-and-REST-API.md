# ROS 2 Jazzy Tutorial – Robotino Omnidrive Control Using `teleop_twist_keyboard` and REST API

## Robotino REST API Documentation

Official Robotino REST API documentation:

https://wiki.openrobotino.org/Rest_api.html

---

# 1. Tutorial Overview

This tutorial shows how to control Robotino's omnidirectional drive using **ROS 2 Jazzy**, the standard ROS 2 keyboard teleoperation package, and the **Robotino REST API**.

Instead of writing a custom keyboard joystick node, this tutorial uses:

```bash
ros-jazzy-teleop-twist-keyboard
```

This package publishes velocity commands to:

```bash
/cmd_vel
```

The custom Robotino node subscribes to `/cmd_vel` and sends the velocity command to Robotino using the REST API endpoint:

```bash
/data/omnidrive
```

The Robotino REST API command format is:

```python
[vx, vy, omega]
```

where:

```text
vx     = x velocity in m/s
vy     = y velocity in m/s
omega  = rotational velocity in rad/s
```

Robotino must receive velocity commands periodically at least every **200 ms**.

If no data is received for more than **200 ms**, Robotino will stop automatically.

Therefore, the Robotino REST bridge node sends the latest velocity command every:

```bash
100 ms
```

which is equivalent to:

```bash
10 Hz
```

---

# 2. ROS 2 System Design

This tutorial uses two components:

## Component 1: Standard ROS 2 Keyboard Teleoperation

This is provided by:

```bash
teleop_twist_keyboard
```

It publishes velocity commands to:

```bash
/cmd_vel
```

Message type:

```bash
geometry_msgs/msg/Twist
```

## Component 2: Robotino Omnidrive REST Bridge Node

This custom node subscribes to:

```bash
/cmd_vel
```

Then sends the command to Robotino using:

```bash
/data/omnidrive
```

The data sent to Robotino is:

```python
[vx, vy, omega]
```

---

# 3. System Overview

```text
teleop_twist_keyboard
        ↓
/cmd_vel
        ↓
robotino_omnidrive_node
        ↓
HTTP POST or PUT
        ↓
/data/omnidrive
        ↓
Robotino moves
```

---

# 4. Learning Outcomes

By completing this tutorial, you will be able to:

- Use the standard ROS 2 `teleop_twist_keyboard` package
- Publish velocity commands to `/cmd_vel`
- Create a ROS 2 node that subscribes to `/cmd_vel`
- Convert ROS 2 `Twist` messages into Robotino REST API commands
- Send `[vx, vy, omega]` commands to Robotino
- Understand why Robotino velocity commands must be sent periodically

---

# 5. Install Required Packages

Install the required ROS 2 and Python packages:

```bash
sudo apt update
sudo apt install python3-requests
sudo apt install ros-jazzy-geometry-msgs
sudo apt install ros-jazzy-teleop-twist-keyboard
```

The package:

```bash
ros-jazzy-teleop-twist-keyboard
```

provides a ready-made keyboard control node.

The package:

```bash
python3-requests
```

is used to send HTTP POST or PUT requests to the Robotino REST API.

---

# 6. Create a ROS 2 Python Package

This tutorial assumes that you already have a ROS 2 workspace called:

```bash
~/ros2_ws
```

Move into the `src` folder:

```bash
cd ~/ros2_ws/src
```

Create a new ROS 2 Python package:

```bash
ros2 pkg create --build-type ament_python robotino_drive
```

This creates:

```bash
robotino_drive/
├── package.xml
├── setup.py
├── setup.cfg
└── robotino_drive/
```

---

# 7. Create the Robotino Omnidrive REST Bridge Node

Move into the Python module folder:

```bash
cd ~/ros2_ws/src/robotino_drive/robotino_drive
```

Create the Python file:

```bash
touch robotino_omnidrive_node.py
```

Open it using `gedit`:

```bash
gedit robotino_omnidrive_node.py
```

---

# 8. Add the Robotino Omnidrive REST Bridge Code

Copy the following code into `robotino_omnidrive_node.py`:

```python
#!/usr/bin/env python3

import requests

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist


class RobotinoOmnidriveNode(Node):

    def __init__(self):
        super().__init__('robotino_omnidrive_node')

        self.declare_parameter('robotino_ip', '127.0.0.1')
        self.declare_parameter('sid', 'robotino_rest_node')
        self.declare_parameter('method', 'post')

        robotino_ip = self.get_parameter('robotino_ip').value
        self.sid = self.get_parameter('sid').value
        self.method = self.get_parameter('method').value.lower()

        self.url = f'http://{robotino_ip}/data/omnidrive'
        self.params = {'sid': self.sid}

        self.vx = 0.0
        self.vy = 0.0
        self.omega = 0.0

        self.subscription = self.create_subscription(
            Twist,
            '/cmd_vel',
            self.cmd_vel_callback,
            10
        )

        self.timer = self.create_timer(0.1, self.send_velocity_command)

        self.get_logger().info('Robotino omnidrive REST bridge started')
        self.get_logger().info(f'Connecting to: {self.url}')
        self.get_logger().info('Sending latest velocity command every 100 ms')

    def cmd_vel_callback(self, msg):
        self.vx = msg.linear.x
        self.vy = msg.linear.y
        self.omega = msg.angular.z

        self.get_logger().info(
            f'Received /cmd_vel: vx={self.vx:.2f}, vy={self.vy:.2f}, omega={self.omega:.2f}'
        )

    def send_velocity_command(self):
        velocity_command = [self.vx, self.vy, self.omega]

        try:
            if self.method == 'put':
                response = requests.put(
                    url=self.url,
                    params=self.params,
                    json=velocity_command,
                    timeout=0.2
                )
            else:
                response = requests.post(
                    url=self.url,
                    params=self.params,
                    json=velocity_command,
                    timeout=0.2
                )

            if response.status_code == requests.codes.ok:
                self.get_logger().info(f'Sent omnidrive command: {velocity_command}')
            else:
                self.get_logger().warn(
                    f'Omnidrive command failed. Status code: {response.status_code}'
                )

        except requests.exceptions.RequestException as error:
            self.get_logger().error(f'Robotino omnidrive REST API request failed: {error}')


def main(args=None):
    rclpy.init(args=args)

    node = RobotinoOmnidriveNode()

    try:
        rclpy.spin(node)
    finally:
        node.vx = 0.0
        node.vy = 0.0
        node.omega = 0.0
        node.send_velocity_command()
        node.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# 9. Code Explanation

## 9.1 Import Requests

```python
import requests
```

The `requests` library sends HTTP POST or PUT requests to the Robotino REST API.

---

## 9.2 Import ROS 2 Libraries

```python
import rclpy
from rclpy.node import Node
```

`rclpy` is the ROS 2 Python client library.

The `Node` class is used to create the Robotino REST bridge node.

---

## 9.3 Import Twist Message

```python
from geometry_msgs.msg import Twist
```

The standard ROS 2 velocity command message is:

```bash
geometry_msgs/msg/Twist
```

The `teleop_twist_keyboard` node publishes this message type to:

```bash
/cmd_vel
```

---

## 9.4 Create the Robotino Omnidrive Node

```python
class RobotinoOmnidriveNode(Node):
```

This creates a ROS 2 node that receives `/cmd_vel` messages and sends them to Robotino.

---

## 9.5 Declare Parameters

```python
self.declare_parameter('robotino_ip', '127.0.0.1')
self.declare_parameter('sid', 'robotino_rest_node')
self.declare_parameter('method', 'post')
```

These parameters allow you to change:

- Robotino IP address
- Session ID
- REST API method, either `post` or `put`

without editing the Python code.

---

## 9.6 Create the REST API URL

```python
self.url = f'http://{robotino_ip}/data/omnidrive'
self.params = {'sid': self.sid}
```

This creates the Robotino omnidrive REST API URL.

Example:

```bash
http://192.168.1.100/data/omnidrive?sid=robotino_rest_node
```

---

## 9.7 Subscribe to `/cmd_vel`

```python
self.subscription = self.create_subscription(
    Twist,
    '/cmd_vel',
    self.cmd_vel_callback,
    10
)
```

This subscribes to velocity commands from `teleop_twist_keyboard`.

---

## 9.8 Store the Latest Velocity Command

```python
self.vx = msg.linear.x
self.vy = msg.linear.y
self.omega = msg.angular.z
```

The ROS 2 `Twist` message is converted to the Robotino REST API format:

```python
[vx, vy, omega]
```

---

## 9.9 Send Commands Every 100 ms

```python
self.timer = self.create_timer(0.1, self.send_velocity_command)
```

Robotino stops if no velocity command is received for more than 200 ms.

This timer sends the latest velocity command every 100 ms.

This keeps Robotino moving smoothly while a key is held or after a command is received.

---

## 9.10 Send POST or PUT Request

```python
response = requests.post(
    url=self.url,
    params=self.params,
    json=velocity_command,
    timeout=0.2
)
```

or:

```python
response = requests.put(
    url=self.url,
    params=self.params,
    json=velocity_command,
    timeout=0.2
)
```

The command sent to Robotino is:

```python
[vx, vy, omega]
```

---

# 10. Update `setup.py`

Open `setup.py`:

```bash
cd ~/ros2_ws/src/robotino_drive
gedit setup.py
```

Replace the content with:

```python
from setuptools import find_packages, setup

package_name = 'robotino_drive'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='student',
    maintainer_email='student@example.com',
    description='Robotino omnidrive REST bridge for ROS 2 cmd_vel',
    license='BSD',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'robotino_omnidrive_node = robotino_drive.robotino_omnidrive_node:main',
        ],
    },
)
```

The important entry point is:

```python
'robotino_omnidrive_node = robotino_drive.robotino_omnidrive_node:main',
```

This allows the node to run using:

```bash
ros2 run robotino_drive robotino_omnidrive_node
```

---

# 11. Update `package.xml`

Open `package.xml`:

```bash
gedit package.xml
```

Make sure these dependencies are included:

```xml
<depend>rclpy</depend>
<depend>geometry_msgs</depend>
```

The Python `requests` library is installed using Ubuntu packages.

---

# 12. Build the Workspace

Move to the workspace root:

```bash
cd ~/ros2_ws
```

Build the package:

```bash
colcon build --symlink-install
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 13. Test the REST API Manually

Before running the ROS 2 node, test the REST API manually.

For a real Robotino using POST:

```bash
curl -X POST "http://192.168.1.100/data/omnidrive?sid=robotino_rest_node" \
     -H "Content-Type: application/json" \
     -d '[0.0, 0.0, 0.0]'
```

If your Robotino REST API uses PUT:

```bash
curl -X PUT "http://192.168.1.100/data/omnidrive?sid=robotino_rest_node" \
     -H "Content-Type: application/json" \
     -d '[0.0, 0.0, 0.0]'
```

This sends a stop command.

---

# 14. Run the Robotino Omnidrive REST Bridge Node

Open Terminal 1:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run robotino_drive robotino_omnidrive_node --ros-args -p robotino_ip:=192.168.1.100
```

Replace `192.168.1.100` with your Robotino IP address.

If your Robotino REST API requires PUT instead of POST:

```bash
ros2 run robotino_drive robotino_omnidrive_node --ros-args -p robotino_ip:=192.168.1.100 -p method:=put
```

---

# 15. Run `teleop_twist_keyboard`

Open Terminal 2:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

This starts the standard ROS 2 keyboard teleoperation node.

It publishes velocity commands to:

```bash
/cmd_vel
```

---

# 16. Keyboard Controls

The standard `teleop_twist_keyboard` node uses the following movement keys:

```text
Moving around:
   u    i    o
   j    k    l
   m    ,    .

i : move forward
, : move backward
j : rotate left
l : rotate right
u/o/m/. : combined linear and angular motion
k : stop

q/z : increase/decrease max speeds
w/x : increase/decrease linear speed only
e/c : increase/decrease angular speed only
```

For Robotino omnidirectional movement, `teleop_twist_keyboard` can also publish sideways velocity when using holonomic mode keys if supported by the installed version.

If your version does not support lateral movement, only `vx` and `omega` will change.

---

# 17. Check `/cmd_vel`

Open Terminal 3:

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic echo /cmd_vel
```

When you press `i`, you should see output similar to:

```yaml
linear:
  x: 0.5
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0
```

When you press `j`, you should see output similar to:

```yaml
linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 1.0
```

The Robotino REST bridge converts this message into:

```python
[vx, vy, omega]
```

and sends it to:

```bash
/data/omnidrive
```

---

# 18. Safety Notes

Robotino will move when velocity commands are sent.

Before testing:

- Place Robotino in an open area.
- Keep emergency stop access available.
- Start with low velocity values.
- Test the stop key first.
- Do not run the robot near people or obstacles.

The REST bridge sends commands every 100 ms because Robotino stops if no data is received for more than 200 ms.

---

# 19. Common Errors and Fixes

## Error: `teleop_twist_keyboard` not found

Install it:

```bash
sudo apt install ros-jazzy-teleop-twist-keyboard
```

Then source ROS 2:

```bash
source /opt/ros/jazzy/setup.bash
```

---

## Error: `No module named requests`

Install requests:

```bash
sudo apt install python3-requests
```

---

## Error: `No executable found`

Check that `setup.py` contains:

```python
'robotino_omnidrive_node = robotino_drive.robotino_omnidrive_node:main',
```

Then rebuild:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

## Error: Robotino does not move

Check:

- Robotino IP address is correct.
- Robotino REST API is running.
- `/cmd_vel` is being published.
- The REST bridge node is running.
- The REST API method should be POST or PUT.

Check `/cmd_vel`:

```bash
ros2 topic echo /cmd_vel
```

Test the REST API manually:

```bash
curl -X POST "http://192.168.1.100/data/omnidrive?sid=robotino_rest_node" \
     -H "Content-Type: application/json" \
     -d '[0.0, 0.0, 0.0]'
```

---

## Error: Robotino stops after a short time

Robotino stops if no command is received for more than 200 ms.

Make sure the REST bridge node is running and sending commands every 100 ms.

You should see repeated terminal messages such as:

```bash
Sent omnidrive command: [0.0, 0.0, 0.0]
```

---

# 20. Summary

In this tutorial, you controlled Robotino using the standard ROS 2 keyboard teleoperation node:

```bash
teleop_twist_keyboard
```

This node publishes velocity commands to:

```bash
/cmd_vel
```

The custom Robotino REST bridge node subscribes to `/cmd_vel`, converts the message into:

```python
[vx, vy, omega]
```

and sends the command to:

```bash
/data/omnidrive
```

using Robotino's REST API.

---

# 21. Real Robotics Applications

This control method can be used for:

- Manual Robotino teleoperation
- Testing Robotino movement
- Obstacle avoidance experiments
- Mobile robot control demonstrations
- Teaching ROS 2 velocity command concepts
- Bridging REST API robot control with ROS 2
