## Hi, I'm Nazeef

I build ML systems I can measure: LLM agents, retrieval pipelines, and the evaluation harnesses that keep them honest. I also do research on machine learning for genomics and health.

- Currently contributing to open-source neuroinformatics ([Nipoppy](https://github.com/nipoppy/nipoppy))
- Interested in reliable LLM systems, evaluation, and ML for science and healthcare
- Based in Bengaluru, India

### Selected work

| Project | What it is | Result |
|---|---|---|
| [**Lakeer**](https://github.com/Nazeef1/lakeer) · [live](https://lakeer-gold.vercel.app) | Maths tutor that reads a photo of handwritten work, finds the first wrong line and coaches the student to fix it. The LLM proposes; a deterministic math.js engine re-checks every line and overrules it. | Eval with LLM-simulated students: broken lines found, **0 answer leaks**; works in 9 Indian languages |
| [**Trabajo AI**](https://github.com/Nazeef1/trabajo-ai) · [live](https://trabajo-ai.vercel.app) | 4-agent LangGraph pipeline for resume-to-job matching, with RAG over ChromaDB and Pydantic-validated outputs | LLM-judge agreement with human labels **71% → 86%**; 100+ users |
| [**QueryMind**](https://github.com/Nazeef1/querymind) | Natural-language-to-SQL agent with function calling and a three-layer read-only guardrail (AST checks, read-only transaction, SELECT-only role) | Needed tables retrieved for **93.8%** of a 64-question benchmark; CI reruns the benchmark on every change |
| [**DocsPilot**](https://github.com/Nazeef1/docspilot) | RAG assistant over the FastAPI docs: hybrid BM25 + pgvector retrieval, reciprocal rank fusion, cross-encoder re-ranking, cited answers | Recall@5 **0.78 → 0.91**; faithfulness **0.73 → 0.91** |
| [**EventSphere**](https://github.com/Nazeef1/events) | Event ticketing on microservices: FastAPI services, RabbitMQ (idempotent consumers, dead-letter queues), Redis | Atomic reservations prevent overselling under concurrent load |

### Research

- **Detection of pathogenic mutations in CFTR variants** (IEEE): DNABERT2 with LoRA adapters plus XGBoost on CFTR2, ClinVar and gnomAD variants, with leakage-safe splits. 0.81 PR-AUC.
- **Multimodal early dementia detection**: linguistic and acoustic (eGeMAPS) biomarkers from speech, ensemble classifiers, SHAP explanations. 89% ROC-AUC.

### Tools I use

Python · TypeScript · PyTorch · Hugging Face · LangGraph · FastAPI · Next.js · PostgreSQL / pgvector · Redis · RabbitMQ · Docker · GitHub Actions

### Find me

[Portfolio](https://nazeef1.github.io/Nazeef-portfolio/) · [LinkedIn](https://www.linkedin.com/in/nazeefrafiqui)
