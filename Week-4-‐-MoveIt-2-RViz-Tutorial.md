# 🚀 MoveIt 2 RViz Tutorial (ROS 2)

*Extension of previous MoveIt 2 tutorial*

---

## 🎯 Introduction

MoveIt 2 integrates with **RViz2** to provide an interactive interface for motion planning.

In this tutorial, you will:
- Visualise your robot
- Set start and goal positions
- Perform motion planning
- Analyse robot trajectories

---

## ▶️ Step 1: Launch MoveIt 2 Demo

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_moveit_config demo.launch.py
```

### 🔍 Detailed Explanation

- `colcon build --symlink-install` builds your workspace and links files for easy updates  
- `source install/setup.bash` loads your workspace environment variables  
- `demo.launch.py` launches:
  - MoveIt 2 core nodes  
  - RViz2 visualisation  
  - Robot model and planning pipeline  

👉 If RViz2 opens successfully and shows your robot → setup is correct

---

## 🖥️ Step 2: Add Motion Planning Plugin (if missing)

If RViz2 opens with an empty screen:

1. Click **Add** in the Displays panel  
2. Search for **MotionPlanning**  
3. Click **OK**

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it_rviz/move_It_1.png)

### 🔍 Detailed Explanation

The MotionPlanning plugin is the **main interface for MoveIt inside RViz2**.

It allows you to:
- Send planning requests  
- Visualise trajectories  
- Interact with robot joints  

Without this plugin, you cannot use MoveIt in RViz.

---

## ⚙️ Step 3: Configure the Plugin

Set the following parameters:

- **Fixed Frame → base_link**
- **Robot Description → robot_description**
- **Planning Group → arm**

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it_rviz/move_It_2.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it_rviz/move_It_3.png)

### 🔍 Detailed Explanation

- **Fixed Frame**  
  Defines the reference coordinate frame for the robot  
  Usually set to `base_link`

- **Robot Description**  
  Links RViz to the robot model loaded from URDF  

- **Planning Group**  
  Specifies which joints MoveIt will control (e.g., arm)

👉 If planning group is incorrect → robot will not move

---

## 👀 Step 4: Understand Visualisations

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it_rviz/move_It_4.png)

You will see:

- Grey robot → current state  
- Green robot → start state  
- Orange robot → goal state  
- Line/trajectory → planned motion  

### 🔍 Detailed Explanation

These visual layers help you understand:

- Where the robot is now  
- Where it will move from  
- Where it will move to  
- How it will move  

👉 You can toggle visibility using checkboxes in the MotionPlanning panel

---

## 🖱️ Step 5: Interact with the Robot

Enable:
- **Query Start State**
- **Query Goal State**

Use the **Interact Tool** (top toolbar) to drag markers.

### 🔍 Detailed Explanation

- Interactive markers allow you to move the robot in 3D space  
- When you drag the end-effector:
  - MoveIt computes inverse kinematics  
  - Updates joint angles automatically  

👉 This is one of the most powerful features for teaching robotics

---

## ⚠️ Step 6: Collision Behaviour

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it_rviz/move_It_5.png)

### 🔍 Detailed Explanation

- When two links collide → they turn **red**  
- MoveIt continuously checks collisions  

👉 This ensures:
- Safe motion planning  
- Avoidance of self-collisions  

---

## 📏 Step 7: Workspace Limits

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it_rviz/move_It_6.png)

### 🔍 Detailed Explanation

- If the goal is outside reachable space:
  - IK fails  
  - Robot cannot move  

👉 This teaches:
- Robot reachability  
- Kinematic limitations  

---

## 🤖 Step 8: Perform Motion Planning

Steps:
1. Set Start State  
2. Set Goal State  
3. Click **Plan**

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it_rviz/move_It_7.png)

### 🔍 Detailed Explanation

MoveIt performs:

1. **Inverse Kinematics**  
   Converts goal pose → joint angles  

2. **Collision Checking**  
   Ensures safe path  

3. **Path Planning**  
   Generates trajectory  

👉 If successful:
- You will see robot motion preview  

---

## 🎞️ Step 9: Inspect Trajectory

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it_rviz/move_It_8.png)

Enable:
- Panels → MotionPlanning Slider  

### 🔍 Detailed Explanation

- Allows step-by-step analysis of motion  
- Helps identify:
  - jerky motion  
  - collisions  
  - inefficient paths  

👉 Very useful for debugging and teaching

---

## 💾 Step 10: Save Configuration

```bash
File → Save Config
```

### 🔍 Detailed Explanation

- Saves RViz layout and settings  
- Avoids repeating configuration steps  

---

## 🎯 Final Outcome

After completing this tutorial, you can:

- Visualise your robot in RViz2  
- Move robot using interactive markers  
- Perform motion planning  
- Detect collisions  
- Analyse trajectories  

---

## 🚨 Common Student Mistakes

- Forgetting to source workspace  
- Wrong planning group selected  
- Not enabling interactive markers  
- Ignoring collision warnings  
- Trying unreachable positions  

---

## ✅ Summary

This tutorial introduced:

- MoveIt RViz interface  
- Robot interaction  
- Motion planning workflow  
- Trajectory analysis  

👉 This forms the foundation for:
- Pick-and-place tasks  
- Autonomous manipulation  
- Industrial robotics applications  

