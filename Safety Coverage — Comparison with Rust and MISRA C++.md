**Status — Research goals and preliminary comparison. Implementation and MISRA compliance certification remain outside the scope of this assessment.**

## 1. Purpose

This page maps Qt Safe Coder's 49 research candidates to Safe Rust and to memory-safety requirements in MISRA C++:2023. The research starts with use-after-free (UAF) in plain C++ and expands to STL and Qt API semantics.

| Category | Safe Rust | MISRA C++:2023 | Qt Safe Coder goal |
| --- | --- | --- | --- |
| Approach | Language and type system with runtime checks | Coding guidelines and compliance verification | Executable static checker with proofs in Lean |
| Language | Rust | C++ | Existing C++ |
| Safety | Sound safe APIs and assumptions at unsafe boundaries | Rule-by-rule compliance and analysis | Depends on the soundness of the model, IR, and checker |
| Runtime | May include bounds checks and other runtime checks | No separate runtime required | Keep customer application runtimes unchanged |
| Libraries | Types and API contracts | General rules and API contracts | Semantic models for STL and Qt |

## 2. Temporal Memory Safety

| ID | Item | Safe Rust | MISRA candidates |
| --- | --- | --- | --- |
| T01 | Use-after-free | Prevented | 6.8.1 |
| T02 | Double-free | Prevented | 21.6 series, undefined behavior (UB) |
| T03 | Use-after-move | Restricts use after a move | Move and lifetime rules |
| T04 | Dangling Pointer | Prevents unsafe dereferences | 6.8 series |
| T05 | Dangling Reference | Prevented | 6.8 series |
| T06 | Use-after-scope | Prevented | 6.8 series |
| T07 | Iterator Invalidation | Safe APIs and borrowing | UB, API preconditions |
| T08 | Callback Lifetime | Lifetime and capture restrictions | Lifetime and lambda rules |

## 3. Spatial Memory Safety

| ID | Item | Safe Rust | MISRA candidates |
| --- | --- | --- | --- |
| S01 | Out-of-bounds Read | Prevented, with possible runtime checks | Arrays, pointers, UB |
| S02 | Out-of-bounds Write | Prevented, with possible runtime checks | Arrays, pointers, UB |
| S03 | Buffer Overflow | Prevents access outside the buffer | Arrays, pointers, APIs |
| S04 | Invalid Pointer Arithmetic | Restricts unsafe dereferences | 8.7 series |
| S05 | Invalid Memory Alignment | Prevents misaligned access | UB, conversions |
| S06 | Invalid Type Cast | Restricts memory-unsafe conversions | 8.2 series |

Rust enforces memory safety through a combination of static guarantees and mechanisms such as runtime bounds checks. Qt Safe Coder is exploring whether to report `UNKNOWN` when it cannot establish safety statically.

## 4. Memory Resource Safety

| ID | Item | Safe Rust | MISRA candidates |
| --- | --- | --- | --- |
| M01 | Memory Leak | No guarantee | 21.6 series |
| M02 | Circular Ownership | No guarantee | Indirectly related |
| M03 | Ownership Conflict | Prevents unsafe conflicts | Dynamic memory management |
| M04 | Ownership Escape | Prevents unsafe escapes beyond an object's lifetime | 6.8 series |
| M05 | Allocation/Deallocation Mismatch | Prevented by safe APIs | 21.6 series |
| M06 | Null Pointer Dereference | Prevents unsafe dereferences | UB, pointers |
| M07 | Uninitialized Memory | Prevents unsafe use of uninitialized values | 11.6 series |

Memory leaks, including cycles involving `Rc` or `Arc`, are possible in Safe Rust. Detecting leaks and circular ownership is a separate resource-safety research goal.

## 5. Concurrency Safety

| ID | Item | Safe Rust | MISRA candidates |
| --- | --- | --- | --- |
| C01 | Data Race | Prevented | UB |
| C02 | Deadlock | No guarantee | Separate analysis |
| C03 | Race Condition | Generally no guarantee | Separate analysis |
| C04 | Thread Affinity Violation | Depends on API and type contracts | API contracts |
| C05 | Cross-thread Destruction | Depends on `Send`, `Sync`, and API contracts | API contracts |
| C06 | Unsafe Shared State | Guarantees memory safety | UB, concurrency |
| C07 | Reentrancy Violation | No general guarantee | API contracts |
| C08 | Lock Lifetime Violation | Partial restrictions through mechanisms such as RAII | Resource and lifetime rules |

Data races and logical race conditions are distinct. Deadlock freedom is a separate property from memory safety.

## 6. Qt-Specific Safety

| ID | Item | Safe Rust | MISRA candidates |
| --- | --- | --- | --- |
| Q01 | QObject Ownership | Qt-specific behavior requires library support | Ownership |
| Q02 | Deferred Destruction | Qt-specific behavior requires library support | Lifetime |
| Q03 | Deferred Execution | Lifetime checks offer partial coverage | API contracts |
| Q04 | Signal-Slot Lifetime | Qt-specific behavior requires library support | Lifetime |
| Q05 | Context Object Safety | Qt-specific behavior requires library support | API contracts |
| Q06 | Queued Connection Safety | Qt-specific behavior requires library support | API contracts |
| Q07 | Timer Callback Safety | Lifetime checks offer partial coverage | API contracts |
| Q08 | Lambda Capture Safety | Lifetime checks | 8.1 series |
| Q09 | QPointer Safety | Some similarities to weak references | Pointers |
| Q10 | Implicit Sharing Safety | Depends on the library | API contracts |
| Q11 | Event Loop Safety | Depends on the library | API contracts |
| Q12 | Model/View Safety | Qt-specific behavior requires library support | API contracts |
| Q13 | QML Ownership Safety | Qt-specific behavior requires library support | Ownership |
| Q14 | QtConcurrent Safety | Qt-specific behavior requires library support | Concurrency |
| Q15 | Network Callback Safety | Lifetime checks offer partial coverage | API contracts |

