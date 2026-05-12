# Week 10 – ROS 2 Jazzy Tutorial – Robotino Camera Image Publisher

## Robotino FastCGI Camera Interface

This tutorial shows how to create a ROS 2 Jazzy Python node that reads camera images from the Robotino FastCGI web interface and publishes them as ROS 2 image messages.

Some Robotino examples use:

```text
/cam0
```

However, on this Robotino system, the working FastCGI camera endpoint is:

```text
/fcgi-bin/?{"TYPE":"getimage","A":1560431911}
```

The full URL has the following structure:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getimage","A":1560431911}
```

In the browser, this may appear as a URL-encoded request:

```text
http://172.26.1.1/fcgi-bin/?{%22TYPE%22:%22getimage%22,%22A%22:1560431911}
```

This endpoint returns a JPEG image.

---

# 1. Important Note About the `A` Value

In the Robotino camera URL, the `A` value changes each time the web interface requests a new image.

Example:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getimage","A":1042010703}
```

or:

```text
http://172.26.1.1/fcgi-bin/?{"TYPE":"getimage","A":1560431911}
```

The `A` value works like a request ID or cache-busting value. It prevents the browser or Robotino web interface from reusing an old image.

Therefore, do not hard-code one fixed `A` value in the ROS 2 node.

Instead, generate a new value every time an image is requested:

```python
request_id = int(time.time() * 1000)
```

---

# 2. Tutorial Overview

This tutorial creates a ROS 2 Python node that:

- Connects to the Robotino FastCGI camera interface
- Generates a new `A` value for every image request
- Downloads JPEG images from Robotino
- Converts JPEG data into OpenCV images
- Converts OpenCV images into ROS 2 image messages
- Publishes the images to a ROS 2 image topic
- Visualises the image using `rqt`

The ROS 2 image topic used in this tutorial is:

```text
/robotino/camera/image_raw
```

The message type is:

```text
sensor_msgs/msg/Image
```

---

# 3. Learning Outcomes

By completing this tutorial, you will be able to:

- Create a ROS 2 Jazzy Python package
- Create a ROS 2 image publisher node
- Read camera images from Robotino
- Use the Robotino FastCGI camera endpoint
- Generate a changing request ID for image requests
- Decode JPEG image data using OpenCV
- Convert OpenCV images into ROS 2 image messages
- Publish camera images in ROS 2
- Visualise ROS 2 image topics using `rqt`

---

# 4. System Overview

```text
Robotino Camera
       ↓
Robotino FastCGI Interface
       ↓
/fcgi-bin/?{"TYPE":"getimage","A":dynamic_request_id}
       ↓
Python requests library
       ↓
JPEG image data
       ↓
OpenCV image
       ↓
CvBridge
       ↓
ROS 2 Image message
       ↓
/robotino/camera/image_raw
       ↓
rqt Image View plugin
```

---

---

# 6. Install Required Packages

Install required Python and ROS 2 packages:

```bash
sudo apt update
```

Install OpenCV:

```bash
sudo apt install python3-opencv
```

Install requests:

```bash
sudo apt install python3-requests
```

Install CvBridge:

```bash
sudo apt install ros-jazzy-cv-bridge
```

Install rqt and image tools:

```bash
sudo apt install ros-jazzy-rqt
sudo apt install ros-jazzy-rqt-image-view
sudo apt install ros-jazzy-image-tools
```

---

# 7. Create a ROS 2 Workspace

If you already have a ROS 2 workspace, you can skip this section.

Create a workspace:

```bash
mkdir -p ~/ros2_ws/src
```

Move into the workspace:

```bash
cd ~/ros2_ws
```

Build once:

```bash
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 8. Create a ROS 2 Python Package

Move into the source folder:

```bash
cd ~/ros2_ws/src
```

Create a new ROS 2 Python package:

```bash
ros2 pkg create --build-type ament_python robotino_camera_publisher
```

This creates the package structure:

```text
robotino_camera_publisher/
├── package.xml
├── setup.py
├── setup.cfg
├── resource/
│   └── robotino_camera_publisher
├── test/
└── robotino_camera_publisher/
    └── __init__.py
```

---

# 9. Create the ROS 2 Camera Publisher Node

Move into the Python module folder:

```bash
cd ~/ros2_ws/src/robotino_camera_publisher/robotino_camera_publisher
```

Create the Python node file:

```bash
touch robotino_camera_publisher.py
```

Open the file:

```bash
gedit robotino_camera_publisher.py
```

---

# 10. Add the Camera Publisher Code

Copy the following code into `robotino_camera_publisher.py`:

```python
#!/usr/bin/env python3

import time

import cv2
import numpy as np
import requests

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge


class RobotinoCameraPublisher(Node):

    def __init__(self):
        super().__init__('robotino_camera_publisher')

        self.robotino_ip = '172.26.1.1'

        self.publisher_ = self.create_publisher(
            Image,
            '/robotino/camera/image_raw',
            10
        )

        self.bridge = CvBridge()

        # Publish camera images at approximately 10 Hz
        self.timer = self.create_timer(
            0.1,
            self.timer_callback
        )

        self.get_logger().info(
            'Robotino camera publisher started'
        )

    def timer_callback(self):

        # The A value must change for each request.
        # It works as a request ID or cache-busting value.
        request_id = int(time.time() * 1000)

        url = (
            f'http://{self.robotino_ip}/fcgi-bin/'
            f'?{{%22TYPE%22:%22getimage%22,%22A%22:{request_id}}}'
        )

        try:
            response = requests.get(
                url,
                timeout=1.0
            )

            if response.status_code != 200:
                self.get_logger().warn(
                    f'HTTP Error: {response.status_code}'
                )
                return

            image_np = np.frombuffer(
                response.content,
                dtype=np.uint8
            )

            cv_image = cv2.imdecode(
                image_np,
                cv2.IMREAD_COLOR
            )

            if cv_image is None:
                self.get_logger().warn(
                    'Failed to decode image'
                )
                return

            msg = self.bridge.cv2_to_imgmsg(
                cv_image,
                encoding='bgr8'
            )

            msg.header.stamp = self.get_clock().now().to_msg()
            msg.header.frame_id = 'robotino_camera'

            self.publisher_.publish(msg)

        except Exception as e:
            self.get_logger().error(
                f'Camera request failed: {e}'
            )


