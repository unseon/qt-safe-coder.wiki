[Verification](https://github.com/unseon/qt-safe-coder/wiki/Verification)

## Juliet CWE-416 벤치마크

Juliet 1.3 CWE-416 전체 459개 사례에서 Qt Safe Coder는 모든 `good`에
`PASS`, 모든 `bad`에 `FAIL`을 반환했다. 각 분석 시작 함수를 지정한
실행에서 두 도구 모두 `good`의 UAF 오진은 0건이었다.

| 도구 | UAF 검출 | Precision | Recall |
| --- | ---: | ---: | ---: |
| Qt Safe Coder | 459 / 459 | 100% | 100% |
| Clang Static Analyzer 19.1.7 | 210 / 459 | 100% | 45.8% |

Qt Safe Coder는 Juliet 전용 IR 변환기를 사용했다. Clang은 기본 검사기를
사용했고, 파일 간 분석은 꺼져 있었다. [벤치마크 보고서, 항목별 결과와 재현 절차](https://github.com/unseon/qt-safe-coder/blob/main/docs/juliet-uaf.md)

## 초기 검증 기록

**2026-12-07 · 기준 커밋 `246cd91`**

이 문서는 지금까지 확인한 결과와 다음 실험의 완료 기준을 함께 기록한다. 첫 목표는 Modern C++과 Qt Core 코드에서 use-after-free(UAF)를 검출하고, `PASS`가 성립하는 범위를 설명하는 것이다. 위키의 49개 항목은 전체 연구 후보다. 이 문서는 그중 수명 검증에 바로 연결되는 사례를 다룬다. [Safety Coverage 비교표](https://github.com/unseon/qt-safe-coder/wiki/Safety-Coverage-%E2%80%94-Comparison-with-Rust-and-MISRA-C%2B%2B)

## 1. 무엇을 확인하는가

| 근거 | 확인하는 질문 |
| --- | --- |
| Lean 증명 | 정의한 IR 실행 규칙에서 `PASS`이면 도달 가능한 UAF가 없는가? |
| 자동 변환 회귀 테스트 | Clang이 지원하는 C++ 구문을 기대한 IR로 옮기고, 실행 파일이 올바른 판정과 종료 코드를 반환하는가? |
| 실제 Qt 동작 대조 | 부모 소멸, 분리, 재부모화 뒤 관찰한 객체의 수명이 IR 모델과 일치하는가? |
| 경로 및 API 계약 검증 | 수명에 영향을 주는 실행 경로와 라이브러리 효과가 빠짐없이 IR에 반영되는가? |

직선형 검사에서 `PASS (0)`는 모델 안에서 UAF가 없다는 뜻이다. `FAIL (1)`은 검사기가 죽은 객체에 대한 읽기를 발견했다는 뜻이다. `UNKNOWN (2)`는 지원하지 않는 구문이나 해석할 수 없는 상태로 판정에 필요한 근거가 부족하다는 뜻이다. 호출 효과 모드의 `FAIL`은 **확정된 생존을 보장할 수 없다**는 의미로 기록한다. 소스 수준의 결론은 변환기와 API 계약, 경로의 완전성에 의존한다. [Phase 0 모델과 증명](https://github.com/unseon/qt-safe-coder/blob/246cd91/docs/phase-0.md)

## 2. 지금까지 확인한 결과

### 환경과 실행 기록

- 초기 Codex Cloud 실행은 Debian 13.7, x86_64, Lean 4.19.0에서 했다. `lake build`와 `lake env lean Tests.lean`은 종료 코드 0이었다. `safe.ir`, `unsafe.ir`, `unknown.ir`는 각각 `PASS (0)`, `FAIL (1)`, `UNKNOWN (2)`였다.
- 이후 Cloud에서 Clang 19.1.7, PowerShell 7.5.4, Lean 4.19.0과 Qt 6.8.2 헤더로 C++ 자동 변환 회귀 사례 11개를 확인했다. 실제 Qt 6.8.2 런타임 대조는 별도로 실행했다.
- GitHub `main`의 기준 커밋 `246cd91`에서 Linux 워크플로가 성공했다. [GitHub Actions 실행 기록](https://github.com/unseon/qt-safe-coder/actions/runs/47761570230)
- Lean 공리 검사에서 `check_sound`는 공리 의존성이 없었고, `checkPaths_sound`의 의존성은 `propext`, `Quot.sound`였다. 전자는 정의된 직선형 IR에, 후자는 검사기에 실제로 전달한 각 경로에 적용된다. [Lean 테스트](https://github.com/unseon/qt-safe-coder/blob/246cd91/Tests.lean)

### C++ 소스부터 자동으로 확인한 사례

| 주제 | 실제 C++ 입력과 판정 | 대조한 내용 |
| --- | --- | --- |
| 생포인터 별칭 | `safe.cpp` → `PASS (0)`, `unsafe.cpp` → `FAIL (1)` | 같은 객체의 별칭으로 해제 전후에 접근 |
| 지원 범위 밖 구문 | `unknown.cpp` → `UNKNOWN (2)` | 지원하지 않는 루프가 `unsupported`로 변환됨 |
| `unique_ptr::reset()` | `unique-ptr-safe.cpp` → `PASS (0)`, `unique-ptr-unsafe.cpp` → `FAIL (1)` | `get()`으로 얻은 별칭은 객체 소멸 뒤에도 동일한 객체를 가리킴 |
| 사용자 정의 deleter | `unique-ptr-custom-deleter.cpp` → `UNKNOWN (2)` | Clang이 파싱 가능한 입력을 변환기가 지원 범위 밖으로 처리 |
| `unique_ptr` 스코프 종료 | `unique-ptr-scope-safe.cpp` → `PASS (0)`, `unique-ptr-scope-unsafe.cpp` → `FAIL (1)` | 블록 종료 시 소유 객체가 파괴되고 바깥 포인터의 별칭은 남음 |
| `QObject` 분리 | `qobject-detach.cpp` → `PASS (0)` | `setParent(nullptr)` 뒤 기존 부모를 파괴해도 자손에 접근 가능 |
| `QObject` 재부모화 | `qobject-reparent-unsafe.cpp` → `FAIL (1)` | 기존 부모 소멸 뒤 접근은 가능하고, 새 부모 소멸 뒤 동일한 별칭 접근은 UAF |
| 지연 삭제의 지원 경계 | `qobject-deferred.cpp` → `UNKNOWN (2)` | `deleteLater()`의 실제 파괴 시점을 아직 모델링하지 않음 |

11개 사례에서 변환기 종료 코드와 검사기 판정·종료 코드를 별도로 확인했다. 지원하는 입력은 생성 IR을 기준 파일과 비교했고, 지원하지 않는 입력은 `unsupported` 출력을 확인했다. 위험한 C++ 예제는 정적 분석에만 사용했다. [회귀 테스트 스크립트](https://github.com/unseon/qt-safe-coder/blob/246cd91/tests/cpp-verdicts.sh)

### 그 밖에 확인한 동작

| 검증 층 | 확인한 결과 |
| --- | --- |
| Lean IR | 변수 재바인딩 뒤에도 옛 별칭은 옛 객체를 가리킨다. 부모 파괴는 자손에 전파된다. 한 자식을 먼저 파괴해도 부모와 형제는 살아 있다. 죽은 부모에 자식 생성, 순환 재부모화, 죽은 객체의 부모 변경은 `UNKNOWN`이다. |
| Qt 6.8.2 런타임 | 부모 소멸로 자식과 손자의 `QPointer`가 비워졌다. 분리와 재부모화 뒤에는 기존 부모가 소멸해도 두 객체가 살아 있었다. 재부모화한 경우 새 부모 소멸과 함께 두 객체가 파괴됐다. |
| Cloud 추가 확인 | 반복 `reset()`은 한 번만 해제한다. 빈 소유자의 `get()`은 지원 범위 밖이다. 이름이 같은 중첩 소유자를 구분하고 블록의 소유 객체를 선언 역순으로 해제한다. |
| 기존 C++ 분기 예제 | [문서에 기록된 Windows 검증](https://github.com/unseon/qt-safe-coder/blob/246cd91/docs/clang-frontend.md#one-branch-two-paths)에서 조건부 해제의 두 경로는 `PASS`와 `FAIL`, 통합 판정은 `FAIL (1)`이었다. 아래 Qt 분기 실험에서 재사용할 경로 검사기가 이미 있다. |
| 기존 호출 효과 예제 | Lean 테스트에서 호출 요약이 생존을 보존하면 `PASS`, 해제 가능성이 있으면 `FAIL`, 요약이 없으면 `UNKNOWN`이었다. 호출 요약은 수동 계약이며 전체 효과 모드의 건전성 정리는 현재 증명 범위 밖이다. |

## 3. 앞으로 검증할 목록

아래 표의 판정은 **기대값**이다. 이 중 우선 검토할 묶음은 **경로에서 부모 선택 → 이동으로 소유권 이전 → 컨테이너 원소의 수명과 무효화**다. 지연 삭제와 콜백은 이벤트 순서를 표현할 수 있을 때 진행한다.

| 우선 | 항목 | 입력과 기대 판정 | 필요한 모델 또는 번역 | 완료 기준 |
| --- | --- | --- | --- | --- |
| 1 | 런타임 조건으로 부모 선택 | 부모 A/B 중 하나에 자식을 붙인 뒤 A를 파괴한다. A 경로 `FAIL`, B 경로 `PASS`, 통합 `FAIL (1)`. 양쪽 부모가 살아 있는 대조군은 통합 `PASS (0)`. | Qt 소스의 지원되는 조건을 별도 IR 경로로 변환하고 경로별 객체 식별자와 부모 관계를 보존한다. 기존 `--paths`를 재사용한다. | C++ 파일에서 두 경로가 생성되고 각 판정과 통합 판정이 일치한다. 지원 범위 밖 조건은 `UNKNOWN`이다. |
| 2 | `unique_ptr` 이동과 기존 별칭 | A에서 B로 이동한 뒤 기존 별칭은 B가 살아 있는 동안 `PASS`, B가 `reset()`하면 `FAIL`. 이동한 A를 `reset()`해도 B의 객체는 살아 있다. | 독점 소유권을 옮기고 원본을 빈 소유자로 갱신한다. 객체 ID와 기존 별칭은 보존한다. 첫 범위는 이동 생성이다. | 이동 전후의 IR과 판정을 비교한다. 이동 대입, 사용자 정의 deleter 등 약속한 범위 밖의 입력을 테스트한다. |
| 3 | `vector<QObject*>` 원소 제거 | `erase` 뒤 외부 생포인터로 객체 접근은 `PASS`. 이후 실제 Qt 부모까지 파괴하면 같은 접근은 `FAIL`. 무효화된 벡터 반복자 사용은 별도 결함이다. | 벡터의 원소·반복자 생존과 포인터가 가리키는 QObject의 생존을 구분한다. `erase`의 컨테이너 계약을 사용한다. | 한 예제 쌍에서 컨테이너 제거와 Qt 객체 파괴가 서로 다른 효과로 기록된다. 반복자 검증 여부를 따로 표시한다. |
| 4 | `vector<unique_ptr<T>>` 원소 제거 | 제거 대상의 기존 포인터는 `FAIL`. 제거되지 않은 원소가 소유하는 객체에 대한 포인터는 `PASS`. | 제거된 소유 원소의 파괴, 남은 소유 객체의 ID 보존, 관련 위치의 반복자 무효화를 분리한다. | 제거 위치가 고정된 예제에서 대상과 생존 원소의 판정이 갈린다. 인덱스나 컨테이너 상태를 해석할 수 없으면 `UNKNOWN`이다. |
| 5 | `vector`의 재할당과 빌린 참조 | 값 원소의 이전 위치를 빌린 참조는 재할당 뒤 `FAIL`. 재할당이 없는 대조군은 `PASS`. `vector<unique_ptr<T>>`의 원소 이동 뒤에도 살아 있는 힙 객체의 포인터는 `PASS`. | 용량, 재할당 이벤트, 원소 위치의 수명과 힙 객체 식별자를 구분한다. 최초 실험은 재할당 여부를 확인할 수 있는 연산에 한정한다. | 같은 API에서 재할당 유무에 따른 판정 차이를 확인하고, 어느 대상을 빌린 것인지 결과에 남긴다. |
| 6 | `deleteLater()`의 예약과 실제 파괴 | 같은 스레드에서 이벤트 처리 없이 예약 직후 접근은 `PASS`. 실제 deferred delete 이후 생포인터 접근은 `FAIL`. 파괴 시점을 확인할 수 없으면 `UNKNOWN`. | 삭제 예약과 파괴 완료를 분리하고, 단일 이벤트 루프에서 허용되는 순서를 모델링한다. | 위험한 역참조를 실행하지 않고 Qt 트레이스로 파괴 시점을 관찰한다. IR 판정이 트레이스와 맞는다. |
| 7 | 지연 콜백의 context와 캡처 | 살아 있는 context가 별도로 파괴된 객체를 생포인터로 캡처하면 위험하다. 살아 있는 객체 접근 또는 실행 시점에 유효성을 확인한 `QPointer`로 안전하게 건너뛰는 경우를 대조한다. | callback 등록·실행, context 수명, 캡처 대상의 수명, guarded pointer 검사와 제어 흐름을 표현한다. | Qt 트레이스로 실제 호출·건너뛰기를 확인하고 context와 캡처 대상의 수명을 혼동하지 않는 회귀 예제를 둔다. |
| 8 | 루프에서 생성되는 객체 | 반복마다 만든 객체를 어떤 반복에서 해제한 뒤 그 객체의 별칭으로 접근할 수 있는지 판정한다. 유한한 작은 고정 횟수를 먼저 실험한다. | 동적 할당마다 새 객체 ID를 만들고, 이후 일반 루프에는 상태 합류와 루프 불변식이 필요하다. | 제한된 루프에서는 모든 지원 경로를 확인한다. 제한 밖 실행을 잘라낸 채 `PASS`하지 않는다. |

### 반드시 같이 검증할 변환 오류

- **파괴 누락:** 위험한 C++에서 해제 이벤트를 의도적으로 뺀 IR은 `PASS`할 수 있다. 정상 IR의 판정과 비교해 변환 검증이 잡아야 할 오류를 기록한다.
- **다른 객체로 잘못 연결:** 별칭의 원본이나 `setParent()`의 대상 객체를 바꾼 IR을 만든다. 대응되는 AST 선언과 IR 객체 연결을 검증할 수 있어야 한다.
- **경로 누락:** 1번에서 위험 경로를 누락하면 IR 검사만으로 그 누락을 발견할 수 없다. 두 분기의 경로가 실제 생성됐는지와 분기별 효과를 함께 확인한다.
- **미지원 API:** 대상 타입·호출·계약을 확인할 수 없으면 IR에 `unsupported`를 남기고 `UNKNOWN`으로 이어지는지 확인한다. 컴파일러 실행 오류와 분석 판정은 따로 기록한다.

## 4. 항목별 결과 기록 기준

1. **입력과 범위:** C++ 파일 또는 수동 IR, 스레드·예외·재진입 등 전제, 사용한 API 계약을 기록한다.
2. **기대와 실제:** 안전 사례와 결함 사례를 짝으로 두고, 적용 가능한 경우 `UNKNOWN` 사례를 추가한다. `stdout`, 종료 코드, 생성 IR을 각각 기록한다.
3. **근거:** 지원 구문은 기준 IR과 비교한다. Qt 수명은 Qt 버전이 명시된 안전한 트레이스로 대조한다. 지원하는 Lean 명령이나 경로를 바꾸면 증명과 테스트를 다시 확인한다.
4. **재현:** 커밋, OS, Lean·Clang·Qt 버전, 실행 명령, CI 또는 로그 링크를 남긴다. “계획”, “수동 IR 확인”, “자동 변환 확인”, “런타임 대조”, “CI 확인”은 얻은 근거에 맞춰 표시한다.

현재 자동 회귀 테스트 재현 명령은 저장소 루트에서 실행한다.

```sh
lake build
lake env lean Tests.lean
export QT_INCLUDE="$(pkg-config --variable=includedir Qt6Core)"
bash tests/cpp-verdicts.sh
```

[Clang 변환기 사용법](https://github.com/unseon/qt-safe-coder/blob/246cd91/docs/clang-frontend.md) · [Qt QObject API](https://doc.qt.io/qt-6/qobject.html)
