# Evaluation protocol (proposed, not executed)

## Primary objective
Maximize verified task utility subject to fixed compute, latency and cost constraints. Establish whether coordination adds value beyond additional sampling.

## Experiment
Use a preregistered task set with parallelizable research/reasoning, sequential planning, coding with hidden tests, mathematical proof/checking, and open-ended discovery with explicit rubrics. Separate development, validation and held-out test sets; freeze versions and avoid leakage.

Compare:
- Strongest single model, one attempt.
- Strongest single model using the same total token budget and tools.
- Independent best-of-N or majority vote with budget-matched selection.
- Homogeneous versus heterogeneous agent pools.
- Static centralized and decentralized architectures.
- ORACLE adaptive routing with 1, 3, 5, 7, 10 available/active caps.

Match total input/output tokens including coordination, tool calls and verification as closely as possible; additionally report dollars, wall-clock time, model versions and tool access. Use repeated randomized seeds and paired tasks. Predefine sample size using pilot variance and power analysis. Keep judges blind to architecture, prefer machine-verifiable outcomes, and audit rubric-based grading.

## Metrics
Accuracy/pass rate; novel verified solutions; failure rate; abstention coverage and selective risk; calibration (Brier score where meaningful); token/cost/latency; diversity and correlated errors; recovery success; transfer to held-out domains; regression rate. Report paired confidence intervals and per-domain Pareto frontiers, not a universal IQ.

Define uplift = score(system) − score(best equal-budget single agent). Positive uplift is evidence of synergy on the benchmark, not proof of general superadditivity. A stricter discovery test checks whether the system solves tasks where every sampled individual attempt failed; this is sample-relative, not proof that no component could ever solve them.

## Ablations
Remove diversity, synthesis, external verification, metacognition, and persistent memory individually. Compare sparse and dense communications; control total inference budget. Compare adaptive selection against fixed five-agent routing.

## Metacognitive recovery
Inject a hidden degradation into an agent capability or authorized tool while holding the task/environment constant. Measure detection, correct attribution, re-routing, recovery, false alarms, cost and uncertainty. Compare to a fixed-policy baseline. Include healthy controls and novel failure types.

## Initial success gates (provisional)
- Positive paired accuracy uplift with a 95% confidence interval excluding zero on a preregistered target domain, at matched budget.
- No material safety or reliability regression on designated critical tests.
- Improved recovery on hidden fault scenarios versus fixed routing.
- Memory/policy improvements transfer to held-out tasks without leakage.
- Report negative results and cases where single-agent execution is preferable.

No results are asserted. Choose the actual sweet spot empirically from the Pareto frontier; the four-to-six-agent operating point is a hypothesis.
