# ROS 2 + YOLO + Roboflow Tutorial
## Train in Google Colab, Run in VirtualBox

This version moves **model training to Google Colab** so your **VirtualBox Ubuntu VM** only needs to run ROS 2 and inference.

---

## Workflow

1. **Label images in Roboflow**
2. **Export dataset in YOLO format**
3. **Train YOLO in Google Colab**
4. **Download best.pt**
5. **Copy best.pt into your VirtualBox Ubuntu VM**
6. **Run ROS 2 object detection node using the trained model**

This is the best setup if VirtualBox is too slow for training.

---

## Part 1: Label data in Roboflow

1. Go to **Roboflow** and create a project.
2. Upload your images.
3. Use **Roboflow Annotate** to draw bounding boxes.
4. Create classes such as:
   - bottle
   - can
   - box
5. When labeling is complete, generate a dataset version.
6. Export the dataset in **YOLO** format.

You should get a dataset structure similar to:

```bash
my_dataset/
├── data.yaml
├── train/
│   ├── images/
│   └── labels/
├── valid/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
```

---

## Part 2: Train YOLO in Google Colab

Open **Google Colab** and create a new notebook.

### Step 1: Enable GPU

In Colab:

- Click **Runtime > Change runtime type**
- Set **Hardware accelerator = GPU**
- Save

---

### Step 2: Install YOLO

In a Colab cell, run:

```python
!pip install ultralytics roboflow
```

---

### Step 3: Download dataset from Roboflow

Use your Roboflow API snippet. It usually looks like this:

```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("YOUR_WORKSPACE").project("YOUR_PROJECT")
dataset = project.version(YOUR_VERSION_NUMBER).download("yolov8")
```

After download, confirm the dataset path:

```python
import os
print(os.listdir(dataset.location))
print(dataset.location)
```

---

### Step 4: Train the model

Use a small model first because it is faster and easier.

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

model.train(
    data=f"{dataset.location}/data.yaml",
    epochs=50,
    imgsz=640,
    batch=16,
    project="colab_training",
    name="robot_detector"
)
```

If Colab runs out of memory, reduce batch size:

```python
batch=8
```

If your dataset is small, 30 to 50 epochs is usually enough for a first model.

---

### Step 5: Validate the model

```python
metrics = model.val()
print(metrics)
```

---

### Step 6: Find the trained weights

Your best model is usually here:

```bash
/content/runs/detect/colab_training/<"datasetname">/weights/best.pt
```

Check it with:

```python
import os
print(os.path.exists('/content/colab_training/robot_detector/weights/best.pt'))
```

---

### Step 7: Download best.pt to your computer

```python
from google.colab import files
files.download('/content/colab_training/robot_detector/weights/best.pt')
```

This downloads the trained model from Colab to your host machine.

---

## Part 3: Move the model into VirtualBox

Now copy `best.pt` into your Ubuntu VM.

### Option A: VirtualBox Shared Folder

Put `best.pt` in a shared folder on the host.

Example inside Ubuntu:

```bash
cd /media
ls
```

Your shared folder may appear there, or in:

```bash
/media/sf_shared
```

Copy the model into your ROS 2 workspace:

```bash
mkdir -p ~/ros2_ws/src/yolo_ros/models
cp /media/sf_shared/best.pt ~/ros2_ws/src/yolo_ros/models/
```

### Option B: Drag and drop or USB

You can also transfer the file manually if shared folders are not working.

---

## Part 4: Prepare ROS 2 in VirtualBox

Inside your Ubuntu VM:

```bash
sudo apt update
sudo apt install -y python3-pip python3-opencv ros-jazzy-cv-bridge
pip install ultralytics
```

If you use a USB webcam:

```bash
sudo apt install -y ros-jazzy-v4l2-camera
```

---

## Part 5: Create ROS 2 package

Inside your workspace:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python yolo_ros
```

Create this structure:

