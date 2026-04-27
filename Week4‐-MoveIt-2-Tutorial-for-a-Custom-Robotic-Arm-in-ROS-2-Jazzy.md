# MoveIt 2 Tutorial for a Custom Robotic Arm in ROS 2 Jazzy

This tutorial shows how to use **your URDF robotic arm** with **MoveIt 2** in **ROS 2 Jazzy**.

The robot used in this tutorial is a 3-DOF serial-link arm with:
- `joint_1`
- `joint_2`
- `joint_3`
- fixed end-effector link `link_ee`

---

## 1. What you will do

By the end of this tutorial, you will be able to:

1. Create a ROS 2 description package for your robot.
2. Add your URDF file to the package.
3. Visualize the robot in ROS 2.
4. Generate a MoveIt configuration package using **MoveIt Setup Assistant**.
5. Launch the robot in RViz with MoveIt and test motion planning.

---

## 2. Robot URDF used in this tutorial

Save the following file as:

```bash
~/ros2_ws/src/serial_link_robot_description/urdf/serial_link_robot.urdf
```

```xml
<robot name="serial_link_robot">
  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <origin xyz="0 0 0.1" rpy="0 0 0"/>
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
    <origin xyz="0 0 0.2" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 1 -->
  <link name="link_1">
    <visual>
      <origin xyz="0 0 0.2" rpy="0 0 0"/>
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
    <origin xyz="0 0 0.4" rpy="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 2 -->
  <link name="link_2">
    <visual>
      <origin xyz="0 0 0.25" rpy="0 0 0"/>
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
    <origin xyz="0 0 0.5" rpy="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 3 -->
  <link name="link_3">
    <visual>
      <origin xyz="0 0.3 0" rpy="0 0 0"/>
      <geometry>
        <box size="0.05 0.6 0.05"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 0.5"/>
      </material>
    </visual>
  </link>

  <!-- End Effector Joint -->
  <joint name="joint_ee" type="revolute">
    <parent link="link_3"/>
    <child link="link_ee"/>
    <origin xyz="0 0.6 0" rpy="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- End Effector Link -->
  <link name="link_ee"/>
</robot>
```

---

## 3. Install MoveIt 2 and required ROS 2 packages

Open a terminal and run:

```bash
sudo apt update
sudo apt install ros-jazzy-ros2-control
sudo apt install ros-jazzy-ros2-controllers
sudo apt install ros-jazzy-moveit
sudo apt install ros-jazzy-moveit-setup-assistant
sudo apt install ros-jazzy-joint-state-publisher-gui
sudo apt install ros-jazzy-robot-state-publisher
sudo apt install ros-jazzy-xacro
sudo apt install ros-jazzy-moveit-planners-stomp
sudo apt install ros-jazzy-pilz-industrial-motion-planner

```

### Why these packages are needed

- `ros-jazzy-moveit` installs MoveIt 2.
- `ros-jazzy-moveit-setup-assistant` installs the graphical configuration tool.
- `joint_state_publisher_gui` gives you sliders to move joints when testing the URDF.
- `robot_state_publisher` publishes the TF tree of the robot.
- `xacro` is commonly used in robot description workflows, even if this example starts with a plain URDF.

---

## 4. Create a robot description package

Go to your ROS 2 workspace source folder:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
```

Create the package:

```bash
ros2 pkg create --build-type ament_python serial_link_robot_description
```

### Why create a description package?

A robot description package is used to store the robot model and supporting files in a clean ROS 2 structure. Later, MoveIt will need a stable path to your URDF file, and keeping the URDF inside a package makes that much easier.

---

## 5. Create the package folders

Move into the package:

```bash
cd ~/ros2_ws/src/serial_link_robot_description
```

Create folders:

```bash
mkdir urdf launch rviz
```

Your package should now look like this:

```text
serial_link_robot_description/
├── launch/
├── resource/
├── rviz/
├── serial_link_robot_description/
├── test/
├── urdf/
├── package.xml
├── setup.cfg
└── setup.py
```

---

## 6. Add the URDF file

Create the URDF file:

```bash
gedit ~/ros2_ws/src/serial_link_robot_description/urdf/serial_link_robot.urdf
```

Paste the URDF from Section 2 and save it.

---

## 7. Update `setup.py`

Open:

```bash
gedit ~/ros2_ws/src/serial_link_robot_description/setup.py
```

Replace it with:

```python
from setuptools import find_packages, setup
from glob import glob
import os

