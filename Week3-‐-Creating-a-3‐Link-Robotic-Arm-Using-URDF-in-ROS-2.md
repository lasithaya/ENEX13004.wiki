# Creating a 3-Link Robotic Arm Using URDF in ROS 2

## Overview

In this tutorial, you will build a **3-link serial robotic manipulator** using **URDF** in **ROS 2** and display it in **RViz2**.  
You will also learn how the **TF tree** is formed and how to inspect the running nodes and topics using **rqt_graph**.

---

## Prerequisites

Before starting this tutorial, you should already have:

- A working ROS 2 installation (**Jazzy** recommended)
- A created and sourced workspace (`~/ros2_ws`)
- Basic understanding of ROS 2 packages and terminal usage
- `joint_state_publisher_gui`, `robot_state_publisher`, `rviz2`, and `rqt_graph` installed

---

## 1. Create the package

Open a terminal and run:

```bash
cd ~/ros2_ws/src
ros2 pkg create serial_link_robot --build-type ament_python
```

### Explanation
This command creates a new ROS 2 package named `serial_link_robot`.  
We use `ament_python` because this tutorial mainly contains:

- a URDF file
- a launch file
- optional RViz configuration files

---

## 2. Create the folders

Go to the package folder and create the required subfolders:

```bash
cd ~/ros2_ws/src/serial_link_robot
mkdir urdf launch rviz
```

### Explanation
These folders are used to organise the files in the package:

- `urdf/` stores the robot description file
- `launch/` stores the ROS 2 launch file
- `rviz/` can store saved RViz2 configuration files

---

## 3. Create the URDF file

Create the URDF file:

```bash
cd ~/ros2_ws/src/serial_link_robot/urdf
gedit serial_link_robot.urdf
```

You may also use **VS Code** if you prefer.

---

## 4. Step 1: Build the base and Link 1

Paste the following code into `serial_link_robot.urdf`:

```xml
<?xml version="1.0"?>
<robot name="serial_link_robot">

  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <origin xyz="0 0 0.1" rpy="0 0 0" />
      <geometry>
        <box size="0.4 0.4 0.2"/>
      </geometry>
      <material name="gray">
        <color rgba="0.5 0.5 0.5 0.5"/>
      </material>
    </visual>
  </link>

  <!-- Joint 1 -->
  <joint name="joint_1" type="revolute">
    <parent link="base_link"/>
    <child link="link_1"/>
    <origin xyz="0 0 0.2" rpy="0 0 0" />
    <axis xyz="0 0 1" />
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 1 -->
  <link name="link_1">
    <visual>
      <origin xyz="0 0 0.2" rpy="0 0 0" />
      <geometry>
        <box size="0.05 0.05 0.4"/>
      </geometry>
      <material name="yellow">
        <color rgba="1.0 1.0 0 0.5"/>
      </material>
    </visual>
  </link>

</robot>
```

### Explanation

#### `base_link`
This is the fixed base of the robot.

- `<link name="base_link">` defines the base body.
- `<box size="0.4 0.4 0.2"/>` creates a rectangular base.
- `<origin xyz="0 0 0.1"/>` lifts the box so it sits properly above the ground.

#### `joint_1`
This is the first revolute joint.

- `<parent link="base_link"/>` means the joint is attached to the base.
- `<child link="link_1"/>` means the joint connects to `link_1`.
- `<origin xyz="0 0 0.2"/>` places the joint on top of the base.
- `<axis xyz="0 0 1"/>` means it rotates about the **z-axis**.
- `<limit .../>` sets the joint motion range.

#### `link_1`
This is the first arm segment.

- It is a thin vertical box.
- `<origin xyz="0 0 0.2"/>` places the centre of the link halfway up the 0.4 m link.
- The yellow colour helps distinguish it in RViz2.

---

## 5. Create the launch file

Create the launch file:

```bash
cd ~/ros2_ws/src/serial_link_robot/launch
gedit serial_link_robot_rviz.launch.py
```

Paste the following code into the file:

```python
from launch import LaunchDescription
from launch_ros.actions import Node
import os

def generate_launch_description():
    urdf_file = os.path.expanduser(
        '~/ros2_ws/src/serial_link_robot/urdf/serial_link_robot.urdf'
    )

    with open(urdf_file, 'r') as infp:
        robot_description = infp.read()

    return LaunchDescription([
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            parameters=[{'robot_description': robot_description}]
        ),
        Node(
            package='joint_state_publisher_gui',
            executable='joint_state_publisher_gui'
        ),
        Node(
            package='rviz2',
            executable='rviz2'
        )
    ])
```

### Explanation
This launch file starts three ROS 2 nodes:

- **robot_state_publisher**  
  Reads the URDF and publishes the TF transforms of the robot.

- **joint_state_publisher_gui**  
  Provides sliders so you can manually move the joints.

- **rviz2**  
  Displays the robot model visually.

---

