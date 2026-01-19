# 📊 상태 및 데이터 시스템 (Status & Data System)

이 프로젝트는 **데이터 에셋(DataAsset)**을 통해 몬스터의 스탯을 정의하고, **상태 컴포넌트(StatusComponent)**를 통해 이를 인게임에서 로드 및 관리하는 구조를 가집니다.

---

## 1. 몬스터 데이터 에셋 (MonsterDataAsset)

`UMonsterDataAsset`은 몬스터의 고유한 속성(외형, 속도, 감지 범위, 사운드 등)을 정의하는 정적 데이터 저장소입니다.
C++ 코드 수정 없이 에디터에서 쉽게 새로운 몬스터 타입을 생성할 수 있게 해줍니다.

### 주요 속성 (Properties)

| 카테고리 | 속성명 | 타입 | 설명 |
| :--- | :--- | :--- | :--- |
| **Visual** | `MonsterMesh` | SkeletalMesh | 몬스터의 외형 메시 |
| | `AnimBPClass` | AnimInstance | 적용할 애니메이션 블루프린트 |
| | `MeshScale` | FVector | 메시 크기 조정값 |
| **Type** | `MonsterType` | Enum | 몬스터 성향 (`Visual`, `Acoustic`, `Hybrid`) |
| | `WeaknessTags` | TagContainer | 약점 속성 태그 (예: `Weakness.Light`) |
| **Speed** | `BaseSpeed` | Float | 평상시 이동 속도 (기본: 450) |
| | `ChaseSpeed` | Float | 추격 시 이동 속도 (기본: 700) |
| **Range** | `BaseDetectionRange` | Float | 시각 감지 최대 거리 (기본: 1200) |
| | `ViewAngle` | Float | 시야각 (FOV, 기본: 90도) |
| | `BaseHearingRange` | Float | 청각 감지 범위 (기본: 1500) |
| | `AttackRange` | Float | 공격 가능 거리 (기본: 150) |
| | `ChaseRange` | Float | 추격 유지 최대 거리 (기본: 2000) |
| **AI / Logic** | `ArrivalRadius` | Float | 목표 지점 도착 판정 반경 |
| | `MenaceTime` | Float | 처형 후 위협 행동 지속 시간 |
| | `MaxLostTargetTime` | Float | 타겟 상실 후 추격 유지 시간 |
| | `StunnedTime` | Float | 기절 상태 지속 시간 |
| **Sound** | `IdleSound` / `ChaseSound` | SoundBase | 상태별 루프 사운드 |
| | `WalkSound` / `RunSound` | SoundBase | 이동 발소리 (AnimNotify에서 사용) |
| | `SoundVolume` | Float | 아이들/추격 사운드 볼륨 조절 |
| **Anim** | `ExecutionMontage` | AnimMontage | 플레이어 처형 시 재생할 몽타주 |
| | `StunnedMontage` | AnimMontage | 기절 시 재생할 몽타주 |

---

## 2. 몬스터 상태 컴포넌트 (MonsterStatusComponent)

`UMonsterStatusComponent`는 몬스터 액터(`BaseMonster`)에 부착되어 실제 게임 로직에서 데이터를 중개하는 역할을 합니다.

### 역할 및 기능
1.  **데이터 초기화 (`InitData`)**: 게임 시작 시(`BeginPlay`), 할당된 `MonsterDataAsset`의 값을 읽어와 컴포넌트 내부 변수에 저장합니다.
2.  **런타임 스탯 관리**: 게임 도중 속도가 변하거나 상태가 바뀌는 경우를 위해, 고정된 데이터 에셋 값이 아닌 컴포넌트의 변수를 사용합니다.
    * *예: `GetBaseSpeed()`는 현재 컴포넌트에 저장된 속도를 반환하며, 필요시 `SetBaseSpeed()`로 변경 가능.*
3.  **상태 플래그 관리**: FSM 로직 공유를 위한 런타임 상태 변수를 관리합니다.
    * `bIsSpecialActivate`: 특수 능력 활성화 여부
    * `bIsWaiting`: 패트롤 대기 중 여부

### 코드 접근 예시 (Usage Example)

다른 컴포넌트(FSM, Sensing)에서 몬스터의 스펙이 필요할 때, 직접 DataAsset에 접근하지 않고 StatusComponent를 경유합니다.

```cpp
// FSMComponent에서 몬스터의 공격 사거리를 가져오는 예시
if (StatusComponent)
{
    float Range = StatusComponent->GetAttackRange();
    if (Distance <= Range)
    {
        // 공격 실행
    }
}