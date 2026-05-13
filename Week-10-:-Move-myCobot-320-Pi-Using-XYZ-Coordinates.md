# ROS 2 Jazzy Tutorial: Move myCobot 320 Pi Using XYZ Coordinates

## 1. Aim

In this tutorial, you will create a ROS 2 Python package to move the Elephant Robotics myCobot 320 Pi robotic arm using Cartesian coordinates.

This tutorial uses:

```python
MyCobot('/dev/ttyAMA0', 115200)
```

The robot will always start from the home joint position:

```python
[0, 0, 0, 0, 0, 0]
```

---

## 2. Workspace

You can use either `mycobot_ws` or `calcon_ws`. This tutorial uses `mycobot_ws`.

```bash
mkdir -p ~/mycobot_ws/src
cd ~/mycobot_ws/src
```

---

## 3. Create the ROS 2 Package

```bash
ros2 pkg create --build-type ament_python mycobot_xyz_move
```

Go into the package:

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

Go to the Python source folder:

```bash
cd ~/mycobot_ws/src/mycobot_xyz_move/mycobot_xyz_move
```

Create the Python file:

```bash
gedit xyz_move.py
```

Add the following code:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from pymycobot.mycobot import MyCobot
from pymycobot.genre import Coord
import time


class XYZMove(Node):
    def __init__(self):
        super().__init__('xyz_move')

        # Serial port and baud rate for myCobot 320 Pi
        self.mc = MyCobot('/dev/ttyAMA0', 115200)

        self.get_logger().info('Connected to myCobot 320 Pi')

    def move_robot(self):
        try:
            # Always start from the home joint position
            self.get_logger().info('Moving to home position...')
            self.mc.send_angles([0, 0, 0, 0, 0, 0], 40)
            time.sleep(4)

            # Read current Cartesian coordinates
            coords = self.mc.get_coords()
            self.get_logger().info(f'Current coordinates after homing: {coords}')

            # Safe Cartesian coordinates for myCobot 320 Pi workspace
            # Format: [x, y, z, rx, ry, rz]
            # x, y, z are in mm
            # rx, ry, rz are end-effector orientation angles

            self.get_logger().info('Moving to Position 1...')
            self.mc.send_coords([160, 0, 220, -170, 0, 0], 40, 1)
            time.sleep(4)

            self.get_logger().info('Moving to Position 2...')
            self.mc.send_coords([200, 0, 220, -170, 0, 0], 40, 1)
            time.sleep(4)

            self.get_logger().info('Moving to Position 3...')
            self.mc.send_coords([180, 60, 220, -170, 0, 0], 40, 1)
            time.sleep(4)

            self.get_logger().info('Moving to Position 4...')
            self.mc.send_coords([180, -60, 220, -170, 0, 0], 40, 1)
            time.sleep(4)

            # Example: change only one coordinate
            self.get_logger().info('Changing only Z coordinate...')
            self.mc.send_coord(Coord.Z.value, 260, 35)
            time.sleep(4)

            # Return to home joint position
            self.get_logger().info('Returning to home position...')
            self.mc.send_angles([0, 0, 0, 0, 0, 0], 40)
            time.sleep(4)

            self.get_logger().info('XYZ movement completed successfully')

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

## 7. Edit `setup.py`

Go back to the package folder:

```bash
cd ~/mycobot_ws/src/mycobot_xyz_move
gedit setup.py
```

Modify the `entry_points` section:

```python
entry_points={
    'console_scripts': [
        'xyz_move = mycobot_xyz_move.xyz_move:main',
    ],
},
```

A complete `setup.py` example is shown below:

```python
from setuptools import find_packages, setup

package_name = 'mycobot_xyz_move'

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
    description='ROS 2 package to move myCobot 320 Pi using XYZ coordinates',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'xyz_move = mycobot_xyz_move.xyz_move:main',
        ],
    },
)
```

---

## 8. Check `package.xml`

Open `package.xml`:

```bash
gedit package.xml
```

Make sure it includes:

```xml
<depend>rclpy</depend>
```

---

## 9. Build the Workspace

```bash
cd ~/mycobot_ws
colcon build --symlink-install
```

Source the workspace:

```bash
source install/setup.bash
```

---

## 10. Run the Node

```bash
ros2 run mycobot_xyz_move xyz_move
```

---

## 11. Coordinate Format

The command below moves the end-effector to a Cartesian pose:

```python
self.mc.send_coords([160, 0, 220, -170, 0, 0], 40, 1)
```

The coordinate format is:

```text
[x, y, z, rx, ry, rz]
```

Where:

```text
x  = X position in mm
y  = Y position in mm
z  = Z position in mm
rx = Rotation around X axis
ry = Rotation around Y axis
rz = Rotation around Z axis
```

For the myCobot 320 Pi, use moderate values first. The example coordinates used in this tutorial keep the arm close to the centre of its working area:

```text
[160,   0, 220, -170, 0, 0]
[200,   0, 220, -170, 0, 0]
[180,  60, 220, -170, 0, 0]
[180, -60, 220, -170, 0, 0]
```

---

## 12. Why Start from Home Position?

The robot starts from:

```python
self.mc.send_angles([0, 0, 0, 0, 0, 0], 40)
```

This makes the movement more repeatable and safer because the robot begins from a known joint configuration before moving to Cartesian coordinates.

---

## 13. Important Safety Notes

Before running the code:

1. Make sure the robot has enough free space.
2. Keep your hands away from the robot workspace.
3. Start with low speed values such as `30` or `40`.
4. Avoid sudden large changes in `x`, `y`, or `z`.
5. Check that the robot does not collide with the table or nearby objects.
6. Be ready to stop the program if the robot moves unexpectedly.

---

## 14. Common Errors

### Error: Robot does not move

Check that the robot is powered on and connected.

```bash
ls /dev/ttyAMA0
```

### Error: Permission denied

```bash
sudo chmod 666 /dev/ttyAMA0
```

### Error: pymycobot not found

```bash
pip3 install pymycobot
```

---

## 15. Summary

In this tutorial, you created a ROS 2 Python package to move the Elephant Robotics myCobot 320 Pi robotic arm using XYZ Cartesian coordinates. The robot starts from the home joint position, moves through safe Cartesian positions within the robot workspace, changes one coordinate using `send_coord()`, and then returns to the home position.
