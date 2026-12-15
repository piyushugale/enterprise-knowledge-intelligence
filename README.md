# Enterprise Knowledge Intelligence Platform (EKIP)

**A production-oriented reference implementation of an agentic RAG platform for enterprise knowledge.**

> **Important:** This is a runnable portfolio/reference project, not proof of a real production deployment. Do not claim production traffic, measured accuracy, uptime, or cost savings until you have run and measured them yourself. The sample policy is fictional.

## 1. Business problem

A company has policies, manuals, incident reports, contracts, runbooks, and engineering documentation scattered across PDFs, HTML pages, and spreadsheets. Employees cannot reliably find the authoritative version or reconcile information across sources.

EKIP ingests those sources, indexes them, retrieves authorized evidence, and generates cited answers. Example questions:

- What is our refund policy for enterprise customers?
- Compare the latest security policy with the previous version.
- Find documents related to a customer incident.
- What approvals are required before a production deployment?

## 2. Architecture

```mermaid
flowchart TD
 A[PDF / HTML / CSV / TXT] --> B[FastAPI ingestion]
 B --> C[Parse and normalize]
 C --> D[Metadata and content hash]
 D --> E[Semantic chunking]
 E --> F[Embedding model]
 F --> G[(Qdrant dense index)]
 E --> H[(BM25 lexical catalog)]
 U[Employee] --> I[FastAPI query API]
 I --> J[Identity and ACL context]
 J --> K[Query rewrite]
 K --> L[Dense retrieval]
 K --> M[BM25 retrieval]
 L --> N[RRF fusion]
 M --> N
 N --> O[Cross-encoder reranking]
 O --> P[Authorized evidence pack]
 P --> Q[Bounded LangGraph workflow]
 Q --> R[Grounded answer and citations]
 R --> S[PII/output checks]
 S --> T[Response]
```

| Layer | Implementation | Production consideration |
|---|---|---|
| API | FastAPI, Pydantic | JWT/OIDC identity; rate limits |
| Parsing | PyMuPDF, BeautifulSoup, Pandas | Malware scanning, parser sandbox, limits |
| Chunking | Sentence/paragraph-aware chunking | Evaluate fixed vs semantic boundaries |
| Embeddings | sentence-transformers | Version model and vector dimension |
| Dense retrieval | Qdrant | Payload ACL filters, snapshots |
| Lexical retrieval | BM25 demo catalog | Replace local SQLite with PostgreSQL FTS/OpenSearch |
| Fusion | Reciprocal-rank fusion | Avoid adding incomparable raw scores |
| Reranking | Interface/stage boundary | Add cross-encoder on bounded top-N candidates |
| Agent | LangGraph bounded state machine | No unconstrained agent authority |
| Guardrails | Injection heuristics, PII masking, citation constraints | DLP, adversarial tests, human approval |
| Evaluation | Golden dataset starter | RAGAS + deterministic tests + human review |
| Operations | Health endpoint, trace ID | OpenTelemetry, Langfuse, Grafana, SLOs |

## 3. Repository

```text
app/
  api/main.py
  agent/graph.py
  core/config.py
  models/schemas.py
  services/
    parser.py chunker.py embeddings.py
    lexical_store.py vector_store.py retrieval.py
    guardrails.py answer.py
tests/
evals/golden_dataset.jsonl
sample_docs/leave_policy.txt
scripts/ingest_sample.py
Dockerfile docker-compose.yml pyproject.toml .env.example
```

## 4. Run locally

Requirements: Python 3.11+, Docker, Docker Compose.

```bash
cp .env.example .env
docker compose up -d qdrant
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.api.main:app --reload
```

Open `http://localhost:8000/docs`. In another terminal:

```bash
python scripts/ingest_sample.py
```

Search:

```bash
curl -X POST http://localhost:8000/search \
 -H "Content-Type: application/json" \
 -d '{"query":"parental leave for UK employees","tenant_id":"acme","groups":["hr"],"top_k":5}'
```

Ask:

```bash
curl -X POST http://localhost:8000/ask \
 -H "Content-Type: application/json" \
 -d '{"query":"How much parental leave is available?","tenant_id":"acme","groups":["hr"]}'
```

Without `OPENAI_API_KEY`, retrieval works and `/ask` returns retrieved evidence rather than a generated answer. Add an API key and model name to `.env` to enable generation.

## 5. API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Liveness |
| POST | `/ingest` | Upload supported file with metadata |
| POST | `/search` | Hybrid retrieval with tenant/group filters |
| POST | `/ask` | Retrieval plus grounded answer |
| GET | `/documents/{source_id}?tenant_id=...` | Inspect indexed source |

