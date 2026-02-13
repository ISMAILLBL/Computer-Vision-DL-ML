# 😀 Facial Expression Recognition (Computer Vision - ML & DL)

This project implements an automatic **facial emotion recognition
system** using both **Machine Learning** and **Deep Learning**
approaches.

The goal is to classify human emotions from face images: \> Happiness,
Sadness, Anger, Fear, Surprise and Neutral

The project compares classical computer vision pipelines (feature
extraction + ML models) with modern deep learning architectures (CNN,
VGG, ResNet).

------------------------------------------------------------------------

## 📊 Project Pipeline

Image Dataset → Preprocessing → Feature Extraction → ML Models → Deep
Learning Models → Evaluation & Comparison

------------------------------------------------------------------------

## 📁 Project Structure

    ├── ML - KNN, RandomForest, LogisticRegression.ipynb
    ├── CNN.ipynb
    ├── MLP.ipynb
    ├── VGG.ipynb
    ├── Resnet50.ipynb
    ├── README.md

------------------------------------------------------------------------

## 🧠 Approaches Implemented

### 1️⃣ Machine Learning (Baseline Models)

Traditional computer vision pipeline:

1.  Face preprocessing
2.  Feature extraction
3.  Classification

#### Feature Descriptors

-   HOG (Histogram of Oriented Gradients)
-   LBP (Local Binary Patterns)
-   Feature fusion (HOG + LBP)

#### ML Algorithms

-   K‑Nearest Neighbors (KNN)
-   Random Forest
-   Logistic Regression
-   Support Vector Machine (SVM)

------------------------------------------------------------------------

### 2️⃣ Deep Learning Models

#### Custom CNN

Learns hierarchical visual features directly from images.

#### MLP (Fully Connected Network)

Baseline neural network without spatial feature extraction.

#### Transfer Learning Models

-   VGG
-   ResNet50

These pretrained architectures improve performance by learning complex
visual representations.

------------------------------------------------------------------------

## 🖼 Dataset

-   Face images labeled with emotions
-   Multiple classes: happy, sad, angry, fear, surprise, neutral
-   Contains class imbalance (handled using augmentation)

### Preprocessing

-   Face detection & cropping
-   Resizing & normalization
-   Data augmentation:
    -   rotation
    -   flipping
    -   zoom
    -   lighting variations

------------------------------------------------------------------------

## 📈 Evaluation Metrics

Models are evaluated using:

-   Accuracy
-   Precision
-   Recall
-   F1‑Score
-   Confusion Matrix

Goal: Compare ML vs DL performance.

------------------------------------------------------------------------

## 🚀 How to Run

### Install dependencies

    pip install numpy pandas matplotlib seaborn scikit-learn tensorflow keras opencv-python

### Launch notebooks

    jupyter notebook

Run notebooks in this order:

1.  ML models
2.  CNN
3.  MLP
4.  VGG
5.  ResNet50

------------------------------------------------------------------------

## 🛠 Technologies Used

-   Python
-   OpenCV
-   Scikit‑learn
-   TensorFlow / Keras
-   Computer Vision
-   Deep Learning

------------------------------------------------------------------------

## 📊 Key Result

Deep Learning models outperform classical ML methods, while ML models
remain useful as interpretable baselines.

------------------------------------------------------------------------

## 🔮 Future Improvements

-   Real‑time webcam emotion detection
-   Model deployment (API / Web app)
-   Mobile integration
-   Larger dataset training

------------------------------------------------------------------------

## 👨‍💻 Authors

Ismail Boulaich and team

------------------------------------------------------------------------

## 📜 License

Academic use
