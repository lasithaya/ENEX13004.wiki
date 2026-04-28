# Week 7 – ROS 2 Jazzy Image Publisher Tutorial

This tutorial is an updated **ROS 2 Jazzy** version of the original Image Publisher tutorial.
Students will learn how to:

- Create a ROS 2 Python package
- Publish images using `sensor_msgs/msg/Image`
- Convert OpenCV images to ROS image messages using `cv_bridge`
- View published images in ROS tools

---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Understand image topics in ROS 2
- Publish images from a webcam or image file
- Use OpenCV with ROS 2
- Visualise image topics using `rqt_image_view`

---

# Step 1: Install Required Packages

Open terminal:

```bash
sudo apt update
sudo apt install ros-jazzy-cv-bridge
sudo apt install ros-jazzy-image-tools
sudo apt install python3-opencv
```

### What these packages do

- **cv_bridge** → converts OpenCV images into ROS image messages
- **image_tools** → useful ROS image utilities
- **OpenCV** → image processing library

---

# Step 2: Create Python Package

This tutorial assumes that you already have a ROS 2 workspace called `ros2_ws`.

Move into the `src` folder of your existing workspace:

```bash
cd ~/ros2_ws/src
```

Now create a new ROS 2 Python package:

---

# Step 3: Create Python Package

```bash
ros2 pkg create --build-type ament_python image_publisher_pkg
```

This creates:

```bash
image_publisher_pkg/
├── package.xml
├── setup.py
├── setup.cfg
└── image_publisher_pkg/
```

---

# Step 4: Create Python Script

Move into package folder:

```bash
cd ~/ros2_ws/src/image_publisher_pkg/image_publisher_pkg
```

Create script:

```bash
gedit image_publisher.py
```



---

# Step 5: Add Image Publisher Code

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2


class ImagePublisher(Node):

    def __init__(self):
        super().__init__('image_publisher')

        self.publisher_ = self.create_publisher(Image, 'camera/image', 10)
        self.timer = self.create_timer(0.1, self.publish_image)

        self.bridge = CvBridge()
        self.cap = cv2.VideoCapture(0)

        self.get_logger().info("Image publisher started...")

    def publish_image(self):
        ret, frame = self.cap.read()

        if ret:
            msg = self.bridge.cv2_to_imgmsg(frame, encoding='bgr8')
            self.publisher_.publish(msg)
            self.get_logger().info("Publishing image frame")


def main(args=None):
    rclpy.init(args=args)

    node = ImagePublisher()

    rclpy.spin(node)

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# Step 6: Detailed Code Explanation

This section explains the Python code in detail so that you understand how the image publisher node works.

---

## 1. Shebang Line

```python
#!/usr/bin/env python3
```

This line tells Ubuntu to run the file using Python 3 when the script is executed directly.

Although ROS 2 normally runs the script through `ros2 run`, it is still good practice to include this line at the top of Python ROS nodes.

---

## 2. Import ROS 2 Python Library

```python
import rclpy
```

`rclpy` is the main Python client library for ROS 2.

It provides the functions needed to:

- Start a ROS 2 Python program
- Create ROS 2 nodes
- Run the node
- Shut down the node safely

The program later uses:

```python
rclpy.init()
rclpy.spin(node)
rclpy.shutdown()
```

---

## 3. Import the Node Class

```python
from rclpy.node import Node
```

In ROS 2, a node is an independent program that performs a specific task.

In this tutorial, the node is responsible for capturing images from a webcam and publishing them to a ROS 2 topic.

The class `ImagePublisher` inherits from `Node`, which means it becomes a ROS 2 node.

---

## 4. Import the Image Message Type

```python
from sensor_msgs.msg import Image
```

ROS 2 uses message types to send data between nodes.

Images are sent using the `Image` message type from the `sensor_msgs` package.

This message type stores information such as:

- Image height
- Image width
- Pixel data
- Encoding format
- Header timestamp

The topic published in this tutorial uses this message type.

---

## 5. Import CvBridge

```python
from cv_bridge import CvBridge
```

