# BERT Named Entity Recognition using Hugging Face Transformers

## Overview

This repository demonstrates the implementation and fine-tuning of a **BERT-based Transformer model** for the **Named Entity Recognition (NER)** task using the **CoNLL-2003 dataset**.

The project utilizes the **Hugging Face Transformers library** with **PyTorch** to fine-tune a pre-trained BERT model for token classification. The implementation is provided as a fully executable **Jupyter Notebook**, making it easy to follow the training pipeline, understand the model architecture, and reproduce the results.

The notebook includes detailed explanations covering:

- Data preprocessing and tokenization
- Transformer architecture configuration
- Model fine-tuning
- Hyperparameter tuning
- Evaluation of NER performance metrics

This project demonstrates how transformer models can be applied to structured NLP tasks such as entity extraction.

---

## Dataset

The model is trained and evaluated using the **CoNLL-2003 Named Entity Recognition dataset**, which contains labeled tokens for the following entity classes:

- **LOC** – Locations
- **ORG** – Organizations
- **PER** – Persons
- **MISC** – Miscellaneous entities

---

## Model Architecture

The implementation uses a **pre-trained BERT transformer** for token classification.

Key characteristics:

- Pre-trained BERT encoder
- Token-level classification head
- Fine-tuning on labeled NER dataset
- Implemented with **Hugging Face Transformers**
- Training executed using **PyTorch**

---

## Optimal Hyperparameters

| Hyperparameter | Value |
|---|---|
| Epochs | 5 |
| Batch Size | 32 |
| Learning Rate | 0.00005 |
| Maximum Sequence Length | 128 |
| LR Warmup Proportion | 0.1 |
| Weight Decay | 0.01 |

---

## Model Performance

### Validation Performance

| Entity | Precision | Recall | F1-score |
|------|------|------|------|
| LOC | 0.9645 | 0.9733 | 0.9628 |
| MISC | 0.8815 | 0.9122 | 0.8997 |
| ORG | 0.9288 | 0.9229 | 0.9259 |
| PER | 0.9666 | 0.9754 | 0.9722 |
| **AVG / Total** | **0.9456** | **0.9534** | **0.9495** |

### Test Performance

| Entity | Precision | Recall | F1-score |
|------|------|------|------|
| LOC | 0.9227 | 0.9371 | 0.9249 |
| MISC | 0.7698 | 0.8284 | 0.7995 |
| ORG | 0.8838 | 0.9097 | 0.8989 |
| PER | 0.9654 | 0.9691 | 0.9623 |
| **AVG / Total** | **0.9065** | **0.9209** | **0.9135** |

---

## Repository Structure