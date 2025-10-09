Semantic analysis relies on a compact `ValueType` enum and a scoped symbol table to validate declarations, expressions, and annotation rules.

## `ValueType`

Defined in `type_system.hpp`:

```cpp
enum class ValueType {
    Int,
    Float,
    String,
    Char,
    Qubit,
    Bit,
    Void,
    Unknown
};
```

Helpers `typeFromString` and `typeToString` map between source-level names and enum values. Arrays are represented explicitly in the AST via `ArrayType`; the analyser inspects the element type to decide whether an array declaration is valid (for example, only `qubit[]` may be annotated with `@tracked`).

## Symbol Table

```cpp
struct SymbolInfo {
    bool isFinal = false;
    ValueType type = ValueType::Unknown;
};
```

`SymbolTable` maintains a stack of `unordered_map<std::string, SymbolInfo>` instances. Blocks push a new scope on entry and pop on exit. Lookups walk from innermost to outer scopes, mirroring lexical scoping. The analyser uses this structure to detect redeclarations, enforce `final` immutability, and retrieve types during inference.

## Type Inference Helpers

`SemanticAnalyser::inferType(Expression*)` performs a best-effort inference for expressions when both operands or literals expose information (e.g., numeric arithmetic, comparisons, logical operations, `measure`). The result feeds diagnostics such as “initializer expected `bit` but got `int`”. Unknowns propagate when inference is ambiguous so the analyser can defer to runtime checks.

## Working with Arrays

`ArrayType` carries the element type and an optional fixed size. The analyser ensures:

- Only primitives (int/float/string/char/bit/qubit) may appear as element types.
- Fixed-size arrays respect their declared size when initialised with literals.
- `qubit[]` declarations cannot have an initializer; qubits are allocated lazily by the runtime.

## Extending the Type System

To add a new primitive:

1. Extend the `ValueType` enum and update `typeFromString`/`typeToString`.
2. Adjust the lexer keyword table so the type parses correctly.
3. Teach the parser and runtime how to construct and manipulate the new type.
4. Update semantic checks and tests to cover the new rules.

Keeping the type system compact keeps semantic analysis fast while still providing specific, actionable diagnostics.
