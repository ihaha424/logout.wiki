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

<img width="1928" height="704" alt="image" src="https://github.com/user-attachments/assets/e147ac5a-7327-4b99-9b59-c6832fdbbb95" />

`BTS_AIStimulusMonitor` 서비스를 이용하여서 BT의 전체적인 상태를 관리 할 수 있도록 설계하였다.

- `BTS_AIStimulusMonitor` 수치 조절 값
<img width="1092" height="407" alt="image" src="https://github.com/user-attachments/assets/5c44b8be-5e70-4702-8ba9-9906f8b2bcf0" />

    

또한, 상태 전환 시마다 Tag·Blackboard·데이터 초기화를 처리하는 별도의 Helper 시스템을 구축해, 상태 간 충돌 없이 자연스러운 흐름을 유지하였습니다.

추가적으로 `BTS_AIStimulusMonitor` 에서 상태를 판단하여 상태가 변경 될 시 GAS의 Tag또한 같이 변동 되도록 지원하였습니다.

```cpp
...
    FGameplayTag curTag = GetTagFromAIState(CurState);
    FGameplayTag nextTag = GetTagFromAIState(NextState);
    if (curTag.IsValid() && nextTag.IsValid())
    {
        ASC->RemoveReplicatedLooseGameplayTag(curTag);
	      ASC->AddReplicatedLooseGameplayTag(nextTag);
	      BB->SetValueAsEnum(AIStateKeyName, static_cast<uint8>(NextState));
    }
...
```

GAS의 Tag와 **Behavior Tree의** 상태를 같이 동기화 시켜 사용 함으로써, Tag를 이용한 Chracter에 대한 이벤트도 손 쉽게 커스텀 할 수 있었습니다.

- 코드 보기
    
    ```cpp
    // AIBaseCharacter.h
    
    // Tag기반 AI상태 변환시 바인드된 이벤트 함수
    UFUNCTION(BlueprintCallable, Category = "AI")
    void ResetDataForState(const FGameplayTag Tag, int32 TagCount);
    
    // 상태에 따라 호출 되는 함수
    UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "AI")
    void ResetDataForEnterState(EAIBaseState state);
    UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "AI")
    void ResetDataForExitState(EAIBaseState state);
    
    ---
    // AIBaseCharacter.cpp
    
     AbilitySystem->RegisterGameplayTagEvent(FTPTGameplayTags::Get().TPTGameplay_Character_AIState_Die)
         .AddUObject(this, &AAIBaseCharacter::ResetDataForState);
     AbilitySystem->RegisterGameplayTagEvent(FTPTGameplayTags::Get().TPTGameplay_Character_AIState_Stun)
         .AddUObject(this, &AAIBaseCharacter::ResetDataForState);
     AbilitySystem->RegisterGameplayTagEvent(FTPTGameplayTags::Get().TPTGameplay_Character_AIState_Default)
         .AddUObject(this, &AAIBaseCharacter::ResetDataForState);
     AbilitySystem->RegisterGameplayTagEvent(FTPTGameplayTags::Get().TPTGameplay_Character_AIState_Suspicion)
         .AddUObject(this, &AAIBaseCharacter::ResetDataForState);
     AbilitySystem->RegisterGameplayTagEvent(FTPTGameplayTags::Get().TPTGameplay_Character_AIState_Combat)
         .AddUObject(this, &AAIBaseCharacter::ResetDataForState);
    ```