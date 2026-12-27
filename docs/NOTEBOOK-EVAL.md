# Notebook evaluation: what the AI FDE and AI Orchestrator notebooks add to this repo

Evaluated Dec 26, 2026. Sources: Tolu's NotebookLM notebooks
["AI FDE & Agentic AI Architect — Ed Donner Course & Capstone"](https://notebook.google.com/notebook/61ca5162-638b-433e-90c0-e11daaa7707a) (16 sources)
and ["AI Orchestrator — Final Complete Library"](https://notebook.google.com/notebook/4adabbb1-b6a4-488a-b2de-e5e4c1b3f72b) (26 sources),
read against this repo's goal: Greg Isenberg's interview-judge method as the backbone, a vendor-agnostic
open-source/low-cost stack, and cheap deploy (Akash or better).

Judged against the three jobs a from-scratch agent builder actually faces here:
**briefing/scoping**, **tool identification/selection/curation**, and **orchestration**.

## Verdict

| Area | Already in this repo | Net-new from the notebooks | Keep / fold in |
|---|---|---|---|
| Backbone | Greg's 9 steps: interview, agent writes its own job.md, judge scores 1-5, lessons.md, one shared brain folder | The notebooks give the interview and job.md real professional depth: what a brief must contain, what "good looks like", when an agent shouldn't exist at all | Fold in (upgrade job.md + judge) |
| Tool selection | Open-stack doc lists cheap options per layer | The notebooks supply the *decision rules*: build-vs-use test, model eval method, skill-vetting checks, when NOT to use MCP | Fold in (new TOOL-CURATION doc) |
| Orchestration | Method doc's judge loop | Typed judge verdicts, judge fixtures/pinning, caps enforced in code, memory taxonomy, shared context vault design | Fold in (upgrade method + new memory doc) |
| Deploy | Akash guide (SDL skeleton, wallet setup, [1,74/month teardown](https://x.com/tolu_evm)) | Infisical secret-handling pattern for Akash leases (API key never inside the container) | Fold in (one addendum) |

Bottom line: neither notebook replaces Greg's method; both make it shippable. The Orchestrator notebook
is the stronger source for briefing and curation (it is literally about managing agents instead of using
them). The Ed Donner notebook is the stronger source for architecture judgment (workflows vs agents,
traps, security) and for cheap-infra specifics. Everything below is attributed to the notebook source it
came from, so it can be re-read at the notebook.

## 1. Briefing and scoping agent jobs

**Upgrades to `templates/job.md` (the interview output):**

- *Five brief elements*: Goal, Reader, Decision (what the reader decides after reading),
  Good-looks-like (what makes it good enough), Constraints (length, tone, format, what to avoid).
  "Good looks like" pairs exactly with Greg's good.md; the other four are what job.md is usually missing.
  (Orchestrator: 04-Transcripts-Day0-to-Day2)
- *Interview pattern*: instead of the builder guessing the answers, the agent asks the human 2-3
  questions at a time before writing anything. Greg's interview step is the same move; the notebooks
  add the mechanics (one short brief covering what the AI cannot know on its own).
  (Orchestrator: 17-AI-Vault-Context-Engineering-Notes)
- *Restate check + permission to say "unknown"*: the agent lists what it understood before executing,
  and is explicitly allowed to admit gaps instead of hallucinating. Cheap to add as step 0 of any run.
- *New-colleague test*: could a smart colleague finish the job on day one using only the words in the
  brief? The single best gate before accepting a generated job.md.
- *Brief card for generative work*: Big idea, Feeling, Must show (strictly visible, checkable nouns —
  never uncheckable mood adjectives), Must not show (the "money list" of failure modes), Style.
  Maps 1:1 onto good.md for anything visual. (Orchestrator: 22-Playbook-Media-Director-Skill)
- *Interview-first decision brief*: make the agent withhold opinions and ask up to six questions first,
  then output a one-page brief with the real choice, weighted criteria, dealbreakers, reversibility and
  a decision deadline. (Orchestrator: 20-Playbook-Make-Better-Decisions-with-AI)

**Architecture gates the notebooks add before any job.md is written:**

- *Workflows vs agents (start simplest)*: a single structured-output call or plain code is the baseline;
  add agentic complexity only when it measurably wins. (Ed Donner nb: Anthropic, "Building effective AI agents")
- *The three traps*: starting from a solution ("build a Strategy Agent") instead of a measured problem;
  mirroring human org charts with multiple agents up front (add sub-agents only when evals prove they
  help); and trusting plausible prose over evaluated ground truth. (Ed Donner nb: Week 2 compendium)
- *Discovery before build*: RICE scoring, value class (automation / acceleration / differentiation),
  a measured baseline, and agreed success criteria (straight-through rate, accuracy, asymmetric
  cost-of-mistakes) locked before code. (Ed Donner nb: LangChain ADLC, Week 3 compendium)
- *Per-action autonomy matrix*: classify every agent action as Automatic, Approval-First, or Prohibited
  by risk, consequence, verifiability, reversibility and privacy. This is the vendor-agnostic answer to
  "what may the agent do on its own" and slots straight into job.md as a policy line.
- *CRAFT + scoping gates*: Capture tasks, Rank on impact-vs-effort, Add context (the "brain"), Flow with
  skills/connectors, Train before automating; plus the three whys, the intern test (could an intern do
  this?), and defining the target outcome as Better/Faster/Cheaper. (Orchestrator: Day 7 deck + transcripts)
- *Deterministic business logic stays in code*: judgment calls in the LLM; exact arithmetic, eligibility
  rules and thresholds as plain functions (the course's claim-error rate fell from 36/75 to 8/75 with
  this one move). (Ed Donner nb: Week 2 compendium)

## 2. Identifying, selecting and curating tools, MCP servers and models

**Decision rules (fold into a new `docs/TOOL-CURATION.md`):**

- *Build narrow, use broad — the five-question test* before building any custom tool: does an existing
  tool do it well enough? Is the job specific to how you work? Who maintains it after (if nobody, don't
  build)? What happens when it breaks? Can it be built inside a tool you already use?
  (Orchestrator: 16-AI-Vault-AI-Stack-Decoded-Notes)
- *Three-step tool/model eval*: ignore generic leaderboards; run candidates on the same prompt and
  input, then score 1-5 on accurate? / useful? / how much work to fix? Same spirit as Greg's judge,
  applied to the shopping list. (Orchestrator: 16-AI-Vault-AI-Stack-Decoded-Notes)
- *Five-part stack card*: main assistant, 2-3 specialists, one backup for outages/rate limits, free and
  private options (open models run locally), and cost-vs-value. Keeps the open-stack doc honest about
  redundancy. (Orchestrator: 16-AI-Vault-AI-Stack-Decoded-Notes)
- *Four checks before installing any skill*: safety scan (fail = don't install), install count, last
  updated date, who made it; then a side-by-side test against the plain model on a fresh input.
  (Orchestrator: 19-AI-Vault-Claude-Skills-Notes)
- *MCP self-documentation*: when adopting a new MCP server, point the agent at the server's own docs and
  have it generate a guide skill (which tool fits which job, which limits to respect). The doc-onboarding
  step this repo's stack doc lacked. (Orchestrator: Firecrawl example)
- *When NOT to use MCP*: tools private to one agent are plain functions; too many tool schemas rots
  context — prefer skills (progressive disclosure) and tool-call offloading (keep head/tail tokens,
  offload full outputs to disk). Use MCP ("USB-C for AI") for external ecosystems and shared hosts.
  (Ed Donner nb: Week 2 compendium, LangChain harness anatomy)
- *ACI checklist*: invest as much in the agent-computer interface as the human one — clear tool
  docstrings, room for the model to think before committing, text-like formats, no formatting overhead.
  (Ed Donner nb: Anthropic)

**Cheap-infra specifics worth keeping (many extend the open-stack doc):**

- Model shortlist via Artificial Analysis + METR time horizons, then benchmark on your own labeled data;
  OpenRouter with pinned providers (`allow_fallbacks: false`) for repeatable cheap runs; Ollama/llama.cpp
  locally (sized with llmfit); OpenCode + OpenCode Zen as the free coding agent. (Ed Donner nb: Week 1-3 compendiums)
- Structured outputs: put `rationale` before `decision` in Pydantic schemas so autoregressive models
  reason before committing. (Ed Donner nb: Week 1 compendium)
- LangGraph + Supabase free Postgres (PostgresSaver, durability sync, `interrupt()` for approvals) on
  Render/Fly free tiers. (Ed Donner nb: Week 3 compendium)
- Custom MCP server pattern: core functions → `@mcp.tool` with clear docstrings (streamable-http) →
  Docker → Fly.io auto-stop (pennies/month). Directly portable to Akash. (Ed Donner nb: "Building MCP servers")
- Judge tooling: ultra-cheap grading against reference answers (~$0.00003/claim tier exists) — relevant
  to running Greg's judge loop at scale on a budget. (Ed Donner nb: Week 1 compendium)

**Security (the missing chapter of the open-stack doc):**

- *The lethal trifecta*: never combine private data + untrusted content + external communication in an
  unconstrained toolset (the GitHub-MCP and Supabase-MCP exploits are the case studies). Defense in
  depth: scoped tool lists, a cheap pre-agent injection check, a lightweight gateway/policy layer, hard
  limits and idempotency keys so crash retries never double-execute side effects.
  (Ed Donner nb: Simon Willison's lethal trifecta, Week 3 compendium, ADLC)
- *Secrets on Akash*: anything in the SDL env block or baked into the image is visible to the lease
  provider. Keep the master key out of the container: route calls through a secret-proxy vault at the
  network boundary (Infisical Agent Vault pattern), or use a scoped, revocable machine identity fetched
  at boot (`infisical run --`), never the raw key in the SDL; run a secret scan before pushing so no
  .env lands in git history or image layers. (Orchestrator: akash-skill + Infisical study in the chat)
- *Permission tiering*: read-only ingestion vs approval-gated writes vs blocked destructive operations.
  (Orchestrator: build-sprint transcripts)

## 3. Orchestrating multi-agent runs cheaply and reliably

**Upgrades to `templates/judge-prompt.md` and the method doc:**

- *Typed verdicts only*: the judge returns a structured schema — verdict PASS|RETRY, itemized problems,
  concrete fix instructions — and a RETRY without an actionable fix is rejected. Turns Greg's 4-or-5
  rule into machine-checkable output.
- *Test and pin the judge*: validate the judge on known-pass, obvious-fail and subtle corner-case
  fixtures before trusting it; tune to minimize false acceptances (passing bad work wastes downstream
  compute); pin one model, no silent fallbacks.
- *Caps enforced in code, prompts only ask*: batch caps, one-review-per-asset limits and PASS gates live
  in the orchestration code, not the system prompt. Cheap steps (small batches of drafts) before
  expensive ones.
- *Self-improving loop*: an evaluator scores outputs 1-10 against a reference example; below threshold,
  the gap analysis feeds back into the skill file. This is lessons.md with a number attached.
  (Orchestrator: 22-Playbook-Media-Director-Skill, Day 6 transcripts)

**Memory and knowledge curation (fold into a new `docs/MEMORY-AND-CONTEXT.md`):**

- *Four-type memory taxonomy*, with the split that matters: working + episodic live inside the agent
  harness; semantic + procedural live in a shared context layer outside it. Start with one strategy
  (semantic facts) and prove it improves evals before adding more. Tools: Qdrant, Postgres, Mem0, Letta,
  Zep, Cognee, LangGraph Store + LangMem, MCP memory server — all open source.
- *Enterprise context layer, 4 pillars / 4 stores*: curate semantics (glossary), procedures (playbooks),
  governance (permissions, thresholds) and provenance (source, owner, review date); keep security-owned
  gateway, business-owned read-only context layer, agent-owned namespaced memory, and the app's system
  of record strictly separate. The vendor-agnostic shape for a "brain" folder that grows up.
- *Repo as memory*: versioned Markdown + execution plans are the system of record (AGENTS.md,
  ARCHITECTURE.md), kept fresh by a doc-gardening pass; context rot fought with compaction, tool-call
  offloading and sub-agent isolation. (Ed Donner nb: OpenAI harness engineering, LangChain, Week 1)
- *Practical open-source memory pattern*: Qdrant (`mcp-server-qdrant`, all-MiniLM-L6-v2) for long-term
  vector memory + SQLite for session state + dedicated lookup tools. Fine-tuning is for style, not
  facts: agents "learn" by updating Markdown, not weights. (Ed Donner nb: Agentic RAG with MCP)
- *Agentic vs traditional RAG*: traditional chunk-embed-search is cheap and evaluable; agentic RAG (the
  agent rewrites queries, verifies, delegates to a research sub-agent) earns its cost only when
  multi-hop retrieval is real. (Ed Donner nb: Week 2 compendium, Agentic RAG)
- *Shared context vault across agents*: one structured knowledge base with an AGENTS.md/CLAUDE.md
  entrypoint, an `_inbox` for raw captures, episodic vs evergreen pages, freshness tags, an index and a
  change log, so a correction made in one run compounds for every agent. One brain, one job per agent;
  test a single-step workflow on 3 cases before chaining. (Orchestrator: Day 7 deck, build-sprint transcripts)
- *Context hygiene*: chunk context by task, restart long threads with a handover summary (goal, rules,
  decisions, open questions), and switch off unused connectors/MCPs so they don't burn tokens in every
  run. (Orchestrator: transcripts + context-engineering notes)

## What did not make the cut

- Course-specific LangChain/LangGraph internals beyond the checkpointing pattern (the repo stays
  harness-agnostic by design).
- Any vendor-pinned advice: every tool above is listed because it has an open-source or free-tier route,
  and the Akash deploy path stays the default.

## Suggested fold-ins, in priority order

1. Upgrade `templates/job.md` with the five brief elements, the restate check and the autonomy matrix
   line. Smallest change, biggest lift.
2. Upgrade `templates/judge-prompt.md` to typed verdicts with fixtures and pinning notes.
3. New `docs/TOOL-CURATION.md`: five-question test, three-step eval, four skill checks, MCP-vs-plain
   decision tree, ACI checklist.
4. New `docs/MEMORY-AND-CONTEXT.md`: memory taxonomy, vault layout, context-rot playbook, Qdrant+SQLite
   pattern.
5. Security addendum in `docs/OPEN-STACK.md`: lethal trifecta checklist + the Akash/Infisical secret
   pattern.

Provenance: all items above were pulled from the two notebooks with citation numbers intact in the
NotebookLM chat; each parenthetical names the notebook source it came from. The notebooks belong to
Tolu; credit Ed Donner's course materials and the AI Orchestrator course transcripts where noted.
