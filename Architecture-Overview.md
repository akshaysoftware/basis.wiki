Bloch is a staged interpreter. Source code flows through a classic front-end pipeline before being executed directly against the built-in ideal statevector simulator. The flow of data through the system is broadly as follows

```mermaid
flowchart LR
    Source[.bloch source file] --> Lexer
    Lexer --> Parser
    Parser --> AST[Program AST]
    AST --> Semantics
    Semantics --> Runtime
    Runtime --> Simulator[QuantumExecutor]
```

## Design Principles

1. **Single Source of Truth:** The AST defined in `src/bloch/ast/ast.hpp` is reused by the semantic analyser and runtime evaluator; there is no secondary IR in v1.0.0.
2. **Diagnostics First:** All front-end stages throw `BlochError` with line/column metadata. The CLI stops program execution and surfaces these messages so issues are obvious.
3. **Interpreter-First:** `RuntimeEvaluator` executes the validated AST and records an OpenQASM log via `QasmSimulator`. Hardware adapters will build on the same evaluator entry points.
4. **Annotation-Driven Rules:** Function-level `@quantum` and `qubit` declaration-level `@tracked` annotations are parsed into dedicated nodes so the analyser can enforce quantum-specific constraints.

## Module Responsibilities

| Layer | Responsibility | Location |
|-------|----------------|----------|
| Lexer | Tokenises UTF-8 source. | `src/bloch/lexer/` |
| Parser | Builds the AST using a recursive-descent parser. | `src/bloch/parser/` |
| Semantic Analysis | Resolves names, checks types, applies annotation rules, and records function signatures. | `src/bloch/semantics/` |
| Runtime | Interprets the AST, manages classical memory, tracks qubits, and calls the simulator. | `src/bloch/runtime/` |
| Simulator | Handles quantum operations, records the OpenQASM output log. | `src/bloch/runtime/` |
| CLI | Glues the stages together, handles flags (`--shots`, `--emit-qasm`, etc.), and prints diagnostics. | `src/main.cpp` |

## Execution Flow

1. **CLI Entry:** `main.cpp` validates CLI arguments, loads the file, and wires the stages in order.
2. **Tokenisation:** `bloch::Lexer` scans characters into `Token` values (`token.hpp`) while skipping whitespace and `//` comments (only single-line in v1.0.0).
3. **Parsing:** `bloch::Parser` consumes tokens to build a `Program` AST.
4. **Semantic Checks:** `bloch::SemanticAnalyser` walks the AST using the visitor interface, enforcing scope rules, type compatibility, `final` immutability, and quantum annotation restrictions.
5. **Execution:** `bloch::RuntimeEvaluator` interprets the AST, allocating qubits on demand, invoking quantum operations via the simulator, and routing measurements to classical memory.
6. **Reporting:** When `--shots` is used the runtime aggregates `@tracked` qubit measurements into histograms and writes the QASM transcript alongside the source file.
