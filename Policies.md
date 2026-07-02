# 서비스 정책

이 문서는 상태 enum, 권한, 쿠폰, 거래 원칙처럼 여러 도메인이 함께 따라야 하는 정책의 기준 문서입니다. 구현 세부 흐름은 각 도메인 문서와 플로우 문서에서 확인합니다.

정책 결정의 배경은 [Decisions](Decisions), 항상 지켜야 하는 규칙은 [Invariants](Invariants), 상태별 허용 전이는 [State-Transitions](State-Transitions)를 함께 확인합니다.

## 상태 enum

### ProductStatus

- `SELLING`: 판매중(네고 진행 중에도 상품 상태는 `SELLING`을 유지합니다. `NEGOTIATING`이라는 상품 상태 값은 없습니다)
- `RESERVED`: 판매자가 특정 구매자를 최종 승인했고 결제 대기중
- `SOLD`: 결제 완료 또는 판매완료
- `HIDDEN`: 숨김 처리
- `DELETED`: 삭제 처리

### NegoOfferStatus

- `PENDING`: 판매자 응답 대기
- `EXTENSION_REQUESTED`: 구매자가 연장 요청
- `EXTENDED`: 판매자가 연장을 승인
- `ACCEPTED`: 판매자가 최종 승인
- `REJECTED`: 판매자가 거절
- `EXPIRED`: 유효시간 만료
- `CANCELLED`: 시스템 또는 사용자 취소

### TradeStatus

`Trade` 엔티티는 판매자가 제안을 최종 승인해야 생성되므로(협상 자체는 `NegoOffer`가 담당), `TradeStatus`에는 협상중 상태가 없습니다.

- `OFFER_ACCEPTED`: 판매자가 제안 최종 승인(거래 생성 시점)
- `PAYMENT_PENDING`: 결제 대기
- `PAID`: 결제 완료
- `COMPLETED`: 양측 거래 완료
- `EXPIRED`: 결제 기한 만료
- `CANCELLED`: 거래 취소

### PaymentStatus

- `READY`
- `CONFIRMING`: 결제 승인 요청 처리 중(동시 확정 요청 직렬화를 위한 상태)
- `PAID`
- `FAILED`
- `CANCELLED`
- `REFUNDED`

### CouponStatus

- `AVAILABLE`: 발급 전 재고 슬롯
- `ISSUED`: 사용자에게 발급된 상태
- `PAYMENT_PENDING`: 결제 사전 등록 시 예약되어 결제 확정을 기다리는 상태
- `USED`: 결제에 사용되어 소진된 상태
- `EXPIRED`: 유효기간 만료

### SettlementStatus

- `HELD`: 결제금 정산 보류
- `READY`: 정산 가능
- `SETTLED`: 정산 완료
- `FAILED`: 정산 실패

### AdminRole

- `ROOT_ADMIN`: 최고 관리자. 모든 관리자 기능에 접근할 수 있고, 다른 관리자 권한을 변경할 수 있습니다.
- `USER_ADMIN`: 사용자/유저 신고/사용자 제재 담당 관리자입니다.
- `PRODUCT_ADMIN`: 상품/상품 신고/상품 숨김 담당 관리자입니다.
- `SETTLEMENT_ADMIN`: 결제/환불/정산/쿠폰 담당 관리자입니다.

## 관리자 화면 정책

- 일반 사용자 로그인과 관리자 로그인은 분리합니다.
- 관리자 로그인 성공 후 자신의 `AdminRole`에 맞는 관리자 화면만 볼 수 있습니다.
- `ROOT_ADMIN`은 모든 관리자 화면에 접근할 수 있습니다.
- `USER_ADMIN`은 사용자 목록, 유저 신고, 사용자 제재 화면에 접근합니다.
- `PRODUCT_ADMIN`은 상품 목록, 상품 신고, 상품 숨김 처리 화면에 접근합니다.
- `SETTLEMENT_ADMIN`은 결제 목록, 환불 목록, 정산 실행 화면에 접근합니다.
- 권한이 없는 관리자 화면 또는 API에 접근하면 `403 Forbidden`을 반환합니다.

## 쿠폰 정책

- 쿠폰은 선착순 이벤트로만 발급하지 않습니다.
- 쿠폰 발급 방식(`CouponEventType`)은 `FIRST_COME`, `NEW_SIGNUP`, `ADMIN_INDIVIDUAL`로 구분합니다.
- `FIRST_COME`: 사용자가 직접 선착순 이벤트에 참여해 쿠폰을 발급받습니다.
- `ADMIN_INDIVIDUAL`: 관리자가 지정한 사용자(최대 100명)에게 쿠폰을 개별 발급합니다.
- `NEW_SIGNUP`: enum에는 정의되어 있으나, 신규 가입과 연결된 자동 발급 로직은 코드에서 확인되지 않았습니다(`확인 필요`).
- 같은 쿠폰 이벤트는 기본적으로 사용자당 1회만 발급됩니다. MVP에서는 중복 발급을 허용하지 않습니다.
- 쿠폰 이벤트 생성, `ADMIN_INDIVIDUAL` 개별 발급, 이벤트 중단은 모두 승인 요청으로 생성되고 `ROOT_ADMIN`이 승인해야 실제로 처리됩니다.
- 쿠폰 관리 권한(`COUPON_MANAGE`)의 기본 보유자는 `SETTLEMENT_ADMIN`이며, `ROOT_ADMIN`은 모든 권한을 가집니다.
- 선착순 쿠폰 발급은 Redis Lock으로 수량 초과 발급을 막습니다.
- 관리자 개별 발급은 Redis Lock보다 대상자 중복 검증과 `ROOT_ADMIN` 승인이 중요합니다.
- 발급된 쿠폰(`ISSUED`)을 결제에 적용하면 결제 사전 등록(`POST /api/payments/prepare`) 시점에 쿠폰이 `PAYMENT_PENDING`으로 예약되며, 결제 확정 시 `USED`로, 결제 실패/취소 시 다시 `ISSUED`로 되돌아갑니다.

## 거래 원칙

- 협상 단계에서 판매자는 자유롭게 제안을 거절하거나 응답하지 않을 수 있습니다.
- 판매자 최종 승인 전에는 구매자에게 결제하기 버튼을 보여주지 않습니다.
- 판매자가 최종 승인하면 상품은 예약중으로 전환됩니다.
- 예약중 상태에서는 승인된 구매자만 결제할 수 있습니다.
- 결제 완료 후 상품은 판매완료 상태로 전환됩니다.
- 결제 완료 후 판매자 일방 취소는 신뢰 점수 차감과 관리자 검토 대상입니다.

## 관련 문서

- 거래 상태 전이와 예외 흐름: [거래/결제 플로우](Trade-Payment-Flow)
- 채팅방 안에서 발생하는 네고 상태: [채팅/네고 플로우](Chat-Nego-Flow)
- 쿠폰 동시성 구현 전략: [동시성 전략](Concurrency-Strategy)
- 쿠폰 Entity 설계 결정: [ERD 설계 결정](ERD-Spec-Decisions)
- 정책을 사용하는 API 목록: [API 계약](API-Contracts)
