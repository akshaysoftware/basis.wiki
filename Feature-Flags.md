Bloch uses compile-time feature flags to stage work-in-progress functionality while keeping the default build stable. Every feature flag has:

- a human-readable identifier such as `BLOCH_CLASS_SYSTEM`
- a preprocessor macro exposed as `BLOCH_FEATURE_<IDENTIFIER>`
- a CMake option with the same `BLOCH_FEATURE_<IDENTIFIER>` name that toggles the macro

## Available feature flags

| Identifier             | CMake option                            | Default | Notes                                               |
|------------------------|-----------------------------------------|---------|-----------------------------------------------------|
| `BLOCH_CLASS_SYSTEM`   | `-DBLOCH_FEATURE_BLOCH_CLASS_SYSTEM=ON` | Off     | Enables v1.1.0 Bloch class syntax.                  |

To see which flags are baked into a particular build at runtime:

```c++
#include "bloch/feature_flags.hpp"

for (auto flag : bloch::feature_flags::enabled_flags()) {
    std::cout << "Enabled: " << flag << '\n';
}
```

## Using feature flags in code

### Compile-time guards

Use `BLOCH_FEATURE_ENABLED(<IDENTIFIER>)` in preprocessor conditionals to include or exclude code at compile time:

```c++
#if BLOCH_FEATURE_ENABLED(BLOCH_CLASS_SYSTEM)
    emitClassSyntax(node);
#endif
```

The helper always resolves to `0` or `1`, even when a flag is not explicitly enabled, so it is safe to use without additional `#ifdef` checks.

### Runtime checks

When a decision must be made during execution, prefer `BLOCH_FEATURE_IS_ENABLED("<IDENTIFIER>")` or the accompanying functions:

```c++
if (BLOCH_FEATURE_IS_ENABLED("BLOCH_CLASS_SYSTEM")) {
    handleClassDefinition(astNode);
}

if (!bloch::feature_flags::is_known(userRequestedFlag)) {
    throw std::invalid_argument("Unknown feature flag: " + userRequestedFlag);
}
```

Runtime helpers exposed in `bloch::feature_flags`:

- `is_enabled(std::string_view)` – constant-time lookup for a single flag.
- `enabled_flags()` / `disabled_flags()` – enumerate active or inactive flags.
- `defined_flags()` – returns a span of every flag and its current state.
- `enabled_flag_count()` / `flag_count()` – convenience counters for diagnostics.

These APIs allow command-line tooling or configuration files to query the build and branch behaviour accordingly.

## Toggling and building feature flagged code

- Initial configuration: `cmake -S . -B build -DBLOCH_FEATURE_BLOCH_CLASS_SYSTEM=ON`
- Reconfigure to toggle multiple flags: `cmake -S . -B build -DBLOCH_FEATURE_FOO=ON -DBLOCH_FEATURE_BAR=ON`
- Build after configuring: `cmake --build build`
- The CMake configure step prints `Bloch feature flags enabled: ...` so you can confirm which toggles are active in your binary.
- At runtime you can double-check with `bloch::feature_flags::enabled_flags()` and surface the list in logs or diagnostics.

## Adding a new feature flag

1. **Register the flag with the build system.** Add the identifier to `BLOCH_AVAILABLE_FEATURE_FLAGS` in `src/CMakeLists.txt`. CMake will automatically expose a `-DBLOCH_FEATURE_<IDENTIFIER>=ON` option and forward the macro to all Bloch targets.
2. **Expose the flag in the header.** In `src/bloch/feature_flags.hpp`, add a `constexpr` identifier string, provide a `#ifndef BLOCH_FEATURE_<IDENTIFIER>` fallback in the “Compilation defaults” block, and register the flag inside the `detail::registry` array. This keeps compile-time, runtime, and introspection helpers in sync even when the macro is undefined.
3. **Document the behaviour.** Update this page with a short description so other developers know how to exercise the feature.
4. **Use the helpers in code.** Guard experimental code paths with `BLOCH_FEATURE_ENABLED` for compile-time protection, or the runtime helpers when decisions depend on user input.

Following this process ensures every feature flag can be toggled reliably in builds, introspected in diagnostics, and described for other contributors working in parallel.
