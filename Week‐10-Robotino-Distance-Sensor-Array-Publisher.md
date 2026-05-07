# ROS 2 Jazzy Tutorial – Robotino Distance Sensor Array Publisher

## Robotino REST API Documentation

Official Robotino REST API documentation:

https://wiki.openrobotino.org/Rest_api.html

---

# 1. Tutorial Overview

This tutorial shows how to create a **ROS 2 Jazzy Python node** that reads Robotino distance sensor array data from the Robotino REST API and publishes the values to a ROS 2 topic.

The REST API endpoint used in this tutorial is:

```bash
/data/distancesensorarray
```

According to the Robotino REST API, this endpoint returns readings from Robotino's distance sensors in the following format:

```python
[val1, val2, ..., val9]
```

This means the Robotino returns **nine distance sensor readings**.

The ROS 2 node will publish these nine values to:

```bash
/robotino/distance_sensor_array
```

using the message type:

```bash
std_msgs/msg/Float32MultiArray
```

---

# 2. Learning Outcomes

By completing this tutorial, you will be able to:

- Access Robotino REST API data from ROS 2
- Read the `/data/distancesensorarray` endpoint
- Create a ROS 2 Jazzy Python publisher node
- Publish nine distance sensor values as a ROS 2 array
- Test the published sensor topic using ROS 2 commands
- Understand how REST API data can be integrated into robotic systems

---

# 3. System Overview

```text
Robotino distance sensors
        ↓
Robotino REST API
        ↓
/data/distancesensorarray
        ↓
Python requests library
        ↓
ROS 2 Jazzy node
        ↓
/robotino/distance_sensor_array
```

---

# 4. Expected REST API Data

The endpoint:

```bash
/data/distancesensorarray
```

returns the readings from Robotino's distance sensors.

The expected format is:

```python
[val1, val2, ..., val9]
```

Example:

```python
[0.23, 0.31, 0.44, 0.50, 0.62, 0.49, 0.36, 0.28, 0.19]
```

Each value represents one distance sensor reading.

These values can be used for:

- Detecting obstacles
- Checking front, side, and rear distances
- Wall-following behaviours
- Collision avoidance
- Mobile robot navigation

---

# 5. Install Required Packages

Install the required Python package:

```bash
sudo apt update
sudo apt install python3-requests
```

The `requests` library is used to send HTTP GET requests to the Robotino REST API.

---

# 6. Create a ROS 2 Python Package

This tutorial assumes that you already have a ROS 2 workspace called:

```bash
~/ros2_ws
```

Move into the `src` folder:

```bash
cd ~/ros2_ws/src
```

Create a new package:

```bash
ros2 pkg create --build-type ament_python robotino_distance_array
```

This creates:

```bash
robotino_distance_array/
├── package.xml
├── setup.py
├── setup.cfg
└── robotino_distance_array/
```

---

# 7. Create the ROS 2 Node

Move into the Python module folder:

```bash
cd ~/ros2_ws/src/robotino_distance_array/robotino_distance_array
```

Create a new Python file:

```bash
touch distance_sensor_array_publisher.py
```

Open the file using `gedit`:

```bash
gedit distance_sensor_array_publisher.py
```

---

# 8. Add the Distance Sensor Array Publisher Code

Copy the following code into `distance_sensor_array_publisher.py`:

```python
#!/usr/bin/env python3

import requests

import rclpy
from rclpy.node import Node
from std_msgs.msg import Float32MultiArray


class DistanceSensorArrayPublisher(Node):

    def __init__(self):
        super().__init__('distance_sensor_array_publisher')

        self.declare_parameter('robotino_ip', '127.0.0.1')
        self.declare_parameter('sid', 'robotino_rest_node')

        robotino_ip = self.get_parameter('robotino_ip').value
        sid = self.get_parameter('sid').value

        self.url = f'http://{robotino_ip}/data/distancesensorarray'
        self.params = {'sid': sid}

        self.publisher_ = self.create_publisher(
            Float32MultiArray,
            '/robotino/distance_sensor_array',
            10
        )

        self.timer = self.create_timer(0.1, self.timer_callback)

        self.get_logger().info('Robotino distance sensor array publisher started')
        self.get_logger().info(f'Connecting to: {self.url}')

    def timer_callback(self):
        try:
            response = requests.get(
                url=self.url,
                params=self.params,
                timeout=1.0
            )

            if response.status_code == requests.codes.ok:
                data = response.json()
                sensor_values = self.parse_distance_sensor_array(data)

                if sensor_values is None:
                    self.get_logger().warn(f'Unexpected REST API data format: {data}')
                    return

                msg = Float32MultiArray()
                msg.data = sensor_values
                self.publisher_.publish(msg)

                self.get_logger().info(f'Published distance sensor array: {sensor_values}')

            else:
                self.get_logger().warn(
                    f'GET request failed with status code: {response.status_code}'
                )

        except requests.exceptions.RequestException as error:
            self.get_logger().error(f'Robotino REST API request failed: {error}')

    def parse_distance_sensor_array(self, data):
        if isinstance(data, list):
            return [float(value) for value in data]

        if isinstance(data, dict) and 'value' in data:
            value = data['value']

            if isinstance(value, list):
                return [float(item) for item in value]

        return None


def main(args=None):
    rclpy.init(args=args)

    node = DistanceSensorArrayPublisher()

    rclpy.spin(node)

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# 9. Code Explanation

## 9.1 Import the Requests Library

```python
import requests
```

The `requests` library is used to communicate with the Robotino REST API.

It sends an HTTP GET request to:

```bash
/data/distancesensorarray
```

---

## 9.2 Import ROS 2 Libraries

```python
import rclpy
from rclpy.node import Node
```

`rclpy` is the ROS 2 Python client library.

The `Node` class is used to create the ROS 2 node.

---

## 9.3 Import Float32MultiArray

```python
from std_msgs.msg import Float32MultiArray
```

The distance sensor array contains multiple values.

Therefore, `Float32MultiArray` is used to publish all nine values in one ROS 2 message.

---

## 9.4 Create the Node Class

```python
class DistanceSensorArrayPublisher(Node):
```

This creates the ROS 2 node class.

The node reads the REST API and publishes the sensor values.

---

## 9.5 Initialise the Node

```python
super().__init__('distance_sensor_array_publisher')
```

This gives the node the name:

```bash
/distance_sensor_array_publisher
```

You can check this using:

```bash
ros2 node list
```

---

## 9.6 Declare ROS 2 Parameters

```python
self.declare_parameter('robotino_ip', '127.0.0.1')
self.declare_parameter('sid', 'robotino_rest_node')
```

These parameters allow you to change the Robotino IP address without editing the Python code.

The default IP address is:

```bash
127.0.0.1
```

For a real Robotino, you can pass the IP address when running the node.

---

## 9.7 Create the API URL

```python
self.url = f'http://{robotino_ip}/data/distancesensorarray'
self.params = {'sid': sid}
```

This creates the full Robotino REST API URL.

Example:

```bash
http://127.0.0.1/data/distancesensorarray?sid=robotino_rest_node
```

---

## 9.8 Create the ROS 2 Publisher

```python
self.publisher_ = self.create_publisher(
    Float32MultiArray,
    '/robotino/distance_sensor_array',
    10
)
```

This creates a publisher for the topic:

```bash
/robotino/distance_sensor_array
```

The topic type is:

```bash
std_msgs/msg/Float32MultiArray
```

---

## 9.9 Create the Timer

```python
self.timer = self.create_timer(0.1, self.timer_callback)
```

This calls `timer_callback()` every 0.1 seconds.

This gives a publishing rate of approximately:

```bash
10 Hz
```

---

## 9.10 Send the REST API Request

```python
response = requests.get(
    url=self.url,
    params=self.params,
    timeout=1.0
)
```

This sends the HTTP GET request to Robotino.

The timeout prevents the program from waiting forever if the robot is not reachable.

---

## 9.11 Convert JSON Response

```python
data = response.json()
```

This converts the REST API response into a Python object.

For `/data/distancesensorarray`, this should be a list of nine values:

```python
[val1, val2, ..., val9]
```

---

## 9.12 Parse the Sensor Array

```python
sensor_values = self.parse_distance_sensor_array(data)
```

This function checks the format of the data and converts each sensor value into a floating-point number.

---

## 9.13 Publish the Sensor Array

```python
msg = Float32MultiArray()
msg.data = sensor_values
self.publisher_.publish(msg)
```

This publishes the nine distance sensor values as one ROS 2 message.

---

# 10. Update `setup.py`

In a ROS 2 Python package, `setup.py` is important because it tells ROS 2 how to install and run your Python node.

Open `setup.py`:

```bash
cd ~/ros2_ws/src/robotino_distance_array
gedit setup.py
```

Replace the content of `setup.py` with the following code:

```python
from setuptools import find_packages, setup

