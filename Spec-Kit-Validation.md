# Spec Kit 검증

이 Wiki는 GitHub Spec Kit의 흐름을 GitHub Wiki 문서 구조로 옮긴 형태입니다.

## 매핑

| Spec Kit 단계 | Wiki 문서 | 목적 |
| --- | --- | --- |
| Constitution | [Constitution](Constitution), [서비스 정책](Policies), [코드 컨벤션](CodeConvention), [GitHub 규칙](Github-Rules) | AI와 팀원이 지켜야 할 프로젝트 원칙 |
| Specify | [요구사항](Requirements), [API 범위](API-Scope), [API 계약](API-Contracts), [거래/결제 플로우](Trade-Payment-Flow), [채팅/네고 플로우](Chat-Nego-Flow) | 무엇을 만들지 정의 |
| Plan | [MVP](MVP), [기술 스택](TechStack), [캐싱 전략](Caching-Strategy), [동시성 전략](Concurrency-Strategy) | 어떻게 만들지 정의 |
| Tasks | [Issue 계획](Issue-Plan) | GitHub Issue로 쪼갤 작업 단위 |
| Implement | GitHub Issue, PR, 테스트 결과 | 실제 구현과 검증 |

## 검증 결과

### 충족

- 프로젝트 목표와 범위가 명확합니다.
- 거래/결제/네고 상태 전이가 문서화되어 있습니다.
- 캐싱, 동시성, 채팅, 결제의 핵심 기술 선택이 드러납니다.
- GitHub Issue와 PR 중심 협업 흐름이 정해져 있습니다.

### 보완 완료

- [Constitution](Constitution) 문서를 추가해 AI가 따라야 할 우선 원칙을 분리했습니다.
- API 후보를 기능 목록에서 구현 가능한 [API 계약](API-Contracts)으로 확장했습니다.
- Issue 생성 전 검토할 작업 단위 계획([Issue 계획](Issue-Plan))을 추가했습니다.
- 구현 중 헷갈릴 수 있는 MVP/Plus 구분을 [API 계약](API-Contracts)에 반영했습니다.

## AI 코드 작성 시 사용 순서

AI에게 구현을 요청할 때는 아래 순서대로 문서를 읽도록 지시합니다.

1. [Constitution](Constitution)
2. [서비스 정책](Policies)
3. [API 계약](API-Contracts)
4. 구현 대상 도메인의 상세 플로우 문서
5. [코드 컨벤션](CodeConvention)
6. 관련 GitHub Issue

## 구현 전 체크

- API가 [API 계약](API-Contracts)에 있는지 확인합니다.
- 상태 변경이 [서비스 정책](Policies)의 enum과 맞는지 확인합니다.
- 거래/결제 기능은 [거래/결제 플로우](Trade-Payment-Flow)를 따릅니다.
- 채팅/네고 기능은 [채팅/네고 플로우](Chat-Nego-Flow)를 따릅니다.
- 캐싱과 동시성 기능은 측정 기준과 테스트 기준을 함께 구현합니다.

## 문서 참조 원칙

- 정책은 [서비스 정책](Policies)에 먼저 적고, 도메인 문서에서는 구현 관점으로 참조합니다.
- API 목록은 [API 계약](API-Contracts)에 먼저 적고, 도메인 문서에서는 주요 API만 요약합니다.
- Entity 관계는 [ERD](ERD)에 먼저 적고, 분리 이유는 [ERD 설계 결정](ERD-Spec-Decisions)에 적습니다.
- 실제 구현 작업은 [Issue 계획](Issue-Plan)에서 시작하되, Issue 본문에는 관련 도메인 문서와 정책 문서를 함께 연결합니다.