package_name = 'serial_link_robot_description'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),
        (os.path.join('share', package_name, 'urdf'), glob('urdf/*')),
        (os.path.join('share', package_name, 'rviz'), glob('rviz/*')),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='your_name',
    maintainer_email='your_email@example.com',
    description='Description package for a serial link robot',
    license='Apache License 2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [],
    },
)
```

### Why is this step important?

This tells ROS 2 which non-Python files must be installed with the package. Without this, the URDF file may exist in your source folder but will not be copied into the `install/` directory after `colcon build`, and tools such as MoveIt may fail with a “file not found” error.

---

## 8. Create a launch file to test the URDF

Create this file:

```bash
gedit ~/ros2_ws/src/serial_link_robot_description/launch/display.launch.py
```

Paste the following code:

```python
from launch import LaunchDescription
from launch_ros.actions import Node
from ament_index_python.packages import get_package_share_directory
import os


def generate_launch_description():
    pkg_path = get_package_share_directory('serial_link_robot_description')
    urdf_file = os.path.join(pkg_path, 'urdf', 'serial_link_robot.urdf')

    with open(urdf_file, 'r') as infp:
        robot_description_content = infp.read()

    robot_description = {'robot_description': robot_description_content}

    return LaunchDescription([
        Node(
            package='joint_state_publisher_gui',
            executable='joint_state_publisher_gui',
            name='joint_state_publisher_gui'
        ),
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            name='robot_state_publisher',
            output='screen',
            parameters=[robot_description]
        ),
        Node(
            package='rviz2',
            executable='rviz2',
            name='rviz2',
            output='screen'
        )
    ])
```

### What this launch file does

- `joint_state_publisher_gui` creates sliders for each movable joint.
- `robot_state_publisher` computes the robot transforms from the joint values.
- `rviz2` visualizes the robot.

This step helps you check the URDF before introducing MoveIt.

---

## 9. Build the package

Go to the workspace root and build:

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

Source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

To avoid repeating this every time, you can add it to `~/.bashrc`:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 10. Test the robot model in RViz

Run:

```bash
ros2 launch serial_link_robot_description display.launch.py
```

### What you should see

- RViz opens.
- A joint state publisher window opens.
- You can move sliders for `joint_1`, `joint_2`, and `joint_3`.
- The robot should move in RViz.

### If the robot is not visible in RViz

In RViz:

1. Click **Add**.
2. Add **RobotModel**.
3. Make sure the fixed frame is set to `base_link`.

---

## 11. Important note before using MoveIt

Your current URDF contains **visual geometry**, but it does **not** define separate `<collision>` elements. MoveIt uses collision geometry for planning. For a simple tutorial, MoveIt may still load the robot, but for better motion planning you should add collision geometry to each link.

A simple way is to duplicate each `<visual>` block as a `<collision>` block with the same origin and geometry.

First, open the URDF file and add collisions
```bash
gedit ~/ros2_ws/src/serial_link_robot_description/urdf/serial_link_robot.urdf
```



```xml
<?xml version="1.0"?>
<robot name="serial_link_robot">
  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <origin xyz="0 0 0.1" rpy="0 0 0"/>
      <geometry>
        <box size="0.4 0.4 0.2"/>
      </geometry>
      <material name="gray">
        <color rgba="0.5 0.5 0.5 0.5"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.1" rpy="0 0 0"/>
      <geometry>
        <box size="0.4 0.4 0.2"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 1 -->
  <joint name="joint_1" type="revolute">
    <parent link="base_link"/>
    <child link="link_1"/>
    <origin xyz="0 0 0.2" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 1 -->
  <link name="link_1">
    <visual>
      <origin xyz="0 0 0.2" rpy="0 0 0"/>
      <geometry>
        <box size="0.05 0.05 0.4"/>
      </geometry>
      <material name="yellow">
        <color rgba="1.0 1.0 0 0.5"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.2" rpy="0 0 0"/>
      <geometry>
        <box size="0.05 0.05 0.4"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 2 -->
  <joint name="joint_2" type="revolute">
    <parent link="link_1"/>
    <child link="link_2"/>
    <origin xyz="0 0 0.4" rpy="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 2 -->
  <link name="link_2">
    <visual>
      <origin xyz="0 0 0.25" rpy="0 0 0"/>
      <geometry>
        <box size="0.05 0.05 0.5"/>
      </geometry>
      <material name="red">
        <color rgba="1 0 0 0.5"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0 0.25" rpy="0 0 0"/>
      <geometry>
        <box size="0.05 0.05 0.5"/>
      </geometry>
    </collision>
  </link>

  <!-- Joint 3 -->
  <joint name="joint_3" type="revolute">
    <parent link="link_2"/>
    <child link="link_3"/>
    <origin xyz="0 0 0.5" rpy="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- Link 3 -->
  <link name="link_3">
    <visual>
      <origin xyz="0 0.3 0" rpy="0 0 0"/>
      <geometry>
        <box size="0.05 0.6 0.05"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 0.5"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0 0.3 0" rpy="0 0 0"/>
      <geometry>
        <box size="0.05 0.6 0.05"/>
      </geometry>
    </collision>
  </link>

  <!-- End Effector Joint -->
  <joint name="joint_ee" type="revolute">
    <parent link="link_3"/>
    <child link="link_ee"/>
    <origin xyz="0 0.6 0" rpy="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit effort="100.0" velocity="0.5" lower="-3.14" upper="3.14"/>
  </joint>

  <!-- End Effector Link -->
  <link name="link_ee"/>
