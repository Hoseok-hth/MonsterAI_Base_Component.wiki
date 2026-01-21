# 👁️ 몬스터 센싱 컴포넌트 (Monster Sensing Component)

`MonsterSensingComponent`는 몬스터의 **"눈"과 "귀"** 역할을 담당하는 컴포넌트입니다.
주변 환경을 스캔하여 플레이어를 시각적으로 포착하거나, 소리가 발생한 위치를 감지하여 FSM(Finite State Machine)에 정보를 제공합니다.

---

## 1. 주요 기능 (Key Features)

이 컴포넌트는 크게 두 가지 감각 시스템을 처리합니다.

1.  **시각 감지 (Visual Sense)**: 거리, 시야각(FOV), 장애물 여부를 판단하여 타겟을 식별합니다.
2.  **청각 감지 (Auditory Sense)**: 외부에서 발생한 소음 이벤트를 수신하고, 소리의 발생 위치를 기억합니다.

---

## 2. 시각 감지 로직 (Visual Logic)

`CanSeeTarget(AActor* Target)` 함수를 통해 타겟이 몬스터의 시야 내에 있는지 3단계에 걸쳐 검증합니다.

### Step 1: 거리 검사 (Distance Check)
타겟과의 거리가 `BaseDetectionRange`(기본 감지 범위)보다 먼지 확인합니다. 범위 밖이라면 즉시 `false`를 반환합니다.

### Step 2: 시야각 검사 (Angle Check)
몬스터의 정면 벡터(`ForwardVector`)와 타겟을 향한 방향 벡터 사이의 각도를 계산합니다 (Dot Product).
타겟이 `ViewAngle`(시야각) 범위를 벗어나 있다면(뒤에 있거나 너무 측면에 있다면) 감지에 실패합니다.

### Step 3: 장애물 검사 (Occlusion Check via Raycast)
거리와 각도 조건이 충족되면, 타겟이 벽이나 장애물 뒤에 숨어있는지 확인하기 위해 **라인 트레이스(Line Trace)**를 수행합니다.
정확도를 높이기 위해 타겟의 단일 지점이 아닌 **3개의 높이 포인트**를 검사합니다.

* **검사 포인트**: 타겟 위치 기준 Z축으로 `+10.f`, `+45.f`, `+75.f` (발, 몸통, 머리 부근)
* 하나라도 장애물 없이 몬스터의 눈(`EyeHeight`)에서 타겟으로 연결된다면 **감지 성공(True)**으로 판정합니다.

> **디버그 시각화 (Debug):**
> * **초록색 선**: 장애물 없이 타겟을 성공적으로 감지함.
> * **빨간색 선**: 벽이나 장애물에 가려짐.

---

## 3. 청각 감지 로직 (Auditory Logic)

`ReportSound(FVector SoundLocation, float Loudness, float MaxRange,
	AActor* Instigator)` 함수를 통해 소리를 듣습니다.

1.  **소리 크기 계산**: `SoundLocation`과 몬스터의 위치를 통해 거리를 계산후, 거리 반비례로 실제 크기 결정합니다.
2.  **정보 갱신**: 몬스터의 `HearingThreshold`값과 비교해서 역치 이상의 소리임이 판정되면, `bHeardSound` 플래그를 `true`로 설정하고, `LastHeardLocation`에 좌표를 저장합니다.
    * *이 정보는 `MonsterFSMComponent`의 `EarChase` 상태에서 사용됩니다.*

---

## 4. 타겟 탐색 (Find Nearest Player)

`FindNearestPlayer()` 함수는 현재 월드에 존재하는 모든 플레이어(및 테스트용 더미 액터) 중 몬스터가 볼수 있는 가장 가까운 플레이어를 탐색합니다.

1.  **후보군 수집**: `PlayerController`를 순회하며 살아있는(`!IsDead`) 플레이어 폰을 찾습니다. 에디터 테스트를 위해 `Player` 태그가 있는 더미 액터도 포함합니다.
2.  **검증**: 후보군 중 `CanSeeTarget` 함수를 통과(시야 내 존재)한 대상들을 추려냅니다.
3.  **최단 거리 선택**: 시야에 보이는 대상 중 가장 거리가 가까운 대상을 반환합니다.

---

## 5. API 요약

| 함수명 | 리턴 타입 | 설명 |
| :--- | :--- | :--- |
| **`CanSeeTarget`** | `bool` | 특정 타겟이 시야(거리+각도+장애물) 내에 있는지 확인합니다. |
| **`FindNearestPlayer`** | `AActor*` | 시야 내에 있는 가장 가까운 플레이어를 찾아 반환합니다. |
| **`ReportSound`** | `void` | (외부 호출용) 몬스터에게 소리 이벤트를 전달합니다. |
| **`WasSoundHeard`** | `bool` | 최근에 소리를 들었는지 여부를 반환합니다. |
| **`GetLastSoundLocation`** | `FVector` | 마지막으로 들은 소리의 위치를 반환합니다. |