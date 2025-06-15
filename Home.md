Welcome to the Ontology-based-PPI-explanation-using-LLMs wiki!

# 🎯 Project Overview
Title: Ontology-based Explanation of Protein-Protein Interactions using LLMs

This project aims to explain protein-protein interactions (PPIs) in biomedical literature by identifying interaction keywords in sentences and mapping them to terms in the Interaction Network Ontology (INO). We leverage large language models (LLMs) like LLaMA-2, and plan to extend this work by exploring newer models and larger datasets.

# 🧪 Objectives
Extract interaction keywords from PPI-related biomedical text.

Map these keywords to structured ontology terms (INO).

Compare different LLMs (zero-shot, few-shot, fine-tuned) for keyword extraction.

Evaluate model performance using INO-based ground truth.

# ✅ Planned To-Do List
## 📌 Phase 1: Reproduction of Baseline
 Reproduce the original pipeline from the paper using the LLL INO dataset.

 Implement preprocessing and protein tagging ([PROTEIN1], [PROTEIN2]).

 Apply:

Zero-shot prompting

Few-shot prompting

Parameter-efficient fine-tuning using LoRA + 4-bit quantization

 Evaluate precision, recall, and F1-score using INO terms.

## 🚀 Phase 2: Model Benchmarking
 Run the same experiments using newer models:

LLaMA 3 -> Script ready, first fine-tuning done

LLaMA 4 -> Script ready

Mistral -> Script ready, first fine-tuning done

Qwen 2.5 -> Script ready, first fine-tuning done

(Optionally) GPT-4 / Claude / Gemini for comparison

 Compare performance across models and prompting strategies.

### 📈 Phase 3: Dataset Expansion
 Transition to a larger and more diverse PPI dataset.

 Re-align preprocessing and annotation with INO or a broader ontology.

 Evaluate generalizability of fine-tuned models on the new dataset.

# 📂 Resources
LLL-INO Dataset: HuggingFace

INO Ontology: [GitHub](https://github.com/INO-ontology/ino)

Base Code: [Reproduction repo](https://github.com/bengisucam/Ontology-based-PPI-explanation-using-LLMs)
