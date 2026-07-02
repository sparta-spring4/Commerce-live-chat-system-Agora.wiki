# 거래/결제/정산 도메인

이 문서는 거래, 결제, 환불, 정산을 구현할 때 확인하는 인수인계 문서입니다. 세부 상태 전이는 [거래/결제 플로우](Trade-Payment-Flow), 상태 enum의 원본은 [서비스 정책](Policies)을 따릅니다.

## 한 줄 설명

거래/결제/정산 도메인은 "판매자가 선택한 구매자가 돈을 결제하고, 거래가 끝난 뒤 판매자에게 정산하는 영역"입니다.

## 왜 중요한가요?

돈이 오가는 기능은 실수하면 안 됩니다. 클라이언트가 보낸 금액을 믿지 않고, 서버가 결제 금액과 거래 상태를 검증해야 합니다.

## 주요 책임

- 거래 생성
- 결제 사전 등록
- 결제 검증
- 결제 완료 처리
- PG 웹훅 수신
- 예약 만료 처리
- 거래 완료 처리
- 환불 요청
- 정산 가능 상태 전환
- 관리자 정산 실행
- 관리자 결제 재검증/PG 상태 동기화

## 거래 상태

`Trade`는 판매자가 제안을 최종 승인해야 생성되므로 협상중 상태가 없습니다(협상은 `NegoOffer`가 담당).

```text
OFFER_ACCEPTED    판매자가 제안 최종 승인(거래 생성)
PAYMENT_PENDING   결제 대기
PAID              결제 완료
COMPLETED         양측 거래 완료
EXPIRED           결제 기한 만료
CANCELLED         거래 취소
```

## 결제 상태

```text
READY
CONFIRMING   결제 승인 요청 처리 중(동시 확정 요청 직렬화)
PAID
FAILED
CANCELLED
REFUNDED
```

## 정산 상태

```text
HELD      결제금 정산 보류
READY     정산 가능
SETTLED   정산 완료
FAILED    정산 실패
```

## 주요 API

- `POST /api/trades`
- `GET /api/trades/{tradeId}`
- `POST /api/payments/prepare`
- `POST /api/payments/confirm`
- `POST /api/payments/webhook`
- `POST /api/admin/payments/{paymentId}/verify`
- `POST /api/trades/{tradeId}/complete`
- `POST /api/trades/{tradeId}/expire-reservation`
- `POST /api/payments/{paymentId}/refund`
- `GET /api/payments/{paymentId}/refund`
- `POST /api/admin/settlements/{settlementId}/settle`

## 구현 규칙

- 판매자가 최종 승인한 제안만 거래로 이어집니다.
- 승인된 구매자만 결제할 수 있습니다.
- 결제 사전 등록 금액과 실제 결제 금액이 같아야 합니다.
- 결제 사전 등록 시 쿠폰(`couponId`)을 함께 지정하면 해당 쿠폰을 예약하고 할인 금액을 반영합니다. 쿠폰 예약/사용/해제 정책은 [서비스 정책](Policies)과 [쿠폰/동시성 도메인](Domain-Coupon-Concurrency)을 따릅니다.
- 결제 검증 성공 후 상품은 `SOLD`가 됩니다.
- 결제 완료 후 정산 상태는 `HELD`입니다.
- 양측 거래 완료 후 정산 상태는 `READY`가 됩니다.
- MVP에서는 관리자 수동 정산을 기본으로 합니다.
- PG 웹훅은 필수로 수신합니다.
- 관리자는 결제 상태를 임의로 `PAID`로 바꾸지 않습니다.
- `SETTLEMENT_ADMIN` 또는 `ROOT_ADMIN`은 PortOne 결제 정보를 재조회해 결제 상태를 동기화할 수 있습니다.

## 예외 상황

- 승인되지 않은 구매자의 결제 시도
- 24시간 결제 기한 만료
- 결제 금액 불일치
- PG 결제 실패
- PG 상태와 서버 결제 상태 불일치
- 이미 완료된 거래 재완료 요청
- 결제 후 판매자 일방 취소
- 환불 불가능 상태에서 환불 요청

## 테스트 기준

- 판매자 승인 후 결제 대기 상태 생성
- 미승인 구매자 결제 실패
- 결제 사전 등록 성공
- 결제 금액 위변조 실패
- 결제 검증 성공 시 상품 `SOLD`
- 관리자 결제 재검증 시 PG 상태 기준으로 서버 결제 상태 동기화
- 24시간 미결제 시 상품 `SELLING` 복구
- 거래 완료 시 정산 `READY`

## 관련 문서

- 거래/결제 단계별 흐름과 예외: [거래/결제 플로우](Trade-Payment-Flow)
- 상태 enum과 거래 원칙: [서비스 정책](Policies)
- 결제와 정산 Entity 분리 이유: [ERD 설계 결정](ERD-Spec-Decisions)
- 거래/결제 API 목록: [API 계약](API-Contracts)
- 거래/결제 구현 Issue 후보: [Issue 계획](Issue-Plan)
