# ORACLE-10
## Adaptive Evolutionary Metacognitive Collective Intelligence

**Research proposal · v0.1 · 2026-12-07**

> Independently explore, collectively synthesize, objectively verify, recursively adapt.

ORACLE-10 investigates whether a heterogeneous pool of ten AI agents can outperform its strongest individual member through adaptive orchestration, independent hypothesis generation, selective recombination, external verification, and persistent system-level learning. The goal is verified capability per unit of compute, not agent count or consensus for its own sake.

**Status:** architecture and experimental protocol, not a deployed system or demonstrated superintelligence. All recommended operating points are hypotheses.

## Proposed sweet spot

- Ten available agents, typically four to six activated for complex tasks; use one for simple or sequential work.
- Five explorer slots, two verification slots, one synthesis slot, one metacognition slot, one orchestration slot. Roles are dynamic and may be reused across stages.
- Three to five model families where feasible; measure actual diversity rather than assuming different models are independent.
- Centralized coordination, decentralized thinking, independent verification, evolutionary learning.
- Sparse structured communication, two to three initial rounds, bounded escalation only when justified.

```mermaid
flowchart TD
    A[Task and acceptance criteria] --> B[Adaptive router and budget]
    B --> C[Independent explorers]
    C --> D[Graph of claims and evidence]
    D --> E[Selective recombination and synthesis]
    E --> F[Independent falsification and external tests]
    F --> G{Metacognitive gate}
    G -->|Verified or calibrated| H[Answer and provenance]
    G -->|Unresolved and budget remains| B
    G -->|Budget exhausted| I[Uncertainty or abstention]
    H --> J[Versioned verified memory]
    J --> B
```

## Research index

- [Research foundations and mechanism taxonomy](docs/research.md)
- [Architecture and operating policy](docs/architecture.md)
- [Prompt library](prompts/README.md)
- [Evaluation and qualification protocol](docs/evaluation.md)
- [Machine-readable initial configuration](config/oracle-10.json)
- [Research references](docs/references.md)

## Research question

Can selective coordination create **superadditive performance on defined tasks**, rather than simply spending more inference tokens? Compare against equal-budget single-agent and ensemble baselines; require independently verified evidence, unseen tasks, and uncertainty calibration.

No mathematical combination count is a measured intelligence multiplier. No claims of consciousness, AGI, or recursive model-weight improvement are made.

## Roadmap

1. Implement provider-neutral agent adapters, budget ledger, and structured evidence graph.
2. Run fixed-budget benchmarks of 1, 3, 5, 7, and 10 agents.
3. Add adaptive routing and independent verification; measure their marginal contributions.
4. Qualify capability-degradation detection, recovery, and memory transfer.
5. Test evolutionary recombination and controlled, reversible policy improvements.

The research is publicly viewable. No reuse license has yet been selected.
