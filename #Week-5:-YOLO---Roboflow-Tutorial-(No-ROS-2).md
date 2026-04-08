# 🚀 Week 5: YOLO + Roboflow Tutorial (No ROS 2)

This tutorial focuses on training and running YOLO without ROS 2.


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

### Enable GPU
Runtime → Change runtime type → GPU

### Install packages
```python
!pip install ultralytics roboflow
```

### Download dataset
```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("YOUR_WORKSPACE").project("YOUR_PROJECT")
dataset = project.version(YOUR_VERSION_NUMBER).download("yolov8")
```

### Train model
```python
from ultralytics import YOLO
model = YOLO("yolov8n.pt")

model.train(
    data=f"{dataset.location}/data.yaml",
    epochs=50,
    imgsz=640,
    batch=16
)
```

### Download best.pt
```python
from google.colab import files
files.download('/content/runs/detect/train/weights/best.pt')
```

---

## Part 3: Local Setup

### Install dependencies
```bash
sudo apt update
sudo apt install python3-venv python3-pip python3-opencv
```

### Create environment
```bash
python3 -m venv ~/ultralytics_env
source ~/ultralytics_env/bin/activate
pip install ultralytics
```

---

## Part 4: Python Detection Script

```python
from ultralytics import YOLO
import cv2

model = YOLO("best.pt")
image = cv2.imread("image1.jpg")

results = model(image)
annotated = results[0].plot()

cv2.imshow("YOLO Detection", annotated)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

---

## Run Script
```bash
python3 yolo_test.py
```

---

## Summary
- Roboflow for labeling
- Colab for training
- Local Python for inference
