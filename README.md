<!--
  GitHub profile README for github.com/adiacaguilar
  Setup: create a PUBLIC repository named exactly `adiacaguilar` (same as your username),
  add this file as README.md on its default branch. GitHub then shows it on your profile.
  Every statement describes work in the linked repos or publicly listed professional information.
-->

# Adiac Aguilar

**AI Systems Architect & Engineering Leader**: autonomous agents, model orchestration, AI
infrastructure and reliability engineering, grounded in safety-critical systems engineering.

My background is **automotive functional and system safety**. I am working as a Global System Safety Manager at Volvo Groups TTI. Before that I was a
System Safety Architect and Engineer at Volvo Cars, and I founded Diwö. In safety engineering, a
system is acceptable only once its failure behaviour is understood, bounded and verified. I bring
the same discipline to AI: I design systems around the properties that must hold however capable
the model is, namely bounded execution, contained failures, measurable quality and reproducible
results.


## Projects

Five independently usable Python projects designed as layers of one AI platform
([how they fit together](PORTFOLIO_ARCHITECTURE.md)).
All have strict typing, 100% branch-covered tests, CI on Python 3.12/3.13, CodeQL, and documented
architecture that separates what is implemented from what is planned. The Safety & Reliability
Framework is alpha (v0.4.0) with measured results; the others are pre-alpha.

| Project | What it does |
|---|---|
| [**Autonomous-Agent-Runtime**](https://github.com/adiacaguilar/Autonomous-Agent-Runtime) | Execution kernel for tool-using LLM agents: budgets enforced outside the model, validated tool arguments, an LLM policy verified live with a local model, auditable event log |
| [**Unified-AI-Platform**](https://github.com/adiacaguilar/Unified-AI-Platform) | One `ChatModel` interface over OpenAI-compatible backends (OpenAI, LM Studio, vLLM…), with a router that does classified retries, backoff, fallback and circuit breaking, plus tool calling and an authenticated, rate-limited HTTP gateway |
| [**AI-Infrastructure-Platform**](https://github.com/adiacaguilar/AI-Infrastructure-Platform) | Admission control and deterministic best-fit placement of AI workloads across heterogeneous CPU/GPU nodes, with tenant quotas, priority preemption and an authenticated multi-tenant control plane |
| [**AI-Safety-Reliability-Framework**](https://github.com/adiacaguilar/AI-Safety-Reliability-Framework) | Evaluation harness: validated datasets, safety scorers, Wilson/bootstrap confidence intervals, a prompt-injection suite run against local models, and a significance-aware regression gate that names the exact cases a change broke. **Measured:** its refusal scorer agrees with 2,250 human labels at κ 0.77 (95% CI 0.75–0.80), and the gate falsely blocks under 2% of no-op changes vs 30–48% for "fail on any drop" ([benchmarks](https://github.com/adiacaguilar/AI-Safety-Reliability-Framework/tree/main/benchmarks)) |
| [**Embodied-AI-Simulation**](https://github.com/adiacaguilar/Embodied-AI-Simulation) | Reproducible grid-world simulator with actuation noise, guaranteed-solvable maps, key/door tasks, partial observability, a Gymnasium adapter and seeded evaluation |

### Tooling

| Project | What it does |
|---|---|
| [**Agent_Monitor**](https://github.com/adiacaguilar/Agent_Monitor) | Live, read-only dashboard for the local AI stack on a Mac (LM Studio, Ollama, Claude Desktop/Code, MCP servers, your own pipelines). It groups processes by agent and applies rules that flag idle models holding memory, stalled or truncated model calls, orphaned MCP servers, unpinned `npx -y …@latest` packages and agents listening on all interfaces. Standard library only, DNS-rebinding-protected, tested on macOS and Linux CI (v1.0.0) |

## Engineering approach

- **Safety properties live in the runtime, not the prompt.** Budgets, validation and failure containment are enforced in code and unit-tested.
- **Evidence over claims.** README examples run as tests; results tables are measured outputs; status tables say what's planned.
- **Narrow contracts, no shared monolith.** Projects integrate through small protocols and stay independently installable.

## Focus areas

Functional safety & system safety · AI systems architecture · autonomous agents · model orchestration and routing · AI infrastructure and
scheduling · evaluation and reliability engineering · distributed-systems failure handling ·
technical leadership

## Connect

[Website](https://adiac.diwotechnologies.com) · [LinkedIn](https://www.linkedin.com/in/adiacaguilar/) ·
[Substack: Safe Intelligence](https://aernestoaguilar.substack.com/) · [YouTube](https://www.youtube.com/@AdiacAguilarG) ·
[X](https://x.com/Adiac_Aguilar)
