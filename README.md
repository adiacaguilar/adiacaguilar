<!--
  GitHub profile README for github.com/adiacaguilar
  Setup: create a PUBLIC repository named exactly `adiacaguilar` (same as your username),
  add this file as README.md on its default branch. GitHub then shows it on your profile.
  Every statement describes work in the linked repos or publicly listed professional information.
-->

# Adiac Aguilar

**AI Systems Architect & Engineering Leader**: autonomous agents, model orchestration, AI
infrastructure and reliability engineering, grounded in safety-critical systems engineering.

My background is **automotive system and functional safety**: I work as a System Safety
Architect at Volvo Cars, where a system is only acceptable if its failure behaviour is understood,
bounded and verified. I bring the same discipline to AI. I design AI systems around the properties
that have to hold however capable the model is: bounded execution, contained failures, measurable
quality and reproducible results.

## Projects

Five independently usable Python projects designed as layers of one AI platform
([how they fit together](PORTFOLIO_ARCHITECTURE.md)).
All are pre-alpha (v0.1.0) with strict typing, CI on Python 3.12/3.13, CodeQL, and documented
architecture that separates what is implemented from what is planned.

| Project | What it does |
|---|---|
| [**Autonomous-Agent-Runtime**](https://github.com/adiacaguilar/Autonomous-Agent-Runtime) | Execution kernel for tool-using agents: lifecycle state machine, step / wall-clock / error budgets enforced outside the policy, validated tool arguments, cancellation, auditable event log |
| [**Unified-AI-Platform**](https://github.com/adiacaguilar/Unified-AI-Platform) | One `ChatModel` interface over OpenAI-compatible backends (OpenAI, LM Studio, vLLM…), with a router that does classified retries, jittered backoff, `Retry-After`, fallback and circuit breaking |
| [**AI-Infrastructure-Platform**](https://github.com/adiacaguilar/AI-Infrastructure-Platform) | Admission control and deterministic best-fit placement of AI workloads across heterogeneous CPU/GPU nodes, with tenant quotas and a priority queue |
| [**AI-Safety-Reliability-Framework**](https://github.com/adiacaguilar/AI-Safety-Reliability-Framework) | Evaluation harness: validated datasets, safety scorers, Wilson/bootstrap confidence intervals, and a regression gate that names the exact cases a change broke |
| [**Embodied-AI-Simulation**](https://github.com/adiacaguilar/Embodied-AI-Simulation) | Reproducible grid-world simulator with actuation noise, guaranteed-solvable procedural maps, baseline agents and seeded evaluation |

## Engineering approach

- **Safety properties live in the runtime, not the prompt.** Budgets, validation and failure containment are enforced in code and unit-tested.
- **Evidence over claims.** README examples run as tests; results tables are measured outputs; status tables say what's planned.
- **Narrow contracts, no shared monolith.** Projects integrate through small protocols and stay independently installable.

## Focus areas

Safety-critical systems engineering · AI systems architecture · autonomous agents · model orchestration and routing · AI infrastructure and
scheduling · evaluation and reliability engineering · distributed-systems failure handling ·
technical leadership

## Connect

[LinkedIn](https://www.linkedin.com/in/adiac-aguilar-80a89610a/)
