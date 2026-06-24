# AI 워크플로우

이 문서는 Codex, Claude, Antigravity 같은 AI Agent에게 아고라 프로젝트 작업을 맡길 때 어떻게 요청해야 하는지 설명합니다.

AI는 "정답을 대신 쓰는 사람"이 아니라 "문서를 읽고, 현재 코드를 확인하고, 팀 규칙에 맞게 작업을 도와주는 인턴 개발자"처럼 다룹니다.

## 1. AI가 반드시 먼저 읽어야 하는 문서

AI에게 구현을 요청하기 전에 아래 문서를 읽으라고 지시합니다.

```text
1. Home
2. Onboarding-Guide
3. Constitution
4. Policies
5. API-Contracts
6. 담당 도메인 문서
7. CodeConvention
8. Code-Convention-Examples
9. Github-Rules
```

예를 들어 결제 기능을 맡길 때는 다음 문서를 읽게 합니다.

```text
Onboarding-Guide
Constitution
Policies
Domain-Trade-Payment-Settlement
Trade-Payment-Flow
API-Contracts
CodeConvention
Code-Convention-Examples
```

## 2. 공통 사용 원칙

- AI가 제안한 코드는 팀원이 설명할 수 있어야 합니다.
- AI가 모르는 내용을 추측해서 확정하지 않게 합니다.
- 중요한 정책은 AI 답변이 아니라 Wiki와 테스트를 기준으로 판단합니다.
- 실행하지 않은 테스트를 실행했다고 말하지 않게 합니다.
- 변경한 파일, 테스트 결과, 남은 위험을 항상 보고하게 합니다.
- Issue 없이 큰 기능을 바로 구현하지 않게 합니다.

## 3. 작업 흐름

```text
요구사항 확인
→ 도메인 문서 확인
→ API 계약 확인
→ Issue 확인
→ 구현
→ 테스트
→ 커밋
→ PR
→ 리뷰
```

## 4. 요청 유형별 프롬프트

### 기능을 정리하고 싶을 때

```text
아고라 Wiki의 Onboarding-Guide, Constitution, Policies, 담당 도메인 문서를 먼저 읽고
[기능명] 기능의 요구사항, 상태 전이, API, 예외 케이스를 정리해줘.
추측한 내용은 확정하지 말고 확인 필요로 분리해줘.
```

### Issue를 만들고 싶을 때

```text
API-Contracts와 Issue-Plan을 기준으로
[도메인명] 작업을 GitHub Issue 단위로 쪼개줘.
각 Issue에는 구현 범위, 수용 기준, 테스트 기준, 선행 작업을 넣어줘.
```

### 구현을 맡기고 싶을 때

```text
아고라 Wiki의 Constitution, Policies, API-Contracts, 담당 도메인 문서, CodeConvention을 먼저 읽어줘.
그 다음 현재 코드 구조를 확인하고 [Issue 번호/기능명]만 구현해줘.
요청 범위를 벗어난 리팩토링은 하지 말고, 테스트 결과를 마지막에 알려줘.
```

### 코드 리뷰를 맡기고 싶을 때

```text
현재 변경사항을 아고라 Wiki의 Constitution, Policies, API-Contracts, CodeConvention 기준으로 리뷰해줘.
버그, 상태 전이 오류, 권한 누락, 테스트 누락을 우선순위 순서로 알려줘.
문제가 없으면 남은 위험만 말해줘.
```

## 5. Codex 사용법

Codex는 로컬 파일, Git 상태, 터미널 명령, 테스트 실행까지 함께 다루는 작업에 적합합니다.

### Codex에게 잘 맞는 일

- Wiki 문서 보완
- GitHub Issue 초안 생성
- 코드 구현
- 테스트 실행
- 커밋/PR 준비
- 현재 변경사항 리뷰

### Codex 프롬프트 예시

```text
아고라 Wiki의 Onboarding-Guide, Constitution, Policies, Domain-Chat-Nego,
API-Contracts, CodeConvention을 먼저 읽고
[Chat] 채팅방 생성/목록/메시지 조회 Issue를 구현해줘.
STOMP 구현은 건드리지 말고 REST API만 구현해줘.
테스트를 실행하고 결과를 알려줘.
```

### Codex 사용 시 주의

- 작업 범위를 Issue 단위로 작게 줍니다.
- 파일을 수정하기 전에 어떤 문서를 읽었는지 확인합니다.
- 테스트를 실제로 실행했는지 확인합니다.
- 실패한 테스트가 있으면 성공했다고 하지 못하게 합니다.

## 6. Claude 사용법

Claude는 긴 문서를 읽고 구조화하거나, 정책/설계/API 명세를 사람이 이해하기 쉽게 정리하는 데 적합합니다.

### Claude에게 잘 맞는 일

- 긴 Wiki 문서 요약
- 도메인 정책 정리
- API 명세 초안 작성
- 트러블슈팅 문서 작성
- 발표 자료용 설명 정리
- 코드 리뷰 관점 정리

### Claude 프롬프트 예시

```text
아래 아고라 Wiki 문서를 기준으로
거래/결제 도메인을 인턴 개발자에게 설명하는 문서로 다시 정리해줘.
전문 용어는 쉬운 말로 풀고,
상태 전이와 예외 상황은 표로 정리해줘.
추측한 내용은 확인 필요로 분리해줘.
```

### Claude 사용 시 주의