package_name = 'robotino_distance_array'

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
    description='Robotino distance sensor array publisher using REST API',
    license='BSD',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'distance_sensor_array_publisher = robotino_distance_array.distance_sensor_array_publisher:main',
        ],
    },
)
```

The important part is the `entry_points` section:

```python
entry_points={
    'console_scripts': [
        'distance_sensor_array_publisher = robotino_distance_array.distance_sensor_array_publisher:main',
    ],
},
```

This line allows you to run the node using:

```bash
ros2 run robotino_distance_array distance_sensor_array_publisher
```

Save and close the file.

---

# 11. Update `package.xml`

Open `package.xml`:

```bash
gedit package.xml
```

Make sure these dependencies are included:

```xml
<depend>rclpy</depend>
<depend>std_msgs</depend>
```

---

# 12. Build the Workspace

Move to the workspace root:

```bash
cd ~/ros2_ws
```

Build the workspace:

```bash
colcon build --symlink-install
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 13. Test the REST API Manually

Before running the ROS 2 node, test the REST API.

For localhost:

```bash
curl "http://127.0.0.1/data/distancesensorarray?sid=robotino_rest_node"
```

For a real Robotino:

```bash
curl "http://192.168.1.100/data/distancesensorarray?sid=robotino_rest_node"
```

Expected response:

```python
[val1, val2, val3, val4, val5, val6, val7, val8, val9]
```

Example:

```python
[0.23, 0.31, 0.44, 0.50, 0.62, 0.49, 0.36, 0.28, 0.19]
```

---

# 14. Run the ROS 2 Node

## 14.1 Run Using Localhost

```bash
ros2 run robotino_distance_array distance_sensor_array_publisher
```

---

## 14.2 Run Using Robotino IP Address

Replace the IP address with your Robotino IP address:

```bash
ros2 run robotino_distance_array distance_sensor_array_publisher --ros-args -p robotino_ip:=192.168.1.100
```

---

# 15. Check and Echo the Published Topic

Open another terminal and source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

List all ROS 2 topics:

```bash
ros2 topic list
```

You should see:

```bash
/robotino/distance_sensor_array
```

Check the topic type:

```bash
ros2 topic info /robotino/distance_sensor_array
```

Expected output:

```bash
Type: std_msgs/msg/Float32MultiArray
Publisher count: 1
Subscription count: 0
```

To view the published distance sensor values, use:

```bash
ros2 topic echo /robotino/distance_sensor_array
```

Example output:

```bash
data:
- 0.23
- 0.31
- 0.44
- 0.50
- 0.62
- 0.49
- 0.36
- 0.28
- 0.19
---
```

Each line represents one of Robotino's nine distance sensor readings.

You can also check the publishing rate using:

```bash
ros2 topic hz /robotino/distance_sensor_array
```

Expected output should be close to:

```bash
average rate: 10.0
```

because the timer runs every `0.1` seconds.

---

# 16. Understanding the Nine Sensor Values

The REST API returns:

```python
[val1, val2, ..., val9]
```

These correspond to Robotino's nine distance sensors.

The exact physical location of each sensor depends on the Robotino hardware layout.

In a mobile robot program, students can use selected sensor values for simple behaviours such as:

- Stop if the front sensor is too close to an obstacle
- Turn away from obstacles
- Follow a wall
- Avoid collisions

---

# 17. Common Errors and Fixes

## Error: `No module named requests`

Install the requests library:

```bash
sudo apt install python3-requests
```

---

## Error: REST API request failed

Check:

- Robotino is powered on
- Your computer is connected to Robotino
- The IP address is correct
- The Robotino REST API service is running
- The endpoint `/data/distancesensorarray` is available

Test with:

```bash
curl "http://192.168.1.100/data/distancesensorarray?sid=robotino_rest_node"
```

---

## Error: Topic does not appear

Source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

Then check:

```bash
ros2 node list
ros2 topic list
```

---

## Error: Unexpected REST API data format

The endpoint may return data wrapped inside a dictionary, such as:

```python
{"value": [val1, val2, ..., val9]}
```

The code already supports both direct lists and dictionary format with `value`.

If your API returns another format, update:

```python
def parse_distance_sensor_array(self, data):
```

---

# 18. Summary

In this tutorial, you created a ROS 2 Jazzy node that reads Robotino's distance sensor array from:

```bash
/data/distancesensorarray
```

The node publishes the nine distance sensor readings to:

```bash
/robotino/distance_sensor_array
```

using:

```bash
std_msgs/msg/Float32MultiArray
```

This provides a simple way to use Robotino REST API sensor data inside ROS 2.

---

# 19. Real Robotics Applications

Robotino distance sensor array data can be used for:

- Obstacle avoidance
- Reactive navigation
- Wall following
- Collision avoidance
- Safety monitoring
- Autonomous mobile robot control
