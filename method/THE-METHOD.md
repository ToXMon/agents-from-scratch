# The method, step by step

Source: Greg Isenberg, ["how i build extraordinary ai agents in about 30 minutes"](https://x.com/gregisenberg/status/2136834481025925190), posted Dec 26, 2026 (2.4K likes, 5.2K bookmarks at the time of writing). The steps below are distilled from his post; the quoted prompts are his words. His worked example in the post is a support-inbox agent.

## Step 1. The interview prompt (paste into any agent)

```
I want to hand off a job to you.
Interview me first. Ask one question
at a time, 10 at most.

Then write job.md with:
- the mission, in one sentence
- the tasks you will do
- what you will read
- what you are not allowed to do
- what needs my ok
- your schedule
- how we will both know the work is good
```

## Step 2. It asks questions, one at a time

The agent asks "what is the job, in one sentence?" and you answer plainly: "read the support inbox every morning and tell me what broke."

## Step 3. Each answer fills in one line of its job

"what should i never do without asking?" -> "send anything to a customer" lands straight in the `not allowed` line of job.md. No prompt writing, just answers.

## Step 4. After 10 questions it has written its own job

The worked example from the post:

| field | the agent's job |
|---|---|
| mission | read the support inbox every morning and tell me what broke |
| tasks | tag each ticket by cause, draft a reply to each, write a 5-line summary |
| reads | the support inbox and the help docs |
| not allowed | sending anything to a customer |
| needs my ok | refunds |
| schedule | every day at 7am |
| good work | i can read the summary in a minute and trust it |

You answered questions. You never wrote a prompt.

## Step 5. Show it what good looks like (`good.md`)

- a great example: paste the best version of this work you have ever seen
- another one: paste a second example that is good in a different way
- a bad example: paste one you would never send, and say why

Then add one line to job.md: `read good.md before every task.`

## Step 6. Add a second agent that only judges

```
You are the judge.
Score every piece of work 1 to 5
against good.md.
5 means I would send it as is.

3 or less: send it back with
what to fix.
4 or 5: show it to me with the score.
```

Only the 4s and 5s reach you.

## Step 7. You only see a 4 or a 5

The loop: the agent does the work, the judge scores it, 3-or-less goes back with notes, the agent redoes it, and only a 4 or 5 reaches you for a go / no go. The agent redoes its work before you ever see it.

## Step 8. When you change its work, say why and give it a rule

```
wrong: the summary was 20 lines.

why: i read it on my phone
before my first call.

rule: 5 lines, biggest problem first.
```

Append the rule to `lessons.md`. The agent reads lessons.md before every task, so it makes each mistake once.

## Step 9. One shared brain folder

```
brain/
  company.md      what we sell and why
  customers.md    who buys and what they say
  voice.md        how we sound
  prices.md       what things cost
```

Every agent (support, content, sales, ...) has its own job / good / lessons, and every agent reads the brain first, so you explain your company once.

## Hardening notes (from the thread, credited)

- Justin (@AlwaysUhhJustin) on the post: use a different model family for the judge. Panickssery et al. (NeurIPS 2024) showed LLM evaluators recognize and favor their own generations, and cap retries at 2-3 so a failing loop does not burn tokens.
- The `schedule` line is a promise to a harness, not to the model: step 7 only works if something actually triggers the agent daily. That is where the [framework guide](../docs/FRAMEWORK-OR-SCRATCH.md) comes in.
