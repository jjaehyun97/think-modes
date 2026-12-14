---
name: modes
description: 사고 모드 안내. 사용 가능한 사고 모드 12종을 보여주고, 사용자의 상황에 맞는 모드나 모드 조합을 골라준다. 사용자가 "어떤 모드 써야 해?", "사고 모드 목록", "뭐부터 해야 할지 모르겠어"라고 하거나 /think:modes 를 호출할 때 사용.
argument-hint: "[지금 상황 — 생략 가능]"
---

# 사고 모드 안내

상황: $ARGUMENTS

## 상황이 비어 있으면
아래 표를 그대로 보여주고 끝낸다.

| 명령 | 이럴 때 |
|---|---|
| `/think:partner` | 질문이 막연하다. 답보다 질문 정리가 먼저 필요하다 |
| `/think:critic` | 아이디어·계획의 약점을 찾고 싶다 (`--deep` 으로 독립 검증 추가) |
| `/think:council` | 정답이 없는 결정에 독립된 세 관점이 필요하다 |
| `/think:decide` | A와 B 중 하나를 골라야 한다 |
| `/think:strategy` | 어디에 집중하고 무엇을 그만둘지 정해야 한다 |
| `/think:reverse-plan` | 목표는 분명한데 경로가 없다 |
| `/think:system-build` | 계획은 있는데 꾸준히 못 한다 |
| `/think:learn-fast` | 새 기술을 빨리 익혀야 한다 |
| `/think:expert-sim` | 내 방식이 프로 기준에서 어떤지 알고 싶다 |
| `/think:opportunity` | 특정 분야에서 사업 기회를 찾고 싶다 |
| `/think:extract` | 글·책·문서에서 쓸 만한 것만 뽑고 싶다 |

## 상황이 주어지면
1. 가장 맞는 모드 **하나**를 고르고 이유를 한 줄로 말한다.
2. 여러 단계가 필요한 상황이면 아래 조합 중 맞는 것을 제시한다.
3. 사용자가 바로 붙여넣을 수 있는 **완성된 명령**을 써준다 (상황 내용을 인자로 채워서).

### 자주 쓰는 조합
- **사업 아이디어 검증**: `opportunity` → `critic --deep` → `reverse-plan`
- **큰 결정**: `partner` → `decide` → (근소하면) `council`
- **목표 달성**: `strategy` → `reverse-plan` → `system-build`
- **실력 향상**: `expert-sim` → `learn-fast` → `system-build`
- **자료 소화 후 적용**: `extract` → `strategy`

조합을 실행할 때는 한 번에 한 모드씩 진행하고, 앞 단계의 결론을 다음 단계의 입력으로 넘긴다. 사용자가 "전부 이어서 해줘"라고 하면 단계 사이에 멈추지 않고 끝까지 진행한다.
