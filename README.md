# Machine Learning Introduction

## Overview

This project presents a practical introduction to supervised machine learning using a neural network for multiclass classification. The implementation is based on the classic Iris dataset and demonstrates the complete workflow of a machine learning pipeline, from exploratory data analysis to model evaluation.

The project was developed using Python, Scikit-learn, TensorFlow/Keras, and common data visualization libraries.

---

## Objective

The objective of this project is to:

* Load and explore a structured dataset
* Perform exploratory data analysis (EDA)
* Split the dataset into training and test sets
* Build a feedforward neural network (Multilayer Perceptron)
* Train and validate the model
* Evaluate performance using accuracy and confusion matrix
* Visualize training metrics (accuracy and loss)

---

## Dataset

The dataset used is the Iris dataset, available via Scikit-learn.

It contains:

* 150 samples
* 4 numerical features:

  * Sepal length
  * Sepal width
  * Petal length
  * Petal width
* 3 target classes:

  * Setosa
  * Versicolor
  * Virginica

This is a supervised multiclass classification problem.

---

## Technologies and Libraries

* Python 3.x
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow / Keras

---

## Project Structure

The project includes:

* Data loading and preprocessing
* Exploratory data analysis:

  * Descriptive statistics
  * Histograms
  * Correlation heatmap
* Model definition:

  * Sequential neural network
  * Dense layers with ReLU activation
  * Softmax output layer
* Model compilation:

  * Optimizer: Adam
  * Loss function: Sparse Categorical Crossentropy
  * Metric: Accuracy
* Model training with validation split
* Evaluation:

  * Accuracy score
  * Confusion matrix
* Visualization of:

  * Training vs validation accuracy
  * Training vs validation loss

---

## Model Architecture

The neural network architecture is composed of:

* Input layer with 4 features
* Hidden layer with 10 neurons (ReLU)
* Hidden layer with 8 neurons (ReLU)
* Output layer with 3 neurons (Softmax)

The softmax activation function enables probability distribution across the three classes.

---

## Training Configuration

* Test split: 20%
* Validation split (from training set): 20%
* Epochs: 50
* Optimizer: Adam
* Loss: sparse_categorical_crossentropy

---

## Results

The model achieves high accuracy on the test set, which is expected due to the structured and well-separated nature of the Iris dataset.

Performance is evaluated using:

* Accuracy score
* Confusion matrix
* Training and validation curves

---

## How to Run

1. Install the required dependencies:

```
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

2. Run the script:

```
python ml_introduction.py
```

3. The script will:

   * Display dataset statistics
   * Show exploratory visualizations
   * Train the neural network
   * Output accuracy
   * Display evaluation plots






