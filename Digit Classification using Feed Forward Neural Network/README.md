This project implements a Multi-Layer Perceptron (Feedforward Neural Network) in Python using TensorFlow/Keras to classify 28x28 grayscale handwritten digits (0–9) from the MNIST dataset.

Key Features & Workflow
Data Preprocessing:

Loads mnist_train.csv and mnist_test.csv.

Extracts target labels and reshapes image pixels into 784-dimensional feature vectors.

Normalizes pixel intensity values from [0, 255] to [0.0, 1.0].

Model Architecture:

Input Layer: 784 nodes.

Hidden Layer 1: 128 units (ReLU activation).

Hidden Layer 2: 64 units (ReLU activation).

Output Layer: 10 units (Softmax activation for multi-class classification).

Training & Optimization:

Optimizer: Adam

Loss Function: sparse_categorical_crossentropy

Trained for 10 epochs with a batch size of 32 and a 10% validation split.

Evaluation & Visualization:

Plots epoch-wise training vs. validation Accuracy and Loss curves.

Visualizes sample predictions, highlighting both correctly and incorrectly classified digit images.

Model Performance
Final Test Accuracy: 97.41%

Total Parameters: 109,386