
ENGINEERING MEMO: NP-Forge (v1.0 Architecture)

• Date: December 12, 2026
• Author / Architect: Jaspreet
• Objective: Build a contamination-free, deterministic AI reasoning and multi-turn drift evaluation harness powered by NP-complete constraint problems.

1. Core System Problem

Static LLM benchmarks fail because models memorize answers during pre-training, and LLM-as-a-judge grading introduces noise. NP-Forge solves both by generating infinite, unseen constraint puzzles on the fly and grading outputs mathematically in O(N) time.

2. Four-Module System Design (Build Order)

Build and unit-test each component independently in this exact order before connecting them:
1. Module 1: Procedural Puzzle Generator (generator)
	• Goal: Produce guaranteed-solvable instances of 3-SAT and Graph k-Coloring from a deterministic integer seed.
	• Key Design Rule (Planted Solution): Never generate random clauses blindly (they might be unsolvable). First generate a hidden valid assignment (planted_solution), then generate constraints that agree with that assignment.
	• Difficulty Dial: For 3-SAT, scale clauses at roughly 4.26 × N (the critical phase-transition ratio where puzzles are hardest to solve without guessing).
2. Module 2: Deterministic NP-Verifier (verifier)
	• Goal: Parse raw LLM text outputs and verify constraint satisfaction in microseconds with zero ambiguity.
	• Failure Taxonomy: Every failed output must map to a strict, mutually exclusive error code:
		• SYNTAX_NO_JSON / SYNTAX_INVALID_JSON (formatting breakdown)
		• SCHEMA_INVALID_VAR (missing variables or non-binary/out-of-range values)
		• LOGIC_VIOLATION (valid JSON, but breaks K rules—must return the exact broken_count and IDs of broken rules)
3. Module 3: Multi-Turn Drift Environment (drift_env)
	• Goal: Measure whether an agent forgets earlier constraints when forced to adapt mid-conversation.
	• Execution Flow: Split a generated puzzle's rules 70% / 30%. Feed 70% in Turn 1, capture the model's answer, then inject the remaining 30% in Turn 2.
	• Drift Classification: Grade Turn 2 against Turn 1 and Turn 2 rules separately so you can distinguish CONTEXT_DRIFT_FORGOT_TURN1 (solved new rules, broke old ones) from NEW_CONSTRAINT_FAILURE (kept old rules, failed new ones).
4. Module 4: Async Telemetry Runner (executor + cli)
	• Goal: Run concurrent API sweeps with explicit error surfacing (zero silent 0/50 hangs) and log full retry trajectories.
	• Metrics to Capture Per Task: pass_at_1, pass_at_k (up to K verifier-guided retries), attempts_used, broken_count progression across retries (to detect convergence vs. thrashing loops), total_tokens, and latency_ms.

3. Verification Milestones (Definition of Done)

• Milestone 1: Local generator produces 1,000 random puzzles across \(N=4 \dots 20\), and your verifier confirms the planted solution passes 100% of them in under 50ms total.
• Milestone 2: Deliberately corrupted JSON/assignments trigger the exact expected error codes in unit tests.
• Milestone 3: Live CLI sweep runs 20 tasks across 2 difficulty sizes (N=6 vs. N=12) and saves clean JSONL trajectory logs.
