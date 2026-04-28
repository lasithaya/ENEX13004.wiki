# Week 7 – ROS 2 Jazzy Lane Colour Filter Tutorial

This tutorial extends the previous **ROS 2 Jazzy HSV Filter Tutorial**.

In the previous tutorial, you created an HSV filter node inside the existing package:

```bash
image_subscriber_pkg
```

In this tutorial, you will use the **same package** again and create a **new ROS 2 node** that subscribes to the image topic, converts the image into HSV colour space, and displays the lane colour mask using OpenCV.

This tutorial is based on the original ROS 1 lane colour filter tutorial and updated for **ROS 2 Jazzy**.

---

## What This Tutorial Does

The new node will:

1. Subscribe to the image topic:

```bash
/camera/image
```

2. Convert the ROS 2 image message into an OpenCV image.

3. Convert the image from BGR colour space to HSV colour space.

4. Apply a colour filter to detect blue lane-coloured areas.

5. Display the filtered lane mask using OpenCV.

---

## System Overview

```text
Image File Publisher Node
        ↓
/camera/image
        ↓
Lane Colour Filter Node
        ↓
Convert BGR image to HSV
        ↓
Apply blue colour threshold
        ↓
Display lane colour mask
```

---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Create a new ROS 2 node inside an existing package
- Subscribe to a ROS 2 image topic
- Convert ROS image messages into OpenCV images
- Convert images from BGR to HSV colour space
- Use HSV threshold values to isolate selected colours
- Use `cv2.inRange()` to create a binary mask
- Display the filtered lane colour output

---

# Step 1: Confirm the Existing Package

This tutorial uses the same package from the previous image subscriber and HSV filter tutorials:

```bash
image_subscriber_pkg
```

Check that the package exists:

```bash
ls ~/ros2_ws/src/image_subscriber_pkg
```

You should see:

```bash
package.xml
setup.py
setup.cfg
image_subscriber_pkg
```

---

# Step 2: Install Required Packages

Install the required packages if they are not already installed:

```bash
sudo apt update
sudo apt install ros-jazzy-cv-bridge
sudo apt install python3-opencv
sudo apt install python3-numpy
```

These packages are required because:

- `cv_bridge` converts ROS 2 image messages into OpenCV images.
- `python3-opencv` provides OpenCV image processing functions.
- `python3-numpy` is used to create HSV lower and upper threshold arrays.

---

# Step 3: Create a New Lane Colour Filter Node

