# 🚀 Week 4 – MoveIt 2 Path Planning (ROS 2 Jazzy)

---

## 🤖 What is MoveIt?

**MoveIt 2** is a powerful motion planning framework used in ROS 2 for controlling robotic manipulators.

It provides:
- 📐 Inverse Kinematics (IK)
- 🛤️ Motion Planning
- 🚫 Collision Avoidance
- 🎯 Trajectory Execution
- 👁️ Visualization in RViz2

---

## 📥 Install MoveIt 2

```bash
sudo apt update
sudo apt install ros-jazzy-moveit-py
sudo apt install ros-jazzy-moveit
sudo apt install ros-jazzy-moveit-setup-assistant
sudo apt install ros-jazzy-joint-state-publisher-gui
```

---

## Update URDF file (**Important)

In this tutorial, we will upgrade our robotic arm to a 6-degree-of-freedom (6-DOF) configuration. The 4-link robotic arm developed in the previous tutorial has a limited workspace, meaning not all positions and orientations can be achieved.

Therefore, you should redo Week 4, Tutorials 1 and 2 using the updated URDF provided. Before running the MoveIt Setup Assistant, make sure to delete the contents of the serial_link_robot_moveit_config folder to avoid conflicts with the previous configuration.

Once the new robotic arm is properly configured, you can proceed with the remaining parts of the tutorial.

```bash
<?xml version="1.0"?>
<robot name="serial_link_robot">

  <!-- Base -->
  <link name="base_link">
    <visual>
      <origin xyz="0 0 0.045" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.09" length="0.09"/>
      </geometry>
      <material name="gray">
        <color rgba="0.4 0.4 0.4 1.0"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.045" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.09" length="0.09"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 1: base rotation -->
  <joint name="joint_1" type="revolute">
    <parent link="base_link"/>
    <child link="link_1"/>
    <origin xyz="0 0 0.09" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="-6.283" upper="6.283" effort="150" velocity="1.5"/>
  </joint>

  <!-- Link 1: shoulder pedestal -->
  <link name="link_1">
    <visual>
      <origin xyz="0 0 0.08" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.075" length="0.16"/>
      </geometry>
      <material name="light_gray">
        <color rgba="0.75 0.75 0.75 1.0"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.08" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.075" length="0.16"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 2: shoulder -->
  <joint name="joint_2" type="revolute">
    <parent link="link_1"/>
    <child link="link_2"/>
    <origin xyz="0 0 0.16" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
    <limit lower="-3.14" upper="3.14" effort="150" velocity="1.5"/>
  </joint>

  <!-- Link 2: upper arm -->
  <link name="link_2">
    <visual>
      <origin xyz="0 0 0.2125" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.055" length="0.425"/>
      </geometry>
      <material name="blue">
        <color rgba="0.1 0.1 0.8 1.0"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.2125" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.055" length="0.425"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 3: elbow -->
  <joint name="joint_3" type="revolute">
    <parent link="link_2"/>
    <child link="link_3"/>
    <origin xyz="0 0 0.425" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
    <limit lower="-3.14" upper="3.14" effort="120" velocity="1.5"/>
  </joint>

  <!-- Link 3: forearm -->
  <link name="link_3">
    <visual>
      <origin xyz="0 0 0.196" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.05" length="0.392"/>
      </geometry>
      <material name="red">
        <color rgba="0.85 0.1 0.1 1.0"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.196" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.05" length="0.392"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 4: wrist 1 -->
  <joint name="joint_4" type="revolute">
    <parent link="link_3"/>
    <child link="link_4"/>
    <origin xyz="0 0 0.392" rpy="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit lower="-6.283" upper="6.283" effort="80" velocity="2.0"/>
  </joint>

  <!-- Link 4: wrist section 1 -->
  <link name="link_4">
    <visual>
      <origin xyz="0 0 0.055" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.04" length="0.11"/>
      </geometry>
      <material name="green">
        <color rgba="0.1 0.7 0.1 1.0"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.055" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.04" length="0.11"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 5: wrist 2 -->
  <joint name="joint_5" type="revolute">
    <parent link="link_4"/>
    <child link="link_5"/>
    <origin xyz="0 0 0.11" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
    <limit lower="-6.283" upper="6.283" effort="60" velocity="2.5"/>
  </joint>

  <!-- Link 5: wrist section 2 -->
  <link name="link_5">
    <visual>
      <origin xyz="0 0 0.0475" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.035" length="0.095"/>
      </geometry>
      <material name="orange">
        <color rgba="1.0 0.5 0.0 1.0"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.0475" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.035" length="0.095"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 6: wrist 3 / tool flange rotation -->
  <joint name="joint_6" type="revolute">
    <parent link="link_5"/>
    <child link="link_6"/>
    <origin xyz="0 0 0.095" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="-6.283" upper="6.283" effort="40" velocity="3.0"/>
  </joint>

  <!-- Link 6: tool mount -->
  <link name="link_6">
    <visual>
      <origin xyz="0 0 0.0415" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.03" length="0.083"/>
      </geometry>
      <material name="purple">
        <color rgba="0.5 0.1 0.7 1.0"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.0415" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.03" length="0.083"/>
      </geometry>
    </collision>
  </link>

  <!-- End effector -->
  <joint name="joint_ee" type="fixed">
    <parent link="link_6"/>
    <child link="link_ee"/>
    <origin xyz="0 0 0.083" rpy="0 0 0"/>
  </joint>

  <link name="link_ee">
    <visual>
      <origin xyz="0 0 0.03" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.028" length="0.06"/>
      </geometry>
      <material name="white">
        <color rgba="1 1 1 1.0"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.03" rpy="0 0 0"/>
      <geometry>
        <cylinder radius="0.028" length="0.06"/>
      </geometry>
    </collision>
  </link>

</robot>

```

