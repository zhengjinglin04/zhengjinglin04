# Jinglin Zheng

Final-year **BSc (Hons) Computer Science** student at the **University of Nottingham**, through the UNNC–UoN 2+2 pathway. Expected graduation: July 2027.

I study **reliable LLM decision-making**: how evaluation design, evidence and computational cost affect whether a model should answer or abstain.

[Personal website](https://zhengjinglin04.github.io/) · [Academic CV](https://zhengjinglin04.github.io/Jinglin_Zheng_Academic_CV.pdf) · [ORCID](https://orcid.org/0009-0008-2482-5396) · [Email](mailto:scyjz26@nottingham.ac.uk)

## Research

My independent research (July 2025–October 2026) progressed from detecting hidden evaluation flaws to testing signal value and studying calibration budgets.

- **Evaluation validity.** In a joint audit of 2,800 QA examples, we uncovered context reuse in 267 of 280 test rows despite zero exact-prompt overlap. I helped rebuild the evaluation around context-disjoint testing and excluded exposed components.
- **Signal value and computational cost.** Co-designed controlled comparisons across Qwen3-8B and Llama-2-7B-Chat. On 600 questions from 120 new documents, the full dynamic feature set incurred 17–27× latency without a statistically established ranking gain over the low-cost baseline.
- **Calibration budgets.** Co-designed 288 experimental arms on 5,600 documents to compare document breadth, question depth and risk-certifier choice. This remains an unpublished research study.

**Current dissertation:** Evidence-aware multi-agent question answering, supervised by **Dr Jeremie Clos**. Investigating candidate-answer preservation, documentary evidence checks and abstention, with controlled comparisons on SQuAD 2.0.

## Papers

1. **Context-Disjoint Evaluation of LLM Answer-or-Abstain Routing: A Data-Quality Audit.**  
   Jinglin Zheng\* and Liang Liao\*. **ADMA 2026, Responsible Data Intelligence (RDI) Special Session — short paper.** [Bibliographic record](https://dblp.org/rec/conf/adma/ZhengL26)

2. **Auditing Generation-Derived Signals for LLM Abstention: Incremental Value and Cost.**  
   Liang Liao\* and Jinglin Zheng\*. **IEEE Big Data 2026, 12th Special Session on Intelligent Data Mining (IDM) — accepted regular paper (oral presentation).**

*Equal contribution and shared first authorship; both authors are corresponding authors.*

## Software engineering

**DR BEANS — AI-integrated inventory management system**  
Core backend developer · Eight-member team · September 2025–May 2026

Built Python/FastAPI services connecting vision outputs, inventory data, the frontend and AI services. Implemented price-history tracking and threshold-based email alerts. When local Llama2 latency limited interactive use, helped the team move to a cloud-based Bailian Chat Agent and adapted the backend integration.

API refactoring, endpoint testing and deployment configuration helped resolve cross-component problems and deliver a working end-to-end system.

**Tools:** Python · Java · SQL · FastAPI · PyTorch · Hugging Face Transformers · scikit-learn · Git

For full research, training and project details, see my [website](https://zhengjinglin04.github.io/) and [CV](https://zhengjinglin04.github.io/Jinglin_Zheng_Academic_CV.pdf).
