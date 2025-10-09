`SemanticAnalyser` validates the AST before execution. It enforces scoping rules, checks type compatibility, and applies quantum-specific constraints so the runtime can assume well-formed input.

## Entry Point

```cpp
void SemanticAnalyser::analyse(Program& program);
```

`analyse` seeds the global scope, records function declarations, and visits every node via the `ASTVisitor` interface. Errors raise `BlochError(ErrorCategory::Semantic, line, column, message)`.

> **Source:** `src/bloch/semantics/semantic_analyser.cpp`

## Scope & Symbols

`SymbolTable` carries `isFinal` and `ValueType` metadata for each identifier. The analyser pushes scopes for blocks, loops, and functions, mirroring the language's lexical scoping. Redeclarations in the same scope are rejected, while shadowing in nested scopes is allowed.

## Type Rules

- Variable declarations must match their initialiser's type. Helpful diagnostics highlight common mistakes (e.g., `bit` literals must be `0b`/`1b`, floats require an `f` suffix).
- `final` variables cannot be reassigned or mutated via postfix operators; attempting to do so triggers an error.
- Assignment targets must exist, respect `final`, and cannot receive the result of a `void` function.
- Function return statements must either return a value matching the declared type or omit the value when returning `void`. Non-void functions must return on all paths.
- `@quantum` functions may only return `void` or `bit` to prevent accidental leakage of quantum state via classical types.

## Annotations

- `@quantum` is valid on functions only. The analyser records the flag on the `FunctionDeclaration` and applies the return-type restriction above.
- `@tracked` is valid on `qubit` or `qubit[]` declarations. The analyser sets `VariableDeclaration::isTracked` so the runtime can aggregate measurements. Applying `@tracked` to other types produces an error.

## Built-in Gates & Calls

Function declarations are registered in `m_functionInfo`. When visiting a `CallExpression`, the analyser:

1. Confirms the callee is declared (user function or built-in gate from `built_ins.cpp`).
2. Verifies the argument count.
3. Uses `inferType` to check argument types against the callee signature when possible.

This ensures incorrect gate usage (wrong arity or types) is caught before runtime.

## Expressions

The analyser traverses expressions to trigger nested checks and to populate inferred types for diagnostics. Special cases:

- Postfix `++`/`--` are limited to declared `int` variables.
- `measure expr` and `MeasureStatement` ensure their operand is a qubit when it resolves to a variable name.
- Array indexing validates that the index expression is non-negative when the parser statically detects a negative literal.

## Interaction with Runtime

After analysis the interpreter can assume:

- All identifiers are declared and typed.
- `@tracked` metadata is available on qubit declarations.
- Function signatures (including return types) are cached for runtime lookup.

This contract keeps the runtime lean.

## Testing

`tests/test_semantics.cpp` exercises both success cases and detailed failure messages. Integration tests in `tests/test_integration.cpp` cover end-to-end scenarios (e.g., measurement pipelines, tracked qubits) to ensure semantic checks line up with runtime behaviour.
