# Framework or scratch? The decision guide

The repo's edge. The interview-judge-lessons method (see [method/THE-METHOD.md](../method/THE-METHOD.md)) produces four artifacts that are harness-agnostic: `job.md` (the spec), `good.md` (the taste), `lessons.md` (the memory), and `brain/` (the shared context). Any runtime can carry them. So the real question is not "framework or scratch"; it is **what does this job's job.md demand from the runtime?**

Five capabilities a runtime can supply:

| capability | which job.md field demands it |
|---|---|
| a trigger | `schedule` is non-empty (something must fire it daily, not you) |
| tool access | `reads` / `tasks` touch outside systems (inboxes, APIs, files, tables) |
| approval gates | `needs_my_ok` lists real actions (refunds, sends, spends) |
| durable state | the run must survive a crash and resume, or run unattended |
| evaluation | `good_work` needs a number, not a vibe |

A job that uses none of these does not need a framework. A job that uses three of them will cost more to build from scratch than the framework's learning curve.

## The resource map

All four sources read from their own pages on Dec 26, 2026; star counts are that day's snapshot.

### Andrew Ng's OpenWorker - the governed harness
[github.com/andrewyng/openworker](https://github.com/andrewyng/openworker) (24.2k stars, 3.4k forks, MIT). A desktop app plus an agent harness SDK: it carries the agent loop, tool calls, approvals, streaming and durable sessions so you build the product experience. Bring your own model (cloud key or Ollama locally), TypeScript SDK on npm or embed the Rust engine. Its stance is "governed by design": the agent cannot grant itself new permissions, and no prompt talks it past a gate.

**Pick it when** `needs_my_ok` is real and you want approvals and permissions you did not build, or you want a ready desktop surface for everyday agent work.

### Ed Donner's repos - the forward-deployed build
[github.com/ed-donner/agents](https://github.com/ed-donner/agents) is the repo for his Complete Agentic AI Engineering Course (6.8k stars). [github.com/ed-donner/undercover](https://github.com/ed-donner/undercover) is the companion repo for his AI FDE (Forward Deployed Engineer) course: UnderCover is a fictional travel insurer, and over three weeks you build its claims platform and the AI agent that works the claims, deploying to AWS in Week 3 (the free route uses Render). It is built to be driven by your coding agent (`guides/for_agents/AGENT_GIT_GUIDE.md`), and about $10 of API spend is typical, with free alternatives for every lab.

**Pick it when** the job is a product with a backend, an agent and a dashboard, and you want the full deployment path, not just the loop.

### Hendrixer's production workshop - TypeScript + evals
[github.com/Hendrixer/agents-production](https://github.com/Hendrixer/agents-production) is the repo for his Frontend Masters workshop "Prototype to Production: Advanced AI Apps". TypeScript; `main` is the final app and `step/1` branches let you code along; it ships a `dashboard/` and an `evals/` directory, and needs an OpenAI key (about $5 minimum credit).

**Pick it when** you are in TypeScript and want production patterns with evaluation built in from the start.

### Hendrixer's background agents - agents that never sleep
[github.com/Hendrixer/background-agents](https://github.com/Hendrixer/background-agents) is his one-day TypeScript workshop "Build AI Agents that Never Sleep": agents that keep working after the prompt ends. Students build the harness around Inngest durable workflows; a separate checkout service plays the changing world; an operator app shows the inbox, incidents and event history; a human decision pauses a run and a fresh instruction resumes it; a tool policy gates what the agent may do.

**Pick it when** `schedule` is the load-bearing field: the agent must run unattended, observe a moving system, and pause for a human mid-run.

## Scratch, concretely

"From scratch" here means a loop you wrote yourself: model call -> tool call -> self-check against `good.md` -> output, with `job.md`, `good.md`, `lessons.md` and `brain/` as plain files beside it. A few hundred lines. Its advantages are real: zero framework lock-in, you understand every failure, and the method's quality loop (the judge) is yours to shape. Its cost is also real: every capability in the table above is a subsystem you now own, and durability is the one that bites.

## The stack this repo suggests

1. **Spec first.** Run the interview; get a real `job.md`. If you cannot fill it, no framework will save you.
2. **Scratch loop for v1.** One script, one judge. You will learn more in an afternoon than a month inside a framework, and the judge keeps the quality bar.
3. **Grow into a harness only when a field demands it.** `schedule` -> the background-agents pattern (or OpenWorker's durable sessions). `needs_my_ok` -> OpenWorker's approvals. `good_work` as a metric -> agents-production's evals. A deployed product -> UnderCover's Week 3 shape.
4. **Keep the four artifacts.** They port between every harness above; the specs are the asset, the runtime is replaceable.

## Vendor-agnostic notes on each resource

Every pick above has an open-source or low-cost route; details per layer live in
[OPEN-STACK.md](OPEN-STACK.md). The short version:

- **OpenWorker**: MIT, bring-your-own model including Ollama locally, so it is
  vendor-neutral by design.
- **Ed Donner's repos**: built for a $10-or-less course budget with free alternatives
  for every lab (Render instead of AWS, local models instead of paid APIs), so nothing
  forces a vendor.
- **agents-production**: the workshop uses an OpenAI key, but the code speaks
  OpenAI-compatible endpoints; point the base URL at Ollama, DeepSeek or OpenRouter
  and the patterns carry over.
- **background-agents**: teaches Inngest's durable-workflow shape; the same shape is
  self-hostable with open-source Celery, Hatchet or Temporal if you do not want a
  hosted trigger.
