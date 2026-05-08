# ROS 2 Jazzy Tutorial – Robotino Camera Image Publisher Using FastCGI Interface

## Robotino FastCGI Camera Interface

This tutorial shows how to create a ROS 2 Jazzy Python node that reads camera images from the Robotino FastCGI web interface and publishes them as ROS 2 image messages.

Some Robotino examples use:

```text
/cam0
```

However, on this Robotino system, the working FastCGI camera endpoint is:

```text
/fcgi-bin/?{"TYPE":"getImage","A":1560431911}
```

The full URL is:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getImage","A":1560431911}
```

This endpoint returns a JPEG image.

---

# 1. Tutorial Overview

This tutorial creates a ROS 2 Python node that:

- Connects to the Robotino FastCGI camera interface
- Downloads JPEG images from Robotino
- Converts JPEG data into OpenCV images
- Converts OpenCV images into ROS 2 image messages
- Publishes the images to a ROS 2 image topic

The ROS 2 image topic used in this tutorial is:

```text
/robotino/camera/image_raw
```

The message type is:

```text
sensor_msgs/msg/Image
```

---

# 2. Learning Outcomes

By completing this tutorial, you will be able to:

- Create a ROS 2 Jazzy Python package
- Create a ROS 2 image publisher node
- Read camera images from Robotino
- Use the Robotino FastCGI camera endpoint
- Decode JPEG image data using OpenCV
- Convert OpenCV images into ROS 2 image messages
- Publish camera images in ROS 2
- Visualise ROS 2 image topics using rqt_image_view

---

# 3. System Overview

```text
Robotino Camera
       ↓
Robotino FastCGI Interface
       ↓
/fcgi-bin/?{"TYPE":"getImage","A":1560431911}
       ↓
Python requests library
       ↓
JPEG image data
       ↓
OpenCV image
       ↓
CvBridge
       ↓
ROS 2 Image message
       ↓
/robotino/camera/image_raw
```

---

# 4. Test the Camera Endpoint

Open the following URL in a web browser:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getImage","A":1560431911}
```

The browser should display a JPEG image from Robotino.

You can also test it using curl:

```bash
curl -v 'http://172.26.1.1/fcgi-bin/?{"TYPE":"getImage","A":1560431911}' --output robotino_cam.jpg
```

Open the image:

```bash
xdg-open robotino_cam.jpg
```

---

# 5. Install Required Packages

Install required Python and ROS 2 packages:

```bash
sudo apt update
```

Install OpenCV:

```bash
sudo apt install python3-opencv
```

Install requests:

```bash
sudo apt install python3-requests
```

Install CvBridge:

```bash
sudo apt install ros-jazzy-cv-bridge
```

Install image transport tools:

```bash
sudo apt install ros-jazzy-image-tools
sudo apt install ros-jazzy-rqt-image-view
```

---

# 6. Create a ROS 2 Workspace

If you already have a ROS 2 workspace, you can skip this section.

Create a workspace:

```bash
mkdir -p ~/ros2_ws/src
```

Move into the workspace:

```bash
cd ~/ros2_ws
```

Build once:

```bash
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 7. Create a ROS 2 Python Package

Move into the source folder:

```bash
cd ~/ros2_ws/src
```

Create a new ROS 2 Python package:

```bash
ros2 pkg create --build-type ament_python robotino_camera_publisher
```

This creates the package structure:

```text
robotino_camera_publisher/
├── package.xml
├── setup.py
├── setup.cfg
├── resource/
│   └── robotino_camera_publisher
├── test/
└── robotino_camera_publisher/
    └── __init__.py
```

---

# 8. Create the ROS 2 Camera Publisher Node

Move into the Python module folder:

```bash
cd ~/ros2_ws/src/robotino_camera_publisher/robotino_camera_publisher
```

Create the Python node file:

```bash
touch robotino_camera_publisher.py
```

Open the file:

```bash
gedit robotino_camera_publisher.py
```

---

# 9. Add the Camera Publisher Code

Copy the following code into `robotino_camera_publisher.py`:

```python
#!/usr/bin/env python3

