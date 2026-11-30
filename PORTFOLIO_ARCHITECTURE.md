# Portfolio Architecture

How the five repositories fit together as one AI systems platform while each stays independently
usable. **Implemented** relationships exist in code today; **planned** ones are design intent.

## 1. Layered view

```mermaid
flowchart TB
    subgraph Assurance["Evaluation & assurance"]
        ASR["AI-Safety-Reliability-Framework<br/><code>ai_assurance</code><br/>datasets · scorers · CIs · regression gate"]
    end
    subgraph Execution["Execution"]
        AAR["Autonomous-Agent-Runtime<br/><code>agent_runtime</code><br/>lifecycle · budgets · tools · events"]
        EAS["Embodied-AI-Simulation<br/><code>embodied_sim</code><br/>environments · baselines · rollouts"]
    end
    subgraph Models["Model access"]
        UAP["Unified-AI-Platform<br/><code>unified_ai</code><br/>ChatModel · router · breakers"]
    end
    subgraph Infra["Compute"]
        AIP["AI-Infrastructure-Platform<br/><code>ai_infra</code><br/>admission · placement · quotas"]
    end

    AAR -- "LLMPolicy via router_chat_fn (implemented)" --> UAP
    EAS -. "agents act in envs (planned)" .-> AAR
    ASR -. "evaluates targets (planned)" .-> UAP
    ASR -. "evaluates agent runs (planned)" .-> AAR
    AIP -. "hosts workloads (planned, runtime-agnostic)" .-> AAR
    AIP -. "hosts model servers (planned)" .-> UAP
```

**There are still no runtime dependencies between the repositories.** One integration is
implemented: Autonomous-Agent-Runtime's `LLMPolicy` reaches models through Unified-AI-Platform via a
duck-typed adapter (`router_chat_fn`), verified live with a local model. Unified-AI-Platform is
only a *development* dependency of the runtime, pinned to the `v0.2.0` release tag and used by a
cross-repo contract test. Every repo still installs and runs on its own (§4).

## 2. System boundaries

| Repository | Owns | Explicitly does not own |
|---|---|---|
| Unified-AI-Platform | Talking to model backends; retry/fallback/circuit policy; provider error taxonomy | Prompts, agents, evaluation |
| Autonomous-Agent-Runtime | One agent run: lifecycle, budgets, tool validation, cancellation, event trail | Model clients, memory stores, multi-agent orchestration |
| AI-Infrastructure-Platform | Deciding *where* workloads run: admission, quotas, placement | Executing containers (planned executor interface), model/agent semantics |
| AI-Safety-Reliability-Framework | Measuring systems: datasets, scoring, statistics, release gates | Producing outputs; any specific model or agent |
| Embodied-AI-Simulation | Environments and their semantics; reproducible rollouts; baselines | Learning algorithms, model access |

## 3. Integration interfaces (shared contracts)

The repositories integrate through **narrow, structural contracts** (Python `Protocol`s and plain data),
not shared base classes:

| Contract | Defined in | Shape | Planned consumers |
|---|---|---|---|
| `ChatModel.complete(ChatRequest) -> ChatResponse` | Unified-AI-Platform | Pydantic models | Agent policies (AAR), model-graded scorers (ASR) |
| `Policy.decide(RunContext) -> CallTool \| Finish` | Autonomous-Agent-Runtime | Discriminated union, JSON wire format | LLM policy adapter over `ChatModel` |
| `Event` JSONL stream | Autonomous-Agent-Runtime | `{run_id, seq, elapsed_s, type, payload}` | Trajectory evaluation in ASR |
| `Target = Callable[[str], str]` | AI-Safety-Reliability-Framework | Plain callable | A `Router` route or an agent run wrapped as a function |
| `Environment.reset/step`, `Agent.act` | Embodied-AI-Simulation | Protocols | AAR-driven agents via an adapter |
| `Workload` / `ClusterPlan` JSON | AI-Infrastructure-Platform | Pydantic schema | Deployment descriptors for model servers and agent workers |

Because the contracts are structural, an integration is an **adapter in the consuming repository**,
for example `agent_runtime.policies.llm.LLMPolicy(chat_model: ChatModel)`. No repo imports another's
internals.

## 4. Dependency direction and rules

```mermaid
flowchart LR
    ASR --> UAP
    ASR --> AAR
    AAR --> UAP
    EAS --> AAR
```

1. Dependencies (when introduced) point **only** along the arrows above: toward model access, never back from it. Unified-AI-Platform and AI-Infrastructure-Platform depend on no portfolio repo.
2. **No cycles.** Within each repo this is already enforced by review, and CodeQL's `py/unsafe-cyclic-import` caught one real violation during Phase 1, which was fixed.
3. Cross-repo dependencies are **optional extras** (e.g. `autonomous-agent-runtime[llm]` pulls `unified-ai-platform`), so every repo installs and runs alone.
4. **No shared "common" library.** Duplicated trivia (a JSON log formatter, a NullHandler line) is cheaper than a coupling point that forces lockstep releases. The shared parts are the *standards* (tooling, CI, conventions), not code.

## 5. Version compatibility

- Each repo follows SemVer independently; all are `0.x` (pre-1.0, breaking changes allowed in minor versions).
- When a cross-repo dependency is added, the consumer pins a compatible range (`unified-ai-platform>=0.2,<0.3`) and its CI tests against the lowest and highest allowed version.
- Contract changes (the table in §3) require a CHANGELOG entry and an ADR in the owning repo.

| Repo | Version | Python |
|---|---|---|
| All five | 0.1.0 | ≥ 3.12 (CI: 3.12, 3.13) |

## 6. Integration opportunities (ordered by value)

1. ~~**LLM policy for the agent runtime.**~~ Done in v0.2.0: `LLMPolicy` + `router_chat_fn`, with a cross-repo contract test and a live run on a local model.
2. **Eval-gated model routing.** ASR evaluates each UAP route; `ai-assure gate` blocks config changes that regress quality.
3. **Agent trajectory evaluation.** ASR scorers over AAR event logs (tool-error rates, budget exhaustion, forbidden content in outputs).
4. **Embodied LLM agents.** An EAS ↔ AAR adapter exposing `step` as a tool, so the same budgets and event trail apply to embodied tasks.
5. **Placement for model servers.** AIP plans for LM Studio / vLLM replicas that UAP routes to.

## 7. Independence check (current state)

| Repo | Installs alone | Runtime deps | Tests pass alone |
|---|---|---|---|
| Autonomous-Agent-Runtime | ✅ | pydantic | ✅ |
| AI-Infrastructure-Platform | ✅ | pydantic | ✅ |
| Unified-AI-Platform | ✅ | pydantic, httpx | ✅ |
| AI-Safety-Reliability-Framework | ✅ | pydantic | ✅ |
| Embodied-AI-Simulation | ✅ | pydantic | ✅ |
