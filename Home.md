# 📖 몬스터 제작 가이드 (Monster Creation Guide)

이 프로젝트의 몬스터 시스템은 **데이터 기반(Data-Driven)** 설계를 따릅니다.
C++ 코드를 수정할 필요 없이 `DataAsset`과 `Blueprint` 설정만으로 새로운 몬스터를 제작할 수 있습니다.

---

## 1. 개요 (Overview)
모든 몬스터는 `ABaseMonster` 클래스를 상속받습니다.
* **스펙 정의**: `MonsterDataAsset`을 사용하여 체력, 속도, 감지 범위, 모델 등을 설정합니다.
* **로직 처리**: `FSM`(상태 머신), `Sensing`(감각), `Status`(수치) 컴포넌트가 자동으로 AI를 제어합니다.

---

## 2. 제작 단계 (Step-by-Step)

### Step 1: 몬스터 데이터 에셋 생성
가장 먼저 몬스터의 "스펙"을 정의합니다.

1. **Content Browser** 우클릭 → **Miscellaneous** → **Data Asset** 선택.
2. `MonsterDataAsset` 클래스 검색 후 선택.
3. 이름 지정 (예: `DA_Zombie_Basic`).
4. 생성된 에셋을 열고 속성 설정:
    * **Visual**: `MonsterMesh` (외형), `AnimBP` (애니메이션)
    * **Type**: `Visual`(시각), `Acoustic`(청각), `Hybrid`(복합)
    * **Range**: `BaseDetectionRange`(시야 거리), `ViewAngle`(시야각)
    * **Speed**: `BaseSpeed`(평상시), `ChaseSpeed`(추격시)

### Step 2: 몬스터 블루프린트 생성
1. **Content Browser** 우클릭 → **Blueprint Class**.
2. 부모 클래스로 **`BaseMonster`** 검색 및 선택.
3. 이름 지정 (예: `BP_Zombie_Basic`).

### Step 3: 데이터 연결 및 설정
1. 블루프린트 디테일 패널에서 **Monster Data** 카테고리를 찾습니다.
2. `Monster Data` 슬롯에 **Step 1**에서 만든 `DA_Zombie_Basic`을 할당합니다.
3. **Pawn** 섹션 → **Auto Possess AI**를 `Placed in World or Spawned`로 변경합니다.
4. **Compile**을 누르면 뷰포트의 몬스터 외형이 자동으로 변경됩니다.

---

## 3. 주요 컴포넌트 설명 (Components)

몬스터는 다음 3가지 핵심 컴포넌트로 동작합니다.

| 컴포넌트 | 역할 | 비고 |
| :--- | :--- | :--- |
| **MonsterStatusComponent** | 데이터 관리 | `DataAsset` 정보를 로드하고 이동 속도, 감지 범위 등의 수치를 관리합니다. |
| **MonsterSensingComponent** | 감각 시스템 | 시야(Raycast)와 청각(Listen)을 담당하여 플레이어를 탐지합니다. |
| **MonsterFSMComponent** | 행동 로직 | 상태 머신(Idle, Chase, Attack, Stun)을 관리하고 행동을 결정합니다. |

---

## 4. 디버깅 (Debugging)

에디터 및 플레이 중에 몬스터의 감지 범위를 시각적으로 확인할 수 있습니다.

* **에디터 상태**: 몬스터 액터를 선택하거나 `DataAsset` 값을 수정하면 즉시 **초록색 원(시야)**과 **빨간색 원(청각)** 범위가 갱신됩니다.
* **플레이 상태**: `BP_BaseMonster`의 디테일 패널에서 **Debug → Show Debug Range** 체크박스를 켜면 게임 중에도 범위가 표시됩니다.

---

## 5. 심화 행동 정의 (Advanced Behaviors)

기본 AI 외에 대기 모션이나 특수 패턴을 정의하는 방법입니다.

### 5-1. 패트롤 대기 행동 (`OnPatrolWaitStart`)
몬스터가 패트롤 지점에 도착해 대기하는 동안(WaitTime) 수행할 행동을 정의합니다.

1. `BP_BaseMonster`에서 **Functions → Override** 클릭.
2. **`OnPatrolWaitStart`** 함수 선택.
3. 원하는 로직 연결 (예: *두리번거리는 몽타주 재생, 소리 재생*).
    * *이 함수는 대기 시작 시 1회 호출됩니다.*

### 5-2. 특수 패턴 사용 (`Special State`)
컷씬, 변신, 특정 지형 상호작용 등 AI 로직을 잠시 멈추고 연출을 실행할 때 사용합니다.

**구현 흐름 (Workflow):**

1. **진입 (Start)**: `Set Monster State` 노드를 호출하고 상태를 **`Special`**로 설정합니다. (AI 자동 판단 중지)
2. **실행 (Execute)**: Timeline, Delay, Montage 등을 사용하여 원하는 연출을 수행합니다.
3. **종료 (Finish)**: 행동이 끝나면 반드시 **`Finish Special Ability`** 함수를 호출해야 합니다. (AI 로직 재가동 → Idle 복귀)

**블루프린트 예시:**
> `Event` → `SetState(Special)` → `Play Montage` → `Delay` → `FinishSpecialAbility`