# Week 2 – TurtleSim Rotate to a Relative Angle Using Pose Feedback

## Aim

In this tutorial, you will create a ROS 2 Python node that rotates the turtle by a **relative angle**.

Instead of using an action server, this method will:

- subscribe to the turtle pose from `/turtle1/pose`
- publish velocity commands to `/turtle1/cmd_vel`
- continuously check the current angle
- stop the turtle once the desired relative rotation is reached

This is a good exercise for understanding:

- ROS 2 publishers and subscribers
- the `turtlesim/msg/Pose` message
- feedback control using continuous polling
- angular motion in radians

The `turtlesim/Pose` message includes `x`, `y`, `theta`, `linear_velocity`, and `angular_velocity`, and the turtle pose is available on the `/turtle1/pose` topic. ROS 2 topics are the standard way for nodes to exchange streamed data. citeturn125524search0turn125524search1turn125524search3

---

## Learning outcomes

By the end of this tutorial, you should be able to:

- create a ROS 2 Python package
- subscribe to the turtle pose topic
- calculate a target heading from the current heading
- normalize angles to the range `-pi` to `pi`
- rotate the turtle until the target angle is reached

---

## Before you start

Make sure:

- ROS 2 Jazzy is installed
- `turtlesim` is installed
- your ROS 2 environment is sourced
- your workspace has already been created

Open a terminal and source ROS 2:

```bash
source /opt/ros/jazzy/setup.bash
```

If your workspace has already been built before, also source it:

```bash
source ~/ros2_ws/install/setup.bash
```

---

## Step 1 – Create a package

Go to the `src` folder inside your workspace:

```bash
cd ~/ros2_ws/src
```

Create a new Python package:

```bash
ros2 pkg create --build-type ament_python turtlesim_relative_rotate --dependencies rclpy geometry_msgs turtlesim
```

This command creates a Python ROS 2 package named `turtlesim_relative_rotate`.

### What this command does

- `ros2 pkg create` creates a new ROS 2 package
- `--build-type ament_python` selects Python as the package type
- `turtlesim_relative_rotate` is the package name
- `--dependencies ...` adds the required dependencies

We need:

- `rclpy` for writing ROS 2 Python nodes
- `geometry_msgs` for the `Twist` message
- `turtlesim` for the `Pose` message type

---

## Step 2 – Create the Python node

Move into the package folder:

```bash
cd ~/ros2_ws/src/turtlesim_relative_rotate/turtlesim_relative_rotate
```

Create a new Python file named `rotate_relative_pose.py`.

```bash
touch rotate_relative_pose.py
```

Open it in VS Code:

```bash
code rotate_relative_pose.py
```

Paste the following code into the file.

