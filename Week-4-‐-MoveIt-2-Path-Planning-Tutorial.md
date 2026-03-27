# 🚀 ROS 2 Jazzy Tutorial: Create a ROS 2 Package to Move a Robotic Arm with MoveIt 2

---

## 🤖 Introduction

This tutorial shows how to create a **ROS 2 package** in **ROS 2 Jazzy** and use it to move a robotic arm with **MoveIt 2**.

In this tutorial, we create a **Python-based ROS 2 package** using `ament_python`, then add a Python node that sends a pose goal to the robotic arm through MoveIt 2.

This tutorial assumes you already have:

- ROS 2 Jazzy installed
- MoveIt 2 installed
- a working MoveIt configuration package for your robot
- a planning group called `arm`
- an end-effector link called `link_ee`
- a base frame called `base_link`

---

## 🎯 What You Will Do

In this tutorial, you will:

1. create a ROS 2 package  
2. add a Python script to move the robot arm  
3. update `setup.py`  
4. build the workspace  
5. launch MoveIt 2  
6. run the ROS 2 node with `ros2 run`  

---

# 📦 Step 1: Create a ROS 2 Package

Go to your ROS 2 workspace source folder:

```bash
cd ~/ros2_ws/src
```

Create a new ROS 2 package:

```bash
ros2 pkg create --build-type ament_python my_robot_moveit_py
```

### Explanation

- `ros2 pkg create` creates a new ROS 2 package
- `--build-type ament_python` creates a Python-based ROS 2 package
- `my_robot_moveit_py` is the package name

This creates the basic ROS 2 package files needed to add Python code.

---

# 📁 Step 2: Create a Scripts Folder

Go into the package:

```bash
cd ~/ros2_ws/src/my_robot_moveit_py
```

Create a folder for Python scripts:

```bash
mkdir scripts
```

Create an empty `__init__.py` file:

```bash
touch scripts/__init__.py
```

### Explanation

- `scripts/` stores your Python nodes
- `__init__.py` makes the folder behave like a Python module

This is needed so ROS 2 can import the Python file correctly through `setup.py`.

---

# 🧾 Step 3: Add the Python Node

Create the Python file:

```bash
gedit ~/ros2_ws/src/my_robot_moveit_py/scripts/move_robot_arm_ros2.py
```

Paste the following code into the file:

```python
#!/usr/bin/env python3

import time

import rclpy
from geometry_msgs.msg import PoseStamped
from rclpy.logging import get_logger

from moveit.planning import MoveItPy


PLANNING_GROUP = "arm"
BASE_FRAME = "base_link"
END_EFFECTOR_LINK = "link_ee"


def plan_and_execute(robot: MoveItPy, planning_component, logger) -> bool:
    logger.info("Planning trajectory...")
    plan_result = planning_component.plan()

    if not plan_result:
        logger.error("Planning failed. Check the target pose or robot configuration.")
        return False

    logger.info("Executing trajectory...")
    robot.execute(plan_result.trajectory, controllers=[])
    time.sleep(1.0)
    return True


def main() -> None:
    rclpy.init()
    logger = get_logger("move_robot_arm_ros2")

    logger.info("Creating MoveItPy interface...")
    robot = MoveItPy(node_name="moveit_py_path_planning")

    logger.info(f"Using planning group: {PLANNING_GROUP}")
    planning_component = robot.get_planning_component(PLANNING_GROUP)

    planning_component.set_start_state_to_current_state()

    pose_goal = PoseStamped()
    pose_goal.header.frame_id = BASE_FRAME

    pose_goal.pose.orientation.w = 1.0
    pose_goal.pose.position.x = 0.30
    pose_goal.pose.position.y = 0.10
    pose_goal.pose.position.z = 0.25

    logger.info(
        "Setting pose goal: "
        f"x={pose_goal.pose.position.x:.2f}, "
        f"y={pose_goal.pose.position.y:.2f}, "
        f"z={pose_goal.pose.position.z:.2f}"
    )

    planning_component.set_goal_state(
        pose_stamped_msg=pose_goal,
        pose_link=END_EFFECTOR_LINK,
    )

    plan_and_execute(robot, planning_component, logger)

    logger.info("Done.")
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

---

## 🔍 Code Explanation

### Import section

```python
import time
import rclpy
from geometry_msgs.msg import PoseStamped
from rclpy.logging import get_logger
from moveit.planning import MoveItPy
```

This imports:

- `time` for a short delay after execution  
- `rclpy` for ROS 2 Python support  
- `PoseStamped` to define the target pose  
- `get_logger` to print messages  
- `MoveItPy` as the main Python interface to MoveIt 2  

---

### Robot configuration names

```python
PLANNING_GROUP = "arm"
BASE_FRAME = "base_link"
END_EFFECTOR_LINK = "link_ee"
```

These values must match your robot configuration.

- `arm` is the MoveIt planning group
- `base_link` is the robot base frame
- `link_ee` is the end-effector link

If your robot uses different names, change them here.

---

### Planning and execution helper

```python
def plan_and_execute(robot: MoveItPy, planning_component, logger) -> bool:
```

This helper function:

1. asks MoveIt to plan a path  
2. checks whether planning succeeded  
3. executes the trajectory if successful  

---

### ROS 2 startup

```python
rclpy.init()
```

This starts ROS 2 communication.

---

### Create MoveItPy interface

```python
robot = MoveItPy(node_name="moveit_py_path_planning")
```

This creates the main MoveIt 2 Python object.

---

### Get the planning component

```python
planning_component = robot.get_planning_component(PLANNING_GROUP)
```

This selects the robot group that MoveIt should control.

---

### Set start state

```python
planning_component.set_start_state_to_current_state()
```

This tells MoveIt to begin planning from the robot’s current position.

---

### Create the target pose

```python
pose_goal = PoseStamped()
pose_goal.header.frame_id = BASE_FRAME
pose_goal.pose.orientation.w = 1.0
pose_goal.pose.position.x = 0.30
pose_goal.pose.position.y = 0.10
pose_goal.pose.position.z = 0.25
```

This defines the pose the end effector should move to.

- position is in metres
- orientation is a simple neutral quaternion

---

### Set the goal for the end effector

```python
planning_component.set_goal_state(
    pose_stamped_msg=pose_goal,
    pose_link=END_EFFECTOR_LINK,
)
```

This tells MoveIt:

- which pose to reach
- which link should reach it

---

### Shut down ROS 2

```python
rclpy.shutdown()
```

This closes ROS 2 cleanly when the program finishes.

---

# ⚙️ Step 4: Make the Node Executable

Run:

```bash
chmod +x ~/ros2_ws/src/my_robot_moveit_py/scripts/move_robot_arm_ros2.py
```

### Explanation

This gives the file permission to run as a program.

---

# 📝 Step 5: Update `setup.py`

Open the file:

```bash
gedit ~/ros2_ws/src/my_robot_moveit_py/setup.py
```

Replace it with:

```python
from setuptools import setup

