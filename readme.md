<div align="center">

# PhysPRM: A Generative Process Reward Model with Fine-grained Diagnosis for Physics Problem Solving

[![Paper](https://img.shields.io/badge/paper-A42C25?style=for-the-badge&logo=arxiv&logoColor=white)](#) [![Website](https://img.shields.io/badge/Project_Page-000acc?style=for-the-badge&logo=githubpages&logoColor=000&logoColor=white)](#) [![Github](https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=000&logoColor=white)](#) [![HuggingFace](https://img.shields.io/badge/HugggingFace-fcd022?style=for-the-badge&logo=huggingface&logoColor=000)](#)

</div>

<div align="center">
  <p>
    <a href="#-overview" style="text-decoration: none; font-weight: bold;">🎯 Overview</a> •
    <a href="#-method" style="text-decoration: none; font-weight: bold;">👀 Method</a> •
    <a href="#-results" style="text-decoration: none; font-weight: bold;">🏆 Results</a>
  </p>
</div>

## 🎯 Overview

Large language models excel in general reasoning but still struggle with physics problem solving, which requires strict physical constraints, consistency, and fine-grained error diagnosis. Existing discriminative Process Reward Models (PRMs) only output scalar scores or simple labels, lacking explainability and diagnostic ability for physical reasoning errors.

<img src="./assets/case.png" alt="" style="width: 100%; max-width: 1000px; margin-top: 20px; margin-bottom: 10px;" id="case">


We propose **PhysPRM**, a generative process reward model tailored for physics problem solving. Instead of simple scoring, PhysPRM generates fine-grained natural language diagnoses, including step-level critiques, error types, and physical consistency judgments, while providing reliable confidence estimation.

To support training and evaluation, we build:
- **PhysPRM30K**: a 30K-scale training dataset with fine-grained step annotations;
- **PhysProcessBench**: a human-verified benchmark for physics error detection and classification.

PhysPRM can be used as a plug-and-play module to enhance LLMs via both **Best-of-N** selection and **critique-based reasoning refinement**.

## 👀 Method

PhysPRM is a generative PRM that performs explicit physics-aware Chain-of-Thought reasoning before judging each step. It outputs structured fine-grained diagnosis and uses token-level probabilities to measure confidence.

<img src="./assets/model.png" alt="" style="width: 100%; max-width: 1000px; margin-top: 20px; margin-bottom: 10px;" id="model">

The overall framework includes:
- Step-wise physics reasoning verification
- Fine-grained error classification and critique generation
- Confidence scoring from generative token distributions
- Two-stage training: Supervised Fine-Tuning (SFT) + Group Relative Policy Optimization (GRPO)

We also propose an automatic four-stage data synthesis pipeline:
Diverse Solution Generation → Automated Process Annotation → Data Filtering → Curriculum-based Organization.

## 🏆 Results

Extensive experiments on seven physics benchmarks show that PhysPRM significantly boosts LLMs’ physics reasoning performance:

<img src="./assets/results.png" alt="" style="width: 100%; max-width: 1000px; margin-top: 20px; margin-bottom: 10px;" id="results">


- Under Best-of-8 setting, PhysPRM improves Llama3.1-8B, Qwen2.5-7B-Instruct, Qwen2.5-32B-Instruct by **5.9**, **8.9**, **7.0** points respectively.
- In critique refinement, PhysPRM outperforms Gemini-2.5-Flash with an average gain of **10.3** points over three turns.
- On PhysProcessBench, PhysPRM achieves strong performance in physics error detection and fine-grained diagnosis.