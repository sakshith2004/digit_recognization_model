# 🔢 MNIST Handwritten Digit Recognition using Machine Learning

A machine learning project that recognizes handwritten digits (0–9) using the **MNIST dataset** and a **Logistic Regression classification model** built with Python and Scikit-learn.

## 📌 Project Overview

Handwritten Digit Recognition is a supervised machine learning project that identifies numerical digits from handwritten images.

This project uses the MNIST dataset, containing 70,000 grayscale images of handwritten digits. Each image is processed and converted into numerical features before being passed to a Logistic Regression model for classification.

The trained model predicts the handwritten digit and displays the prediction along with the corresponding image.

## 🎯 Objectives

- Build a machine learning model to recognize handwritten digits.
- Understand image preprocessing and feature extraction.
- Implement multiclass classification using Logistic Regression.
- Evaluate model performance using accuracy and a confusion matrix.
- Predict individual handwritten digits from image data.

## 📊 Dataset Information

**Dataset:** MNIST (Modified National Institute of Standards and Technology)

**Source:** OpenML

| Attribute | Description |
|---|---|
| Total Images | 70,000 |
| Training Samples | Based on train-test split |
| Number of Classes | 10 (0–9) |
| Image Dimensions | 28 × 28 pixels |
| Image Type | Grayscale |
| Pixel Values | 0–255 |
| Learning Type | Supervised Learning |

Each image contains 784 pixel values (28 × 28), which are used as input features for the classification model.

## ⚙️ Algorithm Used

### Logistic Regression (Multiclass Classification)

Logistic Regression is a supervised machine learning algorithm used for classification problems.

In this project, Logistic Regression is used to classify handwritten digit images into one of ten categories (0–9).

**Why Logistic Regression?**

- Supports multiclass classification.
- Efficient for high-dimensional numerical input.
- Provides a relatively simple and interpretable classification approach.
- Offers good baseline performance on handwritten digit recognition.
- Requires comparatively less computational resources than many complex models.

## 🔄 Project Workflow

1. **Dataset Loading** – Load the MNIST handwritten digit dataset from OpenML.
2. **Data Preprocessing** – Prepare image data and convert pixel values into numerical features.
3. **Normalization** – Scale pixel values to improve model training.
4. **Train-Test Split** – Divide the dataset into training and testing sets using stratification.
5. **Model Training** – Train the Logistic Regression classifier.
6. **Model Evaluation** – Measure accuracy and generate a confusion matrix.
7. **Digit Prediction** – Predict individual handwritten digits and visualize the results.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical operations |
| Pandas | Data handling |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning and model evaluation |
| OpenML | Dataset source |
| Jupyter Notebook | Development environment |

## 📁 Project Structure

```text
MNIST-Digit-Recognition/
│
├── hand_Written_digit_recognition.ipynb
├── README.md
└── requirements.txt
```

## 🚀 Installation & Execution

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd MNIST-Digit-Recognition
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

- Open `hand_Written_digit_recognition.ipynb`.
- Select **Kernel → Restart & Run All**.
- Wait for the dataset to load and the model to train.
- Observe the evaluation results and digit predictions.

## 📈 Results

The Logistic Regression model achieves approximately **92–94% classification accuracy** (depending on the train-test split and model configuration).

The project evaluates performance using:

- **Accuracy Score:** Measures the overall percentage of correctly classified digits.
- **Confusion Matrix:** Shows correct and incorrect predictions across all ten digit classes.
- **Digit Visualization:** Displays the input handwritten image alongside its predicted label.

## 🔍 Sample Prediction

The trained model can predict an individual handwritten digit and display the result.

**Example:**

text
Actual Digit    : 7
Predicted Digit : 7
Result          : Correct Prediction


## 🔮 Future Improvements

- Implement Convolutional Neural Networks (CNN) for improved image recognition.
- Compare Logistic Regression with Support Vector Machine (SVM), Random Forest, and K-Nearest Neighbors (KNN).
- Improve prediction accuracy through hyperparameter tuning.
- Develop a simple web application for real-time handwritten digit recognition.
- Allow users to upload their own handwritten digit images.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Supervised machine learning.
- Multiclass classification.
- Image preprocessing and normalization.
- Training and testing machine learning models.
- Model evaluation using accuracy and confusion matrices.
- Working with Python and Scikit-learn.

## 👨‍💻 Author

**Sakshith**

GitHub: [Sakshith](https://github.com/sakshith2004)

---

⭐ If you find this project useful, consider giving the repository a star!