package_name = 'my_robot_moveit_py'

setup(
    name=package_name,
    version='0.0.0',
    packages=['scripts'],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='your_name',
    maintainer_email='your_email@example.com',
    description='MoveIt 2 Python examples for ROS 2 Jazzy',
    license='Apache License 2.0',
    entry_points={
        'console_scripts': [
            'move_arm = scripts.move_robot_arm_ros2:main',
        ],
    },
)
```

### Explanation

This registers the Python script as a ROS 2 executable.

The important line is:

```python
'move_arm = scripts.move_robot_arm_ros2:main',
```

This means:

- ROS 2 command name → `move_arm`
- Python file → `move_robot_arm_ros2.py`
- function to run → `main()`

---

# 🔨 Step 6: Build the Workspace

Go back to the workspace root:

```bash
cd ~/ros2_ws
```

Build the workspace:

```bash
colcon build --symlink-install
```

Source the workspace:

```bash
source install/setup.bash
```

### Explanation

- `colcon build` builds the ROS 2 packages
- `--symlink-install` is useful during development
- `source install/setup.bash` updates the current terminal

---

# ▶️ Step 7: Launch MoveIt 2

In a terminal, run:

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch my_robot_moveit_config demo.launch.py
```

### Explanation

This starts:

- MoveIt 2
- RViz2
- the robot model
- the planning system

Keep this terminal open.

---

# ▶️ Step 8: Run the ROS 2 Package Node

Open a second terminal and run:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run my_robot_moveit_py move_arm
```

### Explanation

This runs the Python node you added through `setup.py`.

If planning succeeds, the robotic arm should move to the target pose in RViz2.

---

# 🎯 Expected Result

If everything is correct:

- RViz2 shows the robot
- the ROS 2 node starts
- MoveIt plans a path
- the arm moves to the pose goal

---

# 🚨 Common Errors

## `ros2 run` cannot find `move_arm`

Possible reasons:

- `setup.py` is wrong
- workspace was not rebuilt
- terminal was not sourced
- `__init__.py` is missing

## Planning fails

Possible reasons:

- goal is outside reachable workspace
- planning group name is wrong
- end-effector link name is wrong
- robot is in collision

## Robot does not move

Possible reasons:

- MoveIt demo is not running
- controller configuration is incomplete
- package names do not match your robot setup

---

# ✅ Summary

In this tutorial, you learned how to:

- create a ROS 2 package in Jazzy
- add a Python MoveIt 2 node
- register it in `setup.py`
- build the package
- run the node with `ros2 run`
- move a robotic arm using MoveIt 2

This is the standard beginner workflow for creating a ROS 2 package to move a robotic arm in ROS 2 Jazzy.