</robot>
```

You should do this for `base_link`, `link_1`, `link_2`, and `link_3`.

---

## 12. Start MoveIt Setup Assistant
First, launch the MoveIt Setup Assistant. The QT_QPA_PLATFORM=xcb line is recommended to avoid RViz window rendering errors on some systems.
Run:

```bash
export QT_QPA_PLATFORM=xcb
ros2 launch moveit_setup_assistant setup_assistant.launch.py
```

You will see two options:

- **Create New MoveIt Configuration Package**
- **Edit Existing MoveIt Configuration Package**

Choose:

**Create New MoveIt Configuration Package**

---

## 13. Load your URDF into MoveIt Setup Assistant

Click **Browse** and select:

```bash
~/ros2_ws/src/serial_link_robot_description/urdf/serial_link_robot.urdf
```

Then click **Load Files**.

### What happens here?

MoveIt reads your URDF and builds an internal model of the robot. If there are syntax errors, missing links, or invalid joints, they usually appear at this stage.

---

## 14. Configure the robot in MoveIt Setup Assistant

Below is the recommended configuration for your arm.

---

### Step 1: Self-Collisions

Open **Self-Collisions** and click:

**Generate Collision Matrix**

### Why this step matters

MoveIt checks for collisions during motion planning. Some link pairs are always safe or are adjacent and do not need repeated checking. This tool samples robot states and disables unnecessary collision checks to speed up planning.

---

### Step 2: Virtual Joints

Open **Virtual Joints**.

Add a virtual joint with:

- **Name:** `virtual_joint`
- **Child Link:** `base_link`
- **Parent Frame Name:** `world`
- **Joint Type:** `fixed`

### Why this step matters

The virtual joint tells MoveIt how the robot is attached to the world frame. Since your robot arm is fixed to a base, a fixed virtual joint is the correct choice.

---

### Step 3: Planning Groups

Open **Planning Groups** and click **Add Group**.

Use:

- **Group Name:** `arm`

- **Group Type:** `Kinematic Chain`
- **Kinematic Solver:** `kdl_kinematic_plugin/KDLKinematicsPlugin`
- **Keep other values default

Then click on the 'Add Joints' button and add all the joints (Press the Shift button and select all). and save 

Save the group.

### Why this step matters

A planning group defines which joints MoveIt should move together. In your case, the manipulator is one arm, so all revolute joints from `base_link` to `link_ee` belong to one group.

---

### Step 4: Robot Poses

Open **Robot Poses**.

Add a pose:

- **Pose Name:** `home`

Set all joints to zero:

- `joint_1 = 0`
- `joint_2 = 0`
- `joint_3 = 0`

Save the pose.

### Why this step matters

Named poses make it easy to return the robot to a known configuration. They are useful in RViz, demos, and future control scripts.

---

### Step 5: End Effectors

Open **End Effectors**.

We won't be adding an end effector at this stage



### Why this step matters

This tells MoveIt which link is the tool tip of the robot. Even if the arm does not yet have a real gripper, defining the end-effector link helps with planning and pose targets.

---

### Step 6: Passive Joints

Open **Passive Joints**.

You do not need to add anything here.

### Why?

Passive joints are joints that exist mechanically but are not actively controlled by actuators. Your movable joints are all actuated revolute joints, and `joint_ee` is fixed.

---
### Step 7: ROS2_control URDF Modifications

In this step, you define how your robot joints will be controlled using the ROS 2 Control framework.

Select **`position`** for both:
- Command interfaces (how commands are sent to joints)
- State interfaces (how joint feedback is received)

👉 This configures the robot to use **position control**, where desired joint angles are sent to the controller.

Click on **'Add interfaces'** to apply the configuration.


---

### Step 8: Setup ROS2 Controllers

This step creates the controllers required for moving your robot.

Click on:

**'Auto add JointTrajectoryController For Each group'**

👉 This will automatically create a **JointTrajectoryController** for each planning group (e.g., robotic arm).

This controller:
- Executes motion trajectories
- Allows smooth joint movements
- Is required for MoveIt motion execution


---

### Step 9: Setup Execution Controller

This step connects MoveIt with the ROS 2 controllers for trajectory execution.

Click on:

**'Auto add FollowJointTrajectory Controller For Each planning group'**

👉 This creates a **FollowJointTrajectory controller interface**, which:
- Receives motion plans from MoveIt
- Sends them to the JointTrajectoryController
- Enables real execution in simulation or hardware

⚠️ Without this step, MoveIt can plan trajectories but cannot execute them.


---

### Step 10: Author Information

Fill in your name and email if you want.

This step is optional.

---

## 11. Generate the MoveIt package

Click **Generate Package**.

Save it in your workspace source folder as:

```bash
mkdir ~/ros2_ws/src/serial_link_robot_moveit_config
```

### Why generate it inside `src`?

Because this package must also be built by `colcon`. If you save it outside the workspace source folder, ROS 2 will not build it automatically.

---



---
## 12. Modify Configuration Files 1

We need to make a few config modifications to make the moveIt work. Open the following file and

```bash
 gedit ~/ros2_ws/src/serial_link_robot_moveit_config/config/joint_limits.yaml
