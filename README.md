# Digit Classifier

A simple convolutional neural network trained on the MNIST dataset to classify handwritten digits.  
Implemented using Keras and trained in Google Colab.

## Dataset

- **MNIST**: 60,000 training images & 10,000 test images
- Grayscale, 28×28 pixels, 10 digit classes (0–9)

## Model Architecture

Basic CNN architecture including:

- Convolutional layers
- Max pooling
- Dense layers
- Softmax output layer for classification

## Training

- Optimizer: Adam
- Loss: Categorical cross-entropy
- Metrics: Accuracy
- Trained for multiple epochs with validation split

## Results

- Achieved high test accuracy on MNIST (near state-of-the-art for a simple model)

## Running the Notebook

1. Open the `.ipynb` file in Google Colab or locally
2. Run all cells to train and evaluate the model
