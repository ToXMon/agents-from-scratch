# Agents from scratch

Build AI agents with the method from [Greg Isenberg's Dec 26, 2026 post](https://x.com/gregisenberg/status/2136834481025925190) ("how i build extraordinary ai agents in about 30 minutes"): you never write the agent's prompt. You answer an interview, the agent writes its own `job.md`, a second agent judges its work against examples you chose, and every fix you make becomes a rule it reads forever.

**The edge of this repo** is the next question everyone hits: framework or scratch? [docs/FRAMEWORK-OR-SCRATCH.md](docs/FRAMEWORK-OR-SCRATCH.md) maps each field of `job.md` onto real harnesses, including Andrew Ng's [OpenWorker](https://github.com/andrewyng/openworker), Ed Donner's [agents](https://github.com/ed-donner/agents) and [undercover](https://github.com/ed-donner/undercover) course repos, and Hendrixer's [agents-production](https://github.com/Hendrixer/agents-production) and [background-agents](https://github.com/Hendrixer/background-agents).

## The method in 30 seconds (credit: Greg Isenberg)

1. Paste one prompt: "I want to hand off a job to you. Interview me first. Ask one question at a time, 10 at most. Then write job.md with: the mission, the tasks, what you will read, what you are not allowed to do, what needs my ok, your schedule, how we will both know the work is good."
2. Answer its questions one at a time; each answer fills one line of the job.
3. After the interview, the agent has written its own job file. You never wrote a prompt.
4. Show it what good looks like: two great examples, one you would never send, and why.
5. Add a judge: a second agent that scores every piece of work 1-5 against your examples. You only ever see a 4 or a 5.
6. When you change its work, say why and give it a rule. The rule goes in `lessons.md`; the agent reads it before every task, so it makes each mistake once.
7. Keep what every agent needs to know in one shared `brain/` folder, so you explain your company once.

Full step-by-step with the exact prompts: [method/THE-METHOD.md](method/THE-METHOD.md).

## Quickstart

```bash
cp -r templates/ my-first-agent/
cd my-first-agent/
```

Then paste the step-1 prompt from [method/THE-METHOD.md](method/THE-METHOD.md) into any agent (Claude Code, Codex, Cursor, your own loop) and answer its questions. When the job needs a schedule, approvals, or durable background runs, open the [framework guide](docs/FRAMEWORK-OR-SCRATCH.md) and pick the harness that covers the `job.md` fields the job actually uses. The repo is vendor-agnostic by default: every layer has an open-source or low-cost path ([docs/OPEN-STACK.md](docs/OPEN-STACK.md)), including deploying the fleet on [Akash](docs/DEPLOY-ON-AKASH.md).

## Layout

- `method/THE-METHOD.md` - the nine steps, distilled, with the exact prompts (credited).
- `templates/` - `job.md`, `good.md`, `lessons.md`, the judge prompt, and a `brain/` starter.
- `docs/FRAMEWORK-OR-SCRATCH.md` - the edge: framework-vs-scratch decision guide and the resource map.
- `docs/OPEN-STACK.md` - the vendor-agnostic stack: an open-source or low-cost path for every layer (models, memory, harness, scheduling, deployment).
- `docs/NOTEBOOK-EVAL.md` - what the two NotebookLM course libraries (Ed Donner FDE + AI Orchestrator) add to this repo, mapped to briefing, tool curation and orchestration.
- `docs/DEPLOY-ON-AKASH.md` - deploying the agent fleet on Akash Network for single-digit dollars a month.
- `AGENTS.md` - brief for any coding agent working in this repo.

## Status

Scaffold complete. First worked example (a real job run through the method end to end) is the next milestone.
