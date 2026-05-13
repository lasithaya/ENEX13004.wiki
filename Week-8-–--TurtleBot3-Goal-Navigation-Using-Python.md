# Week 8 – ROS 2 Jazzy TurtleBot3 Goal Navigation Using Python


---

# 1. Tutorial Overview

In this tutorial, you will write a ROS 2 Python node that sends goal positions to TurtleBot3.

The robot will move autonomously to each goal position using the **Navigation2** stack.

The Python node sends one goal at a time to the Navigation2 action server:

```bash
/navigate_to_pose
```

The action type is:

```bash
nav2_msgs/action/NavigateToPose
```

The robot must already be localised in the map before running this code.

---

# 2. ROS 1 to ROS 2 Conversion Summary

| ROS 1 Tutorial | ROS 2 Jazzy Version |
|---|---|
| `catkin_create_pkg` | `ros2 pkg create` |
| `rospy` | `rclpy` |
| `actionlib.SimpleActionClient` | `rclpy.action.ActionClient` |
| `move_base` | `/navigate_to_pose` |
| `MoveBaseAction` | `NavigateToPose` |
| `MoveBaseGoal` | `NavigateToPose.Goal()` |
| `rosrun` | `ros2 run` |
| `catkin_ws` | `ros2_ws` |

---

# 3. Prerequisites

Before running this tutorial, make sure you have completed TurtleBot3 mapping and Navigation2 setup.

You should already be able to:

- Launch TurtleBot3 in Gazebo
- Launch Navigation2
- Load a saved map
- Set the initial pose in RViz2
- Send a manual 2D Nav Goal from RViz2

The robot must be localised before running the Python goal navigation code.

---

# 4. Install Required Packages

Install TurtleBot3 and Navigation2 packages:

```bash
sudo apt update
sudo apt install ros-jazzy-turtlebot3
sudo apt install ros-jazzy-turtlebot3-gazebo
sudo apt install ros-jazzy-turtlebot3-navigation2
sudo apt install ros-jazzy-navigation2
sudo apt install ros-jazzy-nav2-bringup
sudo apt install ros-jazzy-nav2-msgs
sudo apt install python3-colcon-common-extensions
```

---

# 5. Set TurtleBot3 Model

For this tutorial, use the Burger model:

```bash
export TURTLEBOT3_MODEL=burger
```

To make this permanent:

```bash
echo 'export TURTLEBOT3_MODEL=burger' >> ~/.bashrc
source ~/.bashrc
```

---

# 6. Create a ROS 2 Python Package

This tutorial assumes that you already have a ROS 2 workspace:

```bash
~/ros2_ws
```

Move into the `src` folder:

```bash
cd ~/ros2_ws/src
```

Create a new Python package:

```bash
ros2 pkg create --build-type ament_python ros_navigation
```

---

# 7. Create the Goal Navigation Python File

Move into the Python module folder:

```bash
cd ~/ros2_ws/src/ros_navigation/ros_navigation
```

Create the Python file:

```bash
touch move_goal.py
```

Open it using `gedit`:

```bash
gedit move_goal.py
```

---

# 8. Add the ROS 2 Goal Navigation Code

Copy the following code into `move_goal.py`:

```python
#!/usr/bin/env python3

import math
import time

import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient

from nav2_msgs.action import NavigateToPose
from geometry_msgs.msg import PoseStamped


class TurtleBotGoalNavigator(Node):

    def __init__(self):
        super().__init__('turtlebot_goal_navigator')

        self.action_client = ActionClient(
            self,
            NavigateToPose,
            'navigate_to_pose'
        )

        self.goal_points = [
            {
                'x': 2.0,
                'y': 0.0,
                'yaw': 0.0
            },
            {
                'x': 1.0,
                'y': 0.5,
                'yaw': 1.57
            }
        ]

        self.get_logger().info('TurtleBot3 goal navigator node started')

    def yaw_to_quaternion(self, yaw):
        qz = math.sin(yaw / 2.0)
        qw = math.cos(yaw / 2.0)

        return qz, qw

    def create_goal_pose(self, x, y, yaw):
        goal_msg = NavigateToPose.Goal()

        goal_msg.pose = PoseStamped()
        goal_msg.pose.header.frame_id = 'map'
        goal_msg.pose.header.stamp = self.get_clock().now().to_msg()

        goal_msg.pose.pose.position.x = x
        goal_msg.pose.pose.position.y = y
        goal_msg.pose.pose.position.z = 0.0

        qz, qw = self.yaw_to_quaternion(yaw)

        goal_msg.pose.pose.orientation.x = 0.0
        goal_msg.pose.pose.orientation.y = 0.0
        goal_msg.pose.pose.orientation.z = qz
        goal_msg.pose.pose.orientation.w = qw

        return goal_msg

    def send_goal(self, x, y, yaw):
        self.get_logger().info('Waiting for Navigation2 action server...')

        self.action_client.wait_for_server()

        goal_msg = self.create_goal_pose(x, y, yaw)

        self.get_logger().info(
            f'Sending goal: x={x:.2f}, y={y:.2f}, yaw={yaw:.2f}'
        )

        send_goal_future = self.action_client.send_goal_async(
            goal_msg,
            feedback_callback=self.feedback_callback
        )

        rclpy.spin_until_future_complete(self, send_goal_future)

        goal_handle = send_goal_future.result()

        if not goal_handle.accepted:
            self.get_logger().warn('Goal was rejected by Navigation2')
            return False

        self.get_logger().info('Goal accepted by Navigation2')

        result_future = goal_handle.get_result_async()

        rclpy.spin_until_future_complete(self, result_future)

        result = result_future.result()

        if result is None:
            self.get_logger().error('No result received from Navigation2')
            return False

        status = result.status

        if status == 4:
            self.get_logger().info('Goal reached successfully')
            return True

        self.get_logger().warn(f'Goal finished with status code: {status}')
        return False

    def feedback_callback(self, feedback_msg):
        feedback = feedback_msg.feedback

        current_position = feedback.current_pose.pose.position
        distance_remaining = feedback.distance_remaining

        self.get_logger().info(
            f'Current position: x={current_position.x:.2f}, '
            f'y={current_position.y:.2f}, '
            f'distance remaining={distance_remaining:.2f} m'
        )

    def navigate_to_all_goals(self):
        for index, goal in enumerate(self.goal_points):
            self.get_logger().info(f'Starting goal {index + 1}')

            success = self.send_goal(
                goal['x'],
                goal['y'],
                goal['yaw']
            )

            if success:
                self.get_logger().info(f'Goal {index + 1} completed')
            else:
                self.get_logger().warn(f'Goal {index + 1} failed')

            time.sleep(2.0)


def main(args=None):
    rclpy.init(args=args)

    navigator = TurtleBotGoalNavigator()

    navigator.navigate_to_all_goals()

    navigator.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# 9. Code Explanation

## 9.1 Import Python Libraries

```python
import math
import time
```

The `math` library is used to convert yaw angles into quaternion values.

The `time` library is used to add a short delay between goals.

---

## 9.2 Import ROS 2 Libraries

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
```

`rclpy` is the ROS 2 Python client library.

`Node` is used to create the ROS 2 node.

`ActionClient` is used to communicate with the Navigation2 action server.

---

## 9.3 Import Navigation2 Action Type

```python
from nav2_msgs.action import NavigateToPose
```

`NavigateToPose` is the Navigation2 action used to send a navigation goal to the robot.

In ROS 1, the equivalent action was:

```python
MoveBaseAction
```

In ROS 2, the equivalent Navigation2 action is:

```python
NavigateToPose
```

---

## 9.4 Import PoseStamped

```python
from geometry_msgs.msg import PoseStamped
```

A navigation goal must include a position and orientation in a coordinate frame.

`PoseStamped` stores:

- Header information
- Frame ID
- Position
- Orientation

The frame used in this tutorial is:

```bash
map
```

---

## 9.5 Create the Node Class

```python
class TurtleBotGoalNavigator(Node):
```

This creates a ROS 2 node class.

