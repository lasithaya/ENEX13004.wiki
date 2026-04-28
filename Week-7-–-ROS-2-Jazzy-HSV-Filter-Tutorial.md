# Week 7 – ROS 2 Jazzy HSV Filter Tutorial

This tutorial extends the previous **ROS 2 Jazzy Image Subscriber Tutorial**.

In the previous tutorial, you created an image subscriber node inside this package:

```bash
image_subscriber_pkg
```

In this tutorial, you will use the **same package** but create a **new ROS 2 node** that subscribes to the image topic, converts the image into HSV colour space, and displays the HSV image using OpenCV.

This tutorial is based on the original ROS 1 HSV filter tutorial and updated for **ROS 2 Jazzy**.

---

## What is HSV?

HSV stands for:

- **H** – Hue
- **S** – Saturation
- **V** – Value

In normal colour images, OpenCV usually works with the BGR colour format.

However, for colour filtering tasks, HSV is often easier to use because the colour information is separated from brightness.

For example, a blue object may look light blue or dark blue depending on lighting. In HSV colour space, the hue value can still represent the blue colour more consistently.

This is useful in robotics applications such as:

- Lane detection
- Object colour detection
- Ball tracking
- Line following
- Vision-based navigation

---

## System Overview

The system flow is:

```text
Image File Publisher Node
        ↓
/camera/image
        ↓
HSV Filter Subscriber Node
        ↓
Convert BGR image to HSV image
        ↓
Display HSV image using OpenCV
```

---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Extend an existing ROS 2 package
- Create an additional ROS 2 Python node in the same package
- Subscribe to a ROS 2 image topic
- Convert ROS 2 image messages into OpenCV images
- Convert BGR images into HSV colour space
- Display processed images using OpenCV

---

# Step 1: Confirm the Previous Package Exists

This tutorial uses the same package from the previous image subscriber tutorial:

```bash
image_subscriber_pkg
```

Check that the package exists:

```bash
ls ~/ros2_ws/src/image_subscriber_pkg
```

You should see files such as:

```bash
package.xml
setup.py
setup.cfg
image_subscriber_pkg
```

---

# Step 2: Confirm Required Packages Are Installed

Install the required packages if you have not already installed them:

```bash
sudo apt update
sudo apt install ros-jazzy-cv-bridge
sudo apt install python3-opencv
```

These packages are required because:

- `cv_bridge` converts ROS 2 image messages into OpenCV images.
- `python3-opencv` provides the OpenCV functions used for image processing.

---

# Step 3: Create a New HSV Filter Node

