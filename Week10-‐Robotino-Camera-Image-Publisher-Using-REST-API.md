# ROS 2 Jazzy Tutorial – Robotino Camera Image Publisher Using REST API

## Robotino REST API Documentation

Official Robotino REST API documentation:

https://wiki.openrobotino.org/Rest_api.html

---

# 1. Tutorial Overview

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

1. Send an HTTP GET request to `/cam0`
2. Receive the JPEG image response
3. Decode the JPEG image using OpenCV
4. Convert the OpenCV image into a ROS 2 image message
5. Publish the image to a ROS 2 topic

The image topic will be:

```bash
/robotino/camera/image_raw
```

The ROS 2 message type will be:

```bash
sensor_msgs/msg/Image
```

---

# 2. Install Required Packages

Install the required ROS 2 and Python packages:

```bash
sudo apt update
sudo apt install python3-requests
sudo apt install python3-opencv
sudo apt install ros-jazzy-cv-bridge
sudo apt install ros-jazzy-rqt-image-view
```

---

# 3. Create a ROS 2 Python Package

Move into the ROS 2 workspace source folder:

```bash
cd ~/ros2_ws/src
```

Create a new ROS 2 Python package:

```bash
ros2 pkg create --build-type ament_python robotino_camera
```

---

# 4. Create the Camera Image Publisher Node

Move into the package folder:

```bash
cd ~/ros2_ws/src/robotino_camera/robotino_camera
```

Create the Python file:

```bash
touch camera_image_publisher.py
```

Open the file using gedit:

```bash
gedit camera_image_publisher.py
```

---

# 5. Add the Camera Image Publisher Code

Copy the following code into `camera_image_publisher.py`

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

            cv_image = cv2.imdecode(
                image_array,
                cv2.IMREAD_COLOR
            )

            if cv_image is None:
                self.get_logger().warn(
                    'Failed to decode JPEG image'
                )
                return

            ros_image_msg = self.bridge.cv2_to_imgmsg(
                cv_image,
                encoding='bgr8'
            )

            ros_image_msg.header.stamp = self.get_clock().now().to_msg()
            ros_image_msg.header.frame_id = 'robotino_camera'

            self.publisher_.publish(ros_image_msg)

            self.get_logger().info(
                'Published Robotino camera image'
            )

        except requests.exceptions.RequestException as error:
            self.get_logger().error(
                f'Robotino camera REST API request failed: {error}'
            )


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

# 6. Update `setup.py`

Open `setup.py`

```bash
cd ~/ros2_ws/src/robotino_camera
gedit setup.py
```

Replace the content with:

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

---

# 7. Update `package.xml`

Open `package.xml`

```bash
gedit package.xml
```

Add these dependencies:

```xml
<depend>rclpy</depend>
<depend>sensor_msgs</depend>
<depend>cv_bridge</depend>
```

---

# 8. Build the Workspace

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

# 9. Test the REST API Manually

For localhost:

```bash
curl -o robotino_cam0.jpg "http://127.0.0.1/cam0"
```

For a real Robotino:

```bash
curl -o robotino_cam0.jpg "http://192.168.1.100/cam0"
```

Open the image:

```bash
xdg-open robotino_cam0.jpg
```

---

# 10. Run the ROS 2 Camera Publisher Node

Run using localhost:

```bash
ros2 run robotino_camera camera_image_publisher
```

Run using Robotino IP:

```bash
ros2 run robotino_camera camera_image_publisher --ros-args -p robotino_ip:=192.168.1.100
```

Run at 10 Hz:

```bash
ros2 run robotino_camera camera_image_publisher --ros-args -p publish_rate:=10.0
```

---

# 11. Check the Published Image Topic

Open another terminal:

```bash
source ~/ros2_ws/install/setup.bash
```

List topics:

```bash
ros2 topic list
```

Expected topic:

```bash
/robotino/camera/image_raw
```

Check topic information:

```bash
ros2 topic info /robotino/camera/image_raw
```

Check publishing rate:

```bash
ros2 topic hz /robotino/camera/image_raw
```

---

# 12. View the Camera Image

Run:

```bash
rqt_image_view
```

Select the topic:

```bash
/robotino/camera/image_raw
```

You should see the Robotino camera image.

---

# 13. Optional: Echo the Image Topic

```bash
ros2 topic echo /robotino/camera/image_raw
```

However, image topics contain a large amount of pixel data, so `rqt_image_view` is recommended instead.

---

# 14. Common Errors and Fixes

## Error: No module named requests

```bash
sudo apt install python3-requests
```

## Error: No module named cv2

```bash
sudo apt install python3-opencv
```

## Error: No module named cv_bridge

```bash
sudo apt install ros-jazzy-cv-bridge
```

Source ROS 2 again:

```bash
source /opt/ros/jazzy/setup.bash
```

## Error: Camera request failed

Test manually:

```bash
curl -o robotino_cam0.jpg "http://192.168.1.100/cam0"
```

## Error: Failed to decode JPEG image

Check the content type:

```bash
curl -I "http://192.168.1.100/cam0"
```

Expected:

```bash
Content-Type: image/jpeg
```

---

# 15. Summary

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

# 16. Real Robotics Applications

Robotino camera images can be used for:

- Object detection
- Line following
- Lane detection
- Visual navigation
- Image processing
- Machine learning applications
- Robot perception