# TurtleBot3 Simulation Tutorial for ROS 2 Jazzy

# Introduction

In this tutorial, we will learn how to run the TurtleBot3 mobile robot in simulation using **ROS 2 Jazzy**.  
This tutorial assumes you already have a ROS 2 workspace, for example:

```bash
~/ros2_ws
```

This version uses **APT installation only**. You do not need to clone TurtleBot3 packages from GitHub.

We will use:
- **RViz2** to visualise the robot and sensor data
- **Gazebo** to simulate the robot in a physics-based environment
- **Teleoperation** to control the robot with the keyboard
- A **Python ROS 2 node** to move the robot autonomously using laser scan data

For this tutorial, we will use the **TurtleBot3 Burger** model.

---

# 1. Install the Required Packages

Install TurtleBot3 packages using **APT**:

```bash
sudo apt update
sudo apt install ros-jazzy-turtlebot3 ros-jazzy-turtlebot3-simulations -y
```

This installs the required TurtleBot3 packages for ROS 2 Jazzy without downloading source code manually.

---

# 2. Configure the TurtleBot3 Model

TurtleBot3 supports multiple robot models. For most simulation activities, use the **burger** model.

Run:

```bash
echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

You can confirm it with:

```bash
echo $TURTLEBOT3_MODEL
```

Expected output:

```bash
burger
```

---


# 3. Launch TurtleBot3 in Gazebo

Now let us run TurtleBot3 in the Gazebo simulation environment.

Open a terminal and run:

```bash
ros2 launch turtlebot3_gazebo empty_world.launch.py
```

This opens the TurtleBot3 Burger robot inside an empty Gazebo world.

Gazebo is a physics-based simulator, so the robot can move with realistic motion and interact with the environment.

---

# 4. Drive the Robot in Gazebo

Open another terminal and run:

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

Now use the keyboard to move the robot around the Gazebo world.

Keys:
- `w` / `x` : increase / decrease linear velocity
- `a` / `d` : increase / decrease angular velocity
- `space` or `s` : stop

You should now see the robot moving in Gazebo.

---

# 5. Launch the TurtleBot3 World

After testing the empty world, you can launch TurtleBot3 in a more interesting simulation map.

First, close the previous Gazebo simulation with:
- **Ctrl + C** in the terminal
- Close the Gazebo window if needed

Then run:

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

This launches TurtleBot3 in the standard TurtleBot3 world.

You may need to zoom in and out using the mouse to see the robot clearly.

To move the robot again, open another terminal and run:

```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

---

# 6. Visualise Laser Scan Data in RViz2

To see laser scanner data, launch the TurtleBot3 world first if it is not already running:

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

Then open another terminal and run RViz2 if needed:

```bash
rviz2
```

In RVIZ2, set Fixed frame to Odometry frame
```bash
odom
```
You can also add the RobotModel, Axes, and Odometry Plugin to visualise the actual robot, and see all the axes locations.


In RViz2, add a **LaserScan** display and set the topic to:

```bash
/scan
```

You will then see laser points around the robot, representing nearby obstacles detected by the LiDAR sensor.

As the robot moves, the laser scan pattern changes according to the surrounding environment.

---

# 7. Moving TurtleBot3 Autonomously Using Python in ROS 2 Jazzy

In this section, we will create a Python ROS 2 node that:
- subscribes to `/scan`
- reads laser scan data
- publishes velocity commands
- avoids obstacles by turning when something is detected in front of the robot

Since you already have a ROS 2 workspace, go to the `src` folder of your existing workspace.

Example:

```bash
cd ~/ros2_ws/src
```

---

# 8. Create a Python Package

Create a new ROS 2 Python package:

```bash
ros2 pkg create --build-type ament_python turtlebot3_move --dependencies rclpy sensor_msgs geometry_msgs
```

This creates a package named `turtlebot3_move`.

---

# 9. Create the Python Node

Go into the package folder:

```bash
cd ~/ros2_ws/src/turtlebot3_move/turtlebot3_move
```

Create a file called:

```bash
gedit autonomous_turtlebot.py
```

Paste the following code into that file.