The node sends goal positions to TurtleBot3 through Navigation2.

---

## 9.6 Initialise the Node

```python
super().__init__('turtlebot_goal_navigator')
```

This names the ROS 2 node:

```bash
/turtlebot_goal_navigator
```

You can check this using:

```bash
ros2 node list
```

---

## 9.7 Create the Action Client

```python
self.action_client = ActionClient(
    self,
    NavigateToPose,
    'navigate_to_pose'
)
```

This creates an action client for the Navigation2 action server.

The action server name is:

```bash
/navigate_to_pose
```

This server is provided by Navigation2 when the navigation stack is running.

---

## 9.8 Define Goal Points

```python
self.goal_points = [
    {
        'x': 2.0,
        'y': 0.0,
        'yaw': 0.0
    },
    {
        'x': 1.0,
        'y': 0.5,
        'yaw': 1.57
    }
]
```

This list stores the goal positions.

Each goal contains:

```text
x position
y position
yaw angle
```

The yaw angle is the robot's final heading direction in radians.

---

## 9.9 Convert Yaw to Quaternion

```python
def yaw_to_quaternion(self, yaw):
    qz = math.sin(yaw / 2.0)
    qw = math.cos(yaw / 2.0)
    return qz, qw
```

ROS 2 stores orientation using quaternions, not simple yaw angles.

For 2D navigation, only `z` and `w` components are needed.

This function converts yaw into quaternion values.

---

## 9.10 Create the Goal Pose

```python
goal_msg = NavigateToPose.Goal()
```

This creates a Navigation2 goal message.

The goal is assigned to the `map` frame:

```python
goal_msg.pose.header.frame_id = 'map'
```

The position is assigned using:

```python
goal_msg.pose.pose.position.x = x
goal_msg.pose.pose.position.y = y
```

The orientation is assigned using quaternion values:

```python
goal_msg.pose.pose.orientation.z = qz
goal_msg.pose.pose.orientation.w = qw
```

---

## 9.11 Wait for the Action Server

```python
self.action_client.wait_for_server()
```

This waits until the Navigation2 action server is available.

If Navigation2 is not running, the program will wait here.

---

## 9.12 Send the Goal

```python
send_goal_future = self.action_client.send_goal_async(
    goal_msg,
    feedback_callback=self.feedback_callback
)
```

This sends the goal to Navigation2.

The feedback callback allows the program to print the robot's progress.

---

## 9.13 Check Whether the Goal Was Accepted

```python
goal_handle = send_goal_future.result()

if not goal_handle.accepted:
    self.get_logger().warn('Goal was rejected by Navigation2')
    return False
```

Navigation2 may reject a goal if:

- The map is not ready
- The robot is not localised
- The goal is invalid
- The goal is inside an obstacle

---

## 9.14 Wait for the Result

```python
result_future = goal_handle.get_result_async()
rclpy.spin_until_future_complete(self, result_future)
```

This waits until the robot either reaches the goal or the goal fails.

---

## 9.15 Feedback Callback

```python
def feedback_callback(self, feedback_msg):
```

This function receives feedback while the robot is moving.

It prints:

- Current robot position
- Distance remaining to the goal

---

## 9.16 Navigate to All Goals

```python
for index, goal in enumerate(self.goal_points):
```

This loop sends each goal in the `goal_points` list one at a time.

After each goal, the program waits briefly before sending the next goal.

---

# 10. Update `setup.py`

Open `setup.py`:

```bash
cd ~/ros2_ws/src/ros_navigation
gedit setup.py
```

Replace the content with:

```python
from setuptools import find_packages, setup

package_name = 'ros_navigation'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='student',
    maintainer_email='student@example.com',
    description='ROS 2 TurtleBot3 goal navigation using Navigation2',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'move_goal = ros_navigation.move_goal:main',
        ],
    },
)
```

The important entry point is:

```python
'move_goal = ros_navigation.move_goal:main',
```

This allows the node to run using:

```bash
ros2 run ros_navigation move_goal
```

---

# 11. Update `package.xml`

Open `package.xml`:

```bash
gedit package.xml
```

