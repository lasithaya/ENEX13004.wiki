# Week 7 – ROS 2 Jazzy ROI Filter Tutorial

This tutorial extends the previous **ROS 2 Jazzy Edge Filter Tutorial**.

In the previous tutorial, you created an edge filter node inside the existing package:

```bash
image_subscriber_pkg
```

In this tutorial, you will use the **same package** again and create a **new ROS 2 node** that subscribes to the image topic, detects lane edges, and then applies a **Region of Interest (ROI)** filter.

This tutorial is based on the original ROS 1 ROI filter tutorial and updated for **ROS 2 Jazzy**.

---

## What is a Region of Interest?

A Region of Interest, or ROI, is the part of an image that we want to process.

For lane detection, the lane markings are usually located in the lower half of the camera image. The upper half often contains sky, walls, trees, buildings, or other background information.

Therefore, we can ignore the upper part of the image and focus only on the lower half.

This makes the image processing task simpler and reduces unnecessary noise.

---

## Example ROI Filter Output

The image below is from the original tutorial and shows the ROI-filtered edge image.

![ROI filter output](https://camo.githubusercontent.com/3d7db89558e8e694c99706b2a1f236138dce93f967ee109164d2661240c80a87/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f6d61782f3332302f312a77346776355f4835383161795878566f5148523657672e706e67)

Only the lower part of the edge image is kept. The upper part is removed using a mask.

---

## System Overview

```text
Image File Publisher Node
        ↓
/camera/image
        ↓
ROI Filter Node
        ↓
Convert BGR image to HSV
        ↓
Apply blue colour threshold
        ↓
Apply Canny edge detection
        ↓
Apply ROI mask
        ↓
Display ROI-filtered lane edges
```

---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Create a new ROS 2 node inside an existing package
- Subscribe to a ROS 2 image topic
- Convert ROS 2 image messages into OpenCV images
- Apply HSV colour filtering
- Apply Canny edge detection
- Create a polygon mask for a region of interest
- Use `cv2.bitwise_and()` to keep only selected image regions
- Display ROI-filtered lane edges using OpenCV

---

# Step 1: Confirm the Existing Package

This tutorial uses the same package from the previous image subscriber, HSV filter, lane colour filter, and edge filter tutorials:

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
- `python3-numpy` is used to create HSV threshold arrays and ROI polygon points.

---

# Step 3: Create a New ROI Filter Node

Move into the Python module folder of the existing package:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg/image_subscriber_pkg
```

Create a new Python file:

```bash
touch roi_filter.py
```

Open the file using `gedit`:

```bash
gedit roi_filter.py
```

---

# Step 4: Add the ROI Filter Code

Copy the following code into `roi_filter.py`:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2
import numpy as np


class ROIFilter(Node):

    def __init__(self):
        super().__init__('roi_filter')

        self.subscription = self.create_subscription(
            Image,
            '/camera/image',
            self.image_callback,
            10
        )

        self.bridge = CvBridge()

        self.get_logger().info('ROI filter node started...')

    def image_callback(self, msg):
        try:
            original_image = self.bridge.imgmsg_to_cv2(
                msg,
                desired_encoding='bgr8'
            )

            edge_filtered = self.detect_edges(original_image)
            roi_filtered = self.region_of_interest(edge_filtered)

            cv2.imshow('Original Image', original_image)
            cv2.imshow('Edge Filter', edge_filtered)
            cv2.imshow('ROI Filter', roi_filtered)
            cv2.waitKey(1)

            self.get_logger().info('ROI filter applied')

        except Exception as e:
            self.get_logger().error(f'Error processing image: {e}')

    def detect_edges(self, frame):
        hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

        lower_blue = np.array([60, 40, 40])
        upper_blue = np.array([150, 255, 255])

        mask = cv2.inRange(hsv, lower_blue, upper_blue)

        edges = cv2.Canny(mask, 200, 400)

        return edges

    def region_of_interest(self, edges):
        height, width = edges.shape

        mask = np.zeros_like(edges)

        polygon = np.array([[
            (0, int(height * 1 / 2)),
            (width, int(height * 1 / 2)),
            (width, height),
            (0, height),
        ]], np.int32)

        cv2.fillPoly(mask, polygon, 255)

        cropped_edges = cv2.bitwise_and(edges, mask)

        return cropped_edges


def main(args=None):
    rclpy.init(args=args)

    node = ROIFilter()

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
/roi_filter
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

OpenCV is used to convert colour spaces, apply edge detection, draw the ROI mask, and display images.

---

## 6. Import NumPy

```python
import numpy as np
```

NumPy is used to create HSV threshold arrays and polygon points for the ROI mask.

---

## 7. Create the ROI Filter Class

```python
class ROIFilter(Node):
```

This creates a Python class called `ROIFilter`.

It inherits from `Node`, so it becomes a ROS 2 node.

---

## 8. Initialise the Node

```python
super().__init__('roi_filter')
```

This initialises the node and gives it the name `roi_filter`.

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
edge_filtered = self.detect_edges(original_image)
```

This sends the original image to the `detect_edges()` function.

The function returns a black-and-white edge image.

---

## 14. Apply the ROI Filter

```python
roi_filtered = self.region_of_interest(edge_filtered)
```

This sends the edge image to the `region_of_interest()` function.

The returned image keeps only the lower half of the edge image.

---

## 15. Display the Results

```python
cv2.imshow('Original Image', original_image)
cv2.imshow('Edge Filter', edge_filtered)
cv2.imshow('ROI Filter', roi_filtered)
cv2.waitKey(1)
```

Three image windows are displayed:

- `Original Image` shows the input image.
- `Edge Filter` shows the edge-detected image.
- `ROI Filter` shows only the lower-half ROI result.

`cv2.waitKey(1)` keeps the OpenCV windows responsive.

---

## 16. Edge Detection Function

```python
def detect_edges(self, frame):
```

This function first filters the blue lane colour and then detects the lane edges.

---

## 17. Convert BGR to HSV

```python
hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
```

This converts the image from BGR colour space to HSV colour space.

HSV makes it easier to isolate the blue lane colour before edge detection.

---

## 18. Define the Blue Colour Range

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

## 19. Create the Colour Mask

```python
mask = cv2.inRange(hsv, lower_blue, upper_blue)
```

This creates a binary mask.

Pixels inside the blue colour range become white.

Pixels outside the range become black.

---

## 20. Apply Canny Edge Detection

```python
edges = cv2.Canny(mask, 200, 400)
```

This detects edges in the colour-filtered mask.

The output is a black-and-white edge image.

---

## 21. ROI Function

```python
def region_of_interest(self, edges):
```

This function creates a mask that keeps only the lower half of the edge image.

---

## 22. Get Image Height and Width

```python
height, width = edges.shape
```

This gets the size of the edge image.

Because `edges` is a single-channel image, `edges.shape` returns:

```text
height, width
```

---

## 23. Create a Blank Mask

```python
mask = np.zeros_like(edges)
```

This creates a black image with the same size as the edge image.

Initially, all pixels are zero.

---

## 24. Define the ROI Polygon

```python
polygon = np.array([[
    (0, int(height * 1 / 2)),
    (width, int(height * 1 / 2)),
    (width, height),
    (0, height),
]], np.int32)
```

This defines a rectangular polygon that covers the lower half of the image.

The four corner points are:

- Left side at half image height
- Right side at half image height
- Bottom-right corner
- Bottom-left corner

The `int()` function is used because pixel coordinates must be integers.

---

## 25. Fill the ROI Polygon

```python
cv2.fillPoly(mask, polygon, 255)
```

This fills the ROI polygon with white pixels.

After this step:

- The lower half of the mask is white.
- The upper half of the mask is black.

---

## 26. Apply the ROI Mask

```python
cropped_edges = cv2.bitwise_and(edges, mask)
```

This applies the ROI mask to the edge image.

Only pixels that are white in the mask are kept.

This removes the upper half of the edge image and keeps the lower half.

---

## 27. Return the ROI-Filtered Image

```python
return cropped_edges
```

This returns the ROI-filtered edge image to the callback function.

---

# Step 6: Update `setup.py`

Because this tutorial uses the same package, you only need to add a new entry point for the ROI filter node.

Open `setup.py`:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg
gedit setup.py
```

Find the `entry_points` section.

Update it so it includes the previous nodes and the new ROI filter node:

```python
entry_points={
    'console_scripts': [
        'image_subscriber = image_subscriber_pkg.image_subscriber:main',
        'hsv_filter = image_subscriber_pkg.hsv_filter:main',
        'lane_colour_filter = image_subscriber_pkg.lane_colour_filter:main',
        'edge_filter = image_subscriber_pkg.edge_filter:main',
        'roi_filter = image_subscriber_pkg.roi_filter:main',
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

The ROI filter node needs an image topic to subscribe to.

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

# Step 10: Run the ROI Filter Node

Open Terminal 2 and run:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_subscriber_pkg roi_filter
```

Expected output:

```bash
ROI filter node started...
ROI filter applied
```

Three OpenCV windows should appear:

```bash
Original Image
Edge Filter
ROI Filter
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
/roi_filter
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

# Step 12: Adjusting the ROI Region

The ROI polygon currently keeps the lower half of the image:

```python
polygon = np.array([[
    (0, int(height * 1 / 2)),
    (width, int(height * 1 / 2)),
    (width, height),
    (0, height),
]], np.int32)
```

To focus on only the lower third of the image, change the first two points:

```python
polygon = np.array([[
    (0, int(height * 2 / 3)),
    (width, int(height * 2 / 3)),
    (width, height),
    (0, height),
]], np.int32)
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
'roi_filter = image_subscriber_pkg.roi_filter:main',
```

Then rebuild:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

# Step 14: Summary

In this tutorial, you created a new ROS 2 ROI filter node inside the existing `image_subscriber_pkg` package.

The node:

- Subscribes to `/camera/image`
- Converts ROS 2 image messages into OpenCV images
- Applies blue HSV colour filtering
- Detects lane edges using Canny edge detection
- Creates an ROI mask for the lower half of the image
- Uses `cv2.bitwise_and()` to keep only the ROI region
- Displays the ROI-filtered result

This tutorial prepares students for later lane detection and autonomous robot navigation tasks.

---

# Real Robotics Applications

ROI filtering is useful in robotics applications such as:

- Lane detection
- Line-following robots
- Road boundary detection
- Autonomous vehicle perception
- Mobile robot navigation
- Reducing image processing noise

ROI filtering helps the robot focus only on the useful part of the camera image.
