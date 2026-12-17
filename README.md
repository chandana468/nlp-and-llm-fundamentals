# NLP & Large Language Models (LLMs) – Hands-On Learning

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-orange?logo=googlecolab)
![NLP](https://img.shields.io/badge/Domain-NLP-green)
![Machine Learning](https://img.shields.io/badge/Focus-Machine%20Learning-blue)
![Generative AI](https://img.shields.io/badge/Focus-Generative%20AI-purple)

## Overview

This repository documents my hands-on learning journey through **Natural Language Processing (NLP), Neural Language Models, Transformers, and Large Language Models (LLMs)**.

It contains a comprehensive Google Colab notebook covering 10 fundamental topics, combining theoretical explanations, Python implementations, practical experiments, and a mini project.

The objective is to understand how computers process human language, how language models learn patterns from text, and how modern Transformer-based models generate meaningful responses and understand context.

## Learning Roadmap – 10 Core Topics

| No. | Topic | Concepts Covered |
|---|---|---|
| 01 | NLP Fundamentals | NLP pipeline, text preprocessing, tokenization, stopword removal |
| 02 | Language Models | Statistical language models, neural language models, evolution of LMs |
| 03 | Neural Language Models | Feedforward networks, RNN, LSTM, GRU |
| 04 | Word2Vec | Word embeddings, CBOW, Skip-Gram |
| 05 | Transformer Architecture | Encoder, decoder, self-attention, Query, Key, Value, Multi-Head Attention |
| 06 | BERT | Bidirectional context, encoder-only architecture, Masked Language Modeling |
| 07 | T5 | Text-to-Text architecture, text summarization, text generation |
| 08 | Tokenization | Word-level, character-level, subword tokenization, BPE, WordPiece |
| 09 | Embedding Vectors | Word embeddings, sentence embeddings, contextual embeddings |
| 10 | Cosine Similarity | Vector comparison, similarity calculation, semantic matching |

## Hands-On Mini Project: Semantic Search Engine

As a practical application of the concepts learned, I implemented a basic **Semantic Search Engine** using Sentence Transformers and Cosine Similarity.

### Project Objective

To retrieve relevant documents based on the meaning of a user's query rather than relying only on exact keyword matching.

### Implementation Workflow

**Step 1 – Create Knowledge Base**
- Prepare a collection of text documents related to AI, ML, NLP, Transformers, and Language Models.

**Step 2 – Generate Document Embeddings**
- Convert text documents into numerical vector representations using a Sentence Transformer model.

**Step 3 – Implement Semantic Search**
- Convert the user's query into an embedding.
- Compare the query vector with document vectors using Cosine Similarity.
- Rank documents based on similarity scores.

**Step 4 – Test the Search Engine**
- Enter different natural-language queries.
- Retrieve and display the top three most relevant documents with similarity scores.

### Model Used

`sentence-transformers/all-MiniLM-L6-v2`

### Key Concepts Applied
- Sentence Embeddings
- Vector Representations
- Sentence Transformers
- Cosine Similarity
- Semantic Search
- Information Retrieval

## Technologies & Libraries

| Category | Tools / Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab, Jupyter Notebook |
| NLP | NLTK |
| Word Embeddings | Gensim, Word2Vec |
| Machine Learning | Scikit-learn |
| Deep Learning | PyTorch |
| Pretrained Models | Hugging Face Transformers |
| Sentence Embeddings | Sentence Transformers |
| Numerical Computing | NumPy |

## Repository Structure

```text
NLP-and-LLM-Fundamentals/
│
├── NLP_and_LLM_Fundamentals.ipynb
│
└── README.md
```

The complete practical implementation and learning notes are organized in a single Jupyter Notebook.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/nlp-and-llm-fundamentals.git
```

### 2. Open the Notebook

Navigate to the downloaded repository and open:

`NLP_and_LLM_Fundamentals.ipynb`

Alternatively, upload the notebook directly to Google Colab.

### 3. Install Required Libraries

Run the installation commands provided inside the notebook.

### 4. Execute the Notebook

- Run the cells sequentially.
- Observe the outputs.
- Experiment with different text inputs.
- Modify queries and explore the results.

**Note:** An internet connection may be required to install libraries and download pretrained models.

## Key Learning Outcomes

Through this hands-on implementation, I explored:

- Fundamentals and applications of Natural Language Processing.
- Evolution and working principles of Language Models.
- Neural architectures such as RNN, LSTM, and GRU.
- Word representation techniques using Word2Vec.
- Transformer architecture and self-attention mechanisms.
- Pretrained language models such as BERT and T5.
- Tokenization and numerical text representations.
- Sentence embeddings and semantic similarity.
- Practical document retrieval using semantic search.

## Future Learning Goals

- Explore advanced Transformer architectures.
- Understand GPT and modern LLM architectures in greater depth.
- Learn Prompt Engineering.
- Implement Retrieval-Augmented Generation (RAG).
- Explore LLM fine-tuning techniques such as LoRA and QLoRA.
- Build AI applications using LLMs and Agentic AI frameworks.

## Author

**Chandana Kota**

B.Tech – Computer Science and Engineering

**Areas of Interest:** 
Artificial Intelligence | Machine Learning | Natural Language Processing | Generative AI

---

⭐ If you find this repository useful, feel free to explore the notebook and learn along with me.

*Learning by understanding, experimenting, and building.*
