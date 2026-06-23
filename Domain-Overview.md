# 도메인 개요

도메인은 프로젝트 안에서 하나의 책임을 가진 업무 영역입니다.

아고라의 도메인은 크게 아래처럼 나눕니다.

## 도메인 지도

```text
Auth/Member
  └─ 로그인한 사용자를 식별합니다.

Product/Region
  └─ 어떤 상품이 어느 지역에서 판매되는지 관리합니다.

Search/Caching
  └─ 상품을 빠르게 찾고 인기 검색어를 집계합니다.

Chat/Nego
  └─ 구매자와 판매자가 대화하고 가격을 협상합니다.

Trade/Payment/Settlement
  └─ 판매자 최종 승인 후 결제, 거래 완료, 정산을 관리합니다.

Coupon/Concurrency
  └─ 선착순 이벤트와 동시 요청 문제를 관리합니다.

Review/Admin
  └─ 거래 후 평가, 신고, 운영자 처리를 담당합니다.
```

## 도메인 간 흐름

```text
Member 로그인
→ Product 조회
→ ChatRoom 생성
→ NegoOffer 생성
→ Seller가 NegoOffer 승인
→ Trade 생성
→ Payment 준비/검증
→ Trade 완료
→ Settlement 준비
→ Review/SmileScore 반영
```

## 의존 방향

- 인증 정보는 대부분의 도메인에서 필요합니다.
- 상품은 채팅, 네고, 거래의 시작점입니다.
- 네고는 채팅방 안에서 발생합니다.
- 거래는 판매자가 네고를 최종 승인한 뒤 시작됩니다.
- 결제는 거래가 결제 대기 상태일 때만 가능합니다.
- 정산은 거래가 완료된 뒤 가능합니다.

## 도메인별 기준 문서

| 도메인 | 구현 기준 | 정책/설계 기준 |
| --- | --- | --- |
| Auth/Member | [인증/회원 도메인](Domain-Auth-Member) | [API 명세 사전 결정](API-Spec-Decisions), [서비스 정책](Policies) |
| Product/Region | [상품/지역 도메인](Domain-Product-Region) | [ERD 설계 결정](ERD-Spec-Decisions), [API 계약](API-Contracts) |
| Search/Caching | [검색/캐싱 도메인](Domain-Search-Caching) | [캐싱 전략](Caching-Strategy), [Issue 계획](Issue-Plan) |
| Chat/Nego | [채팅/네고 도메인](Domain-Chat-Nego) | [채팅/네고 플로우](Chat-Nego-Flow), [서비스 정책](Policies) |
| Trade/Payment/Settlement | [거래/결제/정산 도메인](Domain-Trade-Payment-Settlement) | [거래/결제 플로우](Trade-Payment-Flow), [ERD 설계 결정](ERD-Spec-Decisions) |
| Coupon/Concurrency | [쿠폰/동시성 도메인](Domain-Coupon-Concurrency) | [동시성 전략](Concurrency-Strategy), [서비스 정책](Policies) |
| Review/Admin | [후기/스마일지수/신고/관리자 도메인](Domain-Review-Admin) | [서비스 정책](Policies), [인증/회원 도메인](Domain-Auth-Member) |

## AI가 구현할 때 주의할 점

- 한 도메인의 Entity를 다른 도메인에서 마음대로 수정하지 않습니다.
- 여러 도메인을 조합하는 흐름은 Facade 또는 ApplicationService로 분리합니다.
- 상태 변경은 반드시 정책 문서와 맞아야 합니다.
- 도메인 간 순환 참조가 생기지 않게 합니다.
