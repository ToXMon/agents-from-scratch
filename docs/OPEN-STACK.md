# The open stack: vendor-agnostic by default

Nothing in this repo assumes a specific vendor. Every layer has an open-source or
low-cost path; pick per layer, swap any piece later. Free tiers and prices move fast,
so treat every figure here as "check the current page" and prefer the open-source
option when it exists.

## Layer 1: the model

| path | options | cost shape |
|---|---|---|
| local | Ollama running open-weight models (Llama, Qwen, DeepSeek, Gemma) | $0 compute, your hardware |
| cheap hosted | DeepSeek API, Groq, OpenRouter free-tier models | cents to a few dollars/month |
| premium | any frontier API | only where the job.md demands it |

The open-weight models are good enough for most judge and worker roles; keep the
frontier API for the hard 5%. All of the harnesses below speak OpenAI-compatible
endpoints, so pointing them at Ollama or DeepSeek is a base-URL change, not a rewrite.

## Layer 2: the loop

From scratch is the most vendor-agnostic option by definition: an HTTP call to any
OpenAI-compatible endpoint, your own tool-calling loop, files for state. A thin open
shim like LiteLLM can normalize providers without owning you.

## Layer 3: memory

`job.md`, `good.md`, `lessons.md` and `brain/` are already your memory and cost $0.
For retrieval at scale: SQLite + sqlite-vec locally, or Postgres + pgvector on the
same cheap box. Both are open source; neither needs a vendor's memory service.

## Layer 4: the harness (open source, BYO model)

- OpenWorker (MIT) - governed harness, approvals, durable sessions, runs Ollama locally. See the framework guide.
- LangGraph (MIT) / CrewAI (MIT) / pydantic-ai - Python harnesses with no vendor lock.
- promptfoo (MIT) - vendor-agnostic eval runner: the "good work" metric for any model.

## Layer 5: scheduling and background runs

| path | options | note |
|---|---|---|
| $0 | cron on a small VPS or on your Akash lease | fires the daily job.md schedule |
| open source | Celery + Redis, Hatchet, Temporal | durable runs, self-hosted |
| free tier | Inngest | what Hendrixer's background-agents workshop teaches |

## Layer 6: deployment

Primary: Akash Network, a decentralized compute marketplace where leases run from
roughly $2/month for small services. See [DEPLOY-ON-AKASH.md](DEPLOY-ON-AKASH.md).
Fallbacks: a $5/month VPS, Render's free tier, Fly.io. A dashboard can be Streamlit or
Gradio, both open source, anywhere you deploy.
