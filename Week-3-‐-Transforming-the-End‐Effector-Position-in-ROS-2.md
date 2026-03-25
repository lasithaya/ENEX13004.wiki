# Transforming the End-Effector Position in ROS 2 (TF Explanation Included)

## Overview

In this tutorial, you will:

- extend your robot with an **end-effector frame (`link_ee`)**
- learn how **TF (transformations)** work in ROS 2
- use a **TF listener** to compute the position of the end-effector relative to `base_link`

This tutorial is fully aligned with your **serial_link_robot** package.

---

## What is TF in ROS 2?

TF (Transformation) is a system that keeps track of **coordinate frames** over time.

### Key idea

Every robot is made of **frames (links)** connected by **transforms (joints)**.

A transform describes:

- **Translation** → position (x, y, z)
- **Rotation** → orientation (roll, pitch, yaw / quaternion)

---

## TF Tree of Your Robot

Your robot structure:

```text
base_link
 └── link_1
      └── link_2
           └── link_3
```

Each connection is defined by a **joint** in the URDF.

---

## Why Add an End-Effector Frame?

Currently, the robot ends at:

```text
link_3
```

But in robotics, we usually want:

👉 The position of the **tool tip (end-effector)**

So we add:

```text
link_ee
```

---

## 1. Add End-Effector to URDF

Open:

```bash
cd ~/ros2_ws/src/serial_link_robot/urdf
gedit serial_link_robot.urdf
```

Add before `</robot>`:

```xml
<!-- End Effector Joint -->
<joint name="joint_ee" type="fixed">
  <parent link="link_3"/>
  <child link="link_ee"/>
  <origin xyz="0 0.6 0" rpy="0 0 0"/>
</joint>

<!-- End Effector Link -->
<link name="link_ee"/>
```

---

## Updated TF Tree

```text
base_link
 └── link_1
      └── link_2
           └── link_3
                └── link_ee
```

Now we can measure:

```text
base_link → link_ee
```

---

## 2. How TF Works in This System

```text
/joint_states  →  robot_state_publisher  →  /tf  →  RViz2
```

### Explanation

- `/joint_states` → provides joint angles
- `robot_state_publisher` → computes transforms using URDF
- `/tf` → publishes transformations
- RViz2 → visualises robot using TF

---

## 3. Create TF Listener Node

```bash
cd ~/ros2_ws/src/serial_link_robot/serial_link_robot
gedit robot_transform.py
```

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from tf2_ros import Buffer, TransformListener, TransformException


class RobotTransformListener(Node):

    def __init__(self):
        super().__init__('robot_tf_listener')

        self.tf_buffer = Buffer()
        self.tf_listener = TransformListener(self.tf_buffer, self)

        self.timer = self.create_timer(0.1, self.lookup_transform)

    def lookup_transform(self):
        try:
            transform = self.tf_buffer.lookup_transform(
                'base_link',
                'link_ee',
                rclpy.time.Time()
            )

            x = transform.transform.translation.x
            y = transform.transform.translation.y
            z = transform.transform.translation.z

            self.get_logger().info(
                f'End-effector position: x={x:.2f}, y={y:.2f}, z={z:.2f}'
            )

        except TransformException as ex:
            self.get_logger().warn(str(ex))


def main(args=None):
    rclpy.init(args=args)
    node = RobotTransformListener()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---
## 4. Update `setup.py`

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
        'robot_transform = serial_link_robot.robot_transform: main',
    ],
},
```




## 5. Build and Run

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

Run robot:

```bash
ros2 launch serial_link_robot serial_link_robot_rviz.launch.py
```

Run TF listener:

```bash
ros2 run serial_link_robot robot_transform
```

---

## 6. Visualise in RViz2

- Add **RobotModel**
- Add **TF**
- Set Fixed Frame = `base_link`

You will see:
- robot links
- coordinate frames
- end-effector frame (`link_ee`)

---

## 7. Inspect TF

### View TF tree

```bash
ros2 run tf2_tools view_frames
```

### View TF messages

```bash
ros2 topic echo /tf
```

---

## 8. rqt_graph View

```bash
rqt_graph
```

Expected:

```text
/joint_state_publisher → /joint_states → /robot_state_publisher → /tf
                                          ↑
                                   robot_transform (listener)
```

---

## Key Takeaways

- **Links = coordinate frames**
- **Joints = transformations**
- TF allows you to compute positions between frames
- `link_ee` is required to represent the end-effector
- `robot_state_publisher` automatically generates TF from URDF
- TF listener allows you to query positions in real time

---

## Summary

You have:

- added an end-effector frame
- understood TF structure
- created a TF listener
- computed end-effector position relative to base
