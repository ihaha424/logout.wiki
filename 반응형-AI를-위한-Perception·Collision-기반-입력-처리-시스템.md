# 반응형 AI를 위한 Perception·Collision 기반 입력 처리 시스템 제작

## **입력(Input) – Perception + Custom Logic**

<img width="987" height="443" alt="image" src="https://github.com/user-attachments/assets/ad831b83-f6c6-449d-9d7d-178eef908e40" />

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
    

이 로직을 `Character & Controller`에서 정제하는 `Custom Logic`을 구현하여, 감지된 신호들을 하나의 최종 상태로 정제해 `Behavior Tree`로 넘겨주는 구조를 구축했습니다.