# 🚀 MoveIt 2 (ROS 2) Tutorial – Custom Robotic Arm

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

## 📁 4. Prepare Your Robot Model

Before using MoveIt 2, your robot must be organised inside a proper ROS 2 package.

### 🔧 Step 1: Create a Description Package

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python my_robot_description
```

**Explanation:**
- Creates a ROS 2 package for your robot model
- Stores URDF, meshes, and configs

---

### 📂 Step 2: Create Folder Structure

```bash
cd my_robot_description
mkdir urdf meshes launch
```

---

### 📌 Recommended Structure

```
my_robot_description/
 ├── urdf/
 │   └── robot.urdf
 ├── meshes/
 ├── launch/
 ├── package.xml
 ├── setup.py
```

---

### 📥 Step 3: Add Your URDF File

```bash
cp ~/Downloads/robot.urdf ~/ros2_ws/src/my_robot_description/urdf/
```

**Explanation:**
- MoveIt uses this model for planning and collision checking

---

### 🔨 Step 4: Build Workspace

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

---

### ✅ Step 5: Verify Package

```bash
ros2 pkg list | grep my_robot_description
```

---

## MoveIt Setup Assistant

### Step 1: Start

```bash
export QT_QPA_PLATFORM=xcb
ros2 launch moveit_setup_assistant setup_assistant.launch.py
```

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_1.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_2.png)

---

### Step 2: Self-Collision Matrix

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_3.png)

---

### Step 3: Virtual Joint

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_4.png)

---

### Step 4: Planning Groups

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_5.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_6.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_7.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_8.png)

---

### Step 5: Gripper

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_9.png)

---

### Step 6: Robot Poses

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_10.png)

---

### Step 7: End Effectors

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_11.png)

---

### Step 8: Controllers

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_13.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_15.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_16.png)

---

### Step 9: Generate Files

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_17.png)

---

## 🔨 Build & Run

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_moveit_config demo.launch.py
```

---

## 🎯 Outcome

- Plan motion  
- Visualise in RViz2  
- Execute trajectories  

