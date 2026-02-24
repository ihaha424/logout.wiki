<img width="344" height="194" alt="image" src="https://github.com/user-attachments/assets/fea5d3a8-681c-447a-b585-05215d2f998f" />

AI가 이동 중 문이나 장애물과 같은 환경 오브젝트를 만났을 때, 멈추거나 비정상적으로 우회하지 않고 **상황에 맞는 상호작용을 수행한 뒤 이동을 이어갈 수 있도록** NavLink와 GAS Ability를 결합한 시스템입니다.

NavLink는 상호작용이 필요한 지점을 알려주는 역할만 수행하며, 실제 행동(열기 / 파괴)은 AI 상태에 따라 Ability에서 처리하도록 구성하였습니다.

---

## 문제와 접근 방식

기존 AI 이동에서는 문이 닫혀 있거나 상태가 바뀌었을 때, 내비게이션이 즉시 반영되지 않아 이동이 부자연스러운 문제가 있었습니다.

초기에는 NavLinkProxy Actor를 ChildActor로 재사용하려 했으나, ChildActor 구조에서는 SmartLink가 내비게이션 등록 시점 생성되지 않는 문제가 발생하였습니다.

이를 해결하기 위해 Actor 기반 ChildActor를 사용하지 않고**, UNavLinkCustomComponent를 상속하여 Component로** Actor에서 직접 생성 하였습니다.

---

## 핵심 구현

`UNavLinkCustomComponent`를 상속한 전용 컴포넌트를 제작하여, 문이나 장애물 Actor에 부착하면 해당 Actor가 직접 SmartLink를 제공하도록 구성하였습니다.

- GameplayTagNavLinkComponent.h
    
    ```cpp
    // GameplayTagNavLinkComponent.h
    
    #pragma once
    
    #include "CoreMinimal.h"
    #include "NavLinkCustomComponent.h"
    #include "GameplayTagContainer.h"
    #include "GameplayTagNavLinkComponent.generated.h"
    
    class UNavModifierComponent;
    
    UCLASS(ClassGroup = (Custom), meta = (BlueprintSpawnableComponent))
    class NEW_THEPHANTOMTWINS_API UGameplayTagNavLinkComponent : public UNavLinkCustomComponent
    {
        GENERATED_BODY()
    
    public:
        UGameplayTagNavLinkComponent();
    
        virtual void BeginPlay() override;
    
        UPROPERTY(VisibleAnywhere, BlueprintReadWrite)
        TObjectPtr<UNavModifierComponent> NavModifier;
    
        UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "GAS")
        FGameplayTag AbilityTag;
    
        UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "GAS")
        TObjectPtr<AActor> TargetActor;
    
        UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "GAS")
        FVector LinkStartPos;
        UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "GAS")
        FVector LinkEndPos;
    
        UFUNCTION()
        void HandleSmartLinkReached(UNavLinkCustomComponent* LinkComp, UObject* PathingAgent, const FVector& DestPoint);
    
        UFUNCTION(BlueprintCallable)
        void NavProxyEnabled(bool Setbool);
    };
    
    ```
    

---

### SmartLink → GAS 이벤트 연결

AI가 SmartLink에 도달하면 ASC로 GameplayEvent를 전달하여 Ability 실행으로 이어지도록 하였습니다.

- AbilityTag를 기준으로 이벤트 전달
- Ability 실행에 필요한 정보는 `FGameplayEventData`로 전달

이 과정에서 AI마다 필요한 값이 다르기 때문에, 인터페이스를 통해 AI가 직접 이벤트 데이터를 제공하도록 구성하였습니다.

```cpp
class NEW_THEPHANTOMTWINS_API IGameplayEventDataExistByTag
{
	GENERATED_BODY()

	public:
	UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "GameplayEventDataExist")
	bool GetGameplayEventData(FGameplayTag AbilityTag, FGameplayEventData& GameplayEventData, AActor* Target) const;
};
```

<img width="1972" height="1191" alt="image" src="https://github.com/user-attachments/assets/d7df6e92-6f9b-46b3-b7f8-b9cb119ba45f" />

(AI에서 GetGameplayEventData를 상속받아 입력되는 Tag에 따른 데이터를 만들어서 리턴하는 과정)

---

### AI 상태에 따른 상호작용 분기

Ability에서는 AI 상태와 문 상태에 따라 행동을 분기합니다.

- 잠긴 문: 상호작용 불가
- 닫힌 문: 문을 열고 이동
- 열린 문: 추가 상호작용 없이 통과
- 전투 상태: 문을 파괴하여 이동

문을 파괴할 경우, `EventMagnitude`에는 **문을 부수기 위한 타격 애니메이션 횟수**를 전달하여

**AI 종류에 따라 다른 파괴 연출**이 가능하도록 하였습니다.

---

### 문 상태 변화에 따른 NavMesh 반영

문이 열리거나 닫힐 때, NavModifier와 NavLink 활성 상태를 제어하여

AI 경로가 즉시 갱신되도록 구성하였습니다.

<img width="1146" height="1044" alt="image" src="https://github.com/user-attachments/assets/184200cf-cb67-4bee-9094-a32943f172b8" />