Move into the Python module folder of the existing package:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg/image_subscriber_pkg
```

Create a new Python file:

```bash
touch hsv_filter.py
```

Open the file using `gedit`:

```bash
gedit hsv_filter.py
```

---

# Step 4: Add the HSV Filter Code

Copy the following code into `hsv_filter.py`:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2


class HSVFilter(Node):

    def __init__(self):
        super().__init__('hsv_filter')

        self.subscription = self.create_subscription(
            Image,
            '/camera/image',
            self.image_callback,
            10
        )

        self.bridge = CvBridge()

        self.get_logger().info('HSV filter node started...')

    def image_callback(self, msg):
        try:
            original_image = self.bridge.imgmsg_to_cv2(
                msg,
                desired_encoding='bgr8'
            )

            hsv_image = cv2.cvtColor(original_image, cv2.COLOR_BGR2HSV)

            cv2.imshow('Original Image', original_image)
            cv2.imshow('HSV Image', hsv_image)
            cv2.waitKey(1)

            self.get_logger().info('Image converted to HSV')

        except Exception as e:
            self.get_logger().error(f'Error processing image: {e}')


def main(args=None):
    rclpy.init(args=args)

    node = HSVFilter()

    rclpy.spin(node)

    cv2.destroyAllWindows()

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# Step 5: Detailed Code Explanation

## 1. Shebang Line

```python
#!/usr/bin/env python3
```

This tells Ubuntu to run the script using Python 3.

---

## 2. Import ROS 2 Python Library

```python
import rclpy
```

`rclpy` is the main Python library for ROS 2.

It is used to:

- Start ROS 2
- Create nodes
- Keep the node running
- Shut down ROS 2 safely

---

## 3. Import the Node Class

```python
from rclpy.node import Node
```

The `Node` class is used to create ROS 2 nodes.

In this tutorial, the node is called:

```bash
/hsv_filter
```

---

## 4. Import the Image Message Type

```python
from sensor_msgs.msg import Image
```

The HSV filter node subscribes to an image topic.

The image topic uses this message type:

```bash
sensor_msgs/msg/Image
```

The subscriber must use the same message type as the image publisher.

---

## 5. Import CvBridge

```python
from cv_bridge import CvBridge
```

`CvBridge` is used to convert ROS 2 image messages into OpenCV images.

The conversion used in this tutorial is:

```python
imgmsg_to_cv2()
```

---

## 6. Import OpenCV

```python
import cv2
```

OpenCV is used for image processing.

In this tutorial, OpenCV is used to:

- Convert the image from BGR to HSV
- Display the original image
- Display the HSV image

---

## 7. Create the HSV Filter Class

```python
class HSVFilter(Node):
```

This creates a Python class called `HSVFilter`.

The class inherits from `Node`, which means it becomes a ROS 2 node.

---

## 8. Initialise the Node

```python
super().__init__('hsv_filter')
```

This initialises the ROS 2 node and gives it the name:

```bash
hsv_filter
```

You can check this while the node is running using:

```bash
ros2 node list
```

---

## 9. Create the Image Subscriber

```python
self.subscription = self.create_subscription(
    Image,
    '/camera/image',
    self.image_callback,
    10
)
```

This creates a subscriber that listens to the topic:

```bash
/camera/image
```

The subscriber expects messages of type:

```bash
sensor_msgs/msg/Image
```

When a new image is received, ROS 2 automatically calls:

```python
self.image_callback
```

The value `10` is the queue size.

---

## 10. Create the CvBridge Object

```python
self.bridge = CvBridge()
```

This creates the object used to convert ROS 2 image messages into OpenCV format.

---

## 11. Print Startup Message

```python
self.get_logger().info('HSV filter node started...')
```

This prints a message in the terminal when the node starts.

---

## 12. Callback Function

```python
def image_callback(self, msg):
```

This function runs every time a new image is received from `/camera/image`.

The received image message is stored in the variable:

```python
msg
```

---

## 13. Convert ROS 2 Image to OpenCV Image

```python
original_image = self.bridge.imgmsg_to_cv2(
    msg,
    desired_encoding='bgr8'
)
```

This converts the ROS 2 image message into an OpenCV image.

The encoding `bgr8` is used because OpenCV stores colour images in BGR format.

---

## 14. Convert BGR Image to HSV Image

```python
hsv_image = cv2.cvtColor(original_image, cv2.COLOR_BGR2HSV)
```

This is the main image processing step.

It converts the original BGR image into HSV colour space.

The function used is:

```python
cv2.cvtColor()
```

The conversion code is:

```python
cv2.COLOR_BGR2HSV
```

After this step, the image is represented using hue, saturation, and value instead of blue, green, and red channels.

---

## 15. Display the Original Image

```python
cv2.imshow('Original Image', original_image)
```

This opens a window showing the original image received from the publisher.

---

## 16. Display the HSV Image

```python
cv2.imshow('HSV Image', hsv_image)
```

This opens another window showing the HSV version of the image.

The HSV image may look different from the normal colour image because the pixel values now represent hue, saturation, and value.

---

## 17. Refresh the OpenCV Windows

```python
cv2.waitKey(1)
```

This keeps the OpenCV image windows responsive and updates them when a new image is received.

Without this line, the image window may not display correctly.

---

## 18. Error Handling

```python
except Exception as e:
    self.get_logger().error(f'Error processing image: {e}')
```

This catches errors during image conversion or display.

If something goes wrong, an error message is printed instead of crashing the program immediately.

---

## 19. Main Function

```python
def main(args=None):
```

This is the starting point of the ROS 2 node.

---

## 20. Initialise ROS 2

```python
rclpy.init(args=args)
```

This starts the ROS 2 Python system.

---

## 21. Create the Node Object

```python
node = HSVFilter()
```

This creates an object of the `HSVFilter` class.

When this happens, the subscriber is created and the node starts listening to `/camera/image`.

---

## 22. Keep the Node Running

```python
rclpy.spin(node)
```

This keeps the node alive so it can continue receiving images.

---

## 23. Close OpenCV Windows

```python
cv2.destroyAllWindows()
```

This closes any OpenCV windows when the node stops.

---

## 24. Destroy the Node and Shut Down ROS 2

```python
node.destroy_node()
rclpy.shutdown()
```

These lines clean up the node and safely shut down ROS 2.

---

# Step 6: Update `setup.py`

Because this tutorial uses the same package, you only need to add a new entry point for the new HSV filter node.

Open `setup.py`:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg
gedit setup.py
```

