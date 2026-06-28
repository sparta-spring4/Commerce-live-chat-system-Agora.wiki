# 서비스 정책

이 문서는 상태 enum, 권한, 쿠폰, 거래 원칙처럼 여러 도메인이 함께 따라야 하는 정책의 기준 문서입니다. 구현 세부 흐름은 각 도메인 문서와 플로우 문서에서 확인합니다.

정책 결정의 배경은 [Decisions](Decisions), 항상 지켜야 하는 규칙은 [Invariants](Invariants), 상태별 허용 전이는 [State-Transitions](State-Transitions)를 함께 확인합니다.

## 상태 enum

### ProductStatus

- `SELLING`: 판매중
- `NEGOTIATING`: 네고 진행중
- `RESERVED`: 판매자가 특정 구매자를 최종 승인했고 결제 대기중
- `SOLD`: 결제 완료 또는 판매완료
- `HIDDEN`: 숨김 처리
- `DELETED`: 삭제 처리

### NegoOfferStatus

- `PENDING`: 판매자 응답 대기
- `EXTENSION_REQUESTED`: 판매자가 연장 요청
- `EXTENDED`: 구매자가 연장을 승인
- `ACCEPTED`: 판매자가 최종 승인
- `REJECTED`: 판매자가 거절
- `EXPIRED`: 유효시간 만료
- `CANCELLED`: 시스템 또는 사용자 취소

### TradeStatus

- `NEGOTIATING`: 협상중
- `OFFER_ACCEPTED`: 판매자가 제안 최종 승인
- `PAYMENT_PENDING`: 결제 대기
- `PAID`: 결제 완료
- `COMPLETED`: 양측 거래 완료
- `EXPIRED`: 결제 기한 만료
- `CANCELLED`: 거래 취소

### PaymentStatus

- `READY`
- `PAID`
- `FAILED`
- `CANCELLED`
- `REFUNDED`

### SettlementStatus

- `HELD`: 결제금 정산 보류
- `READY`: 정산 가능
- `SETTLED`: 정산 완료
- `FAILED`: 정산 실패

### AdminRole

- `ROOT_ADMIN`: 최고 관리자. 모든 관리자 기능에 접근할 수 있고, 다른 관리자 권한을 변경할 수 있습니다.
- `USER_ADMIN`: 사용자/유저 신고/사용자 제재 담당 관리자입니다.
- `PRODUCT_ADMIN`: 상품/상품 신고/상품 숨김 담당 관리자입니다.
- `SETTLEMENT_ADMIN`: 결제/환불/정산 담당 관리자입니다.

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
- 관리자는 쿠폰 정책을 직접 만들 수 있습니다.
- 쿠폰 발급 방식은 `FIRST_COME`, `TARGETED`, `BROADCAST`로 구분합니다.
- `FIRST_COME`: 사용자가 직접 선착순 이벤트에 참여해 쿠폰을 발급받습니다.
- `TARGETED`: 관리자가 지정한 일부 사용자에게 쿠폰을 발급합니다.
- `BROADCAST`: 관리자가 조건에 맞는 전체 사용자에게 쿠폰을 발급합니다.
- 같은 쿠폰 정책은 기본적으로 사용자당 1회만 발급됩니다.
- 중복 발급 허용이 필요한 쿠폰은 쿠폰 정책에 별도 옵션을 둡니다. MVP에서는 중복 발급을 허용하지 않습니다.
- 관리자 쿠폰 발급은 `ROOT_ADMIN` 또는 `USER_ADMIN`이 담당합니다.
- 선착순 쿠폰 발급은 Redis Lock으로 수량 초과 발급을 막습니다.
- 관리자 지정 발급과 전체 발송은 Redis Lock보다 대상자 중복 검증과 발급 이력 저장이 중요합니다.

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
