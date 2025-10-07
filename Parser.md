The parser consumes the token stream from the lexer and constructs a `Program` AST. It is a recursive-descent parser whose structure mirrors the language grammar so diagnostics can reference exact constructs.

## Core Structure
The `parse()` method alternates between function declarations and top-level statements until it reaches the explicit EOF token appended by the lexer. Multi-qubit declarations such as `qubit a, b, c;` are expanded through `m_extraStatements` so later passes receive independent `VariableDeclaration` nodes.

### Grammar Snapshot

```ebnf
program        ::= (functionDecl | statement)* EOF ;

functionDecl   ::= annotations? "function" IDENTIFIER
                    "(" parameterList? ")"
                    "->" type block ;

statement      ::= block
                 | "final"? annotations? type IDENTIFIER ("=" expression)? ("," IDENTIFIER)* ";"
                 | "return" expression? ";"
                 | "if" "(" expression ")" block ("else" block)?
                 | "for" "(" forInit? ";" expression ";" expression ")" block
                 | "while" "(" expression ")" block
                 | "echo" "(" expression ")" ";"
                 | "reset" expression ";"
                 | "measure" expression ";"
                 | IDENTIFIER "=" expression ";"
                 | expression ";" ;
```

Expressions follow the usual precedence ladder (`||`, `&&`, bitwise, equality, comparison, additive, multiplicative, unary, postfix). Array indexing (`array[index]`), postfix increment/decrement, and inline `measure expr` expressions reuse the same machinery.

### Annotations

`parseAnnotation` recognises `@quantum` (on functions) and `@tracked` (on `qubit` variables). Invalid annotations throw a parse error immediately so the AST only contains supported values.

### Error Handling

`expect(token, message)` is used when we need to check the next `Token`. It throws `BlochError(ErrorCategory::Parse, line, column, message)` when the anticipated token is missing.

### Extending the Grammar

1. Add any required tokens.
2. Declare the AST node in `ast.hpp`.
3. Add a `parse*` helper that produces the node.
4. Wire it into the appropriate precedence level or statement branch.
5. Update the semantic analyser and runtime visitors.

### Tests

Parser behaviour is covered by `tests/test_parser.cpp` and the integration suite in `tests/test_integration.cpp`. Tests assert AST shapes via helper visitors and validate that invalid programs produce the expected diagnostics.