```bash
yolo_ros/
├── package.xml
├── setup.py
├── resource/
├── yolo_ros/
│   ├── __init__.py
│   └── detector_node.py
└── models/
    └── best.pt
```

---

## Part 6: ROS 2 YOLO detector node

Create `~/ros2_ws/src/yolo_ros/yolo_ros/detector_node.py`:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
from ultralytics import YOLO
import cv2


class YoloDetectorNode(Node):
    def __init__(self):
        super().__init__('yolo_detector_node')
        self.bridge = CvBridge()
        self.model = YOLO('/home/ubuntu/ros2_ws/src/yolo_ros/models/best.pt')

        self.subscription = self.create_subscription(
            Image,
            '/image_raw',
            self.image_callback,
            10
        )

        self.get_logger().info('YOLO detector node started')

    def image_callback(self, msg):
        frame = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
        results = self.model(frame)

        annotated = results[0].plot()
        cv2.imshow('YOLO Detection', annotated)
        cv2.waitKey(1)


def main(args=None):
    rclpy.init(args=args)
    node = YoloDetectorNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### Important

Change this line if your username is not `ubuntu`:

```python
self.model = YOLO('/home/ubuntu/ros2_ws/src/yolo_ros/models/best.pt')
```

For example, if your Linux username is `student`:

```python
self.model = YOLO('/home/student/ros2_ws/src/yolo_ros/models/best.pt')
```

---

## Part 7: setup.py

Create or edit `~/ros2_ws/src/yolo_ros/setup.py`:

```python
from setuptools import setup

package_name = 'yolo_ros'

setup(
    name=package_name,
    version='0.0.0',
    packages=[package_name],
    data_files=[
        ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='student',
    maintainer_email='student@example.com',
    description='ROS 2 YOLO detector package',
    license='Apache-2.0',
    entry_points={
        'console_scripts': [
            'detector_node = yolo_ros.detector_node:main',
        ],
    },
)
```

---

## Part 8: Build the ROS 2 package

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

---

## Part 9: Publish camera images

### Option A: USB webcam

```bash
ros2 run v4l2_camera v4l2_camera_node
```

### Option B: Test with a video or image stream

You can also make a simple publisher node later if you do not have a webcam.

Check that the camera topic exists:

```bash
ros2 topic list
```

You should see:

```bash
/image_raw
```

---

## Part 10: Run detection

In a new terminal:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run yolo_ros detector_node
```

If everything is correct, a window should open showing detections from your trained model.

---

## Recommended split of work

### In Google Colab

- Install ultralytics
- Download dataset from Roboflow
- Train YOLO
- Download `best.pt`

### In VirtualBox Ubuntu VM

- Install ROS 2 Jazzy
- Install OpenCV, cv_bridge, ultralytics
- Copy `best.pt`
- Run ROS 2 inference node

This is the most practical setup for low-power laptops.

---

## Troubleshooting

### 1. `No module named ultralytics`

```bash
pip install ultralytics
```

### 2. `cv_bridge` import error

```bash
sudo apt install ros-jazzy-cv-bridge
```

### 3. Camera does not appear in VM

Make sure VirtualBox USB passthrough is enabled, or use a shared video file instead.

### 4. Shared folder permission denied

Add your user to the `vboxsf` group:

```bash
sudo usermod -aG vboxsf $USER
```

Then reboot the VM.

### 5. Inference is slow

Use a smaller model such as:

```python
YOLO('yolov8n.pt')
```

and reduce image size during training if needed.

---

## Best practice

For your project, use this pipeline:

- **Roboflow** for labeling
- **Google Colab** for training
- **VirtualBox Ubuntu + ROS 2** for deployment

That gives you fast training and a simple ROS 2 demo environment.

---

## If you want next

A good next step is to add:

1. **Bounding box publishing as ROS 2 messages**
2. **Launch file for camera + detector together**
3. **Detection output topic for robotics logic**
4. **Saving detected class names for robot actions**

