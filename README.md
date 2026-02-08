# Bone Age Detection using CNN

## 📌 Project Overview
This project aims to build a deep learning model that estimates the bone age of a patient from hand X-ray images using a Convolutional Neural Network (CNN). Bone age estimation is a critical task in medical diagnosis and pediatric care, helping to assess growth disorders and developmental abnormalities.

---

## 📁 Dataset
The dataset used in this project is the **RSNA Pediatric Bone Age Challenge** dataset from **Kaggle**.

👉 **Kaggle Link:** https://www.kaggle.com/datasets/kmader/rsna-bone-age :contentReference[oaicite:1]{index=1}

The dataset contains:
- Hand X-ray images of pediatric patients
- Corresponding bone age (in months)
- Gender labels

---

## 🛠 Technologies & Tools
- Python  
- Convolutional Neural Networks (CNN)  
- TensorFlow  
- OpenCV  
- NumPy  

---


---

## 📊 How It Works
1. **Data Loading & Preprocessing**  
   - Load X-ray images and corresponding labels (bone age)
   - Resize and normalize images
   - Split into train, validation, and test sets

2. **Model Training**  
   - Build a CNN model  
   - Train the model to predict bone age

3. **Evaluation**  
   - Evaluate model performance using metrics like MAE (Mean Absolute Error)

---

## 📌 Results
Results can vary depending on model architecture and training strategy. You can experiment with different CNN architectures (e.g., ResNet, Inception, Transfer Learning).

---

## 📥 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/bone-age-detection-cnn.git