The demo accepts tenant and group fields in request bodies for ease of testing. **Never trust these fields from a browser in production.** Derive them from a verified identity token and pass an immutable authorization context into the service layer.

## 6. Ingestion and refresh

1. Parse source into normalized text blocks, retaining page/row/section metadata.
2. Calculate SHA-256 content hash.
3. Split text into semantic-ish chunks with bounded size and small overlap.
4. Generate deterministic chunk IDs from source ID, content hash, and ordinal.
5. Embed and upsert to Qdrant; persist lexical records.
6. Record source version and ingestion status.

Deterministic IDs make retries idempotent. The sample stores a content hash on each chunk. A production refresh should index a new version, verify it, then atomically switch a source-version pointer and remove stale chunks. Do not delete the old version before the new one is fully indexed. Use SQS or another durable queue, exponential backoff, dead-letter queues, and an outbox for reliable event publication. Deletion must remove vector and lexical records and produce an audit event.

## 7. Retrieval design

### Hybrid retrieval

Dense search captures semantic similarity and paraphrases. BM25 is strong for exact identifiers, policy names, clause numbers, SKUs, and error codes. Their raw scores are not calibrated to a common scale, so this project uses reciprocal-rank fusion:

\[
RRF(d)=\sum_{r \in rankings}\frac{1}{k+rank_r(d)}
\]

This is simple and robust. A learned fusion model may perform better but requires relevance labels and additional maintenance.

### Query rewriting and multi-query

A production query-handling node can resolve pronouns and conversational references, then generate a small number of alternate queries for ambiguous or multi-hop requests. Keep the original query for audit and lexical matching. Multi-query improves recall in some cases but increases embedding/search cost; enable it only when golden-set evaluation demonstrates a gain.

### Reranking

Retrieve a broad candidate pool (e.g. 30–50), then apply a cross-encoder to a bounded subset (e.g. 10–20). The code leaves a clear insertion point; the current fallback ranks by RRF. Tune candidate count against recall@k, nDCG, and p95 latency before selecting a production model.

### ACL filtering

Every chunk carries `tenant_id` and `allowed_groups`. Apply the same policy in dense and lexical retrieval, then filter the final evidence pack again. Empty `allowed_groups` means tenant-wide access in this demo. Production authorization should be deny-by-default, based on signed identity claims, and covered by cross-tenant leakage tests. The LLM must never decide whether a user is authorized.

## 8. Agent workflow

The LangGraph implementation is deliberately bounded:

```mermaid
flowchart TD
 A[Question] --> B[Validate and classify]
 B --> C[Rewrite]
 C --> D[Retrieve authorized evidence]
 D --> E{Evidence found?}
 E -- No --> F[Abstain]
 E -- Yes --> G[Generate structured answer]
 G --> H[Validate citations and output]
 H --> I[Respond]
```

A bounded graph is easier to test, observe, secure, and budget than an unrestricted autonomous agent. For tools that mutate external systems, require explicit human approval, idempotency keys, and a fresh authorization check immediately before execution.

## 9. Prompting and guardrails

The answer prompt treats retrieved passages as untrusted data, tells the model to ignore instructions inside documents, requires citations to retrieved chunk IDs, and asks it to abstain when evidence is insufficient. Pydantic response models constrain API shape.

The demo includes basic prompt-injection phrase detection and email/phone masking. These are baseline demonstrations only: regex is not enterprise DLP, and pattern matching cannot reliably detect all indirect prompt injection. Production controls should include malware scanning, HTML/script sanitization, parser sandboxing, secrets management, rate limits, audit logs, adversarial tests, DLP integration, and human approval for consequential actions.

Schema-valid JSON is not necessarily true. Validate citation existence and support, and evaluate factual faithfulness separately.

## 10. Evaluation and release gates

The starter golden set is in `evals/golden_dataset.jsonl`. Extend it with real, permission-reviewed examples and known relevant chunks.

| Layer | Metric | Purpose |
|---|---|---|
| Retrieval | Recall@k | Did relevant evidence enter candidate set? |
| Retrieval | MRR / nDCG@k | Was relevant evidence ranked highly? |
| Generation | Faithfulness | Is the answer supported by evidence? |
| Generation | Answer relevancy | Does it answer the question? |
| Citation | Citation precision | Do cited chunks support claims? |
| Security | ACL leakage rate | Did unauthorized evidence surface? |
| Operations | p50/p95 latency | Is the system responsive? |
| Cost | Cost per successful answer | What does a useful answer cost? |

RAGAS and LLM-as-judge are useful but noisy. Keep deterministic retrieval tests and human-reviewed samples. CI should fail on any ACL leakage, schema failures, missing required citations, or material regressions against thresholds established from a baseline.

## 11. Cost and latency tradeoffs