import requests
import cv2
import numpy as np

import rclpy
from rclpy.node import Node

from sensor_msgs.msg import Image
from cv_bridge import CvBridge


class RobotinoCameraPublisher(Node):

    def __init__(self):
        super().__init__('robotino_camera_publisher')

        self.declare_parameter('robotino_ip', '172.26.1.1')
        self.declare_parameter('request_id', 1560431911)

        robotino_ip = self.get_parameter('robotino_ip').value
        request_id = self.get_parameter('request_id').value

        self.url = (
            f'http://{robotino_ip}/fcgi-bin/'
            f'?{{"TYPE":"getImage","A":{request_id}}}'
        )

        self.publisher_ = self.create_publisher(
            Image,
            '/robotino/camera/image_raw',
            10
        )

        self.bridge = CvBridge()

        self.timer = self.create_timer(0.1, self.timer_callback)

        self.get_logger().info('Robotino camera publisher started')
        self.get_logger().info(f'Connecting to: {self.url}')

    def timer_callback(self):

        try:
            response = requests.get(self.url, timeout=1.0)

            if response.status_code == requests.codes.ok:

                image_np = np.frombuffer(
                    response.content,
                    dtype=np.uint8
                )

                cv_image = cv2.imdecode(
                    image_np,
                    cv2.IMREAD_COLOR
                )

                if cv_image is None:
                    self.get_logger().warn('Failed to decode JPEG image')
                    return

                msg = self.bridge.cv2_to_imgmsg(
                    cv_image,
                    encoding='bgr8'
                )

                self.publisher_.publish(msg)

                self.get_logger().info(
                    f'Published image: {cv_image.shape}'
                )

            else:
                self.get_logger().warn(
                    f'GET request failed with status code: {response.status_code}'
                )

        except requests.exceptions.RequestException as error:
            self.get_logger().error(f'Robotino request failed: {error}')


def main(args=None):

    rclpy.init(args=args)

    node = RobotinoCameraPublisher()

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

Move into the package folder:

```bash
cd ~/ros2_ws/src/robotino_camera_publisher/robotino_camera_publisher
```

Make the file executable:

```bash
chmod +x robotino_camera_publisher.py
```

---

# 11. Code Explanation

## 11.1 Import OpenCV

```python
import cv2
```

OpenCV is used to decode JPEG image data into an image matrix.

---

## 11.2 Import NumPy

```python
import numpy as np
```

NumPy converts raw JPEG bytes into a format that OpenCV can decode.

---

## 11.3 Import ROS 2 Image Message

```python
from sensor_msgs.msg import Image
```

This imports the ROS 2 image message type.

The camera images will be published using:

```text
sensor_msgs/msg/Image
```

---

## 11.4 Import CvBridge

```python
from cv_bridge import CvBridge
```

CvBridge converts OpenCV images into ROS 2 image messages.

---

## 11.5 Create the FastCGI Camera URL

```python
self.url = (
    f'http://{robotino_ip}/fcgi-bin/'
    f'?{{"TYPE":"getImage","A":{request_id}}}'
)
```

This creates the Robotino camera URL.

The final URL becomes:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getImage","A":1560431911}
```

---

## 11.6 Download the JPEG Image

```python
response = requests.get(self.url, timeout=1.0)
```

This downloads the JPEG image from Robotino.

---

## 11.7 Convert JPEG Bytes into a NumPy Array

```python
image_np = np.frombuffer(
    response.content,
    dtype=np.uint8
)
```

This converts the JPEG byte stream into a NumPy array.

---

## 11.8 Decode the JPEG Image

```python
cv_image = cv2.imdecode(
    image_np,
    cv2.IMREAD_COLOR
)
```

This decodes the JPEG image into an OpenCV BGR image.

---

## 11.9 Convert OpenCV Image into ROS 2 Image Message

```python
msg = self.bridge.cv2_to_imgmsg(
    cv_image,
    encoding='bgr8'
)
```

This converts the OpenCV image into a ROS 2 image message.

---

## 11.10 Publish the ROS 2 Image

```python
self.publisher_.publish(msg)
```

This publishes the camera image to:

```text
/robotino/camera/image_raw
```

---

# 12. Update setup.py

Move to the package folder:

```bash
cd ~/ros2_ws/src/robotino_camera_publisher
```

Open setup.py:

```bash
gedit setup.py
```

Replace the contents with:

```python
from setuptools import find_packages, setup

