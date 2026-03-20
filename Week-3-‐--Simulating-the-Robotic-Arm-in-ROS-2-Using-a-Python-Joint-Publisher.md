# Simulating the Robotic Arm in ROS 2 Using a Python Joint Publisher

## Overview

In this tutorial, you will convert the previous robotic arm simulation workflow to **ROS 2**.  
Instead of using `joint_state_publisher_gui`, you will write your own **Python node** to publish joint angles to the `/joint_states` topic and visualise the robot in **RViz2**.

This tutorial follows the same idea as the original ROS 1 version and keeps the original image.

---

## Prerequisites

Before starting this tutorial, you should already have:

- a working **ROS 2 Jazzy** installation
- a created and sourced workspace (`~/ros2_ws`)
- the **serial_link_robot** package from the previous tutorial
- the robot URDF file already created
- `robot_state_publisher`, `rviz2`, and `sensor_msgs` available in your ROS 2 installation

---

## Learning goals

By the end of this tutorial, you will be able to:

- create a ROS 2 Python node to publish `JointState` messages
- understand how `robot_state_publisher` uses `/joint_states`
- launch the robot model in RViz2
- move the robot to fixed positions using code
- publish random joint angles to animate the robot

---

## 1. How this works

In the previous tutorial, the robot was moved using **joint sliders** from `joint_state_publisher_gui`.

In this tutorial, we will replace that with our own Python node.

### Main idea

- the **URDF** defines the robot structure
- **robot_state_publisher** reads the URDF and publishes transforms
- your Python node publishes the **joint angles** on `/joint_states`
- **RViz2** displays the robot using the TF information

### ROS 2 data flow

```text
joint_publisher.py  --->  /joint_states  --->  robot_state_publisher  --->  /tf, /tf_static  --->  RViz2
```

---

## 2. JointState message

The robot joint angles are sent using the `sensor_msgs/msg/JointState` message.

This message typically includes:

- `name` → joint names
- `position` → joint angles in radians
- `velocity` → optional
- `effort` → optional

The joint names in the Python code must exactly match the joint names in your URDF file.

For this robot, we use:

```python
['joint_1', 'joint_2', 'joint_3']
```

---

## 3. Create the Python joint publisher node

Create a Python file inside your package.

If your package already contains a Python module folder named `serial_link_robot`, create the file there:

```bash
cd ~/ros2_ws/src/serial_link_robot/serial_link_robot
gedit joint_publisher.py
```

Paste the following code into `joint_publisher.py`:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node

from sensor_msgs.msg import JointState


class JointPublisher(Node):
    def __init__(self):
        super().__init__('robot_joint_publisher')

        self.publisher_ = self.create_publisher(JointState, '/joint_states', 10)

        self.timer = self.create_timer(0.1, self.publish_joint_angles)

        self.joint_state_msg = JointState()
        self.joint_state_msg.name = ['joint_1', 'joint_2', 'joint_3']
        self.joint_state_msg.position = [0.5, 0.5, 1.2]
        self.joint_state_msg.velocity = []
        self.joint_state_msg.effort = []

    def publish_joint_angles(self):
        self.joint_state_msg.header.stamp = self.get_clock().now().to_msg()
        self.publisher_.publish(self.joint_state_msg)


def main(args=None):
    rclpy.init(args=args)
    node = JointPublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 4. Explanation of the Python code

### `create_publisher(...)`

```python
self.publisher_ = self.create_publisher(JointState, '/joint_states', 10)
```

This creates a publisher that sends `JointState` messages to the `/joint_states` topic.

---

### `create_timer(...)`

```python
self.timer = self.create_timer(0.1, self.publish_joint_angles)
```

This calls the `publish_joint_angles()` function every **0.1 seconds**, which means the message is published at **10 Hz**.

---

### Joint names

```python
self.joint_state_msg.name = ['joint_1', 'joint_2', 'joint_3']
```

These names must match the joint names defined in the URDF.

---

### Joint positions

```python
self.joint_state_msg.position = [0.5, 0.5, 1.2]
```

These values are in **radians** and define the angle of each joint.

---

### Timestamp

```python
self.joint_state_msg.header.stamp = self.get_clock().now().to_msg()
```

This updates the message timestamp before publishing.

---

### Publishing

```python
self.publisher_.publish(self.joint_state_msg)
```

This sends the joint angles to `/joint_states`.

---

## 5. Update `setup.py`

To run this Python node using `ros2 run`, update the `setup.py` file in your package.

Open:

```bash
cd ~/ros2_ws/src/serial_link_robot
gedit setup.py
```

Make sure your `entry_points` section includes:

```python
entry_points={
    'console_scripts': [
        'joint_publisher = serial_link_robot.joint_publisher:main',
    ],
},
```

A typical minimal `setup.py` can look like this:

```python
from setuptools import find_packages, setup

package_name = 'serial_link_robot'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        ('share/' + package_name + '/launch', ['launch/joint_publisher.launch.py']),
        ('share/' + package_name + '/urdf', ['urdf/serial_link_robot.urdf']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='user',
    maintainer_email='user@example.com',
    description='Serial link robot joint publisher tutorial package',
    license='Apache License 2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'joint_publisher = serial_link_robot.joint_publisher:main',
        ],
    },
)
```

---

## 6. Create the ROS 2 launch file

Now create a new launch file:

```bash
cd ~/ros2_ws/src/serial_link_robot/launch
gedit joint_publisher.launch.py
```

Paste the following code:

