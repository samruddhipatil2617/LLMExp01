# Exploring Pre-trained Language Models Using Hugging Face Transformers

## Overview
This project explores and implements predefined and pre-trained Transformer-based language models using the Hugging Face Transformers library. It demonstrates different Natural Language Processing (NLP) tasks by utilizing existing models without training them from scratch.

The project focuses on understanding how pre-trained language models process text and perform various NLP applications.

## Objectives
- Explore pre-trained language models available on Hugging Face.
- Understand the working of Transformer-based models.
- Implement text generation, text classification, and masked word prediction.
- Learn how to load and use pre-trained models through the Transformers pipeline API.

## Technologies Used
- **Programming Language:** Python
- **Library:** Hugging Face Transformers
- **Deep Learning Framework:** PyTorch
- **Platform:** Google Colab / Jupyter Notebook

## Models and Implementations

### 1. Text Generation Using GPT-2
**Model:** `gpt2`

GPT-2 is a decoder-only Transformer model used for generating human-like text based on an input prompt. It predicts the next token iteratively to generate meaningful text.

**Implementation:**
- Load the pre-trained GPT-2 model.
- Provide an input prompt.
- Generate text using the text-generation pipeline.
- Display the generated output.

**Applications:**
- Content generation
- Chatbots
- Story and article writing
- Text completion
- Email drafting

### 2. Text Classification Using DistilBERT
**Model:** `distilbert/distilbert-base-uncased-finetuned-sst-2-english`

DistilBERT is a lightweight Transformer model derived from BERT. In this project, it is used for sentiment classification to categorize input sentences as Positive or Negative.

**Implementation:**
- Load the pre-trained DistilBERT model.
- Provide input sentences.
- Classify sentences based on sentiment.
- Display predicted labels and confidence scores.

**Applications:**
- Sentiment analysis
- Spam detection (with an appropriate spam-trained classifier)
- Customer feedback analysis
- News categorization (with an appropriate news classifier)
- Social media monitoring

### 3. Masked Word Prediction Using BERT
**Model:** `bert-base-uncased`

BERT (Bidirectional Encoder Representations from Transformers) is an encoder-based language model that understands context from both directions. It uses Masked Language Modeling (MLM) to predict missing words in a sentence.

**Implementation:**
- Load the pre-trained BERT model.
- Provide a sentence containing a `[MASK]` token.
- Predict possible missing words using the fill-mask pipeline.
- Display predicted words and their scores.

**Example:**

Input: `Artificial Intelligence is a [MASK] technology.`

Output: Predicted words based on the surrounding context.

**Applications:**
- Word prediction
- Autocomplete systems
- Writing assistance
- Language learning
- Contextual text understanding

## Hugging Face Transformers Pipeline

The project uses the `pipeline()` API to simplify model implementation.

The pipeline automatically handles:
- Model loading
- Tokenization
- Input preprocessing
- Model inference
- Output generation

## Installation

Install the required libraries:

```bash
pip install transformers torch
```

## Project Structure

```text
HuggingFace-Transformers/
│
├── GPT2_Text_Generation.ipynb
├── DistilBERT_Text_Classification.ipynb
├── BERT_Masked_Word_Prediction.ipynb
└── README.md
```

## Key Learnings
- Understanding pre-trained Transformer architectures.
- Exploring different NLP tasks using Hugging Face.
- Working with GPT-2, BERT, and DistilBERT.
- Understanding text generation, sentiment classification, and masked language modeling.
- Using the Transformers pipeline API for model inference.

## Conclusion

This project demonstrates the practical use of predefined and pre-trained Transformer models through the Hugging Face Transformers library. GPT-2 was used for text generation, DistilBERT for sentiment classification, and BERT for masked word prediction.

The experiments provide practical exposure to Transformer-based language models and their applications in Natural Language Processing.

