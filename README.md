# 🩺 Skin Cancer Detection and Classification using Deep Learning

This project implements a deep learning–based system to detect and classify different types of skin cancer from dermoscopic images.  
Multiple convolutional neural network architectures are evaluated to identify the most effective model for accurate diagnosis.

---

## 📌 Project Overview

Skin cancer is one of the most common cancers worldwide. Early and accurate detection can significantly improve patient outcomes.  
This project uses **deep learning models** to automatically classify skin lesion images into multiple cancer categories using the **ISIC dataset**.

### Models Implemented
- **Sequential CNN (Custom Model)**
- **ResNet (Transfer Learning)**
- **EfficientNetB3 (Transfer Learning & Fine-Tuning)**

---

## 📊 Dataset

- **Dataset Name:** ISIC (International Skin Imaging Collaboration)
- **Type:** Dermoscopic skin lesion images
- **Number of Classes:** 9
- **Data Split:** Training, Validation, and Testing

### Sample Classes
- Melanoma  
- Basal Cell Carcinoma  
- Squamous Cell Carcinoma  
- Nevus  
- Actinic Keratosis  
- Pigmented Benign Keratosis  
- Seborrheic Keratosis  
- Dermatofibroma  
- Vascular Lesion  

---

## ⚙️ Preprocessing & Augmentation

- Image resizing:
  - 180×180 for Sequential CNN
  - 224×224 / 300×300 for pretrained models
- Normalization (Rescaling pixel values)
- Data augmentation:
  - Random flip
  - Rotation
  - Zoom
  - Contrast adjustment
- Class imbalance handling using **Augmentor**

---

## 🧠 Model Architectures

### 1️⃣ Sequential CNN
- Custom-built CNN
- 3 Convolution + MaxPooling blocks
- Dense layers for classification
- Lightweight baseline model

### 2️⃣ ResNet
- Pretrained on ImageNet
- Uses residual (skip) connections
- Strong feature extraction capability

### 3️⃣ EfficientNetB3
- Pretrained on ImageNet
- Uses compound scaling (depth, width, resolution)
- Fine-tuned for optimal accuracy
- Best-performing model in this project

---

## 🚀 Training Strategy

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Callbacks (EfficientNet):
  - EarlyStopping
  - ReduceLROnPlateau
  - ModelCheckpoint
- Two-phase training:
  - Feature extraction
  - Fine-tuning

---

## 📈 Results & Performance

| Model | Validation Accuracy | Remarks |
|------|---------------------|---------|
| Sequential CNN | 91.38% | Baseline model |
| ResNet | 95.13% | Best performance |
| EfficientNetB3 | 84.70% | Improved generalization |

EfficientNetB3 showed superior accuracy, stability, and generalization across all experiments.

---

## 🧪 Evaluation Metrics

- Accuracy
- Training & Validation Loss
- Learning curves (Accuracy vs Epochs, Loss vs Epochs)

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib
- Augmentor
- Google Colab

---

## 📂 Project Structure
```
Skin-Cancer-Detection/
│
├── Sequential_CNN.ipynb
├── EfficientNetB3.ipynb
├── ResNet.ipynb
├── README.md
├── requirements.txt
└── dataset/
├── Train/
├── Validation/
└── Test/
```

---

## 📌 Conclusion

This project demonstrates that **deep learning models**, especially **EfficientNetB3**, can accurately classify skin cancer types from dermoscopic images.  
Such systems can assist dermatologists in early diagnosis and decision-making.

---

## 🔮 Future Enhancements

- Deploy as a web or mobile application
- Integrate Grad-CAM for explainability
- Use ensemble learning for improved accuracy
- Train on larger datasets

---

## 📚 References

- ISIC Dataset: https://www.isic-archive.com
- TensorFlow Documentation
- EfficientNet Paper (Tan & Le, 2019)

---

## 👩‍💻 Author
```
  Vinutha V Hallur
  Srushtitha K S
  Sinchana R
  T Soujanya
```
Final Year Project – Deep Learning  
Department of Computer Science & Engineering
