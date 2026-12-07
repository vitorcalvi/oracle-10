# Research foundations

## Hypothesis
Collective performance may improve through diversity, decomposition, independent discovery, error correction, recombination and accumulated knowledge. Coordination may also reduce performance, especially on sequential tasks or with highly correlated errors. Define superadditivity relative to an explicit baseline and utility measure; raw intelligence has no established scalar additive unit.

## Mathematical possibilities (ten agents)

| Mechanism | Count or interpretation |
|---|---|
| Additive | 10 independent work slots |
| Pairwise | C(10,2) = 45 unordered pairs |
| Directed | 10 × 9 = 90 ordered links |
| Quadratic / cubic | 10² = 100; 10³ = 1,000 abstract ordered choices with repetition |
| Coalitions | 2¹⁰ − 1 = 1,023 nonempty subsets |
| Factorial | 10! = 3,628,800 orders using all ten once |
| Recursive | Repeated state transitions under a bounded budget |
| Evolutionary | Generate, evaluate, select, mutate and recombine |
| Emergent | Novel system behavior demonstrated against component baselines |

These are search-space sizes, not measured intelligence gains.

If n independent agents each have probability p of finding a correct solution, the probability of at least one successful attempt is 1 − (1 − p)^n. For p = 0.30 and n = 10, discovery probability is about 97.18%. Selection still requires a trustworthy verifier. Correlated errors invalidate the independence assumption.

For equal-variance averaged errors with common pairwise correlation rho, the effective ensemble size is n / [1 + (n−1)rho]. At n=10 and rho=0.3 this is 2.70, and at rho=0.5 it is 1.82. This describes variance reduction, not general intelligence.

Five explorers generating three hypotheses each yield 15 candidate hypotheses, 105 pairs, 455 triples, and 32,767 nonempty subsets. Search selectively using compatibility, evidence quality, novelty, testability and estimated improvement; do not enumerate all combinations or assume every combination is coherent.

## Taxonomy: 30 mechanisms

| Mechanism | Function |
|---|---|
| Additive | Parallel independent work |
| Multiplicative | Complementary capabilities enable each other |
| Ensemble | Aggregate predictions |
| Wisdom of crowds | Reduce independent judgment errors |
| Mixture of Agents | Layered synthesis of model outputs |
| Mixture of Experts | Route to specialized capabilities; analogy to model-level MoE, not identical |
| Competitive | Select superior candidate solutions |
| Adversarial | Seek weaknesses and counterexamples |
| Dialectical | Reconcile competing arguments |
| Hierarchical | Coordinate abstraction levels |
| Swarm | Decentralized interaction |
| Recursive | Iterative critique and improvement |
| Evolutionary | Generate and select improved candidates |
| Genetic recombination | Merge compatible candidate components |
| Combinatorial | Form task-specific coalitions |
| Tree of Thoughts | Branch and prune reasoning candidates |
| Graph of Thoughts | Combine, revise and connect reasoning artifacts |
| Monte Carlo tree search | Budgeted exploration of decision trees |
| Bayesian | Update beliefs from evidence with dependence accounted for |
| Neuro-symbolic | Couple language models with formal solvers |
| Collective memory | Share validated knowledge |
| Predictive | Simulate consequences and scenarios |
| Metacognitive | Monitor own failure modes and uncertainty |
| Adaptive | Change policy based on observed performance |
| Emergent | Demonstrate capability absent from component attempts |
| Cross-domain | Transfer methods between domains |
| Information synergy | Combine complementary evidence |
| Blackboard | Shared structured workspace |
| Tool-augmented | Ground conclusions in experiments, retrieval and computation |
| Recursive architecture optimization | Evaluate and version better orchestration policies |

## Architecture alternatives

Parallel ensembles, centralized orchestration, hierarchical teams, decentralized swarms, branching search, and evolutionary loops are candidates. No single topology is optimal universally. The proposed hybrid uses independent exploration, sparse central coordination, evidence-based synthesis, and independent verification.

## Proposed maturity scale (nonstandard)

1. Independent agents.
2. Information sharing.
3. Coordinated specialization.
4. Measured synergy.
5. Verified emergent capabilities on specified tasks.
6. Metacognitive failure detection.
7. Adaptive recovery and routing.
8. Evolutionary discovery validated externally.
9. Repeated validated policy improvements on held-out tasks.
10. Hypothetical broad collective superintelligence.

This is a research framework, not a human intelligence equivalence or an achieved capability rating.

See [references](references.md) and [evaluation protocol](evaluation.md).
