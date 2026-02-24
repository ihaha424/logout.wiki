# 0️⃣ 개요

---

이번 프로젝트에서는 여러 유형의 몬스터 AI가 요구되었으며, 각 AI는 서로 다른 감지 방식, 행동 능력, 그리고 환경 상호작용을 수행해야 했습니다. 기존의 단순한 Patrol/Chase 중심 구조만으로는 이러한 요구사항을 충족하기 어려웠기 때문에, **입력(Input)·상태(State)·행동(Action)을 최대한 분리하고 조합형으로 확장 가능한 AI 프레임워크**를 설계하고 구현하였습니다.

이 프레임워크는 Unreal Engine의 **BehaviorTree, Gameplay Ability System(GAS), Perception, Collision, NavLink, Animation** 시스템을 기반으로 하며, 필요한 부분은 커스텀하여 통합적으로 구성하였습니다. 이러한 구조를 통해 이후 추가된 **6종 이상의 몬스터 AI를 신속하게 제작·확장**할 수 있었고, 다양한 기획 변경에도 유연하게 대응할 수 있었습니다.

---

# 1️⃣ 설계 목표 – "확장 가능한 조합형 AI”

![image.png](attachment:decbb04b-3ef1-45dc-81ec-634aa6018f88:image.png)

---

AI 시스템을 설계할 때 가장 중요하게 생각한 부분은 **유연성과 확장성**이었습니다.

기획 변경이 잦은 환경에서 AI의 행동을 전부 상속 기반으로 관리할 경우, 종류가 늘어날수록 관리 비용이 기하급수적으로 증가하는 문제가 있었습니다. 이를 해결하기 위해 다음과 같은 설계 철학을 기반으로 접근하였습니다.

---

### 🔵 **AI의 입력(Input)·상태(State)·행동(Action)의 분리**

Perception/Trigger(입력) → BehaviorTree(상태) → GAS Ability(행동)

세 영역을 분리함으로써 개별 기능만 수정해도 전체 AI 로직이 안정적으로 유지될 수 있도록 구조화하였습니다.

---

### 🔵 **AI의 모든 행동을 GAS Ability로 통합하였습니다**

플레이어와 동일한 규칙으로 행동하도록 설계하여,

- 애니메이션
- 사운드
- VFX
- Replication
- 조건(태그)

와 같은 요소들을 하나의 Ability 단위로 패키징할 수 있었습니다.

---

### 🔵 **어떤 AI든 ‘행동 조합’만으로 빠르게 제작 가능한 구조를 구축하였습니다**

기본 상태와 Ability만 설정하면, WellHearing → Runner → Mask → Scanner 와 같이 완전히 다른 성향의 AI도 짧은 시간 안에 제작할 수 있도록 설계하였습니다.

---

### 설계 목표

- 입력(Input), 상태(State), 행동(Action)을 **최대한 분리**하여 기능 간 의존도를 낮춥니다.
- 행동은 모두 **GAS Ability로 통합**해 BehaviorTree 로직을 단순화합니다.
- Perception–BT–GAS–Animation이 **각자의 역할에 집중할 수 있도록 모듈화**합니다.
- 어떤 AI든 “행동 조합”만으로 빠르게 제작할 수 있도록 **조합형 구조**를 지향합니다.

---

# 2️⃣ 핵심 구성 요소 – BT, GAS, Perception의 통합

---

## **(1) 입력(Input) – Perception + Custom Logic**

![image.png](attachment:16fd97cd-e556-4111-ab55-ca4e93ad5a63:image.png)

AI에게 입력이 주어지는 경우는 주로 Perception, Collision, Event Trigger 3가지입니다.
입력으로 주어진 신호들은 Character과 Controller에서 우선순위 및 커스텀 로직에 맞게 정리 된 이후, 현 상태에 대한 데이터들을 Behaivor Tree의 Black Board로 전달하게 됩니다.

이 과정에서 발생하는 문제점과 해결책

1. UE Perception은 “지속 감지”가 불가능
    
    : Stimulus Begin/End 이벤트만 존재 → AI가 실제로 감지 중인지 알 수 없음
    
    ➡ Stimulus Array 저장 → Tick 기반 유지시간 체크 → 우선순위 계산 후 Blackboard 갱신
    
2. Sight/Hearing 우선순위 제어 불가
    
    : 가까운 플레이어 vs 멀지만 큰 소리 → 판단 기준 없음
    
    ➡ 감각 종류 + 거리 + 강도 + AI 타입을 기반으로 가중치 계산하여 최종 자극 결정
    
3. Perception만으로는 환경 상호작용 부족
    
    : Ex> 문 파괴, Runner 돌진 충돌, NavLink 통과, 장애물 체크
    
    ➡ Collision/Overlap/NaviProxy 기반 입력을 별도 Input으로 처리 Perception과 함께 Character, Controller에서 우선순위 통합
    

이 로직을 **`Character & Controller`**에서 정제하는 **`Custom Logic`**을 구현하여, 감지된 신호들을 하나의 최종 상태로 정제해 **`Behavior Tree`**로 넘겨주는 구조를 구축했습니다.