## 6. Configure `setup.py` 

Open the `setup.py` file:

```bash
cd ~/ros2_ws/src/serial_link_robot
gedit setup.py
```

Replace the contents with:

```python
from setuptools import find_packages, setup
import os
from glob import glob

package_name = 'serial_link_robot'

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
            glob('urdf/*.urdf')),

        (os.path.join('share', package_name, 'rviz'),
            glob('rviz/*')),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='your_name',
    maintainer_email='your_email@example.com',
    description='Serial link robot URDF',
    license='Apache License 2.0',
    entry_points={
        'console_scripts': [],
    },
)
```

---

## 🔍 Why this step is important

Without this step:

- ❌ `ros2 launch` cannot find your launch file  
- ❌ Files are not installed into the workspace  

With this step:

- ✔ Launch files are properly installed  
- ✔ URDF files are accessible  
- ✔ ROS 2 package works correctly  

## 7. Install the state publisher GUI package
```bash
sudo apt update
sudo apt install ros-jazzy-joint-state-publisher-gui
```

## 8. Build and source

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

### Explanation
- `colcon build` builds the package.
- `source install/setup.bash` makes the package available in the current terminal.

---

## 9. Run the robot

```bash
ros2 launch serial_link_robot serial_link_robot_rviz.launch.py
```

---

## 10. RViz2 setup

When RViz2 opens:

- Add **RobotModel**
- Set **Fixed Frame** to `base_link`
- In the Robot model set the description source to ** Topic**
- In Description Topic set  the topic to **/robot_description
- Now you can use the joint publisher GUI to move the robot

