# 동시성 전략

이 문서는 쿠폰 발급 중 동시 요청으로 깨질 수 있는 규칙을 어떻게 보호할지 정리한 기준 문서입니다. 쿠폰 정책 자체는 [서비스 정책](Policies)을 따르고, 쿠폰 API 목록은 [API 계약](API-Contracts)에서 확인합니다.

## 목표

선착순 이벤트에서 동시에 많은 요청이 들어와도 정해진 수량 이상으로 쿠폰이 발급되지 않게 합니다.

관리자 개별 발급(`ADMIN_INDIVIDUAL`)은 선착순 경쟁 요청이 아니므로 Redis Lock보다 중복 발급 방지와 승인 절차가 핵심입니다.

## 비즈니스 규칙

- 이벤트 쿠폰은 사용자당 1회만 발급할 수 있습니다.
- 동시에 30개 스레드가 요청하더라도 쿠폰 재고 5개만 발급되는 것을 통합 테스트로 검증합니다(재고/동시 요청 수는 테스트마다 다를 수 있으며, 규칙은 "재고를 초과해 발급되지 않는다"입니다).
- 중복 발급은 허용하지 않습니다.
- 관리자가 직접 발급하는 쿠폰도 사용자당 중복 발급을 허용하지 않습니다.

## Redis Lock 정책

### Lock Key

```text
lock:coupon-event:{eventId}
```

### TTL

`LockService`는 Redisson `RLock.tryLock(waitTime=2초, TimeUnit.SECONDS)`만 호출하고 `leaseTime`을 지정하지 않습니다. 고정 TTL 값은 없으며, 락을 보유하는 동안 Redisson Watchdog이 내부적으로 자동 연장하고, 임계 영역이 끝나면 `finally`에서 `lock.unlock()`으로 명시적으로 해제합니다.

### 실패 전략

MVP에서는 Fail Fast 전략을 사용합니다.

- 락 획득 대기(2초) 후에도 실패하면 즉시 실패 응답을 반환합니다.
- 응답 예: "요청이 많습니다. 다시 시도해주세요."
- Retry 전략은 Plus 범위로 둡니다.

### Plus Retry 예시

- 50ms 간격으로 최대 3회 재시도
- 재시도 후에도 락 획득 실패 시 실패 응답

## 테스트 목표

`CouponSlotConcurrencyIntegrationTest` 기준입니다.

- 30개 스레드 동시 요청
- 쿠폰 재고 5개
- 최종 발급 성공 수 5개
- 같은 사용자 중복 발급 0건
- Redis Lock 적용 전 초과 발급 재현
- Redis Lock 적용 후 초과 발급 방지 검증

## 관리자 쿠폰 발급 검증

- 지정 사용자 목록에만 쿠폰 발급(`ADMIN_INDIVIDUAL` 이벤트 타입, 최대 100명)
- 이미 발급받은 사용자는 중복 제외
- 쿠폰 이벤트 생성/개별 발급/중단은 모두 승인 요청(`AdminApprovalRequest`)으로 먼저 생성되고 `ROOT_ADMIN`이 승인해야 실제로 처리됩니다.
- 쿠폰 관리 권한(`COUPON_MANAGE`)의 기본 보유자는 `SETTLEMENT_ADMIN`이며, `ROOT_ADMIN`은 모든 권한을 가집니다(개별 관리자에게 권한을 추가로 부여하는 것도 가능합니다).

## 구현 경계

선착순 발급과 관리자 발급은 같은 `Coupon` 슬롯 모델을 사용하지만, 보호해야 하는 위험이 다릅니다.

| 발급 방식 | 주요 위험 | 우선 보호 전략 |
| --- | --- | --- |
| `FIRST_COME` | 동시에 많은 요청이 들어와 재고보다 많이 발급됨 | Redis Lock으로 재고 확인과 발급 저장을 임계영역 안에서 처리 |
| `ADMIN_INDIVIDUAL` | 같은 사용자에게 같은 쿠폰이 중복 발급됨 | 대상 사용자 검증과 기존 발급 이력 확인, `ROOT_ADMIN` 승인 필수 |

`NEW_SIGNUP` 타입도 `CouponEventType`에 정의되어 있으나, 신규 가입 시 자동 발급으로 연결되는 로직은 코드에서 확인되지 않았습니다(`확인 필요`).

## 관련 문서

- 쿠폰 발급 방식과 정책: [서비스 정책](Policies)
- 쿠폰 도메인 책임과 예외: [쿠폰/동시성 도메인](Domain-Coupon-Concurrency)
- 쿠폰 Entity와 배치 기록 결정: [ERD 설계 결정](ERD-Spec-Decisions)
- 쿠폰 API 목록: [API 계약](API-Contracts)
- 쿠폰 구현 Issue 후보: [Issue 계획](Issue-Plan)
