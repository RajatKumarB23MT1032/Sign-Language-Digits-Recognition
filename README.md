# Sign Language Digits Recognition

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-CNN-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

A deep learning project that recognizes hand signs representing digits from **0 to 9** using a Convolutional Neural Network (CNN). The project covers dataset exploration, preprocessing, model training and evaluation, PCA-based dimensionality reduction experiments, sample image prediction, and webcam verification.

## Course Information

- **Course:** Introduction to Machine Learning
- **Course Code:** CSL2010
- **Instructor:** Dr. Avinash Sharma
- **Group:** 37
- **Project:** Sign Language Digits Recognition

## Team

| Name | Roll Number |
|---|---|
| Jatin Purbia | B23CH1022 |
| Anuj Trivedi | B23CH1006 |
| Rajat Kumar | B23MT1032 |
| Mayank Agrawal | B23ME1032 |

## Project Objective

The objective is to classify images of hand signs into ten classes, corresponding to the digits `0` through `9`. An accurate digit-recognition model can support:

- Communication between sign-language users and non-signers
- Human-computer interaction using hand gestures
- Assistive technology for users with disabilities
- Interactive and educational sign-language tools

## Dataset

The dataset contains labelled hand-sign images organized into:

- A training directory
- A testing directory
- Subdirectories `0` through `9`, where each folder represents an image class

Expected directory layout:

```text
dataset/
├── train/
│   ├── 0/
│   ├── 1/
│   └── 9/
└── test/
    ├── 0/
    ├── 1/
    └── 9/
```

For the webcam experiment, a custom dataset was created from multiple hand-sign images captured from different angles and under different lighting conditions.

## Data Preprocessing

The following preprocessing and analysis steps were used:

- Resized all images to **256 × 256 pixels**
- Batched data for efficient training with a **batch size of 32**
- Rescaled pixel values to the range **[0, 1]**
- Generated class-distribution charts for the training and test sets
- Analysed pixel-intensity distributions
- Visualized sample images with their labels
- Organized custom webcam data into digit-labelled folders

Normalization and consistent input dimensions help reduce scale differences and improve CNN convergence.

## CNN Architecture

The main CNN model uses the following architecture:

| Layer | Configuration |
|---|---|
| Convolution 1 | 32 filters, 3 × 3 kernel, ReLU, same padding |
| Pooling 1 | Max pooling |
| Convolution 2 | 64 filters, 3 × 3 kernel, ReLU, same padding |
| Pooling 2 | Max pooling |
| Convolution 3 | 128 filters, 3 × 3 kernel, ReLU, same padding |
| Pooling 3 | Max pooling |
| Flatten | Flattened feature map |
| Dense | 128 units, ReLU |
| Dropout | 0.5 |
| Output | 10 units, SoftMax |

The model contains **16,871,882 trainable parameters**.

### Training Configuration

- **Optimizer:** Adam
- **Loss:** Sparse categorical cross-entropy
- **Metric:** Accuracy
- **Epochs:** 20

## Results

### Primary CNN Model

| Metric | Final Result |
|---|---:|
| Training accuracy | approximately 93.58% |
| Validation accuracy | approximately 89.95% |
| Test accuracy | approximately 88.55% |
| Training loss | decreased from 3.15 to 0.16 |

The training and validation accuracy generally increased over the 20 epochs, while the loss trended downward. Sample test predictions correctly identified signs for digits **4**, **8**, and **9**.

### PCA Experiment

The project also explored Principal Component Analysis (PCA) for dimensionality reduction:

1. Flatten each image into a one-dimensional vector.
2. Normalize the values.
3. Apply PCA while retaining principal components or 95% of variance.
4. Reshape transformed components for a compatible CNN input.
5. Train and evaluate the CNN.

The PCA experiment was less accurate than the direct CNN pipeline. Its reported results were:

- Training accuracy: approximately **83.90%**
- Validation accuracy: approximately **75.84%**
- Training loss: decreased from **2.3088** to **0.5002**

PCA can reduce computational requirements and filter noise, but it is not standard practice for feeding every image into a CNN because CNNs already learn spatially relevant features.

## Webcam Verification

A custom webcam dataset was created by capturing multiple hand signs for each digit. The images were:

- Collected from different angles and lighting conditions
- Stored in folders named `0` through `9`
- Resized and normalized
- Used to train and test the model

The webcam experiment demonstrated improved adaptation to the custom environment, reaching approximately **98.71%** training accuracy in the reported run. The training loss decreased from **6.0279** to **0.0654**.

## Real-World Applications

- Sign-language interpretation
- Gesture-controlled applications
- Assistive communication devices
- Interactive learning platforms
- Accessibility tools for deaf and hard-of-hearing communities

## Limitations and Future Improvements

- Collect more diverse hand images across skin tones, angles, hand orientations, and backgrounds
- Add stronger data augmentation and regularization
- Compare deeper CNN architectures and transfer-learning models
- Improve webcam real-time stability using frame smoothing
- Investigate complete sign-language words and phrases
- Develop a simple web or mobile application
- Deploy the model as an API or on-device application

## Summary

This project applies a CNN to classify sign-language digit images and shows that deep learning can effectively recognize hand signs from 0 to 9. The direct CNN achieved better test performance than the PCA experiment, demonstrating the value of preserving spatial image features. The project also explored custom webcam data and practical applications in accessibility and human-computer interaction.
