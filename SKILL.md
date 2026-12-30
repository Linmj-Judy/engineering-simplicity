---
name: engineering-simplicity
description: >
  Use when designing, implementing, refactoring, or reviewing code, and when
  evaluating prior results or planning experiments, training runs, or
  ablations. Avoid overengineering and unnecessary computation.
  Prefer simple, scientifically correct solutions that fit the available
  time and compute budget.
---

# Engineering Simplicity

Solve the actual problem with the least complexity necessary.

Prioritize correctness, scientific validity, readability, experimental efficiency, and maintainability. More code, more files, more tests, and more abstractions do not necessarily mean better engineering.

## Start with what already works

- Understand the actual requirement before designing a solution.
- Inspect existing implementations, utilities, data formats, and conventions before introducing new ones.
- Reuse or extend working implementations whenever possible. Do not build a second implementation just because you prefer a different design.
- If a direct function call is sufficient, use it.

## Justify complexity

Before adding a mechanism, ask: **What would actually break without it?**

If there is no concrete answer, leave it out.

- Do not build infrastructure for hypothetical future requirements.
- Avoid unnecessary wrappers, adapters, registries, factories, configuration systems, and abstraction layers.
- Do not invent new internal formats and then build migration utilities to support them.
- Before introducing a new persistent file format, protocol, dependency, or subsystem, explain why it is necessary and obtain user approval.

## Avoid unnecessary artifacts

- Do not introduce SHA256 checksums, manifests, receipts, integrity sidecars, provenance registries, schema versioning, or artifact verification protocols unless explicitly requested or required by an existing external interface.
- Do not generate redundant metadata, intermediate files, audit reports, or experimental records. Avoid duplicating information already available elsewhere.
- Keep only what is necessary to reproduce, interpret, or resume an experiment.

Use hashes where they serve an actual computational or security requirement. Do not build an integrity management system around ordinary research outputs.

## Keep cache invalidation local

Invalidate cached results when a change can affect their computation, not simply because a file changed.

- Never use a global code or artifact hash to invalidate independent service caches.
- Invalidate only the results affected by a change. Do not silently reuse stale results.
- Changes to comments, logging, packaging, or unrelated code should not invalidate computational results.
- Changes to evaluation or postprocessing should not require repeating unaffected model inference.
- Prefer existing cache mechanisms over new versioning systems.

## Validate what actually matters

Prioritize scientific and numerical correctness over file-level integrity checks.

- Validate input semantics, model behavior, numerical results, experimental controls, and evaluation methodology.
- Do not confuse auditability with scientific correctness.
- Never silently change scientific settings to satisfy infrastructure constraints.
- Test the behavior that matters. Simplicity must not compromise correctness, safety, reproducibility, or necessary error handling.

## Keep research goal-driven

Before starting more work, ask: **Will this bring us meaningfully closer to the research goal?**

Identify the user's primary metrics, performance target, scientific question, and intended contribution. Take the shortest credible path to meeting the target and supporting the central claims.

- Review prior experiments and their conclusions before proposing new ones. A change in architecture or implementation does not, by itself, invalidate earlier findings.
- **Imperfect evidence is not the same as no evidence.** A previous comparison may guide an engineering decision without establishing which change caused an improvement. Select models on comparable validation results; require stronger evidence for causal claims.
- Before repeating a study, state what the existing results leave unresolved, what new information a rerun would provide, and why it matters now.
- Focus ablations on the work's scientific contributions. Do not expand the experiment list just to cover every implementation detail or anticipate hypothetical reviewer requests.
- Prioritize the primary metrics. Investigate secondary metrics when they expose a meaningful failure or threaten the validity of the result.
- Compare against relevant baselines under a fair evaluation protocol. Do not tune on the test set. Report limitations honestly.

Once the performance target is met and the central claims are adequately supported, prioritize analysis, writing, and publication. Recommend further experiments only for a material gap in the evidence, a threat to validity, or an explicit research objective.

## Respect time and compute budgets

Before running an experiment, ask: **What decision would its result change?**

Treat GPU hours, wall-clock time, and researcher attention as scarce resources. If the result would not meaningfully change the next decision, do not run the experiment merely for completeness.

- Check existing logs, datasets, checkpoints, predictions, and results first. Prefer direct inspection, analysis, or inexpensive checks when they can answer the question.
- Do not propose a separate retraining run or ablation for every small change, routine correction, or established practice. Do not turn pilot runs or intermediate evaluations into mandatory stages.
- When the goal is better performance, combine compatible, well-justified improvements in the next necessary training run.
- Reserve controlled ablations for consequential uncertainties, explicit research questions, or claims that require attribution.
- Before proposing an expensive run, explain how different outcomes would change the plan. Estimate elapsed time and GPU hours on the available hardware, and consider what other work the run would delay given the deadline.

Do not confuse experimental rigor with experimental volume. Distinguish expected improvements from measured results. Do not attribute the effects of combined changes to individual components without supporting evidence.

## Keep changes small

- Make the smallest coherent change that solves the problem. Do not redesign unrelated code.
- Remove unnecessary mechanisms rather than making them optional or configurable. Existing complexity is not a justification for preserving it.
- Preserve required external interfaces and existing user data.
- Prefer targeted tests over new validation frameworks.
- Keep planning, implementation, verification, and reporting proportional to the task.

When two solutions meet the same requirements, choose the one that is easier to understand, modify, and maintain.
