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
sudo apt install mesa-utils
sudo apt install ros-jazzy-moveit-py
sudo apt install ros-jazzy-moveit
sudo apt install ros-jazzy-moveit-setup-assistant
sudo apt install ros-jazzy-joint-state-publisher-gui
```

---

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
import time

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import PoseStamped
from moveit.planning import MoveItPy


class MoveRobotNode(Node):
    def __init__(self):
        super().__init__("move_robot_node")

        self.planning_group = "arm"
        self.base_frame = "base_link"
        self.end_effector_link = "link_ee"

        self.get_logger().info("Initializing MoveItPy...")
        self.robot = MoveItPy(node_name="moveit_py_node")
        self.planning_component = self.robot.get_planning_component(self.planning_group)

    def create_pose_goal(self, x, y, z, qx=0.0, qy=0.0, qz=0.0, qw=1.0):
        pose_goal = PoseStamped()
        pose_goal.header.frame_id = self.base_frame

        pose_goal.pose.position.x = x
        pose_goal.pose.position.y = y
        pose_goal.pose.position.z = z

        pose_goal.pose.orientation.x = qx
        pose_goal.pose.orientation.y = qy
        pose_goal.pose.orientation.z = qz
        pose_goal.pose.orientation.w = qw

        return pose_goal

    def set_start_state(self):
        self.get_logger().info("Setting start state to current state...")
        self.planning_component.set_start_state_to_current_state()

    def set_pose_goal(self, pose_goal):
        self.get_logger().info("Setting pose goal...")
        self.planning_component.set_goal_state(
            pose_stamped_msg=pose_goal,
            pose_link=self.end_effector_link,
        )

    def plan_and_execute(self):
        self.get_logger().info("Planning trajectory...")
        plan_result = self.planning_component.plan()

        if not plan_result:
            self.get_logger().error("Planning failed")
            return False

        self.get_logger().info("Executing trajectory...")
        self.robot.execute(plan_result.trajectory, controllers=[])
        time.sleep(1.0)
        return True

    def move_to_pose(self, x, y, z, qx=0.0, qy=0.0, qz=0.0, qw=1.0):
        self.set_start_state()
        pose_goal = self.create_pose_goal(x, y, z, qx, qy, qz, qw)
        self.set_pose_goal(pose_goal)
        success = self.plan_and_execute()

        if success:
            self.get_logger().info("Motion complete")
        else:
            self.get_logger().error("Motion failed")

        return success


def main(args=None):
    rclpy.init(args=args)

    node = MoveRobotNode()
    node.move_to_pose(0.30, 0.10, 0.25)

    node.destroy_node()
    rclpy.shutdown()


if __name__ == "__main__":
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
from glob import glob
import os

package_name = 'my_robot_moveit_py'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='root',
    maintainer_email='root@todo.todo',
    description='MoveIt 2 Python path planning package',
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
