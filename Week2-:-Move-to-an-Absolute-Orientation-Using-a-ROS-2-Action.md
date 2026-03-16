# ROS 2 Turtlesim Tutorial

# Move to an Absolute Orientation Using a ROS 2 Action

* * *

## Overview

This tutorial demonstrates how to rotate the turtle to a **desired absolute orientation** in ROS 2 using an **action client** written in Python.

Instead of publishing velocity commands manually, this approach sends a goal to the built-in turtlesim action server:

`/turtle1/rotate_absolute`

This is a good introduction to ROS 2 actions because turtlesim already provides the action server.

* * *

# Learning Objectives

After completing this tutorial, you will be able to:

- Understand what an action client does in ROS 2
- Send a goal to the turtlesim `rotate_absolute` action server
- Rotate the turtle to a target angle in radians
- Receive action feedback and result
- Configure a ROS 2 Python executable using `setup.py`

* * *

# 1️⃣ Run turtlesim

Open **Terminal 1**:

```bash
ros2 run turtlesim turtlesim_node
```

You can also monitor the turtle pose in another terminal:

```bash
ros2 topic echo /turtle1/pose
```

The turtle pose message includes `theta`, which is the turtle’s current orientation in radians.

* * *

# 2️⃣ Check the action server

Before writing code, verify that turtlesim provides the action server:

```bash
ros2 action list
```

You should see:

```bash
/turtle1/rotate_absolute
```

To check the action type:

```bash
ros2 action list -t
```

Expected output:

```bash
/turtle1/rotate_absolute [turtlesim/action/RotateAbsolute]
```

To inspect the action definition:

```bash
ros2 interface show turtlesim/action/RotateAbsolute
```

You should see:

```text
# The desired heading in radians
float32 theta
---
# The angular displacement in radians to the starting position
float32 delta
---
# The remaining rotation in radians
float32 remaining
```

* * *

# 3️⃣ Create a ROS 2 Python Package

Open **Terminal 2**:

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python turtle_absolute_action --dependencies rclpy rclpy.action turtlesim
```

> Note: if `rclpy.action` is not accepted by your setup, create the package with:
>
> ```bash
> ros2 pkg create --build-type ament_python turtle_absolute_action --dependencies rclpy turtlesim
> ```
>
> The Python import for the action client still comes from `rclpy.action` inside the code.

* * *

# 4️⃣ Create the Node (Action Client)

Create the file:

```bash
~/ros2_ws/src/turtle_absolute_action/turtle_absolute_action/rotate_absolute_client.py
```

Paste the following code:

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from turtlesim.action import RotateAbsolute


class RotateAbsoluteClient(Node):

    def __init__(self):
        super().__init__('rotate_absolute_client')

        # Parameter for the target orientation in radians
        self.declare_parameter('theta', 1.57)
        self.target_theta = float(self.get_parameter('theta').value)

        # Create the action client
        self._action_client = ActionClient(
            self,
            RotateAbsolute,
            '/turtle1/rotate_absolute'
        )

        self.get_logger().info(
            f'Waiting for action server /turtle1/rotate_absolute...'
        )
        self._action_client.wait_for_server()

        self.send_goal(self.target_theta)

    def send_goal(self, theta):
        goal_msg = RotateAbsolute.Goal()
        goal_msg.theta = float(theta)

        self.get_logger().info(
            f'Sending goal: rotate turtle to {theta:.2f} rad'
        )

        self._send_goal_future = self._action_client.send_goal_async(
            goal_msg,
            feedback_callback=self.feedback_callback
        )
        self._send_goal_future.add_done_callback(self.goal_response_callback)

    def goal_response_callback(self, future):
        goal_handle = future.result()

        if not goal_handle.accepted:
            self.get_logger().info('Goal rejected.')
            rclpy.shutdown()
            return

        self.get_logger().info('Goal accepted.')

        self._get_result_future = goal_handle.get_result_async()
        self._get_result_future.add_done_callback(self.get_result_callback)

    def feedback_callback(self, feedback_msg):
        remaining = feedback_msg.feedback.remaining
        self.get_logger().info(
            f'Remaining angle: {remaining:.3f} rad'
        )

    def get_result_callback(self, future):
        result = future.result().result
        self.get_logger().info(
            f'Rotation finished. Delta moved: {result.delta:.3f} rad'
        )
        rclpy.shutdown()


def main(args=None):
    rclpy.init(args=args)
    node = RotateAbsoluteClient()
    rclpy.spin(node)
    node.destroy_node()


if __name__ == '__main__':
    main()
```

* * *

# 5️⃣ Update `setup.py` (Entry Point Configuration)

Edit:

```bash
~/ros2_ws/src/turtle_absolute_action/setup.py
```

Add the entry point inside `entry_points`:

```python
entry_points={
    'console_scripts': [
        'rotate_absolute_client = turtle_absolute_action.rotate_absolute_client:main',
    ],
},
```

* * *

# 6️⃣ Build the Package

Go to your workspace root and build:

```bash
cd ~/ros2_ws
colcon build --packages-select turtle_absolute_action
```

Source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

If your workspace is already added to `~/.bashrc`, opening a new terminal may source it automatically.

