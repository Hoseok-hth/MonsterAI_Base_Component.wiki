# 🧠 몬스터 FSM 로직 (Monster State Machine)

`MonsterFSMComponent`는 몬스터의 두뇌 역할을 하며, **Finite State Machine (유한 상태 머신)** 구조로 동작합니다.
매 프레임(`Tick`) 현재 상태에 맞는 핸들러 함수를 실행하고, 특정 조건이 만족되면 상태를 전이(Transition)합니다.

---

## 1. 상태 목록 (State List)

| 상태 (Enum) | 설명 | 동작 방식 |
| :--- | :--- | :--- |
| **Idle** | 대기 및 정찰 | 지정된 경로를 패트롤하며 플레이어를 탐색합니다. |
| **EyeChase** | 시각 추격 | 플레이어를 직접 보면서 계속 쫓아갑니다. |
| **EarChase** | 청각 추격 | 소리가 난 지점으로 이동합니다. (플레이어가 안 보일 때) |
| **Attack** | 공격/처형 | 사거리 내 플레이어를 처형(Instant Kill)합니다. |
| **Menace** | 위협 | 처형 후 잠시 동안 포효하거나 위협하는 행동을 취합니다. |
| **Stunned** | 기절 | 빛 공격 등을 받아 일시적으로 행동 불능이 됩니다. |
| **Special** | 특수 상태 | 컷씬, 연출 등 스크립트된 이벤트를 수행합니다. |

---

## 2. 상태별 상세 로직 (Detailed Logic)

### 🟢 Idle (대기 및 정찰)
기본 상태입니다. 몬스터는 다음 순서로 판단을 내립니다.

1. **쿨타임 체크**: `DetectionInterval`(0.2초)마다 탐색 로직을 수행하여 성능을 최적화합니다.
2. **트리거 체크**: `SensingComponent`가 강제 트리거되면 정의된 트리거 행동을 합니다.
3. **시각 감지**:
    * `MonsterType`이 `Visual` 혹은 `Hybrid`일 때 작동합니다.
    * 가장 가까운 플레이어가 시야에 들어오면 즉시 **`EyeChase`**로 전환합니다.
4. **청각 감지**:
    * `MonsterType`이 `Acoustic` 혹은 `Hybrid`일 때 작동합니다.
    * 소리가 감지되었다면(`WasSoundHeard`) **`EarChase`**로 전환합니다.
5. **패트롤(Patrol)**:
    * 감지된 대상이 없으면 정해진 `PatrolPoint`를 순회합니다.
    * 패트롤 지점에 `WaitTime`이 설정되어 있다면, 도착 시 `OnPatrolWaitStart`를 실행하고 대기합니다.

### 👁️ EyeChase (시각 추격)
플레이어가 몬스터의 시야에 확실히 들어왔을 때의 상태입니다.

* **추격 유지**: `MoveToActor`를 사용해 플레이어를 지속적으로 따라갑니다.
* **시야 상실 (Lost Target)**: 플레이어가 시야에서 사라져도 바로 포기하지 않고 `MaxLostTargetTime`(기본 5초) 동안 추격을 유지합니다.
    * 시간 내에 다시 발견하면 타이머가 초기화됩니다.
    * 시간을 초과하면 `StopChasing`을 호출하고 `Idle`로 돌아갑니다.

### 👂 EarChase (청각 추격)
소리를 들었지만 플레이어의 위치를 정확히 모를 때(벽 너머 등)의 상태입니다.

* **이동 목표**: 소리가 발생한 좌표(`LastSoundLocation`)로 이동합니다.
* **하이브리드 체크**: 몬스터가 `Hybrid` 타입인 경우, 소리를 쫓는 도중이라도 **시야에 플레이어가 보이면 즉시 `EyeChase`로 전환**합니다.
* **도착 후 대기**: 소리 발생 지점에 도착하면 주변을 두리번거리며 `MaxLostTargetTime` 동안 대기합니다. 아무것도 발견하지 못하면 `Idle`로 복귀합니다.

### ⚔️ Attack (공격 및 처형)
추격 중 플레이어와의 거리가 `AttackRange`(기본 150) 이내가 되면 발동합니다.

1. **이동 정지**: 즉시 이동을 멈추고 타겟을 바라봅니다.
2. **처형 실행 (`ExecuteKill`)**:
    * 타겟에게 `OnCaughtByMonster`를 호출해 사망 처리를 알립니다.
    * `ExecutionMontage` 애니메이션을 재생합니다.
3. **상태 전환**: 처형 애니메이션이 끝나면 **`Menace`** 상태로 넘어갑니다.

### 😡 Menace (위협)
플레이어를 처치한 직후의 "후딜레이" 또는 승리 포즈 상태입니다.

* 지정된 `MenaceTime`(기본 3초) 동안 대기합니다.

### 🔄 상태 전이도 (State Transition Diagram)
몬스터의 모든 상태가 어떤 조건에 의해 연결되고 변화하는지를 보여주는 전체 흐름도입니다.
```mermaid
stateDiagram-v2
    direction LR

    %% 상태 별칭 정의
    state "Idle (Patrol)" as Idle
    state "Eye Chase (시야)" as EyeChase
    state "Ear Chase (청각)" as EarChase
    state "Attack (처형)" as Attack
    state "Menace (위협)" as Menace
    state "Stunned (기절)" as Stunned
    state "Special (특수)" as Special

    %% 시작점
    [*] --> Idle

    %% Idle에서의 분기
    Idle --> EyeChase : 플레이어 발견 (시야)
    Idle --> EarChase : 소리 감지 (청각)
    Idle --> Stunned : 약점 피격
    Idle --> Special : 강제 트리거 (블루프린트)

    %% 추격 상태 로직
    EyeChase --> Attack : 공격 사거리 진입
    EyeChase --> Idle : 타겟 완전 상실 (시간초과)
    EyeChase --> Stunned : 약점 피격

    EarChase --> EyeChase : 도중 플레이어 발견 (Hybrid)
    EarChase --> Idle : 도착 후 발견 실패 (시간초과)
    EarChase --> Stunned : 약점 피격

    %% 공격 및 위협 로직
    Attack --> Menace : 처형 완료 (애님 종료)
    Menace --> Idle : 위협 종료 (시간초과)

    %% 기타 상태 복귀 로직
    Stunned --> Idle : 기절 종료 (시간초과)
    Special --> Idle : 로직 종료 (Finish 호출)

    %% 주석: 대부분의 상태에서 약점 피격 시 Stunned로 전이될 수 있음
    note right of Stunned : 대부분의 활동 상태에서 약점 피격 시 즉시 전이
```