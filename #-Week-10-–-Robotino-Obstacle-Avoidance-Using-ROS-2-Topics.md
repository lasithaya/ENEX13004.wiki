# Week 10 – Robotino Obstacle Avoidance Using ROS 2 Topics

## Aim

In this tutorial, you will create a separate ROS 2 node for Robotino obstacle avoidance.

This node will:

- subscribe to the Robotino distance sensor topic
- check whether an obstacle is closer than 30 mm
- publish velocity commands to `/cmd_vel`
- avoid using any CGI or REST API inside this node

The CGI/REST API communication with Robotino is already handled by the previous Robotino tutorials. This new node only communicates through ROS 2 topics.

---

## Required Previous Tutorials

Before running this obstacle avoidance node, you must complete and run these two previous tutorials:

1. **Robotino Distance Sensor Array Publisher**
2. **Robotino Motion Control Using ROS 2**

The obstacle avoidance node depends on both of these nodes.

The distance sensor publisher reads the Robotino distance sensor values and publishes them to a ROS 2 topic.

The motion control node subscribes to `/cmd_vel` and sends the velocity command to Robotino.

---

## ROS 2 Topic Structure

```text
Robotino distance sensor node
        |
        | publishes distance values
        v
/robotino/distance_sensor_array
        |
        | subscribes
        v
obstacle_avoidance_node
        |
        | publishes velocity commands
        v
/cmd_vel
        |
        | subscribes
        v
Robotino motion control node
        |
        | sends commands to Robotino
        v
Robotino mobile robot
```

---

## Distance Sensor Logic

Robotino distance sensors have a maximum range of approximately **50 mm**.

In this tutorial:

```text
distance < 30 mm   = obstacle detected
distance >= 30 mm  = path is clear
```

The threshold value used in the code is:

```python
self.obstacle_threshold = 30.0
```

The maximum sensor range used in the code is:

```python
self.max_sensor_range = 50.0
```

---

## 1. Create the ROS 2 Package

Open a terminal and run:

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python robotino_obstacle_avoidance --dependencies rclpy std_msgs geometry_msgs
```

---

## 2. Create the Python Node

Create the Python file:

```bash
gedit ~/ros2_ws/src/robotino_obstacle_avoidance/robotino_obstacle_avoidance/obstacle_avoidance_node.py
```

Add the following code:

```python
#!/usr/bin/env python3

import math
import rclpy
from rclpy.node import Node

from std_msgs.msg import Float32MultiArray
from geometry_msgs.msg import Twist


class RobotinoObstacleAvoidance(Node):

    def __init__(self):
        super().__init__('robotino_obstacle_avoidance')

        self.distance_subscriber = self.create_subscription(
            Float32MultiArray,
            '/robotino/distance_sensor_array',
            self.distance_callback,
            1
        )

        self.velocity_publisher = self.create_publisher(
            Twist,
            '/cmd_vel',
            10
        )

        self.max_sensor_range = 50.0
        self.obstacle_threshold = 30.0

        self.forward_speed = 0.15
        self.turn_speed = 0.4

        self.get_logger().info('Robotino obstacle avoidance node started.')

    def distance_callback(self, msg):

        distances = list(msg.data)

        if len(distances) < 9:
            self.get_logger().warn('Expected 9 distance sensor values.')
            return

        valid_distances = [
            d if math.isfinite(d) and 0.0 < d <= self.max_sensor_range
            else self.max_sensor_range
            for d in distances
        ]

        front_middle = valid_distances[0]
        front_left = valid_distances[1]
        front_right = valid_distances[8]

        cmd = Twist()

        if front_left < self.obstacle_threshold:
            cmd.linear.x = 0.0
            cmd.angular.z = -self.turn_speed
            self.get_logger().info('Obstacle on left: turning right')

        elif front_right < self.obstacle_threshold:
            cmd.linear.x = 0.0
            cmd.angular.z = self.turn_speed
            self.get_logger().info('Obstacle on right: turning left')

        elif front_middle < self.obstacle_threshold:
            cmd.linear.x = 0.0
            cmd.angular.z = -self.turn_speed
            self.get_logger().info('Obstacle in front: turning right')

        else:
            cmd.linear.x = self.forward_speed
            cmd.angular.z = 0.0
            self.get_logger().info('Path clear: moving forward')

        self.velocity_publisher.publish(cmd)


