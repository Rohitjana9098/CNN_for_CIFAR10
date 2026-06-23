# CNN_for_CIFAR10
# CNN for CIFAR-10 Image Classification

A Convolutional Neural Network (CNN) built to classify images from the classic **CIFAR-10** dataset. This project demonstrates data preprocessing, CNN architecture design, model training, evaluation, and visualization of results using Python and deep learning frameworks.

---

## 🚀 Features

Dataset Pipeline: Automatic downloading and normalization of the CIFAR-10 dataset.
Data Augmentation: Includes random cropping, horizontal flipping, and rotation to reduce overfitting.
Custom CNN Architecture: Built with convolutional layers, max-pooling, batch normalization, dropout for regularization, and fully connected dense layers.
Performance Metrics: Tracks accuracy and loss for both training and validation sets.
Evaluation: Generates a confusion matrix and a classification report (precision, recall, F1-score) to pinpoint model strengths and weaknesses.

---

## 📊 Dataset Overview

The **CIFAR-10** dataset consists of 60,000 $32 \times 32$ color images across 10 distinct classes (6,000 images per class). There are 50,000 training images and 10,000 test images.

The 10 classes are:
1. Airplane 
2. Automobile 
3. Bird 
4. Cat 
5. Deer 
6. Dog 
7. Frog 
8. Horse 
9. Ship 
10. Truck 

---

## 🛠️ Tech Stack & Requirements
Language:** Python 3.8+
Deep Learning Framework:PyTorch (or TensorFlow
* **Libraries:** NumPy, Matplotlib, Scikit-learn

To install the required dependencies, run:

```bash
pip install -r requirements.txt
