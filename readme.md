# 🐾 Animal Image Classification using Custom CNN

## 📌 Overview

This project focuses on building a **deep learning-based image classification system** that categorizes animal images into **nine predefined classes** using the dataset:

## 📌 Dataset

👉 https://www.kaggle.com/datasets/alessiocorrado99/animals10h

The system is designed to explore how **custom Convolutional Neural Networks (CNNs)** can be used for image classification tasks without relying on pretrained architectures such as ResNet or VGG.

---

## 🎯 Project Aim

The main objective of this project is to:

- Classify animal images into 9 categories
- Improve classification accuracy using deep learning techniques
- Explore preprocessing, augmentation, and class balancing strategies
- Evaluate performance using appropriate metrics

---

## ❓ Research Questions

This project investigates the following key questions:

- What preprocessing techniques are required for image classification?
- How can class imbalance be effectively handled?
- Should data augmentation or sampling techniques be used?
- Which model architecture achieves the best accuracy?
- What evaluation metrics are most suitable for performance assessment?

---

## 🧠 Methodology

### 1. Data Preparation

- Dataset manually cleaned to remove outliers (blurred, distorted, or irrelevant images)
- Images resized to **224 × 224 pixels**
- RGB format maintained for consistency

---

### 2. Handling Class Imbalance

- Data augmentation applied to increase diversity
- Techniques used to improve generalization across classes

---

### 3. Data Augmentation

Augmentation techniques were applied to:

- Improve dataset variability
- Reduce overfitting
- Improve model robustness

---

## 🏗️ CNN Architecture

A **custom Convolutional Neural Network (CNN)** was designed from scratch instead of using pretrained models.

### 🔹 Architecture Design

- Input layer: `224 × 224 × 3 (RGB)`
- Multiple convolutional layers:
  - Filters: 32 → 64 → 128 → 256 → 512
  - Kernel size: 3 × 3
  - Padding: SAME
- Each convolution block includes:
  - Batch Normalization
  - ReLU Activation
  - Max Pooling (2 × 2, stride 2)

- Global Average Pooling layer to reduce feature maps
- Fully connected layer (512 neurons)
- Dropout (50%) to reduce overfitting
- Output layer:
  - Softmax activation
  - Classification layer for 9 classes

---

## ⚙️ Key Techniques Used

- Custom CNN architecture (no pretrained models)
- Batch Normalization for stable training
- Dropout regularization (0.5)
- Data augmentation for generalization
- Image resizing for input consistency

---

## 📊 Evaluation

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

## 🌍 Applications

This system can be applied in:

- Wildlife monitoring and conservation
- Zoology research
- Education systems
- Agricultural and livestock management

---

## 💡 Motivation

Deep learning-based image classification enables automated recognition of animal species, reducing manual effort and improving accuracy in real-world classification tasks.

This project was designed to deepen understanding of CNN architectures by building one from scratch instead of using pretrained models.

---

## ⚠️ Limitations

- Performance depends heavily on dataset quality
- Requires large labeled datasets for better generalization
- No transfer learning used (may limit peak accuracy)

---

## 🚀 Future Improvements

- Integrate pretrained models (ResNet, EfficientNet)
- Improve handling of class imbalance using advanced sampling techniques
- Deploy model as a web or mobile application
- Add real-time classification support

---

## 👨‍💻 Author

**Rikesh Mandal**  
BSc Artificial Intelligence

---