def main(args=None):

    rclpy.init(args=args)

    node = RobotinoObstacleAvoidance()

    try:
        rclpy.spin(node)

    except KeyboardInterrupt:
        stop_msg = Twist()
        node.velocity_publisher.publish(stop_msg)
        node.get_logger().info('Stopping Robotino.')

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 3. Make the Python File Executable

```bash
chmod +x ~/ros2_ws/src/robotino_obstacle_avoidance/robotino_obstacle_avoidance/obstacle_avoidance_node.py
```

---

## 4. Update `setup.py`

Open:

```bash
gedit ~/ros2_ws/src/robotino_obstacle_avoidance/setup.py
```

Find the `entry_points` section and update it as shown below:

```python
entry_points={
    'console_scripts': [
        'obstacle_avoidance_node = robotino_obstacle_avoidance.obstacle_avoidance_node:main',
    ],
},
```

A typical `setup.py` file should look similar to this:

```python
from setuptools import find_packages, setup

package_name = 'robotino_obstacle_avoidance'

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
    description='Robotino obstacle avoidance node using ROS 2 topics',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'obstacle_avoidance_node = robotino_obstacle_avoidance.obstacle_avoidance_node:main',
        ],
    },
)
```

---

## 5. Check `package.xml`

Open:

```bash
gedit ~/ros2_ws/src/robotino_obstacle_avoidance/package.xml
```

Make sure these dependencies are included:

```xml
<depend>rclpy</depend>
<depend>std_msgs</depend>
<depend>geometry_msgs</depend>
```

A typical `package.xml` file should include:

```xml
<?xml version="1.0"?>
<package format="3">
  <name>robotino_obstacle_avoidance</name>
  <version>0.0.0</version>
  <description>Robotino obstacle avoidance node using ROS 2 topics</description>
  <maintainer email="student@example.com">student</maintainer>
  <license>Apache-2.0</license>

  <depend>rclpy</depend>
  <depend>std_msgs</depend>
  <depend>geometry_msgs</depend>

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

---

## 6. Build the Package

```bash
cd ~/ros2_ws
colcon build --packages-select robotino_obstacle_avoidance
source install/setup.bash
```

If the build is successful, the obstacle avoidance node is ready to run.

---

## 7. Run the Required Previous Tutorial Nodes

You must run the previous two Robotino tutorial nodes before running the obstacle avoidance node.

Use three separate terminals.

---

### Terminal 1: Run the Robotino Distance Sensor Array Publisher

This node reads the distance sensor values from Robotino and publishes them to:

```text
/robotino/distance_sensor_array
```

Run:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run robotino_distance_sensor_array_publisher distance_sensor_array_publisher
```

Keep this terminal running.

---

### Terminal 2: Run the Robotino Motion Control Node

This node subscribes to `/cmd_vel` and sends velocity commands to Robotino.

Run:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run robotino_motion_control robotino_motion_control
```

Keep this terminal running.

---

### Terminal 3: Run the Obstacle Avoidance Node

This is the new node created in this tutorial.

Run:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run robotino_obstacle_avoidance obstacle_avoidance_node
```

Robotino should now start obstacle avoidance behaviour.

---

## 8. Check the ROS 2 Topics

Open another terminal if required.

Check whether the distance sensor topic is being published:

```bash
ros2 topic list
```

You should see:

```text
/robotino/distance_sensor_array
/cmd_vel
```

Check the distance sensor data:

```bash
ros2 topic echo /robotino/distance_sensor_array
```

You should see nine distance sensor values.

Check the topic type:

```bash
ros2 topic info /robotino/distance_sensor_array
```

The message type should be:

```text
std_msgs/msg/Float32MultiArray
```

Check the velocity command topic:

```bash
ros2 topic info /cmd_vel
```

The message type should be:

```text
geometry_msgs/msg/Twist
```

You can also echo the velocity commands generated by the obstacle avoidance node:

```bash
ros2 topic echo /cmd_vel
```

---

## 9. Expected Robot Behaviour

When the front distance sensor values are **30 mm or greater**, Robotino moves forward.

```text
distance >= 30 mm  → move forward
```

When any front sensor value is **less than 30 mm**, Robotino detects an obstacle.

```text
distance < 30 mm  → obstacle detected
```

Robotino then stops moving forward and turns left or right.

The robot compares the left-side and right-side sensor readings:

```text
left side distance > right side distance  → turn left
right side distance >= left side distance → turn right
```

---

## 10. Code Explanation

The node subscribes to the distance sensor topic:

```python
self.distance_subscriber = self.create_subscription(
    Float32MultiArray,
    '/robotino/distance_sensor_array',
    self.distance_callback,
    10
)
```

