# Natural Scene Image Classification Using CNN

## 📌 Project Overview

Natural Scene Image Classification Using CNN is a deep learning-based image classification application that identifies and categorizes natural scene images into different classes using a Convolutional Neural Network (CNN).

The system takes an input image, processes it, and predicts the category to which the image belongs. It uses a trained CNN model and a Flask web application to provide predictions through a simple user interface.

The project demonstrates the application of Deep Learning and Computer Vision for automatic image recognition and classification.

## 🎯 Objectives

- To develop an image classification system using CNN.
- To classify natural scene images into six different categories.
- To understand image preprocessing and feature extraction.
- To train and use a deep learning model for image prediction.
- To integrate the trained model with a Flask web application.

## ✨ Features

- Upload an image through the web interface.
- Automatically preprocess the uploaded image.
- Predict the image category using a trained CNN model.
- Display the predicted scene category.
- Support for six different scene classes.
- Simple and user-friendly interface.
- Real-time prediction through the Flask application.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model development |
| CNN | Image classification |
| Flask | Web application development |
| NumPy | Numerical operations |
| HTML | Web page structure |
| CSS | Web page styling |
| Pillow | Image processing |

## 🧠 Classification Categories

The trained model classifies images into the following six categories:

1. Buildings
2. Forest
3. Glacier
4. Mountain
5. Sea
6. Street

## 🏗️ System Architecture

The application follows the workflow below:

```text
        User
         |
         v
   Upload Image
         |
         v
   Flask Web Application
         |
         v
   Image Preprocessing
    (150 x 150 pixels)
         |
         v
    Trained CNN Model
         |
         v
   Feature Extraction
         |
         v
   Image Classification
         |
         v
   Predicted Category
         |
         v
   Display Result
```

## 💻 Technologies and Model Details

- **Model:** Convolutional Neural Network (CNN)
- **Framework:** TensorFlow / Keras
- **Input Image Size:** 150 × 150 pixels
- **Number of Classes:** 6
- **Saved Model:** `saved_models/intel_model.h5`
- **Backend:** Flask
- **Prediction Endpoint:** `/predict`

The CNN model learns image features such as edges, textures, patterns, and shapes to distinguish between different scene categories.

## 📂 Project Structure

```text
Natural-Scene-Image-Classification/
│
├── app.py
│
├── saved_models/
│   └── intel_model.h5
│
├── static/
│
├── templates/
│   └── index.html
│
├── requirements.txt
│
└── README.md
```

*Note: Update the structure above if your actual project contains additional files or folders.*

## ⚙️ Installation and Execution

### Prerequisites

- Python installed on your system.
- VS Code or PyCharm.
- Basic knowledge of Python.
- Required Python libraries.

### Step 1: Clone the Repository

```bash
git clone https://github.com/2300033708/Natural-Scene-Image-Classification-using-CNN
```

### Step 2: Navigate to the Project Folder

```bash
cd Natural-Scene-Image-Classification
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install tensorflow flask numpy pillow
```

### Step 5: Run the Application

```bash
python app.py
```

### Step 6: Open the Application

Open the local Flask URL displayed in your terminal, usually:

```text
http://127.0.0.1:5000/
```

Upload an image to view the predicted scene category.

## 🔍 Working Process

1. The user opens the Flask web application.
2. The user uploads a natural scene image.
3. The application receives the uploaded image.
4. The image is resized to 150 × 150 pixels.
5. The processed image is passed to the saved CNN model.
6. The model predicts the corresponding scene category.
7. The predicted category is displayed on the web page.

## 🧪 Testing

The application can be tested using sample images from all six categories.

| Test Case | Input | Expected Result |
|---|---|---|
| 1 | Building image | Buildings |
| 2 | Forest image | Forest |
| 3 | Glacier image | Glacier |
| 4 | Mountain image | Mountain |
| 5 | Sea image | Sea |
| 6 | Street image | Street |

Testing should also include invalid file uploads and checking whether the application displays prediction results correctly.

## ⚠️ Limitations

- Prediction accuracy depends on the quality and diversity of training data.
- Images that are unclear or contain multiple scene types may produce incorrect predictions.
- The model supports only the six trained categories.
- The application depends on the availability of the trained model file.
- The current implementation is designed as an academic project rather than a production-scale image recognition system.

## 🚀 Future Enhancements

- Improve classification accuracy using data augmentation.
- Experiment with advanced CNN architectures.
- Add more scene categories.
- Improve the user interface and prediction visualization.
- Deploy the application on a cloud platform.
- Display prediction confidence scores.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Convolutional Neural Networks.
- Image preprocessing and resizing.
- Deep learning model training and prediction.
- Working with TensorFlow and Keras.
- Integrating machine learning models with Flask.
- Developing a web-based image classification application.

## 👩‍💻 Author

**Boggavarapu Naga Sai Lakshmi Nishitha**

Project: Natural Scene Image Classification Using CNN

Technologies: Python, TensorFlow, CNN, Flask, Computer Vision

---

⭐ If you find this project useful, consider giving the repository a star!
