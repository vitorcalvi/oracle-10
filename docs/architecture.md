# Architecture and operating policy

## Allocation
Ten available logical slots: 5 explorers (logic, creative, research, scientific, alternative), 2 verifiers (falsification and empirical verification), 1 synthesizer, 1 metacognitive evaluator, 1 orchestrator. Roles may be reassigned. Typical complex-task activation target: 4–6 distinct slots across the run, with other slots reserved for escalation; no requirement that all active slots execute simultaneously. Shared memory, tools and graph storage are infrastructure, not additional agent slots.

## Execution

1. Classify task structure, risk, uncertainty and verifiability. Set measurable acceptance criteria and budget.
2. Use a single strong agent for simple/sequential tasks. For complex parallelizable tasks, start with three independent explorers and assign synthesis/verification as appropriate. Do not expose peer answers in the first round.
3. Store structured candidate claims, sources, assumptions, dependencies, counterexamples and tests in a shared evidence graph. Distinguish observed facts from hypotheses; deduplicate shared sources.
4. Merge complementary candidates selectively. Generate a small number of alternatives when synthesis exposes gaps.
5. Use fresh-context critics, ideally with different models/tools, and objective checks (tests, formal solvers, source retrieval, experiments). Never treat agreement as verification.
6. Accept only if task-specific criteria pass. Otherwise identify the likely failure mode, revise strategy or allocate remaining slots. Stop when budget, time or marginal value threshold is reached; report uncertainty.
7. Persist verified artifacts with source, test result, model version, timestamp and scope. Store failures separately; expire stale evidence.
8. Improve routing using measured outcomes, not model self-confidence alone. Validate changes on held-out tasks, version policies, and roll back regressions.

## Evidence contract
Each candidate includes ID, agent/model identity, concise answer, claims, assumptions, source identifiers, test plan, uncertainty, and cost. Verification includes candidate ID, checks, pass/fail/unknown, evidence, and limitations. Final output includes answer, provenance, uncertainty, unresolved issues and resource consumption. Store concise summaries and evidence, not private reasoning traces.

## Control
Use deterministic budgeting and tool permissions outside model prompts. Treat agent outputs and retrieved data as untrusted. Prevent prompt injection, scope escalation and unintended external actions. Use sandboxed tests, allowlisted tools, explicit approval for consequential operations, secret isolation, and auditable state transitions. Persist only authorized non-sensitive data; do not let an agent rewrite production policy without validation and rollback.

## Operating hypothesis
Single agent for simple tasks; two or three for independent review; four to six for difficult parallel tasks; seven to ten only when marginal gains justify cost. These are starting hypotheses, not universal optima. Select configurations on the quality/cost/latency Pareto frontier. Avoid unlimited debate, all-to-all messaging, and self-reinforcing consensus.
