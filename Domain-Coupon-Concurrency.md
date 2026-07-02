# 쿠폰/동시성 도메인

이 문서는 쿠폰 도메인을 구현할 때 확인하는 인수인계 문서입니다. 쿠폰 정책의 원본은 [서비스 정책](Policies), 동시성 제어 방식의 원본은 [동시성 전략](Concurrency-Strategy)입니다.

## 한 줄 설명

쿠폰/동시성 도메인은 "쿠폰을 만들고, 사용자에게 발급하고, 동시에 많은 요청이 들어와도 정해진 수량 이상 발급되지 않게 하는 영역"입니다.

## 왜 중요한가요?

쿠폰은 두 가지 방식으로 발급됩니다.

첫 번째는 사용자가 직접 눌러 받는 선착순 쿠폰(`FIRST_COME`)입니다. 재고보다 많은 요청이 동시에 들어오면, 잘못 만들 경우 재고를 초과해 발급될 수 있습니다. 이 문제를 막는 것이 동시성 제어입니다.

두 번째는 관리자가 지정한 사용자들에게 개별 발급하는 쿠폰(`ADMIN_INDIVIDUAL`)입니다. 이 경우에는 수량 초과보다 "같은 사용자에게 같은 쿠폰이 중복 발급되지 않는가"와 "승인 절차를 거쳤는가"가 더 중요합니다.

## 주요 책임

- 이벤트 목록 조회
- 쿠폰 이벤트 생성 승인 요청
- 쿠폰 발급(선착순)
- 관리자 지정 사용자 쿠폰 개별 발급 승인 요청
- 사용자당 중복 발급 방지
- 재고 수량 초과 발급 방지
- Redis Lock 적용
- 동시성 테스트 작성

## 주요 규칙

- 사용자당 같은 쿠폰 이벤트는 기본 1회만 발급됩니다.
- 쿠폰 재고를 초과해 발급되면 안 됩니다(예: 재고 5개 이벤트에 30개 스레드가 동시 요청해도 성공 발급은 5개).
- MVP에서는 Redis Lock Fail Fast 전략을 사용합니다.
- 쿠폰 이벤트 생성, 개별 발급, 중단은 모두 승인 요청으로 생성되고 `ROOT_ADMIN`이 승인해야 실제로 처리됩니다.
- 쿠폰 관리 권한(`COUPON_MANAGE`)의 기본 보유자는 `SETTLEMENT_ADMIN`이며, `ROOT_ADMIN`은 모든 권한을 가집니다.
- 관리자 발급도 중복 발급은 허용하지 않습니다.

## 발급 방식별 구현 기준

| 발급 방식 | 요청 주체 | 핵심 검증 | 실패 처리 |
| --- | --- | --- | --- |
| `FIRST_COME` | 사용자 | 이벤트 기간, 재고, 사용자 중복 발급, Redis Lock 획득 | 재고 없음, 중복 발급, 락 획득 실패를 명확히 구분 |
| `ADMIN_INDIVIDUAL` | 관리자(`COUPON_MANAGE` 권한 보유자, 최대 100명) | 관리자 권한, 대상 사용자 존재, 사용자별 기존 발급 이력, `ROOT_ADMIN` 승인 | 승인 전까지 미발급, 이미 받은 사용자는 검증 단계에서 거부 |

`NEW_SIGNUP`도 `CouponEventType`에 정의되어 있으나, 신규 가입 시 자동 발급으로 연결되는 로직은 코드에서 확인되지 않았습니다(`확인 필요`).

## Redis Lock

```text
lock:coupon-event:{eventId}
```

TTL: `LockService`는 `tryLock(waitTime=2초)`만 사용하고 `leaseTime`을 지정하지 않아 고정 TTL이 없습니다. Redisson Watchdog이 보유 중 자동 연장하고, 임계 영역 종료 시 `lock.unlock()`으로 명시적으로 해제합니다.

## 주요 API

- `GET /api/coupon-events`
- `POST /api/coupon-events/{eventId}/issue`
- `GET /api/users/me/coupons`
- `POST /api/admin/coupon-events/requests` — 쿠폰 이벤트 생성 승인 요청
- `GET /api/admin/coupon-events`
- `GET /api/admin/coupon-events/{eventId}`
- `POST /api/admin/coupon-events/{eventId}/issue-requests` — 지정 사용자 개별 발급 승인 요청
- `POST /api/admin/coupon-events/{eventId}/stop-requests` — 이벤트 중단 승인 요청
- `GET /api/admin/coupon-events/{eventId}/coupons`

## 구현 규칙

- 락 획득 실패 시 바로 실패 응답을 반환합니다.
- 쿠폰 재고 확인과 발급 저장은 같은 임계영역에서 처리합니다.
- 사용자 중복 발급 여부도 함께 확인합니다.
- Redis 장애 시 무리하게 발급하지 않습니다.
- 쿠폰 이벤트 생성/개별 발급/중단 요청은 승인 요청(`AdminApprovalRequest`)으로 저장되고, `ROOT_ADMIN`이 승인해야 실제로 처리됩니다(이벤트 생성 승인 시 재고만큼 `Coupon` 슬롯이 생성됩니다).
- 관리자 개별 발급은 요청한 사용자 ID 목록(최대 100명)을 검증한 뒤 승인 요청을 생성합니다.
- 발급된 쿠폰을 결제에 적용할 때는 결제 사전 등록(`POST /api/payments/prepare`)에서 쿠폰을 비관적 락으로 조회해 예약(`ISSUED` → `PAYMENT_PENDING`)하고 최소 주문 금액을 검증합니다. 결제 확정 시 `USED`로 전환하고, 결제 실패/취소 시 예약을 해제해 다시 `ISSUED`로 되돌립니다.

## 예외 상황

- 쿠폰 재고 없음
- 이미 발급받은 사용자
- 이벤트 없음
- 이벤트 기간 아님
- Redis Lock 획득 실패
- 관리자 발급 대상 사용자 없음(최대 100명 초과 포함)
- 이미 발급받은 사용자가 포함됨
- 쿠폰 이벤트가 활성 상태가 아님(`PENDING_APPROVAL`/`STOPPED`/`ENDED`/`REJECTED`)

## 테스트 기준

- 30개 스레드 동시 요청
- 쿠폰 재고 5개
- 성공 발급 5개
- 중복 발급 0개
- Redis Lock 적용 전 초과 발급 재현
- Redis Lock 적용 후 초과 발급 방지
- 관리자 지정 사용자 쿠폰 개별 발급 승인 요청 성공
- `ROOT_ADMIN`이 아닌 관리자의 승인/반려 실패
- 권한 없는 관리자의 쿠폰 이벤트 생성/발급 요청 실패

## 관련 문서

- 쿠폰 정책과 관리자 발급 권한: [서비스 정책](Policies)
- Redis Lock과 동시성 테스트 기준: [동시성 전략](Concurrency-Strategy)
- 쿠폰 API 목록: [API 계약](API-Contracts)
- 쿠폰 Entity와 발급 배치 기록: [ERD 설계 결정](ERD-Spec-Decisions)
- 쿠폰 작업 단위: [Issue 계획](Issue-Plan)
