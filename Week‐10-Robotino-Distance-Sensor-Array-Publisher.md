# ROS 2 Jazzy Tutorial – Robotino Distance Sensor Array Publisher

## Robotino FastCGI Distance Sensor Interface

This tutorial shows how to create a ROS 2 Jazzy Python node that reads Robotino distance sensor array data from the Robotino FastCGI web interface and publishes the values to a ROS 2 topic.

Some Robotino examples use the older REST endpoint:

```text
/data/distancesensorarray
```

However, on the Robotino used in this tutorial, that endpoint gives a `404 Not Found` error.

The working Robotino FastCGI endpoint is:

```text
/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

The full URL is:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

---

# 1. Tutorial Overview

This tutorial creates a ROS 2 Python publisher node that:

- Sends an HTTP GET request to the Robotino FastCGI interface
- Reads the Robotino distance sensor array
- Extracts the 9 distance sensor values from the JSON field called `dist`
- Rounds each value to two decimal places
- Publishes the values to a ROS 2 topic

The ROS 2 topic used in this tutorial is:

```text
/robotino/distance_sensor_array
```

The message type is:

```text
std_msgs/msg/Float32MultiArray
```

---

# 2. Learning Outcomes

By completing this tutorial, you will be able to:

- Create a ROS 2 Jazzy Python package
- Create a ROS 2 Python publisher node
- Access Robotino sensor data using an HTTP GET request
- Use the Robotino FastCGI distance sensor endpoint
- Extract JSON data from the `dist` field
- Round sensor data to two decimal places
- Publish an array of sensor values using `Float32MultiArray`
- Test the published topic using ROS 2 commands

---

# 3. System Overview

```text
Robotino distance sensors
        ↓
Robotino FastCGI web interface
        ↓
/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
        ↓
Python requests library
        ↓
ROS 2 Jazzy Python node
        ↓
/robotino/distance_sensor_array
        ↓
std_msgs/msg/Float32MultiArray
```

---

# 4. Expected Robotino Data

Open the following URL in a web browser:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

The Robotino should return JSON data similar to this:

```json
{
  "dist": [
    56.515182495117188,
    33.292579650878906,
    47.405017852783203,
    60.035385131835938,
    60.476711273193359,
    59.597278594970703,
    59.488254547119141,
    47.578937530517578,
    57.139499664306641
  ],
  "bumpTime": 100000,
  "TYPE": "DATA"
}
```

The important part is:

```json
"dist": [...]
```

The `dist` array contains the 9 distance sensor readings.

In this tutorial, the values are rounded to two decimal places before publishing.

Example rounded output:

```text
[56.52, 33.29, 47.41, 60.04, 60.48, 59.60, 59.49, 47.58, 57.14]
```

---

# 5. Install Required Packages

Install the Python `requests` library:

```bash
sudo apt update
sudo apt install python3-requests
```

The `requests` library is used to send HTTP GET requests to the Robotino web interface.

---

# 6. Create a ROS 2 Workspace

If you already have a ROS 2 workspace, you can skip this step.

Create a workspace:

```bash
mkdir -p ~/ros2_ws/src
```

Move into the workspace:

```bash
cd ~/ros2_ws
```

Build once to initialise the workspace:

```bash
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 7. Create a ROS 2 Python Package

Move into the `src` folder:

```bash
cd ~/ros2_ws/src
```

Create a new ROS 2 Python package:

```bash
ros2 pkg create --build-type ament_python robotino_distance_array
```

This creates the following package structure:

```text
robotino_distance_array/
├── package.xml
├── setup.py
├── setup.cfg
├── resource/
│   └── robotino_distance_array
├── test/
└── robotino_distance_array/
    └── __init__.py
```

---

# 8. Create the ROS 2 Node File

Move into the Python module folder:

```bash
cd ~/ros2_ws/src/robotino_distance_array/robotino_distance_array
```

Create a new Python file:

```bash
touch distance_sensor_array_publisher.py
```

Open the file:

```bash
gedit distance_sensor_array_publisher.py
```

---

