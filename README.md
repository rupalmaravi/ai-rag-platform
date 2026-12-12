# ai-rag-platform

A question-answering assistant for wealth management documents. You ask a question, it finds the relevant passages in a pile of PDFs and tables, and answers with citations. I'm building it in public over 2027 to learn how to ship an AI system that holds up outside a demo.

**Status:** just started. Nothing is deployed yet, and the quickstart doesn't exist until v0.1. Progress is tracked in the [roadmap](#roadmap) below.

## Why I'm building this

 I've spent years building pipelines , doing anlytics , building warehouses , marts , lakehouses and delta lake, now  I want hands-on experience with the AI side: retrieval, evals, agents, and the unglamorous work of making them reliable. The goal is a project where I can show real numbers (quality, cost, latency) instead of just saying it works.

## A note on data

Everything here uses public documents (SEC filings, fund prospectuses, fact sheets, investor education pages) and synthetic client data I generate myself. No employer or real client data goes anywhere near this repo.

The assistant gives information, not personal investment advice.

## What I'm aiming for

- Ingest PDFs, documents and SQL tables with an Airflow pipeline
- Answer with citations, using hybrid search and reranking
- Measure answer quality with a golden question set, and fail CI if scores drop
- Deploy on AWS with least-privilege access, tracing and cost tracking
- Add an agent that asks a human before doing anything sensitive

## Stack

| Area | Choice |
|---|---|
| Models | Amazon Bedrock (Claude, Titan embeddings) |
| Vector store | pgvector on PostgreSQL |
| Orchestration | Airflow |
| API | FastAPI, Docker, ECS Fargate |
| Storage | S3 |
| Observability | CloudWatch, Langfuse |
| Infra and CI | Terraform or CDK, GitHub Actions |
| Agents | LangGraph, MCP |

This will probably shift as I learn what works. Decisions and the reasons behind them go in `docs/adr/`.

## Repo layout

```
ai-rag-platform/
├── src/
│   ├── api/          # FastAPI app
│   ├── retrieval/    # Embeddings, vector search, reranking, citations
│   ├── ingestion/    # Parsing, chunking, embedding, loading
│   └── guardrails/   # PII redaction, output checks, injection defenses
├── dags/             # Airflow DAGs (kept thin, logic lives in src/ingestion)
├── evals/            # Question sets and the eval runner
├── infra/            # AWS infrastructure code
├── tests/            # Unit and integration tests
├── docs/             # Design doc and decision records
└── .github/workflows # CI
```

## Quickstart

Coming with v0.1.

## Roadmap

| Phase | What | Tag | Done |
|---|---|---|---|
| 1 | Baseline: call Bedrock, embed documents, store in pgvector, answer one question end to end | v0.1 | [ ] |
| 2 | Airflow ingestion with incremental refresh and quality checks | v0.2 | [ ] |
| 3 | Better retrieval: hybrid search, reranking, citations | v0.3 | [ ] |
| 4 | Evals: golden set, automated scoring, CI gate | v0.4 | [ ] |
| 5 | Deploy to AWS | v0.5 | [ ] |
| 6 | Hardening: tracing, cost dashboards, guardrails, audit log | v1.0 | [ ] |
| 7 | Agent layer with human approval | v1.1 | [ ] |

## Docs

- `docs/design.md`: architecture and tradeoffs (not written yet)
- `docs/adr/`: decision records (empty for now)

## License

MIT. See [LICENSE](LICENSE).