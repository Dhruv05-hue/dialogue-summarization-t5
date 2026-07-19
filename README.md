# 📝 Dialogue Summarization using T5 Transformer

A Natural Language Processing (NLP) project that fine-tunes Google's **T5 (Text-To-Text Transfer Transformer)** model for **abstractive dialogue summarization** using the **SAMSum** dataset. The model generates concise and meaningful summaries from multi-turn conversations.

---

## 📌 Project Overview

This project demonstrates how to fine-tune a pre-trained Transformer model using the **Hugging Face Transformers** library for dialogue summarization.

The model is trained on the **SAMSum** dataset, which contains real-world conversations paired with human-written summaries.

---

## 🚀 Features

- Fine-tuned **T5-small** model
- Dialogue summarization using the **SAMSum** dataset
- Text preprocessing and data cleaning
- Tokenization using Hugging Face Tokenizer
- Model training using Hugging Face Trainer API
- Summary generation using `model.generate()`
- Trained model published on **Hugging Face Hub**

---

## 🛠️ Tech Stack

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Pandas
- NumPy
- Google Colab (GPU Training)
- Jupyter Notebook

---

## 📂 Project Structure

```
dialogue-summarization-t5/
│
├── TextSummarizer.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── samsum-train.csv         # Ignored
├── samsum-validation.csv    # Ignored
└── samsum-test.csv          # Ignored
```

---

## 📊 Dataset

**Dataset:** SAMSum

The SAMSum dataset contains thousands of real-world conversations paired with human-written summaries for training dialogue summarization models.

> **Note:** The dataset is not included in this repository. You can download it using the Hugging Face Datasets library.

---

## 🤖 Model

### Base Model

- **T5-small**

### Task

- Dialogue Summarization

### Framework

- Hugging Face Transformers

---

# 🤗 Trained Model

The fine-tuned model is publicly available on Hugging Face.

**Model Repository**

👉 **https://huggingface.co/dhruv-ai-05/t5-dialogue-summarizer**

---

## 📦 Load the Trained Model

```python
from transformers import T5ForConditionalGeneration, T5Tokenizer

model = T5ForConditionalGeneration.from_pretrained(
    "dhruv-ai-05/t5-dialogue-summarizer"
)

tokenizer = T5Tokenizer.from_pretrained(
    "dhruv-ai-05/t5-dialogue-summarizer"
)
```

---

## ▶️ Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/Dhruv05-hue/dialogue-summarization-t5.git
```

### 2. Install the required packages

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

Run:

```
TextSummarizer.ipynb
```

---

## 💡 Example

### Input

```
Alice: Are we still meeting tomorrow?
Bob: Yes, at 10 AM in the office.
Alice: Great, see you then.
```

### Generated Summary

```
Alice and Bob confirmed their meeting for tomorrow at 10 AM in the office.
```

---

## 📋 Requirements

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## 📈 Future Improvements

- Fine-tune **T5-base** and **T5-large**
- Compare performance with **BART** and **PEGASUS**
- Build a Streamlit web application
- Deploy using Hugging Face Spaces
- Add ROUGE and BLEU score evaluation
- Export the model as an inference API

---

## 🤝 Acknowledgements

- Google Research (T5)
- Hugging Face
- SAMSum Dataset Authors

---

## 👨‍💻 Author

**Dhruv**

- **GitHub:** https://github.com/Dhruv05-hue
- **Hugging Face:** https://huggingface.co/dhruv-ai-05

---

## ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub.