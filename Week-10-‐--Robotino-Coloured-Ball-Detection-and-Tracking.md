# ROS 2 Jazzy Tutorial – Robotino Coloured Ball Detection and Tracking

## Overview

This tutorial demonstrates how to:

1. Subscribe to the Robotino camera image topic
2. Detect a coloured ball using OpenCV and HSV colour filtering
3. Draw a circle around the detected ball
4. Publish velocity commands to `/cmd_vel`
5. Make Robotino move towards the detected ball

The tutorial extends the Robotino camera image publisher tutorial and the Week 7 ROS 2 image processing tutorial.

---

# System Overview

```text
Robotino Camera
        ↓
Robotino Camera Publisher
        ↓
/robotino/camera/image_raw
        ↓
Ball Tracker Node
        ↓
HSV Colour Detection
        ↓
Contour Detection
        ↓
Ball Position Estimation
        ↓
Velocity Publisher
        ↓
/cmd_vel
        ↓
Robotino Drive Node
```

---

# Learning Outcomes

By completing this tutorial, you will learn how to:

- Subscribe to ROS 2 image topics
- Convert ROS images to OpenCV images
- Use HSV colour filtering
- Detect coloured objects
- Estimate object position
- Publish robot velocity commands
- Implement simple visual tracking

---

# Why HSV Colour Space is Used

HSV colour space is more suitable for colour detection than BGR.

HSV stands for:

```text
H = Hue
S = Saturation
V = Value
```

HSV separates colour information from brightness, making colour detection more robust under changing lighting conditions.

---

# Why Two Masks Are Used for Red Colour

OpenCV uses a hue range from:

```text
0 to 179
```

Red appears at both ends of the hue range:

```text
0–10      → red
160–179   → red
```

Therefore two masks are required.

```text
0        30        60        90       120       150       179
|--------|---------|---------|---------|---------|---------|
Red     Orange    Yellow    Green     Cyan      Blue     Red
```

---
# Install Required Packages

```bash
sudo apt update

sudo apt install -y python3-opencv

sudo apt install -y ros-jazzy-cv-bridge

sudo apt install -y ros-jazzy-image-transport

sudo apt install -y ros-jazzy-vision-opencv

sudo apt install -y ros-jazzy-geometry-msgs

sudo apt install -y ros-jazzy-sensor-msgs

pip install numpy
```







# Step 1 – Create the ROS 2 Package

Open a terminal:

```bash
cd ~/ros2_ws/src
```

Create the package:

```bash
ros2 pkg create coloured_ball_detector --build-type ament_python --dependencies rclpy sensor_msgs geometry_msgs cv_bridge
```

Go into the package:

```bash
cd ~/ros2_ws/src/coloured_ball_detector/coloured_ball_detector
```

Create the node file:

```bash
touch ball_tracker_node.py
```

Make the file executable:

```bash
chmod +x ball_tracker_node.py
```

---

# Step 2 – Python Code

Open the file:

```bash
gedit ball_tracker_node.py
```

Paste the following code:

