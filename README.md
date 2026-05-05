# 🫀 ECG Analyzer + LLM-based Clinical Explanation System

A GenAI project that combines deep learning-based ECG classification with a Large Language Model (LLM) pipeline to generate clinical explanations for arrhythmia detection.

---

## 📌 Overview

This system analyzes ECG signals from the **MIT-BIH Arrhythmia Dataset** and provides:
- Automated arrhythmia classification using a **1D CNN-LSTM** model
- Natural language clinical explanations powered by an **LLM pipeline**
- A **RAG (Retrieval-Augmented Generation)** pipeline using FAISS + Sentence Transformers
- An interactive **Gradio UI** for demo and testing

---

## 🔧 Pipeline

| Step | Description |
|------|-------------|
| 1 | Setup & Installations |
| 2 | Data Loading & Preprocessing |
| 3 | ECG Model Training (1D CNN-LSTM) |
| 4 | Evaluation (Classification Metrics) |
| 5 | RAG Pipeline (FAISS + Sentence Transformers) |
| 6 | LLM Pipelines (Base / Prompt-Engineered / RAG) |
| 7 | Fine-Tuning with QLoRA (PEFT) |
| 8 | LLM Evaluation (BLEU / ROUGE) |
| 9 | Hallucination & Error Analysis |
| 10 | Gradio UI Demo |

---

## 📂 Project Structure

```
ECG-Analyzer/
├── GenAIProject_ECG_Analyzer_LLM_Clinical_System_.ipynb   # Main notebook
├── ECG_Project_VIVA_Prep.docx                             # VIVA preparation document
└── README.md
```

> **Note:** The dataset (`mitbih_test.csv`) and Kaggle credentials (`kaggle.json`) are excluded from this repository. Download the dataset from [Kaggle - MIT-BIH Arrhythmia Dataset](https://www.kaggle.com/datasets/shayanfazeli/heartbeat).

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Google Colab (recommended, GPU T4 used for training)
- Kaggle account (to download the dataset)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Eshna09/ECG-Analyzer.git
   cd ECG-Analyzer
   ```

2. Download the dataset from Kaggle and place `mitbih_test.csv` in the project root.

3. Open the notebook in Google Colab or Jupyter and run cells sequentially.

---

## 🧠 Tech Stack

- **Deep Learning:** PyTorch, 1D CNN-LSTM
- **LLM / NLP:** Hugging Face Transformers, PEFT (QLoRA), Sentence Transformers
- **RAG:** FAISS
- **Evaluation:** BLEU, ROUGE
- **UI:** Gradio
- **Dataset:** MIT-BIH Arrhythmia Dataset (via Kaggle)

---

## 📊 Dataset

**MIT-BIH Arrhythmia Dataset** — available on Kaggle:  
🔗 https://www.kaggle.com/datasets/shayanfazeli/heartbeat

---

## 👩‍💻 Author

**Eshna** — [GitHub](https://github.com/Eshna09)