# 9. Add the Distance Sensor Array Publisher Code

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

        self.declare_parameter('robotino_ip', '172.26.1.1')
        self.declare_parameter('request_id', 809550026)

        robotino_ip = self.get_parameter('robotino_ip').value
        request_id = self.get_parameter('request_id').value

        self.url = (
            f'http://{robotino_ip}/fcgi-bin/'
            f'?{{"TYPE":"getDistance","A":{request_id}}}'
        )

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
            response = requests.get(self.url, timeout=1.0)

            if response.status_code == requests.codes.ok:
                data = response.json()
                sensor_values = self.parse_distance_sensor_array(data)

                if sensor_values is None:
                    self.get_logger().warn(f'Unexpected data format: {data}')
                    return

                msg = Float32MultiArray()
                msg.data = sensor_values
                self.publisher_.publish(msg)

                self.get_logger().info(
                    f'Published distance sensor array: {sensor_values}'
                )

            else:
                self.get_logger().warn(
                    f'GET request failed with status code: {response.status_code}'
                )

        except requests.exceptions.RequestException as error:
            self.get_logger().error(f'Robotino request failed: {error}')

        except ValueError as error:
            self.get_logger().error(f'Failed to decode JSON response: {error}')

    def parse_distance_sensor_array(self, data):

        if isinstance(data, dict) and 'dist' in data:
            distances = data['dist']

            if isinstance(distances, list):
                return [round(float(value), 2) for value in distances]

        return None


def main(args=None):
    rclpy.init(args=args)

    node = DistanceSensorArrayPublisher()

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

Save and close the file.

---

# 10. Make the Python File Executable

Move to the node file location:

```bash
cd ~/ros2_ws/src/robotino_distance_array/robotino_distance_array
```

Make the file executable:

```bash
chmod +x distance_sensor_array_publisher.py
```

---

# 11. Code Explanation

## 11.1 Import the Requests Library

```python
import requests
```

The `requests` library is used to communicate with the Robotino web interface.

It sends an HTTP GET request to:

```text
/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

---

## 11.2 Import ROS 2 Libraries

```python
import rclpy
from rclpy.node import Node
```

`rclpy` is the ROS 2 Python client library.

The `Node` class is used to create a ROS 2 node.

---

## 11.3 Import Float32MultiArray

```python
from std_msgs.msg import Float32MultiArray
```

The Robotino distance sensor array contains 9 numeric values.

Therefore, `Float32MultiArray` is used to publish all 9 values in one ROS 2 message.

---

## 11.4 Create the Node Class

```python
class DistanceSensorArrayPublisher(Node):
```

This creates a ROS 2 node class.

The node reads Robotino sensor data and publishes it to a ROS 2 topic.

---

## 11.5 Initialise the Node

```python
super().__init__('distance_sensor_array_publisher')
```

This gives the node the name:

```text
/distance_sensor_array_publisher
```

You can check this using:

```bash
ros2 node list
```

---

## 11.6 Declare ROS 2 Parameters

```python
self.declare_parameter('robotino_ip', '172.26.1.1')
self.declare_parameter('request_id', 809550026)
```

These parameters allow you to change the Robotino IP address and request ID without editing the main logic of the Python code.

The default Robotino IP address used in this tutorial is:

```text
172.26.1.1
```

---

## 11.7 Create the FastCGI URL

```python
self.url = (
    f'http://{robotino_ip}/fcgi-bin/'
    f'?{{"TYPE":"getDistance","A":{request_id}}}'
)
```

This creates the full Robotino FastCGI URL.

With the default values, the URL becomes:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

The command sent to Robotino is:

```json
{"TYPE":"getDistance","A":809550026}
```

The key part is:

```json
"TYPE":"getDistance"
```

This asks Robotino to return the distance sensor array.

---

## 11.8 Create the ROS 2 Publisher

```python
self.publisher_ = self.create_publisher(
    Float32MultiArray,
    '/robotino/distance_sensor_array',
    10
)
```

This creates a ROS 2 publisher.

The topic name is:

```text
/robotino/distance_sensor_array
```

The topic type is:

```text
std_msgs/msg/Float32MultiArray
```

---

## 11.9 Create the Timer

```python
self.timer = self.create_timer(0.1, self.timer_callback)
```

This calls `timer_callback()` every 0.1 seconds.

This gives a publishing rate of approximately:

```text
10 Hz
```

---

## 11.10 Send the HTTP GET Request

```python
response = requests.get(self.url, timeout=1.0)
```

This sends the HTTP GET request to Robotino.

The timeout prevents the program from waiting forever if the robot is not reachable.

---

## 11.11 Convert the JSON Response

```python
data = response.json()
```

This converts the Robotino JSON response into a Python dictionary.

Example:

```python
{
    "dist": [56.51, 33.29, 47.40],
    "bumpTime": 100000,
    "TYPE": "DATA"
}
```

---

## 11.12 Extract and Round the Sensor Array

```python
sensor_values = self.parse_distance_sensor_array(data)
```

The function below extracts data from the `dist` field:

```python
def parse_distance_sensor_array(self, data):

    if isinstance(data, dict) and 'dist' in data:
        distances = data['dist']

        if isinstance(distances, list):
            return [round(float(value), 2) for value in distances]

    return None
