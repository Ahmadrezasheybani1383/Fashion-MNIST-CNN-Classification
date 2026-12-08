Fashion-MNIST Image Classification

An end-to-end image classification project using Python, TensorFlow, Keras, and Convolutional Neural Networks.

PROJECT OVERVIEW

The goal of this project is to classify grayscale clothing images into 10 different categories using deep learning techniques.

The project covers the complete workflow, from loading and preprocessing image data to building, training, and evaluating CNN models.

DATASET

This project uses the Fashion-MNIST dataset.

Dataset characteristics:

- 28 × 28 grayscale images
- 10 clothing categories
- 60,000 training images
- 10,000 test images

The original IDX dataset files are required to run the notebook. Dataset files are not included in this repository.

TECHNOLOGIES AND LIBRARIES

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

PROJECT WORKFLOW

1. Loading and preprocessing raw IDX files
2. Creating training and validation datasets
3. Building data pipelines using TensorFlow
4. Applying data augmentation with Keras preprocessing layers
5. Designing configurable CNN architectures
6. Comparing Flatten and Global Average Pooling
7. Training and evaluating deep learning models
8. Using model checkpoints
9. Analyzing prediction uncertainty
10. Evaluating classification performance using confusion matrices, precision, recall, and F1-score

MODEL ARCHITECTURE

The CNN models use the following components:

- Convolutional layers
- Batch Normalization
- ReLU activation
- Max Pooling and Average Pooling
- Dropout
- Flatten and Global Average Pooling
- Dense output layer with Softmax activation

EXPERIMENTAL RESULTS

Two training strategies were evaluated on the test dataset.

Training from scratch for 20 epochs achieved 91.73% test accuracy.

Checkpoint-based training with 11 total epochs achieved 91.54% test accuracy.

The notebook also includes detailed classification metrics and confusion matrix analysis.

HOW TO RUN

1. Clone this repository from GitHub.
2. Install the required Python libraries.
3. Download the Fashion-MNIST dataset.
4. Place the dataset files in the appropriate local directory.
5. Open the notebook using Jupyter Notebook or VS Code.
6. Run the notebook cells in order.

AUTHOR

Ahmadreza Sheybani

Python Developer | Machine Learning and Deep Learning

GitHub: https://github.com/Ahmadrezasheybani1383
