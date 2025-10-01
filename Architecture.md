Bloch is a staged compiler and interpreter. The CLI accepts a `.bloch` source file, converts it into tokens, builds an abstract syntax tree (AST), validates semantics, and is executed by a runtime interpreter. Quantum operations are executed by making calls to the ideal quantum simulator that also emits OpenQASM 2.0. 
```mermaid
graph LR
    CLI[CLI entry point<br/>src/main.cpp] --> Lex[Lexer<br/>src/bloch/lexer]
    Lex --> Parse[Parser<br/>src/bloch/parser]
    Parse --> AST[AST nodes<br/>src/bloch/ast]
    AST --> Sem[Semantic analyser<br/>src/bloch/semantics]
    Sem --> Eval[Runtime evaluator<br/>src/bloch/runtime]
    Eval --> Sim[Statevector simulator<br/>src/bloch/runtime]
    Sim --> QASM[OpenQASM log]
```

## Stage responsibilities

| Stage | Inputs | Outputs | Key files |
| ----- | ------ | ------- | --------- |
| [Lexer](url) | Raw source string from `.bloch` file | `std::vector<Token>` | `src/bloch/lexer/`.|
| Parser | Token stream | AST rooted at `Program` | `src/bloch/parser/`.|
| AST | N/A (data model) | Node definitions, hierarchy and visitor contracts | `src/bloch/ast/ast.hpp`.|
| Semantic analyser | AST | Decorated AST, symbol tables, typed literals | `src/bloch/semantics/`.|
| Runtime | Decorated AST | Program execution, tracked results, QASM log | `src/bloch/runtime/`.|
| Simulator | Called via Runtime | Updated statevector, measurement outcomes | `src/bloch/runtime/qasm_simulator.cpp`.|

## Cross-cutting concerns
- **Visitors** – The AST exposes a visitor interface used by the semantic analyser and runtime evaluator to avoid duplicate tree walking logic.
- **OpenQASM emission** – The runtime calls the simulator which updates the statevectors of the qubits and also appends OpenQASM 2.0 instructions while executing quantum operations. The CLI writes this log to a `.qasm` file and optionally prints it when `--emit-qasm` is provided.

## When to touch each stage

| You are... | Start here |
| -----------| ---------- |
| Adding a new keyword or literal | Update the lexer, then adjust parser and semantics. See the Lexer and Parser pages for extension checklists.|
| Extending syntax (loops, statements) | Modify parser productions and AST nodes, then teach semantics/runtime to handle new constructs.|