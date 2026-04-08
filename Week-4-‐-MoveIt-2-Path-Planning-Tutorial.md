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

## 1. Import Section

### `import time`
This imports Python’s built-in `time` module.

It is used here:

```python
time.sleep(1.0)
```

This adds a short delay after sending the trajectory for execution.

---

### `import rclpy`
This imports the ROS 2 Python client library.

It is required to:
- initialise ROS 2
- run ROS 2 nodes
- shut down ROS 2 properly

---

### `from rclpy.node import Node`
This imports the ROS 2 `Node` class.

Your class will inherit from this so that it behaves like a ROS 2 node.

---

### `from geometry_msgs.msg import PoseStamped`
This imports the `PoseStamped` message type.

A `PoseStamped` contains:
- a header
- a pose

The pose contains:
- position (`x`, `y`, `z`)
- orientation (`x`, `y`, `z`, `w` quaternion)

This is used to define the robot end-effector target pose.

---

### `from moveit.planning import MoveItPy`
This imports the Python interface to MoveIt 2.

It allows your program to:
- connect to MoveIt
- select a planning group
- define a target
- plan a path
- execute the path

---

## 2. Class Definition

### `class MoveRobotNode(Node):`
This creates a class named `MoveRobotNode`.

It inherits from `Node`, so it becomes a ROS 2 node.

This is the main object-oriented part of the code.

Instead of placing all logic in `main()`, the robot behaviour is grouped inside this class.

---

## 3. Constructor

### `def __init__(self):`
This is the constructor method.

It runs automatically when the object is created.

Its job is to initialise the node and create the MoveIt interface.

---

### `super().__init__("move_robot_node")`
This calls the parent `Node` constructor.

It creates a ROS 2 node with the name:

```python
move_robot_node
```

This is standard ROS 2 object-oriented syntax.

---

### `self.planning_group = "arm"`
This stores the planning group name as an object variable.

The planning group is the joint group that MoveIt will move.

This must match your MoveIt configuration.

---

### `self.base_frame = "base_link"`
This stores the base reference frame.

The target pose will be defined relative to this frame.

---

### `self.end_effector_link = "link_ee"`
This stores the link name of the end-effector.

MoveIt will try to move this link to the target pose.

---

### `self.get_logger().info("Initializing MoveItPy...")`
This prints an informational message through the ROS 2 logger.

Because this class inherits from `Node`, you can use:

```python
self.get_logger()
```

instead of creating a separate logger manually.

---

### `self.robot = MoveItPy(node_name="moveit_py_node")`
This creates the MoveItPy interface.

MoveItPy is the Python connection to MoveIt 2.

It is stored as an object variable so it can be reused by other methods.

---
* * *

# Step 5: Add a Launch File for the Python Node

In this tutorial, the Python node uses `MoveItPy`.  
Unlike a simple ROS 2 Python node, `MoveItPy` needs the MoveIt configuration parameters such as:

- robot description
- semantic robot description
- planning pipelines
- kinematics settings
- controller settings

These parameters are normally provided by the MoveIt configuration package when the node is started with a launch file.

Because of that, do **not** run this node directly with `ros2 run`.

Instead, create a launch file that loads the existing MoveIt configuration package and then starts the Python node with those parameters.

Go to your package:

    cd ~/ros2_ws/src/my_robot_moveit_py

Create a `launch` folder:

    mkdir -p launch

Create the launch file:

    gedit ~/ros2_ws/src/my_robot_moveit_py/launch/move_arm.launch.py

Paste the following code into the file:

```python
from launch import LaunchDescription
from launch_ros.actions import Node
from moveit_configs_utils import MoveItConfigsBuilder
from ament_index_python.packages import get_package_share_directory
import os


def generate_launch_description():
    config_pkg = "serial_link_robot_moveit_config"

    moveit_config = (
        MoveItConfigsBuilder(
            robot_name="serial_link_robot",
            package_name=config_pkg,
        )
        .planning_pipelines(
            default_planning_pipeline="ompl",
            pipelines=["ompl"],
        )
        .trajectory_execution(file_path="config/moveit_controllers.yaml")
        .moveit_cpp(
            file_path=os.path.join(
                get_package_share_directory(config_pkg),
                "config",
                "planning.yaml",
            )
        )
        .to_moveit_configs()
    )

    move_arm_node = Node(
        package="my_robot_moveit_py",
        executable="move_arm",
        output="screen",
        parameters=[moveit_config.to_dict()],
    )

    return LaunchDescription([move_arm_node])
```

## 🔧 6 Create planning.yaml

Run:
```
gedit ~/ros2_ws/src/serial_link_robot_moveit_config/config/planning.yaml
```
Put this inside:

```
planning_pipelines:
  pipeline_names: ["ompl"]

plan_request_params:
  planning_attempts: 1
  planning_pipeline: ompl
  planner_id: "RRTConnectkConfigDefault"
  planning_time: 5.0
  max_velocity_scaling_factor: 1.0
  max_acceleration_scaling_factor: 1.0
```
This file gives MoveItPy a planning pipeline name and default request parameters. MoveIt-related examples use this kind of extra YAML for the Python API path-planning setup.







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
