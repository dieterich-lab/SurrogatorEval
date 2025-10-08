# SurrogatorEval

This repository evaluates two approaches using Large Language Models (LLMs) to assess whether surrogate (privacy-preserving) corpora can replace original corpora for downstream tasks on German clinical texts without degrading performance or compromising privacy.

The evaluation focuses on doctoral letters containing Personally Identifiable Information (PII) health data, demonstrating that surrogates maintain utility while providing robust privacy protection.

## Used Data

Both projects uses GraSCCo text corpus and their derivates from

* Lohr, C. (2025). Data Preparation for GraSCCo's De-Idendification (Version v1). Zenodo.
[https://doi.org/10.5281/zenodo.17151715](https://doi.org/10.5281/zenodo.17151715)

## Projects

### 1. LLM_NER_PII_EVAL

This project evaluates whether a **surrogate (privacy-preserving) corpus** can replace an **original** corpus for **Named Entity Recognition (NER)** on German clinical texts **without degrading downstream utility**.

**Result:** **No degradation** observed — F1 on surrogate is slightly **higher** than on original.

| Corpus    | TP  | FP  | FN  | Precision | Recall | F1     |
| --------- | --- | --- | --- | --------- | ------ | ------ |
| Surrogate | 783 | 147 | 409 | 0.8419    | 0.6569 | 0.7380 |
| Original  | 786 | 167 | 414 | 0.8248    | 0.6550 | 0.7301 |

For detailed information, see the `LLM_NER_PII_EVAL/` directory.

### 2. LLM_2AFC_PII_EVAL

This project contains the code and methodology for a **Two-Alternative Forced-Choice (2AFC) Linkage Test**, designed to quantitatively evaluate the privacy preservation of de-identified clinical texts that use realistic surrogates.

**Goal:** To determine if a sophisticated attacker, proxied by a Large Language Model (LLM), can re-identify original Personally Identifiable Information (PII) from a de-identified text at a rate better than random chance.

**Result:** Across 1,436 trials, the `openai/gpt-oss-20b` model achieved an accuracy of **50.77%**. This performance is statistically **indistinguishable from and equivalent to random chance** (50%).

For detailed information, see the `LLM_2AFC_PII_EVAL/` directory.

## Installation

Each project has its own `requirements.txt`. To install dependencies for both:

```bash
pip install -r LLM_NER_PII_EVAL/requirements.txt
pip install -r LLM_2AFC_PII_EVAL/requirements.txt
```

## Quickstart

Refer to the individual project directories for detailed instructions:

- `LLM_NER_PII_EVAL/README.md`
- `LLM_2AFC_PII_EVAL/README.md`
