# P7 — Integrative Industry Synthesis
## CEREBRA-CogAssess: Integrative AI System for Cognitive Training in Dementia

**Udacity Machine Learning Engineer Nanodegree**  
**Author:** Qeis Kamran | GitHub: [cerebralabs-qk](https://github.com/cerebralabs-qk)

---

## Project Summary

CEREBRA-CogAssess integrates four prior capstone projects into a cohesive clinical AI pipeline for personalised cognitive training and dementia pre-screening. The system deploys as browser-based gamified assessments driven by a Bayesian adaptive engine grounded in Ebbinghaus forgetting theory and Item Response Theory.

**Industry:** Healthcare / Medical AI  
**Problem:** 55M dementia patients lack personalised, evidence-based cognitive training tools  
**Approach:** Bayesian adaptive cognitive games + VAE patient profiling + ReAct orchestration

---

## Integration Map

| Prior Project | Method | Role in P7 |
|---|---|---|
| **P2** | Bayesian Beta(α,β) statistics | Adaptive difficulty engine + Ebbinghaus R(t) = e^(-t/θ·S) |
| **P3** | RandomForest classification | Cognitive domain classifier (Normal / MCI / Early AD) |
| **P5** | CVAE on OASIS-1 brain MRI | Patient persona profiles + memory strength scalar S |
| **P6** | ReAct agentic AI | Session orchestration, escalation, safeguards |

---

## Submission Files

| File | Description |
|---|---|
| `cerebra_cogassess_integration.ipynb` | Integration notebook — P2+P3+P5+P6 pipeline, runs clean |
| `Sprint_S1_Bayesian_Engine.html` | Cognitive game: Bayesian adaptive baseline |
| `Sprint_S2_Trail_Making_B.html` | Cognitive game: Executive function (Trail-Making B) |
| `Sprint_S3_Stroop_DualTask.html` | Cognitive game: Inhibition + dual-task attention |
| `Sprint_S4_Memory_Palace.html` | Cognitive game: Spatial recall + Ebbinghaus forgetting (NEW) |
| `P7_Reflective_Synthesis_Paper.pdf` | Synthesis paper (1,800 words, 16 references) |
| `P7_Reflective_Synthesis_Paper.docx` | Word version |
| `requirements.txt` | Reproducibility file |

---

## Mathematical Foundation

The system's mathematical coherence is its defining feature:

```
R(t) = exp(−t / (θ · S))          # Ebbinghaus forgetting curve
θ ~ Beta(α, β)                     # Bayesian ability posterior
α ← α+1 (correct), β ← β+1 (wrong) # Conjugate update
S = {1.0, 0.65, 0.40}             # VAE persona memory strength
N = floor(3 + θ·6)                 # Adaptive grid size
```

---

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook cerebra_cogassess_integration.ipynb
# Open any Sprint HTML file in browser for interactive games
```

---

## Clinical Context

This system is a prototype for the CEREBRA-DX platform (CEREBRA Laboratories AG, HRB 6686), targeting DiGA certification and EU market entry. All patient data is synthetic. Not approved for clinical use.
