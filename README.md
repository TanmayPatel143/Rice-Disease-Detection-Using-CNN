# Rice-Disease-Detection-Using-CNN
A Deep Learning-based image classification project that detects rice leaf diseases using CNN models. Includes image preprocessing, data augmentation, exploratory data analysis, model comparison, and evaluation to accurately classify Leaf Smut, Brown Spot, and Bacterial Leaf Blight diseases.
# 🌾 Rice Leaf Disease Detection using Deep Learning

## 📌 Project Overview

Rice is one of the world's most important food crops, and diseases affecting rice leaves can significantly reduce crop yield and quality. Early and accurate disease detection helps farmers take preventive measures and improve agricultural productivity.

This project develops a Deep Learning model to automatically classify rice leaf diseases using image data. The model identifies three common rice diseases: **Leaf Smut**, **Brown Spot**, and **Bacterial Leaf Blight**. The project includes complete image preprocessing, exploratory data analysis, data augmentation, model training, evaluation, and comparison of multiple deep learning models.

---

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA) on the image dataset.
- Preprocess and prepare image data for training.
- Apply Data Augmentation techniques to improve model performance.
- Train multiple Deep Learning models for disease classification.
- Compare model performance using evaluation metrics.
- Recommend the best-performing model for production deployment.

---

## 📂 Dataset Information

The dataset contains **120 RGB images** of rice leaves divided into three disease classes.

| Disease | Images |
|----------|--------|
| Leaf Smut | 40 |
| Brown Spot | 40 |
| Bacterial Leaf Blight | 40 |

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis

The project includes:

- Image visualization
- Class distribution analysis
- Image dimension analysis
- Data preprocessing
- Pixel normalization
- Label encoding

---

## 🔄 Data Augmentation

To improve model generalization and reduce overfitting, the following augmentation techniques were applied:

- Rotation
- Horizontal Flip
- Vertical Flip
- Zoom
- Width Shift
- Height Shift
- Brightness Adjustment

---

## 🤖 Deep Learning Models

The following models were trained and compared:

- Custom CNN
- Transfer Learning (if implemented)
- CNN with Data Augmentation

---

## 📈 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

---

## 📊 Project Workflow

1. Import Libraries
2. Load Dataset
3. Image Preprocessing
4. Exploratory Data Analysis
5. Data Augmentation
6. CNN Model Development
7. Model Training
8. Model Evaluation
9. Model Comparison
10. Best Model Selection
11. Conclusion

---

## 📁 Project Structure

```
Rice-Leaf-Disease-Detection/
│
├── Dataset/
├── notebook/
│   └── Rice_Leaf_Disease_Detection.ipynb
│
├── images/
│
├── requirements.txt
│
├── README.md
│
└── .gitignore
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/TanmayPatel143/Rice-Leaf-Disease-Detection.git
```

2. Navigate to the project folder

```bash
cd Rice-Leaf-Disease-Detection
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook

```bash
jupyter notebook
```

5. Open and run all cells in `Rice_leaf.ipynb`.

---

## 📌 Results

- Successfully performed image preprocessing and exploratory data analysis.
- Applied data augmentation techniques to improve model robustness.
- Trained and evaluated deep learning models for multi-class classification.
- Compared model performance and selected the best model for rice leaf disease detection.

---

## 🔮 Future Improvements

- Increase dataset size for better generalization.
- Experiment with advanced transfer learning models such as ResNet50, EfficientNet, and MobileNetV2.
- Deploy the trained model as a web application using Streamlit or Flask.
- Develop a mobile application for real-time disease detection.
- Integrate with IoT devices for smart agriculture applications.

---

## 👨‍💻 Author

**Tanmay Patel**

GitHub: https://github.com/TanmayPatel143

---

## ⭐ If you found this project useful, don't forget to star this repository!
