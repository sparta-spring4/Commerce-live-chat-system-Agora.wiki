# ERD 설계 결정

ERD를 구현으로 옮길 때 헷갈릴 수 있는 결정을 기록합니다.

이 문서는 Entity를 왜 분리했는지 설명하는 기준 문서입니다. 실제 Entity 목록과 관계는 [ERD](ERD)를 먼저 확인합니다.

## 1. 네고와 거래는 분리합니다.

네고는 거래 전 협상입니다. 거래는 판매자가 한 제안을 최종 승인한 뒤 시작됩니다.

```text
NEGO_OFFERS
  협상 기록

TRADES
  결제와 거래 이행 기록
```

이렇게 나누면 판매자가 여러 구매자의 제안을 비교하는 동안 거래가 여러 개 생기는 문제를 막을 수 있습니다.

## 2. 결제와 정산은 분리합니다.

결제는 구매자가 돈을 낸 기록입니다. 정산은 판매자에게 돈을 넘기는 기록입니다.

```text
PAYMENTS.status = PAID
SETTLEMENTS.status = HELD
```

결제 완료가 곧 정산 완료를 의미하지 않습니다.

## 3. 웹훅 로그는 별도 테이블에 보관합니다.

PG 웹훅은 같은 이벤트가 여러 번 올 수 있습니다. 원본 로그를 남겨야 장애 상황을 추적할 수 있습니다.

```text
PAYMENT_WEBHOOKS
```

**구현 현황(확인 필요 아님, 코드로 확인됨):** 이 결정과 달리 실제 코드에는 `PaymentWebhooks` 같은 별도 로그 테이블/엔티티가 없습니다. 웹훅은 `PaymentWebhookVerifier`가 HMAC-SHA256 서명 검증 + 타임스탬프 허용오차만으로 서비스 레벨에서 처리하고, 별도로 원본 로그를 영속화하지 않습니다.

## 4. 채팅 메시지는 거래 기록과 분리합니다.

채팅은 대화 기록입니다. 거래 상태는 채팅 메시지에 의존하지 않고 별도 Entity에서 관리합니다.

시스템 안내 메시지는 채팅 메시지로 남길 수 있지만, 상태의 원본은 `NEGO_OFFERS`, `TRADES`, `PAYMENTS`입니다.

## 5. 상품 상태는 거래 상태와 다릅니다.

상품 상태는 다른 사용자에게 보이는 판매 상태입니다.

거래 상태는 특정 구매자와 판매자 사이의 진행 상태입니다.

예:

```text
ProductStatus.RESERVED
TradeStatus.PAYMENT_PENDING
```

둘은 같은 순간에 같이 바뀔 수 있지만 같은 값은 아닙니다.

## 6. 삭제는 우선 soft delete입니다.

거래, 결제, 신고, 후기와 연결될 수 있는 데이터는 함부로 지우면 안 됩니다. MVP에서는 숨김 또는 삭제 상태값을 우선 사용합니다.

## 7. 관리자 계정은 일반 사용자와 분리합니다.

관리자 페이지는 일반 사용자 화면과 다르고, 로그인도 분리합니다. 따라서 일반 `USERS` 테이블의 role 값으로만 처리하지 않고 `ADMIN_ACCOUNTS`를 별도 엔티티로 둡니다.

```text
USERS
  일반 구매자/판매자 계정

ADMIN_ACCOUNTS
  관리자 로그인 계정
  role = ROOT_ADMIN / USER_ADMIN / PRODUCT_ADMIN / SETTLEMENT_ADMIN
```

이렇게 나누면 일반 사용자가 관리자 권한을 얻는 실수를 줄일 수 있고, 관리자 화면도 역할별로 분기하기 쉽습니다.

## 8. 관리자 결제완료 처리는 직접 변경이 아니라 PG 재검증입니다.

관리자가 `PaymentStatus`를 임의로 `PAID`로 바꾸는 API는 만들지 않습니다.

대신 `SETTLEMENT_ADMIN` 또는 `ROOT_ADMIN`이 PG 결제 정보를 다시 조회해 서버 상태를 동기화하는 API를 둡니다.

```text
관리자 결제 재검증
→ PortOne 결제 단건 조회
→ 금액/주문 ID/상태 검증
→ 실제 PG 상태에 맞춰 PaymentStatus 동기화
```

돈이 실제로 들어오지 않았는데 관리자가 수동으로 결제완료 처리하는 위험을 막기 위한 결정입니다.

## 9. 쿠폰은 발급 방식을 분리합니다.

쿠폰은 반드시 선착순 이벤트로만 발급되지 않습니다.

```text
FIRST_COME
  사용자가 직접 참여해 선착순으로 받는 쿠폰

ADMIN_INDIVIDUAL
  관리자가 지정한 사용자 목록에 개별 발급하는 쿠폰(승인 필요)

NEW_SIGNUP
  enum에 정의는 있으나 신규 가입 자동 발급 로직은 코드에서 확인되지 않음(확인 필요)
```

**구현 현황:** 이 결정은 원래 "정책(`COUPONS`) + 발급 이력(`COUPON_ISSUES`) + 관리자 배치 기록(`COUPON_ISSUE_BATCHES`)"을 분리하는 모델로 작성됐지만, 실제 구현은 슬롯 모델로 대체됐습니다. `CouponEvent`가 이벤트/정책을 나타내고, `Coupon` 한 행이 발급 가능한 쿠폰 슬롯 하나(`AVAILABLE` → `ISSUED` → `PAYMENT_PENDING`/`USED`/`EXPIRED`)를 나타냅니다. 이벤트 승인 시 재고 수만큼 `Coupon` 슬롯이 미리 생성되므로, 별도의 발급 이력/배치 엔티티가 필요하지 않습니다. 관리자 개별 발급 대상자 목록은 승인 요청에 딸린 `AdminCouponApprovalPayload`에 담깁니다.

선착순 발급은 Redis Lock으로 수량 초과를 막고, 관리자 개별 발급은 대상자 검증과 `ROOT_ADMIN` 승인을 우선합니다.

## 관련 문서

- Entity 관계도: [ERD](ERD)
- 상태 enum과 거래/쿠폰 정책: [서비스 정책](Policies)
- 거래 상태와 결제/정산 흐름: [거래/결제 플로우](Trade-Payment-Flow)
- 쿠폰 동시성 구현 전략: [동시성 전략](Concurrency-Strategy)
- 쿠폰 API 목록: [API 계약](API-Contracts)
