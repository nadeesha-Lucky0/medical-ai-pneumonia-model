# Medical AI - Pneumonia Model Training

This repository contains the Jupyter Notebook and dataset used to train a Convolutional Neural Network (CNN) to detect pneumonia from chest X-ray images.

## Project Structure
* **`AI_ML_P01.ipynb`**: Jupyter Notebook containing the complete machine learning pipeline:
  - Importing libraries (TensorFlow, Keras, OpenCV, NumPy).
  - Preprocessing images (resizing to 150x150, normalization to `[0, 1]`).
  - Defining the CNN architecture (Conv2D, MaxPooling2D, Flatten, Dense).
  - Model training (10 epochs).
  - Model evaluation on test data.
  - Saving the final model weights to `pneumonia_model.h5`.
* **`pneumonia_model.h5`**: The trained Keras/TensorFlow model (~105 MB, tracked using Git LFS).
* **`data/`**: Subdivided chest X-ray images:
  - `train/`: NORMAL and PNEUMONIA training datasets.
  - `test/`: NORMAL and PNEUMONIA testing datasets.