- 실제 저장소 상태를 확인하지 못하는 경우가 많으므로, 코드 구현 완료 여부를 확정하게 하지 않습니다.
- 문서 초안은 좋지만, 최종 반영 전에는 Wiki와 코드 기준으로 검증합니다.
- "좋아 보인다"보다 "어떤 요구사항을 만족하는지"를 확인하게 합니다.

## 7. Antigravity 사용법

Antigravity는 IDE 안에서 코드를 탐색하고 수정하는 흐름에 적합합니다.

### Antigravity에게 잘 맞는 일

- 특정 도메인 코드 구현
- Controller/Service/Repository 연결
- DTO 작성
- 테스트 코드 작성
- 기존 코드 구조 기반 리팩토링

### Antigravity 프롬프트 예시

```text
프로젝트 Wiki 기준 문서를 먼저 확인해줘.
읽을 문서:
- Constitution
- Policies
- Domain-Coupon-Concurrency
- Concurrency-Strategy
- API-Contracts
- CodeConvention

[Coupon] 사용자당 1회 쿠폰 발급 기능을 구현해줘.
Redis Lock은 Fail Fast 전략을 쓰고,
100명 동시 요청에서 30개만 발급되는 테스트를 작성해줘.
```

### Antigravity 사용 시 주의

- IDE가 자동으로 모든 Wiki 문서를 읽는다고 가정하지 않습니다.
- 프롬프트에 읽어야 할 문서를 직접 지정합니다.
- 큰 기능을 한 번에 맡기지 말고 도메인 단위로 나눕니다.
- 수정 후 변경 파일과 테스트 결과를 요약하게 합니다.

## 8. 도메인별 AI 작업 기준

| 도메인 | 먼저 읽을 문서 | AI에게 맡길 수 있는 작업 |
| --- | --- | --- |
| 인증/회원 | Domain-Auth-Member, API-Contracts, CodeConvention | 회원가입, 로그인, 토큰, 내 정보 조회 |
| 상품/지역 | Domain-Product-Region, Policies, API-Contracts | 상품 CRUD, 지역 조회, 상품 상태 검증 |
| 검색/캐싱 | Domain-Search-Caching, Caching-Strategy | 검색 v1/v2, 인기 검색어, 캐시 무효화 |
| 채팅/네고 | Domain-Chat-Nego, Chat-Nego-Flow | 채팅방, 메시지, 네고 제안/수락/만료 |
| 거래/결제 | Domain-Trade-Payment-Settlement, Trade-Payment-Flow | 결제 사전 등록, 검증, 거래 완료, 환불 |
| 쿠폰/동시성 | Domain-Coupon-Concurrency, Concurrency-Strategy | 쿠폰 발급, Redis Lock, 동시성 테스트 |
| 후기/관리자 | Domain-Review-Admin, Policies | 후기, 스마일지수, 신고, 관리자 기능 |

## 9. AI 결과 검수 체크리스트

- Wiki 정책과 다른 상태 enum을 만들지 않았는가?
- 인증이 필요한 API에 권한 검증이 있는가?
- 판매자/구매자/관리자 권한이 구분되어 있는가?
- 관리자 권한이 `ROOT_ADMIN`, `USER_ADMIN`, `PRODUCT_ADMIN`, `SETTLEMENT_ADMIN`으로 분리되어 있는가?
- 결제 금액을 클라이언트 값만 믿고 처리하지 않는가?
- 네고 수락 후 다른 제안 만료 처리가 있는가?
- 동시성 기능에 실패 재현 테스트가 있는가?
- 캐싱 기능에 무효화 정책이 있는가?
- 테스트를 실제로 실행했는가?

## 10. 잘못된 요청 예시

```text
결제 기능 다 만들어줘.
```

이 요청은 너무 큽니다. AI가 임의로 설계할 가능성이 큽니다.

## 11. 좋은 요청 예시

```text
아고라 Wiki의 Domain-Trade-Payment-Settlement와 Trade-Payment-Flow를 기준으로
[Payment] 결제 사전 등록 API만 구현해줘.
PortOne 실제 연동은 인터페이스로 분리하고,
금액 위변조 검증 테스트를 작성해줘.
```

이 요청은 범위, 기준 문서, 구현 대상, 테스트 기준이 명확합니다.

## 12. AI 작업 검증 체크리스트

### 작업 시작 전
- [ ] 관련 GitHub Issue가 있는가?
- [ ] Issue에 구현 범위, 제외 범위, 수용 기준, 테스트 기준이 있는가?
- [ ] 담당 도메인 Wiki 문서를 확인했는가?
- [ ] API-Contracts에서 API 경로, 메서드, 권한을 확인했는가?
- [ ] Policies에서 상태 enum과 상태 전이를 확인했는가?
- [ ] CodeConvention과 Github-Rules를 확인했는가?

### 구현 전
- [ ] 현재 코드에 이미 구현된 기능인지 확인했는가?
- [ ] Controller, Service, Repository, Entity, DTO 위치를 확인했는가?
- [ ] Wiki와 현재 코드가 다르면 차이를 보고했는가?
- [ ] 추측한 내용은 `확인 필요`로 분리했는가?

### 구현 후
- [ ] 권한 검증이 필요한 API에 인증/인가가 있는가?
- [ ] 상태 변경이 Policies와 맞는가?
- [ ] 결제/정산/쿠폰/채팅 같은 핵심 기능은 예외 케이스 테스트가 있는가?
- [ ] 실제 테스트를 실행했는가?
- [ ] 실패한 테스트가 있다면 원인과 영향 범위를 적었는가?
- [ ] PR 설명에 관련 Issue, 변경 내용, 검증 결과를 남겼는가?