# Week 3 – ROS 2 Jazzy Image File Publisher Tutorial

This tutorial shows how to create a ROS 2 Jazzy Python node that reads an image file from your computer and publishes it as a ROS 2 image topic.

Students will learn how to:

- Create a ROS 2 Python package
- Add an image file to a ROS 2 package
- Read an image file using OpenCV
- Convert an OpenCV image into a ROS 2 `sensor_msgs/msg/Image` message
- Publish the image to a ROS 2 topic
- View the published image using `rqt_image_view`

---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Understand how image topics work in ROS 2
- Read image files using OpenCV
- Publish image data using ROS 2 Python
- Use `cv_bridge` to convert OpenCV images into ROS 2 image messages
- Visualise image topics using ROS 2 tools

---

# Step 1: Install Required Packages

Open a terminal and install the required packages:

```bash
sudo apt update
sudo apt install ros-jazzy-cv-bridge
sudo apt install ros-jazzy-image-tools
sudo apt install ros-jazzy-rqt-image-view
sudo apt install python3-opencv
```

### What these packages do

- **cv_bridge** converts OpenCV images into ROS 2 image messages.
- **image_tools** provides useful ROS 2 image utilities.
- **rqt_image_view** allows you to view image topics.
- **OpenCV** is used to read and process image files.

---

# Step 2: Create a ROS 2 Python Package

This tutorial assumes that you already have a ROS 2 workspace called `ros2_ws`.

Move into the `src` folder of your existing workspace:

```bash
cd ~/ros2_ws/src
```

Create a new ROS 2 Python package:

```bash
ros2 pkg create --build-type ament_python image_publisher_pkg
```

This creates a package with the following basic structure:

```bash
image_publisher_pkg/
├── package.xml
├── setup.py
├── setup.cfg
└── image_publisher_pkg/
```

---

# Step 3: Add an Image File to the Package

Move into the package folder:

```bash
cd ~/ros2_ws/src/image_publisher_pkg
```

Create a folder called `images`:

```bash
mkdir images
```

Copy an image file into this folder.

For example, if your image is in the Downloads folder:

```bash
cp ~/Downloads/test_image.jpg ~/ros2_ws/src/image_publisher_pkg/images/test_image.jpg
```

Your package should now look like this:

```bash
image_publisher_pkg/
├── images/
│   └── test_image.jpg
├── image_publisher_pkg/
│   └── __init__.py
├── package.xml
├── setup.py
└── setup.cfg
```

The Python node will read `test_image.jpg` and publish it as a ROS 2 image topic.

---

# Step 4: Create the Python Script

Move into the Python module folder:

```bash
cd ~/ros2_ws/src/image_publisher_pkg/image_publisher_pkg
```

Create a Python file:

```bash
touch image_publisher.py
```

Open the file in gedit:

```bash
gedit image_publisher.py
```

---

# Step 5: Add the Image Publisher Code

Copy the following code into `image_publisher.py`:

