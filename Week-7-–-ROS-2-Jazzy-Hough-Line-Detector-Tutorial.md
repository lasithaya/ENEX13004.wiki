# Week 7 – ROS 2 Jazzy Hough Line Detector Tutorial

This tutorial extends the previous **ROS 2 Jazzy ROI Filter Tutorial**.

In the previous tutorial, you created an ROI filter node inside the existing package:

```bash
image_subscriber_pkg
```

In this tutorial, you will use the **same package** again and create a **new ROS 2 node** that subscribes to the image topic, applies colour filtering, edge detection, ROI filtering, and then detects lane line segments using the **Probabilistic Hough Line Transform**.

This tutorial is based on the original ROS 1 Hough Line Detector tutorial and updated for **ROS 2 Jazzy**.

---

## Why Use Hough Line Detection?

After applying the ROI filter, the lane edges appear as white pixels in the lower part of the image.

However, the robot still needs to know the approximate coordinates of the lane lines. The Hough Line Transform helps detect straight line segments from those white edge pixels.

OpenCV provides a function called:

```python
cv2.HoughLinesP()
```

This function detects line segments from an edge image.

---

## Example from the Original Tutorial

The image below from the original tutorial illustrates how the Hough Line Transform detects straight line segments from lane edge pixels.

![Hough Transform explanation](https://camo.githubusercontent.com/011b2a320d0ddc0ef8e7adb5ac3ec5166151d7d0cb3c812dade1874191d801a8/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f6d61782f3330302f312a36705952365a6c694869433062397341696c4a3152512e676966)

The image below shows an example line detection result from the original tutorial.

![Detected Hough lane lines](https://camo.githubusercontent.com/f07d1463b4413971eecc58e27b097f93ed022d4836b321931ca0acff05965d60/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f6d61782f3332302f312a376a396e442d4e333972596776414b794e71777065412e706e67)

---

## System Overview

```text
Image File Publisher Node
        ↓
/camera/image
        ↓
Hough Line Detector Node
        ↓
Convert BGR image to HSV
        ↓
Apply blue colour threshold
        ↓
Apply Canny edge detection
        ↓
Apply ROI mask
        ↓
Detect line segments using HoughLinesP
        ↓
Draw detected line segments on original image
```

---

## Learning Outcomes

By completing this tutorial, you will be able to:

- Create another ROS 2 node inside an existing package
- Subscribe to a ROS 2 image topic
- Apply colour filtering, edge detection, and ROI filtering
- Use `cv2.HoughLinesP()` to detect line segments
- Draw detected line segments on the original image
- Understand the role of Hough line detection in lane detection systems

---

# Step 1: Confirm the Existing Package

This tutorial uses the same package from the previous image subscriber, HSV filter, lane colour filter, edge filter, and ROI filter tutorials:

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
- `python3-numpy` is used for arrays and Hough transform parameters.

---

# Step 3: Create a New Hough Line Detector Node

Move into the Python module folder of the existing package:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg/image_subscriber_pkg
```

Create a new Python file:

```bash
touch hough_line_detector.py
```

Open the file using `gedit`:

```bash
gedit hough_line_detector.py
```

---

# Step 4: Add the Hough Line Detector Code

Copy the following code into `hough_line_detector.py`:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2
import numpy as np


class HoughLineDetector(Node):

    def __init__(self):
        super().__init__('hough_line_detector')

        self.subscription = self.create_subscription(
            Image,
            '/camera/image',
            self.image_callback,
            10
        )

        self.bridge = CvBridge()

        self.get_logger().info('Hough line detector node started...')

    def image_callback(self, msg):
        try:
            original_image = self.bridge.imgmsg_to_cv2(
                msg,
                desired_encoding='bgr8'
            )

            edge_filtered = self.detect_edges(original_image)
            roi_filtered = self.region_of_interest(edge_filtered)
            line_segments = self.detect_line_segments(roi_filtered)
            line_image = self.display_lines(original_image, line_segments)

            cv2.imshow('Original Image', original_image)
            cv2.imshow('ROI Filtered Edges', roi_filtered)
            cv2.imshow('Hough Line Detector', line_image)
            cv2.waitKey(1)

            self.get_logger().info('Hough line detection applied')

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

    def detect_line_segments(self, cropped_edges):
        rho = 1
        angle = np.pi / 180
        min_threshold = 10

        line_segments = cv2.HoughLinesP(
            cropped_edges,
            rho,
            angle,
            min_threshold,
            np.array([]),
            minLineLength=8,
            maxLineGap=4
        )

        return line_segments

    def display_lines(self, frame, lines, line_color=(0, 255, 0), line_width=2):
        line_image = np.zeros_like(frame)

        if lines is not None:
            for line in lines:
                for x1, y1, x2, y2 in line:
                    cv2.line(
                        line_image,
                        (x1, y1),
                        (x2, y2),
                        line_color,
                        line_width
                    )

        line_image = cv2.addWeighted(frame, 0.8, line_image, 1.0, 1.0)

        return line_image


def main(args=None):
    rclpy.init(args=args)

    node = HoughLineDetector()

    rclpy.spin(node)

    cv2.destroyAllWindows()

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# Step 5: Detailed Code Explanation

## 1. Create the Hough Line Detector Class

```python
class HoughLineDetector(Node):
```

This creates a ROS 2 node class for detecting line segments.

The node subscribes to an image topic and processes every image received.

---

## 2. Initialise the Node

```python
super().__init__('hough_line_detector')
```

This gives the node the name:

```bash
/hough_line_detector
```

You can check this node while it is running using:

```bash
ros2 node list
```

---

## 3. Subscribe to the Image Topic

```python
self.subscription = self.create_subscription(
    Image,
    '/camera/image',
    self.image_callback,
    10
)
```

This subscribes to the image topic:

```bash
/camera/image
```

When a new image message is received, ROS 2 calls:

```python
self.image_callback
```

---

## 4. Convert the ROS 2 Image to OpenCV Format

```python
original_image = self.bridge.imgmsg_to_cv2(
    msg,
    desired_encoding='bgr8'
)
```

This converts the ROS 2 image message into an OpenCV image.

The encoding `bgr8` is used because OpenCV normally uses Blue-Green-Red channel order.

---

## 5. Apply the Previous Image Processing Steps

```python
edge_filtered = self.detect_edges(original_image)
roi_filtered = self.region_of_interest(edge_filtered)
```

These two lines reuse the previous tutorials:

- `detect_edges()` applies blue colour filtering and Canny edge detection.
- `region_of_interest()` keeps only the lower half of the image.

---

## 6. Detect Line Segments

```python
line_segments = self.detect_line_segments(roi_filtered)
```

This line sends the ROI-filtered edge image to the Hough Line Detector.

The output is a set of detected line segments.

---

## 7. Draw Line Segments

```python
line_image = self.display_lines(original_image, line_segments)
```

This draws the detected line segments on top of the original image.

The default line colour is green:

```python
line_color=(0, 255, 0)
```

In OpenCV BGR format, this represents green.

---

## 8. Detect Edges Function

```python
def detect_edges(self, frame):
```

This function converts the image into HSV, filters blue lane colours, and applies Canny edge detection.

---

## 9. ROI Function

```python
def region_of_interest(self, edges):
```

This function creates a mask and keeps only the lower half of the edge image.

This reduces noise from irrelevant parts of the image.

---

## 10. Hough Line Segment Function

```python
def detect_line_segments(self, cropped_edges):
```

This function applies the Probabilistic Hough Line Transform.

It receives the ROI-filtered edge image and returns detected line segments.

---

## 11. Hough Transform Parameters

```python
rho = 1
angle = np.pi / 180
min_threshold = 10
```

These parameters control how lines are detected.

- `rho = 1` means the distance resolution is 1 pixel.
- `angle = np.pi / 180` means the angle resolution is 1 degree.
- `min_threshold = 10` means at least 10 votes are required to consider something a line.

---

## 12. Apply `cv2.HoughLinesP()`

```python
line_segments = cv2.HoughLinesP(
    cropped_edges,
    rho,
    angle,
    min_threshold,
    np.array([]),
    minLineLength=8,
    maxLineGap=4
)
```

This is the main Hough Line Detection step.

The important parameters are:

- `cropped_edges` is the ROI-filtered edge image.
- `rho` is the distance precision in pixels.
- `angle` is the angular precision in radians.
- `min_threshold` is the minimum number of votes required.
- `minLineLength=8` ignores very short line segments.
- `maxLineGap=4` joins nearby line segments if the gap is small enough.

These values usually need trial-and-error adjustment.

---

## 13. Display Lines Function

```python
def display_lines(self, frame, lines, line_color=(0, 255, 0), line_width=2):
```

This function draws the detected line segments over the original image.

---

## 14. Create a Blank Line Image

```python
line_image = np.zeros_like(frame)
```

This creates a blank image with the same size as the original frame.

Detected lines will be drawn on this blank image.

---

## 15. Draw Each Detected Line

```python
if lines is not None:
    for line in lines:
        for x1, y1, x2, y2 in line:
            cv2.line(line_image, (x1, y1), (x2, y2), line_color, line_width)
```

Each detected line segment has four values:

```text
x1, y1, x2, y2
```

These represent the starting and ending coordinates of the line segment.

`cv2.line()` draws each line segment on the blank image.

---

## 16. Overlay Lines on the Original Image

```python
line_image = cv2.addWeighted(frame, 0.8, line_image, 1.0, 1.0)
```

This combines the original image and the detected line image.

The original image is shown with 80% weighting, and the detected lines are overlaid clearly.

---

# Step 6: Update `setup.py`

Because this tutorial uses the same package, add a new entry point for the Hough line detector node.

Open `setup.py`:

```bash
cd ~/ros2_ws/src/image_subscriber_pkg
gedit setup.py
```

Find the `entry_points` section.

Update it so it includes all previous nodes and the new Hough line detector node:

```python
entry_points={
    'console_scripts': [
        'image_subscriber = image_subscriber_pkg.image_subscriber:main',
        'hsv_filter = image_subscriber_pkg.hsv_filter:main',
        'lane_colour_filter = image_subscriber_pkg.lane_colour_filter:main',
        'edge_filter = image_subscriber_pkg.edge_filter:main',
        'roi_filter = image_subscriber_pkg.roi_filter:main',
        'hough_line_detector = image_subscriber_pkg.hough_line_detector:main',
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

---

# Step 9: Run the Image Publisher Node

Open Terminal 1 and run the image file publisher from the previous tutorial:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_publisher_pkg image_publisher
```

---

# Step 10: Run the Hough Line Detector Node

Open Terminal 2 and run:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run image_subscriber_pkg hough_line_detector
```

Expected output:

```bash
Hough line detector node started...
Hough line detection applied
```

Three OpenCV windows should appear:

```bash
Original Image
ROI Filtered Edges
Hough Line Detector
```

---

# Step 11: Check ROS 2 Nodes and Topics

Check running nodes:

```bash
ros2 node list
```

Expected nodes:

```bash
/image_file_publisher
/hough_line_detector
```

Check topics:

```bash
ros2 topic list
```

You should see:

```bash
/camera/image
```

---

# Step 12: Adjusting Hough Line Parameters

The Hough parameters used in this tutorial are:

```python
rho = 1
angle = np.pi / 180
min_threshold = 10
minLineLength=8
maxLineGap=4
```

If too many small lines are detected, increase `minLineLength` or `min_threshold`.

Example:

```python
min_threshold = 20
minLineLength=20
maxLineGap=5
```

If not enough lines are detected, reduce the threshold values:

```python
min_threshold = 5
minLineLength=5
maxLineGap=10
```

After changing the code, rebuild and source the workspace:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

# Step 13: Common Errors and Fixes

## Error: No lines appear

Check whether the ROI-filtered edge image contains clear white edge pixels.

If the ROI-filtered image is mostly black, adjust:

- HSV colour thresholds
- Canny thresholds
- ROI polygon
- Hough parameters

---

## Error: `/camera/image` topic not found

Make sure the image publisher node is running:

```bash
ros2 node list
```

---

## Error: `No executable found`

Check that `setup.py` includes:

```python
'hough_line_detector = image_subscriber_pkg.hough_line_detector:main',
```

Then rebuild:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---

# Step 14: Summary

In this tutorial, you created a new ROS 2 Hough line detector node inside the existing `image_subscriber_pkg` package.

The node:

- Subscribes to `/camera/image`
- Applies blue HSV colour filtering
- Applies Canny edge detection
- Applies ROI filtering
- Detects line segments using `cv2.HoughLinesP()`
- Draws detected line segments on the original image

This is an important step toward autonomous lane following and vision-based robot navigation.

---

# Real Robotics Applications

Hough line detection is useful in robotics applications such as:

- Lane following robots
- Road lane detection
- Autonomous vehicle perception
- Floor line detection
- Visual navigation
- Mobile robot guidance

This tutorial combines the image processing pipeline from the previous tutorials into a complete lane line detection process.
