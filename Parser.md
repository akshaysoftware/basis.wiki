The parser consumes the token stream produced by the lexer and builds an AST rooted at `Program`. It is a recursive-descent parser.

## Responsibilities

- Distinguish between top-level functions and statements, pushing multi-declarations into a staging queue so each declaration becomes its own AST node.
- Enforce the Bloch grammar rules such as annotation placement, multi-qubit declarations, and `@tracked` usage.
- Apply operator precedence using recursive descent.
- Surface syntax errors as `BlochError` instances with `ErrorCategory::Parse` so users have precise diagnostics.

## Grammar sketch

```mermaid
graph TD
    Program -->|functions| FunctionDecl
    Program -->|statements| Statement
    Statement --> VarDecl
    Statement --> Block
    Statement --> If
    Statement --> For
    Statement --> While
    Statement --> Return
    Statement --> Echo
    Statement --> Reset
    Statement --> Measure
    Statement --> ExprStmt
```

## Recursive descent chain
```mermaid
flowchart TD
    ExprStmt --> Assignment
    Assignment --> LogicalOr
    LogicalOr --> LogicalAnd --> BitwiseOr --> BitwiseXor --> BitwiseAnd --> Equality --> Comparison --> Additive --> Multiplicative --> Unary --> Call --> Primary
```

## Control flow entry points

- `parse()` loops until `TokenType::Eof`, dispatching to `parseFunction` when it sees a token with `TokenType::Function`, otherwise treating the token as a statement.
- `parseFunction()` records any annotations e.g. `@quantum`, function name, parameter list, return type, and delegates to `parseBlock()` for the body.
- `parseVariableDeclaration()` handles annotations e.g. `@tracked`, optional initialisers, and comma-separated qubit declarations by staging extra statements in `m_extraStatements`.
- `parseAssignmentExpression()` detects `=` after an identifier or index expression, converting it into an `AssignmentExpression`; otherwise it falls back to `parseLogicalOr()` and performs recursive descent.

## Error handling strategy
Errors stop program execution immediately; the CLI catches them and prints contextual snippets. Keep messages action-oriented (e.g., “Expected ';' after expression”).

## Extension checklist

1. **Add grammar production** – implement a `parse*` method following existing patterns, wiring it into the appropriate precedence tier or statement switch.
2. **Update AST nodes** – create or extend the relevant AST node.
3. **Adjust annotations** – extend `parseAnnotations` and `parseAnnotation` when introducing new `@` tags and ensure validation occurs in semantics if it depends on context (e.g., `@quantum` is only allowed before a function, this is validated in semantic analysis).
4. **Flush multi-declarations** – if your new syntax can expand into multiple statements, push additional nodes into `m_extraStatements` and call `flushExtraStatements` after parsing the parent construct.
5. **Tests** – add positive/negative coverage in `tests/test_parser.cpp` mirroring the new grammar shape.
6. **Downstream passes** – update semantic analysis and runtime once the parser emits the new AST forms.