This guide takes a new contributor from a fresh checkout to a passing build. It assumes a basic familiarity with CMake-based C++ projects but highlights the Bloch specific steps and tooling.

## 1. Environment Setup

### Required Toolchain

| Dependency | Minimum Version | Notes |
|------------|-----------------|-------|
| CMake | 3.16 | Used to configure all supported generators. |
| C++ Compiler | GCC 10 / Clang 10 / MSVC 19.28 | Must support C++20. |
| Git | Latest | Required for version detection and subdirectory builds. |

Optional:

- `clang-format-14` (or set `CLANG_FORMAT`) for formatting checks.
- VS Code, CLion, or another CMake-aware IDE.

### Fetch & Configure

```bash
git clone https://github.com/bloch-labs/bloch.git
cd bloch
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
```

Switch `Debug` to `Release` when you need optimised binaries; both configurations treat build warnings as errors.

### Build & Test

```bash
cmake --build build --target bloch --parallel
cmake --build build --target bloch_tests --parallel
ctest --test-dir build --output-on-failure
```

The CLI binary lands at `build/bin/bloch`. The test runner (`bloch_tests`) exercises the lexer, parser, semantics, runtime, and integration paths via the lightweight harness in `tests/test_framework.hpp`.

### Format Checks

```bash
scripts/format.sh --check   # verify formatting
scripts/format.sh           # run the formatter
```

CI uses the same script, so keeping it green locally avoids churn.

## 2. Repository Layout

```text
bloch/
├─ examples/
├─ src/
│  └─ bloch/
│     ├─ ast/
│     ├─ error/
│     ├─ lexer/
│     ├─ parser/
|     ├─ runtime/
│     └─ semantics/
└─ tests/
```

`src/main.cpp` wires the compilation stages and CLI options. `examples/` contains runnable `.bloch` programs that double as integration regression tests.

## 3. Running the CLI

```bash
./build/bin/bloch examples/02_bell_state.bloch
```

Key flags:

- `--emit-qasm` writes the generated OpenQASM to the terminal (alongside generation of `.qasm` file).
- `--shots=<N>` repeats execution, aggregating `@tracked` qubit counts.
- `--echo=all|none` overrides the default echo suppression used with multi-shot runs.
- `--help` provide usage details
- `--version` provided the compiled version string.

By default a single-shot run prints `echo()` output immediately; multi-shot runs buffer output and emit a histogram for tracked qubits when the program exits.

## 4. Development Workflow

1. Branch from `develop` using the `type/issue` convention (e.g., `feat/142`).
2. Make focused commits that follow **Conventional Commit** formatting (`bugfix(parser): handle empty blocks`).
3. Run `scripts/format.sh`, build, and execute `ctest` before pushing.
4. Open a PR against `develop`; CI re-runs formatting, build, tests, and CodeQL.
5. Address review feedback and keep the branch rebased/merged onto `develop` to stay compatible with release automation.

## 5. Next Steps

- Read the [Architecture Overview](https://github.com/bloch-labs/bloch/wiki/Architecture) for the full pipeline.
- Dive into [Component Guides](https://github.com/bloch-labs/bloch/wiki/Components) for subsystem internals.
- Check the [Roadmap](https://github.com/bloch-labs/bloch/wiki/Roadmap) and [Upcoming Designs](https://github.com/bloch-labs/bloch/wiki/Upcoming) if you plan to work on future-facing features.
