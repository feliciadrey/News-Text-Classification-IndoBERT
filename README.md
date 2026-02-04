# Indonesian News Classification with IndoBERT  
### Single-Stage vs Hierarchical Multi-Stage LLM Classification

This project implements an LLM-based NLP pipeline for classifying Indonesian sports news articles using IndoBERT, a pretrained Transformer model for Bahasa Indonesia.  
The main objective is to compare flat (1-stage) and hierarchical (2-stage) classification architectures and evaluate their impact on performance, generalization, and error reduction.

---

## Problem Overview

Sports news articles often share overlapping vocabulary across categories. For example, terms like *pertandingan*, *atlet*, or *kompetisi* appear in both football and non-football contexts, making direct multi-class classification challenging.

To address this, two modeling strategies are explored:
- **1-Stage Classification**: Directly classifying news into all categories in a single model.
- **2-Stage Classification**: Decomposing the task into a coarse-to-fine hierarchy.

---

## Dataset Construction

- **Sources**:  
  - Detik.com  
  - Liputan6.com
- **Categories**:
  - Olahraga Non Sepak Bola  
  - Liga Inggris  
  - Liga Indonesia  
  - Liga Spanyol  
  - Liga Italia
- **Dataset Size**: 270 articles (balanced across labels)

The dataset was built via **custom web scraping**, with:
- Content-level deduplication
- Paragraph filtering to remove boilerplate, ads, and metadata
- Length-based filtering to retain informative articles

---

## Exploratory Data Analysis

EDA confirmed that:
- Label distribution is balanced across all five classes
- Articles have comparable text lengths across categories
- Data is sourced evenly from both media outlets, reducing source bias

---

## Text Preprocessing

The preprocessing pipeline includes:
- Case folding
- URL, mention, hashtag removal
- Removal of punctuation, digits, and parenthetical text
- Tokenization
- Stopword removal (Indonesian + English)
- Lemmatization to preserve grammatical meaning

This ensures linguistically consistent input while retaining semantic content.

---

## Model Architecture

### Base Model
- **IndoBERT (indobenchmark/indobert-base-p1)**
- Fine-tuned using HuggingFace Transformers
- Maximum sequence length: 256 tokens

---

### One-Stage Classification
- Single model predicts all 5 classes directly
- Hyperparameter tuning performed on:
  - Learning rate
  - Batch size
- Evaluated using accuracy, precision, recall, and F1-score

**Strengths**
- Simpler pipeline
- Faster inference

**Limitations**
- More prone to confusion between semantically similar classes

---

### Two-Stage (Hierarchical) Classification

**Stage 1**
- Binary classification:
  - Non-Football vs Football

**Stage 2**
- Multi-class classification for football articles:
  - Liga Inggris
  - Liga Indonesia
  - Liga Spanyol
  - Liga Italia

The second stage is only applied when Stage 1 predicts *Football*, reducing class overlap and ambiguity.

---

## Evaluation & Results

### Test Set Performance

| Model | Accuracy | Precision | Recall | F1-score |
|-----|---------|----------|--------|---------|
| 1-Stage | 96.3% | 96.4% | 96.3% | 96.3% |
| 2-Stage | **100%** | **100%** | **100%** | **100%** |

### Key Observations
- The **1-stage model** performs strongly but shows minor confusion between *Liga Indonesia* and *Non-Football*.
- The **2-stage model** achieves perfect classification on the test set by reducing semantic overlap through task decomposition.
- Hierarchical modeling improves robustness and interpretability at the cost of added complexity.

---

## Error Analysis

- Confusion matrices show cleaner separation in the 2-stage approach.
- No misclassifications occur in the final hierarchical model.
- Results demonstrate how **architectural design choices** can significantly impact NLP system performance.

---

## Conclusion

This project demonstrates that:
- LLM-based text classification benefits from **task decomposition** when classes share linguistic similarity.
- Hierarchical modeling can outperform flat classification even with the same pretrained backbone.
- System-level design is as important as model choice in applied NLP.

---

## Tools & Libraries

- Python
- HuggingFace Transformers
- PyTorch
- Scikit-learn
- BeautifulSoup
- NLTK
- Matplotlib & Seaborn
