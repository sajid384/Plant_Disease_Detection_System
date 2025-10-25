# 🌿 Plant Disease Detection System (AI + Flask + Next.js)

An intelligent **Plant Disease Detection System** that identifies various crop and leaf diseases using a **Deep Learning (CNN model)** trained on Kaggle’s **PlantVillage Dataset**.  
The system provides a user-friendly **Next.js frontend** and a **Flask backend** for real-time predictions.

---

## 🧠 Overview

This project helps farmers and agricultural researchers automatically detect plant leaf diseases through image recognition.  
Users can upload a photo of a plant leaf, and the AI model predicts whether the leaf is **healthy** or affected by a **specific disease**.

The project combines **AI model inference**, **Flask backend API**, and a **Next.js frontend** for an interactive experience.

---

## 🚀 Features

### 🌾 AI Model (Deep Learning)
- Trained using **Kaggle’s PlantVillage Dataset**  
- Uses **Convolutional Neural Network (CNN)** for image classification  
- Detects multiple plant diseases with high accuracy  
- Model stored as `.h5` file for real-time predictions  

### 🧩 Flask Backend (API Server)
- Handles AI model loading and prediction requests  
- Accepts image uploads through REST API  
- Returns JSON responses (disease name + confidence score)  
- Developed using **Flask**, **TensorFlow**, and **Keras**

### 💻 Next.js Frontend (User Interface)
- Built with **Next.js (React Framework)**  
- Simple interface for uploading leaf images  
- Displays predicted disease name and model confidence  
- Responsive and optimized for mobile & desktop  
- Integrated seamlessly with Flask backend  

### 🔗 Full-Stack Integration
- **Flask backend** runs as API server  
- **Next.js frontend** interacts via HTTP requests  
- Secure and efficient communication between both ends  

### 📊 Dataset
- **Source:** [Kaggle – PlantVillage Dataset](https://www.kaggle.com/emmarex/plantdisease)  
- Thousands of labeled images of healthy and diseased leaves  
- Preprocessed and augmented before model training  

### ⚙️ Technologies Used

| Layer | Technology |
|-------|-------------|
| **Frontend** | Next.js, React, Tailwind CSS |
| **Backend** | Flask (Python), TensorFlow/Keras |
| **Model Training** | CNN (Convolutional Neural Network) |
| **Dataset** | PlantVillage (Kaggle) |
| **Deployment Ready** | Compatible with Render, Vercel, or AWS |

---
## 🧠 Model Training Summary
- **Dataset:** PlantVillage (Kaggle)  
- **Preprocessing:** Resizing, normalization, and augmentation  
- **Architecture:** Convolutional Neural Network (CNN)  
- **Optimizer:** Adam  
- **Loss Function:** Categorical Crossentropy  
- **Metric:** Accuracy  
- **Model Output:** `plant_disease_model.h5`

---

## 🧪 How It Works

1. User uploads a leaf image from the frontend (Next.js).  
2. Image is sent to Flask backend via API.  
3. Backend loads the CNN model and predicts disease.  
4. Flask returns the prediction result (disease name + confidence).  
5. Frontend displays the result in an attractive, user-friendly layout.  

---

## 🧑‍💻 Author

**👨‍🔬 Syed Sajid Hussain**  
AI Developer & Full Stack Engineer  
- 🔗 GitHub: [@sajid384](https://github.com/sajid384)  
- 🧠 Specialized in Artificial Intelligence, Flask, and Next.js  
- 💼 Focused on building smart and modern AI-based web applications

