플레이어와 동일한 규칙으로 행동하도록 설계하여,

- 애니메이션
- 사운드
- VFX
- Replication
- 조건(태그)

와 같은 요소들을 하나의 Ability 단위로 패키징할 수 있었습니다.

### **어떤 AI든 ‘행동 조합’만으로 빠르게 제작 가능한 구조를 구축하였습니다**

AI의 대부분의 행동은 GAS Ability로 처리되며, BehaviorTree는 단순히 Ability를 트리거하는 역할만 수행합니다.

- `GA_MeleeAttack` : 근접 공격 (Montage + 데미지 처리)
- `GA_OpenDoor` & `GA_SmashObstacle` : IInteractable 인터페이스와의 상호작용 + Animation
- `GA_ChaseActor` : 추격 Animation + 추격시 대상에게 Effect 적용
- `GA_InteractActor` : IInteractable 인터페이스와의 상호작용 + 조건에 따른 다음 GA실행
- `GA_PlayMontage` : 특정 몽타쥬 실행(TODO: Event 만든거 넣기)
- `GA_SacnPlayer` : 현재 플레이어들을 순회 후 조건에 적합한 플레이어를 목표Actor로 넣기
- `GA_Rush` : 속도 및 가속도를 이용하여, 직선거리로 빠르게 돌진 및 충돌에 대한 콜백처리
- `GA_Headache` : 특정 애니메이션 및 사운드 출력
- …

이 덕분에 “**AI 행동 로직을 BT에서 제거**”하여 유지보수가 쉬워졌습니다.

추가적으로 ASC에서 이벤트를 실행 시킬때 필요한 데이터를 FGameplayEventData를 통해 전달 시키는 중 추가적으로 필요한 데이터를 추가적으로 구현하였습니다.

```cpp
// NamePayload.h

#pragma once

#include "CoreMinimal.h"
#include "UObject/NoExportTypes.h"
#include "NamePayload.generated.h"

UCLASS(BlueprintType)
class NEW_THEPHANTOMTWINS_API UNamePayload : public UObject
{
	GENERATED_BODY()
	
public:
	UPROPERTY(EditAnywhere, BlueprintReadWrite)
	FName Name;
};

---

// GA_PlayMontage.h
...
    if (TriggerEventData->OptionalObject)
    {
        const UNamePayload* Payload = Cast<UNamePayload>(TriggerEventData->OptionalObject);
        if (Payload)
        {
            MontageSectionName = Payload->Name;
        }
    }
...
```

### **AI 종류별 확장 사례**

기본 상태와 Ability만 설정하면, WellHearing → Runner → Mask → Scanner 와 같이 완전히 다른 성향의 AI도 짧은 시간 안에 제작할 수 있도록 설계하였습니다.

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