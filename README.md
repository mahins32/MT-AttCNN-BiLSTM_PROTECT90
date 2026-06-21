#  Multi-Task Attention-CNN-BiLSTM for Robust Transmission Line Fault Diagnosis Under Complex Power Grid Noise



##  Overview

This repository presents a robust **Multi-Task Attention-CNN-BiLSTM** framework for transmission line fault diagnosis in modern power systems. The model simultaneously performs:

* Fault Type Classification
* Fault Location Estimation
* Noise-Robust Feature Learning
* Explainable AI (XAI) Analysis

The proposed architecture combines CNN-based spatial feature extraction, Attention-based feature weighting, and BiLSTM temporal sequence modeling to achieve high diagnostic accuracy under noisy grid environments.

---

##  System Architecture

```text
Raw Voltage & Current Signals
               │
               ▼
 ┌────────────────────────────┐
 │ Advanced Noise Injection   │
 │ AWGN • Harmonics • IBR     │
 └─────────────┬──────────────┘
               │
               ▼
 ┌────────────────────────────┐
 │     CNN Feature Extractor  │
 └─────────────┬──────────────┘
               │
               ▼
 ┌────────────────────────────┐
 │      Attention Layer       │
 └─────────────┬──────────────┘
               │
               ▼
 ┌────────────────────────────┐
 │      BiLSTM Network        │
 └─────────────┬──────────────┘
               │
      ┌────────┴─────────┐
      ▼                  ▼

Classification      Localization
     Head               Head
```

---

##  Key Features

###  Multi-Task Learning

A unified neural network jointly performs classification and regression tasks.

###  Noise Robustness

Evaluated under severe operating conditions including:

* 30 dB AWGN
* 20 dB AWGN
* 10 dB AWGN
* Harmonic Distortion
* Impulsive Disturbances

###  Attention Mechanism

Focuses on the most informative transient regions for accurate decision-making.

###  Explainable AI (XAI)

Model interpretation using:

* SHAP Analysis
* Feature Importance Visualization
* Statistical Validation

---

##  Objective Function

```math
L_total = α × L_classification + β × L_regression
```

Where:

* Classification Loss → Cross Entropy
* Regression Loss → Mean Squared Error (MSE)

---

##  Project Structure

```text
├── data/
│   └── hv_double_line_90kv_labels.csv
│
├── models/
│   ├── history_clean.pkl
│   ├── history_30db.pkl
│   └── history_10db.pkl
│
├── outputs/
│   ├── loss_convergence.png
│   ├── confusion_matrix.png
│   ├── regression_results.png
│   └── shap_importance.png
│
├── MT_AttCNN_BiLSTM_Model.ipynb
│
└── README.md
```

---

##  Installation

Clone the repository:

```bash
git clone https://github.com/mahins32/REPOSITORY_NAME.git
cd REPOSITORY_NAME
```

Install dependencies:

```bash
pip install numpy pandas scipy matplotlib seaborn
pip install scikit-learn tensorflow shap tqdm
```

---

##  Running the Project

Open:

```text
MT_AttCNN_BiLSTM_Model.ipynb
```

Run all notebook cells sequentially.

The notebook automatically:

1. Loads the dataset
2. Applies noise augmentation
3. Trains the Attention-CNN-BiLSTM model
4. Evaluates classification performance
5. Estimates fault location
6. Generates visualizations

---

##  Results

Performance metrics include:

* Accuracy
* Precision
* Recall
* F1-Score
* Mean Absolute Error (MAE)
* Root Mean Square Error (RMSE)

The framework demonstrates strong robustness under low-SNR operating conditions.

---

##  Explainable AI

SHAP analysis is used to identify:

* Critical transient regions
* Dominant waveform segments
* Feature contributions under noisy environments

This improves transparency and trustworthiness of relay decisions.

---

##  Dataset

Dataset used in this project:

**Protect90 / 90kV Double Circuit Transmission Line Dataset**

---

## 🤝 Contributions

Contributions, issues, and feature requests are welcome.

Feel free to fork the repository and submit pull requests.

---

##  Support

If you find this project useful:

⭐ Star the repository

🍴 Fork the project

📢 Share it with others

---

## 👨‍💻 Author

GitHub: https://github.com/mahins32

---

## 📄 License

This project is released under the MIT License.
