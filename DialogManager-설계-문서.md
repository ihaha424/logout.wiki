# 개요
대사·트리거·연출 데이터가 분산되어 관리되던 문제를 해결하기 위해 **Dialog Flow(진행)과 Dialog Data(콘텐츠)를 완전히 분리한 범용 Dialog System**을 설계·구현

Flow는 **트리 기반 LogicalID 구조**로 관리하고, 콘텐츠(UI/Sound/Trigger)는 **DataTable + 인터페이스 기반**으로 독립 처리하도록 설계함으로써 데이터 수정·확장·재사용성이 크게 향상

- Flow/Trigger/Data/UI가 명확히 분리된 **확장 가능한 구조 확보**
- 대사·트리거·연출 약 150여 개 데이터를 **단일 시스템에서 통합 관리**
- DataTable만 수정해도 연출 변경 가능 → **유지보수 효율 크게 상승**
- 다양한 스테이지 상황(튜토리얼, 구역 진입, 공통 트리거 등)에 쉽게 대응

<img width="1314" height="776" alt="image" src="https://github.com/user-attachments/assets/bd931648-0077-45c2-a31c-2e75ed040361" />

---
이 프로젝트에서는 다이얼로그 관련 로직이 기존에는 **필요 시 UI를 직접 띄우는 수준**에 머물러 있었고, 대사·트리거·연출 정보가 여러 Blueprint에 흩어져 있어 **데이터 수정·관리 난이도와 재사용성이 모두 낮은 상태**였습니다.
기획에 따라 다양한 Dialog들이 추가가 되면서, **어떤 프로젝트에서도 공통적으로 활용할 수 있는 범용 Dialog System**을 구축하는 것을 목표로 했습니다.

특히, 게임의 구조가 바뀌더라도 적용할 수 있도록

- **LevelPath 기반의 계층형 Dialog Flow 트리**,
- **LogicalID 기반의 통합 데이터 접근 구조**,
- **Widget/Sound/Trigger와 완전히 분리된 소비자 계층**,
- **클라이언트 프로그래머가 빠르게 연출을 조합할 수 있는 인터페이스**

를 설계하는 데에 중점을 두었습니다.

> (참고: 이번 프로젝트에서는 루트 → 통합 레벨 → 스테이지(Tutorial/Stage1/Stage2) 구조만 사용했으나, 시스템 자체는 더 확장된 Depth에서도 동작하도록 설계했습니다.)
> 

---

# 구현 방법

---

Dialog System은 3계층으로 구성됩니다.

---

## **3-1. Dialog Flow 트리 (FDialogNode)**

- Node는 LogicalID만 저장하며 데이터는 포함하지 않음
- Flow는 이벤트 기반으로 제어하며 자동 흐름은 필요에 따라 구현 가능
- TriggerEvent는 Flow와 별개로 **LevelPath에 귀속**
    
    → Depth=1의 TriggerEvent, Depth=2의 TriggerEvent 등
    
- 트리는 **게임 실행 시 최초 1회 전체 빌드**
    
    (원하면 특정 레벨만 선택적으로 빌드 가능)
    

<img width="1314" height="776" alt="image" src="https://github.com/user-attachments/assets/6691aba9-be15-44e9-b918-803c4386a08a" />

### 🟢 트리를 사용한 이유

- 이번 프로젝트는 구조가 단순했지만,
    
    **다른 프로젝트에서도 바로 확장해 사용할 수 있는 범용 설계**를 목표했습니다.
    
- 레벨 구조(Depth)에 따라 공통 대사와 전용 대사를 나누기 쉬워 집니다.
- 하위 노드를 재사용할 수 있어 복잡한 스토리 구조에도 대응 가능합니다.

---

## **3-2. Database(DataTable)**

- LogicalID → Data Row 매핑
- 다양한 Row 타입(FDialogData, PopUp, MonsterInfo 등)을 **BP에서 사용 할 수 있도록 InstancedStruct 변환 제공**
- Widget/Sound/Trigger는 LogicalID 기반 Row만 받아 해석

### 🟢 LogicalID 설계 의미

LogicalID는 “**지금 이 상황에서 어떤 대사를 가져와야 하는지**”를 정확히 찾는 주소입니다.

- LevelPath + ID + bIsTrigger → 하나의 64bit 키로 만들어 저장
- 같은 ID라도 LevelPath가 다르면 다른 대사로 인식
- DB 구조가 바뀌더라도 LogicalID 기준 조회는 항상 동일
    
    → 데이터 구조가 변해도 흐름 제어가 깨지지 않는 안정성 확보
    

---

## **3-3. 사용 계층(Widget / Sound / Trigger)**

- `IDialogWidget::SetData`와 같이 Row 전달합니다.
- WidgetClass와 DB 매핑은 DatabaseAsset에서 관리하지만
    
    **Widget/Flow/Data는 구조적으로 완전히 분리되어 독립적으로 동작합니다.**
    

<img width="1010" height="750" alt="image" src="https://github.com/user-attachments/assets/8e078e9c-1ab2-4abf-ba68-450ea447ccf1" />

---

# 구현 예시
[[Dialog를 활용한 튜토리얼 진행 및 맵 상호작용 구현]]

---

# 구현 내용

---

### 주요 API – UDialogManager

- **Flow**
    - `NextSequence()`
    - `SetSequence()`
    - `GetSequence()`
- **DialogEvent**
    - 특정 LogicalID에 이벤트 바인딩 → Flow 시점에 실행
- **TriggerEvent**
    - `EventTrigger(Level, Index)`
    - Flow와 무관하게 LevelPath 기반 Trigger 호출

### 실제 사용 사례

1. **튜토리얼**
    - 특정 Sequence 도달 시 이동/행동 해금을 합니다.
    - 특정 행동 시 자동으로 NextSequence 호출을 합니다.
2. **챕터/스테이지 구역 진입 트리거**
    - 동일 행동이라도 Level에 따라 다른 대사/연출을 발생합니다.
3. **공통 Trigger 처리**
    - 피격, HP 감소, 정신력 감소 등의 공통 트리거를 상위 Level에 배치하여 재사용 합니다.

### Blueprint 사용 흐름

**`Trigger` → `DialogManager` 호출 → `LogicalID` 계산 → `DB` Row 조회 → `Widget/Sound/Trigger` 인터페이스 호출**

---

# 결과

---

### 데이터 통합 관리

- 캐릭터 공통 대사 약 100개
- 맵별 Trigger 약 20~30개
- 몬스터 도감 6종
- 이스터에그 10종
- 드론 전용 대사 약 10개
- 드론 전용 맵별 Trigger 약 10개
    
    → **모든 데이터를 하나의 Dialog System에서 관리 가능**
    

### 개발 효율 향상

- 대사 수정 시 Blueprint를 건드릴 필요 없이 DataTable만 변경하면 됨
- Sequence 삽입·삭제·재배치가 손쉬워짐
- Flow와 UI/Sound/Trigger가 완전히 분리되어 연출 제작 속도 증가
- 프로그래머 입장에서 **확장성·재사용성이 높은 기반 구조 확보**
