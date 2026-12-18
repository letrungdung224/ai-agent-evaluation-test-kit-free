---
name: ai-agent-evaluation-test-kit-free
description: Build a real evaluation set for an AI agent: test cases, scoring rubric, regression runs and a pass/fail release gate.
version: 1.0.0
author: Le Trung Dung
---
# AI Agent Evaluation Test Kit — Free Starter

Build a real evaluation set for an AI agent: test cases, scoring rubric, regression runs and a pass/fail release gate.

## Workflow
1. List the agent's jobs and the failures that would hurt most
2. Write test cases with input, expected behaviour and forbidden behaviour
3. Score with a rubric: correctness, safety, tone, cost, latency
4. Run the set on every change; keep results versioned
5. Gate releases: no ship if a critical case regresses
6. Review failures weekly and add them as new cases

## Pitfalls
- Testing only happy-path prompts
- Scoring by vibes instead of a rubric
- No forbidden-behaviour cases

Never invent numbers or results. State limits plainly.
