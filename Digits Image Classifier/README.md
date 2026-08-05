# Digits Image Classifier

## Overview

This repository contains a Convolutional Neural Network (CNN) built to classify images of handwritten digits into 10 distinct categories (0 through 9) using the MNIST dataset. The project leverages TensorFlow and Keras to handle data preprocessing, model training, and image inference.

## Tech Stack

* **Libraries:** NumPy, TensorFlow, and Keras.


* **Model Format:** Supports saving and loading models in the Keras SavedModel format (`.keras`).



## Dataset

This project utilizes the classic **MNIST handwritten digits dataset**, which is included directly in this repository for ease of use. To train and evaluate the model, the data is organized in a specific directory structure:

* The data pipeline expects the MNIST dataset images to be located in the `dataset/train` directory.


* The images represent 10 classes, corresponding to the digits 0-9.


* Images are automatically resized to 128x128 pixels during loading.


* The `ImageDataGenerator` processes images in batches of 32.


* The pipeline applies a `0.2` validation split to separate the data into training and validation subsets.


* All image pixel values are rescaled from [0,255] to a [0,1] range for normalization before being fed into the model.



## Model Architecture

The neural network is built using the Keras Sequential API.

* **Input Layer:** A 2D Convolutional layer with 32 filters (3x3 kernel), ReLU activation, accepting 128x128x3 image inputs.


* **Pooling:** A 2x2 Max Pooling layer.


* **Hidden Layer:** A second 2D Convolutional layer with 64 filters (3x3 kernel) and ReLU activation, followed by another 2x2 Max Pooling layer.


* **Flattening:** A Flatten layer to convert the 2D feature maps into a 1D vector.


* **Dense Layer:** A fully connected Dense layer with 128 units and ReLU activation.


* **Output Layer:** A final Dense layer with 10 units and a softmax activation function to output class probabilities.



## Training Configuration

* **Optimizer and Loss:** The model is compiled using the `adam` optimizer and the `categorical_crossentropy` loss function.


* **Metrics:** The primary metric tracked during training is `accuracy`.


* **Epochs and Callbacks:** The training loop is set for 15 epochs, but it implements an `EarlyStopping` callback.


* **Early Stopping Details:** This callback monitors the validation loss, stops training if it does not improve for 2 epochs, and restores the best model weights.



## Prediction and Inference

The codebase includes logic for evaluating test data and predicting single images.

* The prediction script loads an image (e.g., `test.jpg`), resizes it to the target 128x128 dimensions, and normalizes it.


* The script expands the image dimensions to match the expected batch shape `(1, 128, 128, 3)` before passing it to the model.


* The model outputs a prediction array, which is parsed using `np.argmax` to identify the most likely class index and its confidence percentage.


* A pre-trained model can be loaded from disk (e.g., `model.keras`) to run these evaluations without retraining.