Find the `entry_points` section.

Update it so it includes both the previous image subscriber node and the new HSV filter node:

```python
entry_points={
    'console_scripts': [
        'image_subscriber = image_subscriber_pkg.image_subscriber:main',
        'hsv_filter = image_subscriber_pkg.hsv_filter:main',
    ],
},
```

Save the file and close `gedit`.

---

# Step 7: Build the Workspace

Move to the workspace root:

```bash
cd ~/ros2_ws
```

Build the workspace:

```bash
colcon build --symlink-install
```

---

# Step 8: Source the Workspace

After building, source the workspace:

```bash
source install/setup.bash
```

You must source the workspace in each new terminal before running ROS 2 nodes.

---

# Step 9: Run the Image Publisher Node

This HSV filter node needs an image topic to subscribe to.

Open Terminal 1 and run the image file publisher from the previous tutorial:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_publisher_pkg image_publisher
```

Expected output:

```bash
Image loaded successfully
Publishing image file
```

---

# Step 10: Run the HSV Filter Node

Open Terminal 2 and run:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_subscriber_pkg hsv_filter
```

Expected output:

```bash
HSV filter node started...
Image converted to HSV
```

Two OpenCV windows should appear:

```bash
Original Image
HSV Image
```

---

# Step 11: Check ROS 2 Nodes and Topics

Open another terminal and source the workspace:

```bash
source ~/ros2_ws/install/setup.bash
```

Check running nodes:

```bash
ros2 node list
```

Expected nodes:

```bash
/image_file_publisher
/hsv_filter
```

Check topics:

```bash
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

Expected type:

```bash
Type: sensor_msgs/msg/Image
```

---

# Step 12: Understanding the Difference from the Previous Tutorial

In the previous image subscriber tutorial, the node only received and displayed the image.

In this tutorial, the node adds an image processing step:

```python
hsv_image = cv2.cvtColor(original_image, cv2.COLOR_BGR2HSV)
```

This means the new node does more than subscribe. It processes the image before displaying it.

---

# Step 13: Common Errors and Fixes

## Error: No image appears

Make sure the image publisher node is running first:

```bash
ros2 node list
```

You should see:

```bash
/image_file_publisher
```

---

## Error: `/camera/image` topic not found

Run:

```bash
ros2 topic list
```

If `/camera/image` is missing, the publisher node is not running or the workspace was not sourced.

---

## Error: `cv_bridge` not found

Install it:

```bash
sudo apt install ros-jazzy-cv-bridge
```

Then source ROS 2:

```bash
source /opt/ros/jazzy/setup.bash
```

---

## Error: OpenCV window does not show

If using VirtualBox, check:

- Display settings
- 3D acceleration
- Video memory

Also make sure you are running the command from a graphical Ubuntu desktop session.

---

## Error: `No executable found`

This usually means `setup.py` was not updated correctly or the workspace was not rebuilt.

Check that `setup.py` includes:

```python
'hsv_filter = image_subscriber_pkg.hsv_filter:main',
```

Then rebuild:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

# Step 14: Summary

In this tutorial, you created a new ROS 2 node in the existing `image_subscriber_pkg` package.

The new node:

- Subscribes to `/camera/image`
- Converts ROS 2 image messages into OpenCV images
- Converts BGR images into HSV colour space
- Displays both the original image and HSV image

This prepares students for later computer vision tasks such as colour filtering, lane detection, and object tracking.

---

# Real Robotics Applications

HSV filtering is commonly used in robotics for:

- Detecting coloured lane markings
- Tracking coloured objects
- Detecting balls or markers
- Filtering objects under changing lighting conditions
- Pre-processing images before object detection

This tutorial is an important step toward more advanced ROS 2 computer vision applications.
