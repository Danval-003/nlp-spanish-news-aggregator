# Spanish News Summarization with Transformer Models

A comprehensive comparison of extractive and abstractive summarization approaches for Spanish news articles using the MLSUM-ES dataset.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Models](#models)
- [Results](#results)
- [Key Findings](#key-findings)
- [Requirements](#requirements)
  
---

## 🎯 Overview

This project implements and compares three text summarization approaches for Spanish news articles:

1. **Lead-3 Baseline** - Extractive baseline using first 3 sentences
2. **T5-small** - Seq2Seq model (English-pretrained)
3. **mT5-small** - Multilingual Seq2Seq model (101 languages)

**Goal:** Evaluate the importance of multilingual pretraining for non-English summarization tasks.

---

## 📚 Dataset

**MLSUM (Multilingual Summarization)**
- **Language:** Spanish (ES)
- **Source:** News articles from various Spanish media outlets
- **Training set:** 16,000 articles
- **Validation set:** 2,000 articles
- **Test set:** 2,000 articles
- **Average article length:** ~500 words
- **Average summary length:** ~30 words
- **Task:** Abstractive summarization
  
---

## 🤖 Models

### 1. Lead-3 Baseline (Extractive)
- **Method:** Extract first 3 sentences of article
- **Rationale:** News articles typically follow inverted pyramid structure
- **Advantages:** Fast, no training required
- **Limitations:** Cannot abstract or paraphrase

### 2. T5-small (Abstractive)
- **Architecture:** Encoder-Decoder Transformer
- **Parameters:** 60M
- **Pretraining:** English-only (C4 dataset)
- **Vocabulary:** 32,128 tokens (English-optimized)
- **Training:**
  - Epochs: 1
  - Batch size: 4 (effective: 16 with grad accumulation)
  - Learning rate: 4e-5
  - Optimizer: AdamW

### 3. mT5-small (Abstractive)
- **Architecture:** Encoder-Decoder Transformer
- **Parameters:** 300M
- **Pretraining:** Multilingual (101 languages including Spanish)
- **Vocabulary:** 250,112 tokens (multilingual-optimized)
- **Training:**
  - Epochs: 1
  - Batch size: 4 (effective: 16 with grad accumulation)
  - Learning rate: 5e-5
  - Optimizer: AdamW
---

## 📊 Results

### Table 1: ROUGE F1 Scores Comparison

| Metric        | Lead-3 (%) | T5 (%)  | mT5 (%) | Best Model |
|---------------|------------|---------|---------|------------|
| **ROUGE-1 F1** | 20.83     | 15.62   | **23.67** | **mT5**    |
| **ROUGE-2 F1** | 7.20      | 0.68    | **7.43**  | **mT5**    |
| **ROUGE-L F1** | 15.20     | 11.80   | **18.72** | **mT5**    |

### Table 2: ROUGE-1 Detailed Breakdown

| Metric      | Lead-3 (%) | T5 (%)  | mT5 (%) | Best Model |
|-------------|------------|---------|---------|------------|
| **Precision** | 14.20     | 16.93   | **28.35** | **mT5**    |
| **Recall**    | **49.26** | 16.07   | 22.72   | **Lead-3** |
| **F1**        | 20.89     | 15.58   | **23.71** | **mT5**    |

### Table 3: Improvements Over Baseline

| Metric        | T5 Diff (%) | mT5 Diff (%) | Better Model |
|---------------|-------------|--------------|--------------|
| **ROUGE-1 F1** | -5.21      | **+2.84**    | **mT5**      |
| **ROUGE-2 F1** | -6.52      | **+0.23**    | **mT5**      |
| **ROUGE-L F1** | -3.40      | **+3.52**    | **mT5**      |


## 🔍 Key Findings

### ✅ mT5-small (Winner)

**Strengths:**
- Best performance across all metrics
- +13.6% relative improvement over baseline
- +51.5% better than T5
- High precision (28.35%) - generates concise, relevant summaries
- No hallucinations in best-performing examples

**Why it succeeds:**
- Multilingual pretraining includes Spanish
- Spanish-aware tokenization
- Native understanding of Spanish grammar and syntax

### ❌ T5-small (Failure)
**Weaknesses:**
- 25% worse than baseline (-5.21 points)
- ROUGE-2: 0.68%
- Severe hallucinations and topic drift
- Repetition loops in generation

**Why it fails:**
- English-only pretraining
- No Spanish in vocabulary or training data
- Inefficient Spanish tokenization
- Cannot generate coherent Spanish text

## 📦 Minimal requirements
```txt
  numpy
  torch
  datasets
  evaluate
  rouge-score
  transformers
  tqdm
```