```python
#!/usr/bin/env python3

# Import the main ROS 2 Python library
import rclpy

# Import the ROS 2 Node class
from rclpy.node import Node

# Import ROS 2 image message type
from sensor_msgs.msg import Image

# Import ROS 2 velocity command message type
from geometry_msgs.msg import Twist

# Convert ROS images to OpenCV images
from cv_bridge import CvBridge

# Import OpenCV
import cv2

# Import NumPy for numerical operations
import numpy as np


# Create a ROS 2 node class
class BallTrackerNode(Node):

    # Constructor function
    def __init__(self):

        # Initialise the ROS 2 node
        super().__init__('ball_tracker_node')

        # Create a bridge between ROS images and OpenCV images
        self.bridge = CvBridge()

        # Subscribe to the Robotino camera image topic
        self.image_subscriber = self.create_subscription(

            # Message type
            Image,

            # Topic name
            '/robotino/camera/image_raw',

            # Callback function
            self.image_callback,

            # Queue size
            10
        )

        # Create a publisher for robot velocity commands
        self.velocity_publisher = self.create_publisher(

            # Velocity message type
            Twist,

            # Velocity topic
            '/cmd_vel',

            # Queue size
            10
        )

        # Print a message when the node starts
        self.get_logger().info(
            'Ball Tracker Node Started'
        )

    # Callback function runs whenever a new image is received
    def image_callback(self, msg):

        # Convert ROS image message to OpenCV image
        frame = self.bridge.imgmsg_to_cv2(
            msg,
            desired_encoding='bgr8'
        )

        # Get image height and width
        height, width, _ = frame.shape

        # Calculate the horizontal centre of the image
        image_centre_x = width // 2

        # Convert BGR image to HSV colour space
        hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

        # ---------------------------------------------------
        # RED COLOUR DETECTION
        # ---------------------------------------------------

        # Red colour range 1
        lower_red_1 = np.array([0, 100, 100])
        upper_red_1 = np.array([10, 255, 255])

        # Red colour range 2
        # Red wraps around the HSV hue scale,
        # therefore two masks are required
        lower_red_2 = np.array([160, 100, 100])
        upper_red_2 = np.array([179, 255, 255])

        # Create binary mask for red range 1
        mask_1 = cv2.inRange(
            hsv,
            lower_red_1,
            upper_red_1
        )

        # Create binary mask for red range 2
        mask_2 = cv2.inRange(
            hsv,
            lower_red_2,
            upper_red_2
        )

        # Combine both masks
        mask = mask_1 + mask_2

        # ---------------------------------------------------
        # REMOVE SMALL NOISE
        # ---------------------------------------------------

        # Create a 5x5 kernel matrix
        kernel = np.ones((5, 5), np.uint8)

        # Erode removes small white noise
        mask = cv2.erode(
            mask,
            kernel,
            iterations=1
        )

        # Dilate restores object size after erosion
        mask = cv2.dilate(
            mask,
            kernel,
            iterations=2
        )

        # ---------------------------------------------------
        # FIND OBJECT CONTOURS
        # ---------------------------------------------------

        # Detect object boundaries from the binary mask
        contours, _ = cv2.findContours(
            mask,
            cv2.RETR_EXTERNAL,
            cv2.CHAIN_APPROX_SIMPLE
        )

        # Create a velocity message
        velocity_msg = Twist()

        # ---------------------------------------------------
        # IF OBJECT IS DETECTED
        # ---------------------------------------------------

        if len(contours) > 0:

            # Find the largest detected contour
            largest_contour = max(
                contours,
                key=cv2.contourArea
            )

            # Calculate contour area
            area = cv2.contourArea(
                largest_contour
            )

            # Ignore very small objects/noise
            if area > 500:

                # Estimate a circle around the object
                (x, y), radius = cv2.minEnclosingCircle(
                    largest_contour
                )

                # Convert centre coordinates to integers
                ball_centre_x = int(x)
                ball_centre_y = int(y)

                # Convert radius to integer
                radius = int(radius)

                # Calculate horizontal error
                # Positive error -> ball on left
                # Negative error -> ball on right
                error_x = image_centre_x - ball_centre_x

                # ---------------------------------------------------
                # DRAW VISUALISATION
                # ---------------------------------------------------

                # Draw green circle around the ball
                cv2.circle(
                    frame,
                    (ball_centre_x, ball_centre_y),
                    radius,
                    (0, 255, 0),
                    2
                )

                # Draw red centre point
                cv2.circle(
                    frame,
                    (ball_centre_x, ball_centre_y),
                    5,
                    (0, 0, 255),
                    -1
                )

                # Draw blue vertical centre line
                cv2.line(
                    frame,
                    (image_centre_x, 0),
                    (image_centre_x, height),
                    (255, 0, 0),
                    2
                )

                # Display tracking error
                cv2.putText(
                    frame,
                    f'Error X: {error_x}',
                    (20, 40),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.7,
                    (0, 255, 0),
                    2
                )

                # ---------------------------------------------------
                # ROBOT CONTROL
                # ---------------------------------------------------

                # Stop if the ball is very close
                if area > 12000:

                    # Stop forward movement
                    velocity_msg.linear.x = 0.0

                    # Stop rotation
                    velocity_msg.angular.z = 0.0

                else:

                    # Move forward slowly
                    velocity_msg.linear.x = 0.08

                    # Rotate towards the ball
                    # Proportional controller
                    velocity_msg.angular.z = (
                        0.002 * error_x
                    )

                    # ---------------------------------------------------
                    # LIMIT MAXIMUM ROTATION SPEED
                    # ---------------------------------------------------

                    # Limit positive rotation speed
                    if velocity_msg.angular.z > 0.4:
                        velocity_msg.angular.z = 0.4

                    # Limit negative rotation speed
                    if velocity_msg.angular.z < -0.4:
                        velocity_msg.angular.z = -0.4

        # ---------------------------------------------------
        # NO BALL DETECTED
        # ---------------------------------------------------

        else:

            # Stop robot if no ball is detected
            velocity_msg.linear.x = 0.0
            velocity_msg.angular.z = 0.0

        # ---------------------------------------------------
        # PUBLISH VELOCITY COMMANDS
        # ---------------------------------------------------

        self.velocity_publisher.publish(
            velocity_msg
        )

        # ---------------------------------------------------
        # DISPLAY WINDOWS
        # ---------------------------------------------------

        # Show original image with tracking visualisation
        cv2.imshow(
            'Ball Tracking',
            frame
        )

        # Show binary colour mask
        cv2.imshow(
            'Colour Mask',
            mask
        )

        # Refresh OpenCV windows
        cv2.waitKey(1)


# Main function
def main(args=None):

    # Initialise ROS 2 communication
    rclpy.init(args=args)

    # Create the node
    node = BallTrackerNode()

    # Keep the node running
    rclpy.spin(node)

    # Close OpenCV windows when exiting
    cv2.destroyAllWindows()

    # Destroy the node
    node.destroy_node()

    # Shutdown ROS 2
    rclpy.shutdown()


# Run the main function
if __name__ == '__main__':
    main()
```

