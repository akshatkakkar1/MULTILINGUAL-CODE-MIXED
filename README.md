# Hinglish Code-Mixed Text Summarization

Multilingual abstractive summarization for Hindi, English, and code-mixed (Hinglish) text.

## Overview

Fine-tune IndicBART/mT5 on ILSUM dataset for multilingual summarization with planned Hinglish augmentation.

## Project Plan

### Phase 1 — Baseline Multilingual Summarizer
- Train on ILSUM Hindi + English datasets
- Build clean preprocessing and training pipeline
- Fine-tune IndicBART / mT5 for summarization
- Evaluate using ROUGE, BERTScore, and METEOR

### Phase 2 — Code-Mixed Augmentation
- Add Hinge Hinglish dataset for domain adaptation
- Improve performance on informal code-mixed text
- Compare baseline vs augmented results

## Current Status

✅ ILSUM dataset loaded and merged  
✅ Preprocessing completed  
✅ Cleaned dataset saved and ready for tokenization  
🔄 Phase 1 Training — coming next

## Directory Structure

```
├── notebooks/        Colab notebooks (preprocessing, training)
├── src/              Core scripts (preprocess, train, evaluate)
├── data/             Raw & processed datasets
├── results/          Plots, metrics, model checkpoints
└── docs/             Project notes & documentation
```

## Datasets

- ILSUM (Hindi + English)
- Hinge (Phase 2 - planned)

## Metrics

ROUGE | BERTScore | METEOR