Move into the Python module folder of the existing package:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg/image_subscriber_pkg
```

Create a new Python file:

```bash
touch lane_colour_filter.py
```

Open the file using `gedit`:

```bash
gedit lane_colour_filter.py
```

---

# Step 4: Add the Lane Colour Filter Code

Copy the following code into `lane_colour_filter.py`:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2
import numpy as np


class LaneColourFilter(Node):

    def __init__(self):
        super().__init__('lane_colour_filter')

        self.subscription = self.create_subscription(
            Image,
            '/camera/image',
            self.image_callback,
            10
        )

        self.bridge = CvBridge()

        self.get_logger().info('Lane colour filter node started...')

    def image_callback(self, msg):
        try:
            original_image = self.bridge.imgmsg_to_cv2(
                msg,
                desired_encoding='bgr8'
            )

            filtered_image = self.blue_lane_filter(original_image)

            cv2.imshow('Original Image', original_image)
            cv2.imshow('Blue Lane Colour Filter', filtered_image)
            cv2.waitKey(1)

            self.get_logger().info('Lane colour filter applied')

        except Exception as e:
            self.get_logger().error(f'Error processing image: {e}')

    def blue_lane_filter(self, image):
        hsv_image = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)

        lower_blue = np.array([60, 40, 40])
        upper_blue = np.array([150, 255, 255])

        mask = cv2.inRange(hsv_image, lower_blue, upper_blue)

        return mask


def main(args=None):
    rclpy.init(args=args)

    node = LaneColourFilter()

    rclpy.spin(node)

    cv2.destroyAllWindows()

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# Step 5: Detailed Code Explanation

## 1. Import ROS 2 Python Library

```python
import rclpy
```

`rclpy` is the main Python client library for ROS 2.

It is used to initialise ROS 2, run the node, and shut down ROS 2 safely.

---

## 2. Import the Node Class

```python
from rclpy.node import Node
```

The `Node` class allows us to create a ROS 2 node.

In this tutorial, the node is called:

```bash
/lane_colour_filter
```

---

## 3. Import the Image Message Type

```python
from sensor_msgs.msg import Image
```

This imports the ROS 2 image message type.

The node subscribes to an image topic that publishes messages of type:

```bash
sensor_msgs/msg/Image
```

---

## 4. Import CvBridge

```python
from cv_bridge import CvBridge
```

`CvBridge` converts ROS 2 image messages into OpenCV images.

This is required because OpenCV cannot directly process ROS 2 image messages.

---

## 5. Import OpenCV

```python
import cv2
```

OpenCV is used for image processing.

In this tutorial, OpenCV is used to:

- Convert BGR images to HSV
- Apply a colour threshold
- Display image windows

---

## 6. Import NumPy

```python
import numpy as np
```

NumPy is used to create arrays for the lower and upper HSV threshold values.

For example:

```python
lower_blue = np.array([60, 40, 40])
upper_blue = np.array([150, 255, 255])
```

---

## 7. Create the Lane Colour Filter Class

```python
class LaneColourFilter(Node):
```

This creates a Python class called `LaneColourFilter`.

It inherits from `Node`, so it becomes a ROS 2 node.

---

## 8. Initialise the Node

```python
super().__init__('lane_colour_filter')
```

This gives the node the name:

```bash
lane_colour_filter
```

You can check the node while it is running using:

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

This creates a subscriber that listens to:

```bash
/camera/image
```

When a new image arrives, ROS 2 automatically calls:

```python
self.image_callback
```

The value `10` is the queue size.

---

## 10. Create CvBridge Object

```python
self.bridge = CvBridge()
```

This creates the conversion object used to convert ROS 2 image messages into OpenCV images.

---

## 11. Image Callback Function

```python
def image_callback(self, msg):
```

This function runs every time a new image message is received from `/camera/image`.

---

## 12. Convert ROS 2 Image to OpenCV Image

```python
original_image = self.bridge.imgmsg_to_cv2(
    msg,
    desired_encoding='bgr8'
)
```

This converts the incoming ROS 2 image message into an OpenCV image.

The encoding `bgr8` is used because OpenCV normally stores colour images in BGR order.

BGR means:

- Blue
- Green
- Red

---

## 13. Apply the Blue Lane Filter

```python
filtered_image = self.blue_lane_filter(original_image)
```

This sends the original image to the `blue_lane_filter()` function.

The returned result is a binary mask showing the detected blue lane-coloured areas.

---

## 14. Display the Original and Filtered Images

```python
cv2.imshow('Original Image', original_image)
cv2.imshow('Blue Lane Colour Filter', filtered_image)
cv2.waitKey(1)
```

The first window shows the original image.

The second window shows the filtered image.

The filtered image is a black-and-white mask:

- White pixels represent detected blue regions.
- Black pixels represent areas outside the selected colour range.

`cv2.waitKey(1)` keeps the OpenCV windows responsive.

---

## 15. Create the Blue Lane Filter Function

```python
def blue_lane_filter(self, image):
```

This function performs the colour filtering.

It receives an OpenCV image and returns a binary mask.

---

## 16. Convert BGR to HSV

```python
hsv_image = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)
```

This converts the image from BGR colour space to HSV colour space.

HSV is useful for colour filtering because it separates colour information from brightness.

---

## 17. Define the Blue Colour Range

```python
lower_blue = np.array([60, 40, 40])
upper_blue = np.array([150, 255, 255])
```

These two arrays define the lower and upper HSV limits for detecting blue regions.

Each array has three values:

```text
[Hue, Saturation, Value]
```

For the lower limit:

```python
[60, 40, 40]
```

For the upper limit:

```python
[150, 255, 255]
```

This means the filter keeps pixels that fall inside this HSV range.

---

## 18. Important Note About OpenCV Hue Range

In normal HSV colour theory, hue is often represented from 0 to 360 degrees.

However, OpenCV represents hue from 0 to 180.

Therefore, a blue colour range that may be described as approximately 120 to 300 degrees in normal HSV is represented approximately as 60 to 150 in OpenCV.

The image below from the original tutorial shows the hue colour scale.

![HSV hue colour range](https://camo.githubusercontent.com/10f8fb4e46e67b3436d1091f4cdcc648a753c5ff9796de13423fc2dedc5911a7/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f6d61782f3336302f312a6a36696a795638747878526c376c533966766a366d772e706e67)

The saturation and value limits often need to be adjusted experimentally depending on lighting conditions and image quality.

---

## 19. Create the Binary Mask

```python
mask = cv2.inRange(hsv_image, lower_blue, upper_blue)
```

This line creates a binary mask.

Pixels inside the selected blue HSV range become white.

Pixels outside the selected range become black.

This is the main lane colour filtering step.

The image below from the original tutorial shows an example lane colour filtering output. White pixels represent the detected lane-coloured regions, and black pixels represent the background.

![Filtered lane colour mask](https://camo.githubusercontent.com/f5acccc600197ba6be92a0266bae4d589a202f7d22e9cdc51e9947c8b2a40816/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f6d61782f3332302f312a7177546f777875765562595158794f5a6751566a52772e706e67)

---

## 20. Return the Mask

```python
return mask
```

This returns the filtered binary image to the callback function.

---

# Step 6: Update `setup.py`

Because this tutorial uses the same package, you only need to add a new entry point for the lane colour filter node.

Open `setup.py`:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg
gedit setup.py
```