## 📁 1. Create a ROS 2 Package

Before writing any code, we need a ROS 2 package to organise our files.

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python my_robot_moveit_py
```

👉 This creates a Python-based ROS 2 package.

---

## 📁 2. Package Structure

After setup, your package should follow this structure:

```
my_robot_moveit_py/
├── my_robot_moveit_py/
│   ├── __init__.py
│   └── move_robot_arm_ros2.py
├── resource/
│   └── my_robot_moveit_py
├── package.xml
├── setup.py
└── setup.cfg
```

👉 This is the **standard ROS 2 Python package structure**.

---

## 🧾 3. Create the MoveIt Control Node

Create the Python file:

```bash
gedit ~/ros2_ws/src/my_robot_moveit_py/my_robot_moveit_py/move_robot_arm_ros2.py
```

---

### 💡 What this node does

- Connects to MoveIt 2
- Sets a target pose
- Plans a trajectory
- Executes the motion

---

### 🧠 Code

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient

from geometry_msgs.msg import PoseStamped
from moveit_msgs.action import MoveGroup
from moveit_msgs.msg import (
    Constraints,
    PositionConstraint,
    MotionPlanRequest,
    PlanningOptions,
)
from shape_msgs.msg import SolidPrimitive


class MoveToPosition(Node):
    def __init__(self):
        super().__init__('move_arm_position')

        self._action_client = ActionClient(self, MoveGroup, '/move_action')
        self.get_logger().info('Waiting for /move_action server...')
        self._action_client.wait_for_server()
        self.get_logger().info('Connected to /move_action')

    def send_position_goal(self):
        goal_msg = MoveGroup.Goal()

        request = MotionPlanRequest()
        request.group_name = 'arm'
        request.allowed_planning_time = 20.0
        request.num_planning_attempts = 20

        target_pose = PoseStamped()
        target_pose.header.frame_id = 'base_link'

        # Small move from your initial position
        target_pose.pose.position.x = -0.20
        target_pose.pose.position.y = 1.0
        target_pose.pose.position.z = 0.2

        position_constraint = PositionConstraint()
        position_constraint.header = target_pose.header
        position_constraint.link_name = 'link_ee'

        region = SolidPrimitive()
        region.type = SolidPrimitive.BOX
        region.dimensions = [0.05, 0.05, 0.05]

        position_constraint.constraint_region.primitives.append(region)
        position_constraint.constraint_region.primitive_poses.append(target_pose.pose)
        position_constraint.weight = 1.0

        constraints = Constraints()
        constraints.position_constraints.append(position_constraint)

        request.goal_constraints = [constraints]
        goal_msg.request = request
        goal_msg.planning_options = PlanningOptions()

        self.get_logger().info(
            f"Sending position-only goal to "
            f"x={target_pose.pose.position.x}, "
            f"y={target_pose.pose.position.y}, "
            f"z={target_pose.pose.position.z}"
        )

        future = self._action_client.send_goal_async(goal_msg)
        future.add_done_callback(self.goal_response_callback)

    def goal_response_callback(self, future):
        goal_handle = future.result()

        if not goal_handle.accepted:
            self.get_logger().error('Goal rejected')
            rclpy.shutdown()
            return

        self.get_logger().info('Goal accepted')
        result_future = goal_handle.get_result_async()
        result_future.add_done_callback(self.result_callback)

    def result_callback(self, future):
        result = future.result().result
        self.get_logger().info(f"Result error code: {result.error_code.val}")
        rclpy.shutdown()


def main(args=None):
    rclpy.init(args=args)
    node = MoveToPosition()
    node.send_position_goal()
    rclpy.spin(node)


if __name__ == '__main__':
    main()
```

