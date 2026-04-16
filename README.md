# PhiUSIL Phishing URL Detection 🔐

A deep learning project that detects phishing URLs using neural networks, achieving 96% accuracy on 230,000+ labeled URLs.

## Overview
Built a neural network-based phishing detection system on the **PhiUSIL dataset** containing 230,000+ labeled URLs, applying feature selection and hyperparameter optimization to maximize detection accuracy.

## Key Results
- 🎯 Model accuracy: **96%** on held-out test set
- 📦 Dataset: **230,000+ labeled URLs** (phishing vs. legitimate)
- ⚡ Optimized via hyperparameter tuning and feature selection

## Tech Stack
- **Language:** Python
- **Libraries:** TensorFlow, Keras, Scikit-learn, Pandas, NumPy
- **Platform:** Google Colab
- **Model:** Neural Network (Multi-layer Perceptron)

## Project Structure
```
phishing-url-detection/
│
├── data/                   # PhiUSIL dataset
├── notebooks/
│   ├── EDA.ipynb           # Exploratory Data Analysis
│   ├── feature_selection.ipynb
│   └── model_training.ipynb
├── models/                 # Saved model weights
├── outputs/                # Confusion matrix, ROC curve
└── README.md
```

## Methodology
1. **Data Preprocessing** — cleaned and normalized URL features
2. **Feature Selection** — identified most predictive URL characteristics
3. **Model Architecture** — multi-layer neural network with dropout regularization
4. **Hyperparameter Tuning** — optimized learning rate, layers, and batch size
5. **Evaluation** — accuracy, precision, recall, F1-score, confusion matrix

## Key URL Features Used
- URL length and structure
- Presence of special characters
- Domain age and registration
- HTTPS usage
- Redirect patterns
- Subdomain count

## How to Run
```bash
# Clone the repository
git clone https://github.com/Vidhee843/phishing-url-detection.git

# Install dependencies
pip install -r requirements.txt

# Run in Google Colab or locally
jupyter notebook notebooks/model_training.ipynb
```

## Dataset
PhiUSIL Phishing URL dataset — publicly available benchmark dataset for phishing detection research.

## Course
Machine Learning & Data Analytics, New York Institute of Technology (2024).
