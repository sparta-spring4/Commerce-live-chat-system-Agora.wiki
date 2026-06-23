# 서비스 정책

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

## 거래 원칙

- 협상 단계에서 판매자는 자유롭게 제안을 거절하거나 응답하지 않을 수 있습니다.
- 판매자 최종 승인 전에는 구매자에게 결제하기 버튼을 보여주지 않습니다.
- 판매자가 최종 승인하면 상품은 예약중으로 전환됩니다.
- 예약중 상태에서는 승인된 구매자만 결제할 수 있습니다.
- 결제 완료 후 상품은 판매완료 상태로 전환됩니다.
- 결제 완료 후 판매자 일방 취소는 신뢰 점수 차감과 관리자 검토 대상입니다.
