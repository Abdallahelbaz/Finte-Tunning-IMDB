# Fine-Tuning Transformers on IMDb Sentiment Analysis

This project demonstrates how to fine-tune a pre-trained Transformer model using the Hugging Face 🤗 Transformers library on the IMDb movie review dataset for binary sentiment classification (positive vs. negative).

The notebook walks through the full NLP pipeline: data loading, preprocessing, tokenization, model fine-tuning, and evaluation.

---

##  Project Overview

Sentiment analysis is a fundamental Natural Language Processing (NLP) task.  
In this project, we fine-tune a pre-trained language model on the **IMDb dataset** to classify movie reviews as:

- ✅ Positive  
- ❌ Negative  

The goal is to show how transfer learning with Transformers enables high performance with minimal feature engineering.

---

## 🧠 Model & Techniques

- Pre-trained Transformer model (Hugging Face) (bert-base-uncased)
- Transfer learning / fine-tuning
- Tokenization with `AutoTokenizer`
- PyTorch training pipeline
- Binary text classification

---

## 📂 Dataset

We use the **IMDb Movie Reviews Dataset**, which contains 50,000 labeled reviews:

- 25,000 training reviews  
- 25,000 test reviews  
- Balanced positive/negative classes  

Loaded via the Hugging Face `datasets` library.

---

## ⚙️ Pipeline

The notebook follows these steps:

1. Install and import required libraries  
2. Load IMDb dataset  
3. Preprocess and tokenize text  
4. Load pre-trained Transformer model  
5. Fine-tune model on training data  
6. Evaluate on test data  
7. Analyze results  

---

## 🚀 How to Run

### 1. Clone the repository
```bash

```