---

## **(2) 상태(State) – Behavior Tree 기반 상태 머신**

BT를 단순한 “트리”가 아니라 **상태 머신처럼 동작**하도록 설계했습다.

상태 전환은 다음과 같이 이루어집니다.

```cpp
UENUM(BlueprintType)
enum class EAIBaseState : uint8
{
    Default		UMETA(DisplayName = "Default"),
    Suspicion	UMETA(DisplayName = "Suspicion"),
    Combat		UMETA(DisplayName = "Combat"),
	  Stun		  UMETA(DisplayName = "Stun"),
	  Die       UMETA(DisplayName = "Die"),
};
```

![image.png](attachment:174f173e-d657-4be5-91d9-9923c4ed852c:image.png)

`BTS_AIStimulusMonitor` 서비스를 이용하여서 BT의 전체적인 상태를 관리 할 수 있도록 설계하였다.

- `BTS_AIStimulusMonitor` 수치 조절 값
    
    ![image.png](attachment:123a9ed7-a7c6-4857-aed5-1017650cd99b:image.png)
    

또한, 상태 전환 시마다 Tag·Blackboard·데이터 초기화를 처리하는 별도의 Helper 시스템을 구축해, 상태 간 충돌 없이 자연스러운 흐름을 유지하였습니다.

### Behavior Tree 추가 사항 
(**Custom Composite Node & Custom GAS Task Node)**

<aside>

## Custom Node 확장 (BT + GAS 연동)

---

### **Custom GAS Task Node**

🔴 **설계 목표**

- BT Task와 GAS의 GameplayTag 연동
- 특정 태그 조건에 따라 Task 실행 결과를 유연하게 제어

🔴 **구현 클래스: `UBTT_GASBaseTask`**

- **TagCheckPhase** : 태그 검사 시점 지정 (Execute, Tick, Both)
- **EGASTagCheckMode** : 태그 매칭 시 Task 처리 방식 정의
    - `Fail` : 태그 있으면 실패
    - `Succeed` : 태그 있으면 성공
    - `Wait` : 태그 유지되는 동안 대기
    - `Abort` : 태그 매칭 시 Task 중단
    - `Exception` : 별도 예외 처리 함수 실행

```cpp
EGASTagCheckMode UBTT_GASBaseTask::EvaluateTagBlocking(UAbilitySystemComponent* ASC)
{
   auto GetPriority = [](EGASTagCheckMode Mode)
    {
        switch (Mode)
        {
        case EGASTagCheckMode::Exception:   return 5;
        case EGASTagCheckMode::Abort:       return 4;
        case EGASTagCheckMode::Fail:        return 3;
        case EGASTagCheckMode::Wait:        return 2;
        case EGASTagCheckMode::Succeed:     return 1;
        default:                            return 0;
        }
    };
		EGASTagCheckMode BlockResult = EGASTagCheckMode::None;
		if (BlockTagMode != EGASTagCheckMode::None)
		{
		    const bool bHasBlock = ASC->HasAnyMatchingGameplayTags(FGameplayTagContainer::CreateFromArray(BlockTags));
		    if (bHasBlock) BlockResult = BlockTagMode;
		}

		EGASTagCheckMode RequiredResult = EGASTagCheckMode::None;
		if (RequiredTagMode != EGASTagCheckMode::None)
		{
		    const bool bMissingRequired = !ASC->HasAllMatchingGameplayTags(FGameplayTagContainer::CreateFromArray(RequiredTags));
		    if (bMissingRequired) RequiredResult = RequiredTagMode;
		}

		// 우선순위 비교
		return GetPriority(BlockResult) >= GetPriority(RequiredResult) ? BlockResult : RequiredResult;
}
```

🔴 **특징**

- GAS 태그 상태를 BT Task 실행 로직에 직접 반영
- 태그 기반의 Block / Require 조건을 **Task 단위에서 제어** 가능
- 예:
    - `BlockTags`에 "State.Stun"이 있으면 → AI 행동 중단
    - `RequiredTags`에 "CanAttack"이 없으면 → Task 실패

## **✨** 성과

- **Task Node 확장**
    - GAS와 BT의 **완벽한 연결점 제공**
    - 태그 기반의 세밀한 상태 제어 가능 → AI 의사결정의 정밀도 향상

---

### **Custom Composite Node**

🔴 **문제 상황**

UE5 기본 `UBTCompositeNode`의 InstanceMemory는 `FBTCompositeMemory`와 같은 메모리 공간을 공유 → 커스텀 메모리를 추가할 경우 충돌 발생.

🔴 **해결 방식**

Offset을 적용하여 `FBTCompositeMemory` 뒤쪽부터 커스텀 메모리를 안전하게 할당하도록 설계.

