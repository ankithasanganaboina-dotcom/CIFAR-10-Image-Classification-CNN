# CIFAR-10 Image Classification Using CNN

## Project Overview

This project implements an image classification model using a Convolutional Neural Network (CNN) to classify images into 10 different categories from the CIFAR-10 dataset.

The model uses convolutional layers, max pooling, and dense layers to learn image features and perform multi-class classification.

## Dataset

The project uses the **CIFAR-10 dataset**, which contains 60,000 color images across 10 classes.

- Training images: 50,000
- Testing images: 10,000
- Image dimensions: 32 × 32 pixels
- Color channels: 3 (RGB)
- Number of classes: 10

### Image Categories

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

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Project Workflow

### 1. Data Loading
- Loaded the CIFAR-10 dataset using TensorFlow Keras.
- Separated the training and testing datasets.
- Examined dataset dimensions.

### 2. Data Preprocessing
- Normalized pixel values from the range 0–255 to 0–1.
- Prepared image data for CNN training.

### 3. CNN Model Architecture

Built a Sequential CNN model consisting of:

| Layer | Configuration |
|---|---|
| Convolutional Layer 1 | 32 filters, 3×3 kernel, ReLU |
| Max Pooling 1 | 2×2 |
| Convolutional Layer 2 | 64 filters, 3×3 kernel, ReLU |
| Max Pooling 2 | 2×2 |
| Flatten | Converts feature maps into a vector |
| Dense Layer | 128 neurons, ReLU |
| Output Layer | 10 neurons, Softmax |

### 4. Model Compilation

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy

### 5. Model Training

- Epochs: 5
- Batch Size: 64
- Training Samples: 50,000

## Model Performance

The trained CNN model achieved the following results:

| Metric | Result |
|---|---:|
| Training Accuracy (Final Epoch) | 74.74% |
| Test Accuracy | 70.28% |
| Test Loss | 0.8706 |

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/ankithasanganaboina-dotcom/CIFAR-10-Image-Classification-CNN.git
   ```

2. Install the required libraries:

   ```bash
   pip install tensorflow
