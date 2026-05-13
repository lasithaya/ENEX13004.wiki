# ROS 2 Jazzy Tutorial: Move myCobot 320 Pi Using XYZ Coordinates

## 1. Aim

In this tutorial, you will create a ROS 2 Python package to move the Elephant Robotics myCobot 320 Pi robotic arm using Cartesian XYZ coordinates.

The tutorial uses the `pymycobot` Python library and ROS 2 Jazzy.

The robot will:

1. Connect to the myCobot 320 Pi.
2. Start from the home joint position.
3. Move to several XYZ coordinate positions.
4. Use `mc.is_in_position()` to wait until each target position is reached.
5. Return to the home position.
6. Power off the robot arm safely.

---

## 2. Workspace

You can use either `mycobot_ws` or `calcon_ws`.

This tutorial uses:

```bash
~/mycobot_ws
```

Create the workspace:

```bash
mkdir -p ~/mycobot_ws/src
cd ~/mycobot_ws/src
```

---

## 3. Create the ROS 2 Python Package

```bash
ros2 pkg create --build-type ament_python mycobot_xyz_move
```

Go into the package:

```bash
cd ~/mycobot_ws/src/mycobot_xyz_move
```

---

## 4. Install Required Python Library

Install `pymycobot`:

```bash
pip3 install pymycobot
```

If you get a permission error, use:

```bash
pip3 install --user pymycobot
```

---

## 5. Check the Robot Serial Port

For the myCobot 320 Pi, this tutorial uses:

```python
MyCobot('/dev/ttyAMA0', 115200)
```

Check whether the port exists:

```bash
ls /dev/ttyAMA0
```

Give permission to access the serial port:

```bash
sudo chmod 666 /dev/ttyAMA0
```

---

## 6. Create the Python Node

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

    def wait_until_position(self, target_position, position_type, timeout=20):
        """
        Wait until the robot reaches the target position.

        position_type:
            0 = joint angle position
            1 = Cartesian coordinate position
        """

        start = time.time()

        while not self.mc.is_in_position(target_position, position_type):

            # Continue robot movement
            self.mc.resume()

            # Allow robot to move
            time.sleep(0.5)

            # Pause briefly and check position again
            self.mc.pause()

            # Timeout protection
            if time.time() - start > timeout:
                self.get_logger().warn(
                    'Movement timeout reached. Stopping robot.'
                )

                self.mc.stop()
                break

        self.get_logger().info(
            'Target position reached or timeout completed'
        )

    def move_robot(self):

        try:

            # ----------------------------------------------------------
            # Power on robot arm
            # ----------------------------------------------------------
            self.get_logger().info('Powering on robot arm...')
            self.mc.power_on()

            # Allow servos to initialise
            time.sleep(2)

            # ----------------------------------------------------------
            # Home position
            # ----------------------------------------------------------
            home_position = [0, 0, 0, 0, 0, 0]

            self.get_logger().info('Moving to home position...')

            self.mc.send_angles(home_position, 40)

            # Wait until home position is reached
            self.wait_until_position(
                home_position,
                0,
                timeout=25
            )

            # ----------------------------------------------------------
            # Read current coordinates
            # ----------------------------------------------------------
            coords = self.mc.get_coords()

            self.get_logger().info(
                f'Current coordinates after homing: {coords}'
            )

            # ----------------------------------------------------------
            # Safe XYZ positions for myCobot 320 Pi
            # Format:
            # [x, y, z, rx, ry, rz]
            # ----------------------------------------------------------

            pos1 = [160, 0, 220, -170, 0, 0]

            pos2 = [200, 0, 220, -170, 0, 0]

            pos3 = [180, 60, 220, -170, 0, 0]

            pos4 = [180, -60, 220, -170, 0, 0]

            # ----------------------------------------------------------
            # Move to Position 1
            # ----------------------------------------------------------
            self.get_logger().info('Moving to Position 1...')

            self.mc.send_coords(pos1, 40, 1)

            self.wait_until_position(
                pos1,
                1,
                timeout=25
            )

            # ----------------------------------------------------------
            # Move to Position 2
            # ----------------------------------------------------------
            self.get_logger().info('Moving to Position 2...')

            self.mc.send_coords(pos2, 40, 1)

            self.wait_until_position(
                pos2,
                1,
                timeout=25
            )

            # ----------------------------------------------------------
            # Move to Position 3
            # ----------------------------------------------------------
            self.get_logger().info('Moving to Position 3...')

            self.mc.send_coords(pos3, 40, 1)

            self.wait_until_position(
                pos3,
                1,
                timeout=25
            )

            # ----------------------------------------------------------
            # Move to Position 4
            # ----------------------------------------------------------
            self.get_logger().info('Moving to Position 4...')

            self.mc.send_coords(pos4, 40, 1)

            self.wait_until_position(
                pos4,
                1,
                timeout=25
            )

            # ----------------------------------------------------------
            # Change only Z coordinate
            # ----------------------------------------------------------
            self.get_logger().info(
                'Changing only the Z coordinate...'
            )

            self.mc.send_coord(
                Coord.Z.value,
                260,
                35
            )

            # Extra wait for single-coordinate movement
            time.sleep(5)

            # ----------------------------------------------------------
            # Return to home position
            # ----------------------------------------------------------
            self.get_logger().info(
                'Returning to home position...'
            )

            self.mc.send_angles(home_position, 40)

            self.wait_until_position(
                home_position,
                0,
                timeout=25
            )

            self.get_logger().info(
                'XYZ movement completed successfully'
            )

        except Exception as e:

            self.get_logger().error(f'Error: {e}')

        finally:

            try:
                self.get_logger().info(
                    'Powering off robot arm...'
                )

                self.mc.power_off()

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