```cpp
uint8* GetCompositeNodeMemory(FBehaviorTreeSearchData& SearchData, const UBTNode* Node, int32 InstanceIdx) const
{
    uint8* BaseMemory = nullptr;
    if (bUseInstanceMemory)
    {
        BaseMemory = (uint8*)SearchData.OwnerComp.GetNodeMemory(Node, InstanceIdx);
        BaseMemory += sizeof(FBTCompositeMemory); // Offset 적용
    }
    return BaseMemory;
}

uint16 GetMyInstanceMemorySize(uint16 size) const
{
    bUseInstanceMemory = true;
    return Super::GetInstanceMemorySize() + size;
}
```

🔴 **결과**

- 안전하게 InstanceMemory 사용 가능
- 이를 기반으로 `UBTC_Repeat`, `UBTC_RandomSelector` 구현

---

## **✨** 성과

- **Composite Node 확장**
    - 기본 메모리 구조 제약 극복
    - RandomSelector / Repeat 같은 고급 BT Composite 구현 가능
</aside>

---

## **(3) 행동(Action) – Gameplay Ability System**

AI의 대부분의 행동은 GAS Ability로 처리되며, BehaviorTree는 단순히 Ability를 트리거하는 역할만 수행합니다.

- `GA_MeleeAttack`, `GA_OpenDoor` , `GA_SmashObstacle` , `GA_ChaseActor` , `GA_InteractActor` , `GA_PlayMontage` , `GA_SacnPlayer` , `GA_Rush` , `GA_Headache` …

이 덕분에 “**AI 행동 로직을 BT에서 제거**”하여 유지보수가 쉬워졌습니다.

또한 Tag를 기반으로 AI들을 관리 하기 때문에 Character에 대한  이벤트 또한 손 쉽게 커스텀 할 수 있었습니다.

```cpp
// Tag기반 AI상태 변환시 바인드된 이벤트 함수
UFUNCTION(BlueprintCallable, Category = "AI")
void ResetDataForState(const FGameplayTag Tag, int32 TagCount);

// 상태에 따라 호출 되는 함수
UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "AI")
void ResetDataForEnterState(EAIBaseState state);
UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "AI")
void ResetDataForExitState(EAIBaseState state);
```

---

# 3️⃣ **AI 종류별 확장 사례**

- 아래 AI들은 **입력–상태–행동이 분리되었기 때문에** 짧은 시간 안에 다양한 패턴으로 구현할 수 있었습니다.
    
    ## ① WellHearing
    
    기본형 AI, 순찰/의심/추격/공격/스턴/사망의 전형적인 구조.
    
    ## ② Speaker
    
    WellHearing의 기본 행동 + 주기적 발작 Ability 추가.
    
    ## ③ Runner
    
    - 전투 진입 시 플레이어를 조준 후
    - 빠른 돌진 Ability 실행
    - 충돌 시 문/장애물 파괴
    
    BT는 거의 수정 없이, Ability 조합만으로 구현.
    
    ## ④ Mask
    
    - Default/Suspicion에서 문을 통과
    - Combat에서는 문 통과 불가
    - 공격 후 사라졌다가 일정 시간 후 리스폰
    
    Tag 조건 조합으로 구현.
    
    ## ⑤ Crawler
    
    - Idle 상태에서 움직이지 않음
    - 의심 시 플레이어를 응시
    - 전투 행동만 Active
    
    ## ⑥ Scanner(보스)
    
    - Scan Ability로 모든 플레이어 위치 추출
    - 다른 AI를 공격해 죽일 수 있음 (기본 감지 데이터 추가)
    - Stun 회복 시 버서커 모드 전환(Tag 기반)

---

# 4️⃣ **성과 및 결과**

### 🟢 구조적 개선

- 입력(Input), 상태(State), 행동(Action) 분리
- BT·GAS·Character(Perception)의 유기적 통합
- 기획 변경에 대한 대응 속도 대폭 개선
- 디버깅 난이도 감소 (모듈 단위 확인 가능)

### 🟢 개발 생산성 증가

- 6종 이상의 AI를 **짧은 기간 내 안정적으로 구현**
- 행동 추가 시 Ability를 추가함
- Ability 기반 조합으로 신규 패턴 생산 속도 증가

### 🟢 플레이어 경험 강화

- 문 열기/파괴, 돌진, 스턴, 발작 등 개성 있는 행동으로 몰입감 강화
- AI 반응성이 좋아지고, 패턴 인지가 쉬워짐
- 보스 AI가 다른 AI를 공격하는 등 “예측 불가능한 상호작용” 구현

---

# ⭐ **최종 요약**

**입력(Perception·Collision) → 상태(BT) → 행동(GAS)** 구조를

**최대한 분리하고 모듈화함으로써,
어떤 종류의 AI든 Ability 조합만으로 빠르게 제작할 수 있는
조합형 AI 프레임워크를 구축하였습니다.**

이는 프로젝트 중 수많은 기획 변경과 신규 AI 추가에도
안정적으로 대응할 수 있는 강력한 기반이 되었으며,

최종적으로 6종 이상의 AI를 단기간에 구현하고 유지보수성을 크게 향상시켰습니다.