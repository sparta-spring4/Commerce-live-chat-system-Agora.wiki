# Invariants (불변 규칙)

> 위키 페이지: `Invariants`
> "항상 참이어야 하는 규칙." 구현·리뷰 시 이 규칙을 깨면 안 된다.
> 새 코드가 이 중 하나라도 위반하면 P0/P1로 본다.

## 회원 (Member)
- INV-M1. 탈퇴/정지 회원(DELETED/SUSPENDED/BLOCKED)은 **새 행동**을 할 수 없다.
  (새 거래·신고·오퍼·상품 등록/수정 등 — `INACTIVE_USER`)
- INV-M2. 단, 탈퇴/정지 회원도 **과거 기록 조회**는 가능하다. (채팅방 목록·메시지 등)
- INV-M3. 탈퇴 회원은 외부 프로필 조회에 노출되지 않고, 어드민 목록에서도 제외된다(deletedAt 필터).
- INV-M4. 과거 거래·채팅·신고 기록에는 탈퇴 회원이 "탈퇴한 사용자"로 표시되며, 개인정보는 익명화된다.
- INV-M5. 같은 상태로의 재변경은 거부한다. (이미 BLOCKED인데 또 BLOCKED → CONFLICT)

## 네고 (Nego)
- INV-N1. 한 채팅방에서 동일 사용자의 진행 중(PENDING/EXTENSION_REQUESTED/EXTENDED) 오퍼는 **최대 1개**다.
- INV-N2. RESERVED/SOLD 상품에는 새 오퍼를 생성할 수 없다.
- INV-N3. 오퍼 금액은 `0원 초과 ~ 정가 미만`이다.
- INV-N4. 종료 상태(ACCEPTED/REJECTED/EXPIRED/CANCELLED)는 되살릴 수 없다.

## 거래 (Trade)
- INV-T1. 한 상품에 동시에 진행 중(CANCELLED 아님)인 거래는 **최대 1건**이다.
- INV-T2. **결제 전(PAYMENT_PENDING)** 거래가 CANCELLED/EXPIRED되면 상품은 SELLING으로 복귀한다. 결제 완료(PAID) 후 환불로 CANCELLED되는 경우 상품은 SOLD를 유지한다(ADR-0006, 재상장은 판매자 별도 액션).
- INV-T3. COMPLETED 거래는 되돌릴 수 없다(정산 연계).

## 상품 (Product)
- INV-P1. 상품 수정/삭제는 **SELLING 상태에서만** 가능하다.
- INV-P2. 상품 수정/삭제는 **판매자 본인만** 가능하다.
- INV-P3. SELLING이 아닌 상품에는 새 오퍼/거래를 생성할 수 없다.

## 신고 (Report)
- INV-R1. 중복 신고는 **PENDING 상태에 한해** 차단한다(처리 완료 건은 재신고 허용).
- INV-R2. 이미 처리된(PENDING 아님) 신고는 다시 처리할 수 없다.
- INV-R3. 신고 사유(reason)는 1~1000자, 빈 값 불가다.

## 정산 (Settlement)
- INV-S1. 정산 금액 = 결제 금액. (수수료 없음 — 본 프로젝트는 정산 로직 미구현/단순)

## 공통
- INV-C1. 관리자 전용 API는 컨트롤러 레벨(@PreAuthorize)과 서비스 레벨 모두에서 권한을 검증한다.
- INV-C2. 모든 에러 응답은 `{ status, message, data }` 형태로 통일한다.