* * *

# 7️⃣ Run the Node

Make sure `turtlesim_node` is still running, then in a new terminal run:

```bash
ros2 run turtle_absolute_action rotate_absolute_client --ros-args -p theta:=1.57
```

This rotates the turtle to approximately **90 degrees**.

Some useful examples:

```bash
ros2 run turtle_absolute_action rotate_absolute_client --ros-args -p theta:=0.0
```

Rotate to **0 rad**.

```bash
ros2 run turtle_absolute_action rotate_absolute_client --ros-args -p theta:=3.14
```

Rotate to approximately **180 degrees**.

```bash
ros2 run turtle_absolute_action rotate_absolute_client --ros-args -p theta:=-1.57
```

Rotate to approximately **-90 degrees**.

* * *

# 8️⃣ Test the action from the CLI

You can also test the same action without writing code:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}" --feedback
```

This is a very useful command for checking that the action server is working before debugging your Python node.

* * *

# Detailed Code Explanation

* * *

## 1️⃣ Import statements

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from turtlesim.action import RotateAbsolute
```

These imports provide:

- `rclpy` → core ROS 2 Python library
- `Node` → base class for the ROS 2 node
- `ActionClient` → used to send goals to an action server
- `RotateAbsolute` → the turtlesim action definition

* * *

## 2️⃣ Class-based node

```python
class RotateAbsoluteClient(Node):
```

The node is implemented as a class, which is the recommended ROS 2 structure.

This allows the node to manage:

- parameters
- logging
- the action client
- callbacks for feedback and result

* * *

## 3️⃣ Parameter

```python
self.declare_parameter('theta', 1.57)
self.target_theta = float(self.get_parameter('theta').value)
```

This creates a configurable parameter called `theta`.

So you can change the desired orientation when running the node:

```bash
ros2 run turtle_absolute_action rotate_absolute_client --ros-args -p theta:=3.14
```

* * *

## 4️⃣ Action client creation

```python
self._action_client = ActionClient(
    self,
    RotateAbsolute,
    '/turtle1/rotate_absolute'
)
```

This creates a client for the turtlesim action server.

- `self` → this node owns the client
- `RotateAbsolute` → action type
- `/turtle1/rotate_absolute` → action name

* * *

## 5️⃣ Wait for the server

```python
self._action_client.wait_for_server()
```

The node waits until the turtlesim action server becomes available.

This avoids trying to send a goal before the server is ready.

* * *

## 6️⃣ Goal message

```python
goal_msg = RotateAbsolute.Goal()
goal_msg.theta = float(theta)
```

The goal contains the desired absolute heading in radians.

This means the turtle will rotate until its final orientation becomes the requested angle.

* * *

## 7️⃣ Send goal asynchronously

```python
self._send_goal_future = self._action_client.send_goal_async(
    goal_msg,
    feedback_callback=self.feedback_callback
)
```

The goal is sent asynchronously.

That means the node does not freeze while waiting. Instead, ROS 2 calls the related callbacks when:

- the goal is accepted or rejected
- feedback arrives
- the final result is ready

* * *

## 8️⃣ Goal response callback

```python
def goal_response_callback(self, future):
```

This callback checks whether the action server accepted the goal.

If accepted, the node requests the final result.

* * *

## 9️⃣ Feedback callback

```python
def feedback_callback(self, feedback_msg):
    remaining = feedback_msg.feedback.remaining
```

The action server continuously provides feedback.

For this action, feedback tells us the **remaining angle** before the turtle reaches the target orientation.

* * *

## 🔟 Result callback

```python
def get_result_callback(self, future):
    result = future.result().result
```

When the rotation is complete, this callback receives the result.

For `RotateAbsolute`, the result contains:

- `delta` → total angular displacement performed

After printing the result, the node shuts down.

* * *

# What is an Action?

A ROS 2 action is used for tasks that:

- take some time to finish
- provide feedback while running
- return a final result at the end
- may be cancelled if needed

Actions are useful when a simple topic is not enough and a service is too limited.

In this example:

- **Goal** → target angle `theta`
- **Feedback** → remaining angle
- **Result** → total rotation `delta`

* * *

# Absolute Orientation vs Relative Rotation

This tutorial uses **absolute orientation**.

That means:

- `theta = 0.0` → face the zero-angle direction
- `theta = 1.57` → face about 90°
- `theta = 3.14` → face about 180°

It does **not** mean “rotate by this amount from the current heading”.

The turtle turns until its final orientation matches the requested absolute angle.

* * *

# Useful Commands for Debugging

Check active actions:

```bash
ros2 action list
```

Check the action type:

```bash
ros2 action list -t
```

Get more information:

```bash
ros2 action info /turtle1/rotate_absolute
```

Check current turtle orientation:

```bash
ros2 topic echo /turtle1/pose
```

Visualize the ROS graph:

```bash
rqt_graph
```

* * *

# Summary

In this tutorial, you learned how to:

- use the turtlesim `rotate_absolute` action server
- create a Python ROS 2 action client
- send a target orientation as a goal
- receive feedback and result messages
- rotate the turtle to an absolute heading

This is a good foundation before creating your own custom ROS 2 action servers and action clients.
