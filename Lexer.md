# Lexer

The lexer performs a single forward scan over the input source string and produces a flat `std::vector<Token>` for the parser. It skips whitespace/comments (`\\` in Bloch), normalises tokens, and throws a `BlochError` when it encounters malformed literals, such as forgetting the `f` or `b` suffixes from `float` and `bit` literals.

## Responsibilities

- Consume UTF-8 text as bytes and classify characters into keywords, identifiers, literals, punctuation, and annotations.
- Track the current line and column for every token so downstream diagnostics can be precise.
- Normalise number/bit/string/char literals (e.g., enforce `f` and `b` suffixes for `float` and `bit` literals) while preserving the original token in `Token::value`.
- Detect unknown characters early and categorise them as `TokenType::Unknown` after reporting an error for tooling visibility.

## Control flow

```mermaid
flowchart TD
    start[Start of source] --> trivia[skipWhitespace]
    trivia --> check{End of input?}
    check -- no --> token[scanToken]
    token --> classify{Leading char}
    classify -->|digit| number[scanNumber]
    classify -->|alpha/_| ident[scanIdentifierOrKeyword]
    classify -->|quote| string[scanString / scanChar]
    classify -->|operator| punct[makeToken]
    number --> append[push token]
    ident --> append
    string --> append
    punct --> append
    append --> trivia
    check -- yes --> eof[push EOF token]
```

## Key functions

```cpp
Token Lexer::scanToken() {
    char c = advance();
    if (std::isdigit(static_cast<unsigned char>(c)))
        return scanNumber();
    if (std::isalpha(static_cast<unsigned char>(c)) || c == '_')
        return scanIdentifierOrKeyword();
    // fall through to operator switch ...
}
```

- `scanNumber` distinguishes integers, floats, and bit literals via suffixes, throwing a `BlochError` on malformed `float` and `bit` literals.
- `scanIdentifierOrKeyword` maps input to `TokenType` via the keyword table. If the input has no matches in the keyword table then it has a `TokenType` of `Identifier`.
- `skipWhitespace` removes spaces, tabs, newlines, and `//` comments while updating line/column counters.

## Extension checklist

1. **New keyword/annotation** – add an entry to the keyword table in `scanIdentifierOrKeyword`, extend `TokenType`, and update parser/semantics to understand the new construct.
2. **New literal form** – extend `scanNumber` or add a new scanning helper. Ensure you throw `BlochError` with `ErrorCategory::Lexical` for invalid formats.
3. **Diagnostics messaging** – prefer specific error messages; follow the pattern in `reportError` so callers get consistent `line`/`column` data.
4. **Tests** – update or add cases in `tests/test_lexer.cpp`, covering both valid tokens and expected `BlochError` throws.

## Debugging tips

- Use `Lexer lexer(src); lexer.tokenize();` in a debugger to step through state updates for tricky inputs.
- When adding tokens, rerun the parser tests. Unknown tokens often cascade into parser failures, so catching them at the lexer level reduces noise.
- Keep the keyword map alphabetical to make diffs reviewable.

After the lexer passes, the parser can assume a clean stream of tokens and focus purely on syntax.