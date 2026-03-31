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

Before starting the tutorial, install the required MoveIt 2 packages and graphics support tools. The `mesa-utils` package is important because RViz2 and the MoveIt Setup Assistant need OpenGL rendering. In many VirtualBox or Ubuntu graphics setups, installing this package helps prevent rendering errors.

```bash
sudo apt update
sudo apt install mesa-utils
sudo apt install ros-jazzy-moveit
sudo apt install ros-jazzy-moveit-setup-assistant
sudo apt install ros-jazzy-joint-state-publisher-gui
```

### ✅ Optional but Recommended

To avoid RViz display issues on some Ubuntu 24.04 or VirtualBox systems, add this line before launching MoveIt Setup Assistant:

```bash
export QT_QPA_PLATFORM=xcb
```

---

## 📁 4. Prepare Your Robot Model

Before using MoveIt 2, your robot must be organised inside a proper ROS 2 package. This package will store the robot description files such as the URDF, mesh files, and any launch or configuration files needed later.

### 🔧 Step 1: Create a Description Package

Create a new ROS 2 package to hold your robot model files.

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python my_robot_description
```

**Explanation:**
- Creates a ROS 2 package named `my_robot_description`
- This package will store the URDF, meshes, and related files
- Keeping the robot model in its own package makes it easier to manage and reuse

---

### 📂 Step 2: Create Folder Structure

Now create the common folders used to organise the robot model.

```bash
cd my_robot_description
mkdir urdf meshes launch
```

**Explanation:**
- `urdf/` stores the robot URDF or Xacro files
- `meshes/` stores CAD or STL/DAE mesh files
- `launch/` stores launch files used to display or test the robot later

---

### 📌 Recommended Structure

Your package should look like this:

```text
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

Copy your URDF file into the `urdf` folder.

```bash
cp ~/Downloads/robot.urdf ~/ros2_ws/src/my_robot_description/urdf/
```

**Explanation:**
- The URDF file describes the links, joints, and geometry of your robot
- MoveIt uses this model to understand the robot structure
- It is also used for collision checking, joint limits, and motion planning

---

### Step 4 : Define folders in setup.py


```bash
from setuptools import find_packages, setup
from glob import glob
import os

package_name = 'my_robot_description'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'),
            glob('launch/*.launch.py')),
        (os.path.join('share', package_name, 'urdf'),
            glob('urdf/*')),
        (os.path.join('share', package_name, 'meshes'),
            glob('meshes/*')),
        (os.path.join('share', package_name, 'rviz'),
            glob('rviz/*')),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='your_name',
    maintainer_email='your_email@example.com',
    description='My robot description package',
    license='Apache-2.0',
)
```

### 🔨 Step 5: Build Workspace

Build the workspace so ROS 2 can detect the new package.

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

**Explanation:**
- `colcon build` compiles and installs the package into the workspace
- `source install/setup.bash` refreshes the terminal environment so ROS 2 can find the new package

---

### ✅ Step 5: Verify Package

Check that ROS 2 can see the package.

```bash
ros2 pkg list | grep my_robot_description
```

**Explanation:**
- This confirms that the package was built correctly
- If the package name appears, ROS 2 is able to detect it

---
### ✅ Step 6: Create a  Package for moveit
```bash
 cd ~/ros2_ws/src
 ros2 pkg create --build-type ament_python my_robot_moveit_config
```



## 🛠️ MoveIt Setup Assistant

The MoveIt Setup Assistant is a GUI tool that helps generate the configuration package needed for planning and visualisation. In the following steps, you will load the URDF model, define planning groups, configure end effectors, and generate all required MoveIt files.

---

### Step 1: Start MoveIt Setup Assistant

First, launch the MoveIt Setup Assistant. The `QT_QPA_PLATFORM=xcb` line is recommended to avoid RViz window rendering errors on some systems.

```bash
export QT_QPA_PLATFORM=xcb
ros2 launch moveit_setup_assistant setup_assistant.launch.py
```

**Explanation:**
- This command opens the MoveIt Setup Assistant GUI
- From this GUI, you can load a robot model and generate the configuration package
- If the GUI crashes with an RViz rendering error, make sure `mesa-utils` is installed

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_1.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_2.png)

---

### Step 2: Self-Collision Matrix

After loading the robot, generate the self-collision matrix.

**Explanation:**
- The self-collision matrix tells MoveIt which link pairs should be checked for collision
- It automatically disables unnecessary collision checks for links that can never collide
- This improves motion planning speed and avoids wasted computation

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_3.png)

---

### Step 3: Virtual Joint

Create a virtual joint to connect the robot base to the world frame.

**Explanation:**
- A virtual joint defines how the robot is attached to the environment
- For a fixed robotic arm mounted on a table or base, this is usually a **fixed joint**
- This gives MoveIt a reference between the robot base and the `world` frame

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_4.png)

---

### Step 4: Planning Groups

Create planning groups for the main arm joints.

**Explanation:**
- A planning group is a set of joints that MoveIt will plan for together
- For example, all arm joints can be grouped into one planning group such as `arm`
- This is one of the most important steps because MoveIt needs to know which joints belong to the manipulator

When creating the planning group:
- Choose **Add Group**
- Select **Chain** if the arm is a serial manipulator
- Set the base link and tip link
- Save the group after confirming the joint chain

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_5.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_6.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_7.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_8.png)

---

### Step 5: Gripper

If your robot has a gripper, create a separate planning group for it.

**Explanation:**
- The gripper is usually controlled independently from the arm
- Defining it as its own planning group allows MoveIt to open and close the gripper separately
- If your robot does not have a gripper, you can skip this step

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_9.png)

---

### Step 6: Robot Poses

Add useful predefined robot poses such as `home` or `open`.

**Explanation:**
- Robot poses are named joint configurations
- They make it easier to move the robot to common positions
- For example, a `home` pose can return the arm to a safe default configuration

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_10.png)

---

### Step 7: End Effectors

Define the end effector for the robot.

**Explanation:**
- The end effector is the tool attached at the tip of the robot, such as a gripper
- MoveIt uses this information when planning tasks involving grasping or tool motion
- You will usually connect the end effector to the arm planning group

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_11.png)

---

### Step 8: Controllers

Configure the controllers for the robot.

**Explanation:**
- Controllers define how MoveIt sends commands to the robot joints
- In simulation or demo mode, these controllers are often simple fake controllers
- For a real robot, these would later be connected to ROS 2 control or hardware interfaces

Make sure the arm group and gripper group are assigned correctly to the appropriate controllers.

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_13.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_15.png)
![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_16.png)

---

### Step 9: Generate Files

Finally, generate the MoveIt configuration package.

**Explanation:**
- This step creates a new package, usually named something like `my_robot_moveit_config`
- The generated package contains launch files, controller settings, kinematics settings, and other MoveIt configuration files
- This package is what you will use later to run MoveIt with your robot

![](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/move_it/move_it_17.png)

---

## 🔨 Build & Run

After generating the MoveIt configuration package, build the workspace again and launch the demo.

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_moveit_config demo.launch.py
```

**Explanation:**
- Rebuilding is necessary because a new package was generated by the Setup Assistant
- `demo.launch.py` starts RViz2, the MoveIt planning scene, and demo controllers
- This lets you test motion planning for your custom robot

---

## 🎯 Outcome

After completing this tutorial, you should be able to:
- Load your custom robot into MoveIt 2
- Plan motion for the arm
- Visualise the robot and trajectories in RViz2
- Use predefined poses and planning groups
- Prepare the robot for future simulation or real hardware control
