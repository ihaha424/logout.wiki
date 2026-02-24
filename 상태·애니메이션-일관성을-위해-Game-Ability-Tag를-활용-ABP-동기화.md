**AI의 상태 판단 기준을 Gameplay Ability Tag로 통합**하고, Anim Blueprint는 이 태그만을 기준으로 동작하도록 구조를 설계했습니다.

---

### GameplayTag를 기준으로 AI 상태를 일관되게 전달

`FGameplayTagBlueprintPropertyMap`을 사용해 AnimInstance의 변수와 자동으로 연결했습니다.

- UAIBaseAnimInstance.h
    
    ```cpp
    // Fill out your copyright notice in the Description page of Project Settings.
    
    #pragma once
    
    #include "CoreMinimal.h"
    #include "Animation/AnimInstance.h"
    #include "GameplayEffectTypes.h"
    #include "AIBaseAnimInstance.generated.h"
    
    class UAbilitySystemComponent;
    
    UCLASS()
    class NEW_THEPHANTOMTWINS_API UAIBaseAnimInstance : public UAnimInstance
    {
    	GENERATED_BODY()
    	
    public:
    	virtual void InitializeWithAbilitySystem(UAbilitySystemComponent* ASC);
    
    protected:
    #if WITH_EDITOR
    	virtual EDataValidationResult IsDataValid(class FDataValidationContext& Context) const override;
    #endif
    
    	virtual void NativeInitializeAnimation() override;
    	virtual void NativeUpdateAnimation(float DeltaSeconds) override;
    
    protected:
    	UPROPERTY(EditDefaultsOnly, Category = "GameplayTags")
    	FGameplayTagBlueprintPropertyMap GameplayTagPropertyMap;
    
    };
    
    ```
    

<img width="840" height="629" alt="image" src="https://github.com/user-attachments/assets/a4b48b88-e0b0-46ef-b80f-f53145b81f1b" />

```cpp
#if WITH_EDITOR
#include "Misc/DataValidation.h"
#endif
...
#if WITH_EDITOR
EDataValidationResult UAIBaseAnimInstance::IsDataValid(FDataValidationContext& Context) const
{
	Super::IsDataValid(Context);

	GameplayTagPropertyMap.IsDataValid(this, Context);

	return ((Context.GetNumErrors() > 0) ? EDataValidationResult::Invalid : EDataValidationResult::Valid);
}
#endif
```

(에디터에서 GameplayTag-변수 매핑 오류를 미리 검증하기 위한 것)

---

### 태그 기반 FSM으로 애니메이션 상태 전환

Anim Blueprint에서는 태그로부터 동기화된 변수들을 사용해 FSM의 상태를 전환합니다.

- ActionState(None / Attack / OpenObstacle / SmashObstacle)는 태그를 기준으로 결정
- 이동 상태는 ActionState 내부에서 **속도 값 기반 1D Blend**로 처리
- 공격, 기절, 포효 같은 강한 액션은 FSM에 섞지 않고 **Montage**로 분리해 관리

이로 인해 상태 전이가 복잡해져도 애니메이션 흐름이 흔들리지 않도록 구성했습니다.

<img width="1603" height="1120" alt="image" src="https://github.com/user-attachments/assets/1951f33e-6f71-452f-9e1d-a6e9e45f7a34" />
---

### Slot + Montage로 액션 애니메이션 안정화

기본 이동/대기 포즈는 Cached Pose로 유지하고,

그 위에 Slot(`FullBody`)을 사용해 Montage를 합성하는 방식으로 구성했습니다.

이 구조를 통해:

- 이동 중에도 공격/기절 같은 연출을 자연스럽게 덮어쓸 수 있고
- FSM 구조를 복잡하게 늘리지 않아도 다양한 액션을 추가할 수 있었습니다.

<img width="1335" height="439" alt="image" src="https://github.com/user-attachments/assets/95ddb787-67a1-4c59-9605-358ac29b0f80" />
<img width="2313" height="291" alt="image" src="https://github.com/user-attachments/assets/4c8d5fc8-eab0-4a15-954c-5a933aa153ff" />
---

### AI 확장에 유리한 ABP 구조

공통 로직은 `ABP_AI_Base`에 두고,

개별 AI는 **Animation Graph Overrides**를 사용해 애니메이션만 교체하도록 설계했습니다.

그 결과:

- 새로운 AI를 추가할 때 Anim BP 로직을 다시 만들 필요가 없고
- 기존 AI의 수정도 공통 베이스를 통해 빠르게 반영할 수 있게 되었습니다.

AI Base를 중심으로 여러 AI를 빠르게 **제작·수정할 수 있는 구조**를 구축하여, 반복 작업과 **유지보수 비용을 크게 줄였습니다.**

---

### 애니메이션 변화 시 자연스러운 속도 보정

AI 상태 전환으로 이동 속도가 급격히 변할 때 발생하는 애니메이션의 부자연스러움을 해결하기 위해, **ABP에서 속도 값에 선형 보간(Lerp)을 적용해 애니메이션 속도를 부드럽게 보정**했습니다.

CharacterMovement의 `MaxAcceleration`이나 `BrakingDecelerationWalking`을 사용하는 방식은 실제 이동 속도까지 함께 느려지는 문제가 있어, 실제 이동 속도와는 별도로 **애니메이션에서 사용하는 Speed 값만 점진적으로 변화**하도록 구성했습니다.

<img width="1353" height="785" alt="image" src="https://github.com/user-attachments/assets/0aefe0f4-9ce0-4976-884a-6647de73109e" />