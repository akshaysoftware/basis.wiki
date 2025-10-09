Support tooling keeps the Bloch project reproducible across platforms and aligns with the CI workflows in `.github/workflows/`.

## Command-Line Interface

`src/main.cpp` implements the `bloch` CLI with manual flag parsing. Available flags are:

- `--help`
- `--version`
- `--emit-qasm`
- `--shots=<N>` (positive integers only)
- `--echo=all` / `--echo=none`

Any remaining argument is treated as the path to the `.bloch` file. The CLI handles file I/O, invokes the lexer/parser/semantic passes, and prints diagnostics.

## Scripts

Located under `scripts/`:

- `format.sh` — formats or checks C/C++ sources using `clang-format-14` (CI runs `format.sh --check`).
- `install.sh` — fetches a packaged release tarball for Linux/macOS and installs the `bloch` binary.
- `tag.sh` — convenience wrapper for creating annotated release candidate tags.
- `ci/extract_release_notes.py` — used by release workflows to pull changelog entries.

## Testing Infrastructure

The test harness in `tests/test_framework.hpp` powers all unit tests. `tests/test_main.cpp` registers suites for the lexer, parser, AST, semantics, runtime, and integrations. Build the tests with `cmake --build build --target bloch_tests` and run them via `ctest` or `./build/bin/bloch_tests`.

## IDE Support

- **VS Code:** Use the CMake Tools extension and install the Bloch syntax highlighter (`bloch-labs/bloch-vscode`) for `.bloch` files.
- **CLion / Visual Studio:** Open the generated CMake project; completion and navigation work out of the box thanks to exported compile commands.

## Release Helpers

Release automation relies on Release Please plus the workflows in `.github/workflows/`:

- `pr-checks.yaml` runs formatting, build, and unit tests on PRs targeting `develop` or release branches.
- `static-analysis.yaml` drives CodeQL analysis on a schedule and on PRs.
- `release-branching.yaml`, `release-candidate.yaml`, and `release-publish.yaml` handle branch promotion, RC tagging, and final artefact publication.

Keep these behaviours in mind when adding tooling so scripts integrate cleanly with CI.
