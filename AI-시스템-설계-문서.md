# 0️⃣ 개요

---

이번 프로젝트에서는 여러 유형의 몬스터 AI가 요구되었으며, 각 AI는 서로 다른 감지 방식, 행동 능력, 그리고 환경 상호작용을 수행해야 했습니다. 기존의 단순한 Patrol/Chase 중심 구조만으로는 이러한 요구사항을 충족하기 어려웠기 때문에, **입력(Input)·상태(State)·행동(Action)을 최대한 분리하고 조합형으로 확장 가능한 AI 프레임워크**를 설계하고 구현하였습니다.

이 프레임워크는 Unreal Engine의 **BehaviorTree, Gameplay Ability System(GAS), Perception, Collision, NavLink, Animation** 시스템을 기반으로 하며, 필요한 부분은 커스텀하여 통합적으로 구성하였습니다. 이러한 구조를 통해 이후 추가된 **6종 이상의 몬스터 AI를 신속하게 제작·확장**할 수 있었고, 다양한 기획 변경에도 유연하게 대응할 수 있었습니다.

---

# 1️⃣ 설계 목표 – "확장 가능한 조합형 AI”

<img width="1173" height="658" alt="image" src="https://github.com/user-attachments/assets/07fbacfd-0e9b-4cbb-9bf7-805f7d56f462" />

AI 시스템을 설계할 때 가장 중요하게 생각한 부분은 **유연성과 확장성**이었습니다.

기획 변경이 잦은 환경에서 AI의 행동을 전부 상속 기반으로 관리할 경우, 종류가 늘어날수록 관리 비용이 기하급수적으로 증가하는 문제가 있었습니다. 이를 해결하기 위해 다음과 같은 설계 철학을 기반으로 접근하였습니다.

---
# 목차
- [[반응형 AI를 위한 Perception·Collision 기반 입력 처리 시스템]]
  - [[환경 상호작용을 위한 NavLink + Ability 기반 장애물 처리]]

- [[AI 상태 제어를 위해 BehaviorTree]]
  - [[BT 기능 확장을 위해 Custom Composite/Task 노드 개발]]

- [[AI 행동을 모듈화하기 위한 GAS Ability]]

- [[상태·애니메이션 일관성을 위해 Game Ability Tag를 활용 ABP 동기화]]

- [[에디터 기반 Spline 경로 배치와 Quadtree 기반 AI 경로 탐색 최적화]]