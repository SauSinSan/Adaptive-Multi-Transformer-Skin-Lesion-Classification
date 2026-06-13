# 🩺 Adaptive Multi-Transformer Ensemble System for Skin Lesion Classification

An advanced deep learning framework for automated **skin lesion classification** using an **adaptive ensemble of Vision Transformers**. The system combines **Swin Transformer**, **Vision Transformer Small (ViT-S)**, and **Vision Transformer Base with DINO self-supervised pretraining** to achieve highly accurate and robust predictions.

The framework also introduces:
- 🔀 Adaptive model selection
- 🤝 Soft-voting ensemble inference
- ⚠️ Confidence-aware clinical decision support

---

## 📌 Project Overview

Early detection of skin cancer significantly improves patient survival rates. This project leverages state-of-the-art transformer architectures to classify dermoscopic images into seven skin lesion categories.

The proposed system integrates multiple transformer models and dynamically selects the most suitable model based on input characteristics while providing confidence-based safety recommendations.

---

## 🚀 Key Features

- Multi-Transformer Ensemble Learning
- Swin Transformer
- Vision Transformer Small (ViT-S)
- Vision Transformer Base with DINO Pretraining
- Soft Voting Ensemble
- Adaptive Model Routing
- Confidence-Aware Safety Layer
- Advanced Data Augmentation
- Mixup Regularization
- Label Smoothing
- Cosine Annealing Learning Rate Scheduler
- PyTorch and TIMM Framework

---

## 🏗️ System Architecture

```
Input Image
      │
      ▼
Data Preprocessing
      │
      ▼
Data Augmentation
      │
      ▼
┌─────────────────────────────────┐
│     Transformer Models          │
│                                 │
│ • Swin Transformer              │
│ • ViT Small                     │
│ • ViT Base + DINO              │
└─────────────────────────────────┘
      │
      ▼
Soft Voting Ensemble
      │
      ▼
Adaptive Model Selection
      │
      ▼
Confidence-Aware Safety Layer
      │
      ▼
Final Prediction
```

---

## 📂 Dataset

**ISIC Unified Skin Lesion Dataset**

The model classifies images into seven categories:

| Class | Description |
|--------|-------------|
| AKIEC | Actinic Keratosis |
| BCC | Basal Cell Carcinoma |
| BKL | Benign Keratosis-like Lesions |
| DF | Dermatofibroma |
| MEL | Melanoma |
| NV | Melanocytic Nevi |
| VASC | Vascular Lesions |

---

## 🛠️ Technologies Used

- Python
- PyTorch
- TorchVision
- TIMM
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Pillow
- Jupyter Notebook

---

## ⚙️ Training Configuration

| Parameter | Value |
|-----------|---------|
| Image Size | 224 × 224 |
| Epochs | 15 |
| Batch Size | 10 |
| Optimizer | AdamW |
| Learning Rate | 4e-5 |
| Weight Decay | 1e-4 |
| Scheduler | Cosine Annealing |
| Mixup Alpha | 0.2 |
| Label Smoothing | 0.1 |

---

## 📈 Model Performance

| Model | Test Accuracy |
|---------|--------------|
| Swin Transformer | 97.65% |
| ViT Small | 98.69% |
| ViT Base + DINO | 98.93% |
| **Ensemble Model** | **99.01%** |

---

## 🧠 Novel Contributions

- Adaptive Multi-Transformer Ensemble
- Resolution-Based Dynamic Model Routing
- Confidence-Aware Decision Support
- Soft Voting Probability Fusion
- Integration of Self-Supervised DINO Features

---

## 📁 Repository Structure

```
Skin-Lesion-Classification/
│
├── DL_Project.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── images/
```

---

## ▶️ How to Run

### Clone the repository

```bash
git clone https://github.com/yourusername/repository-name.git
```

### Move into the project directory

```bash
cd repository-name
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
DL_Project.ipynb
```

and run all cells.

---

## 📊 Future Work

- Explainable AI (Grad-CAM, Attention Rollout)
- Advanced Adaptive Routing Networks
- Uncertainty Estimation
- Clinical Decision Support Integration
- Lightweight Deployment Models
- Mobile and Edge Deployment

---

## 📚 Research Inspiration

This repository is based on our research work:

**Adaptive Multi-Transformer Ensemble System for Skin Lesion Classification with Confidence-Aware Decision Support**

---

## 👨‍💻 Author

**Saurabh Singh Sankhla**

M.Tech Computer Science and Engineering (AI & ML)

Vellore Institute of Technology

---

## ⭐ If you found this project useful, consider giving it a star!