---

## ⚙️ 4. Configure setup.py
```bash
gedit ~/ros2_ws/src/my_robot_moveit_py/setup.py
```

---


```python
from setuptools import find_packages, setup
import os
from glob import glob

package_name = 'my_robot_moveit_py'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
         ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'), glob('launch/*.py')),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='Your Name',
    maintainer_email='you@example.com',
    description='Python MoveIt control for custom robotic arm',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'move_arm = my_robot_moveit_py.move_robot_arm_ros2:main',
        ],
    },
)
```
# 📘 Code Explanation





This code creates a **ROS 2 Python node** that sends a **position-only motion goal** to MoveIt 2.  
The robot is asked to move its end-effector to a target position in 3D space, but the code does **not** force the robot to keep a specific orientation.

This is useful when:

- the tool only needs to reach a point,
- the wrist angle is not important,
- full pose planning is too restrictive,
- you want to simplify inverse kinematics and motion planning.

---

## Full Idea of the Program

The program follows this sequence:

1. Start a ROS 2 node.
2. Create an action client for MoveIt’s `/move_action` server.
3. Wait until the MoveIt action server becomes available.
4. Build a motion planning request.
5. Define a target position for the end-effector.
6. Create a small box-shaped position constraint around that target.
7. Send the goal asynchronously to MoveIt.
8. Check whether the goal is accepted.
9. Wait for the result.
10. Print the result code and shut down.

---

## 1. Shebang Line

```python
#!/usr/bin/env python3
```

This line tells the operating system to run the script using Python 3.

It is important when you want to run the file directly from the terminal, for example:

```bash
./move_arm_position.py
```

If this line is missing, Linux may not know which interpreter should execute the script.

---

