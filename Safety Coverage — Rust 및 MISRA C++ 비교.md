**상태: 연구 목표 및 예비 비교. 구현 완료 또는 MISRA 준수 인증을 의미하지 않는다.**

## 1. 목적

Qt Safe Coder의 49개 연구 후보를 Safe Rust와 MISRA C++:2023의 메모리 안전 관련 요구사항에 매핑한다. 순수 C++ UAF부터 시작하여 STL 및 Qt API 의미론으로 확장한다.

| 구분 | Safe Rust | MISRA C++:2023 | Qt Safe Coder 목표 |
| --- | --- | --- | --- |
| 접근 | 언어·타입 시스템 및 런타임 검사 | 코딩 지침 및 준수 검증 | Lean으로 증명한 실행 가능 정적 검사기 |
| 언어 | Rust | C++ | 기존 C++ |
| 안전성 | sound한 safe API 및 unsafe 경계 가정 | 규칙별 준수 및 분석 | 모델·IR·검사기 건전성에 의존 |
| 런타임 | 경계 검사 등 가능 | 별도 런타임 불필요 | 고객 앱 런타임 변경 없음 목표 |
| 라이브러리 | 타입 및 API 계약 | 일반 규칙 및 API 계약 | STL·Qt 의미론 모델 |

## 2. Temporal Memory Safety

| ID | 항목 | Safe Rust | MISRA 관련 후보 |
| --- | --- | --- | --- |
| T01 | Use-after-free | 방지 | 6.8.1 |
| T02 | Double-free | 방지 | 21.6 계열, UB |
| T03 | Use-after-move | 이동 후 사용 제한 | 이동·수명 규칙 |
| T04 | Dangling Pointer | 위험한 역참조 방지 | 6.8 계열 |
| T05 | Dangling Reference | 방지 | 6.8 계열 |
| T06 | Use-after-scope | 방지 | 6.8 계열 |
| T07 | Iterator Invalidation | 안전 API 및 borrowing | UB, API 사전조건 |
| T08 | Callback Lifetime | lifetime 및 capture 제약 | 수명·lambda 규칙 |

## 3. Spatial Memory Safety

| ID | 항목 | Safe Rust | MISRA 관련 후보 |
| --- | --- | --- | --- |
| S01 | Out-of-bounds Read | 방지, 런타임 검사 가능 | 배열·포인터·UB |
| S02 | Out-of-bounds Write | 방지, 런타임 검사 가능 | 배열·포인터·UB |
| S03 | Buffer Overflow | 메모리 침범 방지 | 배열·포인터·API |
| S04 | Invalid Pointer Arithmetic | 위험한 역참조 제한 | 8.7 계열 |
| S05 | Invalid Memory Alignment | 잘못 정렬된 접근 방지 | UB·변환 |
| S06 | Invalid Type Cast | 메모리 안전하지 않은 변환 제한 | 8.2 계열 |

Rust의 메모리 안전 보장은 모든 오류를 정적으로 검출한다는 뜻이 아니다. Qt Safe Coder는 정적 증명이 불가능하면 UNKNOWN으로 처리하는 방향을 연구한다.

## 4. Memory Resource Safety

| ID | 항목 | Safe Rust | MISRA 관련 후보 |
| --- | --- | --- | --- |
| M01 | Memory Leak | 보장하지 않음 | 21.6 계열 |
| M02 | Circular Ownership | 보장하지 않음 | 간접 관련 |
| M03 | Ownership Conflict | 위험한 충돌 방지 | 동적 메모리 관리 |
| M04 | Ownership Escape | 위험한 수명 이탈 방지 | 6.8 계열 |
| M05 | Allocation/Deallocation Mismatch | safe API에서 방지 | 21.6 계열 |
| M06 | Null Pointer Dereference | 위험한 역참조 방지 | UB·포인터 |
| M07 | Uninitialized Memory | 초기화되지 않은 값의 위험한 사용 방지 | 11.6 계열 |

Rc/Arc 순환 참조 등 메모리 누수는 Safe Rust에서도 가능하다. 누수 및 순환 소유권 검증은 별도의 자원 안전성 연구 목표다.

## 5. Concurrency Safety

