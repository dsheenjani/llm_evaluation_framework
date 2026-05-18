# Evaluating the Impact of Model Architecture and Provider Ecosystems on Large Language Models for Undergraduate Computer Science Tasks

This repository contains the implementation, evaluation framework, datasets, and research artifacts for a comparative study of Large Language Models (LLMs) on undergraduate-level computer science tasks.

The project investigates how both model architecture and inference provider ecosystems influence performance across multiple task categories including multiple-choice reasoning, open-ended theoretical questions, and code generation.

The evaluation framework combines objective metrics such as exact-match accuracy and execution-based correctness with qualitative assessment using an LLM-as-a-judge approach.

---

## Project Overview

Large Language Models are increasingly being used by students for programming assistance, conceptual understanding, and exam preparation. Despite this growing adoption, most existing evaluations focus on narrow benchmark tasks and often ignore practical deployment factors such as inference latency, provider infrastructure, consistency, and reliability.

This project introduces a unified evaluation framework designed specifically for undergraduate computer science tasks. The framework evaluates models across multiple dimensions while also examining the practical trade-offs between proprietary and open-source systems.

---

## Evaluated Models

The following models were evaluated under identical experimental conditions:

- LLaMA-3.3-70B (via Groq)
- DeepSeek-V3
- Gemini 3 Flash Preview

---

## Evaluation Tasks

The dataset consists of 400 undergraduate-level computer science questions spanning:

- Data Structures and Algorithms
- Operating Systems
- Database Management Systems
- Computer Security
- Machine Learning
- Discrete Mathematics
- Programming Fundamentals

Task types include:

- Multiple Choice Questions (MCQs)
- Open-ended theoretical questions
- Code generation tasks
- Execution-based programming problems

---

## Evaluation Metrics

The framework combines multiple evaluation dimensions:

### Objective Metrics
- MCQ Exact Match Accuracy
- Code Generation Pass@1
- Functional Correctness

### Qualitative Metrics
- Correctness
- Reasoning Quality
- Clarity
- Completeness
- Overall Response Quality

### System-Level Metrics
- Inference Latency
- Response Consistency
- Failure Rate
- Response Length

---

## Methodology

The evaluation pipeline follows a structured multi-stage workflow:

1. Dataset preprocessing and organization
2. Prompt construction based on task type
3. Multi-model API querying
4. Response parsing and extraction
5. Objective evaluation
6. Batch-based LLM judging
7. Result aggregation and visualization

The framework also includes:
- execution-based code evaluation,
- sandboxed testing,
- retry logic,
- consistency analysis,
- batch evaluation pipelines.

---

## Repository Structure

```bash
llm-evaluation-framework/
│
├── notebooks/
│   └── evaluation_pipeline.ipynb
│
├── reports/
│   ├── conference_paper.pdf
│   ├── final_report.pdf
│   └── synopsis.pdf
│
├── datasets/
│
├── results/
│
├── README.md
├── LICENSE
├── requirements.txt
└── .gitignore
```

---

## Key Findings

Some major findings from the study include:

- Gemini 3 Flash Preview achieved the strongest overall performance across most evaluation dimensions.
- LLaMA-3.3-70B demonstrated extremely strong code generation capability and the lowest latency.
- DeepSeek-V3 showed competitive MCQ accuracy but weaker execution-based code performance.
- Code generation proved to be significantly more discriminative than MCQ accuracy alone.
- Provider infrastructure had measurable impact on latency, consistency, and deployment behavior.
- Higher-performing models often exhibited lower response consistency across repeated queries.

---

## Research Contributions

This work contributes:

- A unified evaluation framework for undergraduate CS tasks
- Hybrid objective + qualitative evaluation methodology
- Provider ecosystem analysis alongside model comparison
- Execution-based evaluation pipeline
- Batch-based LLM-as-a-judge framework
- Multi-dimensional educational benchmarking approach

---

## Conference Paper

The repository includes:
- conference paper,
- project report,
- synopsis,
- evaluation methodology,
- experimental results.

---

## Requirements

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## Future Improvements

Potential future extensions include:

- Larger multi-domain datasets
- Additional open-source and proprietary models
- Multi-turn conversational evaluation
- Fine-grained hallucination detection
- Automated rubric calibration
- Multimodal evaluation tasks
- Distributed evaluation infrastructure

---

## Academic Context

This work was completed as part of a B.Tech Computer Science and Engineering (Artificial Intelligence and Machine Learning) research project at Manipal University Jaipur.

---

## License

This project is licensed under the MIT License.

---

## Author

Sheenjani Das  
Department of Artificial Intelligence and Machine Learning  
Manipal University Jaipur
