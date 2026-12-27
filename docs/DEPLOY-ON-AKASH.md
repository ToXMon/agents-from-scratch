# Deploying agents on Akash

Akash Network is a decentralized compute marketplace: you describe a container in an
SDL (a `deploy.yaml`), set a bid, and a provider leases it. You pay in AKT from an
escrow account and get a forwarded HTTPS endpoint. Small CPU services lease for
single-digit dollars per month; see the pinned teardown on @tolu_evm for a measured
small-service cost, and docs.akash.network for current SDL fields and commands.

## What fits Akash

- your from-scratch agent loop as a long-running worker: a container that reads
  `job.md`, runs on its `schedule` (cron inside the container), writes reports, and
  calls the judge
- an Ollama server on a GPU lease, so open-weight models serve the whole agent fleet
- the operator pieces from Hendrixer's background-agents pattern: the operator API and
  inbox, with Inngest (or cron) as the trigger

## The flow

1. Write the SDL: image, CPU, memory, storage, port, and (optionally) a persistent
   volume for `lessons.md` and reports.
2. Deploy at console.akash.network (no CLI needed) or with the akash CLI from a script.
3. Fund the escrow with a few AKT; the lease renews while the escrow holds.
4. Note the forwarded endpoint; that is your agent's URL for webhooks and the judge.
5. Keep state off the lease when you can: files live in the repo or object storage so a
   lost lease loses nothing but a cycle.

## Skeleton SDL

```yaml
version: "2.0"
services:
  agent:
    image: python:3.12-slim
    count: 1
    resources:
      cpu: 0.5
      memory: 512Mi
      storage: 1Gi
    expose:
      - port: 8000
        as: 80
        to:
          - global: true
profiles:
  compute:
    agent:
      resources:
        cpu: 0.5
        memory: 512Mi
        storage: 1Gi
  deployment:
    agent:
      akash:
        profile: agent
        count: 1
```

Start from the SDL reference on docs.akash.network and adjust fields to the current
schema; this skeleton is a starting shape, not a guarantee.

## Honest caveats

- Bidding means a lease can end when the escrow drains or a provider drops it; the
  restart is one console click, so keep state outside the container.
- For anything latency-critical or regulated, a plain VPS may beat Akash on
  predictability; Akash wins on price and on being vendor-agnostic in the direction
  that matters to this repo: no single cloud owns the agent fleet.