Find the `entry_points` section.

Update it so it includes the previous nodes and the new lane colour filter node:

```python
entry_points={
    'console_scripts': [
        'image_subscriber = image_subscriber_pkg.image_subscriber:main',
        'hsv_filter = image_subscriber_pkg.hsv_filter:main',
        'lane_colour_filter = image_subscriber_pkg.lane_colour_filter:main',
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

You must source the workspace in every new terminal before running ROS 2 nodes.

---

# Step 9: Run the Image Publisher Node

The lane colour filter node needs an image topic to subscribe to.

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

# Step 10: Run the Lane Colour Filter Node

Open Terminal 2 and run:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_subscriber_pkg lane_colour_filter
```

Expected output:

```bash
Lane colour filter node started...
Lane colour filter applied
```

Two OpenCV windows should appear:

```bash
Original Image
Blue Lane Colour Filter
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
/lane_colour_filter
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

# Step 12: Adjusting the Colour Filter

The HSV values in this tutorial are:

```python
lower_blue = np.array([60, 40, 40])
upper_blue = np.array([150, 255, 255])
```

These values may not work perfectly for every image.

If the lane is not detected correctly, adjust the values.

For example, to make the blue hue range narrower:

```python
lower_blue = np.array([90, 80, 80])
upper_blue = np.array([130, 255, 255])
```

If the image is dark, try lowering the value threshold:

```python
lower_blue = np.array([60, 40, 20])
```

If the image has weak colour saturation, try lowering the saturation threshold:

```python
lower_blue = np.array([60, 20, 40])
```

After changing the code, rebuild and source the workspace:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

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

If `/camera/image` is missing, the publisher node is not running or the workspace has not been sourced.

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

## Error: `numpy` not found

Install NumPy:

```bash
sudo apt install python3-numpy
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
'lane_colour_filter = image_subscriber_pkg.lane_colour_filter:main',
```

Then rebuild:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

# Step 14: Summary

In this tutorial, you created a new ROS 2 lane colour filter node inside the existing `image_subscriber_pkg` package.

The node:

- Subscribes to `/camera/image`
- Converts ROS 2 image messages into OpenCV images
- Converts BGR images into HSV images
- Applies a blue HSV colour range
- Creates a binary mask using `cv2.inRange()`
- Displays the filtered lane-colour result

This tutorial prepares students for future lane detection and autonomous driving tasks.

---

# Real Robotics Applications

Lane colour filtering is useful in robotics applications such as:

- Autonomous lane following
- Mobile robot navigation
- Road marking detection
- Line-following robots
- Vision-based control systems

This method is simple but powerful for understanding how colour-based image filtering works in robotic perception.
