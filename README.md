# Skin Lesion Classification

## Project Overview
This project implements a multi-class image classification model to classify skin lesions into 8 categories using dermoscopic images from the ISIC 2019 dataset.

The project uses Transfer Learning with MobileNetV2 pretrained on ImageNet.

## Dataset
- **Source:** ISIC 2019
- **Images:** 7,779 selected images
- **Classes:** 8
- **Image Size:** 224 × 224
- **Format:** RGB

## Data Preprocessing
- Dataset exploration and class distribution analysis.
- Image loading and validation.
- Resizing images to 224 × 224.
- Normalization to [0, 1].
- Stratified train-validation-test split.
- Random oversampling on the training set.

## Model Development
- **Architecture:** MobileNetV2
- **Approach:** Transfer Learning
- **Pretrained Weights:** ImageNet
- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Crossentropy
- **Epochs:** 20
- **Batch Size:** 32

## Model Evaluation
The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Results
- **Test Accuracy:** 56.98%
- **Macro F1-score:** 56.13%
- **Test Loss:** 1.4588