## 2. Importing ROS 2 and MoveIt Libraries

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
```

### Explanation

- `rclpy` is the ROS 2 Python client library.
- `Node` is used to create a ROS 2 node.
- `ActionClient` allows the node to communicate with an action server.

In this program, the action server is MoveIt’s `/move_action` server, which handles planning requests.

---

## 3. Importing Message Types

```python
from geometry_msgs.msg import PoseStamped
from moveit_msgs.action import MoveGroup
from moveit_msgs.msg import (
    Constraints,
    PositionConstraint,
    MotionPlanRequest,
    PlanningOptions,
)
from shape_msgs.msg import SolidPrimitive
```

### Explanation of each imported type

#### `PoseStamped`
Stores a pose together with a reference frame.

A pose includes:

- position (`x`, `y`, `z`)
- orientation (`x`, `y`, `z`, `w` quaternion)

In this example, only the position part is used.

---

#### `MoveGroup`
This is the MoveIt action type used for planning and executing motion.

It allows the node to send a motion goal to the MoveIt action server.

---

#### `Constraints`
This is a container that holds one or more constraints for the planner.

Examples of possible constraints include:

- position constraints
- orientation constraints
- joint constraints

In this code, only a position constraint is used.

---

#### `PositionConstraint`
Defines where a specific robot link should be located.

Here, it is used to tell MoveIt where the end-effector should move.

---

#### `MotionPlanRequest`
Holds the main planning request settings, such as:

- planning group
- planning time
- number of planning attempts
- goal constraints

---

#### `PlanningOptions`
Contains optional planning or execution options.

In this example, default planning options are used.

---

#### `SolidPrimitive`
Defines a simple geometric region such as:

- box
- sphere
- cylinder
- cone

This code uses a **box** to define the allowed target region.

---

## 4. Defining the Node Class

```python
class MoveToPosition(Node):
```

This creates a custom ROS 2 node class called `MoveToPosition`.

Because it inherits from `Node`, it can use ROS 2 features such as:

- logging
- actions
- timers
- publishers
- subscribers

This class contains all the logic for sending the robot arm goal.

---

## 5. Constructor: Initialising the Node

```python
def __init__(self):
    super().__init__('move_arm_position')
