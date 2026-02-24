# **제작 동기**

Listen Server 기반의 환경에서 서버(호스트)와 클라이언트가 **동시에 월드를 이동하지 못하는 구조적 문제**가 발생했습니다.

### 🔸 주요 문제점

1. **서버 선행 문제**
    - 호스트는 PrevWorld → NextWorld 로딩이 끝나면 바로 다음 월드에서 움직일 수 있음.
    - 클라이언트는 서버가 로딩을 마칠 때까지 PrevWorld에서 대기하게 됨.
    - 이로 인해 서버는 **N초 먼저 게임을 플레이하는 불균형 상황**이 만들어짐.
2. **클라이언트의 2중 로딩 체감**
    - (1) 서버 로딩 완료 대기
    - (2) 자신의 NextWorld 로딩
        
        → 시간이 누적되어 **로딩이 2배로 느껴지는 문제**가 발생.
        
3. **Loading Video(스토리 영상)로 인해 편차가 더 악화**
    - 기존 Async Loading Screen 플러그인에서는 실제 로딩(N초) + 영상 재생(V초)을 모두 합산하여 기다려야 함.
    - 서버와 클라이언트의 로딩 편차가 **더 커지는 부작용** 발생.
4. **실제 수치(기존 방식)**
    - Host: **20초**
    - Clients: **35초**
    - → **15초의 차이**, 클라이언트는 서버 대비 **약 1.75배의 로딩 체감**

---

## 제안된 해결책: **중간 LoadingWorld(PreLoad + Video) 구조**

기존 구조

<img width="1468" height="1100" alt="image" src="https://github.com/user-attachments/assets/8712c84e-2f7a-490d-84f7-a02dab72f12f" />

개선 구조

### LoadingWorld에서 수행되는 작업

- NextWorld의 콘텐츠 PreLoad 수행 (N초)
- Loading Video 재생 (V초)
- Host/Client Ready 신호로 동기화
- 모든 플레이어가 준비 완료될 때 NextWorld로 동시에 이동

→ Host/Client가 LoadingWorld에서 **같은 시간 구조를 소비**

→ 결과적으로 **동일한 시점에 NextWorld 진입 가능**

---

# **과정**

---

## **기존 구조 – 로딩 흐름**

<img width="2355" height="1250" alt="image" src="https://github.com/user-attachments/assets/df693ecc-aa9b-45c2-bc33-ce2cd82c2f2f" />

### Host

- Next Level 로딩: 5초
- Loading Video: 15초
    
    ➡️ **총 20초**
    

### Clients

- Host 로딩 대기: 20초
- Loading Video: 15초
    
    ➡️ **총 35초**
    

➡ Host와 Client 간 **15초 격차**, 동기화 불일치 발생

---

## **LoadingWorld 적용 후**

> ※ 참고: 프로젝트 빌드 버전이 올라가며
> 
> 
> 에셋 규모 증가 + FadeIn/Out 연출 추가 등으로
> 
> **기본 로딩 환경이 과거보다 더 무거워진 상태였습니다.**
> 
> 그럼에도 구조 개선 효과로 로딩 시간이 단축되었습니다.
> 

<img width="2602" height="1437" alt="image" src="https://github.com/user-attachments/assets/52ff1f7d-c7c5-4284-84f8-500542bdd90f" />

### Host

- FadeIn + Loading Level(Start + Video Load): 4초
- Loading Video: 10초
- FadeOut + Next Level: 8초
    
    ➡️ **총 22초**
    

### Clients

- Wait Host Loading: 0.5초
- FadeIn + Loading Level(Start + Video Load): 4초
- Loading Video: 10초
- FadeOut + Next Level: 8초
    
    ➡️ **총 22.5초**
    

---

# 결과

- Host: **20초 → 22초 (환경 증가로 약간 증가)**
- Clients: **35초 → 22.5초 (약 12.5초 단축)**
- Host와 Client는 **22초대에 동시에 NextWorld 진입**
- 기존의 선행 문제·지연 문제 모두 해소

➡ **약 36~40%의 로딩 시간 단축 효과**

➡ 프로젝트 빌드가 더 무거워졌음에도 높은 개선 효율