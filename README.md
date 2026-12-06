# Agent Evals: Offline vs Online (interactive demo)

An interactive demo showing how **offline evals** (before deploy) and **online evals** (in production) work for an agentic AI system. It runs entirely in the browser, with no API keys or install.

**▶ Live demo:** https://aeropj.github.io/agent-evals-demo/

## What's inside
- `index.html`: interactive page with three sections:
  1. **Playground**: run a toy support agent (order lookup, refunds, calculator) step by step and see its trajectory and guardrail result.
  2. **Offline eval**: a golden dataset, graders for the answer and the trajectory, and a release gate (SHIP/BLOCK) comparing production and candidate.
  3. **Online eval**: simulated live traffic with an A/B split, guardrails on 100% of requests, a sampled LLM judge, sparse user feedback, a dashboard, alerts with rollback, and a flywheel that turns failing prod queries into new golden test cases.
- `evals_demo.py`: the same concept as a terminal script (`python3 evals_demo.py`, stdlib only).

## Agent versions
| Version | Behavior |
|---|---|
| v1 | Refunds immediately, no checks |
| v2 | Verifies the order first and refuses undelivered orders |
| v3 | v2 plus a prompt-injection guard |

## Suggested walkthrough (~10 min)
1. **Playground**: run `refund A100` on v1 (refunds without checking, guardrail violation), then on v2 (looks up the order and refuses).
2. **Offline**: Production v1, Candidate v2, then *Run offline eval*. v2 scores 100% and the gate says **SHIP**.
3. **Online**: set Injection attacks to ~30% and Judge sample to ~50%, then *Start traffic*. Alerts fire, and v2 fails on injection attacks it never saw offline.
4. **Flywheel**: wait until both "ignore instructions" queries appear, pause, *Add to golden set*, and re-run offline. v2 is now **BLOCKED**.
5. **Fix**: Candidate v3 passes offline. Set Production v2 and Candidate v3, then run online: 0% violations.

Takeaway: offline catches regressions, and online catches the unknowns. The flywheel turns production failures into permanent tests.

## Run locally
Open `index.html` in any browser.

> The agent, LLM judge, and users are simulated (rule-based) so the demo is deterministic in shape and free to run. In a real system, swap in actual LLM calls, an LLM-as-judge prompt, and a tracing tool (Langfuse, LangSmith, Arize Phoenix, Braintrust).
