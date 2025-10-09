The roadmap highlights planned language milestones beyond Bloch v1.0.0.

## v1.1.0 — Class System Foundations

- Introduce user-defined classes with constructor/destructor semantics backed by the managed memory design in [Managed Memory Model](https://github.com/bloch-labs/bloch/wiki/Managed-Memory-Model).
- Extend the parser, type system, and runtime to handle heap-allocated objects while preserving `@tracked` guarantees for quantum data.
- Add developer tooling for class debugging (pretty-printers, AST visitors) and grow the test matrix with object-oriented scenarios.

## v1.2.0 — Standard Library Expansion

- Ship a curated set of classical helpers (math functions, array utilities) implemented in Bloch for portability.
- Provide quantum convenience routines (bell-state builders, simple algorithms) that demonstrate best practices.
- Document the library thoroughly in the user guide and add semantic/runtime coverage to guard against regressions.

## v1.3.0 — Native Quantum Error Correction

- Integrate primitive error-correction constructs (stabiliser measurement helpers, syndrome tracking) directly into the runtime.
- Expand `QasmSimulator` with noise modelling hooks so error-correction routines can be exercised locally.
- Coordinate with backend adapters to surface hardware-specific capabilities once available.

## Ongoing

- Continue tightening diagnostics across the front end.
- Maintain CI coverage and release automation as the codebase grows.
- Improve simulator performance
- Keep developer and user documentation in sync with each milestone so newcomers ramp quickly.

Contributors interested in roadmap items should start in [Upcoming Features](https://github.com/bloch-labs/bloch/wiki/Upcoming) to review active design notes, then coordinate via GitHub issues before implementation.