```python
#!/usr/bin/env python3

import os

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2


class ImagePublisher(Node):

    def __init__(self):
        super().__init__('image_file_publisher')

        self.publisher_ = self.create_publisher(Image, 'camera/image', 10)
        self.timer = self.create_timer(1.0, self.publish_image)

        self.bridge = CvBridge()

        self.image_path = os.path.expanduser(
            '~/ros2_ws/src/image_publisher_pkg/images/test_image.jpg'
        )

        self.image = cv2.imread(self.image_path)

        if self.image is None:
            self.get_logger().error(f'Could not read image file: {self.image_path}')
        else:
            self.get_logger().info(f'Image loaded successfully: {self.image_path}')

    def publish_image(self):
        if self.image is None:
            self.get_logger().error('No image available to publish')
            return

        msg = self.bridge.cv2_to_imgmsg(self.image, encoding='bgr8')
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing image file')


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

## 1. Shebang Line

```python
#!/usr/bin/env python3
```

This line tells Ubuntu to use Python 3 when running the script directly.

Although ROS 2 usually runs the file through `ros2 run`, this line is still good practice for Python ROS 2 nodes.

---

## 2. Import the `os` Library

```python
import os
```

The `os` library is used to work with file paths.

In this tutorial, it is used to expand the `~` symbol into the full home directory path.

For example:

```bash
~/ros2_ws
```

may become:

```bash
/home/student/ros2_ws
```

This makes the image file path easier to write.

---

## 3. Import ROS 2 Python Library

```python
import rclpy
```

`rclpy` is the main Python library for ROS 2.

It allows the program to:

- Initialise ROS 2
- Create ROS 2 nodes
- Keep nodes running
- Shut down ROS 2 safely

The program uses `rclpy` in the `main()` function.

---

## 4. Import the Node Class

```python
from rclpy.node import Node
```

A ROS 2 node is an independent program that performs a specific task.

In this tutorial, the node reads an image file and publishes it to a topic.

The class `ImagePublisher` inherits from `Node`, which gives it ROS 2 node functionality.

---

## 5. Import the Image Message Type

```python
from sensor_msgs.msg import Image
```

ROS 2 sends data using message types.

Images are sent using the `Image` message type from the `sensor_msgs` package.

This message type stores image information such as:

- Width
- Height
- Encoding
- Pixel data
- Timestamp information

---

## 6. Import CvBridge

```python
from cv_bridge import CvBridge
```

OpenCV images and ROS 2 image messages use different formats.

`CvBridge` converts images between these formats.

In this tutorial, it converts an OpenCV image into a ROS 2 image message.

---

## 7. Import OpenCV

```python
import cv2
```

OpenCV is a computer vision library.

Here, OpenCV is used to read the image file from the computer using:

```python
cv2.imread(self.image_path)
```

---

## 8. Create the Image Publisher Class

```python
class ImagePublisher(Node):
```

This creates a Python class called `ImagePublisher`.

Because it inherits from `Node`, this class can create ROS 2 publishers, timers, and log messages.

---

## 9. Constructor Method

```python
def __init__(self):
```

The constructor runs automatically when the node object is created.

It is used to set up:

- The node name
- The publisher
- The timer
- The image converter
- The image file path
- The image data

---

## 10. Initialise the Node

```python
super().__init__('image_file_publisher')
```

This initialises the ROS 2 node and gives it the name:

```bash
image_file_publisher
```

You can check the node name while it is running using:

```bash
ros2 node list
```

---

## 11. Create the Publisher

```python
self.publisher_ = self.create_publisher(Image, 'camera/image', 10)
```

This creates a publisher that sends `Image` messages.

The topic name is:

```bash
/camera/image
```

The number `10` is the queue size.

The queue temporarily stores messages if subscribers cannot process them immediately.

---

## 12. Create the Timer

```python
self.timer = self.create_timer(1.0, self.publish_image)
```

This creates a timer that calls `publish_image()` every `1.0` second.

Therefore, the same image file is published once per second.

The timer removes the need to write a manual `while` loop.

---

## 13. Create the CvBridge Object

```python
self.bridge = CvBridge()
```

This creates a `CvBridge` object.

The object is stored as `self.bridge` so it can be used later in the `publish_image()` function.

---

## 14. Define the Image File Path

```python
self.image_path = os.path.expanduser(
    '~/ros2_ws/src/image_publisher_pkg/images/test_image.jpg'
)
```

This stores the location of the image file.

The expected image location is:

```bash
~/ros2_ws/src/image_publisher_pkg/images/test_image.jpg
```

If your image has a different filename, update this line.

For example:

```python
self.image_path = os.path.expanduser(
    '~/ros2_ws/src/image_publisher_pkg/images/robot.png'
)
```

---

## 15. Read the Image File

```python
self.image = cv2.imread(self.image_path)
```

This line reads the image using OpenCV.

If the image is successfully loaded, the image data is stored in:

```python
self.image
```

If the file path is wrong or the image does not exist, `cv2.imread()` returns `None`.

---

## 16. Check Whether the Image Loaded Correctly

```python
if self.image is None:
    self.get_logger().error(f'Could not read image file: {self.image_path}')
else:
    self.get_logger().info(f'Image loaded successfully: {self.image_path}')
```

This checks whether the image was loaded successfully.

If the image cannot be read, an error message is displayed.

If the image is loaded correctly, a success message is displayed.

This helps students identify file path or filename errors.

---

## 17. Image Publishing Function

```python
def publish_image(self):
```

This function is called repeatedly by the timer.

Its job is to:

- Check whether an image is available
- Convert the image into a ROS 2 message
- Publish the message to the image topic

---

## 18. Check Whether an Image Is Available

```python
if self.image is None:
    self.get_logger().error('No image available to publish')
    return
