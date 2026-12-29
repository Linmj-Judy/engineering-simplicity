---
name: engineering-simplicity
description: Use when designing, implementing, refactoring, or reviewing code to avoid overengineering, reuse existing conventions, and prioritize scientific correctness over unnecessary infrastructure.
---

## Engineering Simplicity and Minimalism

This is a research-oriented codebase. Prioritize scientific correctness, experimental efficiency, code readability, and maintainability over speculative production-grade infrastructure.

### Avoid unnecessary infrastructure

- Do not introduce SHA256 checksums, manifest files, receipt files, integrity sidecars, provenance registries, schema versioning, or artifact verification protocols unless explicitly requested or required by an existing external interface.
- Do not generate redundant metadata files for datasets, checkpoints, intermediate outputs, caches, or experiment results.
- Do not implement hypothetical safeguards for risks that have not been demonstrated to matter.
- Do not introduce additional abstraction layers, adapters, wrappers, registries, or configuration systems when a direct implementation is sufficient.
- Do not create migration utilities merely to accommodate a newly invented internal format.

### Reuse existing conventions

- Inspect existing implementations before designing new components.
- Reuse existing data formats, cache layouts, configuration conventions, and utility functions wherever possible.
- Do not introduce a second implementation or incompatible protocol for functionality that already exists in the codebase.
- Treat existing working implementations as the default source of truth unless there is a demonstrated defect.

### Keep scientific validation separate from artifact integrity

- Prioritize validating actual scientific inputs and outputs, numerical correctness, experimental controls, and model behavior.
- Use direct semantic validation rather than redundant file-level integrity mechanisms wherever possible.
- Record only the metadata necessary to reproduce, interpret, or resume an experiment.

### Minimize changes and maintenance costs

- Make the smallest coherent change that solves the actual problem.
- Prefer deleting unnecessary complexity over adding compatibility layers around it.
- Do not silently change scientific settings to satisfy infrastructure constraints.
- Before introducing a new persistent file format, protocol, dependency, or subsystem, explain the concrete problem it solves and obtain approval.
- If an implementation can be made simpler without sacrificing required correctness, choose the simpler implementation.
- Architectural complexity must be justified by a concrete requirement, not hypothetical future risks.
- Never use a global code or artifact hash as a cache invalidation mechanism for independent services.
- Cache invalidation must be as granular as reasonably possible and reflect changes in computational semantics.
- Do not confuse auditability with scientific correctness.
- Prefer removing unnecessary mechanisms over making them optional or configurable.
- Existing complexity is not a justification for preserving complexity.
