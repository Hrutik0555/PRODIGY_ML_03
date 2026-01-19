# 🐱🐶 Cats vs Dogs Image Classification using SVM

## 📌 Project Overview

This project is part of **Task 3 of the Prodigy InfoTech Machine
Learning Internship**.\
The objective of this task is to implement a **Support Vector Machine
(SVM)** model to classify images of **cats and dogs**.

The project uses the popular **Dogs vs Cats** dataset from Kaggle, where
the model learns to distinguish between images of cats and dogs based on
extracted image features.

Dataset Link:\
https://www.kaggle.com/c/dogs-vs-cats/data

------------------------------------------------------------------------

## ✨ Features

-   Image data loading and preprocessing\
-   Image resizing and normalization\
-   Feature extraction from images\
-   Implementation of **Support Vector Machine (SVM)** classifier\
-   Train-test split for evaluation\
-   Model performance evaluation on test data\
-   Prediction of class labels (Cat / Dog)

------------------------------------------------------------------------

## 🚀 Quick Start

### 1️⃣ Clone the Repository

    git clone https://github.com/your-username/cats-dogs-svm-classifier.git
    cd cats-dogs-svm-classifier

### 2️⃣ Install Dependencies

    pip install -r requirements.txt

### 3️⃣ Download Dataset

Download the dataset from Kaggle and extract it.\
Place the folders inside the `data/` directory as follows:

    data/
    ├── train/
    │   ├── cat.0.jpg
    │   ├── dog.0.jpg
    │   └── ...
    └── test/
        ├── 1.jpg
        ├── 2.jpg
        └── ...

### 4️⃣ Run the Notebook

    jupyter notebook Task3.ipynb

Or run the training script:

    python src/train.py

------------------------------------------------------------------------

## 📂 Project Structure

    cats-dogs-svm-classifier/
    │
    ├── data/
    │   ├── train/
    │   └── test/
    │
    ├── notebooks/
    │   └── Task3.ipynb
    │
    ├── output/
    │   └── svm_cat_dog_predictions.xls
    │
    ├── models/
    │   └── svm_model.pkl
    │
    ├── README.md
    ├── requirements.txt
    └── LICENSE

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   Python 3.x\
-   OpenCV & PIL for image processing\
-   NumPy & Pandas\
-   Scikit-learn (SVM implementation)\
-   Matplotlib for visualization\
-   Jupyter Notebook

------------------------------------------------------------------------

## 📊 Model Performance

The SVM model was trained on preprocessed image features and evaluated
on validation data.

  -----------------------------------------------------------------------
  Metric                              Result
  ----------------------------------- -----------------------------------
  Validation Accuracy                 \~85% *(may vary based on training
                                      size & parameters)*

  Loss Function                       Hinge Loss

  Kernel Used                         RBF Kernel
  -----------------------------------------------------------------------

### 🔎 Code Analysis Summary

Based on your Python implementation:

-   Images were resized to a uniform shape before training.\
-   Pixel values were normalized to improve convergence.\
-   Feature vectors were flattened for SVM input.\
-   The dataset was split into training and testing sets.\
-   An SVM classifier with RBF kernel was used for non-linear decision
    boundaries.\
-   Model predictions output labels: **Cat** or **Dog**.

This pipeline ensures effective image classification using traditional
machine learning techniques.

------------------------------------------------------------------------

## 🧠 About Prodigy InfoTech Internship

Prodigy InfoTech provides hands-on internships focused on real-world
applications of Machine Learning, Data Science, and Artificial
Intelligence.\
This task strengthens practical skills in:

-   Image preprocessing\
-   Feature extraction\
-   Supervised classification\
-   Model evaluation

------------------------------------------------------------------------

## 📜 License

This project is licensed under the MIT License.\
You are free to use, modify, and distribute this project with proper
attribution.

------------------------------------------------------------------------

## 🙏 Acknowledgments

-   Kaggle for providing the Dogs vs Cats dataset\
-   Scikit-learn development team\
-   OpenCV community\
-   Prodigy InfoTech for the internship opportunity\
-   Open-source contributors for learning resources

------------------------------------------------------------------------

⭐ If you found this project helpful, consider giving the repository a
star!
