# Handwritten Digit Recognition using PCA & Wavelet Transform

This project was developed as a Pattern Recognition and Machine Learning system for handwritten digit classification using the MNIST dataset.

The main objective of the project is to recognize handwritten digits (0–9) automatically by applying image processing, feature extraction, dimensionality reduction, and machine learning classification techniques.

## Project Methodology

Instead of directly training the model on raw images, the project applies multiple preprocessing and feature extraction stages to improve classification performance and reduce computational complexity.

### 1. Dataset Loading
The MNIST dataset was used as the main dataset for training and testing.

The dataset contains:
- Handwritten digit images from 0 to 9
- Thousands of labeled grayscale images
- Standard benchmark data for digit recognition tasks

### 2. Image Preprocessing
Before classification, image preprocessing techniques were applied to enhance the quality of the input data and prepare it for feature extraction.

Preprocessing steps included:
- Grayscale normalization
- Noise reduction
- Image resizing and formatting

### 3. Wavelet Transform
Wavelet Transform was applied to extract important image features and frequency information from handwritten digit images.

This step helps:
- Reduce noise
- Capture important edge and texture information
- Improve feature quality for classification

The Haar Wavelet Transform was used for image decomposition and feature extraction.

### 4. Feature Extraction
After applying Wavelet Transform, important image features were extracted from the transformed images.

These extracted features represent:
- Digit shape
- Edges
- Pixel distribution patterns

instead of using the full raw image directly.

### 5. PCA (Principal Component Analysis)
PCA was applied to reduce the dimensionality of the extracted feature vectors.

This step helps:
- Reduce computational cost
- Remove redundant information
- Improve model efficiency
- Speed up training and prediction

The system keeps the most important principal components while minimizing information loss.

### 6. SVM Classification
A Support Vector Machine (SVM) classifier was trained using the processed feature vectors.

The SVM model learns how to separate handwritten digit classes based on the extracted features.

The classifier was then used to:
- Predict handwritten digits
- Evaluate classification performance
- Test model accuracy

### 7. Evaluation
The model was evaluated using testing data from the MNIST dataset.

Performance metrics included:
- Classification Accuracy
- Prediction Results
- Digit Recognition Performance

## Results

- Achieved classification accuracy between 96% – 98%
- Successfully recognized handwritten digits from 0 to 9
- Reduced feature dimensionality while maintaining high accuracy

## Technologies Used

- Python
- NumPy
- OpenCV
- Scikit-learn
- PyWavelets
- Matplotlib

## Applications

- Banking Check Processing
- Postal Code Recognition
- OCR Systems
- Document Digitization
- Automatic Form Processing
