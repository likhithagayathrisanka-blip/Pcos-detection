# 🩺 PCOS Detection and Early Diagnosis Using Machine Learning

> An AI-powered web application for early detection of Polycystic Ovary Syndrome (PCOS) from ovarian ultrasound images — achieving **90.38% accuracy** and **zero false negatives**.

---

## 📌 Project Overview

PCOS affects **1 in 10 women** worldwide, yet nearly **70% of cases go undiagnosed**. This project builds a complete end-to-end ML pipeline to detect PCOS from ultrasound scan images, deployed as a real-time **Streamlit web application**.

---

## 🚀 Key Results

| Metric | Value |
|--------|-------|
| Best Model | SVM (RBF Kernel) |
| Test Accuracy | **90.38%** |
| F1 Score | **0.9348** |
| ROC-AUC | **0.976** |
| False Negatives | **0 (Zero missed cases)** |
| Prediction Confidence | **98.1%** |
| PCA Variance Retained | 95.6% |

---

## 🛠️ Tech Stack

- **Language:** Python 3.10+
- **ML Libraries:** Scikit-learn, NumPy, Pandas
- **Image Processing:** Pillow (PIL)
- **Visualization:** Matplotlib, Seaborn
- **Deployment:** Streamlit
- **Model Saving:** Joblib

---

## 🧠 ML Pipeline

```
Ultrasound Images (637)
        ↓
Image Preprocessing (RGB → Resize 64x64 → Normalize → Flatten)
        ↓
PCA Dimensionality Reduction (12,288D → 100D, 95.6% variance retained)
        ↓
Train/Test Split (80/20, Stratified)
        ↓
5 ML Models Trained & Evaluated
        ↓
Best Model: SVM (RBF) → Deployed via Streamlit
```

---

## 📊 Model Comparison

| Model | Accuracy | F1 Score | ROC-AUC |
|-------|----------|----------|---------|
| Logistic Regression | 75.00% | 0.8235 | 0.776 |
| Random Forest | 86.54% | 0.9130 | 0.928 |
| **SVM (RBF) ★** | **90.38%** | **0.9348** | **0.976** |
| Gradient Boosting | 89.42% | 0.9302 | 0.907 |
| KNN | 61.54% | 0.0000 | 0.624 |

---

## 🌐 Web Application (Streamlit)

The app has **4 pages**:
- 🏠 **Home** — Project stats, PCOS overview, system workflow
- 🔬 **Diagnose** — Upload ultrasound → get instant prediction with confidence score
- ℹ️ **About PCOS** — Global statistics, symptoms, risk factors
- 📋 **About Project** — Tech stack, ML pipeline, dataset info

**Output includes:**
- PCOS / Non-PCOS prediction
- Confidence percentage
- Risk level (HIGH / MODERATE / LOW)
- Medical recommendations

---

## 📁 Dataset

- Source: [Kaggle PCOS Ultrasound Dataset](https://www.kaggle.com)
- Total Images: **637**
  - PCOS Infected: 115
  - Non-Infected: 522
- Format: JPG/PNG ovarian ultrasound scans

---

## ▶️ Run Locally

```bash
# Clone the repo
git clone https://github.com/likhithagayathri-sanka/pcos-detection.git
cd pcos-detection

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run pcos_app.py
```

---

## 👩‍💻 Author

**Sanka Likhitha**  
B.Tech in Computer Science & Data Science — NRI Institute of Technology (2022–2026)  
📧 likhithagayathrisanka@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/likhithagayathri-sanka-8735a3314)

---

## ⚠️ Disclaimer

This system is developed for **academic and educational purposes only**. It is not a substitute for professional medical diagnosis. Always consult a licensed gynecologist for clinical evaluation.