Make sure these dependencies are included:

```xml
<depend>rclpy</depend>
<depend>geometry_msgs</depend>
<depend>nav2_msgs</depend>
```

---

# 12. Build the Workspace

Move to the workspace root:

```bash
cd ~/ros2_ws
```

Build the package:

```bash
colcon build --symlink-install
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 13. Launch TurtleBot3 Simulation

Open Terminal 1:

```bash
source /opt/ros/jazzy/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

---

# 14. Launch Navigation2

Open Terminal 2:

```bash
source /opt/ros/jazzy/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True map:=$HOME/map.yaml
```

Make sure your map file exists:

```bash
ls ~/map.yaml
```

---

# 15. Set the Initial Pose in RViz2

Before running the Python goal navigation code, localise the robot.

In RViz2:

1. Click **2D Pose Estimate**.
2. Click where the robot is located on the map.
3. Drag the arrow to match the robot direction.
4. Release the mouse button.

Wait until the laser scan aligns with the map.

---

# 16. Stop Keyboard Teleoperation

Make sure the keyboard teleoperation node is not running.

The robot should be controlled only by Navigation2 while this goal navigation script is running.

---

# 17. Run the Goal Navigation Node

Open Terminal 3:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run ros_navigation move_goal
```

Expected output:

```bash
TurtleBot3 goal navigator node started
Starting goal 1
Waiting for Navigation2 action server...
Sending goal: x=2.00, y=0.00, yaw=0.00
Goal accepted by Navigation2
Current position: x=..., y=..., distance remaining=...
Goal reached successfully
Goal 1 completed
Starting goal 2
...
```

The robot should move to each goal location in sequence.

---

# 18. Check Navigation2 Action Server

To check that the Navigation2 action server is available, run:

```bash
ros2 action list
```

You should see:

```bash
/navigate_to_pose
```

Check the action type:

```bash
ros2 action info /navigate_to_pose
```

Expected type:

```bash
nav2_msgs/action/NavigateToPose
```

---

# 19. Modifying Goal Locations

You can change the goal locations by editing this list:

```python
self.goal_points = [
    {
        'x': 2.0,
        'y': 0.0,
        'yaw': 0.0
    },
    {
        'x': 1.0,
        'y': 0.5,
        'yaw': 1.57
    }
]
```

For example, to add another goal:

```python
{
    'x': 0.5,
    'y': -1.0,
    'yaw': 3.14
}
```

After changing the code, rebuild the workspace:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

# 20. Common Errors and Fixes

## Error: Action server not available

Make sure Navigation2 is running:

```bash
ros2 action list
```

You should see:

```bash
/navigate_to_pose
```

---

## Error: Goal rejected

Possible reasons:

- Robot is not localised
- Goal is inside an obstacle
- Map is not loaded
- Navigation2 is not fully active

Set the initial pose again in RViz2.

---

## Error: Robot does not move

Check:

- Gazebo is running
- Navigation2 is running
- Initial pose is set
- The goal is in free space
- Keyboard teleoperation is stopped

---

## Error: Map not found

Check that the map file exists:

```bash
ls ~/map.yaml
```

If it does not exist, complete the mapping tutorial first and save the map.

---

## Error: `No executable found`

Check `setup.py` includes:

```python
'move_goal = ros_navigation.move_goal:main',
```

Then rebuild:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

# 21. Summary

In this tutorial, you converted a ROS 1 `move_base` goal navigation program into ROS 2 Jazzy using Navigation2.

You created a ROS 2 Python node that:

- Connects to the `/navigate_to_pose` action server
- Sends goal poses in the `map` frame
- Converts yaw angles into quaternions
- Waits for each goal result
- Sends multiple goals one after another

This is the ROS 2 Navigation2 equivalent of sending goals to `move_base` in ROS 1.

---

# 22. Real Robotics Applications

Goal navigation is used in:

- Autonomous mobile robots
- Warehouse robots
- Delivery robots
- Indoor service robots
- Inspection robots
- Agricultural robots

The same concept can be extended to send goals from a user interface, mission planner, or autonomous decision-making system.
