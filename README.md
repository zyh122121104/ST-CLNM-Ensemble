# ST-CLNM-Ensemble: Swin Transformer Ensemble for Central Lymph Node Metastasis Prediction in Papillary Thyroid Carcinoma

[![Python](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.4.1-red.svg)](https://pytorch.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📖 Overview

This repository contains the official implementation of our study on predicting central lymph node metastasis (CLNM) in patients with papillary thyroid carcinoma (PTC) using ultrasound images.

**Key contributions:**
- Implementation of Swin Transformer (Tiny) for CLNM prediction from thyroid ultrasound images
- Comparative evaluation against DenseNet121 and experienced ultrasound physicians
- Soft voting ensemble strategy combining ST, DenseNet121, and physician interpretations
- Demonstration of self-attention mechanism's advantage in global feature modeling for medical imaging

## 🏗️ Model Architecture

We employ two deep learning architectures:

| Model | Backbone | Parameters | Input Size |
|-------|----------|------------|------------|
| Swin Transformer | Tiny variant | ~28M | 224×224 |
| DenseNet121 | DenseNet-121 | ~8M | 224×224 |

The ensemble leverages a **soft voting mechanism** to integrate predictions from:
- Swin Transformer model
- DenseNet121 model
- Experienced ultrasound physicians' interpretations

## 🚀 Getting Started

### Prerequisites

```bash
Python >= 3.10
PyTorch >= 2.4.1
Torchvision >= 0.19.1