---

# Step 3 – Edit `setup.py`

Go to the package folder:

```bash
cd ~/ros2_ws/src/coloured_ball_detector
```

Open:

```bash
gedit setup.py
```

Replace the file with:

```python
from setuptools import find_packages, setup

package_name = 'coloured_ball_detector'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        (
            'share/ament_index/resource_index/packages',
            ['resource/' + package_name]
        ),
        (
            'share/' + package_name,
            ['package.xml']
        ),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='student',
    maintainer_email='student@example.com',
    description='Robotino coloured ball tracking',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'ball_tracker_node = coloured_ball_detector.ball_tracker_node:main',
        ],
    },
)
```

---

# Step 4 – Check `package.xml`

Open:

```bash
gedit package.xml
```

Make sure the following dependencies exist:

```xml
<depend>rclpy</depend>
<depend>sensor_msgs</depend>
<depend>geometry_msgs</depend>
<depend>cv_bridge</depend>
```

---

# Step 5 – Build the Package

```bash
cd ~/ros2_ws
colcon build --packages-select coloured_ball_detector
```

Source the workspace:

```bash
source install/setup.bash
```

---

# Step 6 – Run the Robotino Camera Publisher

Terminal 1:

```bash
cd ~/ros2_ws
source install/setup.bash

ros2 run robotino_camera_publisher robotino_camera_publisher
```

---

# Step 7 – Run the Robotino Drive Node

Terminal 2:

```bash
cd ~/ros2_ws
source install/setup.bash

ros2 run robotino_drive robotino_drive_node
```

---

# Step 8 – Run the Ball Tracker Node

Terminal 3:

```bash
cd ~/ros2_ws
source install/setup.bash

ros2 run coloured_ball_detector ball_tracker_node
```

