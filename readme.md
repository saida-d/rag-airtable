# RAG Q&A Flow with Airtable

This repository contains a **Prompt Flow template** and helper files to implement a RAG-based Q&A workflow in **Azure AI Foundry (Prompt Flow)**. The flow:

1. Accepts a user query
2. Normalizes the query (Python node)
3. Retrieves top-k relevant docs from a vector index (Azure Cognitive Search / Vector store)
4. Calls an LLM (Azure OpenAI / Foundry deployment) to generate an answer
5. Stores the Q&A pair (question, answer, timestamp) in **Airtable** via a Python node

> This README shows how to wire everything up, what files are included, and provides sample Python snippets you can paste into Prompt Flow python nodes or run locally.

---

## Repository contents (what to create in your GitHub repo)

- `promptflow_template.yaml` — Prompt Flow YAML (the flow you pasted). Import this into Prompt Flow.
- `format_user_query.py` — Python node to normalize user input (trim + capitalize or advanced cleaning).
- `llm.jinja2` — Prompt template used by the LLM node.
- `save_qa.py` — Python node to save the Q&A into Airtable via REST API.
- `requirements.txt` — Python dependencies for Prompt Flow Python nodes.
- `README.md` — this file.

---

## Quick architecture

- **Input**: `user_query` (string)
- **Format node**: cleanup / canonicalize the query
- **Retriever**: call into your vector DB / Cognitive Search index configured in Foundry
- **LLM**: run a prompt using retrieved docs + question
- **Save**: call Python function to POST Q&A to Airtable
- **Outputs**: `response` (LLM output), `formatter_response`, `airtable_response`

---

## Prerequisites

- Azure subscription with **Azure AI Foundry / Azure OpenAI** access.
- Azure Cognitive Search index configured for vector search (or a FAISS-backed index accessible via the environment). In your YAML you used an ACS engine.
- An **Azure OpenAI** (or managed AOAI) deployment `gpt-4.1` or equivalent.
- Airtable base and API key.
- Python 3.9+ for local tests.

---

## How to import the flow into Azure AI Foundry (Prompt Flow)

1. Open **Azure AI Studio / Foundry** and go to your project.
2. Go to **Prompt Flow** → **Import flow** and upload `promptflow_template.yaml` (rename as needed).
3. Ensure your project has the following connections configured (under Project Settings → Connections):
   - **Embedding provider** (Azure OpenAI embedding deployment) — used by the `query_index` node.
   - **Azure Cognitive Search** connection (search index for retrieval).
   - **AzureOpenAI / AOAI** connection for the LLM node.
4. For Python nodes (`format_user_query`, `save_qa`), upload the corresponding `.py` files as node source code or paste code into the UI.
5. Install / declare `requirements.txt` content in the flow environment if Prompt Flow supports it (see notes below).

---

## `format_user_query.py` (sample)

```python
# format_user_query.py

def run(user_query: str) -> str:
    """
    Prompt Flow Python node entrypoint signature expects a function such as run(...).
    This function should return the formatted query string.
    """
    if user_query is None:
        return ""
    cleaned = user_query.strip()
    # Example: capitalize first character, keep rest as-is
    if cleaned == "":
        return ""
    return cleaned[0].upper() + cleaned[1:]
```

> Adjust the function name / signature if your Prompt Flow environment requires a different entrypoint (some use `main` or different wrappers). In the YAML above the `format_user_query` node expects the code path.

---

## `llm.jinja2` (prompt template example)

```jinja
You are a helpful support agent.

Use the retrieved documents to answer the question. If you cannot find an appropriate answer, respond with the single token: ESCALATE

Question:
{{ question }}

Retrieved documents (top-k):
{{ indexed_query }}

Answer:
```

The LLM node should be configured to return plain text as `response_format.type = text` in your YAML.

---

## `save_qa.py` (Airtable integration)

> This snippet can run as a Python node in Prompt Flow or as an Azure Function. **Do not** hardcode API keys in code for production — use secrets / Key Vault or project connections.

