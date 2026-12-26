# NewsFactcheck Agent

**English** · [简体中文](README.zh-CN.md)　|　[Quick start](#quick-start) · [API example](#inspect-a-run) · [Workflow graph](docs/assets/graph.png)

Paste a news excerpt into the [web UI](app/webui/index.html) or send it to FastAPI. A LangGraph workflow extracts checkable claims, plans separate searches for supporting and conflicting evidence, and drafts a report. For each claim, you can compare the cited sources with the queries and rankings that led to them.

## Which source gets the last page fetch?

The [research node](app/agent/node_handlers/research.py) uses the wording of the claim to decide which pages to read beyond their search snippets. Two [unit tests](tests/test_research.py) give it one fetch and two candidates each.

| Example claim | Candidates | Expected choice |
| --- | --- | --- |
| The company reported revenue of $5 billion in 2025. | A feature story and the 2025 annual report | **Annual report**. The matching year, word “report” and PDF format all contribute to the score. |
| The company announced a new CEO in 2026. | The 2025 annual report and a 2026 appointment announcement | **Announcement**. The title and date match the event. |

These tests use mock pages. They check source selection only. Open the original sources before relying on a verdict, especially when the claim depends on a date, figure or unit.

**No API keys yet?** Install the dependencies in the next section, then [run the two selection examples](#tests-and-design-notes) using the mocked tests.

## Quick start

Use Python 3.10+ and run the commands from the repository root. The default `web` mode needs an OpenAI-compatible chat model that supports [structured output](app/agent/llm.py) and a Tavily API key.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

<details>
<summary>macOS, Linux or Conda</summary>

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
[ -f .env ] || cp .env.example .env
```

For Conda, replace the first two lines of either setup with the following.

```bash
conda create -n factcheck-ma python=3.11 -y
conda activate factcheck-ma
```

</details>

Set `MODEL_NAME`, `LLM_BASE_URL`, `LLM_API_KEY` and `TAVILY_API_KEY` in `.env`. Keep `RETRIEVAL_MODE=web` for the first run. See [the configuration template](.env.example) for the remaining options.

```bash
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open [the local UI](http://127.0.0.1:8000/ui) and click **提交异步任务** to try the prefilled claim “Earth orbits the Sun.” The Chinese-language UI polls the run and displays Markdown, node logs and JSON. Windows users can also launch the server and browser with `.\start_ui.ps1` or `start_ui.bat`.

## Inspect a run

In a second terminal, submit the same example via `POST /check/sync`. This allows one claim, one round, two searches and at most one full-page fetch. The supervisor can skip the fetch. Search and fetch limits apply across the run and do not cap model calls.

```bash
curl -sS http://127.0.0.1:8000/check/sync \
  -H 'Content-Type: application/json' \
  -d '{"input_text":"Earth orbits the Sun.","max_claims":1,"max_rounds_per_claim":1,"search_budget":2,"enable_fetch":true,"fetch_budget":1}'
```

<details>
<summary>PowerShell request and inspection commands</summary>

```powershell
$body = @{
  input_text = 'Earth orbits the Sun.'
  max_claims = 1
  max_rounds_per_claim = 1
  search_budget = 2
  enable_fetch = $true
  fetch_budget = 1
} | ConvertTo-Json

$result = Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8000/check/sync' -ContentType 'application/json' -Body $body
$result.final_markdown
$result.retrieval_diagnostics | Select-Object claim_id, side, query, counts
```

</details>

| What to check | Where to look in the [response](app/api.py) |
| --- | --- |
| Did the model preserve the original claim? | Read `final_report.claims[].claim` alongside its `summary` and `sources`. The possible verdicts are `supported`, `refuted` and `inconclusive`. Treat `confidence` as a model estimate. |
| Did it look for counterevidence? | Match `claim_id` in `retrieval_diagnostics`. Compare the `pro` and `con` queries, `counts` and `top_results`. The side describes the search intent. A result can contradict that intent. |
| Why is the claim list empty? | Check `logs` and `final_markdown`. If structured report generation fails, the [report writer](app/agent/node_handlers/reporting.py) can fall back to plain text. |

For background jobs, send the same JSON to `POST /check`. Poll the returned `status_url` (`GET /runs/{run_id}`) until `completed` or `failed`. Reuse `session_id` to group requests and read the latest with `GET /sessions/{session_id}/latest`. The [API explorer](http://127.0.0.1:8000/docs) lists the routes, and [the service root](http://127.0.0.1:8000/) shows the active model configuration.

## From claims to a report

1. [Planning](app/agent/node_handlers/planning.py) assigns claim IDs and prepares queries, domain preferences and corpus filters. The supervisor decides when to search again, advance to the next claim or write the report.
2. [Retrieval](app/tools/retrieval.py) merges and deduplicates candidates, then scores them using relevance, source metadata and cues such as dates. `RERANK_MODE` adds optional `diversity` or `llm` reranking. `RETRIEVAL_DIAGNOSTICS_ENABLED=1` exposes scores for up to three top results per query.
3. [Page fetching](app/tools/fetch.py) can extract text from HTML, plain text and PDFs. The [judge](app/agent/node_handlers/judgement.py) evaluates both evidence lists and returns control to the supervisor. The [report schema](app/agent/models.py) keeps each verdict with its sources.

<details>
<summary>View the LangGraph nodes and conditional routes</summary>

![The supervisor routes each claim through planning, search, optional page fetching and judgement before writing the report.](docs/assets/graph.png)

See the [graph definition](app/agent/graph.py) or request the running graph at [GET /graph/mermaid](http://127.0.0.1:8000/graph/mermaid).

</details>

## Add a local corpus

| `RETRIEVAL_MODE` | Evidence sources | Setup |
| --- | --- | --- |
| `web` (default) | Tavily | Search key |
| `rag` | Local Qdrant collection only | Embedding model and indexed documents |
| `hybrid` | Qdrant and Tavily | Both setups. A local retrieval error is recorded as `rag_error` and web search continues. |

Set `EMBEDDING_MODEL`, `EMBEDDING_BASE_URL` and `EMBEDDING_API_KEY` for your embedding provider. Put UTF-8 `.md` or `.txt` files in `RAG_DOCS_DIR` (default `data/rag_corpus/`), then build the index from the repository root.

```bash
python -m scripts.build_rag_index
```

To try public data on Windows, `.\bootstrap_open_rag.ps1` downloads the [Wikipedia and World Bank starter corpus](docs/open-corpus-bootstrap.md) and rebuilds the index. **The bootstrap and the manual `--recreate` flag replace the configured collection.** Set `RETRIEVAL_MODE` to `rag` or `hybrid` and restart the server. A `rag://` reference identifies a document chunk in the local index.

The [background worker](app/services/factcheck_tasks.py) runs in-process and suits a local, single-instance deployment. The [session store](app/storage/sessions.py) saves requests and results under `data/sessions/`. Keep `.env`, session files, `data/cache/`, the corpus and `data/rag_index/` private. Even with local retrieval, text may go to the configured chat and embedding providers.

## Tests and design notes

After installing the dependencies, you can run the source selection examples without API keys. The second command runs the full suite.

```bash
python -m unittest discover -s tests -p "test_research.py" -v
python -m unittest discover -s tests -v
```

- [Retrieval tests](tests/test_retrieval.py) · [Task recovery tests](tests/test_factcheck_tasks.py) · [API tests](tests/test_routes.py)
- [Architecture deep dive](docs/ai-agent-interview-project-deep-dive.md) · [Iteration notes](docs/iteration-summary-2026-03-29.md) · [RAG overview](docs/rag-complete-summary.md)
- RAG implementation phases [1](docs/rag-phase-1-summary.md) · [2](docs/rag-phase-2-summary.md) · [3](docs/rag-phase-3-summary.md) · [4](docs/rag-phase-4-summary.md) · [5](docs/rag-phase-5-summary.md) · [6](docs/rag-phase-6-summary.md)
