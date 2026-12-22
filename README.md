# AI-Based Animal Image Classifier

A convolutional neural network (CNN) that classifies animal species from images, built with Python, TensorFlow and Keras.

**Team project by:** Somnath Paul and Aashish Kumar

---

## Overview

This project trains a CNN to recognise different animal species from labeled images. It covers the full workflow: loading and visualising a custom image dataset, preprocessing the images, training a multi-class classifier, evaluating it, and predicting the class of unseen images.

The approach can be extended to real-world uses such as wildlife monitoring, educational tools and mobile apps for animal recognition.

## Objectives

- Load, visualise and preprocess a custom image dataset
- Train a CNN for multi-class image classification
- Evaluate the model on held-out images
- Predict the animal in new, unseen images

Dataset

- Size: 320 labeled animal images
- Classes: badger, dog, cat and antelope
- Source: Public Datasets 
- Split:80% training / 20% validation

Sample images were displayed in the notebook to confirm that images and labels loaded correctly.

## Approach

1. Load data: read the labeled images from the dataset folders
2. Visualise: plot sample images per class to verify the labels
3. **Preprocess: [ADD steps used, e.g., resize to a fixed size, normalise pixel values]
4. Build the model:** a CNN built with TensorFlow/Keras ([ADD architecture, e.g., 3 convolution + pooling blocks followed by dense layers])
5. Train: [ADD epochs, batch size, optimizer, loss function]
6. Evaluate and predict:measure performance and run predictions on unseen images

## Results
 Training accuracy : 96% 
 Validation accuracy : 80% 

[ADD one or two sentences on the outcome. For example, which classes were predicted best, and what limited the accuracy.]

**Limitations and next steps:** With only 320 images, the model can overfit. Possible improvements include collecting more data, adding data augmentation (flips, rotations, zoom), and trying transfer learning with a pretrained network such as MobileNet or ResNet.

## Tech Stack

- Python 3
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## Getting Started

### Prerequisites

- Python 3.8 or later
- pip

### Installation

```bash
git clone https://github.com/AashishKr125/image-classification.git
cd image-classification
pip install -r requirements.txt
```

### Run the notebook

```bash
jupyter notebook animal_image_classifier.ipynb
```

Run the cells in order. If you use your own images, update the dataset path in the notebook to point to your folder, with one sub-folder per class.

## Project Structure

```
image-classification/
├── animal_image_classifier.ipynb   # Main notebook: data loading, training, evaluation, prediction
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

## Authors

- Somnath Paul
- Aashish Kumar

The notebook was also tested in a cloud-based environment (IBM Skills Network Labs).
