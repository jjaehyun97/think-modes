# think-modes

Claude Code용 사고 모드 플러그인입니다. 스킬 12개와 서브에이전트 2개가 들어 있습니다.

## 설치

Claude Code 안에서:

```
/plugin marketplace add jjaehyun97/think-modes
/plugin install think@think-modes
```

설치 후 `/think:modes` 를 입력하면 전체 목록과 상황별 추천을 볼 수 있습니다.

플러그인 없이 쓰려면 `skills/` 아래 폴더를 `~/.claude/skills/` 에 복사하면 됩니다. 이 경우 명령은 `/critic` 처럼 접두어 없이 호출합니다.

## 모드

| 명령 | 모드 | 예시 |
|---|---|---|
| `/think:modes` | 안내 | `/think:modes 사업 아이디어가 있는데 뭐부터 해야 할지 모르겠어` |
| `/think:partner` | 사고 파트너 — 답하기 전에 핵심 질문 3가지 | `/think:partner 이직을 해야 할지 모르겠어` |
| `/think:critic` | 냉혹한 비평가 — 약점 5가지, 전제의 허점 | `/think:critic --deep 구독형 반찬 배달 사업` |
| `/think:council` | 자문 회의 — 독립된 세 관점 | `/think:council 지금 출시할까, 한 달 더 다듬을까` |
| `/think:decide` | 의사결정 설계자 — 비교 표와 결론 | `/think:decide 대기업 잔류 vs 스타트업 이직` |
| `/think:strategy` | 전략 고문 — 레버리지와 중단할 일 | `/think:strategy 블로그 월 방문자 3천 → 월 수익 100만원` |
| `/think:reverse-plan` | 역설계 전략가 — 목표에서 역산한 로드맵 | `/think:reverse-plan 6개월 안에 토익 900점` |
| `/think:system-build` | 시스템 구축가 — 의지력 없이 굴러가는 실행 시스템 | `/think:system-build 매일 영어 회화 30분` |
| `/think:learn-fast` | 학습 가속기 — 연습·회상·간격 반복 설계 | `/think:learn-fast SQL` |
| `/think:expert-sim` | 상위 1% 전문가 — 현재 방식 평가 | `/think:expert-sim 유튜브 편집 — 지금은 컷편집만 해` |
| `/think:opportunity` | 기회 사냥꾼 — 숨은 기회 10가지 | `/think:opportunity 반려동물 산업` |
| `/think:extract` | 지식 추출기 — 요약이 아닌 인사이트 | `/think:extract ./article.md` |

명령 없이 "냉정하게 비평해줘", "A랑 B 중에 뭐가 나아?"처럼 말해도 해당 모드가 자동으로 선택됩니다.

## 서브에이전트

| 이름 | 역할 | 쓰이는 곳 |
|---|---|---|
| `red-team` | 대화 맥락 없이 아이디어만 받아 검증하는 독립 비평가 | `/think:critic --deep` |
| `market-scout` | 출처와 시점을 붙여 보고하는 시장 조사원 | `/think:opportunity` |

`/think:council` 은 범용 서브에이전트 3개를 병렬로 실행합니다. 서브에이전트를 쓰는 모드는 일반 모드보다 토큰을 더 씁니다.

## 조합

- 사업 아이디어 검증: `opportunity` → `critic --deep` → `reverse-plan`
- 큰 결정: `partner` → `decide` → `council`
- 목표 달성: `strategy` → `reverse-plan` → `system-build`
- 실력 향상: `expert-sim` → `learn-fast` → `system-build`

## 참고한 것

[ECC (everything-claude-code)](https://github.com/affaan-m/ECC) (MIT) 에서 다음 아이디어를 가져와 한국어로 새로 썼습니다.

- `council` 스킬: 대화 맥락을 넘기지 않은 서브에이전트로 독립 의견을 받는 방식
- `market-research` 스킬: 출처 표기, 사실·추론·권고 구분, 가져온 페이지를 지시가 아닌 자료로 다루는 원칙
- 플러그인 매니페스트 구성

## 라이선스

MIT
