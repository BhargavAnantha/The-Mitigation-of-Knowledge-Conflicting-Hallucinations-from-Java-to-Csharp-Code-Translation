# TraDeGen: Mitigating Knowledge-Conflicting Hallucinations in Java-to-C# Code Translation

## Overview
Large Language Models (LLMs) have recently shown strong capabilities in automatic code translation tasks. However, despite generating syntactically valid code, these models often produce **knowledge-conflicting hallucinations**, where the translated code violates API semantics, introduces invalid parameters, invokes non-existent methods, or contains logical inconsistencies. Such hallucinations reduce the reliability of LLM-based code migration systems in real-world software engineering applications.

This project proposes **TraDeGen (Translation–Detection–Generation)**, a multi-stage framework designed to detect and mitigate hallucinations in Java-to-C# code translation.

The framework consists of three major stages:

1. **Translation Stage**  
   Multiple code translation models are fine-tuned to perform Java-to-C# translation.

2. **Detection Stage**  
   A GraphCodeBERT-based classifier detects hallucinations in translated code and categorizes them into predefined hallucination classes.

3. **Correction Stage**  
   Hallucination-aware fine-tuned models iteratively correct erroneous translations to improve semantic correctness and translation quality.

---

# Proposed Architecture

TraDeGen follows the pipeline below:

Java Code → Translation Model → Hallucination Detection → Hallucination Correction → Refined C# Code

The framework supports iterative correction passes to progressively reduce hallucinations and improve generated code quality.

---

# Hallucination Categories

The project focuses on identifying and mitigating the following hallucination types:

- Misused API
- Invoking Wrong API
- Invalid Parameters
- Undeclared Variables
- Logical Errors
- Dead Code

---

# Models Used

## Translation Models
- CodeT5+ (770M)
- PLBART
- CodeLLaMA-7B
- CodeBERT
- StarCoder (analysis baseline)

## Hallucination Detection Model
- GraphCodeBERT-based multi-class classifier

---

# Dataset

A parallel Java–C# dataset containing approximately **10,295 aligned code pairs** is used for training.

To support hallucination-aware learning, an augmented dataset containing artificially injected hallucinations was created. The hallucinations were generated using LLM-based perturbation strategies and categorized into multiple semantic error types.

### Dataset Split
- Training Set
- Validation Set
- Test Set (499 samples)

For hallucination classification:
- Total Samples: ~19,954
- test Samples: 499 (dataset name Testing)

---

# Experimental Setup

Experiments were conducted using:
- Hugging Face Transformers
- PyTorch
- Google Colab
- NVIDIA T4/V100 GPUs

### Training Configuration
- Batch Size: 16
- Learning Rate: 2e-5
- Max Sequence Length: 512
- Epochs: 5

---

# Evaluation Metrics

The framework is evaluated using:
- CodeBLEU
- BLEU
- Weighted N-gram Match
- Syntax AST Match
- Dataflow Match
- Pass@k

---

# Key Results

## Translation Performance
Encoder–decoder architectures such as CodeT5+ and PLBART significantly outperform decoder-only and encoder-based models in both syntactic and semantic correctness.

## Hallucination Detection
The GraphCodeBERT classifier achieved:
- Accuracy: 98.09%
- F1 Score: 98.09%

## Hallucination Mitigation
The proposed TraDeGen pipeline substantially improves translation quality compared to standalone base translation models.

Example:
| Model | Base CodeBLEU | Proposed CodeBLEU |
|------|------|------|
| CodeT5+ | 0.1576 | 0.7118 |
| PLBART | 0.3283 | 0.6845 |
| CodeLLaMA | 0.3258 | 0.4199 |

---

# Repository Structure

```bash
├── datasets/
│   ├── train.jsonl
│   ├── validation.jsonl
│   └── test.jsonl
│
├── translation_models/
│   ├── codet5/
│   ├── plbart/
│   ├── codellama/
│   └── codebert/
│
├── classifier/
│   ├── graphcodebert_classifier/
│   └── training_scripts/
│
├── correction_models/
│   ├── codet5_corrector/
│   ├── plbart_corrector/
│   └── codellama_corrector/
│
├── evaluation/
│   ├── codebleu_scripts/
│   └── metrics_outputs/
│
└── README.md
