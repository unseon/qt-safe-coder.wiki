# Qt Safe Coder

Qt Safe Coder is an open-source research project focused on making C++ and Qt applications safer through formally verified static analysis and AI-assisted code generation.

## Current implementation

The [project README](https://github.com/unseon/qt-safe-coder#quick-start) records the tested implementation. The research roadmap on this page includes planned work.

| Component | What has been demonstrated |
| --- | --- |
| Lean checker | The native executable returns PASS, FAIL, or UNKNOWN for straight-line lifetime IR. Lean proves that PASS rules out reachable use-after-free (UAF) in the defined IR semantics. |
| Clang frontend | The experimental converter translates a restricted subset of C++ into lifetime IR. Safe and unsafe C++ fixtures produce the expected checker results. |
| Branches | A conditional delete can be translated into two explicit paths. The combined checker returns FAIL when the path that frees the object reaches an invalid read. |
| Function calls | The experimental effects checker tracks possible frees using manually supplied function summaries. In the cross-file example it returns FAIL with the may-free summary and UNKNOWN without it. |

## Verification

[Verification](https://github.com/unseon/qt-safe-coder/wiki/Verification) indexes validation results and planned experiments by safety property.

## Research objective

Compile and run the same Lean analysis function whose soundness is proved. Static analysis examines code or IR without executing the application. The proof connects the checker's output to the independently defined semantics, under the model's assumptions. Testing checks specific examples. Soundness establishes a claim over every IR program in the theorem's domain.

For a simple UAF, two pointer names refer to the same object. Deleting through one pointer ends the object's lifetime, so a subsequent read through the alias is invalid.

```cpp
int* p = new int(10);
int* q = p;
delete p;
int value = *q;
```

The current straight-line theorem is `check_sound`. If `check program = .pass`, then `ReachesUAF initial program` is false. The [Lean source and proof](https://github.com/unseon/qt-safe-coder/blob/main/QtSafeCoder.lean) and the [worked examples](https://github.com/unseon/qt-safe-coder/blob/main/docs/phase-0.md#worked-example--from-c-to-ir) show how this works. Completeness is a separate question about how many safe programs the checker accepts.

## Scope

Start with application code that uses Qt APIs. Begin with AI-generated and existing applications, then consider Qt-based libraries. Research on the Qt framework implementation can follow once the methodology is mature. Keep ordinary Qt Kit builds and deploy native applications with the existing toolchain.

The research covers three areas:

1. **Memory safety comparable in scope to Rust's safe subset.** Start with UAF, then investigate double free, lifetime, bounds, null pointers, and data races.
2. **Extended safety.** Investigate leaks, ownership cycles, deadlocks, and numerical errors.
3. **Qt API semantics.** Model object ownership, signal delivery, event queues, deferred destruction, and thread affinity.

MISRA C++ alignment is an independent evaluation dimension. A project can use the rule mapping to identify coverage gaps and assess coding-standard compliance.

## Target architecture

```mermaid
flowchart TD
    A["Qt C++ application"] --> B["Clang frontend: AST, CFG, and type resolution"]
    B --> C["Safety IR"]
    C --> D["Lean executable checker"]
    S["Lean operational semantics and proofs"] -.-> D
    D --> E["PASS / FAIL / UNKNOWN"]
    E --> F["Code generation, review, and CI"]
    F --> G["Existing Qt Kit build"]
```

Clang parses the source and resolves declarations and types. The frontend translates supported operations into safety IR. Lean checks lifetime rules in the development environment. The application continues through the existing compiler and runtime.

The [Clang frontend guide](https://github.com/unseon/qt-safe-coder/blob/main/docs/clang-frontend.md) explains the AST-to-IR mapping. The [separate-file function call example](https://github.com/unseon/qt-safe-coder/blob/main/docs/clang-frontend.md#checking-a-use-after-free-across-function-calls) shows where a caller relies on a manually supplied lifetime summary.

## Qt semantic model

| API or concept | Behavior to model |
| --- | --- |
| `QObject::connect` | Callback registration, context lifetime, and delivery mode |
| Direct connections | Synchronous invocation and reentrancy |
| Queued and automatic connections | Deferred invocation, thread relations, and argument lifetime |
| `deleteLater()` | Scheduled deletion and the point at which destruction occurs |
| `QMetaObject::invokeMethod` | Immediate or deferred execution |
| `QTimer::singleShot` | Pending callbacks and their contexts |
| `QObject::setParent` | Ownership and destruction of children |
| `QThread` and Qt Concurrent | Thread execution and synchronization |

Track object identity and liveness, pending deletion, parent–child ownership, references, captures, and registered or running callbacks. Include event-queue state when it affects execution. A disconnected connection can still have already-queued calls, and one callback context does not guarantee the lifetime of all captured objects. Address reuse, reentrancy, nested event loops, and multithreading can be modeled as the analysis expands.

The first Qt experiment is a single-threaded Qt Core demo that contrasts an unsafe deferred callback with an equivalent guarded one. The proof objective is to rule out a read of a dead object for the supported transitions and stated API contracts.

## Connecting the proof to C++ and Qt

| Boundary | Research method | Question to answer |
| --- | --- | --- |
| IR semantics and executable Lean checker | Machine-checked soundness | Does PASS rule out the modeled fault? |
| C++ source and safety IR | Translation validation and differential testing | Does the IR represent every relevant source lifetime behavior, including risky paths? |
| Qt runtime and Lean API model | Documented API contracts and model-based testing | Does the model admit the observed Qt behaviors under the specified assumptions? |

A sound overapproximation can represent more behaviors than the source has. It must retain the source behaviors relevant to safety. The supporting assumptions also include the input decoder, compiler, runtime, external API contracts, and supplied call summaries.

### Translation validation

Explore emitting translation evidence alongside the IR and checking it independently. For example, a translation of `QObject::deleteLater()` to a scheduling operation could record the AST node, resolved declaration, receiver identity, and source location. Check aliases, virtual calls, branches and loops, exceptional exits, captures, implicit destruction, ownership transfers, and external effects. Unsupported behavior or a failed validation should prevent a PASS claim for the affected source scope.

Conceptual example:

```cpp
auto* obj = new QObject();
obj->deleteLater();
QTimer::singleShot(1000, [obj]() {
    obj->setObjectName("test");
});
```

```text
CreateObject(obj)
ScheduleDeletion(obj)
RegisterCallback(
    captures = [obj],
    context = none,
    body = [AccessObject(obj)]
)
```

This sketch illustrates the information a translator must retain. The actual time of deletion and permitted callback order depend on the Qt event model.

### Differential and model-based testing

Generate equivalent C++ and IR scenarios that combine object creation, aliases, deletion, and event delivery. Compare the Lean checker with independent tools where their supported scopes overlap, and reduce disagreements to reproducible cases. The [Cedar specification project](https://github.com/cedar-policy/cedar-spec) is a reference for comparing executable models and implementations.

Feed matching operation sequences to Qt and a Lean simulator. Capture traces for creation, parenting, connection and disconnection, deferred deletion, timers, guarded pointers, and invocation. With nondeterministic delivery, check whether each observed trace belongs to the set allowed by the model. Use the cases as regression tests across Qt versions. AddressSanitizer can provide additional runtime evidence.

## Research backlog

These are candidate topics. The categories overlap, and some risks require runtime evidence or additional contracts.

| Area | Candidate topics |
| --- | --- |
| Temporal memory safety | T01 use-after-free, T02 double free, T03 use-after-move, T04 dangling pointer, T05 dangling reference, T06 use-after-scope, T07 iterator invalidation, T08 callback lifetime |
| Spatial memory safety | S01 out-of-bounds read, S02 out-of-bounds write, S03 buffer overflow, S04 invalid pointer arithmetic, S05 invalid alignment, S06 invalid type cast |
| Memory resources | M01 memory leak, M02 circular ownership, M03 ownership conflict, M04 ownership escape, M05 allocation/deallocation mismatch, M06 null pointer dereference, M07 uninitialized memory |
| Concurrency | C01 data race, C02 deadlock, C03 race condition, C04 thread-affinity violation, C05 cross-thread destruction, C06 unsafe shared state, C07 reentrancy violation, C08 lock-lifetime violation |
| Qt-specific safety | Q01 parent–child ownership, Q02 deferred destruction, Q03 deferred execution, Q04 signal-slot lifetime, Q05 context object safety, Q06 queued connections, Q07 timer callbacks, Q08 lambda captures, Q09 guarded-pointer safety, Q10 implicit sharing, Q11 event-loop safety, Q12 model/view safety, Q13 QML ownership, Q14 Qt Concurrent, Q15 network callbacks |
| Numerical safety | N01 integer overflow, N02 integer underflow, N03 division by zero, N04 unsafe narrowing, N05 invalid bit shift |

### Candidate UAF benchmarks

| ID | Scenario | Expected result or risk |
| --- | --- | --- |
| UAF-001 | Read after `unique_ptr::reset()` | FAIL |
| UAF-002 | Use a reference after a vector actually reallocates | FAIL |
| UAF-003 | Return a reference to a local variable | FAIL |
| UAF-004 | Use a local QObject within its lifetime | PASS |
| UAF-005 | Access a child after its parent destroys it | FAIL |
| UAF-006 | Access immediately after `deleteLater()`, with no intervening event processing | PASS under the stated execution assumptions |
| UAF-007 | Access after deferred deletion has completed | FAIL |
| UAF-008 | Timer callback accesses a destroyed object | FAIL |
| UAF-009 | Deferred callback is safely guarded by its context | PASS under the stated capture assumptions |
| UAF-010 | Dereference a cleared `QPointer` without checking it | Null dereference, a separate safety property |

The table records proposed expectations. Each benchmark should state its threading, reentrancy, and API assumptions before it is used to evaluate the checker.

## Safe-C++ evaluation

[Safe-C / Safe-C++](https://github.com/safe-c-project/safe-c) is a candidate for reuse and comparison. Its public materials describe Clang-based ownership and lifetime analysis, including a borrow checker, and describe Lean work on core borrow rules. Review the implementation and tests before making claims about checker coverage or the scope of the formal results.

Evaluate the tool in syntax-only mode first while keeping the existing Qt build. Establish a baseline from a pinned upstream version and test normal and faulty C++ examples. Then check Qt header compatibility, compile commands, macros, include paths, generated sources, and API modeling. Common QObject patterns such as parent ownership, raw references, deferred callbacks, and escaping captures need specific evaluation.

## Roadmap and evaluation

- Extend translation tests with deliberately omitted lifetime events and incorrect alias bindings to test the proposed validation boundary.
- Establish a reproducible Safe-C++ baseline and map its documented and measured coverage against the backlog.
- Build a single-threaded Qt Core demo and compare real traces with the Lean event and lifetime model.
- Model parent ownership, deferred deletion, callback context, and thread affinity in stages.
- Exercise the AI code generation, diagnostic, correction, and recheck cycle with existing Qt builds.
- Expand to Qt Concurrent, Qt Network, Qt Quick, and existing applications once the initial model is understood.

Measure safe-code acceptance, defect detection, UNKNOWN rates, diagnostic quality, analysis time, AI correction success, existing build compatibility, and runtime performance where relevant.

## References

- [Qt Safe Coder](https://github.com/unseon/qt-safe-coder)
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/)
- [Clang AST introduction](https://clang.llvm.org/docs/IntroductionToTheClangAST.html)
- [Qt QObject](https://doc.qt.io/qt-6/qobject.html)
- [Qt QMetaObject](https://doc.qt.io/qt-6/qmetaobject.html)
- [Qt QTimer](https://doc.qt.io/qt-6/qtimer.html)
- [Qt QPointer](https://doc.qt.io/qt-6/qpointer.html)