| ID | 항목 | Safe Rust | MISRA 관련 후보 |
| --- | --- | --- | --- |
| C01 | Data Race | 방지 | UB |
| C02 | Deadlock | 보장하지 않음 | 별도 분석 |
| C03 | Race Condition | 일반적으로 보장하지 않음 | 별도 분석 |
| C04 | Thread Affinity Violation | API 및 타입 계약 의존 | API 계약 |
| C05 | Cross-thread Destruction | Send/Sync 및 API 계약 의존 | API 계약 |
| C06 | Unsafe Shared State | 메모리 안전성 보장 | UB·동시성 |
| C07 | Reentrancy Violation | 일반적 보장 없음 | API 계약 |
| C08 | Lock Lifetime Violation | RAII 등 부분적 제한 | 자원·수명 규칙 |

Data race와 논리적 race condition은 구분한다. Deadlock freedom은 메모리 안전성과 다른 속성이다.

## 6. Qt-Specific Safety

| ID | 항목 | Safe Rust | MISRA 관련 후보 |
| --- | --- | --- | --- |
| Q01 | QObject Ownership | Qt 직접 대상 아님 | 소유권 |
| Q02 | Deferred Destruction | Qt 직접 대상 아님 | 수명 |
| Q03 | Deferred Execution | lifetime 부분 대응 | API 계약 |
| Q04 | Signal-Slot Lifetime | Qt 직접 대상 아님 | 수명 |
| Q05 | Context Object Safety | Qt 직접 대상 아님 | API 계약 |
| Q06 | Queued Connection Safety | Qt 직접 대상 아님 | API 계약 |
| Q07 | Timer Callback Safety | lifetime 부분 대응 | API 계약 |
| Q08 | Lambda Capture Safety | lifetime 검사 | 8.1 계열 |
| Q09 | QPointer Safety | weak 참조와 일부 유사 | 포인터 |
| Q10 | Implicit Sharing Safety | 라이브러리 의존 | API 계약 |
| Q11 | Event Loop Safety | 라이브러리 의존 | API 계약 |
| Q12 | Model/View Safety | Qt 직접 대상 아님 | API 계약 |
| Q13 | QML Ownership Safety | Qt 직접 대상 아님 | 소유권 |
| Q14 | QtConcurrent Safety | Qt 직접 대상 아님 | 동시성 |
| Q15 | Network Callback Safety | lifetime 부분 대응 | API 계약 |

Qt API별 의미론을 직접 모델링하는 것이 차별화 가설이다. Rust binding도 sound한 API를 제공하면 일부 위험을 방지할 수 있으므로 Rust가 Qt를 원천적으로 검증할 수 없다는 의미는 아니다.

## 7. Numerical Safety

| ID | 항목 | Safe Rust | MISRA 관련 후보 |
| --- | --- | --- | --- |
| N01 | Integer Overflow | 검사 또는 wrapping 등 | UB·산술 |
| N02 | Integer Underflow | 검사 또는 wrapping 등 | UB·산술 |
| N03 | Division by Zero | 정수 연산 panic | UB |
| N04 | Unsafe Narrowing | 명시적 변환 허용 | 타입 변환 |
| N05 | Invalid Bit Shift | 검사 또는 정의된 동작 | 비트 연산 |

수치 안전성과 메모리 안전성을 분리한다. Lean의 정수·비트 벡터 모델 활용은 후속 연구다.

## 8. MISRA C++:2023 규칙 매핑 후보

아래 번호는 이전 비교에서 제시한 예비 조사 후보이며, 정식 원문 및 개별 규칙 적용 조건을 대조하기 전 확정 매핑으로 사용하지 않는다.

| 후보 | 조사 대상 |
| --- | --- |
| Dir 0.3.2 | 함수 사전조건 |
| 4.1.3 | Undefined Behavior |
| 4.6.1 | 메모리 접근 순서 관련 여부 |
| 6.8.1–4 | 객체 수명 및 참조 |
| 7.11.2 | 배열·포인터 변환 |
| 8.1.1–2 | Lambda capture |
| 8.2.1–8 | 타입 변환 |
| 8.7.1–2 | 포인터 연산 |
| 8.9.1 | 포인터 비교 |
| 8.18.1 | 메모리 복사 관련 여부 |
| 11.6.1–2 | 초기화 |
| 12.3.1 | Union 관련 여부 |
| 15.1.4 | 멤버 초기화 관련 여부 |
| Dir 15.8.1 | Self-assignment 관련 여부 |
| 21.2.2 | 문자열 API 관련 여부 |
| 21.6.1–5 | 동적 메모리 관리 |

