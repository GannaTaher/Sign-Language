# 🤟 Sign Language Recognition System

> A real-time sign language detection system that uses a camera to capture hand gestures and recognizes letters or words using a trained CNN model — with a full graphical interface.

---

## 📌 Overview

This system allows users to communicate through sign language by simply showing their hand in front of a camera. The application detects the hand in real time, processes the image, and uses a **Convolutional Neural Network (CNN)** to classify the gesture into the corresponding letter or word.

The project is built in Python with a complete GUI, making it accessible without any command-line interaction. It supports training your own model, importing existing ones, and generating or importing datasets — all from within the interface.

---

## ⚙️ How It Works

1. **Camera captures** the hand in real time
2. **Detector** locates the hand, draws landmarks, and crops the region of interest
3. **Preprocessing** cleans and normalizes the image for the model
4. **CNN model** classifies the gesture and predicts the corresponding sign
5. **GUI displays** the prediction instantly on screen

---

## 🧩 System Components

| Component | Role |
|---|---|
| **Detector** | Hand detection, landmark drawing, image cropping |
| **CNN** | Model training, prediction, save/load functionality |
| **Helper** | Dataset management, validation, import/export (CSV & HDF5) |
| **Main** | Camera control, component orchestration, UI logic |
| **GUI** | Full graphical interface for all system interactions |

---

## 🧠 CNN Model

- Architecture: Conv2D → MaxPooling → Dense → Dropout
- Data pipeline: splitting, normalization, augmentation
- Evaluation metrics: Accuracy, Precision, Recall, F1 Score, ROC/AUC, Confusion Matrix
- Flexible complexity levels with upsampling/downsampling support
- Supports saving and loading trained models

---

## 🛠️ Built With

- **Language:** Python
- **Deep Learning:** CNN (Convolutional Neural Network)
- **Computer Vision:** OpenCV, MediaPipe
- **GUI:** Tkinter
- **Data:** CSV & HDF5 format support

---

## 🎯 Key Highlights

- ✅ Real-time hand detection and gesture recognition
- ✅ Train, import, or generate your own model and dataset from the GUI
- ✅ Full evaluation metrics tracked per training session
- ✅ Modular architecture — each component works independently
- ✅ No coding required to use — everything runs through the interface

---

## 🎥 Demo

[▶ Watch Demo](https://youtube.com/your-video-link)