OpenCV images and ROS 2 image messages use different data formats.

`CvBridge` is used to convert between these two formats.

In this tutorial, it converts an OpenCV webcam frame into a ROS 2 image message using:

```python
self.bridge.cv2_to_imgmsg(frame, encoding='bgr8')
```

---

## 6. Import OpenCV

```python
import cv2
```

OpenCV is a computer vision library.

In this tutorial, OpenCV is used to access the webcam and capture image frames.

The function used for webcam access is:

```python
cv2.VideoCapture(0)
```

---

## 7. Create the Image Publisher Class

```python
class ImagePublisher(Node):
```

This creates a new Python class called `ImagePublisher`.

The class inherits from `Node`, so it receives ROS 2 node functionality.

This means the class can:

- Create publishers
- Create timers
- Use ROS 2 logging
- Communicate with other ROS 2 nodes

---

## 8. Constructor Method

```python
def __init__(self):
```

The constructor runs automatically when an object of the class is created.

It is used to initialise the node, publisher, timer, webcam, and image converter.

---

## 9. Initialise the ROS 2 Node

```python
super().__init__('image_publisher')
```

This line initialises the parent `Node` class.

The name of the node is:

```bash
image_publisher
```

You can see this node name later using:

```bash
ros2 node list
```

---

## 10. Create the Image Publisher

```python
self.publisher_ = self.create_publisher(Image, 'camera/image', 10)
```

This line creates a ROS 2 publisher.

The publisher sends messages of type:

```python
Image
```

The topic name is:

```bash
/camera/image
```

The number `10` is the queue size.

The queue stores messages temporarily if the subscriber cannot process them immediately.

A queue size of `10` is commonly used in simple ROS 2 examples.

---

## 11. Create a Timer

```python
self.timer = self.create_timer(0.1, self.publish_image)
```

This line creates a timer that calls the function `publish_image()` every `0.1` seconds.

This means the node attempts to publish images at approximately 10 frames per second.

The timer is important because it repeatedly runs the image publishing function without using a manual loop.

---

## 12. Create CvBridge Object

```python
self.bridge = CvBridge()
```

This creates a `CvBridge` object.

The object is stored as `self.bridge` so it can be used inside other methods of the class.

It is used later to convert the OpenCV image frame into a ROS 2 image message.

---

## 13. Open the Webcam

```python
self.cap = cv2.VideoCapture(0)
```

This line opens the default webcam.

The number `0` means the first available camera device.

On most laptops, this is the built-in webcam.

If you are using an external USB camera, it may sometimes appear as camera index `1` instead of `0`.

Example:

```python
self.cap = cv2.VideoCapture(1)
```

In VirtualBox, webcam access may require enabling USB camera passthrough.

---

## 14. Display a Startup Message

```python
self.get_logger().info("Image publisher started...")
```

This line prints a message in the terminal when the node starts.

ROS 2 logging is preferred over normal `print()` statements because it integrates with ROS debugging tools.

---

## 15. Image Publishing Function

```python
def publish_image(self):
```

This function is called repeatedly by the timer.

Its job is to:

- Capture one frame from the webcam
- Convert the frame to a ROS 2 image message
- Publish the image message

---

## 16. Read a Frame from the Camera

```python
ret, frame = self.cap.read()
```

This line captures one image frame from the webcam.

It returns two values:

```python
ret
```

`ret` is a Boolean value.

- `True` means the image was captured successfully
- `False` means the image was not captured

```python
frame
```

`frame` contains the actual image captured by OpenCV.

---

## 17. Check Whether the Frame Was Captured

```python
if ret:
```

This checks whether the camera successfully returned an image.

The image is only converted and published if `ret` is `True`.

This prevents the program from trying to publish an empty image.

---

## 18. Convert OpenCV Image to ROS 2 Image Message

```python
msg = self.bridge.cv2_to_imgmsg(frame, encoding='bgr8')
```

This line converts the OpenCV image into a ROS 2 image message.

OpenCV normally stores colour images in BGR format.

Therefore, the encoding is set to:

```python
bgr8
```

This means:

- `b` = blue channel
- `g` = green channel
- `r` = red channel
- `8` = 8 bits per colour channel

The converted message is stored in the variable `msg`.

---

## 19. Publish the Image Message

```python
self.publisher_.publish(msg)
```

This sends the image message to the topic:

```bash
/camera/image
```

Any ROS 2 node that subscribes to `/camera/image` can receive this image stream.

For example, `rqt_image_view` can subscribe to this topic and display the image.

---

## 20. Print a Publishing Message

```python
self.get_logger().info("Publishing image frame")
```

This line prints a message each time an image frame is published.

This is useful for checking whether the node is running.

However, because this message is printed many times per second, it may make the terminal very busy.

For large programs, you may reduce or remove this message.

---

## 21. Main Function

```python
def main(args=None):
```

The `main()` function is the starting point of the ROS 2 Python node.

When the node is run using `ros2 run`, this function is called through the `setup.py` entry point.

---

## 22. Initialise ROS 2

```python
rclpy.init(args=args)
```

This starts the ROS 2 Python system.

It must be called before creating and running ROS 2 nodes.

---

## 23. Create the Node Object

```python
node = ImagePublisher()
```

This creates an object of the `ImagePublisher` class.

When this object is created, the constructor runs and sets up:

- The node name
- The image publisher
- The timer
- The webcam
- The image converter

---

## 24. Keep the Node Running

```python
rclpy.spin(node)
```

This keeps the node alive.

It allows the timer callback to keep running.

Without this line, the program would start and then immediately stop.

---

## 25. Destroy the Node

```python
node.destroy_node()
```

This cleans up the node before the program exits.

It is good practice to destroy the node when it is no longer needed.

---

## 26. Shut Down ROS 2

```python
rclpy.shutdown()
```

This safely shuts down the ROS 2 Python system.

It should be called after the node has finished running.

---

## 27. Python Script Entry Point

```python
if __name__ == '__main__':
    main()
```

This checks whether the file is being run directly.

If it is, the `main()` function is executed.

This is standard Python practice and is commonly used in ROS 2 Python nodes.

---

# Step 7: Update setup.py

Open:

```bash
cd ~/ros2_ws/src/image_publisher_pkg
gedit setup.py
```

Update entry points:

```python
entry_points={
    'console_scripts': [
        'image_publisher = image_publisher_pkg.image_publisher:main',
    ],
},
```

---

# Step 8: Build Workspace

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

---

# Step 9: Source Workspace

```bash
source install/setup.bash
```

---

# Step 10: Run Node

```bash
ros2 run image_publisher_pkg image_publisher
```

Expected output:

```bash
Image publisher started...
Publishing image frame
```

---

# Step 11: Check Topics

Open another terminal:

```bash
source ~/ros2_ws/install/setup.bash
ros2 topic list
```

You should see:

```bash
/camera/image
```

Check topic type:

```bash
ros2 topic info /camera/image
```

---

# Step 12: View Image Stream

Install viewer if needed:

```bash
sudo apt install ros-jazzy-rqt-image-view
```

Run:

```bash
rqt_image_view
```

Select topic:

```bash
/camera/image
```

You should see your webcam feed.

---

# Alternative: Publish Static Image

If webcam does not work in VirtualBox, replace:

```python
self.cap = cv2.VideoCapture(0)
```

with:

```python
frame = cv2.imread('test.jpg')
```

This publishes a saved image instead.

---

# Common Errors

## Error: camera not detected

Try:

```bash
ls /dev/video*
```

---

## Error: cv_bridge not found

Install:

```bash
sudo apt install ros-jazzy-cv-bridge
```

---

## Error: OpenCV missing

Install:

```bash
sudo apt install python3-opencv
```

---

# Real Robotics Applications

Image publishers are commonly used in:

- Autonomous vehicles
- Agricultural robots
- Object detection systems
- Drone navigation
- Industrial inspection robots

This will prepare you for future tutorials involving:

- YOLO object detection
- Autonomous navigation
- Computer vision applications