![RViz](https://github.com/lasithaya/ENEX13004/blob/main/source/_static/rviz1.png)

### Explanation
`RobotModel` uses the `robot_description` parameter and TF data to display the robot.  
The fixed frame should be `base_link` because it is the root link of this robot.

---

## 11. Step 2: Add Link 2

Now open the URDF file again and add the following code **before** the closing `</robot>` tag:

```xml
  <!-- Joint 2 -->
  <joint name="joint_2" type="revolute">
    <parent link="link_1"/>
    <child link="link_2"/>
    <origin xyz="0 0 0.4" rpy="0 0 0" />
    <axis xyz="1 0 0" />
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 2 -->
  <link name="link_2">
    <visual>
      <origin xyz="0 0 0.25" rpy="0 0 0" />
      <geometry>
        <box size="0.05 0.05 0.5"/>
      </geometry>
      <material name="red">
        <color rgba="1 0 0 0.5"/>
      </material>
    </visual>
  </link>
```

### Explanation

#### `joint_2`
This joint connects `link_1` to `link_2`.

- The parent is `link_1`.
- The child is `link_2`.
- `<origin xyz="0 0 0.4"/>` places the joint at the top of `link_1`.
- `<axis xyz="1 0 0"/>` means the joint rotates about the **x-axis**.

#### `link_2`
This is the second arm segment.

- It is 0.5 m long.
- `<origin xyz="0 0 0.25"/>` places the centre halfway along the link.
- The red colour helps identify the second link.

After saving the file, rebuild and run again:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
ros2 launch serial_link_robot serial_link_robot_rviz.launch.py
```

At this stage, your robot has:

- one base link
- two revolute joints
- two arm links

---

## 12. Step 3: Add Link 3

Now add the final joint and link before the closing `</robot>` tag:

```xml
  <!-- Joint 3 -->
  <joint name="joint_3" type="revolute">
    <parent link="link_2"/>
    <child link="link_3"/>
    <origin xyz="0 0 0.5" rpy="0 0 0" />
    <axis xyz="1 0 0" />
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 3 -->
  <link name="link_3">
    <visual>
      <origin xyz="0 0.3 0" rpy="0 0 0" />
      <geometry>
        <box size="0.05 0.6 0.05"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 0.5"/>
      </material>
    </visual>
  </link>
```

### Explanation

#### `joint_3`
This joint connects `link_2` to `link_3`.

- The parent is `link_2`.
- The child is `link_3`.
- `<origin xyz="0 0 0.5"/>` places the joint at the end of `link_2`.
- It rotates about the **x-axis**.

#### `link_3`
This is the final arm segment.

- It is horizontal along the **y-direction**.
- `<box size="0.05 0.6 0.05"/>` makes it a long thin link.
- `<origin xyz="0 0.3 0"/>` shifts the link so it extends away from the joint.
- The blue colour makes it easy to identify.

Build and run again:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
ros2 launch serial_link_robot serial_link_robot_rviz.launch.py
```

Now you should have a full **3-link serial manipulator**.

![Joint States](https://github.com/lasithaya/ENEX13004/blob/main/source/_static/joint_states.png)

---

## 12. Complete URDF file

Your final URDF file should look like this:

```xml
<?xml version="1.0"?>
<robot name="serial_link_robot">

  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <origin xyz="0 0 0.1" rpy="0 0 0" />
      <geometry>
        <box size="0.4 0.4 0.2"/>
      </geometry>
      <material name="gray">
        <color rgba="0.5 0.5 0.5 0.5"/>
      </material>
    </visual>
  </link>

  <!-- Joint 1 -->
  <joint name="joint_1" type="revolute">
    <parent link="base_link"/>
    <child link="link_1"/>
    <origin xyz="0 0 0.2" rpy="0 0 0" />
    <axis xyz="0 0 1" />
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 1 -->
  <link name="link_1">
    <visual>
      <origin xyz="0 0 0.2" rpy="0 0 0" />
      <geometry>
        <box size="0.05 0.05 0.4"/>
      </geometry>
      <material name="yellow">
        <color rgba="1.0 1.0 0 0.5"/>
      </material>
    </visual>
  </link>

  <!-- Joint 2 -->
  <joint name="joint_2" type="revolute">
    <parent link="link_1"/>
    <child link="link_2"/>
    <origin xyz="0 0 0.4" rpy="0 0 0" />
    <axis xyz="1 0 0" />
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 2 -->
  <link name="link_2">
    <visual>
      <origin xyz="0 0 0.25" rpy="0 0 0" />
      <geometry>
        <box size="0.05 0.05 0.5"/>
      </geometry>
      <material name="red">
        <color rgba="1 0 0 0.5"/>
      </material>
    </visual>
  </link>

  <!-- Joint 3 -->
  <joint name="joint_3" type="revolute">
    <parent link="link_2"/>
    <child link="link_3"/>
    <origin xyz="0 0 0.5" rpy="0 0 0" />
    <axis xyz="1 0 0" />
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 3 -->
  <link name="link_3">
    <visual>
      <origin xyz="0 0.3 0" rpy="0 0 0" />
      <geometry>
        <box size="0.05 0.6 0.05"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 0.5"/>
      </material>
    </visual>
  </link>

</robot>
```

---

## 12. TF tree diagram

The robot creates a TF tree like this:

```text
base_link
 └── joint_1
      └── link_1
           └── joint_2
                └── link_2
                     └── joint_3
                          └── link_3
```

### Explanation
A **TF tree** shows how each link is connected to the next one.

- `base_link` is the root frame.
- `joint_1` connects the base to `link_1`
- `joint_2` connects `link_1` to `link_2`
- `joint_3` connects `link_2` to `link_3`

When the joint sliders move, the transforms between these frames are updated in real time.

### Optional Mermaid diagram for GitHub Wiki

```mermaid
graph TD
    base_link --> link_1
    link_1 --> link_2
    link_2 --> link_3
```

---

## 13. View the TF tree in ROS 2

You can inspect the transforms using:

```bash
ros2 run tf2_tools view_frames
```

This generates a TF frames diagram as a PDF in the current directory.

You can also inspect the transforms in RViz2 by adding **TF** from the **Add** panel.

---

## 14. View the ROS graph with rqt_graph

Open another terminal, source the workspace, and run:

```bash
source ~/ros2_ws/install/setup.bash
rqt_graph
```

### What you should see
You should see nodes similar to:

- `/robot_state_publisher`
- `/joint_state_publisher_gui`
- `/rviz2`

You should also see topic connections such as:

- `/joint_states`
- `/robot_description`
- `/tf`
- `/tf_static`

### Simple rqt_graph style diagram

```text
/joint_state_publisher_gui  --->  /joint_states  --->  /robot_state_publisher  --->  /tf
                                                              |
                                                              └--------------->  /tf_static

/rviz2  subscribes to  /tf, /tf_static, and robot description data
```

### Explanation
- `joint_state_publisher_gui` publishes the current joint angles on `/joint_states`.
- `robot_state_publisher` reads the URDF and joint states, then publishes the robot transforms on `/tf` and `/tf_static`.
- `rviz2` subscribes to those transforms and displays the robot.

---

## 15. ROS 1 to ROS 2 changes used in this tutorial

| ROS 1 | ROS 2 |
|---|---|
| `catkin_create_pkg` | `ros2 pkg create` |
| `catkin_make` | `colcon build` |
| `roslaunch` | `ros2 launch` |
| XML launch file | Python launch file |
| `rviz` | `rviz2` |

---

## 16. Folder structure

Your package should look like this:

```text
serial_link_robot/
├── launch/
│   └── serial_link_robot_rviz.launch.py
├── rviz/
├── urdf/
│   └── serial_link_robot.urdf
├── package.xml
├── resource/
├── setup.cfg
├── setup.py
└── serial_link_robot/
    └── __init__.py
```

---

## 17. Summary

In this tutorial, you:

- created a ROS 2 package for a serial manipulator
- built the URDF model step by step from `link_1` to `link_3`
- visualised the robot in RViz2
- used `joint_state_publisher_gui` to move the joints
- learned the TF tree structure of the robot
- viewed the ROS graph using `rqt_graph`