This means the callback function runs whenever new distance sensor data is received.

The node publishes velocity commands to `/cmd_vel`:

```python
self.velocity_publisher = self.create_publisher(
    Twist,
    '/cmd_vel',
    10
)
```

The maximum distance sensor range is set to 50 mm:

```python
self.max_sensor_range = 50.0
```

The obstacle threshold is set to 30 mm:

```python
self.obstacle_threshold = 30.0
```

The forward and turning speeds are set here:

```python
self.forward_speed = 0.15
self.turn_speed = 0.4
```

The received ROS 2 message is converted into a Python list:

```python
distances = list(msg.data)
```

The node checks whether there are at least nine sensor values:

```python
if len(distances) < 9:
    self.get_logger().warn('Expected 9 distance sensor values.')
    return
```

Invalid distance values are replaced with the maximum sensor range:

```python
valid_distances = [
    d if math.isfinite(d) and 0.0 < d <= self.max_sensor_range else self.max_sensor_range
    for d in distances
]
```

This prevents invalid sensor data from causing incorrect robot movement.

The front sensor values are selected:

```python
front_left = valid_distances[0]
front_centre = valid_distances[1]
front_right = valid_distances[2]
```

The closest front distance is calculated:

```python
front_distance = min(front_left, front_centre, front_right)
```

This is used because the closest object in front of the robot is the most important for obstacle avoidance.

The side sensor values are selected:

```python
right_side = valid_distances[3]
left_side = valid_distances[8]
```

If the front distance is less than the threshold, an obstacle is detected:

```python
if front_distance < self.obstacle_threshold:
```

The robot stops moving forward:

```python
cmd.linear.x = 0.0
```

Then the node decides which way to turn.

If the left side has more free space, the robot turns left:

```python
if left_side > right_side:
    cmd.angular.z = self.turn_speed
```

Otherwise, the robot turns right:

```python
else:
    cmd.angular.z = -self.turn_speed
```

If the path is clear, the robot moves forward:

```python
cmd.linear.x = self.forward_speed
cmd.angular.z = 0.0
```

Finally, the command is published:

```python
self.velocity_publisher.publish(cmd)
```

---

## 11. Safety Notes

Use low speed values during testing:

```python
self.forward_speed = 0.15
self.turn_speed = 0.4
```

Keep Robotino in an open area.

Keep access to the emergency stop button.

Do not test close to people, walls, tables, or other robots.

Stop the node using:

```bash
Ctrl + C
```

---

## 12. Common Problems

### Problem 1: Robotino does not move

Check whether the motion control node is running:

```bash
ros2 topic info /cmd_vel
```

There should be one publisher and one subscriber.

If there is no subscriber, restart the Robotino motion control node:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run robotino_motion_control robotino_motion_control
```

---

### Problem 2: No distance sensor data

Check:

```bash
ros2 topic echo /robotino/distance_sensor_array
```

If no data appears, restart the distance sensor array publisher node:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run robotino_distance_sensor_array_publisher distance_sensor_array_publisher
```

---

### Problem 3: Robotino turns the wrong way

Swap the sign of angular velocity.

For example, change:

```python
cmd.angular.z = self.turn_speed
```

to:

```python
cmd.angular.z = -self.turn_speed
```

or change:

```python
cmd.angular.z = -self.turn_speed
```

to:

```python
cmd.angular.z = self.turn_speed
```

depending on the direction of Robotino rotation.

---

### Problem 4: Robotino reacts too late

Increase the obstacle threshold:

```python
self.obstacle_threshold = 35.0
```

---

### Problem 5: Robotino reacts too early

Decrease the obstacle threshold:

```python
self.obstacle_threshold = 25.0
```

---

### Problem 6: The node does not run after editing the code

Rebuild the package:

```bash
cd ~/ros2_ws
colcon build --packages-select robotino_obstacle_avoidance
source install/setup.bash
```

Then run the node again:

```bash
ros2 run robotino_obstacle_avoidance obstacle_avoidance_node
```

---

## 13. Summary

In this tutorial, you created a ROS 2 obstacle avoidance node for Robotino.

The node does not directly communicate with Robotino using CGI or REST API. Instead, it uses ROS 2 topics.

It subscribes to:

```text
/robotino/distance_sensor_array
```

It publishes to:

```text
/cmd_vel
```

The robot moves forward when the front distance is 30 mm or more. It turns when an obstacle is detected within 30 mm.
