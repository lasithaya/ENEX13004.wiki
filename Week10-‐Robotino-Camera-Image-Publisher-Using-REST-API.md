ROS 2 Jazzy Tutorial – Robotino Camera Image Publisher Using REST API
Robotino REST API Documentation
Official Robotino REST API documentation:
https://wiki.openrobotino.org/Rest_api.html
---
1. Tutorial Overview
This tutorial shows how to create a ROS 2 Jazzy Python node that reads camera images from Robotino using the Robotino REST API and publishes them as a ROS 2 image topic.
The REST API endpoint used in this tutorial is:
```bash
/cam0
```
According to the Robotino REST API, this endpoint returns a camera image from `cam0`.
The response type is:
```bash
image/jpeg
```
The ROS 2 node will:
Send an HTTP GET request to `/cam0`.
Receive the JPEG image response.
Decode the JPEG image using OpenCV.
Convert the OpenCV image into a ROS 2 image message.
Publish the image to a ROS 2 topic.
The image topic will be:
```bash
/robotino/camera/image_raw
```
The ROS 2 message type will be:
```bash
sensor_msgs/msg/Image
```
---
2. Learning Outcomes
By completing this tutorial, you will be able to:
Access Robotino camera images using the REST API
Read JPEG image data from `/cam0`
Decode JPEG image bytes using OpenCV
Convert OpenCV images into ROS 2 image messages using `cv_bridge`
Publish Robotino camera images as a ROS 2 topic
View the published image using `rqt_image_view`
Test the topic using ROS 2 command-line tools
---
3. System Overview
```text
Robotino camera cam0
        ↓
Robotino REST API
        ↓
/cam0
        ↓
HTTP image/jpeg response
        ↓
Python requests library
        ↓
OpenCV JPEG decoding
        ↓
cv_bridge
        ↓
ROS 2 image topic
        ↓
/robotino/camera/image_raw
```
---
4. Install Required Packages
Install the required ROS 2 and Python packages:
```bash
sudo apt update
sudo apt install python3-requests
sudo apt install python3-opencv
sudo apt install ros-jazzy-cv-bridge
sudo apt install ros-jazzy-rqt-image-view
```
These packages are required because:
`python3-requests` sends HTTP GET requests to Robotino.
`python3-opencv` decodes JPEG images.
`ros-jazzy-cv-bridge` converts OpenCV images into ROS 2 image messages.
`ros-jazzy-rqt-image-view` allows you to view the image topic.
---
5. Create a ROS 2 Python Package
This tutorial assumes that you already have a ROS 2 workspace called:
```bash
~/ros2_ws
```
Move into the `src` folder:
```bash
cd ~/ros2_ws/src
```
Create a new ROS 2 Python package:
```bash
ros2 pkg create --build-type ament_python robotino_camera
```
This creates:
```bash
robotino_camera/
├── package.xml
├── setup.py
├── setup.cfg
└── robotino_camera/
```
---
6. Create the Camera Image Publisher Node
Move into the Python module folder:
```bash
cd ~/ros2_ws/src/robotino_camera/robotino_camera
```
Create a new Python file:
```bash
touch camera_image_publisher.py
```
Open the file using `gedit`:
```bash
gedit camera_image_publisher.py
```
---
7. Add the Camera Image Publisher Code
Copy the following code into `camera_image_publisher.py`:
```python
#!/usr/bin/env python3

import requests
import numpy as np
import cv2

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge


class RobotinoCameraPublisher(Node):

    def __init__(self):
        super().__init__('robotino_camera_publisher')

        self.declare_parameter('robotino_ip', '127.0.0.1')
        self.declare_parameter('camera_endpoint', 'cam0')
        self.declare_parameter('publish_rate', 5.0)

        robotino_ip = self.get_parameter('robotino_ip').value
        camera_endpoint = self.get_parameter('camera_endpoint').value
        publish_rate = self.get_parameter('publish_rate').value

        self.url = f'http://{robotino_ip}/{camera_endpoint}'

        self.publisher_ = self.create_publisher(
            Image,
            '/robotino/camera/image_raw',
            10
        )

        self.bridge = CvBridge()

        timer_period = 1.0 / publish_rate
        self.timer = self.create_timer(timer_period, self.timer_callback)

        self.get_logger().info('Robotino camera image publisher started')
        self.get_logger().info(f'Connecting to camera endpoint: {self.url}')
        self.get_logger().info(f'Publishing to: /robotino/camera/image_raw')

    def timer_callback(self):
        try:
            response = requests.get(
                url=self.url,
                timeout=1.0
            )

            if response.status_code != requests.codes.ok:
                self.get_logger().warn(
                    f'Camera request failed with status code: {response.status_code}'
                )
                return

            image_array = np.frombuffer(response.content, dtype=np.uint8)
            cv_image = cv2.imdecode(image_array, cv2.IMREAD_COLOR)

            if cv_image is None:
                self.get_logger().warn('Failed to decode JPEG image from Robotino camera')
                return

            ros_image_msg = self.bridge.cv2_to_imgmsg(
                cv_image,
                encoding='bgr8'
            )

            ros_image_msg.header.stamp = self.get_clock().now().to_msg()
            ros_image_msg.header.frame_id = 'robotino_camera'

            self.publisher_.publish(ros_image_msg)
            self.get_logger().info('Published Robotino camera image')

        except requests.exceptions.RequestException as error:
            self.get_logger().error(f'Robotino camera REST API request failed: {error}')


def main(args=None):
    rclpy.init(args=args)

    node = RobotinoCameraPublisher()

    rclpy.spin(node)

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```
---
8. Code Explanation
8.1 Import Requests
```python
import requests
```
The `requests` library is used to send an HTTP GET request to the Robotino REST API endpoint:
```bash
/cam0
```
---
8.2 Import NumPy and OpenCV
```python
import numpy as np
import cv2
```
The `/cam0` endpoint returns JPEG image data as bytes.
NumPy converts the raw bytes into an array:
```python
image_array = np.frombuffer(response.content, dtype=np.uint8)
```
OpenCV then decodes the JPEG array into an image:
```python
cv_image = cv2.imdecode(image_array, cv2.IMREAD_COLOR)
```
---
8.3 Import ROS 2 Libraries
```python
import rclpy
from rclpy.node import Node
```
`rclpy` is the ROS 2 Python client library.
The `Node` class is used to create a ROS 2 node.
---
8.4 Import Image Message and CvBridge
```python
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
```
`sensor_msgs/msg/Image` is the standard ROS 2 message type for raw images.
`CvBridge` converts OpenCV images into ROS 2 image messages.
---
8.5 Create the ROS 2 Node
```python
class RobotinoCameraPublisher(Node):
```
This creates the ROS 2 node class.
The node reads images from Robotino and publishes them to ROS 2.
---
8.6 Initialise the Node
```python
super().__init__('robotino_camera_publisher')
```
This gives the node the name:
```bash
/robotino_camera_publisher
```
You can check this using:
```bash
ros2 node list
```
---
8.7 Declare ROS 2 Parameters
```python
self.declare_parameter('robotino_ip', '127.0.0.1')
self.declare_parameter('camera_endpoint', 'cam0')
self.declare_parameter('publish_rate', 5.0)
```
These parameters allow you to change the Robotino IP address, camera endpoint, and publishing rate without editing the code.
The default endpoint is:
```bash
cam0
```
The default publishing rate is:
```bash
5 Hz
```
---
8.8 Create the Camera URL
```python
self.url = f'http://{robotino_ip}/{camera_endpoint}'
```
This creates the full URL for the camera endpoint.
Example:
```bash
http://127.0.0.1/cam0
```
For a real Robotino, it may look like:
```bash
http://192.168.1.100/cam0
```
---
8.9 Create the ROS 2 Image Publisher
```python
self.publisher_ = self.create_publisher(
    Image,
    '/robotino/camera/image_raw',
    10
)
```
This creates a publisher for the topic:
```bash
/robotino/camera/image_raw
```
The topic type is:
```bash
sensor_msgs/msg/Image
```
---
8.10 Create the Timer
```python
timer_period = 1.0 / publish_rate
self.timer = self.create_timer(timer_period, self.timer_callback)
```
This repeatedly calls `timer_callback()`.
If `publish_rate` is `5.0`, the node attempts to publish approximately five images per second.
---
8.11 Request the JPEG Image
```python
response = requests.get(
    url=self.url,
    timeout=1.0
)
```
This sends an HTTP GET request to the Robotino camera endpoint.
The response should contain JPEG image data.
---
8.12 Convert JPEG Bytes into a NumPy Array
```python
image_array = np.frombuffer(response.content, dtype=np.uint8)
```
The REST API response is raw JPEG bytes.
This line converts those bytes into a NumPy array that OpenCV can decode.
---
8.13 Decode the JPEG Image
```python
cv_image = cv2.imdecode(image_array, cv2.IMREAD_COLOR)
```
This decodes the JPEG data into an OpenCV colour image.
OpenCV stores colour images in BGR format.
---
8.14 Convert OpenCV Image to ROS 2 Image Message
```python
ros_image_msg = self.bridge.cv2_to_imgmsg(
    cv_image,
    encoding='bgr8'
)
```
This converts the OpenCV image into a ROS 2 image message.
The encoding is:
```bash
bgr8
```
because OpenCV stores images in Blue-Green-Red order.
---
8.15 Add Timestamp and Frame ID
```python
ros_image_msg.header.stamp = self.get_clock().now().to_msg()
ros_image_msg.header.frame_id = 'robotino_camera'
```
The timestamp records when the image was published.
The frame ID identifies the camera frame.
---
8.16 Publish the Image
```python
self.publisher_.publish(ros_image_msg)
```
This publishes the image to:
```bash
/robotino/camera/image_raw
```
---
9. Update `setup.py`
In a ROS 2 Python package, `setup.py` tells ROS 2 how to install and run the Python node.
Open `setup.py`:
```bash
cd ~/ros2_ws/src/robotino_camera
gedit setup.py
```
Replace the content of `setup.py` with the following code:
```python
from setuptools import find_packages, setup

package_name = 'robotino_camera'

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
    description='Robotino camera image publisher using REST API',
    license='BSD',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'camera_image_publisher = robotino_camera.camera_image_publisher:main',
        ],
    },
)
```
The important section is:
```python
entry_points={
    'console_scripts': [
        'camera_image_publisher = robotino_camera.camera_image_publisher:main',
    ],
},
```
This allows the node to be run using:
```bash
ros2 run robotino_camera camera_image_publisher
```
---
10. Update `package.xml`
Open `package.xml`:
```bash
gedit package.xml
```
Make sure these dependencies are included:
```xml
<depend>rclpy</depend>
<depend>sensor_msgs</depend>
<depend>cv_bridge</depend>
```
The Python libraries `requests`, `opencv`, and `numpy` are installed using Ubuntu packages.
---
11. Build the Workspace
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
12. Test the REST API Manually
Before running the ROS 2 node, test the Robotino camera endpoint.
For localhost:
```bash
curl -o robotino_cam0.jpg "http://127.0.0.1/cam0"
```
For a real Robotino:
```bash
curl -o robotino_cam0.jpg "http://192.168.1.100/cam0"
```
This should save an image called:
```bash
robotino_cam0.jpg
```
Open the image to check whether the camera response is working:
```bash
xdg-open robotino_cam0.jpg
```
---
13. Run the ROS 2 Camera Publisher Node
13.1 Run Using Localhost
```bash
ros2 run robotino_camera camera_image_publisher
```
---
13.2 Run Using Robotino IP Address
Replace the IP address with your Robotino IP address:
```bash
ros2 run robotino_camera camera_image_publisher --ros-args -p robotino_ip:=192.168.1.100
```
---
13.3 Change the Publish Rate
To publish at 10 Hz:
```bash
ros2 run robotino_camera camera_image_publisher --ros-args -p publish_rate:=10.0
```
To set both IP address and publish rate:
```bash
ros2 run robotino_camera camera_image_publisher --ros-args -p robotino_ip:=192.168.1.100 -p publish_rate:=10.0
```
---
14. Check the Published Image Topic
Open another terminal and source the workspace:
```bash
source ~/ros2_ws/install/setup.bash
```
List topics:
```bash
ros2 topic list
```
You should see:
```bash
/robotino/camera/image_raw
```
Check the topic type:
```bash
ros2 topic info /robotino/camera/image_raw
```
Expected output:
```bash
Type: sensor_msgs/msg/Image
Publisher count: 1
Subscription count: 0
```
Check the publishing rate:
```bash
ros2 topic hz /robotino/camera/image_raw
```
Expected output should be close to the selected publishing rate, such as:
```bash
average rate: 5.0
```
---
15. View the Camera Image
Run:
```bash
rqt_image_view
```
Select the topic:
```bash
/robotino/camera/image_raw
```
You should see the Robotino camera image from `cam0`.
---
16. Optional: Echo the Image Topic
You can echo the image topic using:
```bash
ros2 topic echo /robotino/camera/image_raw
```
However, image messages contain a large amount of pixel data, so the terminal output will be very long.
For image topics, it is better to use:
```bash
rqt_image_view
```
or check topic information using:
```bash
ros2 topic info /robotino/camera/image_raw
ros2 topic hz /robotino/camera/image_raw
```
---
17. Common Errors and Fixes
Error: `No module named requests`
Install requests:
```bash
sudo apt install python3-requests
```
---
Error: `No module named cv2`
Install OpenCV:
```bash
sudo apt install python3-opencv
```
---
Error: `No module named cv_bridge`
Install cv_bridge:
```bash
sudo apt install ros-jazzy-cv-bridge
```
Then source ROS 2 again:
```bash
source /opt/ros/jazzy/setup.bash
```
---
Error: Camera request failed
Check:
Robotino is powered on
Robotino REST API is running
The computer is connected to Robotino
The Robotino IP address is correct
The endpoint `/cam0` is available
Test manually:
```bash
curl -o robotino_cam0.jpg "http://192.168.1.100/cam0"
```
---
Error: Failed to decode JPEG image
This means the response may not be a valid JPEG image.
Check the REST API response manually using:
```bash
curl -I "http://192.168.1.100/cam0"
```
The response should include a content type similar to:
```bash
Content-Type: image/jpeg
```
---
Error: Topic does not appear
Make sure the workspace is sourced:
```bash
source ~/ros2_ws/install/setup.bash
```
Check nodes and topics:
```bash
ros2 node list
ros2 topic list
```
---
18. Summary
In this tutorial, you created a ROS 2 Jazzy node that reads Robotino camera images from:
```bash
/cam0
```
The endpoint returns:
```bash
image/jpeg
```
The node decodes the JPEG image and publishes it as:
```bash
/robotino/camera/image_raw
```
using:
```bash
sensor_msgs/msg/Image
```
---
19. Real Robotics Applications
Robotino camera images can be used for:
Object detection
Line following
Lane detection
Visual navigation
Image processing
Machine learning applications
Robot perception
This tutorial prepares students to combine Robotino REST API camera data with ROS 2 computer vision nodes.