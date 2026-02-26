# Building a Simple FNN for Energy Prediction

This repository contains a simple Feedforward Neural Network (FNN) built using TensorFlow and Keras. The model is designed to predict energy consumption based on various environmental factors.

## Overview
Accurate energy prediction is crucial for efficient power distribution and management. This project demonstrates how to preprocess environmental data and train a deep learning regression model to predict the amount of energy consumed.

## Dataset
The model trains on a dataset (`predict_energy_consumption (1).xls`) containing the following features:
* **Temperature**
* **Humidity**
* **Wind Speed**
* **Solar Irradiance**

**Target Variable:**
* **Energy Consumption**

## Tech Stack
* **Python 3**
* **Pandas & NumPy** (Data manipulation and analysis)
* **Scikit-learn** (Data preprocessing and splitting)
* **TensorFlow / Keras** (Building and training the neural network)
* **Matplotlib** (Data visualization)

## Model Architecture
The neural network is built using the Keras `Sequential` API and consists of the following layers:
1. **Input Layer/Hidden Layer 1:** Dense layer with 64 neurons and ReLU activation.
2. **Hidden Layer 2:** Dense layer with 32 neurons and ReLU activation.
3. **Output Layer:** Dense layer with 1 neuron (used for continuous value regression).

The model is compiled using the **Adam optimizer** and calculates loss using **Mean Squared Error (MSE)**, while tracking **Mean Absolute Error (MAE)**.

## Project Workflow
1. **Data Loading:** Imports the dataset using Pandas.
2. **Preprocessing:** Splits the data into features (`X`) and the target variable (`y`).
3. **Train-Test Split:** Divides the data (80% for training, 20% for testing) using `train_test_split`.
4. **Feature Scaling:** Standardizes the feature values using Scikit-Learn's `StandardScaler` to improve model convergence.
5. **Model Training:** Trains the FNN model for 50 epochs.

## How to Run
1. Clone this repository to your local machine:
   ```bash
   git clone [https://github.com/Vbhhacl/Building-a-Simple-FNN-for-Energy-Prediction.git](https://github.com/Vbhhacl/Building-a-Simple-FNN-for-Energy-Prediction.git)