```

Change 'has_acceleration_limits: true' and  'max_acceleration: 1.0' for all joints.

---
## 13. Modify Configuration Files 2
Open the following file and
```bash
 gedit ~/ros2_ws/src/serial_link_robot_moveit_config/config/moveit_controllers.yaml
```


and modify 'the arm_controller' parameter as below by adding 'action_ns' and making 'default:true'

```bash
 arm_controller:
    type: FollowJointTrajectory
    action_ns: follow_joint_trajectory
    default: true
    joints:
      - joint_1
      - joint_2
      - joint_3
      - joint_ee
```

## 13. Build again

After generating the MoveIt package and file modification

```bash
cd ~/ros2_ws
colcon build --symlink-install
source ~/ros2_ws/install/setup.bash
```

## 14. Launch MoveIt

Run:

```bash
ros2 launch serial_link_robot_moveit_config demo.launch.py
```

### What this launch does

The generated `demo.launch.py` usually starts:

- `move_group`
- RViz configured for MoveIt
- robot description and semantic description
- joint state publisher / fake controllers for demo use

---

## 18. Test motion planning in RViz

In the MoveIt RViz window:

1. Select the **Planning** tab.
2. Choose the planning group `arm`.
3. Drag the interactive marker at the end effector.
4. Click **Plan**.
5. Click **Execute**.

### What should happen

MoveIt should compute a collision-aware trajectory for the arm and animate it in RViz.

---

## 19. Recommended improvement to your URDF

For better compatibility with MoveIt and future simulation work, improve the URDF by adding:

1. `<collision>` geometry for each physical link.
2. `<inertial>` properties if you later want Gazebo or physics simulation.
3. Optional transmission and ros2_control tags if you later want to connect MoveIt to real controllers.

---

## 20. Common problems and fixes

### Problem 1: URDF file not found after build

If MoveIt or a launch file says the URDF file cannot be found inside `install/.../share/.../urdf/`, usually:

- the URDF was not listed in `setup.py`
- the package was not rebuilt
- the workspace was not sourced again

Fix:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

### Problem 2: Robot does not move in RViz

Check that:

- `joint_state_publisher_gui` is running
- the correct fixed frame is selected
- the planning group is `arm`

---

### Problem 3: MoveIt loads but planning fails

Possible causes:

- missing collision geometry
- wrong planning group definition
- wrong tip link
- invalid joint limits

---

### Problem 4: VirtualBox / RViz is very slow

If you are using VirtualBox:

- enable **3D Acceleration**
- set **Graphics Controller** to **VMSVGA**
- increase **Video Memory**

Native Ubuntu usually gives much better RViz performance than VirtualBox.

---

## 21. Summary

You have now:

- created a robot description package
- added your URDF robotic arm
- tested it in RViz
- generated a MoveIt configuration package
- launched MoveIt in ROS 2 Jazzy
- planned motion for the custom robot arm

---

## 22. Next step ideas

After this tutorial, you can extend the project by:

- adding collision geometry to all links
- converting the URDF to Xacro
- adding `ros2_control`
- connecting the robot to real hardware
- writing a Python node to send pose goals or joint goals through MoveIt

---

## 23. Useful commands recap

```bash
# Build workspace
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash

# Test robot description
ros2 launch serial_link_robot_description display.launch.py

# Open MoveIt Setup Assistant
ros2 launch moveit_setup_assistant setup_assistant.launch.py

# Launch generated MoveIt demo
ros2 launch serial_link_robot_moveit_config demo.launch.py
```

---

## 24. Optional: Better URDF version for MoveIt

If you want, the next improvement is to update your URDF by adding `<collision>` tags to every physical link before generating the MoveIt package again. That will make planning more reliable.
