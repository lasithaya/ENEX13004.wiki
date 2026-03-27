# 🚀 MoveIt 2 Path Planning Tutorial (ROS 2 Jazzy)

---

## 🤖 Introduction

This tutorial explains how to perform **path planning using Python in ROS 2 Jazzy with MoveIt 2**.

This is an extension of your previous tutorials:
- MoveIt Setup Assistant
- MoveIt RViz interaction

---

## 🎯 Learning Objectives

By the end of this tutorial, you will be able to:

- Use MoveIt 2 Python API (`moveit_py`)
- Move a robot arm to a goal pose
- Execute motion planning
- Create simple waypoint-based motion

---

## ⚙️ Prerequisites

Before starting, ensure you have:

- ROS 2 Jazzy installed
- MoveIt 2 installed
- A working MoveIt config package:
  ```bash
  ros2 launch my_robot_moveit_config demo.launch.py
  ```
- A planning group named `arm`

---

# 🧠 How MoveIt Planning Works

MoveIt follows this pipeline:

1. **Inverse Kinematics (IK)**  
   Converts goal pose → joint angles  

2. **Collision Checking**  
   Ensures robot does not collide  

3. **Motion Planning**  
   Generates safe trajectory  

4. **Execution**  
   Sends commands to robot  

---

# 🧾 Script 1: Move to a Pose Goal

---

## 📌 Code

```python
#!/usr/bin/env python3

import rclpy
import time
from geometry_msgs.msg import PoseStamped
from rclpy.logging import get_logger
from moveit.planning import MoveItPy


def plan_and_execute(robot, planning_component, logger):
    logger.info("Planning...")
    plan = planning_component.plan()

    if not plan:
        logger.error("Planning failed")
        return

    logger.info("Executing...")
    robot.execute(plan.trajectory, controllers=[])
    time.sleep(1)


def main():
    rclpy.init()
    logger = get_logger("moveit_ros2")

    robot = MoveItPy(node_name="moveit_py")
    planning_component = robot.get_planning_component("arm")

    planning_component.set_start_state_to_current_state()

    pose_goal = PoseStamped()
    pose_goal.header.frame_id = "base_link"

    pose_goal.pose.orientation.w = 1.0
    pose_goal.pose.position.x = 0.3
    pose_goal.pose.position.y = 0.1
    pose_goal.pose.position.z = 0.25

    planning_component.set_goal_state(
        pose_stamped_msg=pose_goal,
        pose_link="link_ee"
    )

    plan_and_execute(robot, planning_component, logger)

    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

---

## 🔍 Code Explanation

### 1. Initialize ROS 2

```python
rclpy.init()
```

- Starts ROS 2 communication  
- Required before creating nodes  

---

### 2. Create MoveIt Interface

```python
robot = MoveItPy(node_name="moveit_py")
```

- Main interface to MoveIt  
- Handles planning and execution  

---

### 3. Select Planning Group

```python
planning_component = robot.get_planning_component("arm")
```

- Uses planning group defined earlier  
- Controls robot joints  

---

### 4. Set Start State

```python
planning_component.set_start_state_to_current_state()
```

- Uses robot's current position  

---

### 5. Define Goal Pose

```python
pose_goal.pose.position.x = 0.3
```

- Defines target location in 3D  
- Units: metres  

---

### 6. Set Goal

```python
planning_component.set_goal_state(...)
```

- Assigns goal to end-effector  

---

### 7. Plan and Execute

```python
planning_component.plan()
robot.execute()
```

- Computes trajectory  
- Moves robot  

---

# 🧾 Script 2: Waypoint Motion

---

## 📌 Code

```python
#!/usr/bin/env python3

import rclpy
import time
from geometry_msgs.msg import PoseStamped
from rclpy.logging import get_logger
from moveit.planning import MoveItPy


waypoints = [
    (0.3, 0.1, 0.25),
    (0.3, 0.1, 0.1),
    (0.15, 0.1, 0.25),
    (0.15, 0.1, 0.1),
]


def main():
    rclpy.init()
    logger = get_logger("waypoints")

    robot = MoveItPy(node_name="moveit_py")
    planning_component = robot.get_planning_component("arm")

    for point in waypoints:

        planning_component.set_start_state_to_current_state()

        pose = PoseStamped()
        pose.header.frame_id = "base_link"
        pose.pose.orientation.w = 1.0
        pose.pose.position.x = point[0]
        pose.pose.position.y = point[1]
        pose.pose.position.z = point[2]

        planning_component.set_goal_state(
            pose_stamped_msg=pose,
            pose_link="link_ee"
        )

        plan = planning_component.plan()

        if plan:
            robot.execute(plan.trajectory, controllers=[])
            time.sleep(1)

    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

---

## 🔍 Explanation

- Moves robot through multiple positions  
- Each point is planned separately  
- Useful for:
  - drawing shapes  
  - testing robot workspace  

---

# ▶️ How to Run

### Terminal 1:

```bash
ros2 launch my_robot_moveit_config demo.launch.py
```

---

### Terminal 2:

```bash
source ~/ros2_ws/install/setup.bash
python3 move_robot_arm_ros2.py
```

---

# 🎯 Expected Output

- Robot appears in RViz2  
- Robot moves to target pose  
- Waypoints create path motion  

---

# 🚨 Common Errors

| Error | Cause |
|------|------|
| Planning failed | Target unreachable |
| Robot not moving | Controller issue |
| Script not running | Forgot source |

---

# ✅ Summary

You learned:

- MoveIt 2 Python API  
- Pose-based planning  
- Waypoint motion  
- ROS 2 execution workflow  

---