```python
import math

import rclpy
from geometry_msgs.msg import Twist
from rclpy.node import Node
from turtlesim.msg import Pose


class RotateRelativePose(Node):
    def __init__(self):
        super().__init__('rotate_relative_pose')

        # Desired relative rotation in radians.
        # Positive value  -> counter-clockwise
        # Negative value  -> clockwise
        self.desired_relative_angle = math.pi / 2.0

        # Constant angular speed in rad/s
        self.angular_speed = 0.8

        # Allowed error before stopping
        self.angle_tolerance = 0.02

        # Current pose information
        self.current_theta = None

        # Will be set once the first pose message is received
        self.start_theta = None
        self.target_theta = None
        self.rotation_started = False
        self.rotation_complete = False

        # Publisher for velocity commands
        self.cmd_vel_publisher = self.create_publisher(
            Twist,
            '/turtle1/cmd_vel',
            10
        )

        # Subscriber for turtle pose
        self.pose_subscriber = self.create_subscription(
            Pose,
            '/turtle1/pose',
            self.pose_callback,
            10
        )

        # Timer used to continuously poll the current angle
        self.timer = self.create_timer(0.05, self.control_loop)

        self.get_logger().info('Rotate-relative node started.')
        self.get_logger().info(
            f'Waiting for pose... target relative angle = {self.desired_relative_angle:.2f} rad'
        )

    def normalize_angle(self, angle):
        """Normalize angle to the range -pi to pi."""
        return math.atan2(math.sin(angle), math.cos(angle))

    def pose_callback(self, msg):
        self.current_theta = msg.theta

        # Use the first received pose to define the starting angle
        if not self.rotation_started:
            self.start_theta = self.current_theta
            self.target_theta = self.normalize_angle(
                self.start_theta + self.desired_relative_angle
            )
            self.rotation_started = True

            self.get_logger().info(
                f'Start theta: {self.start_theta:.2f} rad, '
                f'Target theta: {self.target_theta:.2f} rad'
            )

    def control_loop(self):
        if self.current_theta is None:
            return

        if self.rotation_complete:
            return

        angle_error = self.normalize_angle(self.target_theta - self.current_theta)

        cmd = Twist()

        if abs(angle_error) > self.angle_tolerance:
            # Rotate in the direction of the remaining error
            if angle_error > 0:
                cmd.angular.z = abs(self.angular_speed)
            else:
                cmd.angular.z = -abs(self.angular_speed)
        else:
            cmd.angular.z = 0.0
            self.rotation_complete = True
            self.get_logger().info('Desired relative angle reached. Stopping turtle.')

        self.cmd_vel_publisher.publish(cmd)


def main(args=None):
    rclpy.init(args=args)
    node = RotateRelativePose()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## Step 3 – Understand the code

### Imports

```python
import math
import rclpy
from geometry_msgs.msg import Twist
from rclpy.node import Node
from turtlesim.msg import Pose
```

These lines import:

- `math` for angle calculations
- `rclpy` for ROS 2 Python functions
- `Twist` for sending rotational velocity commands
- `Node` to create a ROS 2 node
- `Pose` to read the turtle orientation from `/turtle1/pose`

The `Pose` message contains the turtle orientation in the `theta` field. citeturn125524search0

### Node setup

```python
class RotateRelativePose(Node):
    def __init__(self):
        super().__init__('rotate_relative_pose')
```

This creates a ROS 2 node named `rotate_relative_pose`.

### User settings

```python
self.desired_relative_angle = math.pi / 2.0
self.angular_speed = 0.8
self.angle_tolerance = 0.02
```

These values control the rotation:

- `desired_relative_angle` is how much the turtle should rotate
- `angular_speed` is the turning speed
- `angle_tolerance` is how close the turtle must get before stopping

`math.pi / 2.0` means 90 degrees.

### Publisher

```python
self.cmd_vel_publisher = self.create_publisher(
    Twist,
    '/turtle1/cmd_vel',
    10
)
```

This publisher sends velocity commands to the turtle.

### Subscriber

```python
self.pose_subscriber = self.create_subscription(
    Pose,
    '/turtle1/pose',
    self.pose_callback,
    10
)
```

This subscriber receives pose updates from the turtle.

### Timer-based polling

```python
self.timer = self.create_timer(0.05, self.control_loop)
```

This calls the `control_loop()` function every `0.05` seconds.

That means the node checks the turtle angle 20 times per second and keeps updating the velocity command.

### Angle normalization

```python
def normalize_angle(self, angle):
    return math.atan2(math.sin(angle), math.cos(angle))