```python
# save_qa.py
import os
import requests
from datetime import datetime

AIRTABLE_API_KEY = os.environ.get("AIRTABLE_API_KEY")  # set in environment
AIRTABLE_BASE_ID = os.environ.get("AIRTABLE_BASE_ID")
AIRTABLE_TABLE_NAME = os.environ.get("AIRTABLE_TABLE_NAME", "Q&A")

ENDPOINT = f"https://api.airtable.com/v0/{AIRTABLE_BASE_ID}/{AIRTABLE_TABLE_NAME}"


def run(answer: str, question: str) -> dict:
    """Prompt Flow Python node entrypoint that saves question+answer to Airtable and returns API response."""
    if not AIRTABLE_API_KEY or not AIRTABLE_BASE_ID:
        return {"error": "Missing Airtable configuration"}

    headers = {
        "Authorization": f"Bearer {AIRTABLE_API_KEY}",
        "Content-Type": "application/json"
    }
    payload = {
        "fields": {
            "Question": question,
            "Answer": answer,
            "Timestamp": datetime.utcnow().isoformat()
        }
    }

    resp = requests.post(ENDPOINT, json=payload, headers=headers)

    try:
        return {"status_code": resp.status_code, "body": resp.json()}
    except Exception:
        return {"status_code": resp.status_code, "text": resp.text}
```

**Notes:**
- In Prompt Flow, set the environment variables (Airtable API key and base id) in the node environment or use a secure connection/KeyVault.
- For larger volumes use batch insert API (Airtable supports multiple records per POST).

---

## `requirements.txt` (minimal)

```
requests>=2.28
azure-identity>=1.12
azure-ai-openai>=1.0.0
# other libs used by your retriever/connector
```

Add library names required by your vector retrieval package or search SDK (e.g., `azure-search-documents` if you use the SDK directly).

---

## Testing locally

You can test the Python parts locally:

1. Create a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Test format script
```bash
python -c "from format_user_query import run; print(run('  how to reset password?   '))"
```

3. Test save_qa (requires Airtable env vars set)
```bash
export AIRTABLE_API_KEY='key...' \
       AIRTABLE_BASE_ID='app...' \
       AIRTABLE_TABLE_NAME='Q&A'
python -c "from save_qa import run; print(run('answer text','question?'))"
```

---

## Security & Secrets

- Store `AIRTABLE_API_KEY`, Azure credentials, and other secrets in **Azure Key Vault** or Prompt Flow secret manager / project connections — do NOT commit secrets to Git.
- Use `DefaultAzureCredential` for Azure resources in production.

---

## Observability and Evaluation

- Use **Evaluation Flows** in Prompt Flow to run golden datasets and measure correctness. Log: escalation rate (ESCALATE), answer quality, latency, and cost.
- Persist metrics to Application Insights or a monitoring system for dashboards.

---

## Deployment patterns

- **Lightweight**: Keep the whole flow in Prompt Flow and use the built-in deployment endpoint.
- **Hybrid**: Deploy Python components as Azure Functions (for heavy processing or external integrations) and call them from Prompt Flow.

---

## FAQ

**Q: Should I send embeddings to the LLM?**
A: No. Send retrieved text chunks + user query. Embeddings are used for retrieval only.

**Q: How to handle hallucinations?**
A: Use retrieved documents to ground answers, add an instruction to LLM to cite sources, use evaluation flows and human-in-the-loop for uncertain answers.

---

## Next steps / Roadmap

- Add conversational memory for multi-turn support (Chat Flow).
- Add fallback rules + SLA tracking for escalations.
- Add RBAC and fine-grained record filtering if storing PII in Airtable.

---

If you want, I can also:
- Generate the exact `format_user_query.py`, `save_qa.py`, `llm.jinja2`, and `requirements.txt` files in the canvas for you to download.
- Provide an ARM template or bicep script to provision Cognitive Search + AOAI + Foundry connections.