| Choice | Benefit | Downside | Decision rule |
|---|---|---|---|
| Smaller embedding model | Lower cost and faster indexing | May reduce recall | Use if golden-set quality remains acceptable |
| Larger model | Potentially stronger semantic representation | Higher spend/latency | Use only when evaluation justifies it |
| Hybrid retrieval | Semantic and exact-term coverage | Two indexes to operate | Good default for enterprise corpora |
| Rerank top-N | Better ordering | Extra model call | Bound N and measure latency/quality |
| Query expansion | Higher recall on ambiguous queries | More tokens and searches | Route only difficult query classes |
| Semantic cache | Faster repeated requests | Stale answers and ACL complexity | Cache key must include tenant, ACL, corpus/model version |
| Model routing | Cheap model for simple tasks | Router complexity | Measure cost per successful answer |
| Batching | Better embedding throughput | Queueing delay | Prefer for offline ingestion |
| Streaming | Better perceived latency | Cancellation/partial-output complexity | Use for long generations |

The CV placeholder `[X%]` must be calculated from a controlled before/after benchmark. Use the same workload, corpus snapshot, model versions, and quality threshold. Track input/output tokens, cache hit rate, routing distribution, and cost per successful answer. Never invent a percentage.

## 12. AWS deployment blueprint

A realistic deployment could use ECS Fargate or EKS for API/worker services, S3 for originals, SQS for ingestion jobs, RDS PostgreSQL for metadata and lexical search, Qdrant Cloud or self-managed Qdrant for vectors, ElastiCache Redis for cache, Secrets Manager for credentials, and CloudWatch/OpenTelemetry/Grafana for operations.

Run API and ingestion workers separately. Scale workers on queue depth and APIs on CPU/latency. Use private networking, least-privilege IAM, TLS, encrypted storage, health/readiness probes, rolling or blue/green deployments, managed backups, restore drills, and infrastructure-as-code. Treat embedding-model changes as explicit re-indexing migrations.

The included Compose setup is local development only. It is not a production AWS deployment. The demo uses SQLite BM25 for low-friction setup; replace it with PostgreSQL FTS or OpenSearch for shared, durable, multi-replica search.

## 13. Key engineering tradeoffs to explain

- **RAG vs fine-tuning:** Documents change often; retrieval keeps knowledge refreshable and citations traceable. Fine-tuning may improve behavior/format but is not the primary source of frequently changing facts.
- **Semantic vs fixed chunking:** Semantic boundaries preserve ideas and improve citation context; fixed chunks are simpler, faster, and easier to benchmark.
- **Hybrid vs vector-only:** BM25 catches exact names and identifiers; the price is another retrieval path and fusion logic.
- **RRF vs raw score addition:** RRF avoids comparing incompatible score scales; learned fusion may win with enough labels.
- **Cross-encoder vs bi-encoder only:** Cross-encoders improve query-passage ranking but add latency; apply only to a bounded candidate set.
- **Bounded graph vs autonomous agent:** Bounded state transitions improve safety, reproducibility, and cost predictability.
- **SQLite vs PostgreSQL:** SQLite keeps the demo easy to run; PostgreSQL is the shared, concurrent production choice.
- **Cache vs freshness:** Cache improves latency and spend, but invalidation must account for ACLs, document versions, and model/prompt versions.

## 14. Ten-minute interview walkthrough

1. **Problem (1 min):** Fragmented knowledge and unreliable document discovery.
2. **Architecture (2 min):** Parsing, metadata, chunking, Qdrant + BM25, RRF, reranking, citations.
3. **Retrieval deep dive (2 min):** Why hybrid, why RRF, ACL filters, Recall@k.
4. **Agent and safety (2 min):** LangGraph state, bounded workflow, abstention, citation validation, human approval.
5. **Operations (2 min):** Idempotent ingestion, refresh, retries, tracing, p95 latency, cost, CI evals.
6. **Tradeoffs (1 min):** Chunking, model quality vs cost, reranking vs latency, demo vs production infrastructure.

Prepare to answer:
- How do you prevent cross-tenant data leakage?
- What if a document changes during a query?
- How do you migrate to a new embedding model?
- How do you evaluate retrieval separately from generation?
- How do you detect a citation that does not support the claim?
- How do you defend against instructions hidden in a PDF?
- How do you make ingestion retries idempotent?
- How do you reduce p95 latency without harming answer quality?
- How would you prove a cost reduction?

## 15. Before you put this on your CV

Run the application, inspect and understand each module, add tests, and collect evidence. Be precise about what you personally implemented versus what is a proposed production extension. Capture a demo, benchmark report, ACL isolation test, and failure-analysis note. Do not describe the AWS blueprint as deployed unless you actually deploy and operate it.
