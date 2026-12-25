# MNIST Handwritten Digit Classification using PyTorch

A handwritten digit classification project built using **PyTorch** and a **Feed-Forward Neural Network (Multilayer Perceptron)**. The model is trained on the MNIST dataset to recognize handwritten digits from 0 to 9.

## Overview

The MNIST dataset consists of 70,000 grayscale images of handwritten digits. Each image has a resolution of 28 × 28 pixels.

This project implements a complete deep learning pipeline, including:
- Dataset loading and preprocessing
- Neural network architecture design
- Model training using backpropagation
- Loss optimization using Adam
- Model evaluation and accuracy calculation
- Individual image prediction
- Saving trained model parameters

## Model Architecture

The project uses a Feed-Forward Neural Network (FNN) with the following architecture:

| Layer | Configuration |
|---|---|
| Input Layer | 784 neurons (28 × 28) |
| Hidden Layer 1 | 128 neurons + ReLU |
| Hidden Layer 2 | 64 neurons + ReLU |
| Output Layer | 10 neurons |

The output layer represents the ten possible digit classes (0–9).

## Technologies Used

- Python
- PyTorch
- Torchvision
- Matplotlib

## Dataset

**MNIST (Modified National Institute of Standards and Technology)**

- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Classes: 10 (digits 0–9)

The dataset is automatically downloaded using `torchvision.datasets.MNIST`.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/MNIST-Handwritten-Digit-Classification.git
```

### 2. Navigate to the project directory

```bash
cd MNIST-Handwritten-Digit-Classification
```

### 3. Create a virtual environment (optional)

```bash
python -m venv venv
```

Activate it:

**macOS/Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install torch torchvision matplotlib
```

### 5. Run the project

```bash
python main.py
```

The MNIST dataset will be downloaded automatically if it is not already available.

## Training Configuration

| Parameter | Value |
|---|---|
| Epochs | 5 |
| Batch Size | 64 |
| Learning Rate | 0.001 |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |
| Activation Function | ReLU |

## Model Evaluation

The model is evaluated using the 10,000 testing images.

Accuracy is calculated using:

```python
accuracy = 100 * correct / total
```

The program displays the overall classification accuracy after training.

## Individual Image Prediction

The project also supports testing an individual image from the MNIST test dataset.

It displays:
- The handwritten digit image
- Actual label
- Model prediction

## Saving the Model

The trained model parameters are saved in:

```text
mnist_model.pth
```

This allows the trained model to be loaded later without repeating the training process.

## Project Structure

```text
MNIST-Handwritten-Digit-Classification/
│
├── main.py
├── mnist_model.pth
├── data/
└── README.md
```

*Note: `data/` and `mnist_model.pth` are generated locally when the project runs.*

## Learning Outcomes

Through this project, I explored:

- Fundamentals of Artificial Neural Networks
- Feed-Forward Neural Networks and MLP architecture
- Tensor manipulation and data preprocessing
- Forward propagation and backpropagation
- Gradient descent and optimization
- Multi-class classification
- Model evaluation and prediction using PyTorch


**Built with Python and PyTorch.**
