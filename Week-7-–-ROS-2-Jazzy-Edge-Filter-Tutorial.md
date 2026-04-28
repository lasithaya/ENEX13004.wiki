# Week 7 – ROS 2 Jazzy Edge Filter Tutorial

This tutorial extends the previous **ROS 2 Jazzy Lane Colour Filter Tutorial**.

In the previous tutorial, you created a lane colour filter node inside the existing package:

```bash
image_subscriber_pkg
```

In this tutorial, you will use the **same package** again and create a **new ROS 2 node** that subscribes to the image topic, filters the lane colour, and then detects lane edges using the Canny edge detector.

This tutorial is based on the original ROS 1 edge filter tutorial and updated for **ROS 2 Jazzy**.

---

## What This Tutorial Does

The new node will:

1. Subscribe to the image topic:

```bash
/camera/image
```

2. Convert the ROS 2 image message into an OpenCV image.

3. Convert the image from BGR colour space to HSV colour space.

4. Apply a blue lane colour filter.

5. Apply the Canny edge detector.

6. Display the detected lane edges.

---

## Example Edge Filter Output

The image below is from the original tutorial and shows a sample edge detection output.

![Edge filter output](https://camo.githubusercontent.com/9bc33313135dd4d76807cca62bbee365f049ef0a9e11228ceb54419a257354b0/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f6d61782f3332302f312a6652395841693962573268494d694b375a714b4364772e706e67)

White pixels represent detected edges. Black pixels represent areas where no strong edge was detected.

---

## System Overview

```text
Image File Publisher Node
        ↓
/camera/image
        ↓
Edge Filter Node
        ↓
Convert BGR image to HSV
        ↓
Apply blue colour threshold
        ↓
Apply Canny edge detection
        ↓
Display lane edges
```

---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Create a new ROS 2 node inside an existing package
- Subscribe to a ROS 2 image topic
- Convert ROS 2 image messages into OpenCV images
- Apply HSV colour filtering
- Use `cv2.Canny()` for edge detection
- Display edge detection output using OpenCV
- Understand how lane colour filtering and edge detection can be combined

---

# Step 1: Confirm the Existing Package

This tutorial uses the same package from the previous image subscriber, HSV filter, and lane colour filter tutorials:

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
- `python3-numpy` is used to create HSV threshold arrays.

---

# Step 3: Create a New Edge Filter Node

Move into the Python module folder of the existing package:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg/image_subscriber_pkg
```

Create a new Python file:

```bash
touch edge_filter.py
```

Open the file using `gedit`:

```bash
gedit edge_filter.py
```

---

# Step 4: Add the Edge Filter Code

Copy the following code into `edge_filter.py`:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2
import numpy as np


class EdgeFilter(Node):

    def __init__(self):
        super().__init__('edge_filter')

        self.subscription = self.create_subscription(
            Image,
            '/camera/image',
            self.image_callback,
            10
        )

        self.bridge = CvBridge()

        self.get_logger().info('Edge filter node started...')

    def image_callback(self, msg):
        try:
            original_image = self.bridge.imgmsg_to_cv2(
                msg,
                desired_encoding='bgr8'
            )

            edges = self.detect_edges(original_image)

            cv2.imshow('Original Image', original_image)
            cv2.imshow('Edge Detection', edges)
            cv2.waitKey(1)

            self.get_logger().info('Edge filter applied')

        except Exception as e:
            self.get_logger().error(f'Error processing image: {e}')

    def detect_edges(self, frame):
        hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

        lower_blue = np.array([60, 40, 40])
        upper_blue = np.array([150, 255, 255])

        mask = cv2.inRange(hsv, lower_blue, upper_blue)

        edges = cv2.Canny(mask, 200, 400)

        return edges


def main(args=None):
    rclpy.init(args=args)

    node = EdgeFilter()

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

`rclpy` is the main Python client library for ROS 2. It starts ROS 2, runs the node, and shuts ROS 2 down safely.

---

## 2. Import the Node Class

```python
from rclpy.node import Node
```

The `Node` class allows the Python class to become a ROS 2 node.

In this tutorial, the node name is:

```bash
/edge_filter
```

---

## 3. Import the Image Message Type

```python
from sensor_msgs.msg import Image
```

The node subscribes to image messages of type:

```bash
sensor_msgs/msg/Image
```

---

## 4. Import CvBridge

```python
from cv_bridge import CvBridge
```

`CvBridge` converts ROS 2 image messages into OpenCV images.

---

## 5. Import OpenCV

```python
import cv2
```

OpenCV is used to convert colour spaces, apply the Canny edge detector, and display images.

---

## 6. Import NumPy

```python
import numpy as np
```

NumPy is used to create the lower and upper HSV threshold arrays.

---

## 7. Create the Edge Filter Class

```python
class EdgeFilter(Node):
```

This creates a Python class called `EdgeFilter`.

It inherits from `Node`, so it becomes a ROS 2 node.

---

## 8. Initialise the Node

```python
super().__init__('edge_filter')
```

This initialises the node and gives it the name `edge_filter`.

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

This subscribes to:

```bash
/camera/image
```

When a new image message arrives, ROS 2 automatically calls:

```python
self.image_callback
```

---

## 10. Create the CvBridge Object

```python
self.bridge = CvBridge()
```

This creates the object used to convert ROS 2 image messages into OpenCV images.

---

## 11. Image Callback Function

```python
def image_callback(self, msg):
```

This function runs every time the node receives a new image from `/camera/image`.

---

## 12. Convert ROS 2 Image to OpenCV Image

```python
original_image = self.bridge.imgmsg_to_cv2(
    msg,
    desired_encoding='bgr8'
)
```

This converts the ROS 2 image message into an OpenCV image.

The encoding `bgr8` is used because OpenCV normally stores colour images in BGR order.

---

## 13. Detect Edges

```python
edges = self.detect_edges(original_image)
```

This sends the original image to the `detect_edges()` function.

The function returns an edge image.

---

## 14. Display the Original and Edge Images

```python
cv2.imshow('Original Image', original_image)
cv2.imshow('Edge Detection', edges)
cv2.waitKey(1)
```

The first window shows the original image.

The second window shows the detected edges.

`cv2.waitKey(1)` keeps the OpenCV windows responsive.

---

## 15. Create the Edge Detection Function

```python
def detect_edges(self, frame):
```

This function performs colour filtering and edge detection.

It receives an OpenCV image and returns an edge image.

---

## 16. Convert BGR to HSV

```python
hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
```

This converts the image from BGR colour space to HSV colour space.

HSV makes it easier to isolate lane colours before detecting edges.

---

## 17. Define the Blue Colour Range

```python
lower_blue = np.array([60, 40, 40])
upper_blue = np.array([150, 255, 255])
```

These HSV values define the blue colour range used for lane filtering.

The values are written as:

```text
[Hue, Saturation, Value]
```

OpenCV uses a hue range from `0` to `180`.

---

## 18. Create the Colour Mask

```python
mask = cv2.inRange(hsv, lower_blue, upper_blue)
```

This creates a binary mask.

Pixels inside the blue colour range become white.

Pixels outside the range become black.

---

## 19. Apply Canny Edge Detection

```python
edges = cv2.Canny(mask, 200, 400)
```

This is the main edge detection step.

`cv2.Canny()` detects strong changes in pixel intensity.

The first number, `200`, is the lower threshold.

The second number, `400`, is the upper threshold.

Edges stronger than the upper threshold are kept. Edges below the lower threshold are removed. Edges between the two values may be kept if they are connected to strong edges.

---

## 20. Return the Edge Image

```python
return edges
```

This returns the edge detection output to the callback function.

---

# Step 6: Update `setup.py`

Because this tutorial uses the same package, you only need to add a new entry point for the edge filter node.

Open `setup.py`:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg
gedit setup.py
```

Find the `entry_points` section.

Update it so it includes the previous nodes and the new edge filter node:

```python
entry_points={
    'console_scripts': [
        'image_subscriber = image_subscriber_pkg.image_subscriber:main',
        'hsv_filter = image_subscriber_pkg.hsv_filter:main',
        'lane_colour_filter = image_subscriber_pkg.lane_colour_filter:main',
        'edge_filter = image_subscriber_pkg.edge_filter:main',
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

The edge filter node needs an image topic to subscribe to.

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

# Step 10: Run the Edge Filter Node

Open Terminal 2 and run:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_subscriber_pkg edge_filter
```

Expected output:

```bash
Edge filter node started...
Edge filter applied
```

Two OpenCV windows should appear:

```bash
Original Image
Edge Detection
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
/edge_filter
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

# Step 12: Adjusting the Edge Filter

The Canny thresholds used in this tutorial are:

```python
edges = cv2.Canny(mask, 200, 400)
```

If too many edges are detected, increase the threshold values:

```python
edges = cv2.Canny(mask, 250, 450)
```

If too few edges are detected, reduce the threshold values:

```python
edges = cv2.Canny(mask, 100, 200)
```

The HSV filter values can also be adjusted:

```python
lower_blue = np.array([60, 40, 40])
upper_blue = np.array([150, 255, 255])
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
'edge_filter = image_subscriber_pkg.edge_filter:main',
```

Then rebuild:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

# Step 14: Summary

In this tutorial, you created a new ROS 2 edge filter node inside the existing `image_subscriber_pkg` package.

The node:

- Subscribes to `/camera/image`
- Converts ROS 2 image messages into OpenCV images
- Converts BGR images into HSV images
- Applies a blue HSV colour filter
- Uses `cv2.Canny()` to detect edges
- Displays the edge detection result

This tutorial prepares students for future lane detection and autonomous robot vision tasks.

---

# Real Robotics Applications

Edge filtering is useful in robotics applications such as:

- Lane boundary detection
- Line-following robots
- Road marking detection
- Object outline detection
- Visual navigation
- Autonomous vehicle perception

This method is an important step toward detecting lane lines and estimating robot steering direction.
