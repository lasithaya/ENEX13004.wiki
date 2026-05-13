# ROS 2 Jazzy Tutorial: Move myCobot 320 Pi Using XYZ Coordinates

## 1. Aim

In this tutorial, you will create a ROS 2 Python package to move the Elephant Robotics myCobot 320 Pi robotic arm using Cartesian coordinates.

The robot end-effector will move using:

```python
send_coords([x, y, z, rx, ry, rz], speed, mode)
```

---

## 2. Create a ROS 2 Workspace

You can use either `mycobot_ws` or `calcon_ws`.

```bash
mkdir -p ~/mycobot_ws/src
cd ~/mycobot_ws/src
```

---

## 3. Create a ROS 2 Python Package

```bash
ros2 pkg create --build-type ament_python mycobot_xyz_move
```

Go to the package:

```bash
cd ~/mycobot_ws/src/mycobot_xyz_move
```

---

## 4. Install pymycobot

```bash
pip3 install pymycobot
```

---

## 5. Create the Python Node

```bash
cd ~/mycobot_ws/src/mycobot_xyz_move/mycobot_xyz_move
gedit xyz_move.py
```

Add this code:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from pymycobot.mycobot import MyCobot
from pymycobot.genre import Coord
from pymycobot import PI_PORT, PI_BAUD
import time


class XYZMove(Node):
    def __init__(self):
        super().__init__('xyz_move')

        self.mc = MyCobot(PI_PORT, PI_BAUD)

        self.get_logger().info('Connected to myCobot 320 Pi')

    def move_robot(self):
        try:
            coords = self.mc.get_coords()
            self.get_logger().info(f'Current coordinates: {coords}')

            self.get_logger().info('Moving to Position 1...')
            self.mc.send_coords([59.9, -65.8, 250.7, -50.99, 83.14, -52.42], 80, 1)
            time.sleep(3)

            self.get_logger().info('Moving to Position 2...')
            self.mc.send_coords([59.9, -65.8, 350.7, -50.99, 83.14, -52.42], 80, 1)
            time.sleep(3)

            self.get_logger().info('Changing X coordinate...')
            self.mc.send_coord(Coord.X.value, -40, 70)
            time.sleep(3)

            self.get_logger().info('Changing Z coordinate...')
            self.mc.send_coord(Coord.Z.value, 280, 70)
            time.sleep(3)

            self.get_logger().info('XYZ movement completed')

        except Exception as e:
            self.get_logger().error(f'Error: {e}')

        finally:
            try:
                self.get_logger().info('Releasing all servos...')
                self.mc.release_all_servos()
            except:
                pass


def main(args=None):
    rclpy.init(args=args)

    node = XYZMove()
    node.move_robot()

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 6. Make the File Executable

```bash
chmod +x xyz_move.py
```

---

## 7. Edit setup.py

```python
entry_points={
    'console_scripts': [
        'xyz_move = mycobot_xyz_move.xyz_move:main',
    ],
},
```

---

## 8. Build the Workspace

```bash
cd ~/mycobot_ws
colcon build --symlink-install
```

Source the workspace:

```bash
source install/setup.bash
```

---

## 9. Run the Node

```bash
ros2 run mycobot_xyz_move xyz_move
```

---

## 10. Coordinate Format

```text
[x, y, z, rx, ry, rz]
```

Where:

```text
x  = X position
y  = Y position
z  = Z position
rx = Rotation around X axis
ry = Rotation around Y axis
rz = Rotation around Z axis
```

---

## 11. Summary

You created a ROS 2 Python package to control the Elephant Robotics myCobot 320 Pi robotic arm using XYZ Cartesian coordinates.
