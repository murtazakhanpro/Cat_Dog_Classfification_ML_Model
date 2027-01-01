# 🐾 Animal Classification & Computer Vision ML Models

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![YOLOv11](https://img.shields.io/badge/Ultralytics-YOLO11-00FFFF?style=flat&logo=yolo&logoColor=black)
![Kaggle](https://img.shields.io/badge/Platform-Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)

A collection of hands-on computer vision and deep learning notebooks covering **multi-class animal image classification** with transfer learning (`MobileNetV2`) and **object detection** with **Ultralytics YOLO11**.

---

## 📁 Project Structure

```text
Cat_Dog_Classfification_ML_Model/
├── multiclassificaiton-animals.ipynb   # 5-species animal classifier (MobileNetV2 + Keras)
├── computer-vision-yolo11-practice.ipynb  # Object detection practice (YOLO11n + Ultralytics)
└── README.md                           # Project documentation
```

---

## 📓 Notebooks

[Animal Image Classification with MobileNetV2 on Kaggle](https://www.kaggle.com/code/murtazakhanpro/animal-image-classification-with-mobilenetv2) tracks the latest version. The badges below link to specific notebook versions.

| Notebook | Model / Framework | Task | Open in Kaggle |
| :--- | :--- | :--- | :--- |
| [`multiclassificaiton-animals.ipynb`](./multiclassificaiton-animals.ipynb) | `MobileNetV2` (TensorFlow / Keras) | 5-species animal image classification using transfer learning | [![Open in Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://www.kaggle.com/code/murtazakhanpro/multiclassificaiton-animals?scriptVersionId=386193561) |
| [`computer-vision-yolo11-practice.ipynb`](./computer-vision-yolo11-practice.ipynb) | `yolo11n.pt` (Ultralytics YOLO11) | Image inference & object detection practice | [![Open in Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://www.kaggle.com/code/murtazakhanpro/computer-vision-yolo11-practice?scriptVersionId=350702759) |

---

## 🧠 Highlights

### 1. Multi-Class Animal Classification (`MobileNetV2`)
- **Dataset:** [`miadul/animal-image-classification-5-species`](https://www.kaggle.com/datasets/miadul/animal-image-classification-5-species) loaded via `kagglehub`.
- **Pipeline:** `tf.keras.utils.image_dataset_from_directory` with train/validation splitting and `AUTOTUNE` performance buffering.
- **Architecture:**
  ```text
  Input Image
    └─ Rescaling (1./127.5, offset=-1)
        └─ MobileNetV2 (frozen pre-trained backbone)
            └─ GlobalAveragePooling2D
                └─ Dense(128, activation='relu')
                    └─ Dropout(0.2)
                        └─ Dense(5, activation='softmax')
  ```
- **Training:** `adam` optimizer, `sparse_categorical_crossentropy` loss, up to `10` epochs with `EarlyStopping(monitor='val_loss', patience=3, restore_best_weights=True)`.

### 2. YOLO11 Computer Vision Practice
- Uses the lightweight **`yolo11n.pt`** model from `ultralytics`.
- Demonstrates downloading images and running object detection inference on both remote URLs and local image files.

---

## 🚀 Quick Start

### Option 1: Run on Kaggle (Recommended)
Click the **Open in Kaggle** badges in the table above to launch either notebook with zero local setup.

### Option 2: Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/murtazakhanpro/Cat_Dog_Classfification_ML_Model.git
   cd Cat_Dog_Classfification_ML_Model
   ```

2. **Install dependencies**
   ```bash
   pip install tensorflow kagglehub ultralytics jupyter
   ```

3. **Launch Jupyter**
   ```bash
   jupyter notebook
   ```

> **Note:** Make sure your Kaggle API credentials are configured if downloading the dataset locally with `kagglehub`.

---

## 👤 Author

**Murtaza Khan** — [@murtazakhanpro](https://github.com/murtazakhanpro)

Update #651

Update #652

Update #653

Update #654

Update #655

Update #656

Update #657

Update #658

Update #659

Update #660

Update #661

Update #662

Update #663

Update #664

Update #665

Update #666

Update #667

Update #668

Update #669

Update #670

Update #671

Update #672

Update #673

Update #674

Update #675

Update #676

Update #677

Update #678

Update #679

Update #680

Update #681

Update #682

Update #683

Update #684

Update #685

Update #686

Update #687

Update #688
