# 🚀 Week 5: YOLO + Roboflow Tutorial (No ROS 2)

This tutorial focuses on training and running YOLO on your local machine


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

Find the best.pt file, right-click on it and download it. Also, download a few test images to test it on the local machine.

Then copy these files to the home folder of the Ubuntu machine.

---






## Part 3: Local Setup
In your Ubuntu machine, do these

### Install dependencies
```bash
sudo apt update
sudo apt install python3-venv python3-pip python3-opencv
```

### Create environment
Ultralytics is the Python package that we are using. It's not compatible with the ROS Python version. Therefore, we will create a separate environment to test it.

```bash
python3 -m venv ~/ultralytics_env
source ~/ultralytics_env/bin/activate
pip install ultralytics
```

---

## Part 4: Python Detection Script
Create the following detection script in the home folder, inside the environment that was created earlier

```bash
gedit yolo_test.py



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