특히 6.8.1의 객체 수명 요구와 UAF 검증의 관계, 21.6.2의 자동 메모리 관리 요구를 우선 확인한다. UAF 검증만으로 전체 수명 규칙 준수를 주장하지 않는다. 정식 규칙 번호·문구·범위·예외·분석 가능성은 라이선스가 있는 원문을 통해 확인해야 한다.

## 9. Safety Proof와 Compliance의 분리

예시:

```c++
int* p = new int(10);
int value = *p;
delete p;
```

수동 메모리 관리 코드도 제한된 의미론에서 UAF가 없음을 증명할 수 있다. 그러나 그것이 MISRA의 동적 메모리 관리 관련 규칙을 준수한다는 뜻은 아니다. Safe Rust에서는 이와 같은 직접 할당·해제 방식의 위험한 사용에 unsafe 경계가 필요할 수 있다.

Qt Safe Coder는 의미론적 안전성 검사와 MISRA 준수 검사를 별도 프로파일로 제공하는 방안을 연구한다.

## 10. 장기 연구 목표

- Level 1 — Rust-level Memory Safety: UAF, double-free, bounds, null, lifetime, data race 등. Rust의 안전성 보장과 동일하다는 주장은 실제 증명 범위가 확보된 이후에만 가능하다.
- Level 2 — Extended Safety: memory leak, circular ownership, deadlock, numerical safety 등 Rust의 기본 메모리 안전성 보장과 구별되는 속성.
- Level 3 — Qt Semantic Safety: QObject ownership, signal-slot, event loop, thread affinity, deferred execution/destruction 등 Qt API 의미론.
- MISRA C++ Alignment — 독립적인 평가 축: 모든 연구 단계에서 관련 규칙과의 매핑 및 준수 여부를 평가한다. Level 1의 상위 안전성 단계가 아니다.

**Rust-level Memory Safety + Extended Safety + Qt-specific Semantic Safety**

MISRA는 안전성 목표의 참고 기준이자 독립적인 compliance 평가 축이다. Level 1을 완전히 달성하면 동일한 메모리 위험을 예방하기 위한 MISRA 규칙의 상당 부분은 안전성 관점에서 중복된다. 다만 안전성 증명이 규칙 준수를 자동으로 의미하지는 않는다. Qt 앱에 Level 1의 보장을 적용하려면 Qt API 계약 모델도 필요하므로 세 레벨은 엄격한 구현 순서나 독립적인 보장 계층이 아니다.

## 11. 커버리지 관리 및 검증 계획

49개는 중복을 포함하는 연구 후보이며 독립 속성의 수나 검출률이 아니다. 각 항목에 대해 목표 속성, 의미론 범위, Rust 보장 유형(정적/동적/계약/미보장), MISRA 원문 매핑, Lean 정리, 실행 검사기, IR 변환 검증, 테스트, UNKNOWN 조건, 신뢰 기반 및 구현 상태를 추적한다.

- [ ] Rust 공식 문서 및 unsafe 경계에 대한 근거 확인.
- [ ] 정식 MISRA C++:2023 원문 기반 규칙 매핑 및 누락 조사.
- [ ] Safe-C/C++ 실제 구현·테스트·증명 커버리지와 추가 비교.
- [ ] 순수 C++ UAF PoC를 첫 번째 증명 완료 항목으로 추진.
- [ ] 이후 STL 및 Qt API 계약으로 확장.

## 12. 참고 자료

- Rust Reference — Behavior considered undefined: [https://doc.rust-lang.org/reference/behavior-considered-undefined.html](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)
- Rustonomicon — Leaking: [https://doc.rust-lang.org/nomicon/leaking.html](https://doc.rust-lang.org/nomicon/leaking.html)
- Rust Book — Ownership: [https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- MISRA 공식 사이트: [https://misra.org.uk/](https://misra.org.uk/)
- Safe-C/C++ upstream: [https://github.com/safe-c-project/safe-c](https://github.com/safe-c-project/safe-c)

참고 링크는 후속 검증 출발점이다. 이 페이지 작성 시 정식 MISRA 원문 및 upstream 소스의 전수 검증은 수행하지 않았다.
