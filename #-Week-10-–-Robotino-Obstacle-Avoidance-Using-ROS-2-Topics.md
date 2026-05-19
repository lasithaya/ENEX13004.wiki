# Week 10 – Robotino Obstacle Avoidance Using ROS 2 Topics

## Aim

In this tutorial, you will create a separate ROS 2 node for Robotino obstacle avoidance.

This node will:

- subscribe to the Robotino distance sensor topic
- check whether an obstacle is closer than 30 mm
- publish velocity commands to `/cmd_vel`
- avoid using any CGI or REST API inside this node

The CGI communication is already handled by the previous Robotino tutorials.

---

## Required Previous Tutorials

Before running this obstacle avoidance node, you must complete and run these two tutorials:

1. Robotino Distance Sensor Array Publisher  
2. Robotino Motion Control Using ROS 2

The obstacle avoidance node depends on both of these nodes.

---

## ROS 2 Topic Structure

```text
Robotino distance sensor node
        |
        | publishes
        v
/robotino/distance_sensor_array
        |
        | subscribes
        v
obstacle_avoidance_node
        |
        | publishes
        v
/cmd_vel
        |
        | subscribes
        v
Robotino motion control node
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

---

## 1. Create the ROS 2 Package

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
            10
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
            d if math.isfinite(d) and 0.0 < d <= self.max_sensor_range else self.max_sensor_range
            for d in distances
        ]

        front_left = valid_distances[0]
        front_centre = valid_distances[1]
        front_right = valid_distances[2]

        right_side = valid_distances[3]
        left_side = valid_distances[8]

        front_distance = min(front_left, front_centre, front_right)

        cmd = Twist()

        if front_distance < self.obstacle_threshold:
            cmd.linear.x = 0.0

            if left_side > right_side:
                cmd.angular.z = self.turn_speed
                self.get_logger().info('Obstacle detected: turning left')
            else:
                cmd.angular.z = -self.turn_speed
                self.get_logger().info('Obstacle detected: turning right')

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
