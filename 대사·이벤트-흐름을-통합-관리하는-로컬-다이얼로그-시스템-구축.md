---

**직접 제작한 다이얼로그 시스템을 기반으로**, 튜토리얼부터 맵 탐색 과정까지 플레이어의 행동에 맞춰 **자연스럽게 게임 진행을 유도하는 경험**을 만드는 것을 목표로 구현했습니다.

다이얼로그를 단순한 설명 텍스트가 아니라,

- 플레이어의 입력을 확인하고
- 상황에 맞는 행동을 안내하며
- 맵 상호작용과 캐릭터 상태를 자연스럽게 연결하는 **콘텐츠 장치**로 활용했습니다.

---

# 튜토리얼 진행 – 플레이어 행동에 반응하는 다이얼로그

- 데이터 테이블
    
    https://docs.google.com/spreadsheets/d/1KCEPGgRVuZPlwyeoWZKqwvozvw1Av3UMdMC6bF0miI4/edit?gid=1141704846#gid=1141704846
    
    <img width="3077" height="1599" alt="image" src="https://github.com/user-attachments/assets/e01286fc-c17a-45d4-aded-9d67c2f41bb6" />
    

튜토리얼은 “다음 버튼을 눌러 넘기는 방식”이 아니라,

**플레이어가 실제로 행동했을 때만 다음 단계로 진행**되도록 구성했습니다.

- 플레이어가 **직접 움직이고, 입력하고, 시도하면서** 익히도록 유도
- 설명을 강제로 읽게 하지 않고, **행동 결과에 따라 안내 출력**
- 튜토리얼 중 불필요한 입력은 제한하여 집중도 유지

### 실제 진행 예시

- 이동 키(WASD)를 입력하면 다음 다이얼로그로 진행
- 달리기, 숙이기 등 주요 조작을 **입력 성공 여부 기준**으로 확인
- 특정 입력이 완료되기 전까지 다음 튜토리얼은 출력되지 않음

<img width="1317" height="1235" alt="image" src="https://github.com/user-attachments/assets/c1d9c72d-d16c-480e-8554-621c05a66313" />

- 세부 내용
    
    <img width="1535" height="460" alt="image" src="https://github.com/user-attachments/assets/6a2c6113-bdec-48bf-9b0b-d27126404894" />
    
    <img width="1310" height="747" alt="image" src="https://github.com/user-attachments/assets/2a5764b5-882b-4559-9fe0-c73647729fc7" />
    

---

# 맵 상호작용 다이얼 로그

- 데이터 테이블
    
    https://docs.google.com/spreadsheets/d/1coQwmdrRWQwCfNqV9eIpqLU21ij0vQP5p3Odb_TfZ5I/edit?gid=2039051762#gid=2039051762
    
    <img width="3465" height="1649" alt="image" src="https://github.com/user-attachments/assets/fe2afd14-3bdf-41df-bdcd-282908b7ec1a" />
    

---

## 아이템 상호작용에 사용한 다이얼로그

맵에 배치된 아이템과 상호작용할 때, 플레이어의 행동에 반응하는 짧은 다이얼로그를 출력하도록 구성했습니다.

### 실제 구현 예시

- 아이템 획득 시 상황 설명 또는 다음 목표 암시
- 아이템이 없거나 조건이 맞지 않을 경우 다른 대사 출력

Ex> 아이템 Box 상호작용시 다음 다이얼 로그 진행

<img width="1523" height="449" alt="image" src="https://github.com/user-attachments/assets/1137937e-18ba-415d-96ca-89e826f589f1" />

## 트리거 영역 기반 다이얼로그

특정 위치에 도달했을 때, 플레이어가 현재 상황을 인지할 수 있도록 **환경 설명용 다이얼로그**를 배치했습니다.

### 실제 구현 예시

- 특정 구역 진입 시 경고성 대사
- 중요한 장소에 접근했음을 알려주는 짧은 언급

<img width="2066" height="623" alt="image" src="https://github.com/user-attachments/assets/f989f98c-c264-4e86-8138-f2e394fe2097" />
<img width="2770" height="936" alt="image" src="https://github.com/user-attachments/assets/649c4d85-fbae-4e74-8466-42adc9d90a78" />

## 캐릭터 상태에 따라 달라지는 다이얼로그

같은 상황이라도 캐릭터의 상태에 따라 **출력되는 다이얼로그가 달라지도록 구성**했습니다.

### 적용 예시

- 특정 상태(멘탈 변화 등)에 반응하는 대사 출력
- 하나의 상황에서도 여러 대사 중 랜덤으로 선택되어 반복감 감소
- 상황에 따라 캐릭터의 감정 변화가 드러나도록 구성

### 실제 구현 예시

<img width="2838" height="1090" alt="image" src="https://github.com/user-attachments/assets/356a0736-5a0e-403c-a25a-cf04a7634bcd" />
<img width="1461" height="726" alt="image" src="https://github.com/user-attachments/assets/9dfb9b5d-2654-45fc-9781-40cf6be43464" />

---