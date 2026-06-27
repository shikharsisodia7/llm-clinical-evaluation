# llm-clinical-evaluation
Evaluating LLM antidepressant prescribing predictions against real-world EHR data across demographic subgroups
# LLM Clinical Decision Support Evaluation

Undergraduate research project at Santa Clara University evaluating how well 
large language models predict antidepressant prescribing patterns using 
real-world healthcare data.

## Overview
Given a patient's demographic profile and MDD diagnosis, LLMs are prompted to 
output a specific drug name. Outputs are mapped to 6 drug classes (SSRIs, SNRIs, 
NDRIs, TCAs, NaSSAs, Others) and compared against real-world prescribing 
distributions from OCHIN electronic health records.

## Models Evaluated
- LLaMA 3.1 8B
- Mistral 7B
- Mistral-Nemo 12B

## Methods
- 450 valid demographic-condition groups
- 25 inference runs per group
- 3-tier prompt design (minimal → detailed clinical persona)
- Evaluation: Spearman correlation, Top-1 hit rate, MAE, JSD
- Subgroup bias analysis by race, gender, and federal poverty level

## Key Results
| Model | Top-1 Hit | MAE | JSD |
|-------|-----------|-----|-----|
| LLaMA3.1-8B | 90.4% | 0.159 | 0.427 |
| Mistral-7B | 90.4% | 0.169 | 0.467 |
| Mistral-Nemo-12B | 90.2% | 0.159 | 0.429 |

## Tech Stack
Python, Pandas, SciPy, Ollama, SLURM, HPC/GPU computing
