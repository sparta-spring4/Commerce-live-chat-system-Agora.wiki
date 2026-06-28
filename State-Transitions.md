# 상태 전이 매트릭스 (State Transitions)

> 위키 페이지: `State-Transitions`
> 각 도메인의 상태에서 **어디로 갈 수 있고(허용) 없는지(금지)**를 정의한다.
> enum 나열로 끝내지 않고, 전이 규칙을 명시한다. (종료 = 더 이상 전이 불가)

---

## 회원 UserStatus
`ACTIVE / SUSPENDED / BLOCKED / DELETED`

| from \ to | ACTIVE | SUSPENDED | BLOCKED | DELETED |
|---|---|---|---|---|
| ACTIVE | — | ✅ | ✅ | ✅(탈퇴) |
| SUSPENDED | ✅(해제) | — | ✅ | ✅ |
| BLOCKED | ✅(해제) | ✅ | — | ✅ |
| DELETED | ❌ | ❌ | ❌ | — (종료) |

- 같은 상태로의 재변경 금지(CONFLICT). DELETED는 종료 상태(복구 불가).

## 네고 NegoOfferStatus
`PENDING / EXTENSION_REQUESTED / EXTENDED / ACCEPTED / REJECTED / EXPIRED / CANCELLED`

| from | 허용 to |
|---|---|
| PENDING | EXTENSION_REQUESTED, ACCEPTED, REJECTED, EXPIRED, CANCELLED |
| EXTENSION_REQUESTED | EXTENDED, REJECTED, CANCELLED, EXPIRED |
| EXTENDED | ACCEPTED, REJECTED, EXPIRED, CANCELLED |
| ACCEPTED | — (종료) |
| REJECTED | — (종료) |
| EXPIRED | — (종료) |
| CANCELLED | — (종료) |

- 진행 중(PENDING/EXTENSION_REQUESTED/EXTENDED)만 활성. 연장은 최대 1회.
- 종료 상태 4종은 되살릴 수 없음.

## 거래 TradeStatus
`OFFER_ACCEPTED / PAYMENT_PENDING / PAID / COMPLETED / EXPIRED / CANCELLED`

| from | 허용 to |
|---|---|
| OFFER_ACCEPTED | PAYMENT_PENDING, CANCELLED |
| PAYMENT_PENDING | PAID, EXPIRED, CANCELLED |
| PAID | COMPLETED, CANCELLED(환불 시) |
| COMPLETED | — (종료) |
| EXPIRED | — (종료) → 상품 SELLING 복귀 |
| CANCELLED | — (종료) → 상품 SELLING 복귀 |

- CANCELLED/EXPIRED 시 상품 RESERVED→SELLING 복귀(INV-T2).
- COMPLETED는 종료(되돌리기 불가, 정산 연계).

## 상품 ProductStatus
`SELLING / RESERVED / SOLD / HIDDEN / DELETED`

| from | 허용 to |
|---|---|
| SELLING | RESERVED, HIDDEN, DELETED |
| RESERVED | SELLING(거래 취소/만료), SOLD(거래 완료), CANCELLED 없음 |
| SOLD | — (종료) |
| HIDDEN | SELLING(재노출), DELETED |
| DELETED | — (종료) |

- 수정/삭제는 SELLING에서만(INV-P1).
- RESERVED→SELLING은 거래 취소/만료로만 발생(INV-T2).

## 신고 ReportStatus
`PENDING / RESOLVED / REJECTED`

| from | 허용 to |
|---|---|
| PENDING | RESOLVED, REJECTED |
| RESOLVED | — (종료) |
| REJECTED | — (종료) |

- 이미 처리된(PENDING 아님) 신고 재처리 금지(INV-R2).
- 중복 신고 차단은 PENDING 한정(INV-R1) → 처리 완료 후 재신고는 새 PENDING으로 생성 가능.
