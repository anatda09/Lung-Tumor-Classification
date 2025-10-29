# Lung-Tumor-Classification
A deep learning project for lung tumor detection using CNN and Grad-CAM

#  Lung Tumor Classification using CNN and Grad-CAM

##  Overview
This project focuses on detecting and classifying **lung tumor images** using **Convolutional Neural Networks (CNN)** and visualizing the results with **Grad-CAM (Gradient-weighted Class Activation Mapping)**.  
It aims to assist medical practitioners and researchers in identifying tumorous regions in lung histopathology or CT images.  

The model not only predicts whether the image contains a tumor or not but also highlights the **tumor region** to ensure interpretability and transparency of predictions.

---

##  Project Objectives
- Classify lung tissue images into **tumorous** and **non-tumorous** categories.  
- Use **deep learning models (VGG16, ResNet50)** for feature extraction and classification.  
- Apply **Grad-CAM** to visualize and explain model predictions.  
- Provide a reproducible, lightweight pipeline for medical image classification research.

---

##  Models Used
| Model | Role | Description |
|--------|------|-------------|
| **VGG16** | Feature Extraction | Pre-trained CNN model used for extracting spatial features from lung images. |
| **ResNet50** | Classification | Deep residual network that improves performance by avoiding vanishing gradients. |
| **Custom CNN + Grad-CAM** | Visualization | Generates heatmaps showing regions responsible for tumor prediction. |

---

## Technologies and Libraries
- **TensorFlow / Keras** – model training and Grad-CAM visualization  
- **OpenCV** – image preprocessing and augmentation  
- **NumPy / Pandas** – numerical operations and dataset handling  
- **Matplotlib** – plotting and Grad-CAM output visualization  

Install all dependencies using:
```bash
pip install -r requirements.txt


## Workflow

Dataset Loading – Import and split the dataset into train and test sets.

Preprocessing – Resize, normalize, and augment images to improve model generalization.

Model Training – Train CNNs (VGG16 and ResNet50) on lung images.

Evaluation – Compute accuracy, precision, recall, and F1-score.

Grad-CAM Visualization – Generate heatmaps showing tumor-affected regions.

##Results
Metric	Score
Accuracy	~96%
Precision	95%
Recall	94%
F1-score	94.5%