```python
from launch import LaunchDescription
from launch_ros.actions import Node
import os


def generate_launch_description():
    urdf_file = os.path.expanduser(
        '~/ros2_ws/src/serial_link_robot/urdf/serial_link_robot.urdf'
    )

    with open(urdf_file, 'r') as infp:
        robot_description = infp.read()

    return LaunchDescription([
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            parameters=[{'robot_description': robot_description}]
        ),
        Node(
            package='rviz2',
            executable='rviz2'
        )
    ])
```

---

## 7. Explanation of the launch file

This launch file starts:

- **robot_state_publisher**  
  Reads the URDF and converts the robot description into TF transforms.

- **rviz2**  
  Displays the robot in RViz2.

### Why is the joint publisher not included here?

This is done on purpose, just like in the original tutorial.

First, you launch RViz2 and `robot_state_publisher`.  
Then, in a **new terminal**, you run the Python joint publisher node.

This helps you clearly see that the robot only moves when joint states are being published.

---

## 8. Build and source the package

Build the workspace:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

---

## 9. Run the launch file

Launch the robot visualisation:

```bash
ros2 launch serial_link_robot joint_publisher.launch.py
```

### What you will notice

RViz2 may show warnings or the robot may not yet move correctly because joint angles are not being published yet.

That is expected.

---

## 10. Run the Python joint publisher node

Open a **new terminal** and source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

Then run:

```bash
ros2 run serial_link_robot joint_publisher
```

Now the joint angles will be published, and the robot should move to the commanded position.

---



![RViz robot pose](https://github.com/lasithaya/ENEX13004/blob/main/source/_static/rviz2.png)

---

## 11. View the ROS graph using `rqt_graph`

You can inspect the running ROS 2 nodes and topics using:

```bash
source ~/ros2_ws/install/setup.bash
rqt_graph
```

### Expected graph structure

```text
/joint_publisher  --->  /joint_states  --->  /robot_state_publisher  --->  /tf
                                                          |
                                                          └---------------> /tf_static

/rviz2 subscribes to TF data and displays the robot
```

### Explanation

- `joint_publisher` publishes `JointState` messages
- `robot_state_publisher` listens to `/joint_states`
- it computes link transforms and publishes them on `/tf` and `/tf_static`
- `rviz2` subscribes to those transforms and displays the robot pose

---

## 12. Add a random joint motion version

Now try a second version of the node that publishes changing joint angles to make the robot move continuously.

Create another file:

```bash
cd ~/ros2_ws/src/serial_link_robot/serial_link_robot
gedit random_joint_publisher.py
```

Paste this code:

```python
#!/usr/bin/env python3

import math
import random

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState


class RandomJointPublisher(Node):
    def __init__(self):
        super().__init__('random_robot_joint_publisher')

        self.publisher_ = self.create_publisher(JointState, '/joint_states', 10)
        self.timer = self.create_timer(0.1, self.publish_joint_angles)

        self.joint_state_msg = JointState()
        self.joint_state_msg.name = ['joint_1', 'joint_2', 'joint_3']
        self.joint_state_msg.velocity = []
        self.joint_state_msg.effort = []

        random.seed(1)
        self.joint_state_msg.position = [
            random.random() * 2 * math.pi,
            random.random() * 2 * math.pi,
            random.random() * 2 * math.pi
        ]

    def publish_joint_angles(self):
        self.joint_state_msg.header.stamp = self.get_clock().now().to_msg()
        self.joint_state_msg.position = [
            random.random(),
            random.random(),
            random.random()
        ]
        self.publisher_.publish(self.joint_state_msg)


def main(args=None):
    rclpy.init(args=args)
    node = RandomJointPublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 13. Add the second executable to `setup.py`

Update `setup.py` again so the second node can be run:

```python
entry_points={
    'console_scripts': [
        'joint_publisher = serial_link_robot.joint_publisher:main',
        'random_joint_publisher = serial_link_robot.random_joint_publisher:main',
    ],
},
```

Build again:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

Run the launch file in one terminal:

```bash
ros2 launch serial_link_robot joint_publisher.launch.py
```

Run the random node in a second terminal:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run serial_link_robot random_joint_publisher
```

The robot should now move continuously with changing joint angles.

---

## 14. TF tree for this robot

The transform tree for the robot remains:

```text
base_link
 └── joint_1
      └── link_1
           └── joint_2
                └── link_2
                     └── joint_3
                          └── link_3
```

You can also inspect frames using:

```bash
ros2 run tf2_tools view_frames
```

---

## 15. ROS 1 to ROS 2 conversion summary

Here are the main changes from the original tutorial:

| ROS 1 | ROS 2 |
|---|---|
| `rospy` | `rclpy` |
| `rospy.Publisher(...)` | `self.create_publisher(...)` |
| `rospy.init_node(...)` | `rclpy.init(...)` + `Node` class |
| `rospy.Rate(...)` loop | `create_timer(...)` callback |
| `roslaunch` | `ros2 launch` |
| `rosrun` | `ros2 run` |
| XML launch file | Python launch file |
| `rviz` | `rviz2` |

---

## 16. Summary

In this tutorial, you:

- converted the ROS 1 joint publisher example to **ROS 2**
- created a Python node that publishes `JointState` messages
- launched the robot model in **RViz2**
- controlled the robotic arm using fixed joint commands
- created a second node to publish random joint angles
- inspected the node connections using **rqt_graph**
- reviewed the TF chain of the serial manipulator

