The runtime executes the semantically validated AST. It evaluates classical control flow, orchestrates quantum operations via the built-in simulator, and collects measurement data for `@tracked` qubits.

## RuntimeEvaluator
`RuntimeEvaluator::execute(Program& program)` registers all functions, calls `main()` if present, and walks the AST. Runtime values are represented by the `Value` struct, which stores the active type and the associated payload (scalars or vectors for arrays).

## Classical Environment

- Each scope pushes an environment frame (`std::unordered_map<std::string, VarEntry>`).
- `VarEntry` tracks the current `Value`, whether it was declared with `@tracked`, and whether it has been initialised.
- `final` enforcement happens during semantic analysis; the runtime trusts those checks and focuses on execution.

## Quantum State Handling

`RuntimeEvaluator` owns a `QasmSimulator` instance. When a qubit is declared the evaluator requests an index via `allocateTrackedQubit`, stores it in `Value`, and keeps bookkeeping metadata (`name`, `measured` flags). Gate visitors translate function calls such as `h(q)` or `cx(a, b)` into simulator operations and append their QASM equivalents to the log.

`measure` expressions and statements fetch the latest simulator result, update classical storage, and mark the qubit as measured. `reset` requests the simulator to return the qubit to `|0⟩` and clears measurement flags so the qubit can be reused.

## `@tracked` Aggregation

When a scope exits, any tracked qubit or qubit array is summarised:

- Single qubits contribute `"qubit <name>" -> {"0": count, "1": count}`.
- Arrays contribute `"qubit[] <name>" -> {"00": count, "11": count, …}` depending on the measured bitstring.

The CLI reads `RuntimeEvaluator::trackedCounts()` after multi-shot runs to print histograms. Qubits that were never measured report `?` so missing data is obvious.

## Echo

`echo(expr)` buffers classical output so diagnostics from the front-end or runtime appear first. After execution (and optional warnings about unmeasured qubits) the buffer flushes to stdout. When `--echo=none` is selected the evaluator simply discards these messages.

## QasmSimulator

`src/bloch/runtime/qasm_simulator.cpp` implements a lightweight ideal statevector simulator which:

- Allocates qubits sequentially.
- Provides single-qubit gates (`h`, `x`, `y`, `z`, `rx`, `ry`, `rz`) and `cx`.
- Tracks measurement results and writes a textual OpenQASM trace (`getQasm()`), which the CLI persists to `<input>.qasm` when requested.

## Testing

Runtime behaviour is asserted in `tests/test_runtime.cpp` and `tests/test_integration.cpp`. These verify gate dispatch, measurement semantics, tracked aggregation, and CLI options such as `--shots`.
