# GovernAI | Enterprise Data Governance Assistant

[![CI](https://github.com/Datamathican/governai-enterprise-data-governance/actions/workflows/ci.yml/badge.svg)](https://github.com/Datamathican/governai-enterprise-data-governance/actions/workflows/ci.yml)

AI-assisted educational prototype using six fictional banking glossary entries. Offline TF-IDF retrieval and deterministic grounded drafting provide a baseline for future LLM-based RAG. No employer data, external APIs or live deployment.

```mermaid
flowchart LR
 Q[Question] --> S[Input screening] --> R[TF-IDF retrieval] --> D[Cited draft or abstention]
 C[Fictional catalogue] --> R
 C --> T[SQL templates] --> H[Human review] --> E[SQLite validation]
```

## Run
Python 3.11 or later. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
python governai.py
```

Example: `from governai import Assistant; print(Assistant().answer('days past due'))`.

## Results
Local execution: nine tests passed. Eight hand-written retrieval questions achieved 8/8 top-1 accuracy and recall@3. One scripted injection was blocked and one unrelated query abstained. These tiny, catalogue-aware examples are smoke tests, not independent evidence of generalisation or security. See `reports/evaluation.json`.

## Scope
Six glossary definitions and policies, lexical similarity duplicate candidates, cited draft answers, allowlisted SQL rule templates, explicit reviewer approval and tamper checks. The reviewer string is not authenticated identity. SQLite only; no production access controls. No generative LLM, embedding model, LangChain, FAISS or API implemented. These are future extensions, alongside independent retrieval and groundedness evaluation.

[Architecture and limitations](docs/architecture.md) | [Interview guide](INTERVIEW_GUIDE.md)