The research hypothesis is that modeling the semantics of individual Qt APIs directly can improve coverage. Rust bindings can also prevent some of these risks when they expose sound APIs.

## 7. Numerical Safety

| ID | Item | Safe Rust | MISRA candidates |
| --- | --- | --- | --- |
| N01 | Integer Overflow | Checking, wrapping, or other defined behavior | UB, arithmetic |
| N02 | Integer Underflow | Checking, wrapping, or other defined behavior | UB, arithmetic |
| N03 | Division by Zero | Integer division panics | UB |
| N04 | Unsafe Narrowing | Explicit conversions allowed | Type conversions |
| N05 | Invalid Bit Shift | Checking or defined behavior | Bitwise operations |

Numerical safety is evaluated separately from memory safety. Using Lean's integer and bit-vector models is a topic for future research.

## 8. Candidate MISRA C++:2023 Rule Mappings

The earlier comparison identified these rule numbers as candidates. Confirm each mapping against the official text and the rule's applicability conditions before relying on it.

| Candidate | Topic to investigate |
| --- | --- |
| Dir 0.3.2 | Function preconditions |
| 4.1.3 | Undefined behavior |
| 4.6.1 | Possible relevance to memory access order |
| 6.8.1–4 | Object lifetime and references |
| 7.11.2 | Array and pointer conversions |
| 8.1.1–2 | Lambda capture |
| 8.2.1–8 | Type conversions |
| 8.7.1–2 | Pointer arithmetic |
| 8.9.1 | Pointer comparisons |
| 8.18.1 | Possible relevance to memory copying |
| 11.6.1–2 | Initialization |
| 12.3.1 | Possible relevance to unions |
| 15.1.4 | Possible relevance to member initialization |
| Dir 15.8.1 | Possible relevance to self-assignment |
| 21.2.2 | Possible relevance to string APIs |
| 21.6.1–5 | Dynamic memory management |

Prioritize checking how the object-lifetime requirement in 6.8.1 relates to UAF verification and confirming the automatic memory management requirement in 21.6.2. A UAF proof covers only part of lifetime compliance. Verify official rule numbers, wording, scope, exceptions, and analyzability against the licensed text.

## 9. Safety Proofs and Compliance

```c++
int* p = new int(10);
int value = *p;
delete p;
```

Under a restricted semantics, code that manages memory manually can be proved free of UAF. Compliance with MISRA's dynamic memory management rules requires a separate assessment. In Rust, unsafe uses of comparable direct allocation and deallocation operations may require crossing an `unsafe` boundary.

Qt Safe Coder is exploring separate profiles for semantic safety checks and MISRA compliance checks.

## 10. Long-Term Research Goals

- **Level 1 — Rust-level Memory Safety.** UAF, double-free, bounds, null, lifetime, and data races. A claim of equivalence with Rust's safety guarantees requires proofs of the corresponding properties.
- **Level 2 — Extended Safety.** Memory leaks, circular ownership, deadlock, numerical safety, and other properties outside Rust's baseline memory-safety guarantees.
- **Level 3 — Qt Semantic Safety.** Qt API semantics for QObject ownership, signals and slots, event loops, thread affinity, and deferred execution and destruction.
- **MISRA C++ Alignment.** Evaluate relevant rule mappings and compliance independently at every research stage.

**Rust-level Memory Safety + Extended Safety + Qt-specific Semantic Safety**

MISRA serves as a reference for safety goals and an independent basis for compliance assessment. If Level 1 is fully achieved, its proofs would cover many of the same memory hazards addressed by MISRA rules. Compliance still requires a separate assessment. Applying Level 1 guarantees to Qt applications also requires models of Qt API contracts, so implementation can span multiple levels.

## 11. Coverage Tracking and Verification Plan

The 49 research candidates overlap. The count measures the size of the research list. For each candidate, track the target property, semantic scope, type of Rust guarantee (static, dynamic, contract-based, or no guarantee), mapping to the official MISRA text, Lean theorem, executable checker, IR translation validation, tests, conditions yielding `UNKNOWN`, trusted assumptions and components, and implementation status.

- [ ] Verify the basis for Rust guarantees and unsafe boundaries against the official Rust documentation.
- [ ] Map rules and identify gaps using the official MISRA C++:2023 text.
- [ ] Compare coverage with the actual Safe-C/C++ implementation, tests, and proofs.
- [ ] Pursue the plain C++ UAF proof of concept as the first item with a completed proof.
- [ ] Extend coverage to STL and Qt API contracts.

## 12. References

- [Rust Reference — Behavior considered undefined](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)
- [Rustonomicon — Leaking](https://doc.rust-lang.org/nomicon/leaking.html)
- [Rust Book — Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- [Official MISRA website](https://misra.org.uk/)
- [Safe-C/C++ upstream](https://github.com/safe-c-project/safe-c)

These references are starting points for further verification. The official MISRA text and upstream sources still require a comprehensive review.