```

Angles can wrap around at `+pi` and `-pi`.

This function keeps angles in the range `-pi` to `pi`, which makes comparison easier and prevents turning the long way around.

### Target angle calculation

```python
self.target_theta = self.normalize_angle(
    self.start_theta + self.desired_relative_angle
)
```

When the first pose message arrives:

- the current heading becomes the starting angle
- the desired relative angle is added
- the final target heading is computed

### Control loop

```python
angle_error = self.normalize_angle(self.target_theta - self.current_theta)
```

This calculates how far the turtle still needs to rotate.

If the error is positive, the turtle turns counter-clockwise.
If the error is negative, the turtle turns clockwise.

When the error becomes smaller than the tolerance, the node publishes zero angular velocity and stops the turtle.

---

## ## Step 4 – Update `setup.py`

Go to the package root:

```bash
cd ~/ros2_ws/src/turtlesim_relative_rotate
```

Open `setup.py` and update the `entry_points` section so it includes:

```python
entry_points={
    'console_scripts': [
        'rotate_relative_pose = turtlesim_relative_rotate.rotate_relative_pose:main',
    ],
},
```

### Full example of the important part

```python
from setuptools import find_packages, setup

package_name = 'turtlesim_relative_rotate'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='your_name',
    maintainer_email='your_email@example.com',
    description='Rotate turtlesim by a relative angle using pose feedback',
    license='Apache License 2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'rotate_relative_pose = turtlesim_relative_rotate.rotate_relative_pose:main',
        ],
    },
)
```

---

## Step 4 – Build the package

Go to the workspace root:

```bash
cd ~/ros2_ws
```

Build the package:

```bash
colcon build --packages-select turtlesim_relative_rotate --symlink-install
```

The `--symlink-install` option is useful during development because code changes are reflected more easily without reinstalling copied files.

After building, source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

---

## Step 4 – Run TurtleSim

Open a new terminal and source ROS 2 and your workspace:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

Run turtlesim:

```bash
ros2 run turtlesim turtlesim_node
```

You should see the turtlesim window appear. `ros2 run` starts an executable from a ROS 2 package, and `turtlesim_node` is the main turtlesim executable. citeturn125524search13turn125524search8

---

## Step 4 – Run your node

Open another terminal and source ROS 2 and the workspace again:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

Run the node:

```bash
ros2 run turtlesim_relative_rotate rotate_relative_pose
```

The turtle should rotate by 90 degrees relative to its current heading and then stop.

---

## Step 4 – Inspect the topics

You can check the available topics:

```bash
ros2 topic list
```

You should see topics such as:

```bash
/turtle1/cmd_vel
/turtle1/pose
```

To inspect the pose topic:

```bash
ros2 topic echo /turtle1/pose
```

You will see values for `x`, `y`, `theta`, `linear_velocity`, and `angular_velocity`. The pose topic is a streamed ROS 2 topic, which is appropriate for continuously updated state data. citeturn125524search0turn125524search1

---

## Step 4 – Visualise the node graph

Run:

```bash
rqt_graph
```

You should see:

- your node subscribing to `/turtle1/pose`
- your node publishing to `/turtle1/cmd_vel`
- the turtlesim node connected to both topics

---

## Try changing the angle

You can modify this line in the code:

```python
self.desired_relative_angle = math.pi / 2.0
```

Examples:

```python
self.desired_relative_angle = math.pi
```

Rotates 180 degrees.

```python
self.desired_relative_angle = -math.pi / 2.0
```

Rotates 90 degrees clockwise.

```python
self.desired_relative_angle = math.pi / 4.0
```

Rotates 45 degrees counter-clockwise.

After changing the code, rebuild and source again:

```bash
cd ~/ros2_ws
colcon build --packages-select turtlesim_relative_rotate --symlink-install
source ~/ros2_ws/install/setup.bash
```

---

## Extension activity

Try improving the node by:

- declaring `desired_relative_angle` as a ROS 2 parameter
- reducing angular speed as the turtle approaches the target angle
- printing the live angle error in the terminal
- combining this node with a straight-line motion node

---

## Summary

In this tutorial, you created a ROS 2 Python node that rotates the turtle by a relative angle using pose feedback.

The node:

- reads the current heading from `/turtle1/pose`
- calculates the target heading from the current heading
- continuously polls the orientation using a timer
- commands angular velocity using `/turtle1/cmd_vel`
- stops when the desired angle is reached

This is an important stepping stone before building more advanced closed-loop motion controllers for mobile robots.

