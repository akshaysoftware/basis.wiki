The AST defines the in-memory representation of Bloch programs. Nodes are simple `struct`s with public fields so the parser can populate them without setters, and each node participates in a classic visitor pattern implemented across the semantic analyser and runtime.

## Visitors

Each node implements `void accept(ASTVisitor& visitor)`. The visitor interface declares a `visit` overload for every concrete node, allowing the semantic analyser (`SemanticAnalyser`) and runtime interpreter (`RuntimeEvaluator`) to walk the tree without runtime type information (RTTI) at each call site.

## Ownership

The tree uses `std::unique_ptr` throughout. Parents exclusively own their children, guaranteeing predictable destruction and avoiding accidental sharing between scopes. Helper functions such as `Parser::cloneType` allocate fresh nodes when constructs (like multi-qubit declarations) need to replicate subtrees.

## Extending the AST

1. Declare the new node struct in `ast.hpp` and add an entry to `ASTVisitor`.
2. Provide the inline `accept` definition alongside the other nodes.
3. Update `SemanticAnalyser` and `RuntimeEvaluator` with corresponding `visit` implementations.
4. Add unit or integration tests that cover both valid and invalid usage of the new construct.

The visitor-based structure keeps the surface small and predictable, which is especially helpful while new language features are being prototyped.
