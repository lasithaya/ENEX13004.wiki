# Week 7 – ROS 2 Jazzy Image Subscriber Tutorial

This tutorial is a continuation of the previous **ROS 2 Image File Publisher Tutorial**.

In the previous tutorial, you created a node that publishes an image file to the topic:

```bash
/camera/image
```

In this tutorial, you will create a new ROS 2 node that subscribes to that image topic, receives the image, converts it back into an OpenCV image, and displays it.

This tutorial is based on the original ROS 1 image subscriber tutorial but updated for **ROS 2 Jazzy**.

---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Create a ROS 2 subscriber node
- Subscribe to image topics
- Convert ROS 2 image messages into OpenCV format
- Display images using OpenCV
- Understand publisher-subscriber communication in ROS 2

---

# System Overview

The communication flow in this tutorial is:

```text
Image File → Image Publisher Node → /camera/image → Image Subscriber Node → OpenCV Display Window
```

---

# Step 1: Install Required Packages

```bash
sudo apt update
sudo apt install ros-jazzy-cv-bridge
sudo apt install python3-opencv
```

### Why these packages are required

- **cv_bridge** → converts ROS image messages into OpenCV images
- **OpenCV** → displays received images

---

# Step 2: Create a New ROS 2 Package

Move into your workspace source folder:

```bash
cd ~/ros2_ws/src
```

Create a new package:

```bash
ros2 pkg create --build-type ament_python image_subscriber_pkg
```

This creates:

```bash
image_subscriber_pkg/
├── package.xml
├── setup.py
├── setup.cfg
└── image_subscriber_pkg/
```

---

# Step 3: Create Python Script

Move into the Python package folder:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg/image_subscriber_pkg
```

Create the subscriber file:

```bash
touch image_subscriber.py
```

Open the file:

```bash
gedit image_subscriber.py
```

---

# Step 4: Add Image Subscriber Code

Copy the following code into `image_subscriber.py`:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2


class ImageSubscriber(Node):

    def __init__(self):
        super().__init__('image_subscriber')

        self.subscription = self.create_subscription(
            Image,
            '/camera/image',
            self.image_callback,
            10
        )

        self.bridge = CvBridge()

        self.get_logger().info('Image subscriber started...')


    def image_callback(self, msg):
        self.get_logger().info('Image received')

        try:
            cv_image = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')

            cv2.imshow('ROS2 Image Subscriber Window', cv_image)
            cv2.waitKey(1)

        except Exception as e:
            self.get_logger().error(f'Error processing image: {e}')


def main(args=None):
    rclpy.init(args=args)

    node = ImageSubscriber()

    rclpy.spin(node)

    cv2.destroyAllWindows()

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# Step 5: Detailed Code Explanation

## 1. Import ROS 2 Library

```python
import rclpy
```

This imports the ROS 2 Python library used to initialise and run ROS nodes.

---

## 2. Import Node Class

```python
from rclpy.node import Node
```

This allows us to create a ROS 2 node.

---

## 3. Import Image Message Type

```python
from sensor_msgs.msg import Image
```

This imports the ROS message type used for image communication.

The subscriber must use the same message type as the publisher.

---

## 4. Import CvBridge

```python
from cv_bridge import CvBridge
```

This converts ROS image messages into OpenCV images.

Publisher tutorial used:

```python
cv2_to_imgmsg()
```

Subscriber tutorial uses:

```python
imgmsg_to_cv2()
```

---

## 5. Import OpenCV

```python
import cv2
```

OpenCV is used to display the received image.

---

## 6. Create Subscriber Class

```python
class ImageSubscriber(Node):
```

This creates a ROS 2 subscriber node.

---

## 7. Initialise Node

```python
super().__init__('image_subscriber')
```

This creates the ROS 2 node named:

```bash
/image_subscriber
```

---

## 8. Create Subscription

```python
self.subscription = self.create_subscription(
    Image,
    '/camera/image',
    self.image_callback,
    10
)
```

This subscribes to:

```bash
/camera/image
```

Whenever a new image is published, ROS automatically calls:

```python
self.image_callback
```

---

## 9. Create CvBridge Object

```python
self.bridge = CvBridge()
```

This creates the conversion tool.

---

## 10. Callback Function

```python
def image_callback(self, msg):
```

This function runs every time a new image message arrives.

---

## 11. Convert ROS Image to OpenCV Image

```python
cv_image = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
```

This converts the incoming ROS image into OpenCV format.

---

## 12. Display the Image

```python
cv2.imshow('ROS2 Image Subscriber Window', cv_image)
```

This opens a window and displays the received image.

---

## 13. Keep Window Updating

```python
cv2.waitKey(1)
```

This refreshes the OpenCV display window.

---

## 14. Main Function

The main function:

- Starts ROS 2
n- Creates the subscriber node
- Keeps the node running
- Shuts down safely

---

# Step 6: Update setup.py

Open:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg
gedit setup.py
```

Update:

```python
entry_points={
    'console_scripts': [
        'image_subscriber = image_subscriber_pkg.image_subscriber:main',
    ],
},
```

---

# Step 7: Build Workspace

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

---

# Step 8: Source Workspace

```bash
source install/setup.bash
```

---

# Step 9: Run Publisher Node First

Open terminal 1:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_publisher_pkg image_publisher
```

Expected output:

```bash
Publishing image file
```

---

# Step 10: Run Subscriber Node

Open terminal 2:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_subscriber_pkg image_subscriber
```

Expected output:

```bash
Image subscriber started...
Image received
```

An OpenCV window should appear showing the image.

---

# Step 11: Verify ROS Topics

Check active topics:

```bash
ros2 topic list
```

You should see:

```bash
/camera/image
```

Check nodes:

```bash
ros2 node list
```

Expected:

```bash
/image_file_publisher
/image_subscriber
```

---

# Common Errors

## Error: No image received

Check whether publisher is running:

```bash
ros2 node list
```

---

## Error: OpenCV window not showing

If using VirtualBox:

- Enable 3D acceleration
- Increase video memory

---

## Error: cv_bridge not found

Install:

```bash
sudo apt install ros-jazzy-cv-bridge
```

---

# Publisher vs Subscriber Flow

```text
Publisher:
Image File → ROS Image Message → Topic

Subscriber:
Topic → ROS Image Message → OpenCV Image → Display Window
```

---

# Real Robotics Applications

Image subscribers are commonly used in:

- Autonomous vehicles
- Agricultural robots
- Object detection systems
- Face detection systems
- Drone vision systems
- Robot inspection systems

This tutorial prepares students for future ROS 2 vision tasks such as:

- YOLO object detection
- Image processing
- Camera integration
- Autonomous robot perception

