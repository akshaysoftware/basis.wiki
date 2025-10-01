# Bloch Developer Wiki


Welcome to the Bloch language developer wiki! 

This is the technical companion to the public user documentation at https://docs.bloch-labs.com/bloch.

It walks through the entire Bloch codebase, from tokenising source `.bloch` files to the interpreter and ideal quantum simulator, helping you to navigate and extend the codebase confidently.

## Start here
If you’re new to the repo: read **Architecture** and **Development Setup & Contribution Flow**, build locally, and run the test suite.

Once you pick up an issue you can refer back to the pages below to understand how each component of the system works.

## Quick navigation

- **Architecture** – high-level pipeline, CLI responsibilities, and source tree layout.
- **Development Setup & Contribution Flow** – toolchains, build/test commands, and a checklist-style PR walkthrough.
- **Lexer Deep Dive** – how the scanner classifies tokens and records diagnostics.
- **Parser Deep Dive** – recursive-descent strategy, grammar layering, and statement lowering.
- **Abstract Syntax Tree** – node layout and the visitor pattern used by later stages.
- **Semantic Analysis** – scopes, type rules, and contract enforcement.
- **Code Generation** – classical C++ emission and OpenQASM for `@quantum` functions.
- **Runtime** – execution model, host/quantum boundary, and gate dispatch.
- **Simulator** – statevector ops, measurement, and determinism policies.
- **Diagnostics** – error codes, spans, fix-its, and pretty printers.
- **CLI & Tooling** – commands, flags (e.g., `--shots`), logging, and exit codes.
- **Standard Library** – packages (`bloch.gates`, `bloch.math`, `bloch.qec`) and versioning.

Each page embeds Mermaid diagrams, code excerpts, and permalinks to implementation files.

## How to contribute

Before opening a PR:
1. Follow **Development Setup & Contribution Flow** and run formatters/linters/tests.
2. Update relevant wiki pages when you modify compiler/runtime/simulator behavior.
3. Link your PR to any related ADRs or issues.

Found a gap or inconsistency? Open an issue!