def main(args=None):

    rclpy.init(args=args)

    node = RobotinoCameraPublisher()

    try:
        rclpy.spin(node)

    except KeyboardInterrupt:
        pass

    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

# 11. Make the Python File Executable

Run:

```bash
chmod +x robotino_camera_publisher.py
```

---

# 12. Modify `setup.py`

Move back to the package root:

```bash
cd ~/ros2_ws/src/robotino_camera_publisher
```

Open `setup.py`:

```bash
gedit setup.py
```

Modify the `entry_points` section:

```python
entry_points={
    'console_scripts': [
        'robotino_camera_publisher = robotino_camera_publisher.robotino_camera_publisher:main',
    ],
},
```

---

# 13. Modify `package.xml`

Open `package.xml`:

```bash
gedit package.xml
```

Add the following dependencies:

```xml
<exec_depend>rclpy</exec_depend>
<exec_depend>sensor_msgs</exec_depend>
<exec_depend>cv_bridge</exec_depend>
```

---

# 14. Build the Package

Move to the ROS 2 workspace:

```bash
cd ~/ros2_ws
```

Build the package:

```bash
colcon build --packages-select robotino_camera_publisher
```

Source the workspace:

```bash
source install/setup.bash
```

---

# 15. Run the Camera Publisher Node

Make sure the computer is connected to the Robotino Wi-Fi network.

Test the connection:

```bash
ping 172.26.1.1
```

Run the camera publisher:

```bash
ros2 run robotino_camera_publisher robotino_camera_publisher
```

Expected output:

```text
Robotino camera publisher started
```

---

# 16. Check the Published Topic

Open a new terminal:

```bash
source ~/ros2_ws/install/setup.bash
```

List ROS 2 topics:

```bash
ros2 topic list
```

You should see:

```text
/robotino/camera/image_raw
```

Check the message type:

```bash
ros2 topic info /robotino/camera/image_raw
```

Expected type:

```text
Type: sensor_msgs/msg/Image
```

Check the publishing rate:

```bash
ros2 topic hz /robotino/camera/image_raw
```

You should see an image publishing rate close to 10 Hz, depending on network speed.

---

# 17. View the Image Using `rqt`

This tutorial uses `rqt`, not the direct `rqt_image_view` command.

Open a new terminal:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

Start `rqt`:

```bash
rqt
```

In the `rqt` window:

1. Select **Plugins**
2. Select **Visualization**
3. Select **Image View**
4. In the topic dropdown, select:

```text
/robotino/camera/image_raw
```

You should now see the Robotino camera image.

---

# 18. Troubleshooting

## The node runs, but no image appears in `rqt`

Check the topic:

```bash
ros2 topic list
```

Check the publishing rate:

```bash
ros2 topic hz /robotino/camera/image_raw
```

If no messages are published, check the Robotino connection:

```bash
ping 172.26.1.1
```

---

## The endpoint works in the browser but the ROS 2 node does not publish images

Test the endpoint using Python:

```bash
python3 -c "import requests; r=requests.get('http://172.26.1.1/fcgi-bin/?{%22TYPE%22:%22getimage%22,%22A%22:1560431911}', timeout=3); print(r.status_code); print(r.headers.get('content-type'))"
```

Expected result:

```text
200
image/jpeg
```

---

## Error: module has no attribute `main`

This means the Python node file does not contain a `main()` function or the `setup.py` entry point is incorrect.

Check that your Python file contains:

```python
def main(args=None):
```

Also check that `setup.py` contains:

```python
'robotino_camera_publisher = robotino_camera_publisher.robotino_camera_publisher:main'
```

Then rebuild:

```bash
cd ~/ros2_ws
colcon build --packages-select robotino_camera_publisher
source install/setup.bash
```

---

## `rqt` does not show Image View

Install the image view plugin:

```bash
sudo apt install ros-jazzy-rqt-image-view
```

Then restart `rqt`.

---

## Camera image is slow

The timer is currently set to 0.1 seconds:

```python
self.timer = self.create_timer(0.1, self.timer_callback)
```

This requests images at approximately 10 Hz.

To reduce network load, change it to 0.2 seconds:

```python
self.timer = self.create_timer(0.2, self.timer_callback)
```

This requests images at approximately 5 Hz.

---

# 19. Summary

In this tutorial, you created a ROS 2 Jazzy camera publisher node for Robotino.

You learned how to:

- Access Robotino images through the FastCGI camera endpoint
- Use a changing `A` value for each image request
- Download JPEG images using Python
- Decode JPEG images using OpenCV
- Convert OpenCV images into ROS 2 image messages
- Publish images on `/robotino/camera/image_raw`
- Visualise the camera stream using `rqt`

This camera publisher can be extended for:

- Object detection
- YOLO-based image processing
- Visual navigation
- Autonomous mobile robot perception