---

# Step 9 – View Velocity Commands

```bash
ros2 topic echo /cmd_vel
```

Example output:

```text
linear:
  x: 0.08

angular:
  z: 0.12
```

---

# HSV Colour Ranges

## Red

```python
lower_red_1 = np.array([0, 100, 100])
upper_red_1 = np.array([10, 255, 255])

lower_red_2 = np.array([160, 100, 100])
upper_red_2 = np.array([179, 255, 255])
```

---

## Blue

```python
lower_blue = np.array([90, 80, 80])
upper_blue = np.array([130, 255, 255])
```

---

## Green

```python
lower_green = np.array([40, 80, 80])
upper_green = np.array([80, 255, 255])
```

---

## Yellow

```python
lower_yellow = np.array([20, 100, 100])
upper_yellow = np.array([35, 255, 255])
```

---

# Code Explanation

## Subscribe to Camera Images

```python
self.image_subscriber = self.create_subscription(
    Image,
    '/robotino/camera/image_raw',
    self.image_callback,
    10
)
```

This subscribes to the Robotino camera image topic.

---

## Create Velocity Publisher

```python
self.velocity_publisher = self.create_publisher(
    Twist,
    '/cmd_vel',
    10
)
```

This publishes robot velocity commands.

---

## Convert ROS Image to OpenCV Image

```python
frame = self.bridge.imgmsg_to_cv2(
    msg,
    desired_encoding='bgr8'
)
```

This converts ROS images into OpenCV images.

---

## Convert BGR to HSV

```python
hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
```

HSV makes colour filtering easier.

---

## Create Colour Masks

```python
mask_1 = cv2.inRange(
    hsv,
    lower_red_1,
    upper_red_1
)
```

This extracts pixels within the selected colour range.

---

## Remove Noise

```python
mask = cv2.erode(mask, kernel, iterations=1)
mask = cv2.dilate(mask, kernel, iterations=2)
```

These operations remove small noisy pixels.

---

## Find Object Contours

```python
contours, _ = cv2.findContours(
    mask,
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)
```

Contours represent connected object boundaries.

---

## Estimate Ball Position

```python
(x, y), radius = cv2.minEnclosingCircle(
    largest_contour
)
```

This estimates the ball centre and radius.

---

## Calculate Tracking Error

```python
error_x = image_centre_x - ball_centre_x
```

This measures how far the ball is from the image centre.

---

## Publish Velocity Commands

```python
velocity_msg.linear.x = 0.08
velocity_msg.angular.z = 0.002 * error_x
```

The robot moves forward while rotating towards the ball.

---

# Robot Behaviour

```text
Ball on left     → rotate left
Ball on right    → rotate right
Ball centred     → move forward
Ball very close  → stop
No ball detected → stop
```

---

# Important Parameters

## Forward Speed

```python
velocity_msg.linear.x = 0.08
```

Reduce for safer testing.

---

## Turning Gain

```python
velocity_msg.angular.z = 0.002 * error_x
```

Increase if turning is too slow.

Decrease if oscillation occurs.

---

## Stop Distance

```python
if area > 12000:
```

Larger contour area means the ball is closer.

---

# Troubleshooting

## No Camera Image

Check:

```bash
ros2 topic list
```

Verify:

```bash
/robotino/camera/image_raw
```

---

## No Ball Detection

Check the mask window.

The ball should appear white in the mask image.

Adjust HSV thresholds if needed.

---

## Robot Rotates Too Fast

Reduce:

```python
0.002 * error_x
```

---

## Robot Does Not Move

Check:

```bash
ros2 topic echo /cmd_vel
```

Verify the Robotino drive node is running.

---

# Summary

This tutorial demonstrated how to detect and track a coloured ball using ROS 2 Jazzy, OpenCV, and the Robotino camera topic. The node subscribes to camera images, detects the coloured object using HSV filtering, estimates the ball position, and publishes velocity commands so Robotino can move towards the detected object.
