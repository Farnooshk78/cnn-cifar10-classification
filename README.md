# CNN Image Classification on CIFAR-10

A systematic study of 13 Convolutional Neural Network (CNN) architectures and training strategies applied to the CIFAR-10 image classification dataset.

Built as part of the Deep Learning & Artificial Intelligence course at **[Nuclio Digital School](https://nuclio.school/)**.

---

## Overview

This project progressively builds and compares CNN models, introducing one improvement at a time to understand the impact of each technique on model performance.

| Project | Architecture / Strategy |
|---------|------------------------|
| 0 | Baseline CNN (1 Conv block) |
| 1 | 2 Convolutional layers |
| 2 | 2 Convolutional blocks (deeper) |
| 3 | + Dropout regularization |
| 4 | + Batch Normalization |
| 5 | + Batch Normalization & Dropout combined |
| 6 | Batch size tuning |
| 7 | Learning rate tuning (0.0005) |
| 8 | Data Augmentation (strong) |
| 9 | Data Augmentation (soft) |
| 10 | Optimizer change → RMSprop |
| 11 | Deeper CNN + L2 regularization |
| 12 | Deep CNN + soft augmentation + early stopping |

---

## Dataset

**CIFAR-10** — 60,000 color images (32×32 px) across 10 classes:

`airplane · automobile · bird · cat · deer · dog · frog · horse · ship · truck`

- 40,000 training / 10,000 validation / 10,000 test images
- Loaded directly via `keras.datasets.cifar10` (no manual download needed)

---

## Tech Stack

- Python 3
- TensorFlow / Keras
- NumPy
- Matplotlib

---

## Getting Started

```bash
# 1. Clone the repo
git clone <repo-url>
cd <repo-folder>

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook entregable_cnn_cifar10_Farnoosh_Koohi.ipynb
```

> The CIFAR-10 dataset downloads automatically on first run (~160 MB).

---

## Files

| File | Description |
|------|-------------|
| `entregable_cnn_cifar10_Farnoosh_Koohi.ipynb` | Main notebook with all 13 experiments |
| `entregable_cnn_cifar10_tf2_v0.ipynb` | Original template notebook |
| `cifar10_base_model.h5` | Pre-trained baseline model weights |
| `Deep Learning and Artificial Intelligence_Entregable.pdf` | Full project report |

---

## Author

**Farnoosh Koohi** — Data Science & AI student at Nuclio Digital School
