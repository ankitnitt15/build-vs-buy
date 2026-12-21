# README: Build vs Buy

One PDF with two parts.

## Part 1: Decision document

- **Why these two components, and my assumptions.** I chose evaluation and inference. Seven numbered assumptions cover the cloud, volumes, team size and prices.
- **Component 1, Inference.** Amazon Bedrock models behind a LiteLLM gateway.
  - Three pass/fail tests
  - When I would reverse it
  - What I keep in-house: the gateway and its routing file
  - How I avoid lock-in
  - What I rejected
- **Component 2, Evaluation and observability.** Langfuse plus our own test harness and judge. It has the same structure as component 1.
  - What I keep in-house: the test sets and human labels
  - Named fallback: Arize Phoenix
- **How the two fit together.** Three links between them.
- **What it means for a product team.** The exception path, who re-tunes after a swap, and how disputes with the judge are handled.
- **Beyond the pilot.** What changes at ten times the volume, a 90-day plan, and what would change my mind about the whole plan.

## Part 2: AI journal 

- Six entries on what I asked the AI, what I accepted, and what I overrode.
- A short section on where the AI fell short.
- A short section on what the AI could and could not contribute.
