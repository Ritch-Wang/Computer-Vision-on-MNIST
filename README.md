# Computer-Vision-on-MNIST

# Computer Vision on MNIST

## Project Overview

This project is a self-learning computer vision project using the MNIST handwritten digit dataset. The goal of this project is to understand the full workflow of building, training, and evaluating a Convolutional Neural Network (CNN) for image classification.

The project focuses on recognising handwritten digits from `0` to `9` using TensorFlow/Keras.

This project was completed as part of my personal learning in computer vision, deep learning, and model evaluation.

---

## Purpose of the Project

The purpose of this project is to strengthen my understanding of:

- image classification
- data preprocessing
- convolutional neural networks
- model training
- model evaluation
- confusion matrix analysis
- interpreting training and validation performance

This project helped me understand how visual data is processed and how a CNN learns patterns from images.

---

## Dataset

The project uses the MNIST dataset.

MNIST contains handwritten digit images with:

- `60,000` training images
- `10,000` test images
- `10` digit classes from `0` to `9`
- grayscale images with a size of `28 x 28` pixels

Each image contains pixel values ranging from `0` to `255`.

The label represents the actual digit shown in the image.

---

## Project Workflow

The project follows these main steps:

1. Load the MNIST dataset
2. Explore the dataset structure
3. Visualise sample handwritten digits
4. Preprocess the image data
5. Build a CNN model
6. Compile and train the model
7. Use callbacks to improve training
8. Evaluate model performance
9. Analyse the confusion matrix
10. Save the best performing model

---

## Data Preprocessing

Before training the CNN, the image data is preprocessed.

The images are reshaped into:

```python
(28, 28, 1)
```

The `1` represents the grayscale channel.

Pixel values are normalised from the range `0–255` to `0–1` by dividing by `255`.

The labels are also converted using one-hot encoding so they can be used with a softmax output layer and categorical cross-entropy loss.

---

## Model Architecture

The model uses a Convolutional Neural Network built with TensorFlow/Keras.

The architecture includes:

- `Conv2D` layers for feature extraction
- `MaxPooling2D` layers for downsampling
- `Dropout` layers to reduce overfitting
- `Flatten` layer to convert feature maps into a 1D vector
- `Dense` layers for classification
- `Softmax` output layer for predicting digit probabilities

The model outputs probabilities for 10 possible classes:

```python
0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```

---

## Training Strategy

The model was compiled using:

- `RMSprop` optimizer
- `categorical_crossentropy` loss
- `accuracy` as the evaluation metric

The model was trained using a validation split to monitor performance on unseen validation data.

Callbacks were used during training:

| Callback | Purpose |
|---|---|
| `EarlyStopping` | Stops training when validation loss stops improving |
| `ModelCheckpoint` | Saves the best version of the model |
| `ReduceLROnPlateau` | Reduces the learning rate when improvement slows down |

These callbacks help make training more efficient and reduce overfitting.

---

## Evaluation Results

The CNN achieved strong baseline performance on the MNIST test dataset.

The model achieved approximately:

```python
Test Accuracy: 99.42%
Test Loss: 0.0188
```

The evaluation metrics were also strong:

```python
Precision: 0.9942
Recall: 0.9942
F1-score: 0.9942
```

These results show that the model was able to classify most handwritten digits correctly.

---

## Confusion Matrix Analysis

A confusion matrix was used to analyse the model’s predictions.

Most predictions were located on the diagonal of the confusion matrix, meaning the predicted digits matched the actual labels.

Only a small number of misclassifications occurred.

This suggests that the CNN learned useful digit patterns and generalised well to the test data.

---

## What I Learned

Through this project, I learned how to:

- load and inspect image data
- reshape image data for CNN input
- normalise pixel values
- apply one-hot encoding to labels
- build a CNN using TensorFlow/Keras
- use convolutional, pooling, dropout, flatten, and dense layers
- train a deep learning model
- use callbacks to improve the training process
- evaluate model performance using accuracy, precision, recall, and F1-score
- interpret a confusion matrix
- explain technical concepts in a clear and structured way

---

## Tools and Libraries Used

This project uses:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TensorFlow/Keras
- Scikit-learn

---

## Project Status

This project is completed as a baseline self-learning project.

Possible future improvements include:

- comparing CNN performance with a simple dense neural network
- adding data augmentation
- analysing misclassified digit examples
- testing different optimizers
- experimenting with different CNN architectures
- improving model explainability using visualisation methods

---

## Academic and Learning Note

This project was created for self-learning and portfolio development.

Some parts of the workflow were inspired by existing MNIST and Kaggle-style computer vision examples. My focus was to reproduce the workflow, understand each step, add my own explanations, and document what I learned.

The purpose of this project is not to claim the dataset or general MNIST workflow as original, but to demonstrate my learning process and practical understanding of computer vision fundamentals.

---

## Author

Ritch Rayawang  
