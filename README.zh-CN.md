# NewsFactcheck Agent

[English](README.md) · **简体中文**　|　[快速开始](#快速开始) · [核查示例](#查看一次核查的过程) · [工作流图](docs/assets/graph.png)

把一段新闻粘贴到[网页界面](app/webui/index.html)，或通过 FastAPI 提交文本。系统用 LangGraph 将新闻拆成一条条可核查的主张，分别搜索支持证据和反例，再起草核查报告。你可以按主张查看检索词、候选来源的排名和最终引用，逐项核对模型的判断。

## 只够再抓取一个网页，选哪一篇？

搜索结果往往只有摘要。[抓取节点](app/agent/node_handlers/research.py)会根据主张中的数字、年份和事件线索，决定优先读取哪篇原文。下面是[单元测试](tests/test_research.py)里的两个例子，每次只能从两个候选来源中选一个。

| 待核查的说法 | 候选来源 | 测试预期 |
| --- | --- | --- |
| 这家公司 2025 年的营收为 50 亿美元。 | 一篇专题报道、2025 年年报 | 优先读**年报**。年份匹配、标题中出现“报告”一词和 PDF 格式都会影响评分。 |
| 这家公司在 2026 年宣布任命新 CEO。 | 2025 年年报、2026 年任命公告 | 优先读**任命公告**。标题和年份与事件更吻合。 |

这两项测试使用模拟页面，只验证抓取顺序。引用报告前，请打开原文核对具体说法，尤其留意日期、数字和单位。

**暂时没有 API 密钥？** 按下节步骤安装依赖后，可先[运行模拟选源测试](#测试与设计文档)，核对上述两个例子。

## 快速开始

准备 Python 3.10 或更高版本，在仓库根目录运行以下命令。默认的 `web` 模式需要一个兼容 OpenAI 接口且支持[结构化输出](app/agent/llm.py)的对话模型，以及 Tavily 搜索密钥。

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

<details>
<summary>使用 macOS、Linux 或 Conda</summary>

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
[ -f .env ] || cp .env.example .env
```

使用 Conda 时，把对应安装命令的前两行换成下面两行即可。

```bash
conda create -n factcheck-ma python=3.11 -y
conda activate factcheck-ma
```

</details>

在 `.env` 中填写 `MODEL_NAME`、`LLM_BASE_URL`、`LLM_API_KEY` 和 `TAVILY_API_KEY`。首次运行保留 `RETRIEVAL_MODE=web`，其余选项见[配置模板](.env.example)。

```bash
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

打开[本地界面](http://127.0.0.1:8000/ui)，直接点击 **提交异步任务**，试试预填的“请核查：地球围绕太阳公转”。页面会自动查询进度，完成后显示 Markdown 报告、节点日志和结构化结果。Windows 下也可运行 `.\start_ui.ps1` 或双击 `start_ui.bat` 启动服务并打开浏览器。

## 查看一次核查的过程

在另一个终端中调用 `POST /check/sync`，等待报告返回。这个请求最多核查一条主张，只做一轮，允许检索两次、抓取一次原文。是否抓取由调度节点决定。多条主张共享检索和抓取预算，模型调用次数另计。

```powershell
$body = @{
  input_text = '地球围绕太阳公转。'
  max_claims = 1
  max_rounds_per_claim = 1
  search_budget = 2
  enable_fetch = $true
  fetch_budget = 1
} | ConvertTo-Json

$result = Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8000/check/sync' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($body))
$result.final_markdown
$result.retrieval_diagnostics | Select-Object claim_id, side, query, counts
```

<details>
<summary>使用 curl 发送同一请求</summary>

```bash
curl -sS http://127.0.0.1:8000/check/sync \
  -H 'Content-Type: application/json' \
  -d '{"input_text":"地球围绕太阳公转。","max_claims":1,"max_rounds_per_claim":1,"search_budget":2,"enable_fetch":true,"fetch_budget":1}'
```

</details>

| 想核对什么 | 查看[响应](app/api.py)中的哪些字段 |
| --- | --- |
| 模型有没有漏掉原文的限定条件？ | 把 `final_report.claims[].claim` 与输入原文对照，再看 `summary` 和 `sources`。`verdict` 有 `supported`（有证据支持）、`refuted`（有证据反驳）和 `inconclusive`（证据不足）三种取值。`confidence` 是模型自评。 |
| 有没有主动寻找反例？ | 用 `claim_id` 找到 `retrieval_diagnostics` 里的对应记录，对比 `pro` 与 `con` 的检索词 `query`、结果数 `counts` 和排名靠前的 `top_results`。搜索方向只代表检索意图，具体内容仍要读原文。 |
| 为什么主张列表为空？ | 查看 `logs` 和 `final_markdown`。如果结构化报告生成失败，[报告节点](app/agent/node_handlers/reporting.py)可能改为返回纯文本。 |

如需异步执行，把同一份 JSON 发到 `POST /check`，按返回的 `status_url` 轮询 `GET /runs/{run_id}`，直到状态变为 `completed` 或 `failed`。多次请求可复用 `session_id`，用 `GET /sessions/{session_id}/latest` 读取最近一次结果。[交互式 API 文档](http://127.0.0.1:8000/docs)列出了全部路由，[服务首页](http://127.0.0.1:8000/)可查看当前模型配置。

## 工作流如何执行

1. [规划节点](app/agent/node_handlers/planning.py)为主张编号，生成检索词、域名偏好和语料过滤条件。调度节点决定是继续搜索、切换到下一条主张，还是撰写报告。
2. [检索模块](app/tools/retrieval.py)合并候选来源并去重，根据相关性、来源信息和日期等线索打分。`RERANK_MODE` 可设为 `diversity`（增加来源多样性）或 `llm`（用模型重排）。开启 `RETRIEVAL_DIAGNOSTICS_ENABLED=1` 后，每次查询最多展示前三条结果的评分明细。
3. [抓取模块](app/tools/fetch.py)能从 HTML、纯文本和 PDF 中提取正文。[判断节点](app/agent/node_handlers/judgement.py)对照两组证据给出判断，再交回调度节点。[报告结构](app/agent/models.py)将每条主张的结论和来源放在一起。

<details>
<summary>展开查看 LangGraph 节点和分支</summary>

![调度节点依次安排规划、检索、可选的原文抓取和判断，最后生成报告。](docs/assets/graph.png)

查看[工作流定义](app/agent/graph.py)，或通过 [GET /graph/mermaid](http://127.0.0.1:8000/graph/mermaid) 获取当前服务的流程图源码。

</details>

## 接入本地语料

| `RETRIEVAL_MODE` | 检索范围 | 所需配置 |
| --- | --- | --- |
| `web`（默认） | 通过 Tavily 搜索网页 | 搜索密钥 |
| `rag` | 仅检索本地 Qdrant 集合 | 嵌入模型和已建索引的语料 |
| `hybrid` | 合并本地和网页结果 | 两套配置都需要。本地检索报错时，系统会记录 `rag_error` 并继续搜索网页。 |

填写嵌入服务的 `EMBEDDING_MODEL`、`EMBEDDING_BASE_URL` 和 `EMBEDDING_API_KEY`，将 UTF-8 编码的 `.md` 或 `.txt` 文件放入 `RAG_DOCS_DIR`（默认 `data/rag_corpus/`）。在仓库根目录运行以下命令建立索引。

```bash
python -m scripts.build_rag_index
```

Windows 用户也可以运行 `.\bootstrap_open_rag.ps1`，下载[维基百科和世界银行的示例语料](docs/open-corpus-bootstrap.md)并重建索引。**该脚本和手动建索引时的 `--recreate` 参数都会替换当前配置的集合。** 建好索引后，把 `RETRIEVAL_MODE` 设为 `rag` 或 `hybrid`，重启服务。结果中的 `rag://` 标识本地索引中的文档片段。

[后台任务](app/services/factcheck_tasks.py)在服务进程内执行，适合本地单实例部署。[会话存储模块](app/storage/sessions.py)会把请求和结果写入 `data/sessions/`。请勿提交 `.env`、会话记录、`data/cache/`、本地语料和 `data/rag_index/`。即使只检索本地语料，对话模型和嵌入服务仍可能收到相关文本。

## 测试与设计文档

安装依赖后，用第一条命令就能复现开头的选源示例，无需 API 密钥。第二条命令运行全部单元测试。

```bash
python -m unittest discover -s tests -p "test_research.py" -v
python -m unittest discover -s tests -v
```

- [检索测试](tests/test_retrieval.py) · [任务恢复测试](tests/test_factcheck_tasks.py) · [API 测试](tests/test_routes.py)
- [架构详解](docs/ai-agent-interview-project-deep-dive.md) · [迭代记录](docs/iteration-summary-2026-03-29.md) · [RAG 实现概览](docs/rag-complete-summary.md)
- RAG 分阶段记录 [1](docs/rag-phase-1-summary.md) · [2](docs/rag-phase-2-summary.md) · [3](docs/rag-phase-3-summary.md) · [4](docs/rag-phase-4-summary.md) · [5](docs/rag-phase-5-summary.md) · [6](docs/rag-phase-6-summary.md)
