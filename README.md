<div align="center">

# 🗑️ Garbage Classification with Transfer Learning

### Inception V3 · PyTorch · Computer Vision

[![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-ee4c2c?style=flat-square&logo=pytorch)](https://pytorch.org)
[![Accuracy](https://img.shields.io/badge/Accuracy-~93%25-brightgreen?style=flat-square)](.)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

</div>

---

## 📖 Overview

A **Garbage Classification** system built using **Transfer Learning** with Inception V3 — achieving **~93% accuracy** on a 6-class waste categorization task.

The project demonstrates a clean, production-ready pipeline: from raw image loading, preprocessing, and model fine-tuning — all the way to visual evaluation of predictions.

> **Why Transfer Learning?** The dataset has a limited number of images. Training a deep CNN from scratch would lead to severe overfitting and poor generalization. By leveraging pre-trained ImageNet weights, we achieve high accuracy without needing massive data or augmentation.

---

## 🧠 Model Comparison

Three state-of-the-art pre-trained architectures were evaluated:

| Model | Test Accuracy | Notes |
|---|---|---|
| ResNet50 | ~88% | Strong baseline, less suited for fine-grained features |
| EfficientNet-B3 | ~90% | Efficient, but slightly lower ceiling on this dataset |
| **Inception V3** ✅ | **~93%** | **Best performer — selected as final model** |

**Inception V3** was chosen for its superior multi-scale feature extraction via its parallel convolution branches (Inception modules), which proved most effective for distinguishing between visually similar garbage categories.

---

## 📂 Dataset

- **Name:** Garbage Classification
- **Classes:** 6 — `cardboard`, `glass`, `metal`, `paper`, `plastic`, `trash`
- **Input Size:** 299×299 pixels (Inception V3 requirement)
- **Split:** 80% Train / 10% Validation / 10% Test
- **Augmentation:** None — Transfer Learning provides sufficient generalization
- **LINK:** https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification

---

## 🏗️ Project Structure

```
garbage-classification-inception/
│
├── App3_(PyTorch).ipynb     # Main notebook — full pipeline with documentation
├── best_model.pth           # Best model weights (saved via early stopping)
└── README.md
```

---

## ⚙️ Technical Details

### Architecture
- **Base Model:** Inception V3 (ImageNet pre-trained)
- **Modification:** Final FC layer replaced → `Linear(2048 → 6)`
- **Fine-tuning:** Entire network end-to-end

### Training Configuration

| Parameter | Value |
|---|---|
| Optimizer | AdamW |
| Learning Rate | 1e-4 |
| Batch Size | 32 |
| Max Epochs | 10 |
| Early Stopping Patience | 3 |
| Loss Function | Cross Entropy |
| Random Seed | 44 |

### Key Implementation Decisions
- **AdamW** over Adam — decoupled weight decay acts as regularization, crucial for fine-tuning on a small dataset
- **Early Stopping** — halts training when validation loss stops improving, automatically saving the best weights
- **`model.train()` / `model.eval()`** — toggled correctly to control dropout and batch norm behavior
- **Logits extraction** — Inception V3 returns an `InceptionOutputs` named tuple during training; `.logits` is extracted explicitly

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install torch torchvision tqdm matplotlib numpy
```

### Running the Notebook
1. Clone this repository
2. Update the `PATH` variable in the notebook to point to your dataset location
3. Run all cells sequentially

### Dataset Structure Expected
```
dataset/
├── cardboard/
│   ├── img1.jpg
│   └── ...
├── glass/
├── metal/
├── paper/
├── plastic/
└── trash/
```

---

## 📊 Results

The model achieves **~93% accuracy** on the held-out test set without any data augmentation — a strong result demonstrating the power of Transfer Learning even on limited datasets.

Training curves show consistent convergence with no significant overfitting gap between training and validation performance.

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=Jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge)

---

<div align="center">

Made with Abdullah Bakr | Transfer Learning · PyTorch · Computer Vision

</div>
