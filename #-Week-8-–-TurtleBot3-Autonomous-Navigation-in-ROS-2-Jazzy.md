# Week 8 – TurtleBot3 Autonomous Navigation in ROS 2 Jazzy


---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Understand the basic navigation pipeline in ROS 2
- Use TurtleBot3 Gazebo simulation
- Build a map using SLAM
- Save a map using ROS 2 tools
- Launch Navigation2 with a saved map
- Set the robot initial pose in RViz2
- Send a 2D navigation goal to TurtleBot3

---

# 1. Software Installation

Before starting this tutorial, make sure ROS 2 Jazzy is installed on Ubuntu 24.04.

Install the required TurtleBot3, SLAM, Gazebo, and Navigation2 packages:

```bash
sudo apt update
sudo apt install ros-jazzy-turtlebot3
sudo apt install ros-jazzy-turtlebot3-gazebo
sudo apt install ros-jazzy-turtlebot3-cartographer
sudo apt install ros-jazzy-turtlebot3-navigation2
sudo apt install ros-jazzy-navigation2
sudo apt install ros-jazzy-nav2-bringup
sudo apt install ros-jazzy-slam-toolbox
```

Install useful build tools if needed:

```bash
sudo apt install python3-colcon-common-extensions
```

---

# 2. Set TurtleBot3 Model

Before running TurtleBot3 simulation commands, set the TurtleBot3 model.

For this tutorial, we will use the Burger model:

```bash
export TURTLEBOT3_MODEL=burger
```

To make this permanent, add it to `.bashrc`:

```bash
echo 'export TURTLEBOT3_MODEL=burger' >> ~/.bashrc
source ~/.bashrc
```

If your tutorial or simulation world uses the Waffle model, use:

```bash
export TURTLEBOT3_MODEL=waffle
```

---

# 3. Map Building

Before autonomous navigation, the robot needs a map of the environment.

In ROS 2, this is usually done using SLAM. SLAM stands for:

```text
Simultaneous Localisation and Mapping
```

SLAM allows the robot to build a map while estimating its own position in that map.

---

## 3.1 Launch the TurtleBot3 Simulation World

Open a new terminal and run:

```bash
source /opt/ros/jazzy/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

This launches TurtleBot3 in a Gazebo simulation world.

![TurtleBot3 Gazebo world](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/week_8/1.png)

---

## 3.2 Run the SLAM Node to Generate the Map

Open a second terminal and run:

```bash
source /opt/ros/jazzy/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True
```

This opens RViz2 and starts the SLAM process.

As the robot moves, a map of the environment will be created.

![TurtleBot3 SLAM in RViz](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/week_8/2.png)

---

## 3.3 Run the Teleoperation Node

Open a third terminal and run:

```bash
source /opt/ros/jazzy/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 run turtlebot3_teleop teleop_keyboard
```

Use the keyboard to move the robot around the Gazebo world.

Move slowly and allow the robot to scan the full environment.

You should see the map gradually being built in RViz2.

![Teleoperation while mapping](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/week_8/3.png)

---

## 3.4 Save the Map

Once the map is complete, save it to your home folder.

Open a new terminal and run:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run nav2_map_server map_saver_cli -f ~/map
```

This will create two files in your home folder:

```bash
~/map.pgm
~/map.yaml
```

The `.pgm` file stores the map image.

The `.yaml` file stores the map metadata, including resolution and origin.

![Saved map files](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/week_8/4.png)

---

# 4. Navigation Simulation

Now you will use the saved map to navigate autonomously.

Close all terminals from the previous mapping activity before starting the navigation simulation.

---

## 4.1 Launch the TurtleBot3 Simulation World

Open a new terminal and run:

```bash
source /opt/ros/jazzy/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

This launches the same Gazebo world again.

---

## 4.2 Run the Navigation2 Node

Open a second terminal and run:

```bash
source /opt/ros/jazzy/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True map:=$HOME/map.yaml
```

This launches the ROS 2 Navigation2 stack using the saved map.

RViz2 should open and display:

- The saved map
- The robot model
- Laser scan data
- Global and local costmaps
- Navigation tools

![Navigation2 in RViz2](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/week_8/5.png)

---

# 5. Set the Initial Pose

When Navigation2 starts, the robot may not know its exact position on the map.

This is because localisation needs an initial pose estimate.

In RViz2, you may see that the laser scan does not align correctly with the map.

You may also see a cloud of small arrows. These represent possible estimated robot poses.

---

## 5.1 Use the 2D Pose Estimate Tool

In RViz2:

1. Click **2D Pose Estimate**.
2. Click on the map where the robot is located.
3. Drag the arrow to match the robot's facing direction.
4. Release the mouse button.

This gives Navigation2 an initial estimate of the robot position and orientation.

---

## 5.2 Improve Localisation Using Teleoperation

If the robot is still not well localised, move it slightly using teleoperation.

Open a new terminal and run:

```bash
source /opt/ros/jazzy/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 run turtlebot3_teleop teleop_keyboard
```

Move the robot forward, backward, and rotate slightly.

This allows the localisation system to match laser scan data with the map.

The laser readings should align with the map, and the pose cloud should become smaller.

![Initial pose and localisation](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/week_8/6.png)

---

# 6. Set a Navigation Goal

Before sending a navigation goal, stop the teleoperation node.

This is important because the robot should now be controlled by the Navigation2 stack, not by keyboard teleoperation.

---

## 6.1 Use the 2D Nav Goal Tool

In RViz2:

1. Click **2D Nav Goal**.
2. Click on the map to set the destination.
3. Drag the green arrow to set the final orientation of the robot.
4. Release the mouse button.

The root of the arrow represents the target position:

```text
x, y
```

The direction of the arrow represents the target orientation:

```text
θ
```

Once the goal is set, TurtleBot3 will start moving autonomously toward the destination while avoiding obstacles.

![Setting a navigation goal](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/week_8/9.png)

![TurtleBot3 navigating to goal](https://raw.githubusercontent.com/lasithaya/ENEX13004/main/source/_static/week_8/10.png)

---

# 7. Useful ROS 2 Commands

## Check Running Nodes

```bash
ros2 node list
```

## Check Topics

```bash
ros2 topic list
```

## Check Laser Scan Topic

```bash
ros2 topic info /scan
```

## Check Velocity Command Topic

```bash
ros2 topic info /cmd_vel
```

## Echo Velocity Commands

```bash
ros2 topic echo /cmd_vel
```

---

# 8. Troubleshooting

## Problem: TurtleBot3 model not found

Make sure the model variable is set:

```bash
export TURTLEBOT3_MODEL=burger
```

You can also add it permanently:

```bash
echo 'export TURTLEBOT3_MODEL=burger' >> ~/.bashrc
source ~/.bashrc
```

---

## Problem: Map file not found

Check whether the map files exist:

```bash
ls ~ | grep map
```

You should see:

```bash
map.pgm
map.yaml
```

If they do not exist, repeat the map saving step.

---

## Problem: Navigation does not start properly

Make sure you are using simulation time:

```bash
use_sim_time:=True
```

Also make sure Gazebo is already running before launching Navigation2.

---

## Problem: Robot does not move to the goal

Check the following:

- The initial pose has been set correctly.
- The laser scan aligns with the map.
- The teleoperation node has been stopped.
- The navigation goal is placed in a free space, not inside an obstacle.
- `/cmd_vel` is being published.

Check `/cmd_vel`:

```bash
ros2 topic echo /cmd_vel
```

---

## Problem: RViz2 is very slow in VirtualBox

If you are using VirtualBox, check the display settings:

- Graphics Controller: **VMSVGA**
- Video Memory: **128 MB**
- Enable **3D Acceleration**

---

# 9. Summary

In this tutorial, you used ROS 2 Jazzy to perform autonomous navigation with TurtleBot3.

You learned how to:

- Launch TurtleBot3 in Gazebo
- Build a map using SLAM
- Save the map using `map_saver_cli`
- Launch Navigation2 with a saved map
- Set the robot's initial pose
- Send a 2D navigation goal in RViz2

This tutorial demonstrates the full navigation workflow used in many mobile robot applications.

---

# 10. Real Robotics Applications

The concepts in this tutorial are used in:

- Autonomous mobile robots
- Warehouse robots
- Delivery robots
- Inspection robots
- Agricultural robots
- Indoor service robots

Navigation2 provides a complete framework for autonomous navigation, including localisation, path planning, obstacle avoidance, and goal execution.
