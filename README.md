# Smart Paddy Disease Detection and Farmer Community System

Developed by **Team ARGOLENS**, this is a mobile-assisted agricultural system designed to help farmers detect paddy (rice) leaf diseases—including **offline disease detection** on mobile devices—and connect within a farmer community.

---

## 📌 Project Overview

- **Purpose:** Assist farmers in identifying paddy leaf conditions quickly and reliably, even in low-connectivity or offline field environments, alongside backend services and community features.
- **Mobile Application (`argolens/`):** Built with **Flutter** for cross-platform mobile usage, integrating offline AI inference via a TensorFlow Lite model and label file.
- **Backend Service (`backend/`):** Built with **Node.js** to handle server-side operations and APIs.
- **AI Training & Inference (`ai/`):** Includes the CNN model training pipeline, evaluation charts (`results/`), and inference script.

---

## 🧠 AI Model Training & Offline Disease Detection

The **AI model training and offline disease detection** component of this project was trained, exported, and implemented by **Ma Ei Ei Phyo Hlaing** (Team ARGOLENS).

- **Dataset & Custom `not_paddy` Class:** Trained using a Kaggle paddy disease dataset (**Paddy-Disease-Classification**) and extended with **`not_paddy`** as a custom class so non-paddy or unrelated images can be identified/filtered rather than misclassified as a paddy disease. *(Raw training/test image folders are excluded from this repository.)*
- **CNN Model Training:** Built and trained a Convolutional Neural Network (CNN) model (`224x224` input resolution, 10 epochs, Adam optimizer, `sparse_categorical_crossentropy`) using TensorFlow/Keras (`train_model.py`), and generated accuracy and loss graphs under `results/`.
- **`.tflite` Export & Offline Mobile Detection:** Converted the trained model to `.tflite` (~42.6 MB) paired with a label `.txt` file so the Flutter app can perform **offline paddy leaf disease detection** directly on the device without requiring an internet connection, alongside inference support in `train_model_main.py`. *(Raw training/test image folders are not stored in this repository.)*

---

## 👥 Team ARGOLENS — Members

- **Ma May Myat Noe**
- **Ma Sat Wai Lwin**
- **Mg Thiha Zaw**
- **Ma Ei Ei Phyo Hlaing** — AI Model Training & Offline Disease Detection
- **Ma Thant Thiri Wai**

---

## 📁 Repository Structure

- `argolens/` — Flutter application source code and offline model/label assets
- `backend/` — Node.js backend source code (excluding `.env`, `firebase-service-account.json`, and `node_modules/`)
- `ai/` — AI training script (`train_model.py`), inference script (`train_model_main.py`), and training graphs (`results/`)
- `data.json` — Supporting JSON data file