```

### Explanation

This line creates the ROS 2 node and gives it the name:

```text
move_arm_position
```

This node name is what you would see if you run:

```bash
ros2 node list
```

Using a meaningful node name helps with debugging and system monitoring.

---

## 6. Creating the Action Client

```python
self._action_client = ActionClient(self, MoveGroup, '/move_action')
```

### Explanation

This creates an action client that connects to:

- **node**: `self`
- **action type**: `MoveGroup`
- **action name/topic**: `/move_action`

This means the node can now send motion planning requests to MoveIt.

### Why use an action?

An action is useful when a task:

- takes time,
- may provide progress,
- may succeed or fail later,
- should not block the whole program.

Motion planning and execution can take several seconds, so an action is appropriate.

---

## 7. Waiting for the MoveIt Action Server

```python
self.get_logger().info('Waiting for /move_action server...')
self._action_client.wait_for_server()
self.get_logger().info('Connected to /move_action')
```

### Explanation

These lines do three things:

1. Print a message to the terminal.
2. Wait until the MoveIt action server becomes available.
3. Print another message after the connection is successful.

### Why is this necessary?

If the node sends a goal before the action server is ready:

- the request may fail,
- the goal may not be sent properly,
- the program may behave unpredictably.

So this is a safety step.

---

## 8. Creating the Goal Message

```python
goal_msg = MoveGroup.Goal()
```

### Explanation

This creates the main action goal message that will be sent to MoveIt.

It is like a container that will hold:

- the motion planning request,
- the planning options.

---

## 9. Creating the Motion Planning Request

```python
request = MotionPlanRequest()
request.group_name = 'arm'
request.allowed_planning_time = 20.0
request.num_planning_attempts = 20
```

### Detailed explanation

#### `request = MotionPlanRequest()`
Creates an empty planning request.

---

#### `request.group_name = 'arm'`
Tells MoveIt which joint group to plan for.

This must match the planning group name defined in your SRDF file.

For example, if your MoveIt Setup Assistant created a planning group called `arm`, then this is correct.

If the group name is wrong, planning will fail.

---

#### `request.allowed_planning_time = 20.0`
Gives MoveIt up to **20 seconds** to find a solution.

A larger value gives the planner more time, which can help if:

- the robot has many joints,
- the target is difficult to reach,
- the environment is constrained.

---

#### `request.num_planning_attempts = 20`
Allows the planner to try planning multiple times.

This can improve the chance of success when the planner uses random sampling methods.

---

## 10. Creating the Target Pose

```python
target_pose = PoseStamped()
target_pose.header.frame_id = 'base_link'
```

### Explanation

This creates a target pose and sets the reference frame to `base_link`.

That means the target position is interpreted relative to the robot base.

### Why is the frame important?

All target coordinates must be interpreted in some coordinate frame.

Here, `base_link` means:

- `x`, `y`, `z` are measured from the robot base,
- the robot plans motion relative to that base frame.

If you use the wrong frame, the robot may move to an unexpected location.

---

## 11. Setting the Target Position

```python
target_pose.pose.position.x = -0.20
target_pose.pose.position.y = 1.0
target_pose.pose.position.z = 0.2
```

### Explanation

These values define the desired end-effector position.

So the target point is:

- **x = -0.20**
- **y = 1.0**
- **z = 0.2**

### Important observation

The code only sets the **position** values.  
It does **not** set the orientation values.

That means this is **not** a full pose goal.

MoveIt only needs to place the end-effector at the correct location, and it may choose any valid orientation.

---

## 12. Creating the Position Constraint

```python
position_constraint = PositionConstraint()
position_constraint.header = target_pose.header
position_constraint.link_name = 'link_ee'
```

### Explanation

This creates a constraint that applies to one robot link.

#### `position_constraint.header = target_pose.header`
Uses the same reference frame as the target pose.

So the constraint is also defined relative to `base_link`.

---

#### `position_constraint.link_name = 'link_ee'`
Tells MoveIt that the constraint applies to the end-effector link named `link_ee`.

This must match your URDF link name.

If your robot has a different end-effector link name, you must change it.

Common examples include:

- `ee_link`
- `tool0`
- `wrist_3_link`

If this name is wrong, MoveIt may fail to plan correctly.

---

## 13. Creating the Constraint Region

```python
region = SolidPrimitive()
region.type = SolidPrimitive.BOX
region.dimensions = [0.05, 0.05, 0.05]
```

### Explanation

This defines a **box-shaped region**.

The box dimensions are:

- 0.05 m in x
- 0.05 m in y
- 0.05 m in z

So the allowed target region is a cube with 5 cm sides.

### Why use a box instead of a single point?

In real planning problems, requiring the end-effector to reach one exact mathematical point can be too strict.

Using a small box gives the planner a little tolerance, which:

- makes planning easier,
- improves robustness,
- is more realistic.

So the robot only needs to place the end-effector **inside** that small region.

---







## 🔧 6. Build the Package

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

## ▶️ 7. Run MoveIt 2

```bash
ros2 launch serial_link_robot_moveit_config demo.launch.py
```

👉 This opens RViz and loads the robot.

---

## ▶️ 8. Run Your Node

Open a new terminal:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run my_robot_moveit_py move_arm
```

---

## 🎯 Expected Outcome

- MoveIt loads in RViz2
- Node runs successfully
- Robot plans a trajectory
- Robot moves to target pose

---

## ⚠️ Common Issues

### ❌ Node not found
- Did you build the workspace?
- Did you source it?

### ❌ Planning fails
- Wrong planning group name
- Goal out of reach

### ❌ Robot does not move
- MoveIt demo not running
- Controllers not configured

---

## 🧠 Key Learning

- ROS 2 Python packages use **ament_python**
- Python files must be inside the package folder
- MoveIt 2 uses planning groups and pose goals
- `setup.py` connects your code to `ros2 run`

---

## 🚀 Summary

✔ Created a ROS 2 Python package  
✔ Added a MoveIt control node  
✔ Planned and executed motion  
✔ Followed clean ROS 2 structure  

---