```

This function:

1. Checks that the response is a dictionary
2. Checks that the dictionary contains `dist`
3. Checks that `dist` is a list
4. Converts each value to a float
5. Rounds each value to two decimal places

Example:

```text
56.515182495117188
```

becomes:

```text
56.52
```

---

## 11.13 Publish the Sensor Array

```python
msg = Float32MultiArray()
msg.data = sensor_values
self.publisher_.publish(msg)
```

This publishes the 9 distance sensor values as one ROS 2 message.

---

## 11.14 Error Handling

```python
except requests.exceptions.RequestException as error:
    self.get_logger().error(f'Robotino request failed: {error}')
```

This catches communication errors such as:

- Wrong IP address
- Robotino not connected
- Network failure
- Robotino web interface not responding

```python
except ValueError as error:
    self.get_logger().error(f'Failed to decode JSON response: {error}')
```

This catches JSON decoding errors.

This can happen if the Robotino returns an HTML error page instead of JSON.

---

# 12. Update setup.py

In a ROS 2 Python package, `setup.py` tells ROS 2 how to install and run your Python node.

Move to the package folder:

```bash
cd ~/ros2_ws/src/robotino_distance_array
```

Open `setup.py`:

```bash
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
    description='Robotino distance sensor array publisher using FastCGI interface',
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

# 13. Update package.xml

Open `package.xml`:

```bash
cd ~/ros2_ws/src/robotino_distance_array
gedit package.xml
```

Make sure these dependencies are included:

```xml
<depend>rclpy</depend>
<depend>std_msgs</depend>
```

A simple `package.xml` can look like this:

