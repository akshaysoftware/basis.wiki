The lexer converts raw `.bloch` UTF-8 source into a flat sequence of `Token` values.

## Responsibilities

- Classify keywords, identifiers, literals, operators, and annotations.
- Skip whitespace and `//` comments.
- Surface lexical errors via `BlochError` exceptions.
- Track line/column offsets for diagnostics.

## Implementation Notes

```cpp
std::vector<Token> Lexer::tokenize();
```

`tokenize` loops using `while (m_position < m_source.size())`, dispatching into `scanToken`. Convenience helpers specialise numbers, identifiers, strings, and characters. The main helpers are

| Helper | What it handles |
|--------|-----------------|
| `scanNumber()` | `int`, `float` and `bit` literals |
| `scanIdentifierOrKeyword()` | Identifiers and keywords |
| `scanChar()` | `char` literals |
| `scanString()` | `string` literals |

> **Source:** `src/bloch/lexer/lexer.cpp`

### Token Structure

`Token` lives in `token.hpp` and contains `type`, `value` (the raw lexeme), and 1-based `line`/`column`. The `TokenType` enum covers primitives, control-flow keywords, annotations (`@quantum`, `@tracked`), punctuation, operators, and literals.

### Error Handling

`reportError` throws `BlochError(ErrorCategory::Lexical, line, column, message)`. The CLI catches the exception and prints the diagnostic before exiting.

### Extending the Lexer

1. Add a new `TokenType` entry in `token.hpp`.
2. Teach `scanToken` (or a helper) how to recognise the new lexeme.
3. Update the keyword table in `scanIdentifierOrKeyword` if it should be reserved.
4. Adjust parser/semantic logic to consume the new token.

### Testing

Lexer coverage lives in `tests/test_lexer.cpp`. The tests tokenise representative snippets and assert token sequences plus error paths. Run them with `ctest -R bloch_tests` or execute the `bloch_tests` binary directly.
