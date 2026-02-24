# 개요
멀티플레이 환경에서 **UI 동기화 방식의 복잡함과 RPC 의존성 문제를 해결하기 위해**, Net UI Manager(PlayerController 기반 UI 관리 모듈)를 설계·구현했습니다.

이 시스템은 UI의 표시 대상에 따른 동기화 방식(Local, Multicast, Host Only, AllExceptSelf)을 **하나의 공통 인터페이스로 정리하여**, 호스트와 클라이언트 모두에서 UI를 일관성 있게 제어할 수 있도록 구성했습니다.

- UI 전파 로직이 단일화되어 **RPC·오너십 규칙을 직접 처리할 필요가 없어짐**
- 네트워크 상황에 따라 **위젯 활성화를 자동 분기 처리**하여 개발 효율 향상
- 재사용 가능한 위젯 테이블 기반으로 **UI 관리 부담 감소**
- 멀티플레이 환경에서도 **UI 표시·비표시의 일관성** 확보
<img width="1634" height="956" alt="image" src="https://github.com/user-attachments/assets/6484f543-715a-408d-8e0c-971c3033afac" />  

---  
# 구현 방법  

---

1. **멀티 환경 지원**
    1. 호스트, 각 클라이언트에서 동일한 API로 UI를 제어해야 한다.
2. **다양한 동기화 타입 지원**
    1. LocalClient, Multicast, OnlyHost, AllExceptSelf 같은 패턴을 지원.
3. **위젯 재사용**
    1. 이미 생성된 UUserWidget을 등록해두고, 필요할 때 `AddToViewport / RemoveFromParent`만 바꾸는 구조.
    2. 같은 위젯을 사용 하면서 데이터만 변동시켜준다.

---

### 전체 구조

- **AUIManagerPlayerController**
    - 각 PlayerController가 가지고 있는 Net UI 진입 포인트.
    - 로컬 컨트롤러일 때만 `UUIManager`를 생성하고 초기화.
    - 사용자에게 직접 제공되는 부분으로 Blueprint 호환이 되어 있다.
    - 제공되는 API
        
        ```cpp
        void RegisterWidget(const FString& Key, UUserWidget* Widget, int32 Order = 0);
        void UnregisterWidget(const FString& Key, UUserWidget* Widget);
        bool IsRegisterWidget(const FString& UIKey) const;
        void SetWidget(const FString& UIKey, bool bActive, EMessageTargetType TargetType);
        UUserWidget* GetWidget(const FString& UIKey) const;
        ```
        
- **UUIManager (UObject)**
    - `TMap<FString, FUIInformation>` 형태의 내부 테이블을 가지고 UI Key 문자열로 위젯을 등록/제거/조회/활성화 관리.
- **EMessageTargetType**
    - LocalClient / Multicast / OnlyHost / AllExceptSelf 로 네트워크 동기화 방식을 추상화.
    
    ```cpp
    UENUM(BlueprintType)
    enum class EMessageTargetType : uint8
    {
    	Multicast		UMETA(DisplayName = "All Clients (Multicast)"),
    	LocalClient		UMETA(DisplayName = "Local Client Only"),
    	OnlyHost		UMETA(DisplayName = "Host Only"),
    	AllExceptSelf	UMETA(DisplayName = "All Except This Client")
    	// TargetClient  UMETA(DisplayName = "Specific Target Client") // This is Known Other PC. Our Game is not Necessary...
    };
    ```
    

---

### 사용 흐름

1. 게임 코드나 블루프린트에서
    
    `PC->SetWidget("SomeUI", true, EMessageTargetType::Multicast);` 처럼 호출.
    
2. `AUIManagerPlayerController` 내부에서
    - 자신이 서버인지 클라이언트인지에 따라
        
        `HandleServerSetWidget` / `HandleClientSetWidget` 으로 분기.
        
3. 서버일 경우
    - LocalClient: 호출한 PC만 로컬에서 UI 활성화
    - Multicast: 모든 PlayerController를 순회하며 `S2C_ShowUI` RPC 호출
    - OnlyHost: 첫 번째 PlayerController(Host)에게만 표시
    - AllExceptSelf: 호출자 본인을 제외한 모든 PC에게 표시
4. 클라이언트일 경우
    - LocalClient: 자신의 로컬 UI만 변경
    - 나머지 타입은 `C2S_ShowUI` RPC로 서버에 요청 → 서버에서 다시 동기화 처리
5. 최종적으로 각 로컬 컨트롤러에 붙은 `UUIManager`가
    
    등록된 UI 위젯을 `AddToViewport` / `RemoveFromParent`로 제어.
    

이 구조 덕분에, “누구에게 어떤 UI를 보여줄지”는 **TargetType만 바꾸면 공통 로직으로 처리**됩니다.