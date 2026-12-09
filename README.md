# 🌴 Saudi Date Varieties Classification Using Deep Learning

## 1. Project Overview

This project aims to classify Saudi date fruits into **9 different
varieties** using Deep Learning and Convolutional Neural Networks
(CNNs).

The system takes an image of a date fruit as input and predicts its
variety using trained deep learning models.

The project covers:

-   Image preprocessing
-   Data augmentation
-   Custom CNN
-   Transfer learning
-   Fine-tuning
-   Model evaluation
-   Confusion matrix
-   Model deployment

## 2. Problem Description

Saudi Arabia has many different date varieties that can look similar in
color, shape, and texture. Manually identifying date varieties can
therefore be difficult and time-consuming.

The goal of this project is to develop an automated image classification
system that recognizes **9 Saudi date varieties**:

1.  Ajwa
2.  Galaxy
3.  Medjool
4.  Meneifi
5.  Nabtat Ali
6.  Rutab
7.  Shaishe
8.  Sokari
9.  Sugaey

## 3. Dataset and Models Used

### Dataset

-   **Dataset name:** Date Fruit Image Dataset in Controlled Environment
-   **Source:** Kaggle
-   **Description:** The dataset contains images of 9 Saudi date
    varieties.

### Dataset Splitting

  Subset         Percentage
  ------------ ------------
  Training              70%
  Validation            15%
  Testing               15%

### Deep Learning Models

The following models were used:

-   Custom CNN
-   ResNet18
-   MobileNetV3-Small
-   EfficientNet-B0

## 4. Workflow and Architecture

The project follows these steps:

1.  Install and import the required libraries.
2.  Download the dataset from Kaggle.
3.  Explore and visualize the dataset.
4.  Split the dataset into training, validation, and testing sets.
5.  Resize and normalize images.
6.  Apply data augmentation to training images.
7.  Create `Dataset` and `DataLoader` objects.
8.  Build and train a Custom CNN.
9.  Apply transfer learning using pretrained models.
10. Perform fine-tuning.
11. Handle class imbalance using class weights.
12. Evaluate the trained models.
13. Generate a confusion matrix.
14. Compare model performance.
15. Prepare the model for deployment.

### Image Preprocessing

-   Images are resized to **224 × 224** pixels.
-   Images are normalized using ImageNet mean and standard deviation.

### Data Augmentation

The training pipeline includes:

-   Random crop
-   Horizontal flip
-   Random rotation
-   Brightness adjustment

### Training Configuration

  Setting         Value
  --------------- ------------------
  Loss function   CrossEntropyLoss
  Optimizer       Adam
  Batch size      32
  Epochs          5
  Image size      224 × 224

## 5. Results and Evaluation

The following table shows the best validation accuracy achieved by each
model:

  Model                 Validation Accuracy
  ------------------- ---------------------
  Custom CNN                         32.93%
  ResNet18                           83.13%
  MobileNetV3-Small                  85.14%
  EfficientNet-B0                **89.56%**

### Best Performing Model

**EfficientNet-B0** achieved the highest validation accuracy of
**89.56%** among the models tested so far.

Evaluation metrics include:

-   Accuracy
-   Precision
-   Recall
-   Macro F1-score
-   Confusion matrix

> **Note:** Final model selection should be based on test-set results,
> not validation accuracy alone.

## 6. Technologies Used

-   Python
-   PyTorch
-   Torchvision
-   NumPy
-   Pandas
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   Pillow (PIL)
-   KaggleHub
-   ONNX
-   ONNX Runtime
-   OpenCV
-   Google Colab / Jupyter Notebook

## 7. How to Run the Project

### Step 1: Clone the Repository

Replace the placeholder with your GitHub repository URL.

``` bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Install Dependencies

``` bash
pip install torch torchvision scikit-learn pandas matplotlib seaborn pillow tqdm kagglehub onnx onnxruntime opencv-python
```

### Step 3: Open the Notebook

Open the project notebook using Google Colab or Jupyter Notebook.

### Step 4: Download the Dataset

Run the dataset download cell. Kaggle authentication may be required.

### Step 5: Run the Notebook

Run all notebook cells sequentially from top to bottom.

The notebook will preprocess the images, train the models, evaluate
their performance, and compare the results.

## 8. Future Improvements

-   Collect more images for underrepresented date varieties.
-   Improve model accuracy through hyperparameter tuning.
-   Experiment with additional pretrained architectures.
-   Apply advanced data augmentation techniques.
-   Test the model on real-world images.
-   Develop a user-friendly web or mobile application.
-   Deploy the model using ONNX Runtime.

## 9. SDAIA Academy GitHub Repository

Visit **SDAIA Academy GitHub**.

> Add the relevant SDAIA Academy GitHub URL here.

## Project Summary

This project demonstrates how Deep Learning and Transfer Learning can be
used to classify **9 Saudi date varieties** from images.

Among the models tested so far, **EfficientNet-B0 achieved the highest
validation accuracy of 89.56%**.

The project provides practical experience in image preprocessing, CNN
architectures, transfer learning, fine-tuning, model evaluation, and
deployment.
