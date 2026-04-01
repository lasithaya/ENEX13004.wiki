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
from geometry_msgs.msg import PoseStamped
from rclpy.logging import get_logger
from moveit.planning import MoveItPy

PLANNING_GROUP = "arm"
BASE_FRAME = "base_link"
END_EFFECTOR_LINK = "link_ee"

def plan_and_execute(robot, planning_component, logger):
    logger.info("Planning trajectory...")
    plan_result = planning_component.plan()

    if not plan_result:
        logger.error("Planning failed")
        return False

    logger.info("Executing trajectory...")
    robot.execute(plan_result.trajectory, controllers=[])
    time.sleep(1.0)
    return True

def main():
    rclpy.init()
    logger = get_logger("move_robot")

    robot = MoveItPy(node_name="moveit_py_node")
    planning_component = robot.get_planning_component(PLANNING_GROUP)

    planning_component.set_start_state_to_current_state()

    pose_goal = PoseStamped()
    pose_goal.header.frame_id = BASE_FRAME

    pose_goal.pose.orientation.w = 1.0
    pose_goal.pose.position.x = 0.30
    pose_goal.pose.position.y = 0.10
    pose_goal.pose.position.z = 0.25

    planning_component.set_goal_state(
        pose_stamped_msg=pose_goal,
        pose_link=END_EFFECTOR_LINK,
    )

    plan_and_execute(robot, planning_component, logger)

    logger.info("Motion complete")
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

---

## ⚙️ 4. Configure setup.py

```python
from setuptools import setup

package_name = 'my_robot_moveit_py'

setup(
    name=package_name,
    version='0.0.0',
    packages=[package_name],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='student',
    maintainer_email='student@email.com',
    description='MoveIt 2 control package',
    license='Apache 2.0',
    data_files=[
        ('share/ament_index/resource_index/packages',
         ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    entry_points={
        'console_scripts': [
            'move_arm = my_robot_moveit_py.move_robot_arm_ros2:main',
        ],
    },
)
```

---

## ⚙️ 5. Configure setup.cfg

```ini
[develop]
script_dir=$base/lib/my_robot_moveit_py

[install]
install_scripts=$base/lib/my_robot_moveit_py
```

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
ros2 launch my_robot_moveit_config demo.launch.py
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
