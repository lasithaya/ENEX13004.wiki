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
import time


class SimpleMove(Node):
    def __init__(self):
        super().__init__('simple_move')

        self.mc = MyCobot('/dev/ttyAMA0', 115200)

        self.get_logger().info('Connected to myCobot 320 Pi')

    def move(self):
        try:
            self.get_logger().info('Moving robot arm to Position 1...')
            self.mc.send_angles([0, 0, 0, 0, 0, 0], 50)
            time.sleep(3)

            self.get_logger().info('Moving robot arm to Position 2...')
            self.mc.send_angles([30, 0, 0, 0, 0, 0], 50)
            time.sleep(3)

            self.get_logger().info('Moving robot arm to Position 3...')
            self.mc.send_angles([30, -20, 20, 0, 0, 0], 50)
            time.sleep(3)

            self.get_logger().info('Moving robot arm to Position 4...')
            self.mc.send_angles([0, -30, 30, 0, 20, 0], 50)
            time.sleep(3)

            self.get_logger().info('Returning robot arm to home position...')
            self.mc.send_angles([0, 0, 0, 0, 0, 0], 50)
            time.sleep(3)

            self.get_logger().info('Motion completed successfully')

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

    node = SimpleMove()
    node.move()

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
