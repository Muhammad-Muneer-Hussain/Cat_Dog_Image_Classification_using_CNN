# 🐶🐱 Cat and Dog Classification Using CNN

This project focuses on **Binary Image Classification** using a **Convolutional Neural Network (CNN)** to classify images of **Cats** and **Dogs**.  

The dataset used is the famous **Dogs vs Cats Kaggle Dataset**.  
In this notebook, I explored:

- Building a CNN model from scratch  
- Detecting overfitting on a small dataset  
- Improving performance using Data Augmentation  
- Using Dropout for regularization  

---

## 📌 Project Objective

The goal of this project is to understand how CNN performs on image classification tasks and how small datasets can lead to overfitting.

Later, techniques like:

✅ Data Augmentation  
✅ Dropout  
✅ Better Generalization  

were applied to improve model performance.

---

## 📂 Dataset

Dataset Source: **Kaggle Dogs vs Cats Competition**

Contains images of:

- Cats 🐱  
- Dogs 🐶  

A smaller subset was created for faster training:

| Dataset | Images |
|--------|--------|
| Train | 2000 |
| Validation | 1000 |
| Test | 2000 |

---

## 🧠 Model Architecture

CNN Model includes:

- Rescaling Layer  
- Conv2D Layers  
- MaxPooling Layers  
- Flatten Layer  
- Dense Output Layer (Sigmoid)

---

## ⚙️ Training Results

## 🔴 Model Without Data Augmentation

- Training Accuracy: **98%+**
- Validation Accuracy: **76%**
- Test Accuracy: **72.5%**

📌 Model was clearly **Overfitting**

---

## 🟢 Model With Data Augmentation + Dropout

Applied:

- Random Flip  
- Random Rotation  
- Random Zoom  
- Dropout(0.5)

### Final Results:

- Validation Accuracy: **87%+**
- Test Accuracy: **83.5%**

📌 Significant improvement after regularization.

---

## 📈 Key Learnings

### 🔥 Overfitting Happens When:

- Dataset is small  
- Model is complex  
- Training too long  

### ✅ How to Fix It:

- Data Augmentation  
- Dropout  
- More Data  
- Transfer Learning  

---

## 🛠️ Technologies Used

- Python  
- TensorFlow / Keras  
- Google Colab  
- NumPy  
- Matplotlib  

---

## 🚀 Future Improvements

- Apply Transfer Learning (VGG16 / ResNet50 / MobileNet)
- Hyperparameter Tuning
- Increase Accuracy
- Deploy Model as Web App

---

## 📌 Conclusion

This project helped me understand the practical side of CNNs, overfitting, and regularization techniques in Deep Learning.

A strong beginner project for anyone starting Computer Vision. 🚀

---

## 👨‍💻 Author

**Muhammad Muneer Hussain**

If you like this project, feel free to ⭐ the repository.
