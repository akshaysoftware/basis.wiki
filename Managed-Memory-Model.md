This page highlights an active design proposal for implementing a managed memory model and runtime ownership protocol.

## Current Behaviour and Constraints
- **Stack-oriented execution:** Today Bloch evaluates functions within an interpreter that allocates locals in contiguous stack frames. Classical scalars, fixed-size arrays, and quantum handles live entirely in stack slots and are reclaimed on function exit. There is no persistent heap object model and no class system yet.
- **Tracked quantum data:** `@tracked` arrays for qubits ensure unique ownership so quantum state cannot be aliased inadvertently. The interpreter enforces this with compile-time type checking plus runtime tracking of active qubits.

These constraints work for pure functional kernels but will not scale once Bloch introduces user-defined classes, long-lived objects, or richer host interactions. A first-class memory model is required so values can outlive stack frames while preserving deterministic behaviour for quantum data.

## Goals for the Managed Runtime
1. **Uniform object semantics:** Provide a heap-allocated representation for class instances, closures, and dynamically sized aggregates.
2. **Deterministic quantum lifetime:** Keep quantum resources opt-in linear, ensuring they cannot be duplicated or implicitly collected.
3. **Safe interoperability:** Allow native extensions to hand objects to Bloch code without leaking or double-freeing.
4. **Custom lifecycle hooks:** Support user-defined cleanup for host-backed resources while keeping the core garbage collector simple.
5. **Predictable performance:** Bias towards incremental collection with bounded pauses suitable for interactive workloads.

## Proposed Object Representation
- **Headers:** Each heap object starts with a fixed header containing `(type_id, size_class, gc_flags, refcount_hint)`. The `type_id` points to metadata describing fields, trait implementations, and optional finalizers.
- **Body layout:** Fields follow in declaration order. Pointers to other managed objects are tagged in the type metadata for precise tracing. Quantum handles remain separate and are referenced through opaque indices rather than inline qubit state.
- **Allocation API:** The compiler lowers `*ClassName(...)` into calls to `rt_alloc_class(type_id)` which instantiates the header, zero-initializes fields, and triggers the class constructor.

## Garbage Collection Strategy
- **Generational collector:** Adopt a two-generation, tri-colour mark-compact collector. New allocations enter the nursery and are evacuated to the old generation after surviving a minor collection.
- **Incremental marking:** Long pauses are mitigated by incremental marking slices interleaved with interpreter checkpoints. The interpreter exposes safe points at function calls, loop back-edges, and explicit `safepoint` intrinsics.
- **Precise scanning:** Stack slots and registers are described by compiler-generated metadata tables so only managed references are traced. Linear quantum handles are excluded and validated separately.
- **Interop roots:** Host extensions register pinned roots through `rt_add_root(handle)` to shield objects from collection while native code holds references.

## Custom Destruction Protocol
- **Finalizers:** Classes may declare an optional `~ClassName()` block. The runtime queues objects with finalizers after the sweep phase. Finalizers run on a dedicated runtime thread so they do not stall the collector. Finalizers cannot resurrect the object or capture new managed references; they are limited to releasing external resources or logging.
- **Deterministic disposal (`using`):** For predictable cleanup, Bloch introduces a `using` statement (sugar for `defer self.dispose()`), allowing classes to implement a `dispose(self)` method. The compiler enforces that `dispose` is called exactly once for objects created within the lexical scope, similar to RAII. This complements but does not replace finalizers.
- **Quantum handles:** Classes wrapping quantum resources must implement `dispose` to release hardware handles explicitly; the collector verifies that no live qubit references remain during sweep and raises a diagnostic if leaked.

## Reference Semantics and Borrowing
- **Strong references:** Default variables hold strong references, participating fully in GC tracing.
- **Weak references:** `weak ClassName` fields store non-owning handles that automatically null out when the target is collected. Weak references never keep objects alive.
- **Borrowed views:** The type system introduces `&T` borrow annotations for temporary views into class fields. Borrowing is enforced statically and does not affect the collector, ensuring data races or aliasing on quantum data remain forbidden.

## Interaction with the Stack
- Stack frames still host primitive and borrowed values. When a class instance escapes the frame (e.g., returned or stored globally), the interpreter simply leaves the reference on the heap; only the reference lives on the stack.
- Escape analysis allows the compiler to allocate short-lived objects directly on the stack when provably safe, falling back to heap allocation otherwise.

## Error Handling and Diagnostics
- **Out-of-memory:** Allocation failures raise a `MemoryError` exception. The runtime attempts a full collection before failing hard.
- **Leak detection:** During development builds, the runtime can track allocation sites and emit diagnostics for objects with finalizers that fail to run within a grace period.
- **Determinism controls:** Developers can enable deterministic collection checkpoints for reproducible testing (`runtime.force_gc()`).

## Migration Plan
1. **Phase 1 – Metadata plumbing:** Extend the compiler to emit stack maps and type descriptors for existing structs, without exposing classes yet.
2. **Phase 2 – Heap runtime:** Introduce the generational collector, allocation APIs, and runtime safepoints. Existing language features continue to behave as today.
3. **Phase 3 – Class surface syntax:** Roll out user-visible class declarations that map onto the heap representation. Provide libraries showcasing `dispose` for host-managed resources.
4. **Phase 4 – Finalizer sandboxing:** Enable opt-in finalizers with strict restrictions, accompanied by static linting to discourage heavy logic in finalizers.
5. **Phase 5 – Optimization:** Add escape analysis and pooling strategies for performance-critical code paths.

This roadmap gives Bloch a coherent, forward-compatible memory story that supports future class semantics, balances automatic management with deterministic resource control, and preserves the strong safety guarantees required for hybrid quantum-classical workloads.