```python
#!/usr/bin/env python3

import math
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import LaserScan
from geometry_msgs.msg import TwistStamped


class ObstacleAvoidance(Node):
    def __init__(self):
        super().__init__('obstacle_avoidance')

        self.publisher_ = self.create_publisher(TwistStamped, '/cmd_vel', 10)
        self.subscription = self.create_subscription(
            LaserScan,
            '/scan',
            self.scan_callback,
            10
        )

        self.get_logger().info('Obstacle avoidance node has started.')

    def get_sector_min(self, ranges):
        valid_ranges = [r for r in ranges if not math.isinf(r) and not math.isnan(r)]
        if not valid_ranges:
            return float('inf')
        return min(valid_ranges)

    def scan_callback(self, msg):
        front_ranges = list(msg.ranges[0:20]) + list(msg.ranges[-20:])
        left_ranges = list(msg.ranges[30:90])
        right_ranges = list(msg.ranges[-90:-30])

        front = self.get_sector_min(front_ranges)
        left = self.get_sector_min(left_ranges)
        right = self.get_sector_min(right_ranges)

        cmd = TwistStamped()
        cmd.header.stamp = self.get_clock().now().to_msg()
        cmd.header.frame_id = 'base_link'

        if front > 0.5:
            cmd.twist.linear.x = 0.15
            cmd.twist.angular.z = 0.0
        else:
            cmd.twist.linear.x = 0.0
            if left > right:
                cmd.twist.angular.z = 0.6
            else:
                cmd.twist.angular.z = -0.6

        self.publisher_.publish(cmd)

        self.get_logger().info(
            f'front: {front:.2f}, left: {left:.2f}, right: {right:.2f}'
        )


def main(args=None):
    rclpy.init(args=args)
    node = ObstacleAvoidance()

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---


# 10. Update `setup.py`

Open the `setup.py` file in:

```bash
gedit ~/ros2_ws/src/turtlebot3_move/setup.py
```

Replace it with the following:

```python
from setuptools import find_packages, setup

package_name = 'turtlebot3_move'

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
    maintainer='your_name',
    maintainer_email='your_email@example.com',
    description='TurtleBot3 movement package',
    license='Apache License 2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'autonomous_turtlebot = turtlebot3_move.autonomous_turtlebot:main',
        ],
    },
)
```

---

# 11. Build the Package

Go back to your workspace root and build:

```bash
cd ~/ros2_ws
colcon build --packages-select turtlebot3_move
```

Then source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

---

# 12. Run the Simulation

Launch the TurtleBot3 world:

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

---

# 13. Run the Autonomous Node

Open a new terminal, source the workspace, and run:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run turtlebot3_move autonomous_turtlebot
```

The robot should now:
- move forward when the path is clear
- stop and rotate when an obstacle is detected ahead

This simple program demonstrates obstacle avoidance using LiDAR data in ROS 2 Jazzy.

---

# 14. How the Code Works

## Subscriber
The node subscribes to:

```bash
/scan
```

This topic contains the laser scan readings from the TurtleBot3 LiDAR.

## Publisher
The node publishes to:

```bash
/cmd_vel
```

This topic sends velocity commands to the robot.

## Front, Left, and Right Scan Values
The code checks:
- `ranges[0]` → front
- `ranges[15]` → front-left
- `ranges[345]` → front-right

## Decision Logic
- If the front and side directions are clear, the robot moves forward.
- If an obstacle is close, the robot rotates to avoid it.

---

# 15. Summary

In this tutorial, you learned how to:
- install TurtleBot3 packages in ROS 2 Jazzy using `apt install`
- configure the TurtleBot3 Burger model
- run TurtleBot3 in RViz2
- run TurtleBot3 in Gazebo
- control the robot using the keyboard
- visualise laser scan data
- create a Python ROS 2 package in an existing workspace
- write an obstacle avoidance node using `rclpy`

This is a good starting point for mobile robot programming with ROS 2 Jazzy.

---

# 16. Useful Commands Summary

## Install TurtleBot3 packages
```bash
sudo apt update
sudo apt install ros-jazzy-turtlebot3 ros-jazzy-turtlebot3-simulations -y
```

## Launch fake TurtleBot3 in RViz2
```bash
ros2 launch turtlebot3_fake_node turtlebot3_fake_node.launch.py
```

## Launch empty Gazebo world
```bash
ros2 launch turtlebot3_gazebo empty_world.launch.py
```

## Launch TurtleBot3 world
```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

## Keyboard teleoperation
```bash
ros2 run turtlebot3_teleop teleop_keyboard
```

## Build your package
```bash
cd ~/ros2_ws
colcon build --packages-select turtlebot3_move
```

## Run autonomous node
```bash
source ~/ros2_ws/install/setup.bash
ros2 run turtlebot3_move autonomous_turtlebot
```
