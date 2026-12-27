# Fruit Image Classification using Deep Learning

## 📌 Project Overview
This project is a deep learning-based image classification system designed to classify fruit images into several categories. The model is built using TensorFlow with Keras API by combining transfer learning and custom Convolutional Neural Network (CNN) layers.

The purpose of this project is to automatically identify different types of fruits from images with good accuracy and efficient performance.


## 📂 Dataset
The dataset used in this project was obtained from Kaggle. The dataset contains images of several fruit categories for image classification tasks.

### Classes
- Apple
- Banana
- Grape
- Mango
- Strawberry

## 🧠 Model Architecture
This project uses a hybrid deep learning architecture consisting of:

- **MobileNetV2** as a pre-trained feature extractor (transfer learning)
- **Conv2D** layers for additional feature extraction
- **MaxPooling2D** for reducing spatial dimensions
- **GlobalAveragePooling2D** to convert feature maps into feature vectors
- **Dense** layers for classification
- **Dropout** layers to reduce overfitting

## ⚙️ Technologies Used
- Python
- TensorFlow (Keras API)
- Matplotlib

## 📊 Training Configuration:
Epochs      : 20 
Batch Size  : 32 
Optimizer   : Adam
Accuracy    :0.87 

## 📈 Model Evaluation
The model achieved an accuracy score of **0.87** during training and evaluation. Training performance was visualized using accuracy and loss graphs with Matplotlib.


## 📂 Exported Model Formats

The trained model is exported into several formats:
### 1. SavedModel
Used for TensorFlow deployment and backend serving.
Contents:
- `saved_model.pb`
- `variables/`
- `fingerprint.pb`

### 2. TensorFlow Lite (TFLite)
Used for mobile and edge device deployment.
Contents:
- `model.tflite`
- `label.txt`

### 3. TensorFlow.js (TFJS)
Used for web deployment.
Contents:
- `model.json`
- `group1-shard1of1.bin`

## 🏷️ Label Mapping
Class labels are stored inside `label.txt`. The labels are generated from dataset class indices to ensure correct mapping between prediction outputs and class names.

## 🚀 How to Use
1. Load the trained model
2. Preprocess the input image
3. Resize and normalize the image
4. Run prediction
5. Convert prediction output into class labels using `label.txt`

## 📦 Requirements

```txt
tensorflow
matplotlib