# **Custom GAS Task Node**

**목표**

- BT Task와 GAS의 GameplayTag 연동
- 특정 태그 조건에 따라 Task 실행 결과를 유연하게 제어

**특징**

- GAS 태그 상태를 BT Task 실행 로직에 직접 반영
- 태그 기반의 Block / Require 조건을 **Task 단위에서 제어** 가능
- 예시:
    - `BlockTags`에 "State.Stun"이 있으면 → AI 행동 중단
    - `RequiredTags`에 "CanAttack"이 없으면 → Task 실패

**구현 클래스: `UBTT_GASBaseTask`**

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

## 결과

- **Task Node 확장**
    - GAS와 BT의 **연결점 제공**
    - 태그 기반의 세밀한 상태 제어 가능 → AI 의사결정의 정밀도 향상

---

# **Custom Composite Node**

**문제 상황**

UE5 기본 `UBTCompositeNode`의 InstanceMemory는 `FBTCompositeMemory`와 같은 메모리 공간을 공유 → 커스텀 메모리를 추가할 경우 충돌 발생.

**해결 방식**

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

**결과**

- 안전하게 InstanceMemory 사용 가능
- 이를 기반으로 `UBTC_Repeat`, `UBTC_RandomSelector` 구현