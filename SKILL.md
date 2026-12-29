---
name: engineering-simplicity
description: >
  Use when designing, implementing, refactoring, or reviewing code.
  Avoid overengineering, unnecessary infrastructure, redundant artifacts,
  and speculative abstractions. Prefer simple, direct, and scientifically
  correct solutions.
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

## Keep changes small

- Make the smallest coherent change that solves the problem. Do not redesign unrelated code.
- Remove unnecessary mechanisms rather than making them optional or configurable. Existing complexity is not a justification for preserving it.
- Preserve required external interfaces and existing user data.
- Prefer targeted tests over new validation frameworks.
- Keep planning, implementation, verification, and reporting proportional to the task.

When two solutions meet the same requirements, choose the one that is easier to understand, modify, and maintain.
