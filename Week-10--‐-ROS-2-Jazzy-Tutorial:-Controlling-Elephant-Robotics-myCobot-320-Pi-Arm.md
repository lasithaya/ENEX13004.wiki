# ROS 2 Jazzy Tutorial: Controlling Elephant Robotics myCobot 320 Pi Arm

## 1. Aim

In this tutorial, you will create a ROS 2 Python package to control the Elephant Robotics myCobot 320 Pi robotic arm. The robot arm will move to different joint positions using the `pymycobot` Python library.

---

## 2. Create a ROS 2 Workspace

You can use either `mycobot_ws` or `calcon_ws`. In this tutorial, we use `mycobot_ws`.

```bash
mkdir -p ~/mycobot_ws/src
cd ~/mycobot_ws/src
```

---

## 3. Create a ROS 2 Python Package

```bash
ros2 pkg create --build-type ament_python mycobot_simple_move
```

Go into the package:

```bash
cd ~/mycobot_ws/src/mycobot_simple_move
```

---

## 4. Install Required Python Library

Install the `pymycobot` library:

```bash
pip3 install pymycobot
```

If you get a permission error, use:

```bash
pip3 install --user pymycobot
```

---

## 5. Check the Robot Serial Port

The myCobot 320 Pi usually communicates through:

```bash
/dev/ttyAMA0
```

Check that the port exists:

```bash
ls /dev/ttyAMA0
```

Give permission to access the serial port:

```bash
sudo chmod 666 /dev/ttyAMA0
```

---

## 6. Create the Python Node

Go to the Python package folder:

```bash
cd ~/mycobot_ws/src/mycobot_simple_move/mycobot_simple_move
```

Create a Python file:

```bash
gedit simple_move.py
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

        # Connect to myCobot 320 Pi
        self.mc = MyCobot('/dev/ttyAMA0', 115200)

        self.get_logger().info('Connected to myCobot 320 Pi')

    def print_current_position(self):
        """
        Display the current Cartesian coordinates continuously.
        """

        try:
            coords = self.mc.get_coords()

            self.get_logger().info(
                f'Current Position -> '
                f'X:{coords[0]:.2f}, '
                f'Y:{coords[1]:.2f}, '
                f'Z:{coords[2]:.2f}, '
                f'RX:{coords[3]:.2f}, '
                f'RY:{coords[4]:.2f}, '
                f'RZ:{coords[5]:.2f}'
            )

        except Exception as e:
            self.get_logger().warn(
                f'Unable to read coordinates: {e}'
            )

    def wait_until_position(self, target_position, position_type, timeout=20):
        """
        Wait until the robot reaches the target position.

        position_type:
            0 = joint angle position
            1 = Cartesian coordinate position
        """

        start = time.time()

        while not self.mc.is_in_position(target_position, position_type):

            # Continue movement
            self.mc.resume()

            # Print current coordinates continuously
            self.print_current_position()

            # Allow movement
            time.sleep(0.5)

            # Pause briefly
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

        # Print final position
        self.print_current_position()

    def move_robot(self):

        try:

            # ----------------------------------------------------------
            # Power on robot arm
            # ----------------------------------------------------------
            self.get_logger().info('Powering on robot arm...')

            self.mc.power_on()

            # Wait for servo initialisation
            time.sleep(2)

            # ----------------------------------------------------------
            # Home position
            # ----------------------------------------------------------
            home_position = [0, 0, 0, 0, 0, 0]

            self.get_logger().info(
                'Moving to home position...'
            )

            self.mc.send_angles(home_position, 40)

            self.wait_until_position(
                home_position,
                0,
                timeout=25
            )

            # ----------------------------------------------------------
            # Safe XYZ coordinates
            # ----------------------------------------------------------
            pos1 = [160, 0, 220, -170, 0, 0]

            pos2 = [200, 0, 220, -170, 0, 0]

            pos3 = [180, 60, 220, -170, 0, 0]

            pos4 = [180, -60, 220, -170, 0, 0]

            # ----------------------------------------------------------
            # Position 1
            # ----------------------------------------------------------
            self.get_logger().info(
                'Moving to Position 1...'
            )

            self.mc.send_coords(pos1, 40, 1)

            self.wait_until_position(
                pos1,
                1,
                timeout=25
            )

            # ----------------------------------------------------------
            # Position 2
            # ----------------------------------------------------------
            self.get_logger().info(
                'Moving to Position 2...'
            )

            self.mc.send_coords(pos2, 40, 1)

            self.wait_until_position(
                pos2,
                1,
                timeout=25
            )

            # ----------------------------------------------------------
            # Position 3
            # ----------------------------------------------------------
            self.get_logger().info(
                'Moving to Position 3...'
            )

            self.mc.send_coords(pos3, 40, 1)

            self.wait_until_position(
                pos3,
                1,
                timeout=25
            )

            # ----------------------------------------------------------
            # Position 4
            # ----------------------------------------------------------
            self.get_logger().info(
                'Moving to Position 4...'
            )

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

            # Display live coordinates while moving
            for _ in range(10):

                self.print_current_position()

                time.sleep(0.5)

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
chmod +x simple_move.py
```

---

## 8. Edit setup.py

```python
entry_points={
    'console_scripts': [
        'simple_move = mycobot_simple_move.simple_move:main',
    ],
},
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

## 10. Run the ROS 2 Node

```bash
ros2 run mycobot_simple_move simple_move
```

---

## 11. Expected Output

```bash
[INFO] [simple_move]: Connected to myCobot 320 Pi
[INFO] [simple_move]: Moving robot arm to Position 1...
[INFO] [simple_move]: Moving robot arm to Position 2...
[INFO] [simple_move]: Moving robot arm to Position 3...
[INFO] [simple_move]: Moving robot arm to Position 4...
[INFO] [simple_move]: Returning robot arm to home position...
```

---

## 12. Safety Notes

1. Ensure the robot has enough space to move.
2. Keep hands away from moving joints.
3. Use low speeds during testing.
4. Check all cable connections before powering the robot.

---

## 13. Summary

You created a ROS 2 Python package to control the Elephant Robotics myCobot 320 Pi robotic arm using ROS 2 Jazzy and the `pymycobot` library.
