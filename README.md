# Big Cats Image Classification Using Artificial Intelligence

## Project Information

**Project Name:** Big Cats Image Classification Using Artificial Intelligence

**Internship:** DecodeLabs Industrial Training Program 2026

**Project Number:** Project 4

**Author:** Muhammad Jawad

**Domain:** Artificial Intelligence | Deep Learning | Computer Vision

---

# Project Overview

This project presents a deep learning-based image classification system for identifying four species of big cats: Cheetah, Leopard, Lion, and Tiger. The model is developed using TensorFlow and Keras with transfer learning to classify images accurately.

The project demonstrates a complete deep learning workflow, including dataset exploration, preprocessing, data augmentation, model training, evaluation, and model saving. It provides practical experience in applying convolutional neural networks (CNNs) to image classification tasks.

---

# Objectives

- Develop an AI-based image classification model.
- Classify four different species of big cats.
- Apply transfer learning using a pre-trained CNN.
- Improve model performance through image augmentation.
- Evaluate the model using standard classification metrics.
- Save the trained model for future inference.

---

# Dataset

**Dataset Source**

https://www.kaggle.com/datasets/patriciabrezeanu/big-cats-image-classification-dataset

The dataset contains images belonging to four categories.

| Class |
|--------|
| Cheetah |
| Leopard |
| Lion |
| Tiger |

Each image is resized to **224 × 224 pixels** before training.

---

# Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Kaggle Notebook

---

# Project Workflow

The project follows a complete deep learning pipeline.

1. Import required libraries.
2. Load the dataset.
3. Explore dataset structure.
4. Display sample images.
5. Create a DataFrame.
6. Split the dataset into training, validation, and testing sets.
7. Apply image augmentation.
8. Create image generators.
9. Build the CNN model using transfer learning.
10. Compile the model.
11. Train the model.
12. Plot training and validation graphs.
13. Evaluate the model.
14. Generate the classification report.
15. Generate the confusion matrix.
16. Save the trained model.

---

# Project Structure

```text
Big-Cats-Image-Classification/
│
├── Big_Cats_Classification.ipynb
├── README.md
├── requirements.txt
├── best_big_cats_model.keras
│
├── dataset/
│
├── images/
│
└── outputs/
```

---

# Data Preprocessing

The following preprocessing techniques were applied:

- Dataset exploration
- Image resizing
- Data normalization
- Train-validation-test split
- Image augmentation
- Data generators

---

# Image Augmentation

The training dataset uses image augmentation to improve model generalization.

Applied transformations include:

- Rotation
- Horizontal Flip
- Width Shift
- Height Shift
- Zoom
- Shear
- Rescaling

---

# Model Architecture

Transfer Learning Model:

- EfficientNetB0

Classification Head:

- Global Average Pooling
- Dense Layer (ReLU)
- Dropout Layer
- Dense Output Layer (Softmax)

---

# Hyperparameters

| Parameter | Value |
|-----------|------:|
| Image Size | 224 × 224 |
| Batch Size | 32 |
| Epochs | 20 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Categorical Crossentropy |
| Activation Function | Softmax |

---

# Training Strategy

The following callbacks were used during training:

- EarlyStopping
- ReduceLROnPlateau
- ModelCheckpoint

These callbacks help prevent overfitting, reduce the learning rate when validation performance plateaus, and save the best-performing model.

---

# Evaluation Metrics

Model performance is evaluated using:

- Test Accuracy
- Test Loss
- Classification Report
- Confusion Matrix

---

# Results

The trained model successfully classifies images into one of the following categories:

- Cheetah
- Leopard
- Lion
- Tiger

Training and validation accuracy and loss graphs are generated to analyse learning performance.

---

# Future Improvements

Possible future enhancements include:

- Increase dataset size
- Fine-tune pretrained layers
- Deploy using Streamlit
- Deploy using Flask
- Real-time webcam classification
- Mobile application deployment
- REST API integration
- TensorFlow Lite conversion
- ONNX model export

---

# Learning Outcomes

This project provides practical experience in:

- Artificial Intelligence
- Deep Learning
- Computer Vision
- Transfer Learning
- Convolutional Neural Networks
- Image Classification
- Data Augmentation
- TensorFlow
- Keras
- Model Evaluation

---

# Installation

Clone the repository.

```bash
git clone https://github.com/your-username/Big-Cats-Image-Classification.git
```

Move into the project directory.

```bash
cd Big-Cats-Image-Classification
```

Install the required packages.

```bash
pip install -r requirements.txt
```

---

# Running the Project

Launch the Jupyter Notebook or Kaggle Notebook and execute all cells sequentially.

```bash
jupyter notebook
```

or open the notebook directly in Kaggle.

---

# Model Output

The trained model is saved as:

```text
best_big_cats_model.keras
```

This model can be loaded later for inference or deployment.

---

# Author

Muhammad Jawad

Bachelor of Science in Artificial Intelligence

FAST – National University of Computer and Emerging Sciences

AI Engineering Intern

---

# License

This project is released under the MIT License.

---

# Acknowledgement

This project was completed as part of the DecodeLabs Industrial Training Program 2026. It demonstrates the practical application of deep learning and transfer learning techniques for image classification using TensorFlow and Keras.