package_name = 'robotino_camera_publisher'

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
    description='Robotino FastCGI camera publisher',
    license='BSD',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'robotino_camera_publisher = robotino_camera_publisher.robotino_camera_publisher:main',
        ],
    },
)
```

---

# 13. Update package.xml

Open package.xml:

```bash
gedit package.xml
```

Add the following dependencies:

```xml
<depend>rclpy</depend>
<depend>sensor_msgs</depend>
```

Example package.xml:

```xml
<?xml version="1.0"?>
<package format="3">

  <name>robotino_camera_publisher</name>
  <version>0.0.0</version>

  <description>Robotino FastCGI camera publisher</description>

  <maintainer email="student@example.com">student</maintainer>

  <license>BSD</license>

  <depend>rclpy</depend>
  <depend>sensor_msgs</depend>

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

Move to the workspace:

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

# 15. Run the ROS 2 Camera Publisher

Run the node:

```bash
ros2 run robotino_camera_publisher robotino_camera_publisher
```

Expected output:

```text
[INFO] [robotino_camera_publisher]: Robotino camera publisher started
[INFO] [robotino_camera_publisher]: Connecting to: http://172.26.1.1/fcgi-bin/?{"TYPE":"getImage","A":1560431911}
```

---

# 16. View the Published Image Topic

Open another terminal:

```bash
source ~/ros2_ws/install/setup.bash
```

List topics:

```bash
ros2 topic list
```

You should see:

```text
/robotino/camera/image_raw
```

Check the topic type:

```bash
ros2 topic info /robotino/camera/image_raw
```

Expected output:

```text
Type: sensor_msgs/msg/Image
Publisher count: 1
Subscription count: 0
```

---

# 17. Visualise the Camera Images

Run:

```bash
rqt_image_view
```

Select:

```text
/robotino/camera/image_raw
```

You should now see live Robotino camera images.

---

# 18. Check the Publishing Rate

Run:

```bash
ros2 topic hz /robotino/camera/image_raw
```

Expected output:

```text
average rate: 10.0
```

---

# 19. Common Errors and Fixes

## Error: No module named cv2

Install OpenCV:

```bash
sudo apt install python3-opencv
```

---

## Error: No module named cv_bridge

Install CvBridge:

```bash
sudo apt install ros-jazzy-cv-bridge
```

---

## Error: Failed to decode JPEG image

Check the camera URL in a browser:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getImage","A":1560431911}
```

If the browser does not display an image, Robotino is not returning valid JPEG data.

---

## Error: Connection refused

Check Robotino connectivity:

```bash
ping 172.26.1.1
```

Open the Robotino web page:

```text
http://172.26.1.1
```

---

## Error: Topic does not appear

Source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

Check nodes:

```bash
ros2 node list
```

Check topics:

```bash
ros2 topic list
```

---

# 20. Summary

In this tutorial, you created a ROS 2 Jazzy Python node that:

- Reads Robotino camera images using the FastCGI interface
- Downloads JPEG images
- Converts JPEG images into OpenCV images
- Converts OpenCV images into ROS 2 image messages
- Publishes the images to:

```text
/robotino/camera/image_raw
```

This provides a foundation for:

- Computer vision
- Object detection
- Machine learning
- SLAM
- Navigation
- Autonomous robotics