## 7. Make the Python File Executable

```bash
chmod +x xyz_move.py
```

---

## 8. Edit `setup.py`

Go back to the package folder:

```bash
cd ~/mycobot_ws/src/mycobot_xyz_move
```

Open `setup.py`:

```bash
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

## 9. Edit `package.xml`

Open `package.xml`:

```bash
gedit package.xml
```

Make sure it includes:

```xml
<depend>rclpy</depend>
```

Example:

```xml
<?xml version="1.0"?>
<package format="3">
  <name>mycobot_xyz_move</name>
  <version>0.0.0</version>
  <description>ROS 2 package to move myCobot 320 Pi using XYZ coordinates</description>
  <maintainer email="student@example.com">student</maintainer>
  <license>Apache-2.0</license>

  <depend>rclpy</depend>

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

---

## 10. Build the Workspace

Go to the workspace folder:

```bash
cd ~/mycobot_ws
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

## 11. Run the Node

```bash
ros2 run mycobot_xyz_move xyz_move
```

---

## 12. Expected Output

You should see messages similar to:

```bash
[INFO] [xyz_move]: Connected to myCobot 320 Pi
[INFO] [xyz_move]: Moving to home position...
[INFO] [xyz_move]: Target position reached or timeout completed
[INFO] [xyz_move]: Current coordinates after homing: [...]
[INFO] [xyz_move]: Moving to Position 1...
[INFO] [xyz_move]: Moving to Position 2...
[INFO] [xyz_move]: Moving to Position 3...
[INFO] [xyz_move]: Moving to Position 4...
[INFO] [xyz_move]: Changing only the Z coordinate...
[INFO] [xyz_move]: Returning to home position...
[INFO] [xyz_move]: XYZ movement completed successfully
[INFO] [xyz_move]: Powering off robot arm...
```

---

## 13. Coordinate Format

The command below moves the robot end-effector to a Cartesian pose:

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

Example positions used in this tutorial:

```text
[160,   0, 220, -170, 0, 0]
[200,   0, 220, -170, 0, 0]
[180,  60, 220, -170, 0, 0]
[180, -60, 220, -170, 0, 0]
```

These positions are selected to keep the robot close to the centre of its workspace.

---

## 14. Understanding `is_in_position()`

The command:

```python
self.mc.is_in_position(target_position, position_type)
```

checks whether the robot has reached the required position.

The second argument defines the position type:

```text
0 = joint angle position
1 = Cartesian coordinate position
```

For joint angles:

```python
self.mc.is_in_position([0, 0, 0, 0, 0, 0], 0)
```

For XYZ coordinates:

```python
self.mc.is_in_position([160, 0, 220, -170, 0, 0], 1)
```

The helper function used in this tutorial is:

```python
def wait_until_position(self, target_position, position_type, timeout=10):
```

This function repeatedly checks the robot position until the target is reached or the timeout is exceeded.

---

## 15. Why Start from Home Position?

The robot starts from:

```python
self.mc.send_angles([0, 0, 0, 0, 0, 0], 40)
```

This makes the movement more repeatable because the robot starts from a known joint configuration before moving to Cartesian coordinates.

The robot also returns to home position at the end of the program.

---

## 16. Important Safety Notes

Before running the code:

1. Make sure the robot has enough free space.
2. Keep your hands away from the robot workspace.
3. Start with low speed values such as `30` or `40`.
4. Avoid sudden large changes in `x`, `y`, or `z`.
5. Check that the robot does not collide with the table or nearby objects.
6. Be ready to stop the program if the robot moves unexpectedly.
7. Do not run the program unattended.

---

## 17. Common Errors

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

### Error: Robot stops before reaching the position

The timeout may be too short. Increase the timeout value:

```python
self.wait_until_position(pos1, 1, timeout=20)
```

---

## 18. Summary

In this tutorial, you created a ROS 2 Python package to move the Elephant Robotics myCobot 320 Pi robotic arm using XYZ Cartesian coordinates.

The robot:

1. Connects through `/dev/ttyAMA0` at baud rate `115200`.
2. Starts from the home position `[0, 0, 0, 0, 0, 0]`.
3. Moves through safe Cartesian positions.
4. Uses `mc.is_in_position()` to check whether each target position has been reached.
5. Returns to the home position.
6. Powers off safely after operation.