```

This prevents the node from publishing an empty image.

If the image was not loaded correctly, the function exits using `return`.

---

## 19. Convert OpenCV Image to ROS 2 Image Message

```python
msg = self.bridge.cv2_to_imgmsg(self.image, encoding='bgr8')
```

This converts the OpenCV image into a ROS 2 image message.

The encoding is set to:

```python
bgr8
```

This means:

- `b` = blue channel
- `g` = green channel
- `r` = red channel
- `8` = 8 bits per channel

OpenCV uses BGR colour order by default, so `bgr8` is suitable here.

---

## 20. Publish the Image Message

```python
self.publisher_.publish(msg)
```

This publishes the image message to:

```bash
/camera/image
```

Any ROS 2 node that subscribes to this topic can receive the image.

For example, `rqt_image_view` can display this image topic.

---

## 21. Print a Publishing Message

```python
self.get_logger().info('Publishing image file')
```

This prints a message each time the image is published.

Because the image is published once per second, the terminal output should be easy to read.

---

## 22. Main Function

```python
def main(args=None):
```

The `main()` function is the starting point of the node.

When the node is run using `ros2 run`, this function is called through the `setup.py` entry point.

---

## 23. Initialise ROS 2

```python
rclpy.init(args=args)
```

This starts the ROS 2 Python system.

It must be called before creating a ROS 2 node.

---

## 24. Create the Node Object

```python
node = ImagePublisher()
```

This creates an object of the `ImagePublisher` class.

When this object is created, the constructor runs and loads the image file.

---

## 25. Keep the Node Running

```python
rclpy.spin(node)
```

This keeps the node alive.

It allows the timer to keep calling the `publish_image()` function.

Without this line, the node would start and stop immediately.

---

## 26. Destroy the Node

```python
node.destroy_node()
```

This cleans up the node before the program exits.

---

## 27. Shut Down ROS 2

```python
rclpy.shutdown()
```

This safely shuts down the ROS 2 Python system.

---

## 28. Python Script Entry Point

```python
if __name__ == '__main__':
    main()
```

This allows the script to run the `main()` function if the file is executed directly.

---

# Step 7: Update `setup.py`

Open `setup.py`:

```bash
cd ~/ros2_ws/src/image_publisher_pkg
gedit setup.py
```

Find the `entry_points` section and update it as shown below:

```python
entry_points={
    'console_scripts': [
        'image_publisher = image_publisher_pkg.image_publisher:main',
    ],
},
```

This allows the node to be run using:

```bash
ros2 run image_publisher_pkg image_publisher
```

---

# Step 8: Build the Workspace

Move to the workspace root:

```bash
cd ~/ros2_ws
```

Build the package:

```bash
colcon build --symlink-install
```

---

# Step 9: Source the Workspace

After building, source the workspace:

```bash
source install/setup.bash
```

You need to source the workspace in every new terminal before running the node.

---

# Step 10: Run the Image Publisher Node

Run the node:

```bash
ros2 run image_publisher_pkg image_publisher
```

Expected output:

```bash
Image loaded successfully: /home/student/ros2_ws/src/image_publisher_pkg/images/test_image.jpg
Publishing image file
Publishing image file
Publishing image file
```

---

# Step 11: Check the Published Topic

Open a new terminal and source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

List all topics:

```bash
ros2 topic list
```

You should see:

```bash
/camera/image
```

Check topic information:

```bash
ros2 topic info /camera/image
```

Expected topic type:

```bash
Type: sensor_msgs/msg/Image
```

---

# Step 12: View the Published Image

Open another terminal and run:

```bash
rqt
```

Under Pluggings menu, select visualization> Image View. Click the refresh button  and from the dropdown menu, select:

```bash
/camera/image
```

You should see the image file displayed.

---

# Step 13: Change the Image File

To publish a different image, copy the new image into the `images` folder:

```bash
cp ~/Downloads/my_robot_image.png ~/ros2_ws/src/image_publisher_pkg/images/my_robot_image.png
```

Then update this line in the Python code:

```python
self.image_path = os.path.expanduser(
    '~/ros2_ws/src/image_publisher_pkg/images/my_robot_image.png'
)
```

Rebuild and source the workspace:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

Run the node again:

```bash
ros2 run image_publisher_pkg image_publisher
```

---

# Common Errors and Fixes

## Error: Image File Not Found

Check whether the image exists:

```bash
ls ~/ros2_ws/src/image_publisher_pkg/images
```

Make sure the filename in the Python code matches the actual filename exactly.

Linux filenames are case-sensitive.

For example:

```bash
test_image.jpg
```

is different from:

```bash
Test_Image.jpg
```

---

## Error: `cv_bridge` Not Found

Install `cv_bridge`:

```bash
sudo apt install ros-jazzy-cv-bridge
```

Then source ROS 2 again:

```bash
source /opt/ros/jazzy/setup.bash
```

---

## Error: OpenCV Missing

Install OpenCV:

```bash
sudo apt install python3-opencv
```

---

## Error: Topic Does Not Appear

Make sure the node is running:

```bash
ros2 node list
```

You should see:

```bash
/image_file_publisher
```

Also check that the workspace has been sourced:

```bash
source ~/ros2_ws/install/setup.bash
```

---

# Real Robotics Applications

Publishing image files is useful before working with real cameras.

It allows students to test image processing and computer vision nodes using fixed images.

This approach is commonly used for:

- Testing image processing algorithms
- Testing object detection models
- Debugging ROS 2 vision pipelines
- Publishing sample images for machine learning nodes
- Preparing for camera-based robotics applications

This tutorial prepares students for future work involving:

- ROS 2 camera nodes
- YOLO object detection
- Image subscribers
- Computer vision processing
- Autonomous robotic perception