```xml
<?xml version="1.0"?>
<package format="3">
  <name>robotino_distance_array</name>
  <version>0.0.0</version>
  <description>Robotino distance sensor array publisher using FastCGI interface</description>
  <maintainer email="student@example.com">student</maintainer>
  <license>BSD</license>

  <depend>rclpy</depend>
  <depend>std_msgs</depend>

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

# 14. Build the Workspace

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

If you open a new terminal, source the workspace again:

```bash
source ~/ros2_ws/install/setup.bash
```

---

# 15. Test the Robotino FastCGI Endpoint Manually

Before running the ROS 2 node, test the Robotino endpoint.

Use `curl`:

```bash
curl 'http://172.26.1.1/fcgi-bin/?{"TYPE":"getDistance","A":809550026}'
```

Expected response:

```json
{
  "dist": [56.51, 33.29, 47.40, 60.03, 60.47, 59.59, 59.48, 47.57, 57.13],
  "bumpTime": 100000,
  "TYPE": "DATA"
}
```

If the `curl` command does not work, open the same URL in a browser:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

---

# 16. Run the ROS 2 Node

Run the node:

```bash
ros2 run robotino_distance_array distance_sensor_array_publisher
```

Expected output:

```text
[INFO] [distance_sensor_array_publisher]: Robotino distance sensor array publisher started
[INFO] [distance_sensor_array_publisher]: Connecting to: http://172.26.1.1/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
[INFO] [distance_sensor_array_publisher]: Published distance sensor array: [56.52, 33.29, 47.41, 60.04, 60.48, 59.6, 59.49, 47.58, 57.14]
```

---

# 17. Run the Node with a Different Robotino IP Address

If your Robotino IP address is different, pass it as a ROS 2 parameter.

Example:

```bash
ros2 run robotino_distance_array distance_sensor_array_publisher --ros-args -p robotino_ip:=192.168.1.100
```

For the Robotino used in this tutorial:

```bash
ros2 run robotino_distance_array distance_sensor_array_publisher --ros-args -p robotino_ip:=172.26.1.1
```

---

# 18. Check and Echo the Published Topic

Open another terminal and source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

List all ROS 2 topics:

```bash
ros2 topic list
```

You should see:

```text
/robotino/distance_sensor_array
```

Check the topic type:

```bash
ros2 topic info /robotino/distance_sensor_array
```

Expected output:

```text
Type: std_msgs/msg/Float32MultiArray
Publisher count: 1
Subscription count: 0
```

View the published distance sensor values:

```bash
ros2 topic echo /robotino/distance_sensor_array
```

Example output:

```yaml
data:
- 56.52
- 33.29
- 47.41
- 60.04
- 60.48
- 59.6
- 59.49
- 47.58
- 57.14
---
```

Each line represents one of Robotino's nine distance sensor readings.

---

# 19. Check the Publishing Rate

Use:

```bash
ros2 topic hz /robotino/distance_sensor_array
```

Expected output should be close to:

```text
average rate: 10.0
```

This is because the timer runs every 0.1 seconds.

---

# 20. Understanding the Nine Sensor Values

The FastCGI endpoint returns:

```json
"dist": [val1, val2, ..., val9]
```

These correspond to Robotino's nine distance sensors.

Typical sensor layout:

```text
        Front

   [0]  [1]  [2]

[8]               [3]

[7]               [4]

   [6]  [5]

        Rear
```

These readings can be used for:

- Obstacle detection
- Front obstacle checking
- Side distance checking
- Wall following
- Collision avoidance
- Reactive mobile robot navigation

---

# 21. Common Errors and Fixes

## Error: No module named requests

Install the requests library:

```bash
sudo apt install python3-requests
```

---

## Error: 404 Not Found

If this endpoint gives 404:

```text
/data/distancesensorarray
```

use the FastCGI endpoint instead:

```text
/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

Test it with:

```bash
curl 'http://172.26.1.1/fcgi-bin/?{"TYPE":"getDistance","A":809550026}'
```

---

## Error: Connection refused

Check that Robotino is powered on and connected.

Ping the Robotino:

```bash
ping 172.26.1.1
```

Open the Robotino home page:

```text
http://172.26.1.1
```

---

## Error: Failed to decode JSON response

This means the response was not valid JSON.

Check the URL in the browser:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

If the browser shows an HTML page or error message, the endpoint is not responding correctly.

---

## Error: Topic does not appear

Source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

Check the node:

```bash
ros2 node list
```

Check the topic:

```bash
ros2 topic list
```

---

## Error: ros2 run cannot find the executable

Rebuild the workspace:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

Check that `setup.py` contains:

```python
entry_points={
    'console_scripts': [
        'distance_sensor_array_publisher = robotino_distance_array.distance_sensor_array_publisher:main',
    ],
},
```

---

# 22. Summary

In this tutorial, you created a ROS 2 Jazzy Python node that reads Robotino distance sensor array data from:

```text
/fcgi-bin/?{"TYPE":"getDistance","A":809550026}
```

The node extracts the distance sensor readings from:

```json
"dist": [...]
```

The values are rounded to two decimal places and published to:

```text
/robotino/distance_sensor_array
```

using:

```text
std_msgs/msg/Float32MultiArray
```

This provides a simple way to use Robotino distance sensor data inside ROS 2.

---

# 23. Real Robotics Applications

Robotino distance sensor array data can be used for:

- Obstacle avoidance
- Reactive navigation
- Wall following
- Collision avoidance
- Safety monitoring
- Autonomous mobile robot control
